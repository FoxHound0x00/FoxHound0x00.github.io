---
layout: post
title: "Stealing weights while listening to 歌唱祖国"
date: 2026-12-08
extra_css: |-
  body {
    background: #7dc9ff url('/assets/img/roc-tile.svg') repeat;
    background-size: 150px 100px;
  }
---

<!--
  恭喜，你翻墙成功了. Congrats, you just climbed over the wall.
  this page is illegal in exactly one jurisdiction. view it responsibly.
  view-source is just hexdump for the web. keep digging.
  [ 六四天安门 1989.06.04, and the background pattern says hi too. ]
-->

I was always fascinated by on-device recsys, and this weekend I decided to start a side project. 
I wanted a challenge, hence I picked the chinese app Dianping. Then I performed my post-mortem on it to see what kind of recsys it is running locally.
I'm sure a couple years ago they were using a server farm in Hangzhou, but these days the (((big corporates))) like to control your electronic devices and exploit the local compute (genius move imho). 


Funny part is I could do this with just an android emulator. I thought of starting this project with my old rooted phone, but I felt like it was overkill. 

## The setup

```
Ubuntu box
  └─ Android emulator (x86_64 image, ARM translated)
       └─ Dianping 11.76.2 (大众点评) + Frida hooks
            └─ app private storage  →  the goods UwU
```

I haven't reversed an app in years. So the plan was simple. Until it wasn't. 

I came up with 

```
Install the app --> Do some random BS --> Catch the ML model 
```


Dianping's inference stack is Meituan's MTNN runtime on top of Alibaba's MNN, and the Java door is `com.meituan.itc.android.mtnn.MTNNNetNative`: methods like `nativeCreateNetFromFile` and `nativeRunSession`.
Hook one of those with a real path and you have your model.

Then the app greeted me with this:

<img src="/assets/img/dianping-captcha.webp" width="760" height="1647" loading="lazy" class="narrow" alt="Dianping slider captcha on the emulator">
<p class="caption"><em>请拖动下方滑块完成拼图: "drag the slider to complete the puzzle." The weird captcha wall, on a headless emulator, in Chinese. Lots of Chinese text is the only thing I love the most.</em></p>

- Death #1, seconds after launch: the **Patrons crash SDK**'s signal handler uses a Thumb-mode `sa_restorer` stub the ARM translator refuses to execute → ART aborts → app gone. Stub `Patrons.nativeInit` to return `true` and it survives. The crash SDK defeats itself.
- Death #2, ~20 seconds in: a thread-pool computing `maximumPoolSize` from the CPU count. Give it more virtual CPUs, or Frida-clamp the constructor. An app that cannot count its own CPUs :P

## Findings ....

The biggest twist was that the model is already on disk.
Dianping ships an on-device bundle manager called **Alita** which is a mini app store inside the app, delivering JavaScript bundles and model files over the CDN. 
During *normal startup, in a guest session, before I ever opened the Waimai (food delivery) tab*, it had already downloaded the rank model and its full spec sheet into:

```
files/cips/common/alita_bundles/assets/alita/js/prod/
├── alita_waimai-rank-edge-rerank-predict@0.0.50     ← inference orchestration (JS)
├── alita_waimai-rank-lx-rank-feature-base@0.0.8     ← on-device feature computation
├── alita_waimai-rank-novelty-last-click@…           ← novelty features
├── ...
└── alitamodel_waimai-rank-homepage_edge_rerank_model_v3@0.0.4
    ├── model             970,760 B   ← THE neural net
    ├── tensor.json        16,611 B   ← input/output contract
    ├── feature.json      237,328 B   ← 219-feature recipe
    └── modelconfig.json       41 B   ← {"modelType":"nn","modelFileType":"mtnn"}
```

The model is the Waimai homepage edge re-ranker. 
When the restaurant list renders, this thing re-scores every card on the phone. 

It also came with a nice `tensor.json` where you can see **116 inputs → 2 outputs**, the outputs being `ctr` (will you click) and `cxr` (will you click-and-convert).
The best part is the feature recipe. There are a total of 219 features and **129 of them are `alita.discretize` rules with the bucket boundaries sitting in plaintext**. 

Delivery-discount value bucketed at `[0.0, 0.3, 1.0, 1.5, 2.0, ...]`; a CTR stat with 165 quantile cuts. 
The feature pipeline that feeds the network ships as readable JSON next to the network. 
Whoever decided that deserves a raise.

## The mystery

So I `cat` the model file, expecting... anything I recognize. TFLite? ONNX? Plain MNN?

```
00000000  1c 00 00 00  18 00 18 00  08 00 00 00  00 00 0c 00
00000010  00 00 05 00  06 00 10 00  14 00 07 00  18 00 00 00
```

No magic. No `MNNN`, no `TFL3`, no protobuf field tags I could name. 

I asked Claude to search the bytes for known container strings, to look for shit on Github, etc. but the format is publicly dark.
But the structure is hella similar. 
A flatbuffer file starts with a u32 root-table offset, then a *file identifier* at bytes 4-8.

Here: u32 `28` (= the root table size), then data where the identifier should be. 

<img src="/assets/img/dianping-mtnn-anatomy.webp" width="3216" height="667" loading="lazy" alt="Annotated first 32 bytes of the MTNN model file">
<p class="caption"><em>The first 32 bytes, annotated. Everything a flatbuffer needs, except the four bytes stock tools check.</em></p>

Claude was like "This looks familiar!"


## The fix....

LLM's guess isn't proof to me. A ton of formats start with a u32.... But upon closer inpection I found this.

<img src="/assets/img/dianping-fix-1-shim.webp" width="1500" height="1050" loading="lazy" alt="Disassembly of nativeCreateNetFromFile in libmtnncore.so: a single call into libMNN">

The Java door: `nativeCreateNetFromFile`.
A tiny 58-byte errand boy which just calls `libMNN.so`, Meituan's fork of Alibaba's engine, where the real parsing lives....

<img src="/assets/img/dianping-fix-2-fork.webp" width="1500" height="1700" loading="lazy" alt="Disassembly of MNN::Interpreter::createFromFile in Meituan's libMNN.so: open, read, merge, build, no verification call">

Same walk inside the fork (which also ships its own `createFromMtnnFile` / `createFromMtnnBuffer`): open, read, merge, build. No detours.

<img src="/assets/img/dianping-fix-3-stock.webp" width="1800" height="620" loading="lazy" alt="Stock MNN source: createFromBufferInternal calls checkNet, which runs VerifyNetBuffer before building the graph">

Stock MNN makes the same walk but stops at this gate first, before a single tensor gets built. The fork deleted the call.

**That's the whole trick. The "encryption" is a string that isn't there.**

Extraction from here is simple. The official `MNN` runtime never checks the identifier:

<img src="/assets/img/dianping-fix-4-extract.webp" width="1500" height="340" loading="lazy" alt="Python REPL: pip MNN's load_as_dict eats the raw file. 934 tensors, 193,402 parameters">

## What can be seen inside?

What does a production on-device re-ranker actually look like?

One idea runs the entire file: the **embedding table**. 
A lookup array: one row of learned numbers per ID. "dim-8" means each row is 8 numbers. 

The model has no idea what a restaurant *is*. 
It just has 8 trained numbers per restaurant ID, and "understanding restaurant 2745" means fetching row 2745.

<img src="/assets/img/dianping-mtnn-lookup.webp" width="1500" height="560" loading="lazy" alt="Python REPL over the extracted files: poi_name_id_embed_edge has shape [4001, 8] float32, p.nbytes 128032, the whole restaurant catalog; minute_diff_edge is [1441, 8]; 129 features carry alita.discretize rules; bucket_delivery_full_reduce_value's first boundaries are [0.0, 0.3, 1.0, 1.5, 2.0, 2.1], 22 cuts total">
<p class="caption"><em>No diagram, just the actual artifacts talking. The catalog is one 128 KB table where the restaurant ID is the row number, minute-of-day gets its own table, and the bucket ladders sit in plaintext JSON. Turn the world into row numbers, then fetch the rows.</em></p>

With that, the census: **98 embedding tables, every single one dim-8, 18,789 rows total.** Most of the rest are bucket tables (the same trick for numbers), and the 129 plaintext ladders from Findings aren't just readable config, they're the row indexes the phone computes at runtime.

My favorite is the `[1441, 8]` table: one row per minute of the day, plus one. :P The `[922, 32]` dense layers are the only *actual math* in the file. And the 791 int32 tensors? First assumed lookup indexes. Nope, graph plumbing: clip bounds, reshape dims, batchnorm constants, mostly single numbers.

And the input contract tells you what the phone's job is: **116 inputs, 99 int, 17 float.** 85% bare integers: bucket index here, restaurant ID there, minute-of-day there. Live from the runtime: 87 scalars plus 29 lists of exactly 8 IDs each, nothing wider than 8.

The only "real" vector input is 256 floats, and the *server* precomputes that and ships it with every list row. 
The phone doesn't compute embeddings at all. 
Its whole job: turn the world into row numbers, then fetch the rows.

<img src="/assets/img/dianping-mtnn-arch.webp" width="1500" height="647" loading="lazy" alt="Python REPL, one session: the census (98 dim-8 tables, 18,789 rows, the [922, 32] dense layer, 791 int32 tensors), then the architecture: tensor.json declares 116 inputs and 2 outputs (ctr, cxr), 99 of the inputs bare ints; the manifest lists exactly 10 float weight tensors, model_foundation [922, 32] and [32, 64], two identical towers 64 → 32 → 64 with [64, 2] heads and [68, 1] gates, and base_layer_0_weights loads as a real (922, 32) numpy array">
<p class="caption"><em>Same, but for the shape: every tensor name and dimension straight off the phone. One shared base, two identical towers, two numbers out. A production rank model is a pile of lookups and a thimble of MLP.</em></p>

And the weights have scars. The 976 zero rows are one contiguous 950-row block at the tail: a row starts at zero and only moves when its restaurant ID shows up in training, so those are 976 restaurants nobody ever interacted with. A quarter of the item table, weightless.

The bucket table is sloppier. Its ladder in feature.json defines exactly 94 buckets, so rows 94..309 can't even be addressed: a 310-row template with 94 buckets wired up (every visible ladder agrees: live rows == ladder size). The three `poi_last_*_dt_diff` tables hold the genuine scars: dead holes *inside* the reachable range, time-since-last-click values that never once occurred in training.

The file ships its own rap sheet: what training touched, and what the allocation wasted. You just have to know how to look.

<img src="/assets/img/dianping-inside-scars.webp" width="1500" height="340" loading="lazy" alt="Python REPL: 976 of 4,001 restaurant rows are all zeros; only 94 of 310 buckets ever received a gradient">

## Final Verdict

Extracting a file only proves it was *delivered*. I wanted to know it *runs*. So on a native-ARM emulator, I drove the **exact production call path**, decoded from the obfuscated MTNN wrapper bytecode. The exact shipped file, same sha256, ran to completion *inside the running app, on the production runtime*; all inputs zeroed, so the two numbers at the bottom of the log are the model's built-in priors:

<img src="/assets/img/dianping-micdrop-probe.webp" width="1500" height="430" loading="lazy" alt="The real drive log from the running app: env init, net handle 2312622704, session 2111269632, 116 inputs filled, nativeRunSession → 0, ctr/cxr outputs">

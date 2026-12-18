# WEXVR | Can 360° tiling improve quality while using less data?

18 December 2026 · Quest 3 · Tiling and segmentation overhead

## One-page decision

**Inferred · C27. Keep full-sphere DASH as the default.** Higher storage can coexist with lower viewer transfers. Fund a short online-only test for mono 360° lessons. Compare 4×2 with 6×3 tiles that give the equator a wide middle row. Keep one ordinary full video for offline downloads. Leave browser, stereo, 180° and flat paths unchanged until the mono test passes.

**Measured · M3–M9.** I encoded two eight-second public panoramas and replayed 30 head traces per clip. Against a two-second, high-quality full-frame DASH encode, the guarded, one-second 6×3 layout with a wide equator stored **60% more** across two qualities. The replay requested **17–19% fewer object bytes** in aggregate, with a median viewport loss of **0.94–0.95 dB**. With an illustrative 500 charged bytes per response, savings fell to **13–14%**. Buying every missed high tile as a late upgrade cut that to about **3%**.

**Measured · M9.** Higher quality at lower cost was rare. Against a cheaper full-frame encode, just **1 of 30** Metro replays and **0 of 30** Falls replays won on both bytes and viewport quality. The high-quality encodes were matched before selection. I tested 1536×768 mono video with head movements from another scene. Quest playback and CDN billing remain untested.

**Sourced · S2, S16.** [Zare, 27 March 2026](https://trepo.tuni.fi/handle/10024/234879) reports a 2.8% average coding penalty for a tall-middle 6×3 grid in older 2023 tests. [Meta's 15 December 2026 sample](https://github.com/meta-quest/Meta-Spatial-SDK-Samples/blob/a969b72da007e008eae92e1327130314e16cb7d9/MediaPlayerSample/app/src/main/java/com/meta/spatial/samples/mediaplayersample/MediaPlayerSampleActivity.kt#L351-L370) sends ExoPlayer output to one panoramic video surface.

**Inferred · C27.** Confidence is high in the storage-versus-transfer distinction and low in an 8K savings forecast. Budget **zero guaranteed savings**. Test for 10–20% fewer metered bytes. Allow **1–2 engineer-weeks** for a Batch and log comparison, then **4–8 more** for a one-decoder HEVC prototype and Quest tests if the numbers justify it. These are planning estimates, excluding production rollout.

**Inferred · C22.** Proceed only if real lessons save at least **15% per watched minute**, preserve instructional detail through turns, and play reliably as one merged picture. If the cheaper full-frame ladder wins, stop.

## 1. What got bigger?

**Inferred · Reading the evidence.** M marks a calculation or run, including simulations. S points to a dated source in the evidence table. C marks engineering judgment. Each table inherits its evidence label unless a row or column gives another. ERP means equirectangular projection. A higher PSNR means a smaller pixel error against the reference. It cannot by itself establish readability or comfort.

**Sourced · S0.** The earlier team saw a larger aggregate output. The comparison object, grid, GOP, rates and actual request logs are unknown.

**Inferred · C1.** Check the denominator first. An uploaded source is a poor control if codec, rate control, frame rate, bit depth, audio or quality changed. Compare the same decoded frames and quality at three boundaries. Use byte counts, never the nominal bandwidth field of a manifest.

| Ledger | What to count | What can increase it |
|---|---|---|
| Inferred · C1 · Encoding | Compressed samples of one quality, summed over every region and time | Lost prediction, extra slice syntax, more refresh pictures, separate rate controllers |
| Inferred · C1 · Storage | Sum of unique published objects for every quality, including initialization, fragments, manifests and any retained full versions | A ladder, duplicate fallback, multiple viewport packs. Exclude temporary files from published size. |
| Inferred · C1 · Viewer | Sum of bytes actually delivered for this session, including early exits, retries, ranges, upgrades, unused prefetch and applicable response overhead | Motion, buffer lead, guesses, bandwidth adaptation, request count and metering rules |

**Inferred · C2.** For time slot `s` and tile `i`, let `Hsi` and `Lsi` be actual packaged media bytes, `xsi` be 1 for high and 0 for low, and `F` be the full-frame session. Use a common accounting boundary. The following costs cover one complete pass before retries. `I` counts distinct init objects, `M` the manifest, and `E` other viewer charges. Index time over the whole title for storage and over fetched objects for playback.

```text
Two-quality storage  = M + I_all  + sum(Hsi + Lsi)
Exclusive playback   = M + I_used + sum(Lsi) + sum(xsi * (Hsi - Lsi)) + E
Additive playback    = M + I_used + sum(base_s) + sum(xsi * Hsi) + E
Saving               = 1 - playback / F
```

**Inferred · C2.** For positive aggregate premium `D = sum(Hsi - Lsi)`, define `p = sum(xsi * (Hsi - Lsi)) / D`. Exclusive delivery wins when `p < (F - M - I_used - E - sum(Lsi)) / D`. This is a byte-weighted threshold. Screen area and tile count can badly misprice a complex scene at the equator. Downloading low then high adds back the displaced low bytes. In an additive scheme, high is a whole replacement crop unless a true scalable residual was encoded.

**Measured · M13, illustrative arithmetic.** In a hypothetical ladder, a second quality at 20% of high increases media storage by 20% before packaging. A third at 50% raises it to 1.70× high.

**Inferred · C3.** Duplicating the full target bitrate on every one of 18 crops instead of sharing the budget can approach 18× at one quality if every encoder hits target. Even a correctly budgeted constant bitrate can hide coding loss by sacrificing quality. Check per-track targets, mapped audio, repeated encoder metadata, and whether intermediate MP4s and their DASH copies were both counted. These are hypotheses about the prior test.

**Sourced · S19.** If the CDN is Google Cloud CDN and the meter uses Cloud Logging `httpRequest.responseSize`, it includes response headers and body. Cloud CDN can log extra origin validation and range requests identified by `jsonPayload.parentInsertId`.

**Inferred · C4.** Join client responses to the signed viewer, channel and playback session. Count each actual client response including cache hits and 206 ranges once, deduplicate duplicate log ingestion, exclude origin fills and check log sampling against complete sessions. Preserve signed access on tile requests. Test whether signature parameters fragment the cache key. Use the actual CDN field definition. Body bytes, channel allowance, origin egress and physical network bytes can all differ. For a monthly forecast sum sessions and one complete transfer per offline download. Repeat offline plays add zero media transfer under S0. Keep a single complete asset for offline or unrestricted head turns lose detail.

## 2. Where compression efficiency goes

**Sourced · S1, S2.** Ordinary HEVC tiles break spatial prediction and restart entropy coding state. They may still look across the same boundary in prior reference pictures. Independently replaceable motion-constrained tile sets (MCTS) restrict reference samples, including fractional interpolation taps, and temporal motion-vector candidates. In-loop filtering across boundaries can propagate differences into later pictures. S1 §D.3.30 notes 1–3 explains the constraints.

**Inferred · C5.** A moving hand crossing a boundary illustrates the cost. Without a boundary a motion vector can copy the hand from an adjacent area in the previous picture. With a hard edge the encoder may choose a poorer predictor, transmit a larger residual, or recode the block spatially. More edges expose more blocks. Cropping also changes padding, rate allocation, lookahead and reference choices. A crop experiment cannot isolate the motion-vector penalty.

| Evidence | Quantified result | What it measures |
|---|---|---|
| Sourced · S2 Table 4.2, 2026 synthesis of 2023 results | 4×2 +2.4%, 6×3 equal +3.4%, 6×3 tall middle +2.8%, 8×4 +5.7%, 12×8 +11.7% | Mean HEVC MCTS luma BD-rate versus untiled HM 16.7 over 18 mono ERP scenes, 3840×1920 to 8192×4096. 97 frames, IDR every 32, QP 20/23/26/29. Some grid limits relaxed. |
| Sourced · S2 | 8×4 ranged from +0.8% on Trolley to +19.3% on Driving360. Driving360 reached +36.7% at 12×8. | Content variability. BD-rate compares rates across matched quality curves, excluding HTTP and object costs. |
| Sourced · S5, older | +34.7% for that independent-tile method versus +4.54% for independent files, against the same ordinary 4×2 tiled anchor | 11 flat test sequences in HM 16.0. Changed motion initialization and merge candidates, including temporal prediction. An implementation stress case, unsuitable as a 360 forecast. |
| Sourced · S2 §3.1, 2016 study summarized in 2026 | 8, 12 and 18 tiles cost +3.2%, +3.7% and +5.8% to code while reducing streaming BD-rate about 30%, 33% and 41% | Separate mono experiment. Streaming rate at quality under that model, not billed bytes. |
| Sourced · S4 Tables 4–5, older | Rollercoaster 8×8 high storage +15.8%, low +31.4% against their respective untiled encodes. DASH alone +1.2% high, +6.2% low. Elephants 8×8 DASH alone +3.8% high, +19.8% low. | 2 s IDR + P, targeted average luma PSNR within 1%. Rollercoaster viewer saved 36.3% on slow horizontal movement and 13.2% on medium. Medium at 3×3 cost 8% extra. |
| Measured · M1 from S4 | (112718 × 1.012 + 22777 × 1.062) / 98513 ≈ 1.403× | Approximate both-quality Rollercoaster storage versus one untiled high. Same 8×8 case saved viewer bytes. Rounded source inputs in KB. |
| Sourced · S3, 2025 | +1.92 dB viewport BD-PSNR versus untiled with joint layout and allocation. Smarter allocation alone gained 1.3 dB over uniform 4×2. | Ten 4K excerpts of 10 s, FFmpeg/x265, 2 s intervals, 20 training and 30 test viewers, **perfect viewport prediction**. Uniform schemes could lose to full-frame. |

**Inferred · C6.** Prefer a few wide tiles first. A middle band from −60° to +60° can cover level viewing without touching either polar cap. Equal 60° bands force most level views into all three rows. Look up, turn quickly or widen the guard and this advantage can disappear. Start with 4×2 and compare the unequal 6×3 grid. Select with byte and viewport measurements per title.

## 3. A controlled x265 experiment

**Sourced · S20–S22, all older.** The two public clips are Svetlov Artem's CC0 Moscow metro (2023) and Bernard Ladenthin's CC BY 4.0 Ess-Na-Crub Waterfall (2018). The head traces come from Nasrabadi et al. (2019), video 19, recorded with seated Oculus Go participants. The trace study used a rotating camera for that scene. The traces are from a different video than either test clip.

**Measured · M2.** FFprobe showed 3840×1920 VP9 with equirectangular metadata for Metro and 2560×1280 VP9 for Falls. I used the first eight seconds, converted each once to a 1536×768, 24 fps, 8-bit 4:2:0 reference with Lanczos scaling, and encoded the same 192 frames in every condition. The reference was the decoded and resized source. FFmpeg 7.1.5 and x265 4.1+1, veryfast preset, fixed B pattern, one frame thread, closed GOPs, scene cuts off, no audio. A GOP is the group of pictures between refreshes here. Every media segment started with an IDR, a frame that resets prediction history.

**Inferred · C7.** Falls is treated as equirectangular from its 2:1 panorama and image inspection. Only Metro explicitly signaled the projection. These are small mono transcodes and independent rectangular crops. They estimate engineering costs. They do not demonstrate a compliant tile merge, stereoscopic perception, original-master quality or 8K device throughput.

**Measured · M3.** I matched the all-high encodes by decoding, pooling squared luma error across all pixels and frames with each row weighted by the cosine of its latitude, then converting the pooled error to dB. The 48-frame full CRF 24 targets were 41.422 and 38.766 dB. Per grid and GOP I adjusted a common high CRF until within 0.055 dB of that scene's target. This is a single weighted spherical PSNR operating point, not BD-rate. The mixed playback cases have their own measured viewport scores. A cheaper whole-frame control used CRF 26 and the low crops used CRF 38.

| Measured · M3 · video-only bytes | Metro stored | Metro dB | Falls stored | Falls dB |
|---|---:|---:|---:|---:|
| One MP4, 2 s GOP, CRF 24 | 1,367,323 | 41.422 | 2,600,058 | 38.766 |
| Full DASH, 2 s GOP, same samples, reference F | 1,368,274 | 41.422 | 2,600,993 | 38.766 |
| Full DASH, 1 s GOP | 1,579,383 | 41.431 | 3,388,022 | 38.811 |
| Full DASH, 0.5 s GOP | 1,979,696 | 41.417 | 4,717,419 | 38.736 |
| Equal 6×3, 2 s, high only | 1,604,972 | 41.460 | 2,813,384 | 38.802 |
| Equal 6×3, 1 s, high only | 1,833,764 | 41.464 | 3,580,642 | 38.809 |
| Equal 6×3, 0.5 s, high only | 2,278,541 | 41.471 | 4,958,234 | 38.741 |
| Tall middle 6×3, 1 s, high only | 1,806,357 | 41.461 | 3,574,080 | 38.804 |
| Tall middle 6×3, 1 s, high and low | 2,196,395 | mixed | 4,166,778 | mixed |
| Full DASH, 2 s GOP, cheaper CRF 26 | 1,014,258 | 40.284 | 1,854,180 | 37.596 |

### Separating four costs

**Measured · M4.** For the tall 6×3 comparison below, the counterfactual order is full 2 s → full 1 s → tiled 1 s high → add the second quality. Each delta is counted once. The media payload is the MP4 `mdat` content. FFmpeg `trace_headers` supplied bit positions through slice alignment. I counted the four-byte length, NAL header and aligned slice header, verified one coded slice per crop-frame, and checked that repackaging preserved the payload bit-for-bit.

| Measured · M4 · increment over F | Metro bytes | Falls bytes |
|---|---:|---:|
| Shorten full GOP from 2 s to 1 s, including packaging | +211,109 | +787,029 |
| Switch to 18 crops, coded data after removing slice framing | +105,644 | +64,700 |
| Extra length fields, NAL and slice headers | +44,220 | +44,247 |
| Extra segment boxes, initialization and manifest | +77,110 | +77,111 |
| Publish low alternatives, including change to the shared manifest | +390,038 | +592,698 |
| **Total extra storage** | **+828,121** | **+1,565,785** |

**Measured · M4.** The coded-data residual is +6.72% and +1.91% versus the 1 s full non-header payload. This includes all effects of cropping and rate decisions. Metro's 18 high tracks used 46,820 framing bytes over 3,456 slices, about 13.55 bytes each including the length. The full 1 s track used 2,600 over 192 slices. The high tiled DASH package added 54,720 media-box bytes over 144 segments (380 each), 16,056 initialization bytes over 18 tracks (892 each), and an 11,502-byte manifest. Against media payload alone, packaging cost 4.77% at high and 26.37% at low. In the two-quality package there was one 18,763-byte manifest.

**Measured · M5.** Holding the 2 s GOP fixed and remuxing 4 → 8 → 16 fragments inside four media objects added 0 → 640 → 1,920 bytes on **each** scene. The video samples were identical. Forcing a new IDR every 2 → 1 → 0.5 s instead yielded 4 → 8 → 16 IDRs. Metro full-frame IDR samples grew from 306,179 to 626,257 to 1,240,024 bytes, while the complete packages grew 0%, 15.4%, 44.7%. Falls packages grew 0%, 30.3%, 81.4%. IDR bytes include their headers. They displace predictive frames, so do not add them to the total penalty.

**Sourced · S13, S14.** The FFmpeg DASH muxer checks for a key packet before the ordinary video segment cut. Its fragment duration is configurable separately. x265's open-GOP setting allows non-IDR intra pictures.

**Inferred · C24.** Smaller HTTP objects or fragments can change delivery timing without creating a legal switch point. For arbitrary switching with fresh references use aligned closed GOPs. If the next switch occurs only every second, a turn just after a boundary can wait almost a second plus fetch/decode time. Under uniform turn phase, mean wait to that boundary is half a GOP.

**Measured · M6.** Versus a single 2 s DASH anchor the two qualities cost 60.5% and 60.2% more in storage. Against the sum of **two** full 1 s packages at the high and low settings, the differences shrink to 19.9% and 8.3%. This latter comparator includes two standalone MPDs and uses the same low CRF without matching low quality. If the old full stream remains for browser/offline use, the entire tile catalog is incremental.

## 4. What one viewer requests

**Measured · M7.** I used all 30 public traces for video 19, time 10 s to just before 18 s, interpolated the authors' forward vectors at 24 fps, normalized them and ignored roll. Longitude is atan2(x,z), latitude is asin(y), with longitude zero at the ERP center. A 100°×90° rectilinear viewport is an experiment setting. A 97×97 ray grid including edges selects tiles, wrapping longitude. A separate 48×48 grid of pixel-center rays per frame scores coverage and pooled viewport luma PSNR using nearest source pixels. This is a sampled metric, not a human rating or a measurement of the Quest optics.

**Measured · M7.** The guarded policy selects every tile intersecting a 120°×110° view at the pose 200 ms before the segment. It holds that selection for the whole second. The “hold” control uses 100°×90° with the same lead. “Early” uses that unguarded view one second ahead. The oracle sees the future and buys every tile touched by the scoring rays at any point in a segment. It is a hindsight reference. It can buy fewer tiles than a wide guard.

**Measured · M7.** I counted a cold static MPD, one init per representation actually used, and every selected full fragment file. One response per object. “Dual” chooses one same-size high or low rendition for every tile. “Plus” adds high crops to a separately coded 768×384 CRF 32 full sphere, upscaled for scoring. These FFmpeg manifests model object costs. They lack spatial signaling, extractors and playback validation. The plus manifest's maximum duration was corrected to 2 s for the base at unchanged XML length.

**Inferred · C25.** The replay assumes on-time delivery, no cancellation or retry, no audio, no warm cache and no transport bytes unless stated. A decision 200 ms ahead must cover 1.2 s through the segment end, or 2.2 s for 2 s segments. Real delivery can require longer lead. The short clip magnifies startup and manifest costs. Small tiles and low resolution also magnify header costs. Neither effect scales linearly to 8K.

### Grid choice at a one-second switch interval

**Measured · M8.** Guarded, exclusive high-or-low playback. For each clip, “saved” is one minus the sum of the 30 replays divided by 30 full 2 s CRF 24 plays. Coverage is the median share of displayed rays from high tiles. Δ is median paired viewport PSNR change against full CRF 24. Last columns add a hypothetical 500 charged bytes to **every** response on both sides, including six baseline responses. The input trace paths are identical across scenes.

| Measured · M8 · grid | Mean requests | Coverage | Metro saved | Falls saved | Metro Δ dB | Falls Δ dB | Metro +500 B | Falls +500 B |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 4×2 | 79.5 | 96.4% | 17.0% | 10.6% | −0.85 | −0.67 | 14.3% | 9.2% |
| Equal 6×3 | 177.8 | 95.3% | 16.0% | 17.7% | −1.16 | −1.08 | 9.7% | 14.4% |
| 8×4 | 313.8 | 93.5% | 13.7% | 20.8% | −1.63 | −1.54 | 2.5% | 14.9% |
| Tall middle 6×3 | 173.1 | 96.1% | 18.9% | 16.9% | −0.94 | −0.95 | 12.8% | 13.6% |

**Measured · M8.** Median tall-middle bytes were 1,070,810 and 2,131,953.5. Decimal medians average two actual totals. P10/median/P90 savings were 7.9/21.7/26.1% and 5.4/18.0/23.0%. Mean bodies were 1,109,518 and 2,162,587 bytes. At 1,000 extra bytes per response, aggregate savings fall to 6.7% and 10.4%. On Metro, 8×4 actually costs 8.7% more under that assumption. No HTTP header size was measured.

**Measured · M8.** As a concrete viewer, UBCLRB ranked 15th of 30 by cumulative angular travel (332.19° over eight seconds, sample range 126.08°–470.41°). The guarded tall-middle policy requested 38 high plus 106 low media objects, 29 inits and one MPD. Metro transferred **1,041,278 bytes** in the model and Falls **2,133,708**, saving 23.9% and 18.0%. High coverage was 93.57%, dropping to 39.19% on the worst frame. Viewport luma PSNR fell from 41.14 to 39.82 dB on Metro and 38.01 to 36.50 dB on Falls. This trace illustrates typical travel, not median bytes.

### Switching, buffering and quality

| Measured · M9 · tall 6×3 | Median high coverage | Metro saved, aggregate | Falls saved, aggregate | Metro Δ dB | Falls Δ dB |
|---|---:|---:|---:|---:|---:|
| 1 s, 200 ms lead, no guard | 91.7% | 26.4% | 25.1% | −1.56 | −1.71 |
| 1 s, 200 ms lead, 10° guard each side | 96.1% | 18.9% | 16.9% | −0.94 | −0.95 |
| 1 s, 1 s lead, no guard | 76.7% | 25.8% | 24.6% | −3.81 | −3.76 |
| 2 s, 200 ms lead, guarded | 86.6% | 30.2% | 37.0% | −2.33 | −2.41 |
| 1 s, hindsight union | 100% | 17.3% | 14.4% | +0.06 | +0.03 |
| 1 s, guarded high + separate full low sphere | 96.1% | 24.1% | 22.5% | −1.59 | −1.53 |

**Measured · M9.** For the guarded 1 s dual case, median worst-frame coverage was just 52.1%. Only one trace per scene used fewer bytes and outscored full CRF 24, by less than 0.1 dB. Against the cheaper full CRF 26 the guarded tiles gained a median 0.20/0.21 dB but consumed 9.4%/16.6% more bytes in aggregate. Just **1/30 Metro and 0/30 Falls** replays used fewer bytes and scored higher than that cheaper control on the same trace. Switching full CRF 24 to 26 alone saved 25.9%/28.7% for median viewport losses of 1.14/1.19 dB.

**Measured · M9.** I also charged both qualities whenever the guarded assignment missed a high tile touched later in the segment. Keeping all original purchases and adding these high objects plus any new init cost a median five upgrades, mean 128,512/278,786 extra bytes. Aggregate savings dropped to **9.5%/6.1%**, or **3.2%/2.8%** with 500 extra bytes per response. Four Metro and seven Falls traces now exceeded the full-frame body budget. No credit for improved display quality was assumed.

**Inferred · C26.** The hindsight row estimates the cost of full sampled coverage under this geometry with advance knowledge. It is not a deployable predictor. Saving bytes by leaving the learner in the low layer during a head turn can be unacceptable. A late replacement may require fetching from the last refresh, decoding forward and discarding already displayed frames. Test against the actual lower rungs a viewer would have chosen. Two clips and the same 30 movements cannot support a population confidence interval.

**Measured · M2–M13.** The [reproduction scripts](tiling-overhead-reproduce.md) include source hashes and retrieval, encoding, box and header accounting, projection and replay. Results include [storage](tiling-overhead-storage.csv), [fragment control](tiling-overhead-fragments.csv), [each object](tiling-overhead-objects.json), [2,880 replays](tiling-overhead-viewers.csv), [96 summaries](tiling-overhead-summary.csv) and [late upgrades](tiling-overhead-repairs.csv). The scripts are in Markdown code blocks.

## 5. How to ship one normal compositor frame

**Sourced · S16–S18.** Meta's 15 December 2026 sample calls ExoPlayer's `setVideoSurface` on an equirectangular panel with up/down stereo. Media3 uses platform decoders by default. The inspected default selector makes a video-track selection, and its DASH period constructs sample streams for selected groups.

**Measured · M10.** An automatic route from independent DASH tile tracks to a merged HEVC panorama in this stack was **not found in 4 searches**. On 18 December 2026 I checked Meta's sample, Media3's default selector, DASH period and DASH manifest parser separately for `OMAF`, `hvt1`, `hvc2`, `tileagg` and tile merging (S16, S18). This is limited code evidence. I did not run a headset decoder.

**Inferred · C8.** Put the tile selector and assembler before MediaCodec, for example behind a custom Media3 MediaSource/SampleStream or a local remuxer that exposes one continuous fragmented MP4. The headset fetches signed tile objects directly. Merge compressed slices at equal decode timestamps into a single ordinary equirectangular picture with stable dimensions. Preserve presentation timestamps, projection, stereo metadata and audio timing. Supply a complete low or high tile for every location. A server doing the assembly instead must deliver and meter a personalized response, reconcile upstream reads separately and absorb cache fragmentation. Neither design reduces the number of pixels in a same-raster decode.

| Tool or design | Sourced mechanism | Inferred decision for this track |
|---|---|---|
| HEVC MCTS, S1, S2, S11, S12 | Encode a common grid, independently decodable slices and motion margins. GPAC splits tile tracks, then `tileagg` combines compatible tracks into one HEVC stream. The HEVC tile base track carries configuration or metadata. | **C9.** Preferred experiment. That base track is not a low-resolution picture. Require compatible VPS/SPS/PPS parameter sets, same decoded picture order and references, same bit depth and timing, aligned refresh, correct slice addresses and disabled cross-edge filtering. |
| Independent crops and extractors, S2, S10, S11 | GPAC `hevcmerge` rewrites picture and slice syntax. Its v26.07.0 PPS writer sets a loop-filter flag to 1 after the grid. A 2019 OMAF prototype resolved extractors for one decoder and used GLSL to unpack regions. | **C10.** Do not concatenate MP4s or arbitrary NAL units. A standalone crop may use padded references that become real neighbors when merged. Audit filtering and references, decode and compare mixed-quality boundaries. Avoid rearranged atlases requiring an unpack shader. |
| VVC subpictures, S2, S6 | Treat a subpicture as a picture for prediction, signal loop filtering separately and use boundary padding. Compatible subpictures can be placed by mapping IDs in parameter sets. Under constraints, one picture can mix refresh subpictures and ordinary trailing subpictures. | **C11.** This simplifies selective refresh and merging. Still coordinate parameter sets, reference state and timing. Require a demonstrated Quest path at the target profile and raster before adopting it. |
| AV1 large-scale tile, S7, S15 | §7.3 uses a tile-list OBU, frame and sequence syntax, and externally supplied anchor frames. Tile-list decoding is optional for decoder conformance. SVT's ordinary tile row/column settings are log2 counts. | **C12.** Ordinary AV1 playback or parallel tiling is insufficient evidence. Require a working tile-list and anchor API and a correctly arranged output. Budget no savings for this option today. |
| Closed vs open GOP, S8, S14 | An open group can reference earlier decoded pictures. Random-access leading pictures may need prior state. In a constrained VVC resolution-switching test, GOP 32 with random access every 64 pictures saved 8.57% BD-rate over closed, falling to 1.98% at 256 (Table I). | **C13.** Begin with aligned closed IDRs. Use long prediction chains only where references persist. An open-GOP flag alone cannot safely switch arbitrary high and low tiles. The VVC numbers are from non-360 material. |
| Gradual decoding refresh (GDR), S6, S14 | VVC signals recovery at starting picture order count plus `ph_recovery_poc_cnt`. A fresh decoder can need recovery before output. §7.4.2.2 bars GDR NAL units in mixed-type pictures. x265 periodic intra refresh sweeps intra columns. | **C14.** At 30 fps with unit picture-order increments, 15 counts mean 0.5 s of recovery. Budget for it. Do not assume immediate random access, independent mixed GDR and trailing tiles, or equivalent x265 semantics. |
| Low full sphere + details, S9 | ASL360 models independent low and dependent enhancement data, with separate buffers. | **C15.** Buffer a cheap sphere ahead and fetch details late if there is a way to compose them. Our additive test sends full crops. A true scalable residual needs decoder support. A second surface plus rectangular overlays or a repacked texture needs separate validation. Favor exclusive same-raster delivery for the current compositor. |

**Inferred · C16.** Validate the merger before scheduling an 8K catalog. Decode the two intact parent bitstreams as references. Generate checkerboard, seam-crossing, polar and alternating high/low selections at every allowed switch. Compare each decoded crop bit-for-bit to its corresponding parent tile on a reference decoder through the next refresh. Check first-frame availability, level, peak bitrate, buffer limits and timing. Then check the same streams through the Quest surface for missed frames, heat, color, drift and stereo discomfort. Stop on any persistent mismatch.

### Batch settings for the first test

**Measured · M2.** The reproducible byte test used this template for a 24 fps raw reference. For the tall 6×3 grid use width 256, heights 128/512/128, x positions 0 through 1280 in steps of 256 and y positions 0, 128, 640. Pass the calibrated CRF from the storage table. Omit crop for the whole frame. The reproduction file gives the exact commands, including the multitrack DASH remux.

```sh
ffmpeg -f rawvideo -pixel_format yuv420p -s 1536x768 -framerate 24 -i metro.yuv \
  -vf "crop=256:512:512:128" -an -c:v libx265 -preset veryfast -crf 23.78 \
  -x265-params "pools=none:frame-threads=1:wpp=0:log-level=error:info=0:scenecut=0:open-gop=0:keyint=24:min-keyint=24:bframes=3:b-adapt=0" \
  -tag:v hvc1 crop.mp4
```

**Inferred · C17.** For Batch, pin builds and do a per-title sweep. Preserve native frame rate, color and per-eye geometry. Try medium preset, CRF 22/24/26/28 for full frame and high regions, 34/38 for low. Choose by viewport quality and hard moments such as readable labels, then cap peak rate against verified device throughput. For a 30 fps constant-rate mono input the following is an **untested starting anchor**. It writes video only. Mux a single audio track separately.

```sh
ffmpeg -i input.mp4 -map 0:v:0 -an -c:v libx265 -preset medium -crf 24 \
  -x265-params "open-gop=0:keyint=60:min-keyint=60:scenecut=0:bframes=3:b-adapt=0:info=0" \
  -tag:v hvc1 -f dash -seg_duration 2 -use_template 1 -use_timeline 1 full.mpd
```

**Sourced · S11–S14.** x265 documents full-width slices. Kvazaar exposes explicit split positions, tile slices and `frametilemargin`. Its tagged source disables cross-tile filtering and checks coding-unit alignment. The GPAC adaptation guide calls for compatible configurations and recommends varying bitrate. GPAC documents splitting a tiled encode with `:split_tiles` and aggregating it before decoding.

**Inferred · C18.** Keep FFmpeg/x265 for the baseline and cost screen. For the first real merger, add a tile-aware encoder to the test worker. Example candidate for **7680×3840 mono, 24 fps, 8-bit 4:2:0**, one-second switch points, using Kvazaar 2.3.2 syntax. These are unverified trial targets, not measured optimal bitrates. Repeat with 4×2, or replace 24 by 48 for two seconds. Check actual IDR timestamps and all parameter sets before packaging.

```sh
for rate in 40000000 7000000; do
  kvazaar -i input.yuv --input-res 7680x3840 --input-fps 24 \
    --tiles-width-split u6 --tiles-height-split 640,3200 \
    --slices tiles --mv-constraint frametilemargin --no-tmvp \
    --gop 8 --period 24 --no-open-gop --rc-algorithm lambda \
    --bitrate "$rate" -o "$rate.265"
  MP4Box -add "$rate.265:fps=24:split_tiles" -new "$rate.mp4"
done
MP4Box -dash 1000 -profile live -out tiles.mpd 40000000.mp4 7000000.mp4
```

**Inferred · C19.** The targets are per complete sphere. Use one coordinated job per rate, avoid replicating audio and validate one adaptation set per tile with both rates. At other frame rates choose a legal mini-GOP divisor and verify timestamps. Keep the VOD manifest static and test signed URLs and caching. In the crop experiment, a 6×3 grid with two qualities means 36 track encodes but only two spheres of pixels per frame. Merge-compatible encoding can produce both sets of tracks in two full-picture passes. Actual compute depends on threading and preset.

**Measured · M11.** At 7680×3840 the proposed middle band is 2560 pixels high with 640-pixel caps. Six 1280-pixel columns give 18 tiles. At 60 fps the single canvas is 1,769,472,000 luma samples/s. At one-second segmentation, 10 minutes at two qualities makes 21,600 media objects plus 36 inits and a manifest for the independent-track design. A complete exclusive play requests 10,800 media objects versus 300 for a two-second single stream.

**Sourced · S1, S23.** H.265 Tables A.8–9 give level 6.1 limits including 35,651,584 luma samples/picture, 2,139,095,040/s, 20 columns and 22 rows. Separately, a 2026 x265 multirate study reports 30.86% lower serial encoding time at 8K for its ERP-CRC MQ analysis-reuse setup, approximately 0.00 dB BD-WSPSNR change (Table 3).

**Inferred · C20.** Meeting sample and grid limits alone does not validate device playback. Treat analysis reuse as a separate Batch optimization. For top-bottom stereo define grids per eye, pair the same directions, rates and change times, and align the eye boundary to a coding unit. A 7680×3840 packed frame gives 1920 lines per eye, whereas two full 7680×3840 eyes stacked need 58,982,400 luma samples per picture and exceed the stated level 6.1 picture cap. Test the actual packed master. Keep existing browser, offline, 180° and flat paths unchanged. A smaller addressable sphere warrants its own measurement.

## Dated evidence

**Sourced · S0.** The WEXVR brief in this thread, 18 December 2026, supplies the platform, metering model, download rules and recollection of the prior test. The prior settings and comparison files were unavailable. No claim below depends on reconstructing them.

**Sourced.** IDs in the text refer to the following primary sources. Checked 18 December 2026. “Older” marks pre-2025 material. For undated pages the date is a retrieval date. A date on a source-code link identifies its release or snapshot.

| ID | Date | Source and relevant location |
|---|---|---|
| S1 | 13 Jan 2026 | ITU-T [H.265 V11](https://www.itu.int/rec/T-REC-H.265-202601-I/en), [text](https://www.itu.int/rec/dologin_pub.asp?lang=e&id=T-REC-H.265-202601-I!!PDF-E&type=items), §§D.3.30, D.3.43 and Tables A.8–9. Tile independence and level limits. |
| S2 | 27 Mar 2026 defense | A. Zare, [Efficient Video Compression and Streaming Solutions for Immersive Virtual Reality](https://trepo.tuni.fi/handle/10024/234879), [full dissertation](https://trepo.tuni.fi/bitstream/10024/234879/2/978-952-03-4463-4.pdf). §§2–3, pp. 40–48, Tables 4.1–2 and §4.5. Includes older MMSP 2023 (10.1109/MMSP59012.2023.10337725) grid results and summarizes ACM MM 2016 (10.1145/2964284.2967292) in §3.1. These are overlapping studies. |
| S3 | 15 Nov 2025 online | Mohammadi & Sharifkhani, [FlexiTile](https://scientiairanica.sharif.edu/article_24051.html), [manuscript](https://scientiairanica.sharif.edu/article_24051_7299c41ae6ce7f8d78a0aece92e29948.pdf), §§4–4.3. Prediction and allocation assumptions. |
| S4 | 24 Oct 2019 manuscript, older | Jeppsson et al., [Efficient Live and on-Demand Tiled HEVC 360 VR Video Streaming](https://hdl.handle.net/10037/17518), DOI 10.1142/S1793351X19400166, §§3.1.2, 4.2, Tables 4–5. |
| S5 | Nov 2017, older | Gwon et al., [HEVC Encoding Method and Problem Analysis for Independent Tile Decoding](https://koreascience.or.kr/article/JAKO201706749669233.pdf), pp. 770–771, Table 1. Restrictive motion candidate experiment. |
| S6 | 13 Jan 2026 | ITU-T [H.266 V4](https://www.itu.int/rec/T-REC-H.266-202601-I/en), [text](https://www.itu.int/rec/dologin_pub.asp?lang=e&id=T-REC-H.266-202601-I!!PDF-E&type=items), §§7.4.2.2, 7.4.3.4, 7.4.3.8 eq. 76, 8.1. Subpictures and recovery. |
| S7 | 8 Jan 2019, older | AOMedia, [AV1 1.0.0 with Errata 1](https://aomediacodec.github.io/av1-spec/av1-spec.pdf), §§5.12, 7.3.1 and Annex D. |
| S8 | Jun 2021 PCS, older | Skupin et al., [Open GOP Resolution Switching in HTTP Adaptive Streaming with VVC](https://arxiv.org/pdf/2103.06675), Table I and conclusion. |
| S9 | 21 Feb 2026 v2 | Mohammadhosseini et al., [ASL360](https://arxiv.org/pdf/2509.10544), §§II, IV. Layer buffers and simulation. |
| S10 | 23 Apr 2019 v2, older | Podborski et al., [HTML5 MSE Playback of MPEG 360 VR Tiled Streaming](https://arxiv.org/pdf/1903.02971), §§2.5–2.6. Extractors and rendering. |
| S11 | 24 Jul 2026 v26.07.0 | GPAC [release](https://github.com/gpac/gpac/releases/tag/v26.07.0), [hevcmerge.c](https://github.com/gpac/gpac/blob/v26.07.0/src/filters/hevcmerge.c#L149-L252), [tileagg.c](https://github.com/gpac/gpac/blob/v26.07.0/src/filters/tileagg.c). [Adaptation guide](https://wiki.gpac.io/Howtos/dash/HEVC-Tile-based-adaptation-guide/) and [merger options](https://wiki.gpac.io/Filters/hevcmerge/) undated, read 18 Dec 2026. |
| S12 | 17 Sep 2025 v2.3.2 | Kvazaar [options](https://github.com/ultravideo/kvazaar/blob/v2.3.2/README.md), [tile flags](https://github.com/ultravideo/kvazaar/blob/v2.3.2/src/encoder_state-bitstream.c#L526-L549), [constraint checks](https://github.com/ultravideo/kvazaar/blob/v2.3.2/src/cfg.c), [motion search](https://github.com/ultravideo/kvazaar/blob/v2.3.2/src/search_inter.c#L149-L170). |
| S13 | 20 Jun 2026 distribution | FFmpeg [7.1.5 release archive](https://ffmpeg.org/releases/), [DASH muxer](https://github.com/FFmpeg/FFmpeg/blob/n7.1.5/libavformat/dashenc.c#L2140-L2188). [Format manual](https://ffmpeg.org/ffmpeg-formats.html#dash-2) undated, read 18 Dec 2026. |
| S14 | 22 Nov 2024 v4.1, older, and 12 Dec 2026 v4.4 | x265 [release notes](https://x265.readthedocs.io/en/master/releasenotes.html), [CLI options](https://x265.readthedocs.io/en/master/cli.html), rolling manual read 18 Dec 2026. See slices, open-gop, intra-refresh, b-adapt and keyint. |
| S15 | Undated, read 18 Dec 2026 | AOMedia [SVT-AV1 Parameters](https://gitlab.com/AOMediaCodec/SVT-AV1/-/raw/master/Docs/Parameters.md), TileRow and TileCol. |
| S16 | 15 Dec 2026 snapshot | Meta, [MediaPlayerSampleActivity.kt](https://github.com/meta-quest/Meta-Spatial-SDK-Samples/blob/a969b72da007e008eae92e1327130314e16cb7d9/MediaPlayerSample/app/src/main/java/com/meta/spatial/samples/mediaplayersample/MediaPlayerSampleActivity.kt#L351-L370). |
| S17 | 16 Nov and 16 Dec 2026 | Android Developers, [Media3 supported formats](https://developer.android.com/media/media3/exoplayer/supported-formats) and [DASH](https://developer.android.com/media/media3/exoplayer/dash). |
| S18 | 25 Nov 2026 | AndroidX Media3 [1.12.0-rc01 release](https://developer.android.com/jetpack/androidx/releases/media3), [DefaultTrackSelector](https://github.com/androidx/media/blob/1.12.0-rc01/libraries/exoplayer/src/main/java/androidx/media3/exoplayer/trackselection/DefaultTrackSelector.java#L2787-L2808), [DashMediaPeriod](https://github.com/androidx/media/blob/1.12.0-rc01/libraries/exoplayer_dash/src/main/java/androidx/media3/exoplayer/dash/DashMediaPeriod.java), [DashManifestParser](https://github.com/androidx/media/blob/1.12.0-rc01/libraries/exoplayer_dash/src/main/java/androidx/media3/exoplayer/dash/manifest/DashManifestParser.java). Inspection pin only. |
| S19 | 4 Sep and 10 Dec 2026 | Google Cloud [HttpRequest.responseSize](https://docs.cloud.google.com/logging/docs/reference/v2/rest/v2/LogEntry#HttpRequest), [Cloud CDN logging](https://docs.cloud.google.com/cdn/docs/logging), client versus validation and range requests. |
| S20 | 5 Mar 2023, older | Svetlov Artem, [Moscow metro train, Sokolniki interior](https://commons.wikimedia.org/wiki/File:Moscow_metro_train_Sokolniki_interior_shot_on_spherical_camera_2023-03.MP4.webm), CC0 1.0. |
| S21 | 7 Apr 2018, older | Bernard Ladenthin, [Ess-Na-Crub Waterfall](https://commons.wikimedia.org/wiki/File:20180407_132600_Ess-Na-Crub_Waterfall.webm), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), license link checked 18 Dec 2026. Excerpted, scaled, cropped and re-encoded for testing. |
| S22 | 18 Jun 2019, older | Nasrabadi et al., A Taxonomy and Dataset for 360° Videos (10.1145/3304109.3325812), [9 May 2019 preprint](https://arxiv.org/pdf/1905.03823), §§3–5, Table 1. [Trace data and conversion scripts](https://github.com/acmmmsys/2019-360dataset/tree/dc58ddf48d1957767e34183f55d0c8d2e633d8e5) snapshot 15 Apr 2019, older. |
| S23 | 24 Jan 2026 v1 | Premkumar & Herglotz, [Fast Multirate Encoding for 360° Video in OMAF Streaming Workflows](https://arxiv.org/pdf/2601.17568), Table 3. |

## 6. Decision test and open questions

**Measured · M12.** Independent arithmetic checks reconciled every published object sum with its storage row and all 96 summary cases with their 30 underlying replays. The 360 late-upgrade records reconcile to original plus additional bytes. All six remux controls retained their compressed samples. None of these checks tests a hardware decoder.

**Inferred · C28.** The 1–2 week screen covers job configuration, a representative title set, trace replay and log reconciliation. The additional 4–8 weeks assume an existing compatible packager, one experienced media engineer and access to Quest hardware. Allow roughly 1–2 weeks for conforming test tracks, 2–4 for selection and assembly, and 1–2 for device and metering tests. A new codec implementation, custom shader path, production failover and rollout would require separate estimates.

**Inferred · C21.** First recover any old manifest, job spec and object inventory. Compare unique physical bytes at each ladder rung with the bytes from a complete play. Then test at least three representative lessons covering static instruction with fine text, camera motion and frequent side or upward turns. Compare matched full-frame encodes and the current adaptive ladder on the same durations, including abandonment, seeks, head turns and weak Wi-Fi. Randomize order for human tests. Log actual pose, selection deadline, delivered quality, late responses, stalls, time back to sharpness and client bytes. Stratify mono and stereo and keep downloads separate.

**Inferred · C22.** Proposed release gate, not a published threshold. Require at least 15% lower aggregate metered bytes per watched minute at matched task performance and acceptable quality, no regression in stalls or dropped frames, and no missed safety-critical text or visible seams. Measure 95th-percentile recovery after a rapid turn. If only a minority of lessons pass, enable by title. If a channel mostly downloads or the player cannot reliably assemble one picture, keep ordinary DASH.

| Open question | Decision it changes |
|---|---|
| Inferred · C23 · Which exact assets and rates were compared last year? | Distinguishes a codec problem from a ladder, configuration or accounting problem. |
| Inferred · C23 · How much of the allowance is online mono 360, and what does the CDN meter count? | Bounds the monthly saving. If eligible streams are 40% of bytes, even a 20% stream reduction saves only 8% overall. |
| Inferred · C23 · How early must tiles be chosen, and which regions contain must-read information? | Determines guard, refresh interval, prefetch and whether to pin critical tiles high regardless of pose. |
| Inferred · C23 · Can this Quest firmware sustain the merged picture's peak rate and cadence for a whole lesson? | Determines whether a compositor-compatible pilot can graduate. |
| Inferred · C23 · How many online views amortize extra storage and engineering? | Multiply incremental GB-months by storage price and add encoding, requests, engineering and maintenance. Divide by net avoidable delivery cost per play. Allowance relief and cash savings need separate valuations. |

# WEXVR | Reproducing the state-of-the-art checks

[Return to the report](state-of-the-art.md)

**Measured · 2026-12-18.** This file contains four runnable Python programs and the source-search output. The three numerical CSV files are the measured results. The scripts are embedded to keep the report and code together in the repository’s Markdown and CSV formats. Python 3.12.14 and NumPy 2.3.5 were used. The encode test used FFmpeg 7.1.5-0+deb13u1 with libx265 4.1+1-1d117be. External code archives were searched as data only. No raw motion traces, individual responses or video assets are distributed here.

**Inferred · reproduction.** From this folder, the following optional command extracts the four fenced Python listings into a **new** subdirectory. Inspect the programs before running. The first and last can read public, versioned files over HTTPS. The second needs the linked authors’ CSV as input. The third synthesizes its data locally. Store reruns separately to preserve the originals.

```sh
mkdir state-of-the-art-run && python3 - <<'PYTHON'
from pathlib import Path
text = Path("state-of-the-art-methods.md").read_text()
blocks = [x.split("\n```", 1)[0] for x in text.split("\n```py\n")[1:]]
names = ["coverage.py", "ratings.py", "directional.py", "audit.py"]
assert len(blocks) == len(names)
for name, block in zip(names, blocks):
    with (Path("state-of-the-art-run") / name).open("x") as f:
        f.write(block + "\n")
PYTHON
```

## 1. Sampled viewport coverage

**Sourced.** [Mahmoud et al. §III, Fig. 7 · 2026](https://pure.hud.ac.uk/ws/files/140744959/AAM.pdf) describes the study and [Meta device comparison · 2026-10-23](https://developers.meta.com/vr/essentials/compare-devices/) provides the nominal binocular field proxy. [STAV360 poses · 2026-11-12 snapshot](https://github.com/SLG-European-Projects/STAV360/tree/9155f8d1c8786d11e48ccb9dc67cabac9cc8694a/HM_Traces) pins the public data revision.

**Measured.** [Coverage CSV](state-of-the-art-coverage.csv) reports percentages for frames and all-frames-covered segments. Use `python3 coverage.py > coverage.csv` with NumPy installed. An optional argument points at a local HM_Traces directory for the pinned version. The script reads only the uniformly high pattern. It validates timestamps, quaternion-derived headings and completeness. Four incomplete recordings (32, 33, 50 and 32 distinct frames) were excluded. No interpolation is performed.

**Measured.** `yaw` and `rays` are instantaneous decisions using a pose aged by lead_frames and evaluated on the common frames 91–299. Only these rows use that reduced evaluation window. `yaw_hold` checks a 110° horizontal interval. `hold` uses all sampled rays, `linear` extrapolates bounded yaw velocity and `oracle` selects the bin minimizing the maximum angular error using the whole future segment. The latter maximizes completely covered segments for a given width. It need not maximize individual frame hits. All held rows use frames 30–299 at 30 fps. Width is the longitude span of the sharp region. The same width applies at all latitudes.

**Inferred.** This is a projection proxy. A ray grid can miss a narrow unsampled wedge near a pole. Real optical masks, eye-specific projections and fixation can change the outcome. No network time, quality map, decoder queue or individual user identity is inferred from the recordings.

```py
"""Reanalysis of STAV360 all-high traces. Read as text. Output aggregate CSV.
Python 3 + numpy. Optional argument: local directory HM_Traces.
"""
import csv
import io
import sys
from pathlib import Path
from urllib.request import urlopen
import numpy as np

rev = '9155f8d1c8786d11e48ccb9dc67cabac9cc8694a'
base = 'https://raw.githubusercontent.com/SLG-European-Projects/STAV360/' + rev + '/HM_Traces/'
titles = 'FeedTheDucks FootballFreestyling LycabettusSunset MuseumOfTheAncientAgora PiraeusPort TempleOfHephaestus'.split()
def load_trace(user, title):
    f = f'user_{user:04}/{title}_Pattern3_Uniform_High_trackingData.txt'
    if len(sys.argv) > 1:
        path = Path(sys.argv[1]) / f
        if not path.exists():
            path = Path(sys.argv[1]) / f.replace('/', '_')
        raw = path.read_bytes()
    else:
        with urlopen(base+f, timeout=45) as response:
            raw = response.read(200001)
    assert len(raw) < 200001
    rows = {}
    for r in csv.DictReader(io.StringIO(raw.decode()), skipinitialspace=True):
        i = int(r['VideoFrame'])
        assert abs(float(r['VideoTime'])-i/30) <= .005
        rows[i] = [float(r[k]) for k in ('HeadYaw','HeadQuatW','HeadQuatX','HeadQuatY','HeadQuatZ')]
    if all(i in rows for i in range(1,300)):
        return np.array([rows[max(i,1)] for i in range(300)])  # index zero not used
    print('Excluded incomplete trace for', title, len(rows), 'frames', file=sys.stderr)

def signed(a):
    return (a+180)%360-180
def bin45(a):
    return (np.floor(a/45+.5).astype(int)%8)
def rotated_yaws(q):
    # Symmetric rectilinear proxy, not lens distortion. Rays include all four edges.
    xg, yg = np.meshgrid(np.linspace(-1,1,19)*np.tan(np.deg2rad(55)),
            np.linspace(-1,1,17)*np.tan(np.deg2rad(48)))
    u, v = xg.ravel(), yg.ravel()
    w,x,y,z = (q / np.linalg.norm(q,axis=1)[:,None]).T[:,:,None]
    xx = (1-2*(y*y+z*z))*u + 2*(x*y-w*z)*v + 2*(x*z+w*y)
    zz = 2*(x*z-w*y)*u + 2*(y*z+w*x)*v + (1-2*(x*x+y*y))
    return np.rad2deg(np.arctan2(xx,zz))

series = [(title,t) for title in titles for n in range(1,28) if (t:=load_trace(n,title)) is not None]
poses = np.array([t[:,0] for _,t in series])
radii = []
for title,t in series:
    angles = rotated_yaws(t[:,1:])
    assert np.max(np.abs(signed(angles[:,angles.shape[1]//2]-t[:,0]))) < .1
    # Furthest sample in degrees from each of the eight allowed band centers.
    radii.append(np.stack([np.abs(signed(angles - a)).max(axis=1) for a in range(0,360,45)],axis=1))
radii = np.array(radii)
out = csv.writer(sys.stdout, lineterminator='\n')
out.writerow('method,width_deg,hold_frames,lead_frames,traces,frames,covered,frame_pct,segments,whole,whole_pct'.split(','))
def report(name, width, span, lag, errors):
    ok = errors <= width/2
    all_ok = ok.all(axis=2)
    out.writerow([name,width,span,lag,len(series),ok.size,ok.sum(),round(ok.mean()*100,3),
                  all_ok.size,all_ok.sum(),round(all_ok.mean()*100,3)])

# Per-frame decisions on the same frames at all lags. Yaw-only approximation first.
for lag in (0,6,15,30,60,90):
    t = np.arange(91,300)
    ix = bin45(poses[:,t-lag])
    report('yaw',180,1,lag,(np.abs(signed(poses[:,t]-45*ix))+55)[:,:,None])
    report('rays',180,1,lag,np.take_along_axis(radii[:,t],ix[:,:,None],axis=2))

# Use only complete segments from second 1 through second 10. Point-in-time choices.
for span,lag in [(30,15),(15,6),(6,3)]:
    t = np.arange(30,300,span)
    current = poses[:,t-lag]
    speed = np.clip(signed(current-poses[:,t-lag-6])/.2,-90,90)
    projected = current + speed*(lag+(span-1)/2)/30
    angles = radii[:,30:].reshape(len(series),len(t),span,8)
    oracle = angles.max(axis=2).argmin(axis=2)
    methods = [('hold',bin45(current)), ('linear',bin45(projected)), ('oracle',oracle)]
    if span==30:
        simple = np.abs(signed(poses[:,30:].reshape(len(series),len(t),span)-bin45(current)[:,:,None]*45))+55
        report('yaw_hold',180,span,lag,simple)
    for name,idx in methods:
        error = np.take_along_axis(angles,idx[:,:,None,None],axis=3)[:,:,:,0]
        for width in (180,225,270,315,360):
            report(name,width,span,lag,error)
```

## 2. Subjective ratings

**Sourced.** Use [STAV360 ratings · 2026-11-12 snapshot](https://github.com/SLG-European-Projects/STAV360/blob/9155f8d1c8786d11e48ccb9dc67cabac9cc8694a/Raw_Ratings.csv) from the same revision. The study is described in [Mahmoud et al. §III, Fig. 7 · 2026](https://pure.hud.ac.uk/ws/files/140744959/AAM.pdf).

**Measured.** [Paired ratings CSV](state-of-the-art-ratings.csv) contains both comparison groups with the denominator and pairwise sign counts. Run `python3 ratings.py Raw_Ratings.csv > ratings.csv`. The input hash normalizes CRLF to LF. Each complete participant and video pair has equal weight within a comparison. These descriptive differences do not estimate statistical equivalence.

```py
"""Descriptive reanalysis for WEXVR (2026-12-18). Standard library only.

Source: Mahmoud et al., STAV360, commit 9155f8d (2026-11-12).
https://github.com/SLG-European-Projects/STAV360/blob/9155f8d1c8786d11e48ccb9dc67cabac9cc8694a/Raw_Ratings.csv
Study: https://doi.org/10.1109/TMM.2026.3668490 (2026), Section III.

Save the linked raw CSV locally, then run
python3 ratings.py Raw_Ratings.csv > ratings.csv

Pair the same viewer and clip. Omit missing values for each comparison.
Use raw 1–5 judgments. The paper uses rescaled z-scores for its MOS.
Observations repeat viewers and clips. This script makes no independence
assumption and conducts no significance or equivalence test.
"""
import csv
import hashlib
import io
import sys
from pathlib import Path
from statistics import mean

EXPECTED = "19e171b0704287f1492ebb2cff505ed5ea0c1f538c3972524117358b57646ead"
baseline = "Pattern3_Uniform_High"
contents = Path(sys.argv[1]).read_bytes().replace(b"\r\n", b"\n")
if hashlib.sha256(contents).hexdigest() != EXPECTED:
    raise SystemExit("Input differs from the cited version. Check the linked file.")
data = {}
for row in csv.DictReader(io.StringIO(contents.decode("utf-8"))):
    pair = data.setdefault((row["user"], row["video_title"]), {})
    if row["rating"]:
        pair[row["video_tiling_pattern"]] = float(row["rating"])

writer = csv.writer(sys.stdout, lineterminator="\n")
writer.writerow(["pattern", "reference", "possible_pairs", "complete_pairs", "mean_raw",
                 "reference_mean_raw", "mean_paired_delta", "lower", "equal", "higher"])
for pattern in ("Pattern6_Center12", "Pattern10_Checkerboard12"):
    pairs = [p for p in data.values() if pattern in p and baseline in p]
    deltas = [p[pattern] - p[baseline] for p in pairs]
    writer.writerow([pattern, baseline, len(data), len(pairs),
            round(mean(p[pattern] for p in pairs), 4),
            round(mean(p[baseline] for p in pairs), 4), round(mean(deltas), 4),
            sum(x < 0 for x in deltas), deltas.count(0), sum(x > 0 for x in deltas)])
```

## 3. Directional HEVC and DASH test

**Sourced.** The filters are documented in [FFmpeg addroi · accessed 2026-12-18](https://ffmpeg.org/ffmpeg-filters.html#addroi) and [FFmpeg v360 · accessed 2026-12-18](https://ffmpeg.org/ffmpeg-filters.html#v360). The wrapper logic is visible in [FFmpeg libx265 · 2026-12-17 source build](https://ffmpeg.org/doxygen/trunk/libx265_8c_source.html#l00642). That source snapshot is newer than the tested binary.

**Measured.** [DASH video bytes and quality CSV](state-of-the-art-hevc.csv). Run `python3 directional.py > hevc.csv` in a writable directory. It emits three-second 1536×768 8-bit 4:2:0 generated patterns at 30 fps with and without seeded temporal noise. No external clips are needed. It encodes one direction only. Uniform is CRF 26. Directional renditions use CRF 25 and 26 with the same preset and adaptive quantization. Each side outside the front band gets a positive quantization offset. One-second, half-second and fifth-second cuts have 30, 15 and 6 frames per closed GOP. The FFmpeg DASH muxer produces 3, 6 or 15 segments and one initialization object per trial.

**Measured.** For each view the script reopens DASH, resets presentation timestamps to the same frame indices as the lossless source and projects both to 512×400 at 110°×96° with bilinear sampling. PSNR is 10 log10 of 255 squared divided by the mean of the 90 reported per-frame luma mean squared errors. Inputs printed by the filter have finite precision. ΔdB is candidate minus the same scene’s full-width 1 s control. Positive byte saving is 100 × (1 − candidate/control). All variant totals include the initialization object and video media files only. MPD, requests, headers, audio, retries and transport are excluded.

**Inferred.** These synthetic patterns have no natural camera motion, real pole geometry, stereo detail or WEXVR production texture. Different FFmpeg and encoder builds can change bytes. This test isolates encoding plus packaging tradeoffs. It cannot justify extrapolating to an 8K bitrate or a viewing-quality threshold.

```py
"""Reproduce WEXVR state-of-the-art directional HEVC sanity check.
No network or input files. Python 3 + FFmpeg with libx265, DASH and v360.
Run in an empty directory. Prints CSV to stdout. Scratch data is ephemeral.
"""
from pathlib import Path
from tempfile import TemporaryDirectory
from subprocess import run
import csv
import sys
import re
import math

def ff(*args):
    p = run(['ffmpeg', '-nostdin', '-hide_banner', '-loglevel', 'warning',
             '-filter_threads', '1', '-filter_complex_threads', '1', *args],
            capture_output=True, text=True)
    if p.returncode:
        raise RuntimeError(p.stderr)
    if 'skipping ROI' in p.stderr or 'ROI' in p.stderr:
        raise RuntimeError('check AQ')

def score(original, mpd, yaw, log):
    f = f'settb=1/30,setpts=N,v360=input=e:output=flat:yaw={yaw}:h_fov=110:v_fov=96:w=512:h=400:interp=line'
    graph = f'[0:v]{f}[orig];[1:v]{f}[enc];[enc][orig]psnr=stats_file={log}:shortest=1'
    ff('-i', str(original), '-i', str(mpd), '-filter_complex', graph, '-f', 'null', '-')
    mses = [float(s) for s in re.findall(r'mse_y:([.0-9]+)', log.read_text())]
    assert len(mses) == 90, (len(mses), log.read_text()[:200])
    return round(10 * math.log10(255**2 / (sum(mses)/len(mses))), 3)

def trial(d, scene, noise):
    original = d/'ref.mkv'
    ff('-f', 'lavfi', '-i', 'testsrc2=s=1536x768:r=30:d=3'+noise,
       '-c:v', 'ffv1', '-threads', '2', str(original))
    for g, width, crf in [(g,w,q) for g in (30,15,6) for w in (360,180,270)
            for q in ([26] if w == 360 else [25,26])]:
        side = (360-width)*1536//720
        offset = ','.join(f'addroi=x={x}:y=0:w={side}:h=768:qoffset=1/6' for x in (0,1536-side))
        params = f'pools=none:frame-threads=1:aq-mode=2:keyint={g}:min-keyint={g}:scenecut=0:open-gop=0:log-level=warning'
        name = f'{g}-{width}-'
        dest = d/(name+str(crf))
        dest.mkdir()
        mpd = dest/'index.mpd'
        ff('-i', str(original), '-vf', offset if side else 'null',
           '-c:v', 'libx265', '-preset', 'veryfast', '-crf', str(crf),
           '-x265-params', params, '-f', 'dash', '-seg_duration', str(g/30),
           '-use_template', '1', '-use_timeline', '0', str(mpd))
        parts = sorted(dest.glob('chunk-*.m4s'))
        assert len(parts)==90//g
        lens = [x.stat().st_size for x in parts]
        init = next(dest.glob('init-*.m4s')).stat().st_size
        values = [score(original,mpd,y,d/f'score{y}.log') for y in [0,45,135]]
        out.writerow([scene,width,crf,g/30,len(parts),init,sum(lens),init+sum(lens),*values])
        sys.stdout.flush()

out = csv.writer(sys.stdout, lineterminator='\n')
out.writerow(['scene','width_deg','crf','gop_s','chunks','init_B','chunks_B','video_B','Y0_dB','Y45_dB','Y135_dB'])
for scene, noise in [('pattern',''),('grain',',noise=alls=12:allf=t+u:all_seed=42')]:
    with TemporaryDirectory(dir='.') as temp:
        trial(Path(temp),scene,noise)
```

## 4. Explicit tile support in public player sources

**Sourced.** The versions were selected from [Media3 release history · 2026-11-25](https://developer.android.com/jetpack/androidx/releases/media3) and [Spatial SDK repository · 2026-11-03](https://repo.maven.apache.org/maven2/com/meta/spatial/meta-spatial-sdk/maven-metadata.xml). The dated source archive URLs are listed with the audit output below. Run `python3 audit.py > audit.txt`.

**Measured.** The searches process Java and Kotlin entries in memory. Counts include repeated files in separate versions. The five expressions search the combined corpus. A text search can miss unexamined modules, compiled or vendor-specific code and alternative terminology.

```py
#!/usr/bin/env python3
"""Read only official AndroidX/Meta public sources as ZIP data. No dependencies.

Run python3 audit.py > audit.txt
Output is deterministic for fixed upstream bytes. This is a bounded text search,
not an SDK/runtime feature test. Every search scans the combined corpus.
"""
from concurrent.futures import ThreadPoolExecutor
from hashlib import sha256
from io import BytesIO
from re import IGNORECASE, compile as regex
from urllib.request import urlopen
from zipfile import ZipFile

patterns = [
    r"urn:mpeg:dash:srd|spatial relationship description",
    r"\bomaf\b|omnidirectional media format",
    r"rwpk|region.wise packing",
    r"srqr|spherical.region.quality|2dqr",
    r"hvt1|hvc2|hev2|extractor track|motion.constrained tile",
]
inputs = []
for version, date in [("1.11.1", "2026-09-10"), ("1.12.0-rc01", "2026-11-25")]:
    for module in ("exoplayer-dash", "exoplayer", "extractor", "container", "transformer", "common", "effect"):
        artifact = "media3-" + module
        base = "https://dl.google.com/dl/android/maven2/androidx/media3"
        inputs.append((date, f"{base}/{artifact}/{version}/{artifact}-{version}-sources.jar", "androidx/"))
for suffix in ("", "-toolkit", "-vr"):
    artifact = "meta-spatial-sdk" + suffix
    base = "https://repo.maven.apache.org/maven2/com/meta/spatial"
    inputs.append(("2026-11-03", f"{base}/{artifact}/0.15.0/{artifact}-0.15.0-sources.jar", "com/"))


def read(item):
    date, url, prefix = item
    with urlopen(url, timeout=45) as response:
        data = response.read()
    with ZipFile(BytesIO(data)) as archive:
        files = {
            path: archive.read(path).decode("utf-8", "replace")
            for path in archive.namelist()
            if path.startswith(prefix) and path.endswith((".java", ".kt"))
        }
    if not files:
        raise ValueError(url)
    return f"{date}  {sha256(data).hexdigest()}  {len(files):4}  {url}", files


print("Sourced release dates, measured SHA-256 and source-file counts, official URLs")
corpus = []
with ThreadPoolExecutor(max_workers=5) as pool:
    for record, files in pool.map(read, inputs):
        print(record)
        corpus.extend(files.items())
print(f"\nMeasured  {len(corpus)} Java/Kotlin file entries, including separate versions.")
for n, pattern in enumerate(patterns, 1):
    query = regex(pattern, IGNORECASE)
    matches = [name for name, content in corpus if query.search(content)]
    print(f"Measured search {n}   {len(matches)} matching files   {pattern}")
    for name in matches:
        print(" ", name)
```

### Audit output · 2026-12-18

```text
Sourced release dates, measured SHA-256 and source-file counts, official URLs
2026-09-10  db452698d05cd7fcf3f9e35ae38fb7cc68eeeef4c5bc08901d1accd237a46c7f    31  https://dl.google.com/dl/android/maven2/androidx/media3/media3-exoplayer-dash/1.11.1/media3-exoplayer-dash-1.11.1-sources.jar
2026-09-10  a13b3e52cf278f147020d9b98f29ebd5a19e1dc0798f02595c6849291eb33233   352  https://dl.google.com/dl/android/maven2/androidx/media3/media3-exoplayer/1.11.1/media3-exoplayer-1.11.1-sources.jar
2026-09-10  547129d7df7ef9cc3d2622036d3880ab205e5fe3241095049b39c6632c64bc4a   280  https://dl.google.com/dl/android/maven2/androidx/media3/media3-extractor/1.11.1/media3-extractor-1.11.1-sources.jar
2026-09-10  655d0a470126610cceeec1122665d87b041d36942be4eaaab1e01ceb4504fdbd    16  https://dl.google.com/dl/android/maven2/androidx/media3/media3-container/1.11.1/media3-container-1.11.1-sources.jar
2026-09-10  876a3b2ab33638fdef57d085afdbb63b110b8d8c2ba970e9c32ff25589d0e446    96  https://dl.google.com/dl/android/maven2/androidx/media3/media3-transformer/1.11.1/media3-transformer-1.11.1-sources.jar
2026-09-10  c9a67ff8d485c9aeb77229a53ae91e39acdf9f591c9c8aff358307a4da031f21   158  https://dl.google.com/dl/android/maven2/androidx/media3/media3-common/1.11.1/media3-common-1.11.1-sources.jar
2026-09-10  a452414ffe8dbc89bf7958120694e061603babb919517b13b79849a01a91685d   112  https://dl.google.com/dl/android/maven2/androidx/media3/media3-effect/1.11.1/media3-effect-1.11.1-sources.jar
2026-11-25  7a9b999b40a7326c563b149a26d615f4b83383b1cae6a490e8c132719caab0a9    36  https://dl.google.com/dl/android/maven2/androidx/media3/media3-exoplayer-dash/1.12.0-rc01/media3-exoplayer-dash-1.12.0-rc01-sources.jar
2026-11-25  0591b3c3cc750267b208d5f43e2291932dc4391bad224edc9924cb7725ef24e8   357  https://dl.google.com/dl/android/maven2/androidx/media3/media3-exoplayer/1.12.0-rc01/media3-exoplayer-1.12.0-rc01-sources.jar
2026-11-25  f982b8fb8897e49d198793a7d2ec75f06491d96c165956eb7e9c5d71d5434fac   281  https://dl.google.com/dl/android/maven2/androidx/media3/media3-extractor/1.12.0-rc01/media3-extractor-1.12.0-rc01-sources.jar
2026-11-25  9a1b08e173f923052bb75c90de4385b4967b4d2e89ee65f3f3f93984b1a94cf4    18  https://dl.google.com/dl/android/maven2/androidx/media3/media3-container/1.12.0-rc01/media3-container-1.12.0-rc01-sources.jar
2026-11-25  5b407513b1d89b435936579d6ff64cbaf8bac89f8ff5aec91cdcba1002e219bd   118  https://dl.google.com/dl/android/maven2/androidx/media3/media3-transformer/1.12.0-rc01/media3-transformer-1.12.0-rc01-sources.jar
2026-11-25  a55a1b1822fe80117ce089fed401ba95b8beaa28db01332f32b6edc6ad3c7e72   167  https://dl.google.com/dl/android/maven2/androidx/media3/media3-common/1.12.0-rc01/media3-common-1.12.0-rc01-sources.jar
2026-11-25  245aa0d5b3bb8792ef65f8c669e00671e0a85da8e1943949f203ced719db6cd8   112  https://dl.google.com/dl/android/maven2/androidx/media3/media3-effect/1.12.0-rc01/media3-effect-1.12.0-rc01-sources.jar
2026-11-03  4c952dca1a21302827f68270f161066291e013c1d820ff65647a0621b69a69b4   116  https://repo.maven.apache.org/maven2/com/meta/spatial/meta-spatial-sdk/0.15.0/meta-spatial-sdk-0.15.0-sources.jar
2026-11-03  de98e440056be097a5a6affa1c2a565905879fe3fb3df983bb4295c488a199db   110  https://repo.maven.apache.org/maven2/com/meta/spatial/meta-spatial-sdk-toolkit/0.15.0/meta-spatial-sdk-toolkit-0.15.0-sources.jar
2026-11-03  cbf5114a70ce2ec894ccc7069783142f2614bb3ba0c2bf80ceaf81a46ec3a14b     5  https://repo.maven.apache.org/maven2/com/meta/spatial/meta-spatial-sdk-vr/0.15.0/meta-spatial-sdk-vr-0.15.0-sources.jar

Measured  2365 Java/Kotlin file entries, including separate versions.
Measured search 1   0 matching files   urn:mpeg:dash:srd|spatial relationship description
Measured search 2   0 matching files   \bomaf\b|omnidirectional media format
Measured search 3   0 matching files   rwpk|region.wise packing
Measured search 4   0 matching files   srqr|spherical.region.quality|2dqr
Measured search 5   0 matching files   hvt1|hvc2|hev2|extractor track|motion.constrained tile
```

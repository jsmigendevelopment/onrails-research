# New ideas | Reproduce the tests

**Measured.** Run date 2026-12-18 UTC. Python 3.12.14, NumPy 2.3.5, FFmpeg 7.1.5-0+deb13u1 and x265 4.1+1-1d117be on Linux. Single encoder thread, x265 veryfast, 8-bit YUV 4:2:0. Stereo results were repeated independently with the same encoder and data. All five stereo result rows matched exactly. This check covers the recorded metrics only. These are file tests. The machine did not run the WEXVR app.

**Sourced.** [three.js mono player](https://threejs.org/examples/webgl_video_panorama_equirectangular.html) and [stereo player](https://threejs.org/examples/webxr_vr_video.html), undated examples read 2026-12-18. The stereo example uses left and right halves. Older repository history shows [pano.webm, 2014-05-15](https://github.com/mrdoob/three.js/commit/6f2ec7584e5a6463bf5f99b1a521f16cad432d65) and [MaryOculus.webm, 2015-03-16](https://github.com/mrdoob/three.js/commit/d8eb1834450ddc67aadbcb913a4bfd16cadd9143). The latter example credits pedrofe and the Mery Project. [FFmpeg x265 wrapper, 2025-08-22](https://ffmpeg.org/doxygen/7.1/libx265_8c_source.html#l00577) explains the offset scaling.

**Measured.** Both clips were pre-compressed VP8. The mono clip is 1920×1080 at 25 fps. The test rescales it to 1920×960. The stereo render is 2048×1024 at 24 fps. Each stored eye remains a 1024 square, repacked vertically without rectifying angular geometry. In both clips a single rectangle covers the full four seconds. Mono x = 960–1919, y = 160–799. Stereo x = 256–767, y = 160–863 in each eye. Luma error is pooled over space, time and eyes before conversion to PSNR with peak 255. The worst-eye column uses the lower of the two pooled inside scores. There is no spherical weighting in these numbers.

**Measured.** The fixed-CRF runs differ only in the region offsets. Each matched run selects the nearest measured byte count of the baseline and six binary-search trials, then encodes once more at that CRF. The initialization and two fragments are concatenated for decoding. The MPD is separate. The paired differences can be checked in [the report](new-ideas.md) and [machine-readable data](new-ideas-encodes.csv).

**Inferred.** Reproduce in an empty working directory with the tools above. Save the first Python block as plate.py and the second as calc.py. These scripts run locally. The official samples are data only. If either checksum changes, inspect the new asset before using it. The video files are not distributed with the report. Different builds may change the numbers.

```sh
curl --fail --show-error --location https://threejs.org/examples/textures/pano.webm --output pano.webm
curl --fail --show-error --location https://threejs.org/examples/textures/MaryOculus.webm --output MaryOculus.webm
python3 plate.py > new-ideas-encodes.csv
python3 calc.py
```

## Encoder and scorer

```py
"""Fixed rectangular HEVC ROI experiment. Uses only the two local, hash-checked data files."""
import csv, hashlib, math, subprocess, tempfile, sys
from pathlib import Path
import numpy as np

inputs = [
  ('pano.webm','60644e17ee7e2535ed589cc36cb5579aee5159d31bb5145bb6d42459062a9e0d',
  'scale=1920:960:flags=lanczos',1920,960,25,1,960,160),
  ('MaryOculus.webm','6bf629022364df6bea30669b6ee2ee10acdd8c5e025d891956bb11aab92dbe52',
  'stereo3d=sbsl:abl',1024,1024,24,2,256,160)
]
def ff(*args):
  return subprocess.check_output(['ffmpeg','-nostdin','-v','error','-y',*map(str,args)])

def test(name,digest,filt,w,h,fps,eyes,left,margin):
  assert hashlib.sha256(Path(name).read_bytes()).hexdigest()==digest
  H,frames=h*eyes,fps*4
  raw=['-f','rawvideo','-s',f'{w}x{H}','-r',str(fps),'-pix_fmt','yuv420p']
  with tempfile.TemporaryDirectory(dir='.') as folder:
    d=Path(folder)
    source=d/'in.yuv'
    ff('-i',name,'-an','-vf',filt+',setsar=1','-frames:v',frames,'-pix_fmt','yuv420p','-f','rawvideo',source)
    assert source.stat().st_size==frames*w*H*3//2
    def luma(path):
      data=np.memmap(path,'uint8','r',shape=(frames,H*3//2,w))
      return data[:,:H,:].reshape(frames,eyes,h,w)
    ref=luma(source)
    mask=np.zeros((h,w),dtype=bool)
    mask[margin:h-margin,left:left+w//2]=True
    def encode(mode,crf,dq=0,score=True):
      vf=['null']
      if dq:
        for e in range(eyes):
          vf.append(f'addroi=x={left}:y={margin+e*h}:w={w//2}:h={h-2*margin}:qoffset=0')
        vf.append(f'addroi=x=0:y=0:w={w}:h={H}:qoffset={dq}/51')
      params=('aq-mode=2:qg-size=16:open-gop=0:scenecut=0:pools=none:frame-threads=1:'
          f'wpp=0:log-level=error:keyint={fps*2}:min-keyint={fps*2}')
      ff(*raw,'-i',source,'-vf',','.join(vf),'-c:v','libx265','-preset','veryfast','-crf',crf,
       '-x265-params',params,'-f','dash','-seg_duration',2,'-use_template',1,'-use_timeline',1,d/'v.mpd')
      segs=sorted(d.glob('chunk-*.m4s'))
      assert len(segs)==2
      pieces=[next(d.glob('init-*.m4s'))]+segs
      sizes=[f.stat().st_size for f in pieces]
      total=sum(sizes)
      if not score:
        return total
      packed=d/'one.mp4'
      packed.write_bytes(b''.join(p.read_bytes() for p in pieces))
      ff('-i',packed,'-pix_fmt','yuv420p','-f','rawvideo',d/'out.yuv')
      dec=luma(d/'out.yuv')
      se=np.zeros((eyes,h,w),np.float64)
      for i in range(frames):
        se+=(ref[i].astype(np.float32)-dec[i])**2
      def psnr(mse):
        return round(10*math.log10(255**2*frames/mse),3)
      return dict(clip=name,mode=mode,crf=crf,offset=dq,mpd=(d/'v.mpd').stat().st_size,
            init=sizes[0],s1=sizes[1],s2=sizes[2],video_bytes=total,
            inside_y=psnr(se[:,mask].mean()),outside_y=psnr(se[:,~mask].mean()),
            worst_eye_inside_y=min(psnr(v[mask].mean()) for v in se),frame_y=psnr(se.mean()))
    base=encode('base',26)
    yield base
    for off in [3,6]:
      region=encode('map'+str(off),26,off)
      yield region
      choices={26:base['video_bytes']}
      lo,hi=26,36
      for i in range(6):
        mid=round((lo+hi)*.5,3)
        choices[mid]=encode('grid',mid,score=False)
        if choices[mid]>region['video_bytes']:
          lo=mid
        else:
          hi=mid
      pick=min(choices,key=lambda x:abs(choices[x]-region['video_bytes']))
      yield encode('match'+str(off),pick)

if __name__=='__main__':
  writer=None
  for config in inputs:
    for result in test(*config):
      if writer is None:
        writer=csv.DictWriter(sys.stdout,list(result),lineterminator='\n')
        writer.writeheader()
      writer.writerow(result)
      sys.stdout.flush()
```

## Scenario calculator

**Inferred.** These are transparent inputs for sensitivity tests. Replace them with WEXVR observations. Decimal MB and GB are used throughout.

```py
"""Arithmetic only. Set assumptions below. 1 MB = 1e6 bytes."""
from csv import DictReader
from pathlib import Path

with Path('new-ideas-encodes.csv').open() as f:
    data={(r['clip'],r['mode']):r for r in DictReader(f)}
for name in ['pano.webm','MaryOculus.webm']:
    b=data[name,'base']
    for n in ['3','6']:
        r=data[name,'map'+n]
        u=data[name,'match'+n]
        def show(metric, a, b):
            return round(float(a[metric])-float(b[metric]),3)
        def delta(metric,a,b):
            return 100*(float(a[metric])/float(b[metric])-1)
        def err(a,k):
            return 10**(-float(a[k+'_y'])/10)
        win=err(u,'inside')-err(r,'inside')
        loss=err(r,'outside')-err(u,'outside')
        assert win>0 and loss>0
        print(name,n,'saving %, vs matched bytes %, inside/outside dB vs base, same vs matched, break-even %')
        print(round(-delta('video_bytes',r,b),2),round(delta('video_bytes',r,u),2),
              *[show(k,r,x) for x in (b,u) for k in ('inside_y','outside_y')],round(100*loss/(win+loss),2))
        print('stored base+map bytes',int(b['video_bytes'])+int(r['video_bytes']),'selected map bytes',r['video_bytes'])
# Forecast inputs are deliberately hypothetical.
seconds,mbps,video_share=600,50,0.98
video=seconds*mbps/8
for share in [.4,.8]:
    for saving in [.08,.16]:
        print('eligible, video saving, all-byte saving %, MB saved',share,saving,
              round(100*share*saving*video_share,3),round(video*share*saving,2))
for on in [0,.5,.8,1]:
    print('mapped fraction, net % if 14% cheaper mapped segments, 1% cost on entire title',
          on,round(100*(on*.14-.01),2))
# 10 decisions, three equally large alternatives, a prefix is reused when correct.
nodes,k,prefix,prob=10,3,2,.8
one=mbps*prefix/8
for policy,waste in [('commit',0),('predict-one',1-prob),('fetch-all',k-1)]:
    extra=nodes*one*waste
    print(policy,'MB wasted, total, saving vs all %, extra vs commit %',
          round(extra,2),round(video+extra,2),round(100*(1-(video+extra)/(video+nodes*one*(k-1))),2),
          round(100*extra/video,2))
for adaptive in [.85,.9,.95]:
    print('stream share, equivalent viewed seconds for one download, two full streams vs one download % saved',
          adaptive,round(seconds/adaptive,2),round(100*(1-1/(2*adaptive)),2))
for w,h in [(7680,3840),(5760,5760),(7680,7680)]:
    print(w,h,'Mpix, Gpix/s@60, ideal single RGBA8 write GB/s',w*h/1e6,w*h*60/1e9,4*w*h*60/1e9)
print('serial patch count and ms at 0.409 ms illustrative only',30*15,30*15*.409)
print('linear projection of phone timing ms',8.15*7680*3840/(3840*2160))
print('50 -> 40 Mb/s saving %',100*(1-40/50))
for size in [12,11.705377,14.120745]:
    print('asset MB, break-even s at 50 Mb/s, savings % vs 20 s at 50 Mb/s',size,
          round(8*size/50,3),round(100*(1-size/(20*50/8)),2))
print('12MB asset replacing 20s at 1 Mb/s, extra MB',12-20/8)
```

## Measured output including hypothetical arithmetic

```text
pano.webm 3 saving %, vs matched bytes %, inside/outside dB vs base, same vs matched, break-even %
16.44 0.75 -0.02 -1.505 0.806 -0.796 32.98
stored base+map bytes 2374861 selected map bytes 1081088
pano.webm 6 saving %, vs matched bytes %, inside/outside dB vs base, same vs matched, break-even %
27.12 -0.18 -0.071 -3.026 1.288 -1.843 45.71
stored base+map bytes 2236682 selected map bytes 942909
MaryOculus.webm 3 saving %, vs matched bytes %, inside/outside dB vs base, same vs matched, break-even %
8.8 0.3 -0.008 -1.0 0.449 -0.79 42.79
stored base+map bytes 571750 selected map bytes 272724
MaryOculus.webm 6 saving %, vs matched bytes %, inside/outside dB vs base, same vs matched, break-even %
13.28 -0.98 -0.017 -2.074 0.597 -1.727 58.23
stored base+map bytes 558331 selected map bytes 259305
eligible, video saving, all-byte saving %, MB saved 0.4 0.08 3.136 120.0
eligible, video saving, all-byte saving %, MB saved 0.4 0.16 6.272 240.0
eligible, video saving, all-byte saving %, MB saved 0.8 0.08 6.272 240.0
eligible, video saving, all-byte saving %, MB saved 0.8 0.16 12.544 480.0
mapped fraction, net % if 14% cheaper mapped segments, 1% cost on entire title 0 -1.0
mapped fraction, net % if 14% cheaper mapped segments, 1% cost on entire title 0.5 6.0
mapped fraction, net % if 14% cheaper mapped segments, 1% cost on entire title 0.8 10.2
mapped fraction, net % if 14% cheaper mapped segments, 1% cost on entire title 1 13.0
commit MB wasted, total, saving vs all %, extra vs commit % 0.0 3750.0 6.25 0.0
predict-one MB wasted, total, saving vs all %, extra vs commit % 25.0 3775.0 5.63 0.67
fetch-all MB wasted, total, saving vs all %, extra vs commit % 250.0 4000.0 0.0 6.67
stream share, equivalent viewed seconds for one download, two full streams vs one download % saved 0.85 705.88 41.18
stream share, equivalent viewed seconds for one download, two full streams vs one download % saved 0.9 666.67 44.44
stream share, equivalent viewed seconds for one download, two full streams vs one download % saved 0.95 631.58 47.37
7680 3840 Mpix, Gpix/s@60, ideal single RGBA8 write GB/s 29.4912 1.769472 7.077888
5760 5760 Mpix, Gpix/s@60, ideal single RGBA8 write GB/s 33.1776 1.990656 7.962624
7680 7680 Mpix, Gpix/s@60, ideal single RGBA8 write GB/s 58.9824 3.538944 14.155776
serial patch count and ms at 0.409 ms illustrative only 450 184.04999999999998
linear projection of phone timing ms 28.977777777777778
50 -> 40 Mb/s saving % 19.999999999999996
asset MB, break-even s at 50 Mb/s, savings % vs 20 s at 50 Mb/s 12 1.92 90.4
asset MB, break-even s at 50 Mb/s, savings % vs 20 s at 50 Mb/s 11.705377 1.873 90.64
asset MB, break-even s at 50 Mb/s, savings % vs 20 s at 50 Mb/s 14.120745 2.259 88.7
12MB asset replacing 20s at 1 Mb/s, extra MB 9.5
```

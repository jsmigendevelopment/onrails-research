# Reproduce the tiling-overhead experiment

**Measured · M2–M11.** Run on 18 December 2026 with FFmpeg 7.1.5-0+deb13u1, libx265 4.1+1-1d117be, Linux x86-64, Python 3 and NumPy 2.3.5. Single frame thread per encode. Jobs may run in parallel. The run used cached intermediate encodes. The sequence below runs the same cases serially between groups. Allow 25 GB of scratch space. The FFmpeg binary must include libx265, DASH and trace_headers. Each invocation uses a new scratch directory.

**Sourced · S20–S22 in [the report](tiling-overhead.md).** The sources are Svetlov Artem's Moscow metro footage (5 March 2023, CC0), Bernard Ladenthin's Ess-Na-Crub Waterfall (7 April 2018, CC BY 4.0), and Nasrabadi et al.'s ACM MMSys #19 traces (15 April 2019 snapshot). All are older. The first script fetches public data only, verifies checksums and creates scaled excerpts. It uses no downloaded code.

**Inferred · C7.** Review the named blocks and save them as indicated, or use the following commands from this file's directory. Keep temporary media out of version control. Compare the generated CSVs with the adjacent tiling-overhead files. Platform and version differences may change bytes. Use the full precision of the regenerated files for calculations.

```sh
export OPENBLAS_NUM_THREADS=1
mkdir -p trial/bench trial/traces
python3 - <<'PYTHON'
from pathlib import Path
import re
text=Path('tiling-overhead-reproduce.md').read_text()
for file,code in re.findall(r'^### ([a-z.]+)\n\n```py\n(.*?)^```',text,re.M|re.S):
    assert file in ('inputs.py','encode.py','extra.py','longer.py','pack.py','fragments.py','replay.py')
    folder=Path('trial') if file=='inputs.py' else Path('trial/bench')
    (folder/file).write_text(code)
PYTHON
cd trial
python3 inputs.py
cd bench
python3 encode.py metro falls > encode.log
python3 extra.py > extra.log
python3 longer.py > longer.log
python3 pack.py
python3 fragments.py
python3 replay.py
```

**Measured · M2–M11.** In storage.csv, cols 0 denotes a half-size base, 1 denotes a whole frame and 63 denotes the unequal 6×3 grid. Other values count columns with half as many rows. GOP is in frames. hi, mid and lo are individual encodes. dual and plus are complete catalogs. Header bytes are a subset of mdat, as are IDR bytes. The two overlap. Boxes, initialization, MPD and mdat add to stored. mp4 sums standalone input MP4s before segmentation. objects.json lists track costs in raster order, high tracks first, then low tracks or the single base. JSON key suffixes match storage.csv. Fractions in percentages are on a 0 to 100 scale.

**Measured · M2–M11.** viewers.csv contains one row per scene, layout, policy, delivery mode and trace. high is the count of high-quality tile-segments. The full and mid columns are viewport scores for the same rays. summary.csv reports marginal percentiles, the lower-median-motion user, joint wins against mid and means including simulated per-response bytes. repairs.csv charges every high tile missed by the guarded assignment once more with any newly used initializations. These costs do not imply a successful late display. fragments.csv records a remux-only control. The reproduction runs the calibration sweep again. This can take several minutes.

### inputs.py

```py
"""Acquire data only. Run inside a new, empty scratch project directory with the other scripts."""
from pathlib import Path
from hashlib import sha256,sha1
import subprocess as sp

clips={
  'metro':('5/55/Moscow_metro_train_Sokolniki_interior_shot_on_spherical_camera_2023-03.MP4.webm',
      'e90506bb9e3f7a12d4fe7e6a53271a73225a51db14fbe2e9c2df32ae5fa941c4',
      'd571ded6189d826bade46e71ca05b81a93700a99657fab5896e84c22f41c4d35'),
  'falls':('0/03/20180407_132600_Ess-Na-Crub_Waterfall.webm',
      'e2e0d496646e81dcf95c41eb11058f2289290db895705fc35560da45bb18a9ca',
      'c611195593fbd0f709167dc4e1698e21925538e0b7c1e140d6a95904e8251c69')}
def fetch(url,p):
  if not p.exists():
    sp.run(['curl','--proto','=https','--proto-redir','=https','-fsSL','--retry','2','-o',str(p),url],check=True)
  return p.read_bytes()
for name,(rel,digest,raw) in clips.items():
  p=Path(name+'.webm')
  assert sha256(fetch('https://upload.wikimedia.org/wikipedia/commons/'+rel,p)).hexdigest()==digest
  dest=Path('bench',name+'.yuv')
  sp.run(['ffmpeg','-nostdin','-v','error','-threads','3','-i',str(p),'-an','-vf',
      'fps=24,scale=1536:768:flags=lanczos,setsar=1','-pix_fmt','yuv420p','-frames:v','192',
      '-f','rawvideo',str(dest)],check=True)
  assert sha256(dest.read_bytes()).hexdigest()==raw, 'Different raw reference. Check FFmpeg build.'
origin='https://raw.githubusercontent.com/acmmmsys/2019-360dataset/dc58ddf48d1957767e34183f55d0c8d2e633d8e5/Traces/'
hashes="""
a190b8b181f2ddd1e9021b592650345cf89a6ea2  0EUCC2_19.csv
ce54207ddc5f7835038b23db430640348c3a07e0  0Z4VWJ_19.csv
ddac5fabbdf9c564beccfce74eec605fd064d2c7  1CSD3Y_19.csv
87c50775b94366fb9ea22622cb6eff4314fb8f37  322SAJ_19.csv
3923a1fa0cb76841b186b4f9f46d62d4163cd79f  5L115E_19.csv
b4d5a9276ac1e2eac625ed8a57bae4b19f9d6dd6  6Q9DTK_19.csv
b332b88b754fc465750209415509e60e27ac0d11  AJ8V5N_19.csv
83194db13af6c43cc58cfa90639a263303d96cf7  AQ013T_19.csv
87da20e76d3e5a63bf4301970d8d361014b52269  AXMQX4_19.csv
891b7ede971e699a60b661575010ec14744b7bab  BGQZ3M_19.csv
ec9ac744e7aaa21a8f4e8988a0969719355c5325  CSHZWW_19.csv
d5a81dc98d45af37eda70c0c5e27fbd50ee7f09a  FPE9VT_19.csv
18cfcdf1526b05bad4c2adc184480a9b08174dfc  FQF0XQ_19.csv
ad8ef52934ccbbeaa6239b4b7a87a18f6e95578c  HURQCM_19.csv
fd97bbb38a2ac5c6d4e5c39e471c8ef899c77651  I3T5FG_19.csv
8e139c9a6f243fa427263aa886e9b5504e6c2232  ILEBGM_19.csv
5beb4fee6b6243ab0bd3ec98acb78fd7f9cc1567  JAKTKV_19.csv
ebfce863bbeefa23cdb69f7b5354385f6c1cf2dc  LFY674_19.csv
a4595f2b62a367f6b7aba1b72540299873a92904  LKJF0Q_19.csv
78bb11d37d2e38c0bf53549f4557f206a07e9c38  MFV8IE_19.csv
d6bdebcad9fd02a6adf175ecd62fa5e59403bc11  OFE3NS_19.csv
f02c4f415c6df0696052c811bfd6f2d68ec3d785  R51ADW_19.csv
3a1f9313ec12b545ed475cd5ef4a91fa4decca40  S9G44K_19.csv
a476d7d9547f93fdbcb2c06b0eb10fab31e5232b  U9LXBX_19.csv
dcf6e52279c77723932b130b52a2d7dbaaed7ddc  UBCLRB_19.csv
9e940d8113aba11c68509b465d85ec9958e84980  XJAXSU_19.csv
067ab5a28a951d5d349e62534ad3f997a1144df1  YHN1WZ_19.csv
7c45ca921b12ce62683c944fe85579c7db28c78b  YHSYQO_19.csv
3a181fc345b14d96f58ef5d168fc984852146aab  Z8AOYI_19.csv
ebd0409c65f9aa77fadc1be3b93fd41f50086dca  ZFCNY8_19.csv
"""
for line in hashes.splitlines():
  if not line:continue
  sha,name=line.split()
  data=fetch(origin+name.split('_')[0]+'/'+name,Path('traces',name))
  assert sha1(b'blob '+str(len(data)).encode()+b'\0'+data).hexdigest()==sha
```

### encode.py

```py
import itertools as it, os, subprocess as sp, math, sys, json, time
from pathlib import Path
from concurrent.futures import ThreadPoolExecutor
import numpy as np
W,H,F,N=1536,768,24,192
def run(*args, pipe=False):
  c=['ffmpeg','-nostdin','-loglevel','error','-y','-threads','1','-filter_threads','1',*map(str,args)]
  return sp.run(c, check=True,stdout=sp.PIPE if pipe else None).stdout
def raw(name,w=W,h=H):
  return np.memmap(name,dtype='uint8',mode='r',shape=(N,h*3//2,w))[:,:h]
def rect(cols,i):
  if cols==63:
    return 256,[128,512,128][i//6],(i%6)*256,[0,128,640][i//6]
  rows=max(1,cols//2)
  w,h=W//cols,H//rows
  return w,h,i%cols*w,i//cols*h
def encode(job):
  src,cols,g,q,i=job
  w,h,x,y=rect(cols or 1,i)
  out=Path(f'{src}-{cols}-{g}-{q:g}')
  out.mkdir(exist_ok=True)
  target=out/f'{i}.mp4'
  dec=out/f'{i}.yuv'
  if not dec.exists():
    params=f'pools=none:frame-threads=1:wpp=0:log-level=error:info=0:scenecut=0:open-gop=0:keyint={g}:min-keyint={g}:bframes=3:b-adapt=0'
    vf=f'crop={w}:{h}:{x}:{y}' if cols else 'scale=768:384:flags=lanczos'
    run('-f','rawvideo','-pixel_format','yuv420p','-s',f'{W}x{H}','-framerate',F,'-i',src+'.yuv',
      '-vf',vf,'-c:v','libx265','-preset','veryfast','-crf',q,'-x265-params',params,
      '-tag:v','hvc1',target)
    run('-i',target,'-vf','null' if cols else 'scale=1536:768:flags=lanczos','-f','rawvideo',dec)
  ref=raw(src+'.yuv')[:,y:y+h,x:x+w]
  got=raw(dec,w,h)
  weights=np.sin((np.arange(y,y+h)+.5)*(np.pi/H))
  total=0.
  for a in range(0,N,16):
    d=got[a:a+16].astype('float32')-ref[a:a+16]
    total+=((d*d).sum(axis=(0,2),dtype='float64')*weights).sum()
  return target.stat().st_size,total
def count(c):
  if c==63:return 18
  return c*c//2 if c else 1
def size(c):
  return max(1,count(c))
def group(src,c,g,q):
  t=time.monotonic()
  with ThreadPoolExecutor(max_workers=4) as pool:
    items=list(pool.map(encode,[(src,c,g,q,i) for i in range(size(c))]))
  psnr=10*math.log10(255**2*N*W*np.sin((np.arange(H)+.5)*(np.pi/H)).sum()/sum(j for i,j in items))
  print(src,c,g,q,sum(i for i,j in items),round(psnr,5),round(time.monotonic()-t,2),flush=True)
  return psnr
if __name__=='__main__':
  for src in sys.argv[1:]:
    target=group(src,1,48,24)
    for c,g in [(1,24),(6,24),(4,24),(8,24),(1,12),(6,48),(6,12)]:
      q=24
      p=group(src,c,g,q)
      for trial in range(3):
        if abs(p-target)<=.055:break
        dq=round((p-target)/.47,2)
        q=round(q+dq,2)
        p=group(src,c,g,q)
    for c in [1,4,6,8]:
      group(src,c,24,38)
    group(src,0,48,32)
```

### extra.py

```py
from encode import *
for src in ['metro','falls']:
  target=group(src,1,48,24)
  for c,g in [(63,24)]:
    q=24
    p=group(src,c,g,q)
    for trial in range(3):
      if abs(p-target)<=.055:break
      dq=round((p-target)/.47,2)
      q=round(q+dq,2)
      p=group(src,c,g,q)
  group(src,63,24,38)
  group(src,1,48,26)
```

### longer.py

```py
from encode import *
for src in ['metro','falls']:
  target=group(src,1,48,24)
  q=24
  p=group(src,63,48,q)
  for trial in range(3):
    if abs(p-target)<=.055:break
    q=round(q+round((p-target)/.47,2),2)
    p=group(src,63,48,q)
  for c in [63,6]:
    group(src,c,48,38)
```

### pack.py

```py
from encode import *
import re,csv,functools
def dump(name,rows):
  with open(name,'w') as f:
    writer=csv.DictWriter(f,rows[0].keys(),lineterminator='\n')
    writer.writeheader()
    writer.writerows(rows)
def pick():
  groups={}
  for log in ['encode.log','extra.log','longer.log']:
    for ln in Path(log).read_text().splitlines():
      s,c,g,q,b,p,_=ln.split()
      c,g=int(c),int(g)
      kind='lo' if float(q)==38 else 'mid' if float(q)==26 else 'hi'
      key=(s,c,g,kind)
      diff=abs(float(p)-groups[s,1,48,'hi'][1]) if (s,1,48,'hi') in groups else 0.
      if key not in groups or diff<groups[key][2]:
        groups[key]=(Path(f'{s}-{c}-{g}-{q}'),float(p),diff,float(q))
  return groups
def boxes(path):
  d=path.read_bytes()
  j=0
  while j<len(d):
    n=int.from_bytes(d[j:j+4],'big')
    assert n>=8
    yield d[j+4:j+8],d[j+8:j+n]
    j+=n
  assert j==len(d)
def payload(path):
  return b''.join(data for box,data in boxes(path) if box==b'mdat')
def parse(buf):
  j=0
  while j<len(buf):
    n=int.from_bytes(buf[j:j+4],'big')
    assert n>1
    yield (buf[j+4]>>1)&63,buf[j+4:j+4+n]
    j+=n+4
  assert j==len(buf)
@functools.cache
def trace(file):
  cache=file.with_suffix('.headers')
  if cache.exists():return json.loads(cache.read_text())
  res=sp.run(['ffmpeg','-nostdin','-v','info','-i',str(file),'-c:v','copy','-bsf:v',
        'trace_headers','-f','null','-'],stderr=sp.PIPE,check=True).stderr
  # Last alignment bit is at offset 8k-1 within each slice's unescaped NAL.
  parts=res.split(b'Slice Segment Header')[1:]
  bits=[int(re.findall(rb'\] (\d+) +alignment_bit_equal_to_',p)[-1])+1 for p in parts]
  assert len(bits)==N and all(b%8==0 for b in bits)
  sizes=[b//8 for b in bits]
  cache.write_text(json.dumps(sizes))
  return sizes
def package(groups,src,c,g,kind,mode=''):
  root,ps,delta,q=groups[src,c,g,kind]
  tiles=size(c)
  paths=[root/f'{i}.mp4' for i in range(tiles)]
  if mode:
    assert g in (24,48)
    paths+=([groups[src,c,g,'lo'][0]/f'{i}.mp4' for i in range(tiles)] if mode=='dual'
        else [groups[src,0,48,'hi'][0]/'0.mp4'])
  wd=root/(mode or 'single')
  wd.mkdir(exist_ok=True)
  opt=[j for path in paths for j in ['-i',path]]
  opt+=[j for i in range(len(paths)) for j in ['-map',f'{i}:v:0']]
  if mode=='dual':
    sets=' '.join(f'id={i},streams={i},{i+tiles}' for i in range(tiles))
  else:
    sets=' '.join(f'id={i},streams={i}' for i in range(len(paths)))
  mpd=wd/'a.mpd'
  if not mpd.exists():
    run(*opt,'-c','copy','-seg_duration',g/F,'-use_template',1,'-use_timeline',1,
      '-adaptation_sets',sets,'-f','dash',mpd)
  if mode=='plus' and g==24:
    mpd.write_bytes(mpd.read_bytes().replace(b'maxSegmentDuration="PT1.0S"', b'maxSegmentDuration="PT2.0S"'))
  ini,media=0,0
  segs=[]
  data=idr=head=0
  for i,path in enumerate(paths):
    init=(wd/f'init-stream{i}.m4s').stat().st_size
    names=sorted(wd.glob(f'chunk-stream{i}-*.m4s'))
    actual=48 if i==tiles and mode=='plus' else g
    assert len(names)==N//actual
    total=b''
    b=[]
    hdr=trace(path) if not mode else []
    for j,obj in enumerate(names):
      buf=payload(obj)
      total+=buf
      b.append(obj.stat().st_size)
      nals=list(parse(buf))
      assert len(nals)==actual
      for k,(typ,nal) in enumerate(nals):
        assert (typ in (19,20)) if k==0 else typ<16
        if k==0:idr+=len(nal)+4
        if hdr:
          n=hdr[j*actual+k]
          assert b'\0\0\3' not in nal[:n]
          head+=4+n
    assert total==payload(path)
    data+=len(total)
    ini+=init
    media+=sum(b)
    segs.append(dict(init=init,segments=b))
  manifest=mpd.stat().st_size
  info=dict(src=src,cols=c,gop=g,kind=mode or kind,crf=q if not mode else '',wspsnr=ps if not mode else '',
       mp4=sum(p.stat().st_size for p in paths),mdat=data,idr=idr,headers=head if not mode else '',
       boxes=media-data,init=ini,mpd=manifest,stored=media+ini+manifest)
  return info,dict(mpd=manifest,tracks=segs)
if __name__=='__main__':
  sets=pick()
  rows=[]
  objects={}
  for s,c,g,k in sets:
    if sys.argv[1:] and s not in sys.argv[1:]:continue
    for mode in (['','dual','plus'] if c>1 and k=='hi' and g in (24,48) and (s,c,g,'lo') in sets and (s,0,48,'hi') in sets else ['']):
      info,data=package(sets,s,c,g,k,mode)
      rows.append(info)
      objects[f'{s}-{c}-{g}-{mode or k}']=data
      print(info,flush=True)
  dump('storage.csv',rows)
  Path('objects.json').write_text(json.dumps(objects,indent=1)+'\n')
```

### fragments.py

```py
from pack import *
rows=[]
for s in ['metro','falls']:
  src=Path(s+'-1-48-24/0.mp4')
  for dur in ['2','1','0.5']:
    dest=src.parent/('frag'+dur)
    dest.mkdir(exist_ok=True)
    run('-i',src,'-c','copy','-map','0:v','-seg_duration',2,'-frag_type','duration',
      '-frag_duration',dur,'-f','dash',dest/'a.mpd')
    parts=sorted(dest.glob('chunk*.m4s'))
    assert b''.join(map(payload,parts))==payload(src)
    rows.append(dict(src=s,fragment_target=dur,segments=len(parts),
      fragments=sum(tag==b'moof' for obj in parts for tag,data in boxes(obj)),
      mdat=len(payload(src)),stored=sum(f.stat().st_size for f in dest.iterdir())))
dump('fragments.csv',rows)
```

### replay.py

```py
from pack import *
def forward(a,t):
  v=np.array([np.interp(t,a[:,0],a[:,i]) for i in (5,6,7)]).T
  return v/np.linalg.norm(v,axis=1,keepdims=True)
def project(vec,half_x=50,half_y=45,n=48,edge=False):
  # Camera basis for +z forward, +x right, +y up, zero roll.
  x,y,z=np.moveaxis(vec[:,:,None],1,0)
  h=np.hypot(x,z)
  r=1 if edge else 1-1/n
  u,v=np.meshgrid(*[np.linspace(-r,r,n)*np.tan(np.radians(k)) for k in (half_x,half_y)])
  u,v=u.ravel(),v.ravel()
  a=x+(z*u-x*y*v)/h
  b=y+h*v
  d=z-(x*u+z*y*v)/h
  ix=((np.arctan2(a,d)/np.pi+1)*W/2).astype('int32')%W
  iy=np.clip(((.5-np.arctan2(b,np.hypot(a,d))/np.pi)*H).astype('int32'),0,H-1)
  return iy*W+ix
def tile(pixel,c):
  x,y=pixel%W,pixel//W
  if c==63:
    return x//256 + 6*((y>=128).astype('int32')+(y>=640))
  return x//(W//c)+c*(y//(H//(c//2)))
def sample(rawpath,c):
  # Reassemble the decoded 8-bit luma crops only for objective scoring.
  all_y=np.empty((N,H,W),dtype='uint8')
  for i in range(size(c)):
    w,h,x,y=rect(c or 1,i)
    all_y[:,y:y+h,x:x+w]=raw(rawpath/f'{i}.yuv',w,h)
  return all_y.reshape(N,-1)[np.arange(N)[:,None,None],pixels].astype('int16')
def decoded(s,c,g,k='hi'):
  path=groups[s,c,g,k][0]
  return np.square(sample(path,c)-orig,dtype='float32')
def psnr(errors):
  return 10*np.log10(255**2/errors.mean(axis=(0,2),dtype='float64'))
def budget(s,c,g,mode,mask):
  d=objs[f'{s}-{c}-{g}-{mode}']
  cost=np.full(len(paths),d['mpd'],dtype=int)
  n=np.ones_like(cost)
  for i,track in enumerate(d['tracks']):
    if i<size(c): take=mask[:,:,i]
    elif mode=='dual':take=~mask[:,:,i-size(c)]
    else:take=np.ones((len(paths),N//48),dtype=bool)
    cost+=take.any(1)*track['init']+take @ np.array(track['segments'])
    n+=take.any(1)+take.sum(1)
  return cost,n
def selection(c,g,lag,guard):
  # Time is in the original 60 s trace. Its first 10 s are not shown.
  pred=np.vstack([forward(a,10+np.arange(0,N,g)/F-lag) for a in traces])
  choices=tile(project(pred,50+guard,45+guard,97,True),c)
  use=np.zeros((len(choices),size(c)),dtype=bool)
  use[np.arange(len(choices))[:,None],choices]=True
  return use.reshape(len(paths),N//g,size(c))
paths=sorted(Path('../traces').glob('*_19.csv'))
traces=[np.loadtxt(p,delimiter=',') for p in paths]
assert len(traces)==30
t=10+np.arange(N)/F
vectors=np.array([forward(a,t) for a in traces])
motion=np.degrees(np.arccos(np.clip(np.sum(vectors[:,1:]*vectors[:,:-1],axis=2),-1,1))).sum(axis=1)
med=np.argsort(motion)[14]
print('Lower median',paths[med],motion[med],'range',motion.min(),motion.max(),flush=True)
pixels=np.stack([project(v) for v in vectors],axis=1)
groups=pick()
objs=json.loads(Path('objects.json').read_text())
rows=[]
summary=[]
repairs=[]
for s in sys.argv[1:] or ['metro','falls']:
  orig=raw(s+'.yuv').reshape(N,-1)[np.arange(N)[:,None,None],pixels].astype('int16')
  full=psnr(decoded(s,1,48))
  mid=psnr(decoded(s,1,48,'mid'))
  base=decoded(s,0,48)
  def fullcost(k):
    d=objs[f'{s}-1-48-{k}']
    return d['mpd']+sum(u['init']+sum(u['segments']) for u in d['tracks'])
  standard=fullcost('hi')
  cheaper=fullcost('mid')
  for c,g in [(4,24),(6,24),(8,24),(63,24),(6,48),(63,48)]:
    assert f'{s}-{c}-{g}-dual' in objs
    got=tile(pixels,c)
    hi=decoded(s,c,g)
    lo=decoded(s,c,g,'lo')
    for policy,lag,guard in [('hold',.2,0),('guard',.2,10),('early',1,0),('oracle',0,0)]:
      if policy=='oracle':
        masks=np.zeros((len(paths),N//g,size(c)),dtype=bool)
        masks[np.arange(len(paths))[None,:,None],np.arange(N)[:,None,None]//g,got]=True
      else:masks=selection(c,g,lag,guard)
      if policy=='guard':
        protected=masks.copy()
      if policy=='oracle':
        tracks=objs[f'{s}-{c}-{g}-dual']['tracks']
        charges,requests=budget(s,c,g,'dual',protected)
        for u in range(len(paths)):
          missed=masks[u]&~protected[u]
          cost=0
          extra=0
          for b,i in zip(*np.nonzero(missed)):
            cost+=tracks[i]['segments'][b]
          for i in np.flatnonzero(missed.any(0)&~protected[u].any(0)):
            cost+=tracks[i]['init']
            extra+=1
          repairs.append(dict(src=s,cols=c,gop=g,user=paths[u].stem[:-3],
            guard_bytes=charges[u],late=int(missed.sum()),extra_requests=missed.sum()+extra,
            extra_bytes=cost,after=charges[u]+cost,saved_pct=round(100*(1-(charges[u]+cost)/standard),3)))
      hq=masks[np.arange(len(paths))[None,:,None],np.arange(N)[:,None,None]//g,got]
      frac=hq.mean(axis=(0,2))*100
      worst=hq.mean(axis=2).min(axis=0)*100
      for mode,bg in [('dual',lo),('plus',base)]:
        total,req=budget(s,c,g,mode,masks)
        delta=100*(1-total/standard)
        scores=psnr(np.where(hq,hi,bg))
        for i in range(len(paths)):
          rows.append(dict(src=s,cols=c,gop=g,policy=policy,mode=mode,user=paths[i].stem[:-3],
            degrees=round(motion[i],2),high=int(masks[i].sum()),requests=req[i],fetched=total[i],
            saved_pct=round(delta[i],3),coverage_pct=round(frac[i],3),worst_frame_pct=round(worst[i],3),
            vp_db=round(scores[i],4),full_db=round(full[i],4),mid_db=round(mid[i],4)))
        record=dict(src=s,cols=c,gop=g,policy=policy,mode=mode)
        record.update(mean_bytes=round(total.mean(),3),mean_requests=round(req.mean(),3),
          joint_wins=int(((total<cheaper)&(scores>mid)).sum()),
          mean_saved=round(100*(1-total.mean()/standard),4),
          saved_500=round(100*(1-(total+req*500).mean()/(standard+3000)),4),
          saved_1000=round(100*(1-(total+req*1000).mean()/(standard+6000)),4))
        for name,series in [('bytes',total),('requests',req),('high',masks.sum(axis=(1,2))),
            ('saved',delta),('coverage',frac),('worst',worst),('db_vs_full',scores-full),('db_vs_mid',scores-mid)]:
          for label,val in zip(['p10','median','p90','typical'],[*np.percentile(series,[10,50,90]),series[med]]):
            record[name+'_'+label]=round(float(val),4)
        summary.append(record)
    print(s,c,g,flush=True)
dump('viewers.csv',rows)
dump('summary.csv',summary)
dump('repairs.csv',repairs)
```

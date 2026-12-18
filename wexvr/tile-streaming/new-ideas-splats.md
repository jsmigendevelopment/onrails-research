# Quest 3 sample data check

**Sourced.** Meta’s [Spatial SDK sample assets](https://github.com/meta-quest/Meta-Spatial-SDK-Samples/tree/a969b72da007e008eae92e1327130314e16cb7d9/SplatSample/app/src/main/assets) at the 2026-12-15 revision are the inputs. [Niantic's SPZ header specification](https://github.com/nianticlabs/spz/blob/ef094fd1a96ca6ff414d72d7904ee4f4f6d97be9/README.md#header), 2025-11-11 revision, gives the little-endian layout. [Meta’s guidance](https://developers.meta.com/vr/documentation/android-apps/spatial-sdk/spatial-sdk-splats/), updated 2025-11-10, advises avoiding assets above 150,000 splats.

**Measured.** On 2026-12-18 I requested the first 4,096 bytes of each file. I read total object lengths from HTTP Content-Range and counts from gzip-decoded headers. The last column divides file bits by a hypothetical 30,000,000 video bits per second. Only the byte count is comparable, without other assets or transport overhead.

| File | File bytes | SPZ version | Splats | Seconds at 30 Mb/s |
|---|---:|---:|---:|---:|
| Los Angeles.spz | 14,120,745 | 2 | 493,242 | 3.77 |
| Menlo Park.spz | 11,705,377 | 2 | 397,553 | 3.12 |

**Inferred.** Both sample scenes exceed the guidance. Use them for loader checks. Benchmark much smaller assets for production. These headers give no evidence about rendering speed or visual quality.

## Reproduce

**Inferred.** Run this Python 3 block with internet access. It reads only data from Meta’s official public repository.

```py
import struct
import urllib.request
import zlib

revision = "a969b72da007e008eae92e1327130314e16cb7d9"
base = f"https://raw.githubusercontent.com/meta-quest/Meta-Spatial-SDK-Samples/{revision}/SplatSample/app/src/main/assets/"
for filename in ["Los%20Angeles.spz", "Menlo%20Park.spz"]:
    request = urllib.request.Request(base + filename, headers={"Range": "bytes=0-4095"})
    with urllib.request.urlopen(request, timeout=20) as response:
        assert response.status == 206
        size = int(response.headers["Content-Range"].split("/")[-1])
        prefix = zlib.decompressobj(31).decompress(response.read(4096), 16)
    magic, version, count = struct.unpack_from("<4sII", prefix)
    assert magic == b"NGSP" and version == 2
    print(filename, size, version, count, round(size * 8 / 30_000_000, 2))
```

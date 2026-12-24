# Program photographs

These photographs show DSPIRA classroom work. The first two were on the front page of the original Classroom Radio Astronomy site, on the `main` branch of this repository.

| File | Taken | Pixels | Size |
|---|---|---|---|
| `2018-10-16-students-horn-parking-lot.jpg` | 2018-10-16 08:07 | 5312 × 2988 | 4.5 MB |
| `2018-10-16-students-horn-parking-lot-web.jpg` | — | 1600 × 900 | 301 KB |
| `2018-10-24-students-horn-roof.jpg` | 2018-10-24 08:03 | 5312 × 2988 | 3.8 MB |
| `2018-10-24-students-horn-roof-web.jpg` | — | 1600 × 900 | 168 KB |

The other two pictures here are on lesson pages: the 2019 teachers, and students observing the center of the galaxy.

The 2018 photographs show students with a horn telescope, one in a parking lot and
one on a roof. Dates and dimensions come from EXIF, which is intact in the
full-size files. Neither carries GPS coordinates.

## Which file to use

Use the `-web` version in a lesson page. The full-size file is the archival
original and is far too large to embed:

```markdown
![Students with the horn telescope]({{ site.baseurl }}/images/program/2018-10-24-students-horn-roof-web.jpg)
```

The `-web` files were generated in 2026 from the originals at 1600 px wide,
JPEG quality 82, progressive. Regenerate at any size from the full-size file
rather than resampling a `-web` file again.

## Where they came from

The `main` branch has five image files of these two photographs:

| Path on `main` | What was done |
|---|---|
| `Files_uploaded/20181024_080339.jpg` | Copied as `2018-10-24-students-horn-roof.jpg` |
| `Files_uploaded/Students_w_Horn_roof.jpg` | Byte-identical to the above; one copy kept |
| `Files_uploaded/Students_w_Horn_parkinlot.jpg` | Copied as `2018-10-16-students-horn-parking-lot.jpg` |
| `Students_w_Horn_roof.jpg` (repo root) | Not copied (see below) |
| `Students_w_Horn_parkinlot.jpg` (repo root) | Not copied (see below) |

The two root-level files are not smaller crops or thumbnails. They use the same frames at 5312 × 2988 resolution. They were saved with lower JPEG quality and stripped EXIF metadata. They contain no pixels, metadata, or detail beyond these originals. Keeping them would duplicate content and provide an inferior source for future resizing.

## Rights

These are photographs of identifiable students. The DSPIRA program holds image copyright. Permission from depicted individuals is separate from the repository's license. This file does not document available releases. Before
using either photograph in new outward-facing material, check with the DSPIRA
program leads at WVU.

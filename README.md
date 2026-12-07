# NEXT on Hexfellow: project website

Website for our EECS C106A/206A final project (UC Berkeley, Fall 2026): reproducing FACTR 2's NEXT external torque estimator on the Hexfellow Maver X4.

Live site, once GitHub Pages is on: https://h-paperbox.github.io/hexfellow-factr2/

## Files

```
index.html                 the whole page (HTML, CSS and JS in one file)
images/                    photos and figures
videos/                    hero and result videos (.mp4)
files/                     downloads, e.g. the tripod adapter STL
.nojekyll                  tells GitHub Pages to serve the files as they are
```

## Preview locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and go to http://localhost:8000.

## Media the page expects

A missing file shows a striped placeholder with its file name, so the page always works.

| File | What | Notes |
|---|---|---|
| `videos/hero.mp4` | Full-screen background on open | added: forward-backward loop, 6.5 s, no audio |
| `videos/push_truth_vs_est.mp4` | Videos, top left: NEXT estimate vs. ground truth (sim) | added |
| `videos/next_real_free.mp4` | Videos, top right: NEXT on the real Hexfellow, free motion | 4:3 works best |
| `videos/leader_to_sim.mp4` | Videos, bottom left: leader-arm teleop in simulation | added |
| `videos/teleop_real.mp4` | Videos, bottom right: leader-arm teleop on the real Hexfellow | 4:3 works best |
| `videos/compliance_trajectory.mp4` | Results, Closing the loop: tracking a line | added |
| `videos/compliance_fixed_goal.mp4` | Results, Closing the loop: holding a fixed goal | screen recording, any aspect (letterboxed) |
| `files/torso_tripod_spider_adapter.stl` | Tripod adapter | linked under Additional materials |

To use a different file name, change the `src` in `index.html`.

### Compress videos before committing

GitHub rejects files over 100 MB and warns above 50 MB. Keep each video a few MB:

```bash
# Hero: 15 s, 1080p, no audio
ffmpeg -i input.mov -t 15 -an -vf "scale=1920:-2,fps=30" -c:v libx264 -preset veryfast -crf 26 \
  -pix_fmt yuv420p -movflags +faststart videos/hero.mp4

# Result clips: 720p, no audio
ffmpeg -i input.mov -an -vf "scale=1280:-2,fps=30" -c:v libx264 -preset veryfast -crf 27 \
  -pix_fmt yuv420p -movflags +faststart videos/teleop_sim.mp4
```

`-ss 12` before `-i` starts the cut 12 s into the source.

The current hero is a 3.3 s phone clip (IMG_0972) played forward then backward, so the loop has no jump. To do the same with a new clip (N = its frame count from `ffprobe -count_frames`):

```bash
ffmpeg -i clip.mov -an -filter_complex \
  "[0:v]scale=1920:-2,format=yuv420p,split[a][b];[b]reverse,trim=start_frame=1:end_frame=N-1,setpts=PTS-STARTPTS[r];[a][r]concat=n=2:v=1:a=0" \
  -c:v libx264 -preset veryfast -crf 26 -movflags +faststart videos/hero.mp4
```

Also refresh `images/hero_poster.jpg` (shown until the video starts): `ffmpeg -i clip.mov -frames:v 1 -vf scale=1600:-2 -q:v 4 images/hero_poster.jpg`.

## Still to fill in

Search `index.html` for `class="todo"` (highlighted in yellow on the page): real-robot results and the STL link. The slides button is commented out in the paper header; the step tags in Introduction (Done / In progress / Next) should be kept current.

## Publish

Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)` → Save. Every push to `main` updates the site in a minute or two.

Layout inspired by the [GEAR-SONIC](https://nvlabs.github.io/GEAR-SONIC/) and [Nerfies](https://nerfies.github.io/) project pages.

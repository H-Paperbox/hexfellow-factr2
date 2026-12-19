# FACTR HEX: project website

Website for our EECS C106A/206A final project (UC Berkeley, Fall 2026): FACTR HEX, reproducing FACTR 2's NEXT external torque estimator on the Hexfellow Maver X4. The icon is `images/factr_hex_icon.svg` (PNG copy beside it).

Live site, once GitHub Pages is on: https://h-paperbox.github.io/hexfellow-factr2/

## Files

```
index.html                 the whole page (HTML, CSS and JS in one file)
images/                    photos and figures
slides/                    final presentation (PDF and PPTX)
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
| `videos/hero.mp4` | Full-screen background on open | added: robot clip, then three teleop clips side by side, 9.8 s |
| `videos/push_truth_vs_est.mp4` | NEXT estimate vs. ground truth (sim); not shown on the page at the moment | added |
| `videos/next_real_free.mp4` | Introduction video reel, clip 3: free-motion data collection on the real Hexfellow | added |
| `videos/leader_to_sim.mp4` | Leader-arm teleop in simulation; not shown on the page at the moment | added |
| `videos/teleop_real.mp4` | Introduction video reel, clip 1: leader-arm teleop on the real Hexfellow | added |
| `videos/force_feedback_real.mp4` | Introduction video reel, clip 2: teleop with force feedback to the leader arm | 4:3 works best |
| `videos/compliance_real.mp4` | Introduction video reel, clip 4: admittance control at a fixed point on the real Hexfellow | added |
| `videos/reach_pull_sim.mp4` | Reach for an object, pushed away, come back (sim); not shown on the page at the moment | 4:3 works best |
| `videos/reach_pull_real.mp4` | Introduction video reel, clip 5: admittance control along a trajectory (reach for the bottle) on the real Hexfellow | 4:3 works best |
| `videos/compliance_trajectory.mp4` | Results, Closing the loop: tracking a line | added |
| `videos/compliance_fixed_goal.mp4` | Results, Closing the loop: holding a fixed goal | screen recording, any aspect (letterboxed) |
| (link) | Tripod mount | linked to Reno's repo, branch Add-tripod-mount: https://github.com/RenoZhao19/Hexfellow-Teleop-Leader-Arm-Design/tree/Add-tripod-mount/Tripod_mount |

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

The current hero (9.8 s, 1920x1080) is 5.4 s of the robot clip IMG_1074, a 0.6 s fade, then three teleop clips (IMG_0993, 0994, 0997) cropped to narrow strips and placed side by side for 5 s. Rebuild it with:

```bash
P="scale=-2:1080,crop=636:1080:(iw-636)/2:0,fps=30,setsar=1,format=yuv420p"
ffmpeg -i IMG_1074.mov -ss 5.5 -t 5.2 -i IMG_0993.mov -ss 9.5 -t 5.2 -i IMG_0994.mov -ss 1 -t 5.2 -i IMG_0997.mov -an -filter_complex \
  "[0:v]setpts=PTS-STARTPTS,scale=1920:1440:in_range=pc:out_range=tv,crop=1920:1080:0:60,fps=30,trim=0:5.4,setpts=PTS-STARTPTS,setsar=1,format=yuv420p,settb=AVTB[a];
   [1:v]setpts=PTS-STARTPTS,$P,pad=642:1080:0:0:0x0d1210[p1];[2:v]setpts=PTS-STARTPTS,$P,pad=642:1080:0:0:0x0d1210[p2];
   [3:v]setpts=PTS-STARTPTS,$P[p3];[p1][p2][p3]hstack=inputs=3,trim=0:5,setpts=PTS-STARTPTS,settb=AVTB[b];
   [a][b]xfade=transition=fade:duration=0.6:offset=4.8,format=yuv420p[out]" \
  -map "[out]" -c:v libx264 -preset veryfast -crf 26 -movflags +faststart videos/hero.mp4
```

Also refresh `images/hero_poster.jpg` (shown until the video starts): `ffmpeg -i clip.mov -frames:v 1 -vf scale=1600:-2 -q:v 4 images/hero_poster.jpg`.

## Still to fill in

Search `index.html` for `class="todo"` (highlighted in yellow on the page): real-robot results and the STL link. The slides button is commented out in the paper header; the step tags in Introduction (Done / In progress / Next) should be kept current.

## Publish

Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)` → Save. Every push to `main` updates the site in a minute or two.

Layout inspired by the [GEAR-SONIC](https://nvlabs.github.io/GEAR-SONIC/) and [Nerfies](https://nerfies.github.io/) project pages.

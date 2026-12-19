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

## Page structure

The four project sections are Introduction (`#intro`), Design (`#design`), Implementation (`#implementation`) and Results (`#results`). The team and reference links follow the results. Each topic has a stable anchor in `index.html`. The introduction can be edited independently of the design topics.

### Adding the three control diagrams

The three control figures show the signal path in text while the diagrams are being prepared. Save each graph under `images/`, find the corresponding figure in `index.html` and replace only its `<ol>…</ol>` with the image. Keep the figure ID and supply alt text describing the signals.

| Design topic | Figure ID | Suggested file |
|---|---|---|
| External force estimator | `estimator-graph` | `images/estimator.svg` |
| Force feedback | `feedback-graph` | `images/feedback.svg` |
| Compliant controller | `compliance-graph` | `images/compliance.svg` |

PNG files work as well. The image scales to the full article width and retains its aspect ratio.

## Media by section

| Section | Files |
|---|---|
| Header | `videos/hero.mp4`, `images/hero_poster.jpg` |
| Introduction | Five clips from Implementation and Results show teleoperation, force feedback, data collection, fixed-point compliance and the reaching task. |
| Design · Leader arms | `images/leader_cad.png` from the [leader CAD project](https://github.com/RenoZhao19/Hexfellow-Teleop-Leader-Arm-Design) (`Images/Bimanual_symmetric_overview.png`) |
| Design · Simulation | `videos/leader_to_sim.mp4`, `videos/push_truth_vs_est.mp4` |
| Design · Control panel | `images/panel_connection.webp`, `panel_trajectory.webp`, `panel_teleop.webp`, `panel_compliance.webp`, `panel_grasp.webp`: screenshots of the five panel pages, shown one at a time |
| Design · Compliant controller | `videos/compliance_trajectory.mp4` in the expandable simulation notes |
| Implementation · 3D printing | `images/leader_arms_tripod.jpg`, `images/leader_left_reference.jpg` |
| Implementation · Teleoperation and training | `videos/teleop_real.mp4`, `videos/next_real_free.mp4` |
| Results · External force estimate | `videos/teleop_in_contact.mp4` (camera clip over the estimated torque of the right arm, 8:7) |
| Results · Feedback and stationary sensing | `videos/force_feedback_real.mp4`, `videos/next_monitor_push.mp4` (camera clip over the estimated torque of each arm, 8:7), `images/weight_truth_vs_estimate.png` |
| Results · Admittance | `videos/compliance_real.mp4`, `videos/reach_pull_sim.mp4`, `videos/reach_pull_real.mp4` |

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

## Publish

Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)` → Save. Every push to `main` updates the site in a minute or two.

Layout inspired by the [GEAR-SONIC](https://nvlabs.github.io/GEAR-SONIC/) and [Nerfies](https://nerfies.github.io/) project pages.

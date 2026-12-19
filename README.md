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

The introduction (`#intro`) links to the estimator and its two applications. Eight topics follow the experiments across Design (`#design`, 01–02), Implementation (`#implementation`, 03–04) and Results (`#results`, 05–08). Model Evaluation (`#model-evaluation`) opens Results with the model inputs, simulation and hardware comparisons, and choice of model for live control. Each control diagram appears next to its hardware test. The final sections are Conclusion (`#conclusion`), Team (`#team`) and Materials (`#materials`). Existing topic anchors work in `index.html`.

### Control diagrams

Each diagram is an editable, standalone SVG. Select a figure on the page to zoom in or open the original SVG. The links between topics stay in the HTML captions.

| Section | File | Signal path |
|---|---|---|
| 06 · External torque estimator | [estimator.svg](images/estimator.svg) | Motor torque minus predicted free torque gives the residual. The external torque on the robot is the startup bias minus that residual. |
| 07 · Force feedback | [feedback.svg](images/feedback.svg) | The leader sends position commands to the robot. Its servos return the scaled and limited torque from 06 to the operator. |
| 08 · Admittance control | [compliance.svg](images/compliance.svg) | The fixed-goal view shows the joint model. The bottle reach shows one admittance block with a separate pause and resume signal to the planner. |

Teal arrows carry joint measurements. Orange arrows carry the same estimated external joint torque from 06 into either application. Dashed arrows mark startup sampling or control of path progress.

## Media by section

| Section | Files |
|---|---|
| Header | `videos/hero.mp4`, `images/hero_poster.jpg` |
| Introduction | Five clips from Implementation and Results show teleoperation, force feedback, data collection, fixed-point compliance and the reaching task. |
| Design · Simulation | `videos/leader_to_sim.mp4`, `videos/push_truth_vs_est.mp4` |
| Implementation · Leader arms | `images/leader_cad.png` from the [leader CAD project](https://github.com/RenoZhao19/Hexfellow-Teleop-Leader-Arm-Design) (`Images/Bimanual_symmetric_overview.png`) |
| Implementation · 3D printing | `images/leader_arms_tripod.jpg`, `images/leader_left_reference.jpg` |
| Implementation · Control panel | Five zoomable screenshots in the panel gallery. `images/panel_connection.webp`, `images/panel_trajectory.webp`, `images/panel_teleop.webp`, `images/panel_compliance.webp`, `images/panel_grasp.webp` |
| Implementation · Teleoperation and training | `videos/teleop_real.mp4`, `videos/next_real_free.mp4` |
| Results · Model Evaluation | The joint gain chart and metrics use data in `index.html`. `images/weight_truth_vs_estimate.png` compares known loads. |
| Results · External torque | `videos/teleop_in_contact.mp4` (pushing a box) and `videos/next_monitor_push.mp4` (stationary sensing) each pair camera footage with a synchronized torque plot. |
| Results · Force feedback | `videos/force_feedback_real.mp4` |
| Results · Admittance | `videos/compliance_real.mp4`, `videos/reach_pull_sim.mp4`, `videos/reach_pull_real.mp4` |
| Results · Compliant controller | `videos/compliance_trajectory.mp4` in the expandable simulation notes |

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

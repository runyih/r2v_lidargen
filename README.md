# R2V-LiDARGen project page

Static, build-free research project page. Open `index.html` or preview with `python3 -m http.server 8000`.

## GitHub Pages

In repository **Settings → Pages**, choose **Deploy from a branch**, branch **main**, folder **/(root)**. The intended URL is https://runyih.github.io/R2V-LiDARGen-project_page/.

The repository was private and Pages disabled when this version was prepared. Pages availability for a private repository depends on the account plan. Make visibility changes explicitly through the repository owner. The project page is public when Pages publishes it, even if its source repository remains private on eligible plans.

## Materials

- `assets/paper.pdf`: supplied arXiv-version manuscript, including author list and evaluation results.
- Five figure PNGs: rasterized from the supplied arXiv-source ZIP, with white margins trimmed for web display.
- `assets/results.mp4`: supplied 17.07-second supplementary video.
- `assets/fourcar.mp4`: web-compressed copy of the existing 19.32-second BEV four-vehicle demonstration on remote-admin-2. No inference was rerun.

The four-car source is `datasets_ours/pipelines/visualize/outputs/teaser_video_v2/bev/teaser_composite_bev.mp4` under `/mnt/hry_syh/codes/Cosmos-Drive-Dreams/cosmos-transfer-lidargen/` on remote-admin-2. Its report selects 7 of 20 candidate windows using temporal stability, low annotated yaw change and source-region coverage. It contains 140 frames across separate segments. This is a selected qualitative demonstration, not a temporal-consistency evaluation. The quantitative table continues to cite the manuscript's 400-frame held-out evaluation.

Use `build_fourcar_teaser_video.py` in `datasets_ours/pipelines/visualize/` to render existing inference outputs. From the project root, with its dependencies available:

```bash
python -m datasets_ours.pipelines.visualize.build_fourcar_teaser_video \
  --output-dir /absolute/path/to/codex_usage/fourcar-teaser
```

Default input paths are specified in that script. An existing output should be retained unless replacement is intended. Rendering reuses point clouds, rather than running diffusion inference.

The publication is labelled as a preprint; no acceptance or code/data release is claimed. Update citation metadata when the arXiv identifier is available. All manuscript, video and figure rights remain with their respective authors and rights holders.

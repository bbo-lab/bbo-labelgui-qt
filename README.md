# BBO-labelgui-qt
GUI for guided data labeling

## Installation
```sh
pip install bbo-labelgui-qt
```
On Windows with conda (e.g. Miniforge), install PySide6 from conda-forge first:
pip's PySide6 can fail to start there with
`ImportError: DLL load failed while importing QtWidgets: The specified procedure could not be found`.

```sh
conda install -c conda-forge pyside6
pip install bbo-labelgui-qt
```
If pip's PySide6 is already installed, remove it first:
`pip uninstall PySide6 PySide6-Essentials PySide6-Addons shiboken6`.

SVG sketches additionally need the native cairo library (see [Sketch files](#sketch-files)).
Standalone applications that need no Python installation are attached to each
[GitHub release](https://github.com/bbo-lab/bbo-labelgui-qt/releases).

## Running
1. Run with `labelgui [options ...]` or `python -m labelgui [options ...]`

The default INFO console output lists directly opened files: user defaults, job
configuration, videos, timestamp CSVs, sketches and their images, editable labels,
reference files, and saved resume state. At startup and each time/frame change it
prints the shared time, every camera's local frame index, and a table of stored
labels and references with coordinates, labeler, and annotation edit time (Unix
seconds). Reference indices in the table match the startup file log. Guesses and
deleted points are excluded; unavailable metadata is shown as `-`. Use
`--loglevel warning` to silence these INFO messages.

## Options
### Labeling mode
Run with `python -m labelgui [base data directory]`.
This starts a GUI in drone mode, for the use by assistants with limited options to influence how the program runs 
and where it saves. Set video reader options at startup with `--preload` and `--backend`:

```sh
python -m labelgui /path/to/data --preload 100 --backend iio
```

`--preload` accepts a non-negative frame count; `0` disables preloading. If omitted,
the reader's default is used. `--backend` defaults to `iio`. Both settings also apply
when video filters are changed. This expects the following file structure:
```
[base data directory]/
├── data/
│   └── user/
│       ├── user1/
│       │   └── jobs
│       │       └── labelgui_cfg.yml
│       ├── user2/
│       │   └── jobs
│       │       └── labelgui_cfg.yml
│       └── ...
└── user/
```
user1, user2,... will be presented in a selection dialog on startup. Jobs use
`.yml` or `.yaml` configurations; Python (`.py`) configurations are no longer supported.
Each file in `data/user/<user>/jobs/` is a selectable job. Without a selected job,
the application uses `data/user/<user>/labelgui_cfg.yml` (or `.yaml`).
When both extensions exist for the same job, `.yml` takes precedence.
#### Output
Marking results will be placed in `[base data directory]/user/[user]/[dataset]/`.

### Others
Use **View → Label labelers** or **View → Reference labelers** to uncheck authors
whose points you want to hide. The reference selection applies to all reference
files. These filters also affect trajectories and guessed labels; everyone is
shown by default. Points without author metadata appear under **Unknown labeler**.

To manipulate i.e. merge, add labels files, see `--help` for available options. 

## Job configuration

See [example/labelgui_cfg.yml](https://github.com/bbo-lab/bbo-labelgui-qt/blob/main/example/labelgui_cfg.yml) for a documented config
covering recordings, sketches, camera timestamps, reference labels, saving, and
controls. Supply your own videos and adjust its paths before opening the job.

Only `recording_folder`, `recording_filenames`, and `sketch_files` are required.
Defaults enable all cameras and controls, use the full recording time range and
frame-by-frame navigation, and save changed labels on exit. Autosave is disabled
unless enabled in the config.

Relative recording-folder, sketch, timestamp-CSV, labeling-times, and label-file paths resolve
from the job configuration's directory. Recording filenames resolve from
`recording_folder`. Absolute paths, BBO path placeholders (including `{file}`),
and BBO `!include:` directives remain supported. Plain relative paths supplied
by included files also resolve from the job config's directory; use `{file}` in
an included file for paths relative to that file.

Existing YAML field names are retained. Explicit settings override defaults;
omitted controls now default to enabled. Relative paths previously interpreted
from the working directory should be updated to be relative to the config file.

To restrict labeling to particular shared times (seconds), set `labeling_times`:

```yaml
labeling_times: [0.5, 1.25, 3.0, 7.5]
min_time: 1.0
max_time: 7.5
d_time: 0
```

This selects `1.25` and `3.0`: the minimum is inclusive and the maximum exclusive.
Alternatively, use `labeling_times: times.yml` for a file containing a YAML list,
or `labeling_times: times.txt` (also `.csv`) for numbers separated by whitespace
or commas, without a header; `#` comments are accepted. Supplied order and duplicates
are preserved, including when the time bounds remove entries. Each camera displays
the frame nearest the requested shared time.
Omit the option or use `null` to retain all camera timestamps. Empty lists,
nonfinite times, and selections emptied by the time bounds are rejected.

With `d_time: 0`, next/previous navigation follows the supplied sequence. For example,
`[3, 1, 1, 2]` visits all four entries, including both occurrences of `1`; previous
steps traverse them in reverse. Single label mode follows the same sequence.
Marked-frame navigation also follows it, skipping entries without labels.
Other step modes retain their time/camera-frame meaning and snap to the nearest
selected time chronologically. Manual time entry and trajectory selection choose
the matching occurrence closest to the current sequence position, retaining the
current occurrence if it already matches. The occurrence is preserved across
video-filter changes and saved for resume. After an outside-selection visit,
next/previous first returns to the next/previous allowed time chronologically,
then follows the sequence again. Assisted labeling's
**To next** is disabled when the next camera frame cannot be displayed at a
selected time. Loaded time-list files are logged at INFO, and their values
are saved in the processed configuration for reproducibility.

## Sketch files

The job's `sketch_files` list accepts legacy `.npy` sketches and versioned `.yml`
or `.yaml` sketches:

```yaml
version: "1.0"
sketch: images/bird.png
sketch_label_locations:
  beak_tip: [220, 80]
  eye: [140, 50]
```

`sketch` references an image file (for example PNG, JPEG, or SVG). Relative image paths
are resolved from the directory containing the sketch YAML file; absolute paths
are also supported. Coordinates are `[x, y]` in image pixels, with `[0, 0]` at the
top-left, x increasing to the right and y downwards. Landmark order follows the
YAML mapping order. The format version is required; currently `"1.0"` is supported.

See [example/sketch.yml](https://github.com/bbo-lab/bbo-labelgui-qt/blob/main/example/sketch.yml) for a complete example with an included
image. Existing `.npy` sketches continue to embed the image array and landmark
dictionary without requiring a version field.

SVG sketches are rasterized at their declared width and height, using 96 DPI for
physical units. If only a `viewBox` is specified, its width and height determine
the image size. Landmark coordinates refer to the rendered image's pixels, not
the SVG's internal coordinates when its `viewBox` uses a different scale or origin.
For a direct match, use `width="240" height="160" viewBox="0 0 240 160"`.
Transparency is preserved. See [example/sketch_svg.yml](https://github.com/bbo-lab/bbo-labelgui-qt/blob/main/example/sketch_svg.yml).
SVG rendering uses [CairoSVG](https://cairosvg.org/documentation/), included in the
project dependencies; its native Cairo library must also be available.

## Camera windows

Reference marker shapes can be configured per file:

```yaml
reference_labels_file: [references/first.yml, references/second.yml]
reference_labels_marker: ["x", "o"]
```

For a scalar `reference_labels_file` (`true`, `false`, `null`, or a filename), use
a single marker string, such as `reference_labels_marker: "s"`. For a file list,
provide a marker list of the same length. Omit the option to use `"x"` for every
file. Supported pyqtgraph symbols are listed in the example configuration.

Drag a camera's title bar out of the window, double-click it, or use its undock
button to float the camera view. Floating views request a normal window frame
for resizing, minimizing, and maximizing, and can be moved to another screen.
Use the floating camera's **Dock** button to return it to the main window.
Frame navigation, annotation, and keyboard shortcuts remain synchronized.

The View menu offers Tab and Tile arrangements for docked cameras, and
**Dock All Cameras** brings every floating camera back into the main window.

### Assisted marker placement

Set **Search radius (px)** in the Controls dock (positive integer, default 10).
**Alt + left-click** places the active marker on the brightest pixel within that
circular radius around the click. **To next** starts from the active marker's
recorded position, finds the brightest nearby pixel in the current camera's next
frame, labels it, and displays that frame. It advances one camera frame, regardless
of `dTime` or Single Label Mode. Alt-click otherwise follows normal placement's
Single Label Mode behavior.

The camera shown beside **To next** follows the selected camera tab or the last
camera clicked or focused. The button is disabled for an unassigned marker
(guesses do not count), an invalid radius, or the last available camera frame.
Searches use the filtered video before display contrast clipping, clip the circle
at image edges, and use mean RGB intensity for color images (ignoring alpha).
Equal maxima prefer the position closest to the search center. If no finite pixel
is found, the position and frame remain unchanged.

Use **View → Trajectories → Active marker** or **All markers** to overlay paths
from all annotated frames on each camera's current image. **Hidden** (the default)
turns them off. Paths connect recorded positions in frame order, including across
gaps in labeling; guesses and reference labels are excluded. Small dots show the
recorded positions, and paths update when annotations or the active marker change.
Enable **View → Trajectories → Only points in allowed time selection** to hide
samples outside `labeling_times` and `min_time`/`max_time`. This works with either
active-marker or all-marker trajectories and preserves the connections between
remaining samples. Set `trajectory_only_allowed_times: true` in the job YAML to
enable it initially (default: `false`). Filtering uses the same frame eligibility
rules as clicking trajectory points.

**Shift + left-click** selects the nearest visible label marker or trajectory
point; clicking directly on a dot is not required. Selecting a trajectory point
jumps to that camera frame. Current label markers take priority when positions
coincide. Plain left-click always places a label, including over a trajectory.
If the marker belongs to another sketch, that sketch
is selected too. Navigation respects `min_time`, `max_time`, and `labeling_times`:
an explicit time list must contain a shared time displaying that exact camera
frame. Clicking an excluded point leaves the time and active marker unchanged
and logs an INFO message with its marker, camera, frame, and time. Alt/Ctrl clicks
and right-clicks retain their editing actions.

Enable **View → Trajectories → Allow clicks outside time selection** to visit
excluded points at their camera timestamp. Set `trajectory_allow_outside_times: true`
in the job YAML to enable this initially (default: `false`). Such visits
are logged at INFO and do not modify the configured selection. Normal
next/previous navigation returns to the selected times. Disable the trajectory
time filter above to make excluded points visible and clickable.

**View → Reference trajectories** provides the same Hidden, Active marker,
All markers, time-filter, and outside-selection options independently for reference
files. Paths are red, use each file's `reference_labels_marker` symbol, and remain
separate for each file and marker. They show recorded samples across frames,
independently of the current-frame **Only Display Annotated** reference filter.
**Ctrl + left-click** selects the nearest visible reference marker or reference
trajectory point; selecting a trajectory jumps to its camera frame and marker.
Current reference markers win ties. This never copies or edits reference points.
Shift-click continues to select editable labels and their trajectories.

The reference menu's initial time options can be set separately in YAML:

```yaml
reference_trajectory_only_allowed_times: false
reference_trajectory_allow_outside_times: false
```

## Standalone application
Every tag builds one-folder applications for Windows, macOS (Apple Silicon) and
Linux with PyInstaller (`.github/workflows/build.yml`) and attaches them as
`labelgui-<tag>-<platform>` archives (`.zip`, or `.tar.gz` on Linux to keep the
library symlinks) to the tag's GitHub release. Unpack an archive and run
`labelgui/labelgui [options] INPUT_PATH` (`labelgui\labelgui.exe` on Windows)
with the same options as `python -m labelgui`. The macOS build is not signed: clear
the download quarantine with `xattr -dr com.apple.quarantine labelgui` first.

A manual run (Actions → Build application → Run workflow) builds without a
release and keeps the archives as workflow artifacts for 7 days; given an
existing tag, it builds that tag and attaches the archives to its release
(e.g. when a tag's build failed).

To build locally, install the package and PyInstaller, then run
`pyinstaller --noconfirm packaging/labelgui.spec`; the application is in
`dist/labelgui/`. SVG sketches need the native cairo library at build time
(e.g. `apt install libcairo2`, `brew install cairo`, or MSYS2's
`mingw-w64-ucrt-x86_64-cairo` on Windows); PyInstaller bundles it.

## Development

Application logic lives in `labelgui/core`; Qt views bind to a `LabelingSession`.
See [architecture and testing](https://github.com/bbo-lab/bbo-labelgui-qt/blob/main/docs/architecture.md) for ownership, formats,
threading, and examples of using the session without a GUI.

### Publishing to PyPI
Bump `__version__` in `labelgui/__init__.py` (or run `hatch version patch`), commit,
and push a matching tag (`v0.2.3` for version `0.2.3`). The tag starts
`.github/workflows/publish.yml`, which builds with hatch and uploads to PyPI through
trusted publishing; it refuses tags that do not match the package version. Setup
steps are in the workflow file's header.

To publish by hand instead:

```sh
hatch build --clean   # writes the sdist and wheel to dist/
hatch publish         # uploads dist/*; asks for a PyPI API token (user: __token__)
```

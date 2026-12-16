# FORCE Acoustics

View, measure and analyse time-matched underwater acoustic recordings, side by side and on one clock.

![The EK80, ADCP, Gemini and Gemini 3D viewers on one segment](docs/images/overview.png)

| Instrument | What you see | Files read |
|---|---|---|
| Kongsberg EK80 echosounder | An echogram per channel and a single-ping plot | `*.raw` |
| BioSonics DTZ Explore split-beam echosounder | An echogram, the instrument's tilt and a single-ping plot | `*.rtpx` |
| Nortek Signature 500 ADCP | Velocity (beam, XYZ, ENU), amplitude and correlation over time, and a profile | `*_slant_*.csv`, `*_vertical_*.csv` |
| Tritech Gemini multibeam sonars | Each sonar's image, as a fan or a beam-by-range grid | `*.glf`, `*.dat` |
| Tritech Gemini, two sonars at right angles | Both fans in one 3D scene | `*.glf`, `*.dat` |

All times are UTC. The ADCP is placed in time by the controller's clock, not its own.

**New in 0.3:**
- [Gemini analysis](#gemini-analysis): filter, integrate, difference and convolve pings, then detect and classify targets.
- [Remote jobs](#remote-jobs): run an analysis on a Linux machine and collect the results later.
- Faster windows and analyses, using less memory.

**Contents:** [Install](#install) · [Opening data](#opening-data) · [Viewers](#viewers) · [Working in a viewer](#working-in-a-viewer) · [Measuring](#measuring) · [Annotating](#annotating) · [Sessions](#sessions) · [Gemini analysis](#gemini-analysis) · [Remote jobs](#remote-jobs) · [Command line](#command-line) · [Things to know](#things-to-know)

## Install

1. Download **FORCE-Acoustics-setup.exe** from the [latest release](https://github.com/FundyFORCE/FORCE-Acoustics/releases/latest).
2. Run it. It is not code-signed, so Windows may say it *protected your PC*: choose **More info**, then **Run anyway**.
3. Tick the viewers you want and choose **Install**.

It installs for your account only, without administrator rights, into `%LOCALAPPDATA%\Programs\AcousticAnalysis`, and opens session files (`.aasession`) with a double click.

- **Update:** the loading window offers new releases, or run `acoustic_analysis update`.
- **Add or remove viewers:** **Manage modules...** in the loading window.
- **Uninstall:** *Settings > Apps > Installed apps*, or `acoustic_analysis uninstall`.

The release page explains how to install without internet access.

## Opening data

Start **FORCE Acoustics** from the Start menu.

![The loading window](docs/images/loading.png)

1. Tick the **data to load**. **Segment** ticks EK80, ADCP, Gemini and Gemini 3D together.
2. Keep **Link the windows to one playback clock** ticked to play them together.
3. Choose **where the data is**: this computer, or an SFTP or SSH server.
4. Choose the **annotation files** to use: new ones, or a set already beside the data. See [Annotating](#annotating).

![Choosing the annotation files](docs/images/load-annotations.png)

A *segment folder* holds one stretch of a recording: ADCP `.csv` files, a Gemini `.glf` and an EK80 `.raw`. The [`segment`](#segment) command cuts a run into them. For the DTZ, choose the folder of `.rtpx` files.

**Several at once:** **Ctrl**+click or **Shift**+click to select folders or files, then **Open selected**. They open on one time axis.

**On a server:** sign in with a password or a private-key file. Use **SFTP**, or **SSH** if the server has no SFTP.
- Only the files needed are downloaded, and they are kept in a cache.
- You are asked to trust a new server's key. A key that has changed is refused.
- The password is never saved.

## Viewers

In every viewer, scroll to zoom the time axis, drag to pan, double-click to reset and click to choose a ping.

### EK80

![The EK80 viewer](docs/images/ek80.png)

- An **echogram** per channel. Each ping is at its own time, so pauses show as gaps.
- The **ping plot** shows the chosen ping, with a line per channel and transducer sector.
- **Colour** sets the dB limits. **View** flips the depth and limits the range.

Levels are `10 log10 |z|²`, not calibrated.

### DTZ

![The DTZ viewer](docs/images/dtz.png)

Like the EK80 viewer, with the instrument's pitch and roll under the echogram. The chosen ping is read at full resolution (1.5 cm per sample). Levels are `20 log10` of the amplitude, not calibrated.

### ADCP

![The ADCP viewer](docs/images/adcp.png)

- A **panel** per beam (1 to 4 and the vertical beam 5), and a **profile** of the chosen ping.
- **Data** chooses beam velocity, amplitude, correlation, XYZ or ENU, and hides velocities under a **correlation limit** (25 % by default).
- **Colour** sets the limits. **Auto** holds nearly all of the values.

### Gemini

![The Gemini viewer](docs/images/gemini.png)

- One image per sonar, as a **Sector** or a **Raw grid** (**View** menu).
- **Sonars** sets each sonar's ping and whether it follows the clock.
- Hover to read the range, bearing, beam and intensity.
- **Analysis** opens the [Gemini analysis](#gemini-analysis) window.

### Gemini 3D

![The Gemini 3D viewer](docs/images/gemini-3d.png)

- Drag to turn, scroll to zoom, double-click to reset.
- **Orientation** turns or mirrors both fans. The real mounting is not in the data.
- **Sonars** sets each fan's ping, white level and opacity.
- Annotations from the Gemini viewer are shown here.

## Working in a viewer

**Panels.** The **Show:** bar lists the panels. Choose one, or click **⛶** on it, to fill the window with it. Keys: **1** to **9** a panel, **[** and **]** the previous and next, **0** or **Esc** all.

![The 38 kHz echogram on its own](docs/images/focus.png)

**Playback.** **⏴**, **Play** and **⏵** are on the menu bar. **Playback** sets the speed in seconds of data per second (0.1 by default). Linked windows share one clock: play, pause, the speed and a chosen ping show in all of them.

**Echograms** never hide an echo when zoomed out: each pixel shows the highest level it covers. Readouts and measurements always use the full data.

## Measuring

![Measuring a box on an EK80 echogram](docs/images/measure.png)

Press **Measure**, then draw a line, box, ellipse or polygon on a 2D plot.

- The window shows the figure's size, and the count, lowest, highest, mean, median and standard deviation of the values in it.
- A line gets a profile. A shape gets a 3D view, a histogram and the mean along each axis.
- **Edit / export...** styles a plot and saves it as PNG or JPEG.

**Analyse the whole dataset...** applies the figure to every ping:
1. Choose how each ping is reduced: mean, mean power, a percentile, a count above a threshold and so on.
2. Add steps: a moving average, resampling, a z-score, or a threshold that finds events.
3. Run it on the loaded data or another folder. Export the result as CSV, or save the specification to use again.

## Annotating

![The annotate window with its file list open](docs/images/annotate.png)

Press **Annotate** (one button per sonar in the Gemini viewer), tick **Annotate** in its window, draw a shape and name it.

| Tool | How to draw |
|---|---|
| Select | Click a shape. Drag it to move it, or its handles to reshape it. **Delete** removes it. |
| Ellipse | Drag out its box. |
| Polygon | Click the corners. Double-click or **Enter** closes it. |
| Freehand | Draw with the button down. |
| Range band, Bearing wedge | (Gemini) Drag between two ranges or two bearings. |

- The **Annotations** list finds, edits and deletes shapes. Annotated pings have a star on the timeline. **Ctrl+Z** undoes.
- Every change is saved at once, in one file per instrument: `<name>_gemini.csv`, `<name>_ek80.csv` and so on, in the data's `annotations` folder.
- The **File** box switches to another file, including those of other programs (`gemini_<name>.csv`).

## Sessions

**File > Save session...** saves the open windows, their settings and where the data is, as one `.aasession` file. Linked windows save together. The data is not copied.

Open a session from the **File** menu, the loading window or with a double click. Data from a server is downloaded again after you sign in.

## Gemini analysis

![The Gemini analysis window](docs/images/gemini-analysis.png)

**Analysis** in the Gemini viewer runs each ping through a path of steps. The recorded ping and the result are shown together, and change as you change the steps.

1. **Start from an example**, or add your own steps. Reorder them with the arrows, or switch one off with its tick box.
2. Step through pings with **⏴** and **⏵** to check the result.
3. **Run** to process the chosen pings and chart the detections. Click the chart to show a ping.

| Step | What it does |
|---|---|
| **Mask** | Leaves out annotated areas, and near or far ranges |
| **Smooth** | Median or mean over 3, 5 or 7 cells |
| **Background** | Mean, median, percentile or running mean of each cell over time |
| **Integrate or differentiate** | Adds up pings, or takes their rate of change, by the time between them. Integrals are divided by the time covered, or normalised by the noise floor, a set level or the surrounding cells |
| **Convolve** | Weighted mean over pings, across the swath, along the range, or all three. Runs on the processor, or a graphics card if you choose |
| **Difference** | Change from an earlier ping, a chosen ping, the background, or the pings either side |
| **Threshold** | A fixed level, a level above the background, or a number of standard deviations |
| **Group** | Joins cells into detections and keeps those of a plausible size |
| **Classify** | Labels detections with a trained model (`.mlm`). Features of a track, such as speed, cannot be measured on one ping |

- **Save...** keeps the recipe as a `.aagemini.json` file, for other recordings, the command line or a remote job.
- **Export** writes detections or pings as CSV, pictures as PNG, or every value as NumPy `.npz`.
- **Save the processed images** writes `.glf` logs with the detections as annotations, which the Gemini viewer opens.

Detections are candidates to look at, not identifications. The example levels need tuning to your recording.

## Remote jobs

![The Remote jobs window](docs/images/jobs.png)

Run a Gemini recipe on a Linux computer you can reach with SSH. You can close the window, or your computer, while it runs. Open it with **Remote jobs...** in the loading window, or **Run on a machine...** in the Gemini analysis window.

1. **+ Add** a machine: its address, your user name, and a key file or password. If the data is on another machine, give that too.
2. **Install the worker** when asked. This copies a small program, `aa-worker`, that runs on any 64-bit Linux. **Update** appears when it is older than this release.
3. **New job...**: choose the recipe, the data and what to write. **Browse...** picks folders on the machine.
4. Watch the progress, then **Save results**.

- Jobs run one at a time, at low priority, on half of the machine's threads unless you choose otherwise.
- Data from another machine is copied for the job and deleted after it.
- Passwords are never saved on this computer. A data machine's password is kept on the job machine only until the data is copied.

From a terminal (`AA_SSH_SECRET` holds the password or key passphrase):

```powershell
acoustic_analysis jobs add lab me@lab.example --key ~/.ssh/id_ed25519
acoustic_analysis jobs deploy lab --trust-new
acoustic_analysis jobs submit lab --recipe my_recipe.json --input /data/seg_0005 --name seg5
acoustic_analysis jobs list lab
acoustic_analysis jobs fetch lab JOB_ID detections.csv
```

## Command line

`acoustic_analysis --help` lists every option.

```
acoustic_analysis                                    the loading window
acoustic_analysis summary <DATA_DIR>                 what a run holds
acoustic_analysis segment <DATA_DIR> <OUT_DIR>       cut a run into segments
acoustic_analysis logs <DATA_DIR>                    summarise the acquisition logs
acoustic_analysis plot <PATH>... --all               open the viewers
acoustic_analysis analyze --spec SPEC.json <PATH>... run an analysis over every file
acoustic_analysis jobs ...                           run and fetch jobs on other machines
acoustic_analysis session open | info <FILE>         open or describe a session
acoustic_analysis modules list | install | update | remove
acoustic_analysis update                             install the latest release
```

### `segment`

Cuts a run into segments, each from one ADCP burst to the next, in the original file formats. The files of a run can be at any depth below its `ADCP`, `EK80`, `Gemini` and `logs` folders.

```
acoustic_analysis segment D:\Run D:\Run\segmented
```

| Option | Effect |
|---|---|
| `--dry-run` | Write `manifest.csv` only |
| `--resume` | Keep output files that are already complete |
| `--burst-gap-s N` | Pings up to N seconds apart form one burst (default 5; 0: a segment per ping) |
| `--jobs N` | Worker threads (use 1 on spinning disks) |
| `--fsync` | Flush each file to disk: slower, but safer |

Data before the first ADCP ping is left out.

### `plot`

```
acoustic_analysis plot D:\Run\segmented\seg_0002 --all --link
acoustic_analysis plot D:\Run\segmented --segment 2 --ek80 --index 10
```

| Option | Effect |
|---|---|
| `--ek80`, `--adcp`, `--gemini`, `--gemini-3d`, `--dtz` | Open that viewer |
| `--all` | Open the four segment viewers, or those in `--windows ek80,adcp` |
| `--link`, `--link-file FILE` | Share one clock, also between windows opened one by one |
| `--annotations FILE` | Use the annotation set of `FILE` |
| `--segment N`, `--index N` | The segment, and the ping to start at |
| `--timestamp`, `--timestamp-diff` | Plot the record times, or the gaps between pings (`--out FILE.svg` saves it) |

### `analyze`

Runs a specification saved by a viewer over any amount of data.

```
acoustic_analysis analyze --spec band.json --out band.csv D:\Run\segmented
acoustic_analysis analyze --spec recipe.aagemini.json --out detections.csv D:\Run\segmented
```

- **`--summary FILE`** writes the statistics and events as JSON.
- **Gemini recipes** give a table: `--table detections` or `pings`. `--values FILE.npz` and `--images FOLDER` write the processed values and logs. `--annotations FILE` is for masks.
- **`--remote sftp://USER@HOST/PATH`** streams the files here. **`--remote ssh://USER@HOST/PATH`** runs the analysis there, if `acoustic_analysis` is installed. Recipes need `ssh://`.

### `logs`

Lists each node's files, pings, restarts, warnings and errors. `--run STAMP` picks a run, `--all` reads every run and `--top N` sets how many messages are listed.

## Things to know

- **Levels are not calibrated.** EK80 split-beam angles and Sv are not shown.
- **Gemini:** the sign of the bearing and the mounting of the sonars are not confirmed. A recipe needs pings of one layout: a sonar whose beam count or range scale changes during the recording is refused.
- **ADCP:** velocity signs are not confirmed, so treat XYZ and ENU as indicative.
- **DTZ:** the format is not published, so the reader is reverse engineered.

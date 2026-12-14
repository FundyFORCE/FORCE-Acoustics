# FORCE Acoustics

FORCE Acoustics views time-matched underwater acoustic recordings side by side and on one clock. It can also cut a long recording run into short segments.

![The EK80, ADCP, Gemini and Gemini 3D viewers on one segment](docs/images/overview.png)

| Instrument | What you see | Files read |
|---|---|---|
| Kongsberg EK80 echosounder | An echogram per channel and a single-ping plot | `*.raw` |
| BioSonics DTZ Explore split-beam echosounder | An echogram, the instrument's tilt and a single-ping plot | `*.rtpx` |
| Nortek Signature 500 ADCP | Beam, XYZ or ENU velocity, amplitude and correlation over time, and a profile | `*_slant_*.csv`, `*_vertical_*.csv` |
| Tritech Gemini multibeam sonars | Each sonar's image, as a fan or as a beam-by-range grid | `log_*.glf` |
| Tritech Gemini, two sonars at right angles | Both fans in one 3D scene | `log_*.glf` |

All times are UTC. The ADCP is placed in time by the controller's clock, not its own.

**Contents:** [Install](#install) · [Opening data](#opening-data) · [The viewers](#the-viewers) · [Working in a viewer](#working-in-a-viewer) · [Measuring](#measuring) · [Annotating](#annotating) · [Command line](#command-line) · [Things to know](#things-to-know)

## Install

1. Download **FORCE-Acoustics-setup.exe** from the [latest release](https://github.com/FundyFORCE/FORCE-Acoustics/releases/latest).
2. Run it. The program is not code-signed, so Windows may say it *protected your PC*: choose **More info**, then **Run anyway**.
3. Tick the viewers you want and choose **Install**.

Setup installs for your user account only, with no administrator rights, into `%LOCALAPPDATA%\Programs\AcousticAnalysis`. It adds **FORCE Acoustics** to the Start menu, and makes session files (`.aasession`) open in FORCE Acoustics with a double click.

- **Updates:** the loading window tells you when a new release is out and installs it for you. From a terminal: `acoustic_analysis update`.
- **Adding or removing viewers:** use **Manage modules...** in the loading window.
- **Uninstalling:** go to *Settings > Apps > Installed apps*, or run `acoustic_analysis uninstall`.

The release page lists the other downloads, including how to install on a computer without internet access.

## Opening data

Start **FORCE Acoustics** from the Start menu, or run `acoustic_analysis` with no arguments. The loading window opens.

![The loading window](docs/images/loading.png)

1. Under **Data to load**, tick each kind of data to open: EK80, ADCP, Gemini, Gemini 3D or DTZ, one or several. **Segment** ticks the first four together, the data of segment folders.
2. Leave **Link the windows to one playback clock** ticked to have the viewers play together.
3. Under **Where the data is**, choose:
   - **This computer**: browse to the folders or files and choose them.
   - **SFTP server** or **SSH server**: see [Data on another computer](#data-on-another-computer).
4. Once the data is chosen, choose the **annotation files** the windows keep their annotations in: new ones, under a name you give, or a set already beside the data. See [Annotating](#annotating).

![Choosing the annotation files](docs/images/load-annotations.png)

The viewers open, one window each, and the loading window closes. Every viewer's **File > Load** menu opens more data the same way, in new windows.

**Several segments or files at once.** In the folder browser, click an entry to select it. **Ctrl**+click adds or removes an entry, and **Shift**+click selects a range. Double-click a folder to go into it. **Open selected (N)** opens one set of windows that shows all of them on one time axis. The windows open straight away and read the data in the background, showing their progress and the time left. Data on another computer is downloaded first, with one progress bar for everything selected.


A *segment folder* holds the files of one stretch of a recording: the ADCP `.csv` files, a Gemini `.glf` and an EK80 `.raw`. The [`segment`](#segment-cut-a-run-into-segments) command makes them from a whole run. For the DTZ viewer, choose the folder that holds the `.rtpx` files. To open DTZ data with segment data, select both folders: each window shows the data of its own kind, and a window with no data of its kind in the folders chosen is not opened.

### Data on another computer

Enter the host, port (22 by default), user name and either a password or a private-key file, then choose **Connect**. Browse to a segment folder and choose **Open this folder**.

- **SFTP** is the usual choice. Use **SSH** for a server that has no SFTP: it lists and reads the folders with shell commands.
- Only the files the chosen viewers need are downloaded. They are kept in a local cache, so opening the same segment again is quick. **Clear downloaded segments...** in the sign-in form empties the cache.
- The first time you connect to a computer, its key fingerprint is shown and you choose whether to trust it. A known computer whose key has changed is refused.
- The password is never saved. The host, user, key file and start folder are filled in next time.

## The viewers

In every viewer, the scroll wheel zooms the time axis, dragging pans it and a double-click resets it. A click chooses a ping. The plots that share a time axis zoom together.

### EK80

![The EK80 viewer](docs/images/ek80.png)

- **Echograms:** one per channel, with time across and range down. Each ping is a column at its own time, so pauses in the recording show as gaps.
- **Single ping:** the chosen ping on the right, one line per channel. A channel with several transducer sectors also gets a line per sector. Drag the plot's left edge to resize it.
- **Ping times:** the timeline at the bottom marks every ping. Click a marker to show that ping.
- **Colour** menu: set **dB dark** and **dB white** per channel.
- **View** menu: **Flip depth** puts range 0 at the bottom, for an instrument on the seabed looking up. **Range from ... to ...** shows only part of the range.
- **Ping plot** menu: **Auto** refits the single-ping plot to every ping. **Fixed** keeps the limits you set, so that pings can be compared by eye.

Levels are `10 log10 |z|²` of the samples. They are not calibrated, so compare shapes rather than absolute dB.

### DTZ

![The DTZ viewer](docs/images/dtz.png)

The DTZ viewer works like the EK80 one, with the instrument's pitch and roll plotted under the echogram. Open the folder that holds the `.rtpx` files. A long deployment loads in seconds, and the chosen ping is read again at full resolution (1.5 cm per sample) for the single-ping plot.

Levels are `20 log10` of the amplitudes in the file and are not calibrated. Pitch and roll are indicative only.

### ADCP

![The ADCP viewer](docs/images/adcp.png)

- **Panels:** one per beam: beams 1 to 4 and the vertical beam 5. Time runs across and distance along the beam runs down.
- **Data** menu:
  - Choose what to show: **Beam velocity**, **Amplitude**, **Correlation**, **Velocity XYZ** or **Velocity ENU**. XYZ and ENU replace beams 1 to 4 with the three components and the error velocity.
  - **Correlation limit** hides velocities whose correlation is below it. 25 % is the default, and 0 turns it off.
  - For ENU, say whether the instrument looks up or down.
- **Colour** menu: set the colour limits. **Auto** picks limits that hold nearly all of the values. Velocity is drawn blue through white to red about zero.
- **Profile:** the chosen ping against distance, on the right.

Open the folder of all the segments to see the whole record on one time axis, or a single `seg_NNNN` folder to see just that burst.

### Gemini

![The Gemini viewer](docs/images/gemini.png)

The viewer shows one image per sonar, side by side.

- **View** menu: choose **Sector**, the fan seen from above, or **Raw grid**, with beams as rows and range bins as columns. Set the **white level** of each sonar.
- **Sonars** menu: each sonar has its own ping slider. Its **plays** box chooses whether it follows the clock.
- **Hover** over an image to read the range, bearing, beam and intensity under the pointer.
- **Ping times:** the timeline marks every ping of every sonar. Click a marker to show that ping. Scroll over it to zoom in time and drag to move along; double-click shows the whole recording again.

### Gemini 3D

![The Gemini 3D viewer](docs/images/gemini-3d.png)

This viewer shows two sonars mounted at right angles in one scene: one fan lies flat and the other stands upright.

- Drag to turn the scene and scroll to zoom. Double-click or **Reset view** goes back to the start.
- **Orientation** menu: turn both fans together with **yaw**, **pitch** and **roll**, or **mirror** them. The real mounting can't be read from the data. If the fans face the wrong way, try **mirror** or a roll of 180°.
- **Sonars** menu: show or hide each sonar, and set its ping, white level and opacity. **Fade weak echoes** lets you see through the water to strong echoes.
- **View** menu: fan outlines, and the annotations made in the Gemini viewer.

## Working in a viewer

Each window has one menu bar. Its menus open over the data and close again when you click the menu title again or click on the data, so the data keeps the whole window.

| Menu | What it holds |
|---|---|
| **File** | Load more data (from this computer, over SFTP or over SSH), and Exit |
| **Playback** | Rewind, the speed, and whether to loop at the end |
| **View** | Flip depth, the range shown, the image type, outlines |
| **Data** | (ADCP) what to show and the correlation limit |
| **Colour** | Colour limits |
| **Orientation**, **Sonars** | (Gemini) how the fans are turned, and each sonar's ping |
| **Ping plot**, **Profile plot** | The scale of the plot on the right |
| **Measure**, **Annotate** | Open the [Measure](#measuring) and [Annotate](#annotating) windows |
| **Help** | Mouse and keyboard reminders |

At the right end of the bar are **⏴** (back one ping), **Play/Pause**, **⏵** (forward one ping), the clock time and the ping slider with `<` and `>`. The Gemini viewers have a ping slider for each sonar in their **Sonars** menu instead.

### Panels and focus

Each set of data is shown in its own framed panel: a header with its colour, its name and the ping on show with its date and time, the data, and a line of details under it. In the EK80, ADCP, Gemini and DTZ viewers, the **Show:** bar under the menus lists the panels:

| Viewer | Panels |
|---|---|
| EK80 | each channel, and the ping plot |
| ADCP | each beam, and the profile plot |
| Gemini | each sonar |
| DTZ | the echogram, the tilt plot and the ping plot |

Choose a panel there, or click **⛶** on its header, to show it on its own across the whole window. Choose another to switch straight to it. **All**, the lit button again or **🗗** on the header shows every panel again. Keys: **1** to **9** show that panel, **[** and **]** the previous and next, **0** or **Esc** all of them (not while annotating or measuring). The timeline stays at the bottom, with the panel on show drawn more strongly. A saved session remembers the panel on show.

![One panel shown on its own: the 38 kHz echogram of the EK80 viewer](docs/images/focus.png)

### Playback and linked windows

Playback runs in data time. **Speed** (in the **Playback** menu) is seconds of data per second of real time, from 0.01 to 20. The default of 0.1 shows a tenth of a second of data each second. Each plot shows its most recent ping at or before the clock time. Choosing a ping anywhere moves the clock there, and the time axes scroll to keep up while playing.

Viewers opened together with **Link the windows to one playback clock** share one clock. Play, pause, a chosen ping, a step back or forward or a change of speed in one window shows in all of them, so you see what every instrument recorded at the same moment. Link only data from the same period: the clock runs through any time between the recordings.

### What the echograms show

An echogram with more pings or samples than the screen has pixels is never thinned out. Each pixel shows the **highest** level of the cells it covers, so a narrow strong echo stays visible when you zoom out, and zooming in brings back every cell. The background looks slightly brighter when zoomed out for the same reason. The hover readout, the single-ping plot and measurements always use the cells themselves.

## Measuring

![Measuring a box on an EK80 echogram](docs/images/measure.png)

Press **Measure** on the menu bar of the EK80, DTZ, ADCP or Gemini viewer to open the Measure window. Then draw on any 2D plot in that viewer:

- **Line**, **Box** and **Ellipse**: drag them out.
- **Polygon**: click each corner. Double-click, **Enter** or a click on the first corner closes it. **Backspace** removes the last corner and **Esc** drops the polygon.

The window shows the figure's size and position. A line gets its length, direction and slope. A shape gets its area. Then come the values under the figure: the number of cells, the lowest, highest (and where), mean, median and standard deviation, and for decibels the mean power as a level.

- **A line** gets a plot of the values along it.
- **A box, polygon or ellipse** gets a **3D view** of the data inside it, with the value as both height and colour.
  - **Raw** draws each cell as a block. **Smoothed** draws a shaded surface, smoothed over the number of cells you choose.
  - Drag to turn the view. **Ctrl** and the wheel zoom, and a double-click resets it.
  - Below the 3D view are a histogram and the mean along each axis.

While the Measure window is open, drawing measures instead of panning. Untick **Measure** to use the plots as usual. Only the last figure is kept. A saved session keeps it, along with the analysis being set up. A Gemini figure is measured again on every ping, so its numbers follow the data while playing.

### Customising and exporting a plot

Every plot in the Measure window has an **Edit / export...** button: the profile, the 3D view as a heat map, the histogram and the two mean plots. The results of an analysis have one too. Each button opens the plot in a window of its own, with a preview drawn at the size it will be saved. In that window you can change:

- the title, the axis labels and the font sizes;
- the size in pixels and the scale;
- the background, axis and grid colours, and whether there is a grid or a legend;
- the axis limits, a log y axis and whether range runs down;
- the colour, width, dash and markers of each line;
- the colour map and limits of a heat map.

**Save as PNG / JPEG...** writes exactly what the preview shows. The preview is redrawn, and the file written, in the background, so the window never stalls.

### Analysing the whole dataset

**Analyse the whole dataset...** in the Measure window turns the figure into an analysis of every ping, not just the ones on show. The analysis is made of:

- **Region:**
  - on an echogram, the range band the figure covers;
  - on a Gemini plan view, the figure itself, in metres;
  - on an ADCP panel, the range band of that panel's field and beam.

  The limits can be typed in.
- **Per ping:** mean, mean power (dB), median, lowest, highest, standard deviation, a percentile, the count or fraction above a threshold, or the range of the highest value.
- **Then**, in any order:
  - a moving average over N pings or T seconds;
  - resampling to a fixed interval;
  - the difference from the first value;
  - a z-score;
  - a threshold that turns the series into events, each with a start, an end and a duration.

**Run on** the loaded data, or another folder on this computer. The analysis runs as a separate program (`acoustic_analysis analyze`, see [Command line](#command-line)), which reads the files in parallel and one at a time, so a dataset larger than memory is fine. The status bar at the bottom of the window shows its progress and the time left, with a Cancel button.

The result shows as:
- a time series;
- a summary (n, mean, standard deviation, lowest, highest, percentiles);
- a histogram.

The result can be exported as CSV or sent to the plot editor. Specifications can be saved and loaded as JSON, to run the same analysis on another day's data.

## Sessions

**File > Save session...** in any viewer asks for a name and a folder, and saves the session as one file, `<name>.aasession`. It holds:
- which windows are open on which data;
- whether they are linked, and the time on the shared clock;
- the state of each window: the ping, colour levels, view settings, measure figure and analysis, the panel on show;
- where each window was on the screen and its size;
- where the data came from: its folder on this computer, or the server, user and path it was downloaded from.

Annotations are saved in the annotation files chosen when the data was opened, usually in the `annotations` folder of the segment opened first; the session records which file each window uses, and each window opens with it again. Data on this computer is not copied anywhere else. For data downloaded from another computer, whose local copy may be cleared, the annotation files are also copied next to the session file, into `<name>.annotations`. When the session is opened, they are put back beside the data where it has none (data downloaded again, or a cleared download cache), or where the session's copy is newer. A file that is replaced is kept as `<file>.bak`. Annotations made since the save are kept.

All the windows linked to it save themselves into the same file. The data itself is not copied or moved, so a session file is small and can be kept or shared anywhere.

**File > Open session...** or **Open session...** in the loading window lists the `.aasession` files of a folder; pick one and press **Open**, or double-click it. Double-clicking a session file in File Explorer, or `acoustic_analysis session open <FILE>`, does the same: it opens the same windows on the same data, each as it was and where it was. Data on this computer is read from where it is. Data that came from another computer is loaded again: for each server, a sign-in form opens with the server, port, user and key file filled in, and asks for the password. **Use the copy here** skips signing in when the earlier download is still in the cache, and **Skip** opens the session without that server's data. `session info <FILE>` lists what a session holds and where its data is now.

## Annotating

![The Gemini 852 annotate window, with its annotation file list open](docs/images/annotate.png)

Press **Annotate** in the EK80, ADCP or DTZ viewer, or **Gemini 852 annotate** (one button per sonar) in the Gemini viewer, and tick **Annotate** in its window. Then draw round something and name what it is. In the ADCP viewer a shape belongs to the panel it is drawn on: beam 1 keeps its shapes whether velocity, amplitude or correlation is shown, while the X, Y, Z and East, North, Up panels have their own.

| Tool | How to draw |
|---|---|
| Select | Click a shape to select it. Drag to move it, or drag its white handles to reshape it. **Delete** removes it. |
| Ellipse | Drag out the box it fits in. |
| Polygon | Click the corners. Double-click, **Enter** or the first corner closes it. |
| Freehand | Hold the mouse button down and draw. |
| Range band | (Gemini) Drag between two ranges. The band covers every bearing. |
| Bearing wedge | (Gemini) Drag between two bearings. The wedge runs out from the sonar. |

- **Features:** type a name and press **Enter**, or click one of the names you have used before. A shape can have several features. The next shape you draw with the same tool gets the same features. Choosing a different tool starts afresh, with none.
- **Changing an annotation:** the **Annotations** list in the window shows every annotation of the EK80, ADCP or DTZ viewer, or, for a Gemini sonar, those of the ping on show, each with its ping, date and time, shape, features and notes. Type in **find** to narrow it down. Click an annotation to select it and go to its ping, then change its features and notes, or press **Delete shape**. **Edit** also turns on **Annotate** with **Select**, so you can move or reshape the outline. **Delete** in the list removes it straight away. Without annotating, clicking a shape on the data selects it and opens the window.
- **Finding annotations:** annotated pings get a yellow star on the timeline. **prev annotated** and **next annotated** jump between them. **Undo** or **Ctrl+Z** steps back.
- **Annotation files:** after you choose the data, the Load dialog asks where the annotations go. **Create new annotation files** takes a name and makes one file per instrument, the name with the instrument added: `<name>_gemini.csv`, `<name>_ek80.csv`, `<name>_adcp.csv`, `<name>_dtz.csv`. They go in the `annotations` folder of the first segment opened, or a folder you choose. **Use existing annotation files** lists the sets already beside the data, or **Browse for a file...** picks any file of a set. The files are created as soon as you choose, and every window opened together, linked or not, uses the same set. Files from before sets had names (`annotations/gemini.csv`) still open as the set with no name. Files written by other programs may put the instrument first (`gemini_unet-artifacts.csv`): they are sets too.
- **Changing annotation file:** the **File** box in the Annotate window shows the file in use. It lists the other files of the same instrument beside it, for example your own `seg_0005_gemini.csv` and another program's `gemini_unet-artifacts.csv`, and **Browse...** opens any other `.csv` (a file that is not there yet is created). Changes are saved to the file left before the other is opened. A saved session reopens the window with the file in use.
- **Saving:** every change is saved at once, to the window's file of the set. **Save session** records the files, and each window opens with the same file again; for data downloaded from another computer, whose folder is in the download cache, it also keeps a copy of them with the session (see [Sessions](#sessions)). Each row holds the shape, its features, the time of its ping or pings, and when it was made. The time is kept, so annotations still match after the data is segmented again.

## Command line

The installer can add `acoustic_analysis` to your PATH. `acoustic_analysis --help` lists every command and option.

```
acoustic_analysis                                    the loading window
acoustic_analysis summary <DATA_DIR>                 what a recording run holds
acoustic_analysis segment <DATA_DIR> <OUT_DIR>       cut a run into segments
acoustic_analysis logs <DATA_DIR>                    summarise the acquisition logs
acoustic_analysis plot <SEGMENT_DIR>... --all        open the viewers on one or more segments
acoustic_analysis analyze --spec SPEC.json <PATH>... run an analysis over every file
acoustic_analysis session open | info <FILE>        open or describe a saved session (.aasession)
acoustic_analysis modules list | install | update | remove
acoustic_analysis update                             install the latest release
```

A run's data folder looks like this. The files can sit at any depth below each instrument folder.

```
DATA_DIR/
  ADCP/     sig1_slant_<date>_<time>.csv, sig1_vertical_<date>_<time>.csv
  EK80/     D<date>-T<time>.raw
  Gemini/   log_<date>-<time>.glf
  logs/     <node>_<date>_<time>.log
```

### `segment`: cut a run into segments

A segment starts at an ADCP burst. It holds that burst's ADCP pings and all the Gemini and EK80 data up to the next burst, each in its original file format, so any tool that reads the originals reads the segments.

```
acoustic_analysis segment D:\Run D:\Run\segmented --dry-run    count the segments; write manifest.csv only
acoustic_analysis segment D:\Run D:\Run\segmented              cut the run
acoustic_analysis segment D:\Run D:\Run\segmented --resume     continue an interrupted run
```

| Option | Effect |
|---|---|
| `--burst-gap-s N` | ADCP pings no more than N seconds apart form one burst (default 5). `0` starts a segment at every ping. |
| `--jobs N` | Worker threads (default: all cores). Use `1` on spinning disks or network storage. |
| `--resume` | Keep the output files that are already complete. |
| `--dry-run` | Index the data and write `manifest.csv` without copying anything. |
| `--fsync` | Flush each file to disk before moving on. This is slower, but safer on unreliable storage. |

`OUT_DIR/manifest.csv` lists each segment's times and record counts. Data before the first ADCP ping is left out, and the last segment runs to the end of the data.

### `plot`: open viewers from a terminal

```
acoustic_analysis plot D:\Run\segmented\seg_0002 --all --link
acoustic_analysis plot D:\Run\segmented --segment 2 --ek80 --index 10
acoustic_analysis plot "D:\DTZ\deployment 1" --dtz
```

| Option | Effect |
|---|---|
| `--ek80`, `--adcp`, `--gemini`, `--gemini-3d`, `--dtz` | Open that viewer. |
| `--all` | Open the EK80, ADCP, Gemini and Gemini 3D viewers. Use `--windows ek80,adcp` to open only some of them; `--windows` can also name `dtz` (give its `.rtpx` folder as well). |
| `--link` | Link the windows opened by `--all` to one clock. |
| `--link-file FILE` | Join the clock in `FILE`, which links windows opened one at a time. |
| `--annotations FILE` | Keep the annotations in the set of `FILE`, each window in the file of its instrument (`<name>_ek80.csv`, ...). Give any file of the set, or `<folder>/<name>` for new files, which are created. Without it, `<data>/annotations/<instrument>.csv`. |
| `--segment N` | Use `seg_NNNN` inside the given folder. |
| `--index N` | The ping to start at, counted from 0. |
| `--timestamp`, `--timestamp-diff` | Plot every record's time, or the gaps between pings, for checking the timing of the instruments. `--out FILE.svg` saves the plot instead of opening it. |
| `--foreground` | Keep the window attached to the terminal and print its messages there. |

### `analyze`: an analysis over any amount of data

`analyze` runs an analysis specification over every file of the paths it is given. These are the same specifications that **Save spec...** writes in the Analysis window. The paths can be segment folders, a folder of segments, or data files. Files are read in parallel and one ping at a time, so memory use does not grow with the data. For example, the mean power between 5 and 15 m on the EK80, smoothed over 5 pings:

```
{"name": "EK80 5-15 m", "instrument": "ek80",
 "region": {"kind": "range_band", "min": 5, "max": 15},
 "reducer": "mean_power_db", "post": [{"moving_average_pings": 5}]}
```

```
acoustic_analysis analyze --spec band.json --out band.csv --summary band.json.summary D:\run\segmented
```

- **Instruments:** `ek80`, `adcp`, `gemini` or `dtz`.
- **Regions:** `range_band`, `box`, `ellipse` or `polygon`.
- **`channel`:**
  - for EK80, the channel id (the first channel when it is left out);
  - for ADCP, `<field>/<panel>`, for example `velocity/beam 1`.

The CSV has one row per ping (`utc_iso,unix_ms,value`). `--summary` writes the statistics and any threshold events as JSON.

**Data on another computer:**
- `--remote sftp://USER@HOST:PORT/PATH` streams the files here a few at a time (`--prefetch N`, 4 by default). Each one is deleted as soon as it has been analysed, so only the result stays.
- `--remote ssh://USER@HOST:PORT/PATH` runs the analysis on that computer, when `acoustic_analysis` is installed there (`--remote-exe PATH` if it is not on the PATH). Only the progress and the result cross the network.
- The password is asked for on the terminal. It is never taken from the command line.

### `summary` and `logs`

`summary` prints the ping counts and time span of each instrument in a run.

`logs` summarises the acquisition logs:

- the log files of each node;
- the pings, triggers and restarts;
- one row per run;
- every distinct warning and error, with how often it happened.

Its options are `--run STAMP` (one run), `--all` (every run, not only those that overlap the data) and `--top N` (how many messages to list).

## Things to know

- **Levels are not calibrated.** EK80 and DTZ levels are relative, and EK80 split-beam angles and Sv are not shown.
- **Gemini bearings:** the sign of the bearing, and how the sonars were mounted, are not confirmed. **Mirror** and **roll** in Gemini 3D let you correct the picture by eye.
- **ADCP:** the beam geometry and velocity signs are not confirmed against this instrument, so treat XYZ and ENU as indicative.
- **DTZ files:** BioSonics does not publish the DTZ format, so the reader is reverse engineered.
- **Annotations and measurements:** annotations are saved; measurements are not.

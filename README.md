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

Setup installs for your user account only, with no administrator rights, into `%LOCALAPPDATA%\Programs\AcousticAnalysis`. It adds **FORCE Acoustics** to the Start menu.

- **Updates:** the loading window tells you when a new release is out and installs it for you. From a terminal: `acoustic_analysis update`.
- **Adding or removing viewers:** use **Manage modules...** in the loading window.
- **Uninstalling:** go to *Settings > Apps > Installed apps*, or run `acoustic_analysis uninstall`.

The release page lists the other downloads, including how to install on a computer without internet access.

## Opening data

Start **FORCE Acoustics** from the Start menu, or run `acoustic_analysis` with no arguments. The loading window opens.

![The loading window](docs/images/loading.png)

1. Under **Recording**, choose **Segment** for EK80, ADCP and Gemini data, or **BioSonics DTZ** for a folder of DTZ `.rtpx` files.
2. For a segment, tick the viewers to open under **Data to load**: EK80, ADCP, Gemini and Gemini 3D.
3. Leave **Link the windows to one playback clock** ticked to have the viewers play together.
4. Choose where the data is:
   - **Load from this computer**: browse to the folder and choose it.
   - **Load over SFTP** or **Load over SSH**: see [Data on another computer](#data-on-another-computer).

The viewers open, one window each, and the loading window closes. Every viewer's **File > Load** menu opens more data the same way, in new windows.

A *segment folder* holds the files of one stretch of a recording: the ADCP `.csv` files, a Gemini `.glf` and an EK80 `.raw`. The [`segment`](#segment-cut-a-run-into-segments) command makes them from a whole run. For the DTZ viewer, choose the folder that holds the `.rtpx` files.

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
- **Ping times:** the timeline marks every ping of every sonar. Click a marker to show that ping.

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

At the right end of the bar are **Play/Pause**, the clock time and the ping slider with `<` and `>`. The Gemini viewers have a ping slider for each sonar in their **Sonars** menu instead.

### Playback and linked windows

Playback runs in data time. **Speed** (in the **Playback** menu) is seconds of data per second of real time, from 0.01 to 20. The default of 0.1 shows a tenth of a second of data each second. Each plot shows its most recent ping at or before the clock time. Choosing a ping anywhere moves the clock there, and the time axes scroll to keep up while playing.

Viewers opened together with **Link the windows to one playback clock** share one clock. Play, pause, a chosen ping or a change of speed in one window shows in all of them, so you see what every instrument recorded at the same moment. Link only data from the same period: the clock runs through any time between the recordings.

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

While the Measure window is open, drawing measures instead of panning. Untick **Measure** to use the plots as usual. Only the last figure is kept, and measurements are not saved. A Gemini figure is measured again on every ping, so its numbers follow the data while playing.

## Annotating

![Annotating a target in the Gemini viewer](docs/images/annotate.png)

Press **Annotate** in the EK80 or DTZ viewer, or **Gemini 852 annotate** (one button per sonar) in the Gemini viewer, and tick **Annotate** in its window. Then draw round something and name what it is.

| Tool | How to draw |
|---|---|
| Select | Click a shape to select it. Drag to move it, or drag its white handles to reshape it. **Delete** removes it. |
| Ellipse | Drag out the box it fits in. |
| Polygon | Click the corners. Double-click, **Enter** or the first corner closes it. |
| Freehand | Hold the mouse button down and draw. |
| Range band | (Gemini) Drag between two ranges. The band covers every bearing. |
| Bearing wedge | (Gemini) Drag between two bearings. The wedge runs out from the sonar. |

- **Features:** type a name and press **Enter**, or click one of the names you have used before. A shape can have several features.
- **Finding annotations:** annotated pings get a yellow star on the timeline. **prev annotated** and **next annotated** jump between them. **Undo** or **Ctrl+Z** steps back.
- **Saving:** every change is saved at once, to `annotations/gemini.csv`, `ek80.csv` or `dtz.csv` in the data folder. Each row holds the shape, its features, the time of its ping or pings, and when it was made. The time is kept, so annotations still match after the data is segmented again.

## Command line

The installer can add `acoustic_analysis` to your PATH. `acoustic_analysis --help` lists every command and option.

```
acoustic_analysis                                    the loading window
acoustic_analysis summary <DATA_DIR>                 what a recording run holds
acoustic_analysis segment <DATA_DIR> <OUT_DIR>       cut a run into segments
acoustic_analysis logs <DATA_DIR>                    summarise the acquisition logs
acoustic_analysis plot <SEGMENT_DIR> --all           open the viewers on a segment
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
| `--all` | Open the EK80, ADCP, Gemini and Gemini 3D viewers. Use `--windows ek80,adcp` to open only some of them. |
| `--link` | Link the windows opened by `--all` to one clock. |
| `--link-file FILE` | Join the clock in `FILE`, which links windows opened one at a time. |
| `--segment N` | Use `seg_NNNN` inside the given folder. |
| `--index N` | The ping to start at, counted from 0. |
| `--timestamp`, `--timestamp-diff` | Plot every record's time, or the gaps between pings, for checking the timing of the instruments. `--out FILE.svg` saves the plot instead of opening it. |
| `--foreground` | Keep the window attached to the terminal and print its messages there. |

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

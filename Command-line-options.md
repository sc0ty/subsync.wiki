Options available in version 0.15 or newer.

Usage: `subsync [GLOBAL OPTIONS] [COMMAND] [COMMAND OPTIONS]`

For more information run `subsync --help`, or `subsync [COMMAND] --help`.

SubSync can run in two modes: GUI and headless. GUI mode is default, global option `--cli` could be used to switch to headless (must be specified before any command), see [headless mode options](#headless-mode-options).

# Glossary
Terms used in this file:
* _sub_ - subtitle file that is synchronized;
* _ref_ - file used as reference for synchronization, could be video with audio or subtitle stream or standalone audio or subtitle file;
* _stream_ - single component of multimedia file (audio, video or subtitle);
* _GUI_ - Graphic User Interface;
* _headless_ - command line interface, mode without GUI.

# Commands
Commands are optional, without any SubSync will show main menu (in GUI mode) or exit immediately (headless).

## Sync command
Synchronize single subtitle file.

Usage: `subsync [GLOBAL OPTIONS] sync [OPTIONS]`

Where `[OPTIONS]` are:
* `--sub PATH`, `--sub-file PATH` / `--ref PATH`, `--ref-file PATH` - path to sub/ref file;
* `--sub-stream NO` / `--ref-stream NO` - stream number (optional);
* `--sub-stream-by-lang LANG` / `--ref-stream-by-lang LANG` - select stream by 3-letter language code (optional);
* `--ref-stream-by-type TYPE` - select stream by type (`sub` or `audio`);
* `--sub-lang LANG` / `--ref-lang LANG` - language 3-letter code defined by ISO 639-3 (optional);
* `--sub-enc ENC` / `--ref-enc ENC`  - character encoding (optional);
* `--sub-fps FPS` / `--ref-fps FPS`- framerate (optional);
* `--ref-channels CHANNELS` - ref audio channels to listen to (optional). Could be specified as comma separated [channel codes](#audio-channel-codes), `auto` or `all` (default).

Options `--ref-stream-by-lang` and `--ref-stream-by-type` could be combined together.

In headless mode output must be specified:
* `--out OUT`, `--out-file OUT` - output file path;
* `--out-fps FPS` - framerate (for fps-based subtitles);
* `--out-enc ENC` - output character encoding (optional);
* `--effort EFFORT` - how hard to try, between 0.0 and 1.0 (optional);
* `--overwrite` - overwrite existing files.

If stream is not specified, first subtitle/audio stream will be selected automatically (subtitles are preferred, also for ref).

Language must be known only for audio ref stream. If not specified explicitly, it will be read from file metadata (if available). It should be also known if sub is of different language than ref, allowing SubSync to use appropriate dictionary. Language information also improves character encoding detection.

## Batch command
Synchronize multiple files.

Usage: `subsync [GLOBAL OPTIONS] batch [PATH] [OPTIONS]`

PATH points to yaml file with tasks description, e.g.:
```
- sub:
    path: '/path/to/sub1.srt'
    stream: 1
    lang: 'eng'
    enc: 'UTF-8'
  ref:
    path: '/path/to/ref1.avi'
    stream: 3
    fps: 23.976
    lang: eng
  out:
    path: '/path/to/out1.srt'
    enc: utf-8
- sub:
    path: '/path/to/sub2.srt'
  ref:
    path: '/path/to/ref2.avi'
  out:
    path: '/path/to/out2.srt'
```
See description for [sync command](#sync-command) for sub, ref and out parameters documentation.

Options are:
* `--effort EFFORT` - how hard to try, between 0.0 and 1.0 (optional).

# Global options
Global options must be specified before any command.

## Headless mode options
In this mode, no GUI is shown. It could be used in scripts or in command-line only environment.
* `--cli` - enable headless mode;
* `--verbose LEVEL` - verbosity level (0 - 3), with higher number will print more data.

Under Windows use `subsync-cmd.exe` executable to see the command output.

## Synchronization configuration options
Allows to fine-tune synchronization process.
* `--window-size WINDOW_SIZE` - maximum correction (in seconds);
* `--jobs JOBS` - number of synchronization concurrent jobs, 0 for auto;
* `--max-point-dist DIST` - maximum acceptable synchronization error (in seconds);
* `--min-points-no NO` - minimum synchronization points no;
* `--min-word-prob PROB` - minimum speech recognition score (0.0 - 1.0);
* `--min-word-len LEN` - minimum number of letters for word to be used in synchronization;
* `--min-correlation CORRELATION` - minimum correlation (0.0 - 1.0);
* `--min-words-sim SIM` - minimum words similarity for synchronization point (0.0 - 1.0);
* `--out-time-offset OFFSET` - fix output subtitle timestamps by given offset, in seconds.

## Debug options
* `--loglevel LEVEL` - set logging level;
* `--logfile PATH` - dump logs to file;
* `--dump-words SRC[:PATH]` - dump words to file, or to standard output if there is no `PATH`, `SRC` is one of: sub, subPipe, subRaw, ref, refPipe, refRaw.

## Audio channel codes
To be used with `--ref-channels` switch.

NAME | DESCRIPTION
-----|-----------------
FL   | front left
FR   | front right
FC   | front center
LFE  | low frequency
BL   | back left
BR   | back right
FLC  | front left-of-center
FRC  | front right-of-center
BC   | back center
SL   | side left
SR   | side right
TC   | top center
TFL  | top front left
TFC  | top front center
TFR  | top front right
TBL  | top back left
TBC  | top back center
TBR  | top back right
DL   | downmix left
DR   | downmix right
WL   | wide left
WR   | wide right
SDL  | surround direct left
SDR  | surround direct right
LFE2 | low frequency 2
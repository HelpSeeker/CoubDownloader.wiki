This page is supposed to give a brief overview of how far CoubDownloader has come since its birth as a small Bash script.

These lists are not a complete changelog and only outline the most important changes from a user's perspective.

## What's next?

The next version is supposed to be a major release, but there's still lots of work to be done.

- [ ] port GUI to GTK
- [ ] (Linux) use Flatpak for distribution
- [ ] save input sources for repeated usage
- [ ] add settings profiles
- [ ] progress bar
- [ ] proper manual
- [ ] allow to repeatedly scrape input sources in a given interval

## Changes since Coub's database upgrade (watermark & co)

Coub started to massively overhaul their database and API. Of course those changes aren't documented (why would you document API changes anyway?).

- [x] Only repair video streams that are actually broken
- [x] Remove mobile option (they now come with a watermark and are the exact same as html5 med)
- [x] Add AAC mobile audio as another possible audio version (ranked between low and high quality MP3 audio)
- [x] Add options to prefer AAC or only download AAC audio
- [x] Add shared option (video+audio already combined)
- [x] Download coubs from the hot section
- [x] Download coubs from communities (incl. Featured & Coub of the Day)
- [x] Asynchronous coub processing
- [x] Asynchronous timeline parsing
- [x] Detect stream corruption (incl. old Coub storage method)
- [x] Workspace cleanup (incomplete coubs) after user interrupt
- [x] Colorized terminal output
- [x] Download retries
- [x] URL input without input options
- [x] Autocompletion of incomplete/malformed URLs (to some extent)
- [x] Advanced sorting per input
- [x] Support for sort order related URLs
- [x] Download random coubs
- [x] Option to change the container format for stream remuxing
- [x] Basic GUI frontend
- [x] Read custom defaults from config file

## Changes since switching to Coub's API (previously used youtube-dl)

- [x] Download all coubs from a channel
- [x] Download all recoubs from a channel
- [x] Limit number of downloaded coubs
- [x] ~~Wait x seconds between downloads~~ (not supported anymore due to async execution)
- [x] ~~Limit download speed~~ (was only possible in the Bash version)
- [x] Download all coubs with a certain tag
- [x] Check for the existence of a coub before downloading
- [x] Specify max. coub duration (FFmpeg syntax)
- [x] Keep track of already downloaded coubs
- [x] Export parsed coub links (from channels or tags) to a file for later usage
- [x] Different verbosity levels
- [x] Choose download order for channels and tags
- [x] Custom output formatting
- [x] Download all coubs from a search query
- [x] Choose what video/audio quality to download
- [x] ~~Download videos for mobile devices to avoid watermarks~~ (not possible anymore)
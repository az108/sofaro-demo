# Demo playlist: sources and licenses

`demo.m3u` is the demo content for testing and for the Play Store screenshots. `demo-en.m3u` is the
same playlist (same streams, same order) with English titles and group names, for the English
screenshots; its EPG is `epg-en.xml` (`make-epg.py --lang en`). English names: Hasenfunk = Bunny FM,
Stahlstadt TV = Steeltown TV, Funkenflug = Sparkflight, Drachenwacht = Dragon Watch, Wolkenwelle =
Cloud Wave, Zeitreise = Time Travel; Sternenweg = Starpath, Die Wolkenstadt = Cloud City,
Waldgeschichten = Forest Tales; the other titles are direct translations. The titles, series
names and episode names are invented. Every stream is a Blender Foundation open movie (or its
trailer), streamed from the original hosts, and each is used under its Creative Commons
Attribution license. The playlist has no logos or posters, so the app shows its own initials tiles.

The six live channels at the top of `demo.m3u` (Hasenfunk, Stahlstadt TV, Funkenflug,
Drachenwacht, Wolkenwelle, Zeitreise) are invented names. They loop Blender open movies from
public HLS/DASH test streams, and each has a `tvg-id` that matches the invented programme guide
in `epg.xml` (see "Demo EPG" below).

| Demo title(s) in `demo.m3u` | Original work | License | Stream URL(s) |
|---|---|---|---|
| Der Hase und die drei Störenfriede; Waldgeschichten S01E01 | *Big Buck Bunny* © 2008 Blender Foundation, peach.blender.org | CC BY 3.0 | archive.org/download/BigBuckBunny_124/Content/big_buck_bunny_720p_surround.mp4 |
| Frühling im Wald; Waldgeschichten S01E02 | *Big Buck Bunny* trailer © 2008 Blender Foundation, peach.blender.org | CC BY 3.0 | download.blender.org/peach/trailer/trailer_720p.mov |
| Das Lied der Drachenhüterin; Sternenweg S01E03; Die Wolkenstadt S01E02 | *Sintel* © copyright Blender Foundation, durian.blender.org | CC BY 3.0 | archive.org/download/Sintel/sintel-2048-surround_512kb.mp4 |
| Drachenzeit; Waldgeschichten S01E03 | *Sintel* trailer © copyright Blender Foundation, durian.blender.org | CC BY 3.0 | download.blender.org/durian/trailer/sintel_trailer-720p.mp4 |
| Stahl über Amsterdam; Projekt Morgenrot; Sternenweg S01E02, S02E01; Die Wolkenstadt S01E03 | *Tears of Steel* (CC) Blender Foundation, mango.blender.org | CC BY 3.0 | archive.org/download/Tears-of-Steel/tears_of_steel_720p.mp4, download.blender.org/demo/movies/ToS/tears_of_steel_720p.mov |
| Live: Hasenfunk (HLS), Wolkenwelle (DASH) | *Big Buck Bunny* © 2008 Blender Foundation, peach.blender.org | CC BY 3.0 | test-streams.mux.dev/x36xhzz/x36xhzz.m3u8, dash.akamaized.net/akamai/bbb_30fps/bbb_30fps.mpd |
| Live: Drachenwacht (DASH) | *Sintel* © copyright Blender Foundation, durian.blender.org | CC BY 3.0 | storage.googleapis.com/shaka-demo-assets/sintel/dash.mpd |
| Live: Stahlstadt TV (HLS), Funkenflug (HLS), Zeitreise (DASH) | *Tears of Steel* (CC) Blender Foundation, mango.blender.org | CC BY 3.0 | demo.unified-streaming.com/k8s/features/stable/video/tears-of-steel/tears-of-steel.ism/.m3u8, test-streams.mux.dev/tos_ismc/main.m3u8, storage.googleapis.com/shaka-demo-assets/tos-ttml/dash.mpd |
| Die Maschine im Nebel; Traumfabrik; Sternenweg S01E01, S02E02; Die Wolkenstadt S01E01 | *Elephants Dream* © 2006 Blender Foundation / Netherlands Media Art Institute, elephantsdream.org | CC BY 2.5 | download.blender.org/ED/elephantsdream-{480,720,1024}-h264-st-aac.mov |

License texts:
- CC BY 3.0: https://creativecommons.org/licenses/by/3.0/
- CC BY 2.5: https://creativecommons.org/licenses/by/2.5/

## Attribution for store listings and screenshots

Put this line in the store listing (or wherever the screenshots are published):

> Demo videos: Big Buck Bunny, Sintel and Tears of Steel (CC BY 3.0) and Elephants Dream (CC BY 2.5), © Blender Foundation, www.blender.org.

## Demo EPG

`epg.xml` is an XMLTV guide for the six live channels. Every programme title and description is
invented. The app keeps only programmes from 6 hours ago to 48 hours ahead, so the committed file
goes stale: regenerate it right before taking screenshots with

    python3 docs/play/demo/make-epg.py
    python3 docs/play/demo/make-epg.py --lang en   # epg-en.xml for demo-en.m3u

(`docs/play/screenshots/capture.sh` does this for you). The M3U header points the app at
`url-tvg="http://10.0.2.2:8765/epg.xml"`, which is the Mac's local web server as seen from an
Android emulator. On a real device in the home network, edit the playlist's EPG URL to
`http://<Mac-IP>:8765/epg.xml`.

## Notes

- The live-channel stream URLs answered HTTP 200 on 2026-12-06. Recording works only for the HLS
  channels (Hasenfunk, Stahlstadt TV, Funkenflug); the recorder refuses DASH by design, so use one
  of those for a recordings screenshot.
- `commondatastorage.googleapis.com` (the usual sample-video mirror) returned 403. The URLs above
  answered HTTP 206 with a video content type on 2026-12-06.
- `download.blender.org` only offers the full-length Big Buck Bunny and Sintel films as `.zip`
  archives, so the playlist streams those two films from their archive.org copies.
- Some videos appear under several invented titles. The player saves the resume position per
  entry, so that does not matter for testing.
- Entries with a video file extension are classified as movies. Entries named `<Series> SxxEyy <Title>`
  become series episodes. The group-titles provide the category chips (Filme, Animation,
  Kurzfilme, Serien, Kinderserien).
- To use it on an emulator without hosting it, serve the folder from the Mac with
  `python3 -m http.server 8765 --directory docs/play/demo` and add the M3U URL
  `http://10.0.2.2:8765/demo.m3u`. You can also push the file to Downloads with adb and import it
  as an M3U file.

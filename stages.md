# Rythmic — Build Stages

Rythmic is built standalone first: a normal web page that fills the browser window and works on its own. If it later works inside ParcelOS, that is a bonus check at the end, not a design target.

## Rules for the whole build

1. One file contains the whole app. No external fonts, libraries, or anything fetched from the internet.
2. No server and no absolute paths. Sound comes from audio files on the user's own device.
3. One new concept per stage. Do not move to the next stage until the current stage's test passes.
4. Commit after each stage passes. The history of small working stages is the learning record.

## Stage 0 — Empty page

Build an empty page with the right shape and nothing working yet: a page title, a header row with the app name Rythmic and an Add button, and an empty main area. The app sits in a centred column that is never wider than a comfortable reading width, and it always fills the full height of the window, on desktop and on a phone.

Learn: how a single web page is structured, what the title and viewport settings do, and why a self-contained page with no outside requests matters later.

Done when: the page opens fullscreen and at phone width with no sideways scrolling, and the column stays centred rather than stretching edge to edge.

## Stage 1 — The browser's own player

Put one audio file you own next to the page (and keep it out of version control), then show it using the browser's built-in audio player with its built-in controls. No JavaScript yet.

Learn: what the browser already provides for free — playing, seeking, volume, and the rules around autoplay — so you know exactly what you are replacing later.

Done when: you can play, seek, and change the volume using only the browser's own controls.

## Stage 2 — Your own play and pause button

Remove the built-in controls and add your own play/pause button. Clicking it toggles playback, and the button's label always reflects the player itself — it reads whether sound is actually playing, rather than remembering what you last asked for. Rapid clicking must not produce errors.

Learn: finding elements on the page, listening for clicks, and keeping your interface honest by asking the player for its real state.

Done when: mashing the button twenty times quickly causes no errors and the label is always correct.

## Stage 3 — Playlist as data

Replace the single test file with a small list of songs stored as data: each entry has a title and a sound source. The page builds the visible song list from that data, and clicking a song loads it, shows its title, and plays it.

Learn: storing songs as structured data, generating the page from data instead of writing it by hand, and keeping track of which song is current.

Done when: clicking any song in the list plays the right one, and the visible list is generated from the data.

## Stage 4 — Next, previous, and auto-advance

Add next and previous buttons that move through the list and wrap around at both ends. When a song finishes on its own, the next one starts automatically. Previous has one special rule: if you are more than a few seconds into a song, previous restarts that song instead of going back.

Learn: moving through a list with wrap-around, and reacting to a song ending without anyone touching anything.

Done when: playback loops through the list by itself, and previous behaves differently near the start of a song versus well into it.

## Stage 5 — Time display

Show elapsed time and total length. Total length appears once the file has loaded; elapsed time updates as the song plays. Times are shown as minutes and seconds, hours appearing only for very long files, and unknown values display as zero rather than nonsense.

Learn: listening for player events instead of constantly checking, and handling the moment before anything is known about a file.

Done when: times tick live during playback, and a file longer than an hour is formatted sensibly.

## Stage 6 — Seek bar

Add a slider that shows progress and lets you jump to a position. While you are dragging the slider, the moving song must not fight you by overwriting your position; the jump happens cleanly when you let go.

Learn: keeping a slider and a playing song in sync, and why naive two-way sync fights the person using it.

Done when: dragging to a new position lands there promptly, and the slider never jitters during normal playback.

## Stage 7 — Volume and mute

Add a volume slider that defaults to a comfortable level, plus a mute toggle that remembers your previous volume when you unmute.

Learn: translating between the units a slider uses and the units the player uses, and remembering a previous setting.

Done when: volume works at both extremes, and mute and unmute restore exactly what you had.

## Stage 8 — Add your own files

Add a file picker that accepts audio files, several at once. Each chosen file joins the same song list from Stage 3 and appears with a readable title taken from its filename. Adding files never starts playback and never interrupts a song already playing. Files that are exact duplicates are skipped, and the picker is cleared after each use so a file can be added again later after being removed.

Learn: letting the user hand files to the page, creating temporary access to those files, and the privacy benefit that the files never leave the browser.

Done when: on a fresh page with no files beside it, you can add several songs and the whole player still works.

## Stage 9 — Remove songs, empty state, and errors

Give each song a remove button, and clean up properly when a song goes away. Removing a song that is not playing changes nothing about playback. Removing the playing song moves on to the next one while preserving whether anything was playing. Removing the very last song resets the player completely to its empty state with controls disabled. If a file cannot be played, show one clear message and stop, rather than silently skipping through broken files.

Learn: edge cases are where players break, and how to reset a player to a truly empty state.

Done when: removing the first, middle, last, playing, or only song all behave sensibly, and a corrupt file produces a message instead of a crash or a hang.

## Stage 10A — Layout with poster, custom posters, and fallback tiles

Now that everything works, make it look deliberate — and give each song a poster. The layout becomes: header, a large square poster near the top, the now-playing title and error line, the transport controls, and a song list that takes the remaining space and scrolls internally while the page itself never scrolls. Each playlist row shows a small thumbnail of the same artwork beside its title.

Where a poster comes from, in priority order: a custom image the user picks for that song; otherwise a solid fallback tile showing the title's first letter in a stable, muted colour derived from the title. No gradients, no stock photos, nothing decorative pretending to be artwork.

Picking a custom poster: once a song is selected, clicking the poster opens an image picker and assigns that image to the current song only. Songs gain an art field holding an image address or nothing; it is created with an object URL when picked, displayed in both the poster area and the row thumbnail, revoked when replaced or when its song is removed, and refreshed whenever the current song changes. Removing songs must never leave a stale image on the next song, and removing the last song clears the poster.

Also in this stage: highlight the current song, show clear disabled states, keep everything comfortably tappable, truncate long titles instead of breaking the layout, and include one narrow-screen arrangement so controls are not crushed on a phone.

Learn: arranging a page into fixed areas plus one flexible scrolling area, designing for narrow widths from the start rather than as a repair job, and treating artwork as per-song data with the same create-display-revoke lifecycle as the audio itself.

Done when: a song with a custom poster shows it large and as a row thumbnail, switching songs swaps both, a song without one shows its fallback tile in both places, removal never bleeds one song's image onto another, and both a phone-width window and a maximised window look intentional with only the song list ever scrolling.

## Stage 10B — Embedded MP3 cover art (optional enhancement)

Most real MP3 files carry their own cover inside an ID3v2 picture frame. When a file is added, read only the first small slice of it, locate that frame, and store the picture as the song's default artwork — which the custom poster picker from Stage 10A can still override. Files without embedded art (including the local test files, which have none) simply fall back to the custom-or-tile behaviour. FLAC picture blocks and MP4 cover atoms are out of scope; those files use the fallback.

This stage needs a test MP3 that actually contains embedded art before it can be verified; without one, the extraction code cannot be proven either way.

Learn: reading just enough of a binary file to find structured data inside it, and accepting a parser that handles one well-defined case honestly instead of pretending to handle all of them.

Done when: adding an MP3 with embedded cover shows that cover automatically in the poster area and row thumbnail with no picking involved, a file without one behaves exactly as in Stage 10A, and assigning a custom poster afterwards still overrides the embedded one cleanly.

## Stage 11 — Drag and drop (optional)

Let people drop audio files anywhere onto the app. While files hover, a clear outline shows dropping is welcome. Dropped files join the list exactly as if chosen through the picker, without interrupting playback.

Learn: handling files dropped onto a page, and reusing one code path for adding files however they arrive.

Done when: dropping files mid-playback appends them and the current song keeps playing.

## Stage 12 — Ship the standalone app

Write the project readme: what Rythmic is, how to use the controls, how to run it, the promise that users' files never leave their browser, and a short log of what each stage taught you, including the bugs you hit along the way. Publish the project openly, turn on the public demo page, and take a screenshot.

Done when: someone who has never seen the project can open the demo, add a song, and use the player armed with only the readme.

## Stage 13 — ParcelOS smoke test (optional, last)

Build nothing new. Take the finished standalone page unchanged, place it inside ParcelOS as one of its apps, and simply check that everything still works in that borrowed window.

Learn: whether the same self-contained page survives being embedded, and how few assumptions the earlier stages made.

Done when: the player works inside ParcelOS with zero code changes. If anything breaks, the fix is to remove an assumption about the page's surroundings, never to add code written specifically for ParcelOS.

## Skippable stages

Stage 10B (embedded covers) is an enhancement on top of Stage 10A's custom posters and fallbacks, and can be deferred. Stage 11 (drag and drop) is a nicety, not a foundation. Stage 13 (the ParcelOS check) can wait until everything else is submitted. Every other stage is load-bearing: each one is the ground the next stage's test stands on.

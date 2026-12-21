[简体中文](README.md) | [English](README_EN.md)

# AutoLibrary — Media Asset Library

**Organize your music, movies, and camera footage into a browsable, searchable, and playable library.**

[Download Docker Server](../../releases) · [Download](https://github.com/hehedi/AutoPlay/releases) · [AutoPlay](https://github.com/hehedi/AutoPlay) · [AutoCard](https://github.com/hehedi/AutoCard) · [Related Apps](#related-apps) · [License](https://github.com/hehedi/AutoPlay/blob/main/LICENSE)

Free · Local Media Library · AutoPlay Playback Integration · Multilingual

AutoLibrary is a media asset library built on AutoPlay's playback capabilities, designed for organizing music, movies, images, and camera footage. Browse your collection through album, artist, title detail, photo wall, and folder views—combining cover art, metadata, search, and playlists to make media scattered across folders easier to find and use.

Manage a local library on a single computer, or set up and connect to a local server to browse and play from the same library across different computers on your LAN. You can enter from the AutoPlay home screen or launch the library client via its standalone entry.

> **The AutoLibrary client requires AutoPlay.** Selecting the client during installation also selects AutoPlay and the AutoLibrary server; the server can also be installed standalone.

<!-- Main interface screenshot: Uncomment the next line after uploading the corresponding image. -->
<!-- ![AutoLibrary Main Interface](docs/autolibrary-main.png) -->

## Core Features

| Feature | Description |
| --- | --- |
| **Media Cataloging & Folder Monitoring** | Catalog media by video, audio, and image—referencing existing directories or uploading files from a client; monitor specified locations for new content and changes, and relink missing sources. |
| **Music Albums & Artists** | Organize albums, tracks, and artists by tags, with support for multi-disc albums, CUE sheet splitting, album merging, and viewing cataloged booklets. |
| **Movies & Series** | Browse titles through cover art and detail pages, distinguishing main features, episodes, and extras; offers episode, disc, and edition selection for recognized sources. |
| **Search & Everyday Organization** | Global search supports Chinese Pinyin, initials, Japanese kana romaji, and explicit aliases; includes Favorites, Watch Later, Recently Played, and custom playlists. |
| **Metadata & Artwork** | Look up and compare online metadata to apply selected fields; manage cover art, ratings, and retrieved person profiles, and browse related works in your library from artists or cast & crew. |
| **Local & Remote Access** | Connect to libraries via local entry, LAN discovery, or manual address; the server supplies media data while the client invokes AutoPlay for decoding and playback. |
| **Cross-Device Playback Control** | Once authorized, hand off library media to another online device for playback—controlling play, pause, track switching, progress, and queue while viewing the target device's playback status. |
| **Self-Contained Library File & Backup** | Stores directory indexes, metadata, and caches in a `.autolibrary` file with manual backup, scheduled backup, and restore support; original media files are stored and backed up separately. |

## Tailored Browsing for Music, Movies, and Images

### Organize Music by Album and Artist

- **Folder & Album Views**: Browse by your original folder structure or organize tracks by album and artist tags; select discs in multi-disc albums and view items by disc and track number.
- **Full-Album Curation**: Preview tracks before merging albums or adjusting disc and track order while preserving file locations and in-library identities; open and view cataloged booklets directly.
- **Trace Works to Creators**: View saved artist profiles, contributors, and related albums, browsing across explicit credits and linked metadata.
- **From Browsing to Listening**: Play a full album, selected tracks, or start from a specific song, carrying over AutoPlay's cover art, lyrics, audio output, and analysis features.

<!-- Music interface screenshot: Uncomment the next line after uploading the corresponding image. -->
<!-- ![Albums & Artists](docs/autolibrary-music.png) -->

### Make Movies and Series Easier to Find

- **Artwork & Details Together**: View titles, synopses, and saved cast & crew profiles alongside duration, resolution, and color information for local content.
- **Separate Main Features from Extras**: Distinctly displays recognized episodes, OVAs, trailers, menus, and other bonus content, with playback selection by episode or disc.
- **Manage Multiple Editions**: Groups matching encodes, Blu-ray, or DVD sources under a single title page so you can choose the version you need.
- **Pick Up Where You Left Off**: Return to content from Recently Played, Watch Later, or the title detail page to resume playback or start over.

<!-- Movie interface screenshot: Uncomment the next line after uploading the corresponding image. -->
<!-- ![Movie & Series Details](docs/autolibrary-movies.png) -->

### Browse Photos and Camera Footage

View media in folder, grid, or list layouts. The photo wall preserves original image aspect ratios and displays readable filenames and capture timestamps, while different pages independently remember grid, list, and thumbnail size preferences.

When you need to inspect details, open footage from the library to use AutoPlay's RAW playback, LUT preview, HDR display, frame-accurate seeking, and video/audio analysis.

## Find Your Media and Build Your Collection

Global search covers titles, albums, artists, as well as saved synopses and cast & crew profiles. It supports exact and fuzzy matching, and can find indexed items using Chinese Pinyin, initials, or Japanese kana romaji.

Dedicated entries are provided for Favorites, Watch Later, Recently Added, and Recently Played. You can also create named playlists with custom cover art to arrange standalone videos and songs in your own order; playlists and covers are saved with the active library and shared across connected clients.

## Curate Metadata Manually or Enrich Online

Query album, movie, artwork, and person profiles through online metadata extensions, compare them against existing entries, and select the fields you want to apply. Tracks can be verified and matched individually, and cover art can be previewed before deciding whether to replace it.

Saved metadata stays with the library, linking people to works in your collection. In-library metadata, cover art, and star ratings can also be edited manually and reverted based on retained records.

**Automatic metadata matching is off by default.** Once enabled for the current library, it processes only albums and titles added afterward, and skips automatic application whenever ambiguities exist in titles, tracks, durations, or candidate matches.

Online metadata and lyrics lookups require network access and the corresponding extensions; matching results depend on the content actually returned.

## Use Locally or Connect to a Remote Library

### Share One Library Across Different Computers

For local use, the client starts the local server on demand. When multiple computers need access, run the server on a host machine and connect from other clients via LAN discovery or a specified address.

The server handles the library, directory monitoring, and media reading, while the playback endpoint uses AutoPlay for decoding and output. For supported sources, clients read raw media data on demand without copying the entire library's media first.

### Hand Off Playback to Another Device

Once the target client allows incoming control and the server grants the corresponding permissions, you can select another online endpoint to play media from the current library. The controlling device shows the target's queue, progress, artwork, and lyrics, while actual audio and video output from the playback endpoint.

Remote playback, active downloads, uploads, and playback control are managed by separate permissions. External network access must be enabled by the server along with reachable network conditions.

## Self-Contained Library & Backup

- **One Library, One Independent Data File**: The `.autolibrary` file saves directory indexes, cover art, person profiles, playlists, and generated caches for convenient backup, restoration, and migration.
- **Manual or Scheduled Backups**: Back up immediately or configure a recurring schedule, and restore the library from retained backup versions.
- **Continue Using After Relocation**: After moving media or changing servers, relink source paths to preserve item identities, favorites, and playback statistics in the library.

> **Library backups do not include original video, music, or image files.** Original media must be backed up separately; after migrating a library, ensure the new server can access the original media.

## Additional Management & Extension Capabilities

<details>
<summary>Import

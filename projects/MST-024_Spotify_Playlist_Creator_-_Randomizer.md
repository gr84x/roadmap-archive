# Spotify Playlist Creator / Randomizer

**Project ID:** MST-024  
**Status:** 📦 archived  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Standalone script to randomize Spotify playlists. Runs nightly via cron. Spotify API creds in .credentials.gpg. OAuth 2.0 auth complete with PKCE + token refresh. Playlist creation from criteria implemented 2026-02-03.

---

## Tasks (7 total)


### ✅ DONE (7)

#### T-270: Design: standalone script architecture

Decision: standalone script (not app/CC). Nightly cron.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-271: Set up Spotify OAuth 2.0 authorization flow

Auth code + PKCE, redirect URI, token refresh. Scripts: tools/spotify/spotify_auth.py, spotify_client.py. Token storage: secrets/spotify/token.json. Full docs: tools/spotify/README.md

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-272: Build playlist creation from criteria (genre, mood, artist seeds)

Script: tools/spotify/create_playlist.py. Supports seed artists/tracks/genres, audio features (energy, valence, danceability, tempo, etc.), auto-generated playlist names, 100+ audio feature combinations. Full docs in README. Completed 2026-02-03.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-273: Build playlist randomizer (shuffle existing playlist)

Script: tools/spotify/randomize_playlist.py. Fetch all tracks with pagination, randomize order via replace_playlist_tracks(), optional --limit, --seed (reproducible), --dry-run, --name. Full error handling (401/403/404/429). Prints summary with first 10 tracks. Completed 2026-02-03.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-274: CLI interface + config

Unified CLI (spotify_cli.py) + config system complete. Config example at tools/spotify/config.example.json, secrets stored in secrets/spotify/config.json. Supports create/randomize/list-genres/show-config subcommands with flag overrides. Fully documented in README.md.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-275: Deploy + document

README fully restructured with installation/setup section, helper script (spotify.sh) created, .gitignore verified. Production-ready.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-276: Add nightly cron job for randomizer

Wrapper script + cron config created. Runs daily 3:30 AM ET.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 48min

---


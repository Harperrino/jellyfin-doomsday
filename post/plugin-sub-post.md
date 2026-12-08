**Title:** Doomsday: franchise watch orders as a road map, with playlists and collections that keep the order (MCU, Star Wars, Star Trek, Middle-earth, X-Men)

**Media:** doomsday-franchises.mp4 (or the .gif). Add doomsday-header-buttons.mp4 as a second item if the sub allows it.

---

I made a plugin called Doomsday. It started as a way for my girlfriend and me to track our MCU rewatch before Avengers: Doomsday, and it's grown to cover five franchises.

**What it does**

- Shows each franchise's watch order as a road map, using each user's own watched state, so everyone on the server sees their own progress.
- Every franchise has release order and story order. A third route appears only where fans actually use one: Machete order for Star Wars, the Peter Jackson film saga for Middle-earth, and a 20-title Road to Doomsday for the MCU.
- Characters start grey and turn to colour once you've seen their first appearance.
- Any route can be saved as a private playlist or a shared collection that keeps the route's order. Each comes with its own cover.
- Titles you don't own still show posters and backdrops, fetched through your server's TMDB metadata and cached on the server.
- New users pick which franchises they care about. Anything they already have titles for is pre-ticked.

**How it fits in your server**

- It works on its own at `yourserver/Doomsday/`. People sign in with their Jellyfin account.
- With File Transformation installed, it can add a Doomsday button to the Jellyfin header, plus a button per franchise in that franchise's colours.
- With Plugin Pages as well, the page opens inside Jellyfin and can get links in the side menu.
- Both are optional and the admin picks what shows. It doesn't touch your library metadata; it only creates playlists and collections when someone asks for one.

**Install**

Needs Jellyfin 12.4+. Add this in Dashboard > Plugins > Repositories, then install Doomsday from the catalog and restart:

https://raw.githubusercontent.com/tjklint/jellyfin-doomsday/gh-pages/manifest.json

Repo: https://github.com/tjklint/jellyfin-doomsday (GPL-3.0)

Watch orders come from current guides for each franchise (StarWars.com's official timeline for Star Wars, startrekviewingguide.com is linked for episode-level Trek). Adding a franchise is a JSON file and a cover script, so PRs are welcome, or tell me which one you want next.

Bug reports are very welcome on GitHub, ideally with your Jellyfin version and the log lines around the problem.

AI disclosure: I'm a university-educated software engineer with 5+ years of experience, and I built this partly with help from LLMs (OpenCode). I designed the architecture myself and reviewed what went in.

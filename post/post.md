**Title:** Update: my Doomsday watch-order plugin now does Star Wars, Star Trek, Middle-earth and X-Men too

**Media:** doomsday-franchises.mp4 (or the .gif). Add doomsday-header-buttons.mp4 as a second item if the sub allows more than one.

---

A couple of days ago I posted Doomsday, a Jellyfin plugin that lays out the whole MCU as a road map so my girlfriend and I could keep track of our rewatch before Avengers: Doomsday. A lot of you asked for other franchises, so here they are.

v2.0.0 adds Star Wars, Star Trek, Middle-earth and X-Men alongside the MCU. Each franchise gets its own road, its own colours, and its own characters who start grey and turn to colour once you've seen their first appearance.

Nobody wants five franchises dumped on them, so the first time you open it you pick the ones you care about. Anything you already have titles for comes pre-ticked, and you can change it whenever.

I also didn't want to just make up watch orders, so I went through the current guides for each one. Every franchise gets release order and story order. A third route only shows up where fans actually use one:

- Star Wars gets Machete order (IV, V, II, III, VI, then the sequels).
- Middle-earth gets a "film saga" route with just the Peter Jackson films, since a lot of people don't count Rings of Power as part of that canon.
- The MCU keeps Road to Doomsday, the 20-title short version.

Star Wars' story order follows StarWars.com's official timeline. Star Trek's in-universe route is season-level. If you want it episode by episode, startrekviewingguide.com is great and the route points you there. Everything that's out as of December is included: Andor S2, SNW S4, Rings of Power S3, X-Men '97 S2, Maul: Shadow Lord, and so on.

If you have File Transformation and Plugin Pages installed, your admin can give any franchise its own button in the Jellyfin header (second clip) or its own link in the side menu, in that franchise's colours. If you don't own anything from a franchise yet, it still looks good: posters and backdrops come through your server's TMDB metadata and get cached there.

Already using it? Nothing changes unless you want it to. It keeps you on the MCU with your progress, playlists and collections intact, and a little tip points you to the new stuff. Just update it in Dashboard > Plugins.

New install needs Jellyfin 12.4+. Add this in Dashboard > Plugins > Repositories:

https://raw.githubusercontent.com/tjklint/jellyfin-doomsday/gh-pages/manifest.json

Repo: https://github.com/tjklint/jellyfin-doomsday (GPL-3.0)

Adding a franchise is a JSON file and a cover script, so if yours is missing (I've already had Gundam requests), PRs are very welcome, or just tell me which one you want next.

AI disclosure: same as last time. I'm a university-educated software engineer with 5+ years of experience, and I built this partly with help from LLMs (OpenCode). I designed the architecture myself and reviewed what went in.

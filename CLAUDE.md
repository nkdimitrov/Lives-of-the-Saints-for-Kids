# CLAUDE.md

An illustrated Orthodox Christian calendar for 2027 (Astro static site, GitHub Pages). Each
saint's life is told in three age versions with code-drawn SVG pictures. `README.md` has the
full layout and file formats; this file covers how to work on the repo and the decisions
already made. Don't re-ask about those decisions.

## Commands

Node 22.23 or newer (CI uses Node 24). Run `npm ci` first in a fresh container.

| Task | Command |
| --- | --- |
| Validate every saint folder (CI runs this) | `npm run check:content` |
| Build the site to `dist/` (CI runs this) | `npm run build` |
| Dev server | `npm run dev`, then open `http://localhost:4321/Lives-of-the-Saints-for-Kids/` |
| Rebuild the SVG art | `npm run art` (all) or `npm run art -- <slug>` |
| Render SVGs to PNG to look at them | `npm run art:preview -- .art-preview content/saints/<slug>/images/*.svg` |
| Regenerate every `prompts.md` | `npm run images:generate` |

- The `npm run art -- <filter>` argument is a substring match on module file names, so
  `mary` would match more than one module. Use the full slug.
- `npm run art`, `npm run images:generate` and `npm run build` are deterministic. On an
  unchanged tree they produce no diff, so `git status` after a run shows exactly what changed.
- `.art-preview/`, `dist/` and `.astro/` are gitignored. Put preview PNGs in `.art-preview/`.
- There is no test suite or linter. "Done" means `check:content` shows 0 errors and
  0 warnings, `build` succeeds, and you have looked at the new pages and pictures.

## Decisions already made (from the project kickoff)

- **"DO" = content data object:** one self-contained folder per saint in `content/saints/<slug>/`.
  It is not a Cloudflare Durable Object, and there is no CMS or database.
- **Calendar:** New (Revised Julian) Calendar, matching goarch.org. Fixed feasts are in
  `src/data/menaion.json`. Movable feasts and transfers are computed in `src/lib/calendar.js`
  (Pascha 2027 = May 2; St George moves to May 3 because April 23 falls in Lent).
- **Stack:** Astro, built to static files and deployed by `.github/workflows/deploy.yml` on
  every push to `main`.
- **Day box:** the main commemoration with a medallion, feast-rank styling (`#great` red,
  `#major` gold) and a fasting icon. Clicking a day opens a dialog listing every commemoration.
  Scripture readings were deliberately left out.
- **Age tabs** on each life: Little Ones (under 6), Young Readers (6–12, the default) and
  Older Readers (12+). The reader's choice is remembered in the browser.
- **12+ text:** a faithful retelling in our own English words that follows the episode order
  of St Dimitri of Rostov's *Lives of the Saints*. The Russian original is public domain, but
  the Chrysostom Press English translation is copyrighted: never copy or closely paraphrase it.
- **Saints after St Dimitri** (he died in 1709; e.g. Seraphim of Sarov, Nektarios) get the
  same three-version format, but their source note must not claim Dimitri.
- **Pictures** are woven into the story with `[[scene:<id>]]` markers. Captions and alt text
  are HTML text in `meta.json`, never baked into the image. The same pictures serve all three
  ages and are aimed at about 10-year-olds.
- **Art** is the "illuminated storybook" style in `content/STYLE-GUIDE.md`, drawn in code with
  `scripts/art/kit.mjs`. `prompts.md` plus `npm run images:generate -- --generate <slug>`
  (needs `OPENAI_API_KEY`) can swap in raster art later. No image-generation key is
  configured here.
- **Language:** English only for now. UI strings go through `t()` from `src/i18n/en.json`.
  Saint text goes in `i18n/en/`. A new language is a new `i18n/<lang>/` folder.

## Adding a saint (the most common request)

Requests are usually short, e.g. "add st Marina of antioch". Do the whole job without asking,
then report back. Copy a recent saint as the template (`content/saints/marina/` with
`scripts/art/scenes/marina.mjs`, or `conon-of-isauria`).

1. **Calendar entry.** Find the saint's date(s) in `src/data/menaion.json`. The folder name
   must equal the `@slug` on that line; add `@slug` if it is missing. Look out for entries
   that merge two different saints. For example, "Conon the Gardener of Isauria" on March 5
   had to be split into Conon of Isauria (`@conon-of-isauria`) and Conon the Gardener. When a
   namesake shares the day, say in the source note that they are different people.
2. **`saint.json`:** `slug`, `feasts` (`MM-DD` plus a `kind` such as `martyrdom` or `repose`),
   `lived`, `place`, `categories`, `portrait`, `scenes` (normally three) and `source`
   (`tradition: "dimitri-of-rostov"`, `status: "draft-retelling"`, and a `reference` that
   names the day in Dimitri's *Lives*).
3. **`i18n/en/meta.json`:** `name`, `title`, `feastLabel`, `summary`, `sourceNote`, and a
   `caption` and `alt` for every scene. The `alt` text doubles as the AI image prompt, so it
   must describe the whole picture. The `sourceNote` says what the 12+ text follows, notes
   where the old accounts disagree and that sufferings are told gently, and ends with
   "Draft — awaiting review."
4. **The three texts.** Every file must use every scene marker, each on its own line. Lengths
   used so far:
   - `under6.md`: about 95–165 words of read-aloud sentences, ending with a short prayer line
     such as "Holy Marina, pray for us!"
   - `6to12.md`: about 550–870 words of storybook retelling.
   - `12plus.md`: about 1,050–2,250 words of the full account in Dimitri's episode order.

   For disputed details, write "tradition says" or "some tellings say" in the 12+ text and
   mention the disagreement in the source note.
5. **Pictures:** add `scripts/art/scenes/<slug>.mjs`. It exports `slug` and
   `art = { 'portrait.svg': …, 'scene-<id>.svg': … }`. Build it with
   `npm run art -- <slug>`, render PNGs with `art:preview`, and look at every picture before
   moving on. Send the user the PNG previews.
6. **Prompts:** run `npm run images:generate` to write the saint's `prompts.md`. Other saints'
   files should not change.
7. **README:** update the "Status: first draft" paragraph, both the count and the list of
   saints with full lives.
8. **Verify:** run `npm run check:content` (0 errors, 0 warnings) and `npm run build`. Then
   open the saint page, its calendar month and the day dialog in a browser.

## Content and art rules

- **Gentle, never gory.** Martyrdom is shown through courage, light and angels, never wounds
  or blood. Demons and dragons are shadowy shapes fleeing from light, not monsters. The text
  tells torments more gently than the sources.
- **Halos are for saints only.** `person()` takes `halo: true`. Horse riders get a halo by
  default, so pass `rider: { halo: false, … }` for governors, soldiers and other non-saints.
  When a veil or hood hides the standard halo, draw a larger `K.halo()` behind the figure, as
  in `marina.mjs`.
- **Lots of detail to discover:** trees, animals, villages, fortresses, palaces and people at
  work. Use the kit palette `C`, and pass seeds to `K.rng()` so output stays deterministic.
- **No text in pictures,** apart from inscriptions that belong to the scene (e.g. ΕΝ ΤΟΥΤΩ ΝΙΚΑ).
- **Changing `kit.mjs`** affects every picture. Make changes opt-in (a new option whose
  default keeps the old behaviour), then run `npm run art` and check that `git status` shows
  only the SVGs you meant to change.
- **Clergy review:** nothing has been reviewed by clergy yet. Never say a text is reviewed or
  verified. The README, the About page and every `sourceNote` ("Draft — awaiting review.")
  carry the draft warning, and they must keep it.

## Sources and the network

This cloud environment cannot reach the main Orthodox sources. goarch.org, oca.org,
orthodox.net, orthodoxwiki.org, holytrinityorthodox.com, tyoos.org and Russian sites all
fail with `getaddrinfo ENOTFOUND`. Don't retry them, and don't send a subagent to fetch them.
WebSearch does work and returns usable excerpts (OCA, Synaxarion, Prologue of Ohrid,
johnsanidopoulos.com, Wikipedia).

In the final summary, list the sources used and say which pages could not be read. The user
can add those hosts to the environment's network settings if full texts are needed.

## Links and paths

- The site is served under the base path `/Lives-of-the-Saints-for-Kids/` with
  `trailingSlash: 'always'`. Build internal links with `u()`, `monthUrl()` and `saintUrl()`
  from `src/lib/url.js`. Never hardcode a leading `/`.
- `SITE_URL` and `BASE_PATH` env vars override the defaults when hosting elsewhere.

## Git and deploy

- Work on the session's `claude/*` branch. Don't push to `main` without explicit permission:
  a push to `main` deploys the live site. Don't open a pull request unless asked; offer one
  instead.
- `main` is the default branch, and GitHub Pages deploys only from it.
- Each saint goes in one commit, e.g. "Add St Marina the Great-martyr (July 17)".

## Reporting back

The user reads results in the Claude app. Keep the summary short and plain:

- what was added, with word counts per age version;
- the scenes, with the PNG previews sent;
- any calendar or art-kit changes;
- a "Please check before publishing" list covering sources that couldn't be read, disputed
  details and how they were handled, and the reminder that there has been no clergy review.

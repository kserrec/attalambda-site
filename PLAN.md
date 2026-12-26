# Lisp programs and four ways to check them

The 0.12.0 release brings symbols, quotation, hygienic macros, modules,
System Fω and two working programs written in AttaLambda.

- [x] Compared the seven files and five clean page URLs on both
  public domains with `657fa0c`. All 24 matched. Keep the same URLs,
  page structure, lesson anchors and script-free delivery.
- [x] Follow a call from quoted data through expansion and module use.
  Compare the four checkers on existing examples and introduce kinds
  through a change that affects checking and leaves execution intact.
- [x] The Linux archive from `5a66c8d` and the source launcher ran all
  28 complete listings, including a library and entry tested together.
  With four edits and two quoted expressions this gave 33 program runs
  and 120 checking commands per path. Verified the interpreter, scope
  checker and shell examples separately. One initial source check of
  the List sum returned 70 during concurrent testing. It passed without
  changes on a direct repeat, 32 further repeats and the repeated set.
- [x] Checked 200 links including the versioned source targets, all
  54 anchors and four source excerpts. Chrome 159 passed 40 layout checks
  at 320, 390, 720 and 1440 CSS pixels with disclosures open and closed.
  Tab reached navigation, Enter opened disclosures and the arrow keys
  scrolled long code. At 720 pixels the device scale factor was two.
- [x] Published [`8c9a9de`](https://github.com/kserrec/attalambda-site/commit/8c9a9de16c8e1fa55a81b46eda8beba7f3e4e570)
  after [0.12.0](https://github.com/kserrec/attalambda/releases/tag/v0.12.0)
  went live. All 38 distinct external links returned HTTP 200.
  [Workers build](https://github.com/kserrec/attalambda-site/runs/160867652590)
  `2719e478-654a-4b81-ac6d-3222c7a1d877` deployed version
  `3df764c1-8563-4cc6-bc2c-41caadff35de` at `2026-12-26T23:56:53Z`.
  After propagation, two consecutive checks of all 24 URLs on
  attalambda.com and www.attalambda.com matched the five HTML files,
  their five extensionless routes, stylesheet and license byte for byte.

---

# Teaching type systems on attalambda.com

This update follows the 0.11.0 release. Keep the existing five pages, plain
HTML, readable column, keyboard navigation and permanent links. Keep every
explanation of how selectors, tags, numbers, Lists, errors, recursion and the
host work. Use a complete example before introducing a term that describes it.
Give each page its own job so readers can go straight to a command or work
through the reasoning.

## Phase 1 — Check what changed

- [x] 1. Compared all seven public files with site commit `62edc9e`. The
  deployed site matched it and described v0.8.0. The old lesson on runtime
  types predated optional static checking. The links and download steps
  still pointed to that earlier version.
- [x] 2. Compared the 0.9.0 and 0.10.0 release records, the 0.11.0 language
  implementation and its tests. Cover inference, selecting a checker,
  partial evidence, list-case, explicit polymorphism, and the practical
  changes to file loading, diagnostics and effects.
- [x] 3. Verified that the Cloudflare build publishes the current HTML,
  stylesheet and license. Keep that file set, the current navigation,
  and all existing lesson anchors. No framework, client script or extra
  deployment configuration is needed.

## Phase 2 — Teach one execution model and three ways to check it

- [x] 1. Home introduces the language as a Lisp for learning type theory.
  Keep the runnable square example. Give readers a direct path to compare
  the same program under different rules.
- [x] 2. Learn connects the current explanation of tags and lazy evaluation
  to static checking. Show a type conflict in a skipped branch, explain
  checked source versus evaluated expressions, and contrast a named
  identity with the same function received as a parameter. Introduce the
  five Lisp forms for System F as the example needs them. Trace erasure,
  type arguments, higher rank, and instantiation at a universal type.
  Explain the limits of the evidence.
- [x] 3. Examples supplies complete files with observed outputs, a matrix
  of verdicts, and small edits that change the verdict. Compare three List
  sums to show why handling the empty case explicitly matters.
- [x] 4. Language gives a compact reference for checker selection, types,
  scope, recursion, library limits, status codes and runtime behavior.
  Connect operations and examples to the versioned API. Explain the
  file-run and I/O changes where users encounter them.
- [x] 5. Get started verifies the Linux archive, runs a file, checks it
  without effects, compares modes and distinguishes the interactive shell
  from file checking. Update every release link and source excerpt.

The comparison starts with a named identity, moves the calls inside
a function and adds a type to its parameter. It also shows a case
where the two inference systems pass and System F fails. All three
List sums print 6, with different obligations left open. The report
excerpt uses the counting and diagnostic rules of the actual executable.

## Phase 3 — Verify and publish

- [x] 1. Downloaded the [0.11.0 release](https://github.com/kserrec/attalambda/releases/tag/v0.11.0)
  anonymously and verified the archive against its checksum. Checked the
  commands and interactive input with that executable. All 22 runnable
  listings (15 distinct programs) produced the displayed output, including
  line endings. The three verdicts and the default check matched for nine
  comparison files and both suggested edits. Verified 174 links, including
  35 distinct external destinations, and matched the four excerpts against
  the tagged source at `9811c1b`.
- [x] 2. Check HTML structure, links and fragments, then exercise navigation,
  keyboard focus, disclosures, code scrolling, phone widths and a large
  text or zoomed desktop view. Keep content readable without scripts.
- [x] 3. Published [site commit `5f100b2`](https://github.com/kserrec/attalambda-site/commit/5f100b2e063e3512a4f8ee72f68cbb51589265cd)
  after the release went live. [Cloudflare Workers build](https://github.com/kserrec/attalambda-site/runs/158762982148)
  `13b3beb0-48c3-4cee-bb02-e99c715dcb9f` completed at
  `2026-12-23T16:41:26Z` and deployed version
  `c6dd141c-4e04-4dd9-a8a3-4eaf3012c49c`. After the update reached both
  domains, two successive checks returned HTTP 200 and identical bytes
  for all 24 URLs. Each domain served five HTML files, the stylesheet,
  the license and the five corresponding page URLs without extensions.

Verified in Chrome 159 at 320, 390, 720 and 1440 CSS pixels, including
a 2× desktop view at 720. Keyboard Tab reaches links and scrollable code.
Enter activates disclosures. Both open and closed views fit without page
overflow. The phone layout uses shorter linked table labels and a line
break in the square example. All original anchors and the four source
excerpts remain valid. No executable JavaScript is required by the site.

---

# Ground-up learning redesign

Specification: `attalambda-site-ground-up-learning-redesign-spec.md`, supplied
2026-09-17. Original endpoint: implemented, tested, reviewed candidate.
After acceptance, Kyle explicitly authorized committing, pushing, and publishing
on 2026-09-17. Git destination: `origin/main` in `kserrec/attalambda-site`.
Production destination: `https://attalambda.com/`, confirmed by Kyle.

## Verified starting state

- Branch: `main`; HEAD and remote main:
  `46263fec9e8478b079aeadd7e32d8981c09fbbed`. Clean worktree, no open site PRs.
- Existing production files: four HTML pages and `style.css`; `LICENSE` stays
  unchanged. Add `learn.html`; this implementation record is the only intended
  additional non-production file. No language repository changes.
- Latest public release: `v0.8.0`, source
  `f309199baa170ba5b12ff6b18b60dc49c114a8a1`.
- Newer language main inspected:
  `f6938b286329532230be210de0eaaa398286d38a`; differences are documentation only.
- Temporary evidence, source excerpts, downloads, programs, browser profile,
  screenshots and scripts: `/tmp/attalambda-redesign/`, outside this repository.
- Spec references to “six pages” mean five HTML pages plus the shared CSS file.

## Release teaching truth sheet

All paths below refer to the release source, not newer main.

- `macros/macros.rkt`: `def` emits a `define` with nested unary lambdas.
  `lang/expander.rkt` curries applications/lambdas, lowers sequential `let`,
  `list`, and `cond`; rejects ordinary recursive module bindings.
- `core/logic.rkt`: raw true/false choose their first/second arguments.
  `core/typed-logic.rkt`: public TRUE/FALSE wrap those selectors with Bool tag.
- `core/pair.rkt`: `raw-pair left right selector = ((selector left) right)`.
  `core/objects.rkt`: object = pair of tag and payload; no host struct.
- `core/tags.rkt`: Church tags 0 Error, 1 Bool, 2 List, 3 unassigned to a
  current public type, 4 Result, 5 Char, 6 String, 7 Rat, 8 Unit, 9 Byte,
  10 Option, 11 Map. Error kinds/positions also use Church metadata.
- `core/rat.rkt`, `core/int.rkt`, `core/binary-nat.rkt`, literal expansion:
  Rat payload pairs a signed numerator with a positive denominator, reduced;
  numerator pairs raw Boolean sign with binary magnitude. Magnitudes are
  lambda-encoded Lists of raw Boolean bits, not Church arithmetic or host ints.
- `core/errors.rkt`, `core/lists.rkt`: nonempty List = tagged pair(head, tail).
  Canonical NIL has empty-list-error in both payload positions. NIL and that
  Error's empty frame list are tied together through a fixed point.
- `core/option.rkt`: Option payload = pair(raw is-some Bool, payload);
  NONE uses raw-false for both. Public some propagates an Error argument.
- `core/result.rkt`: Result payload = pair(raw success Bool, payload).
  make-ok propagates Errors; make-err deliberately consumes an Error as data.
- `core/errors.rkt`, `core/typecheck.rkt`: Error payload = pair(root, frames);
  root = pair(kind, details); mismatch details = pair(position,
  pair(expected, actual)); frame = pair(function-name, pair(position, expected)).
  New frames are prepended; rendering reverses them to show the origin first.
- `core/fix.rkt`, `lang/expander.rkt`: rec gives a function its recursive self
  via language-fix (imported raw-fix). Fixed point is built from self-application;
  lazy evaluation matters. Describe as a fixed-point combinator.
- `runtime/host.rkt`, `runtime/codec.rkt`: host validates/converts encoded
  requests and handles stdout, read-line, files, TCP, exit. Pure core arithmetic
  and data operations remain lambda computation; host conversion is a boundary.

## Phases and steps

- [x] Phase 1: 1.1 workspace, 1.2 release identity, 1.3 source truth sheet,
  1.4 artifact download/checksum/version/help/file/transcript/interactive probes.
- [x] Phase 2 implementation: 2.1 Learn shell/anchors, 2.2 navigation,
  2.3 page roles. Parser and ordinary HTTP checks pass.
- [x] Checkpoint 2 browser gate: all five pages opened through file:// and
  HTTP in real Chrome; all 50 local header-navigation paths passed.
- [x] Phase 3: 3.1 foundation/reduction, 3.2 currying/def, 3.3 raw Bool,
  3.4 real pairs. Fresh prerequisite-order review passed.
- [x] Phase 4: 4.1 actual objects, 4.2 structural notation, 4.3 semantic
  notation, 4.4 minimal styles. Fresh abstraction-integrity review passed.
- [x] Phase 5: 5.1 public Bool, 5.2 runtime contracts, 5.3 Church tags,
  5.4 practical Rats, 5.5 List, 5.6 Option, 5.7 Result, 5.8 Error.
  Source comparison and real mismatch/nested-mismatch execution passed.
- [x] Phase 6: 6.1 recursion problem, 6.2 fixed point, 6.3 host, 6.4 synthesis.
  Main lesson reviewed with disclosures excluded; core path stands alone.
- [x] Phase 7: 7.1 concise Home, 7.2 Language overview, 7.3 Examples,
  7.4 current download/shell, 7.5 stale-copy removal. Whole-site content
  coherence reviewed; final HTML download instructions executed cleanly.
- [x] 8.1 HTML/CSS simplicity review; no new dependency or external resource.
- [x] 8.2 real-browser 320px and 390px layouts.
- [x] 8.3 real-browser desktop at 1440px and actual 200% browser zoom.
- [x] 8.4 real-browser keyboard, visible focus, all four disclosures, all
  17 Learn fragments, and horizontally scrolling code blocks.
- [x] 8.5 all final complete programs and displayed outputs executed.
- [x] 8.6 all local links and fragment targets checked.
- [x] 8.7 all 30 unique external links reachable (HTTP 200).
- [x] 8.8 fresh content/source/simplicity review. One CSS selector concern
  corrected and independently rechecked; no unresolved content findings.
- [x] 8.9 working-tree identity and repository hygiene recorded.
- [x] Checkpoint 8: final candidate gate passed. The six production files
  still match the recorded hashes; all earlier execution/source evidence remains valid.

Implementation continued through source-based work after the browser gate was
blocked, rather than treating unavailable browser evidence as a pass. This is
an explicit execution-order deviation. Browser authorization was subsequently
confirmed and all browser acceptance criteria were completed, as recorded below.

## Verification evidence

- `git status --short --branch`, `git rev-parse HEAD`, `git remote -v`;
  GitHub API latest release, site main, open PRs, language main queries.
- Release source read with `git show v0.8.0:<explicit path>`; newer main
  compared using `git diff v0.8.0 f6938b2 --stat` with dotenv exclusions.
- Public Linux archive and SHA256SUMS fetched via `curl -fL`; in an empty
  temporary directory, `sha256sum -c SHA256SUMS` reports OK. Archive SHA256:
  `f1b8b49ba659485e089ffcf38d1d5999016131de65e21177bb922fa86013d3fc`.
- `tar -xzf` extraction; binary `--version` → `AttaLambda 0.8.0\n`;
  `--help` shows file, --repl, --no-history; included hello →
  `Hello from AttaLambda.\n`.
- Temporary programs: mismatch → `ERROR(add(arg2 expected RAT got STRING))`;
  nested mismatch → `ERROR(add(arg2 expected RAT got STRING)\n  -> mult(arg2 expected RAT))`.
  Both exit 0, no trailing newline, no stderr.
- `--repl --no-history` with fractional addition, saved twice function and
  `(twice 21)` → `=> 1/2\n=> 42\n`; :help on stderr; :quit exits 0.
- Automated pseudo-terminal test of `--no-history` observed the banner,
  `atta> ` prompts, `=> 1/2`, silent definition, `=> 42`, and normal :quit exit.
  Raw transcript: `/tmp/attalambda-redesign/interactive-pty.txt`.
- `python3 /tmp/attalambda-redesign/check-site.py` extracted and decoded all
  complete programs from final HTML, wrote temporary .attl files, ran the
  public binary, and compared exact stdout bytes. All 10 passed, all exit 0,
  no stderr. Shell input extracted from Get started also matched exact output.
- That temporary parser checked 88 local links/fragments across all five HTML
  pages, unique IDs, heading order, one main and h1 per page, consistent
  navigation/order/current-page labels, and named keyboard-focusable code
  blocks. All passed. No scripts or event-handler attributes were found.
- `python3 -m http.server 8765 --bind 127.0.0.1` served all five pages with
  HTTP 200 and exact file bytes; no browser behavior is inferred from this.
- `python3 /tmp/attalambda-redesign/check-external.py` performed HTTP HEAD
  checks with redirects for all 30 unique external links; every target returned
  200, including pinned sources, release assets, example links and Rojas PDF.
- `python3 /tmp/attalambda-redesign/check-install.py` fetched both links from
  final Get started HTML into a new empty temporary directory. It executed
  the published checksum/extraction/version/included-example/custom-program
  commands and compared every displayed output exactly. The same fresh
  artifact passed the final shell transcript. Extraction used TAR_OPTIONS
  exclusions for opaque dotenv files; no dotenv contents were accessed.
- `racket /tmp/attalambda-redesign/probe-foundations.rkt` applied the actual
  pinned macros, Boolean functions, pair/object selectors, Church numeral 7,
  and fixed-point implementation. Forced results matched
  `(apple apple orange A B payload yes 7 120)` exactly. The initial probe
  printed unevaluated promises; only the temporary probe was corrected to
  force its list and compare actual values.
- Two fresh read-only reviewers compared content to release source. The first
  correctly reconstructed the selector lambda and binary Rat payload from the
  semantic object drawing, and found no prerequisite-order/content issue.
  The final reviewer found no content inaccuracies or scope creep. It spotted
  that `nav a { white-space: nowrap }` also affected the long new Learn TOC;
  this was scoped to `header nav a`, and the reviewer verified the correction.
  No rendered mobile result is claimed from this source-level correction.
- `git diff --check` passes. The new Learn file was separately checked with
  `git diff --no-index --check /dev/null learn.html` (exit 1 denotes a new-file
  diff, with no whitespace diagnostics) and a trailing-whitespace scan.
  All six production files contain no 0.7.0 or obsolete source-commit reference.

### Final program outputs

All ten outputs have no trailing newline. Duplicate examples were run from
each final HTML occurrence, not inferred from another page's result.

- Home list mapping: `[1, 4, 9, 16]`.
- Learn exact addition: `1/2`.
- Learn mismatch: `ERROR(add(arg2 expected RAT got STRING))`.
- Learn nested mismatch: `ERROR(add(arg2 expected RAT got STRING)\n  -> mult(arg2 expected RAT))`.
- Learn factorial: `120`.
- Examples hello: `"Hello, world."` (quotation marks included).
- Examples fraction: `1/2`.
- Examples mapping: `[1, 4, 9, 16]`.
- Examples factorial: `120`.
- Get started custom hello: `"Hello, world."` (quotation marks included).
- Included distribution hello (separate workflow check):
  `Hello from AttaLambda.\n`.
- Shell results: `=> 1/2\n=> 42\n`.

Here `\n` records an actual newline. Full temporary evidence is in
`site-checks.json`, `external-checks.json`, `install-checks.json`, and
`foundations-output.txt` under `/tmp/attalambda-redesign/`.

## Browser verification and resolved access issue

The first Chrome launch inside the shell sandbox failed because its sandbox
helper could not run there. The escalation tool then returned `rejected by
user`; that message did not establish that Kyle personally rejected it. Kyle
explicitly clarified that he had not rejected anything and approved browser
verification. Retrying the Chrome launch with that authorization succeeded.
No browser safeguards or system security settings were changed.

Real browser: Chrome 153.0.8010.47, isolated temporary profile at
`/tmp/attalambda-redesign/chrome`, remote debugging restricted to localhost.
One-off browser checks use Node's built-in WebSocket and Chrome's DevTools
Protocol; no package or site JavaScript was added.

- `node /tmp/attalambda-redesign/check-browser.mjs`: all five pages at 320px,
  390px, and 1440px (15 layout cases), each with disclosures closed and open.
  No document-wide horizontal overflow, clipped links/disclosure controls,
  clipped tables or code-block containers. Long code scrolls within its block.
- Same check opened each page from disk and over HTTP, verifying stylesheet
  application and following all five local header links from each starting
  page under both schemes: 50 navigation paths passed.
- `python3 /tmp/attalambda-redesign/browser-zoom.py --200` sent native Chrome
  zoom keyboard shortcuts on the isolated display. Device emulation was
  cleared first. The real window stayed 1440px wide while the content viewport
  became 720 CSS pixels, devicePixelRatio became 2, and visualViewport.scale
  stayed 1: actual browser zoom, not pinch zoom or a CSS transform.
- `node /tmp/attalambda-redesign/check-zoom.mjs`: all five pages passed at
  that native 200% zoom, both disclosure states, including keyboard focus.
  Zoom was restored to 100% afterward.
- `node /tmp/attalambda-redesign/check-keyboard.mjs`: Tab traversed 183
  visible links/code blocks/disclosure controls across all five pages with
  the expected visible 2px red outline. Enter opened each of four native
  disclosures and Space closed it. Another nine controls inside open
  disclosures entered the Tab order and retained visible focus.
- Enter activated all 17 Learn contents links, with correct URL fragments
  and heading positions inside the viewport. ArrowRight scrolled a long
  focused code block by 20px while page scrollX stayed 0.
- Screenshots were visually inspected for desktop Home, desktop/mobile object
  derivation, mobile contents, the tag table, Language, the interactive-shell
  instructions, keyboard code focus, and the real 200% view. Text, wrapping,
  code scrolling, tables and sparse visual identity are readable and intact.
- Temporary test-harness issues were diagnosed without changing the site:
  keyboard events sent before the first rendered frames could be dropped;
  waiting for animation frames produced 10/10 delivered events. Enter events
  needed their text/keypress component to activate native details; event logs
  proved the omitted keypress and then the correct click. Closed details can
  retain client rectangles while being invisible, so the expected Tab-order
  list uses the browser's checkVisibility() result. Final checks pass with
  those test-harness corrections; no production correction was required.

Detailed evidence: `browser-layout-checks.json`, `browser-zoom-checks.json`,
`browser-keyboard-checks.json`, and PNG screenshots under
`/tmp/attalambda-redesign/`. All browser requirements are now verified.

## Delivery identity and cleanup

The verified candidate was prepared on `main` from
`46263fec9e8478b079aeadd7e32d8981c09fbbed`. Its six production files are
identified by the SHA-256 hashes below; publication uses these exact inputs.

Production changes: new `learn.html`; modified `index.html`, `language.html`,
`examples.html`, `get-started.html`, `style.css`. This `PLAN.md` is the sole
additional documentation file, justified by the required durable record.
No permanent test files or runtime code changed. `LICENSE` is unchanged;
there were no unrelated starting changes to preserve. Home and Examples keep
their original runnable program behavior, reverified on 0.8.0.

At final read-only status, the separate language repository reports modified
`HANDOFF.md` and `PLAN.md`. This task made no writes there; those concurrent
documentation changes were left untouched. Teaching evidence remains pinned
to the release commit rather than that working tree.

- `index.html`: `3bdf4f4eed313b0fd1dce89a26c83a21c01f1c073c853fa35ce850c8ff5cb909`
- `learn.html`: `7938b74b41d3b710ed809f0a525a720cb31e698685defa258634c5fff9992339`
- `language.html`: `b8e43ce051c7bc1374e147598186536f9dae368b1558f0f781454c11c1485494`
- `examples.html`: `dbc0244a411b73b87de8a8cbbe7cea27bab5b4345fc730026d4ced2a22f3a7cd`
- `get-started.html`: `5924bdd18fbb790c707f8b232d82ec1e0239c1a5b71f011ff2ad3d54ae9782ba`
- `style.css`: `4df13cc214a5790cabf8aa335baf2f099a157b6aedcf6f8bece2e239c843425b`

All downloaded archives, extracted distributions, temporary source excerpts,
programs, scripts, and browser-profile files are outside the repository under
`/tmp/attalambda-redesign/`. Browser screenshots also remain there; no
generated asset entered the repository. The temporary browser and HTTP server
were closed after verification.

## Delivery status

Implemented, tested, and reviewed: yes. All candidate acceptance gates passed.
Kyle authorized commit, push, and publication on 2026-09-17.

The implementation commit is
`7f0f12c4ab3c79fa41b6a5eb326c82cf234cf367` (Teach AttaLambda from lambda
calculus through runtime values), pushed successfully to `origin/main` in
`kserrec/attalambda-site`. GitHub's main commit matched it and the local branch
had zero commits ahead or behind. This subsequent documentation-only commit
records that delivery result; all six production hashes remain unchanged.

The repository's only branch is main, it has no protection rules, and no
pull-request workflow is defined. No PR or merge is required for this direct
push. No temporary verification process remains listening on ports 8765 or
9229; the session's browser and server were closed.

Published and verified at `https://attalambda.com/` and
`https://www.attalambda.com/`, including the new Learn page at `/learn`.
All 14 live-file checks passed after deployment of
`93f47d710768621903192ec24e19065ff330f4f4`. The final documentation-only commit
records this result; production files remain exactly the tested candidate.

### Existing hosting and diagnosed blocker

The September 14 session record establishes the actual deployment mechanism:
Kyle connected `kserrec/attalambda-site` to the Cloudflare Worker
`attalambda-site` through the Cloudflare dashboard's GitHub integration,
successfully deployed it, and attached both domain names. Cloudflare Workers
Builds performs deployment using its own GitHub connection. Neither GitHub
Actions nor a local Wrangler login is required for that path. Earlier advice
that a Cloudflare plugin was required was mistaken; no plugin installation is
needed to restore the existing deployment mechanism.

The first September 17 live probe returned the original homepage exactly,
SHA-256 `6cce269782983aa925ce951289dc7c82b9bc6ec90608118efeebcf5878368a0c`.
Kyle subsequently confirmed that Deployments and View build history contained
only the original September 14 build. His September 17 15:17:50 screenshot
showed the banner "This project is disconnected from your Git account."
The saved repository was `kserrec/attalambda-site`, production branch `main`,
and included build-watch paths `*`. This is direct evidence of the disconnected
GitHub integration, rather than a failed site build.

Kyle reconnected the GitHub account and reported that the warning disappeared.
The original build command copied an explicit file list that predated
`learn.html`, so the revised command adds that file:

```sh
mkdir -p public && cp index.html learn.html language.html examples.html get-started.html style.css LICENSE public/
```

The deployment command configured during the original successful setup is:

```sh
npx wrangler deploy --assets ./public --name attalambda-site --compatibility-date 2026-09-14
```

Kyle reported saving the revised build command after being instructed to save
it in Cloudflare. A newly created local `public/` directory contained exact
copies of the seven listed source files. These generated copies were preserved
outside the source repository at
`/tmp/attalambda-redesign/local-upload-copy-20260917/` after verifying the exact
file set and byte equality. No upload artifact is included in the source commit.

Temporary Wrangler 4.134.0 remains outside the site repository at
`/tmp/attalambda-publish-tools/`. Its unauthenticated local state does not block
Cloudflare-hosted builds. No local interactive login was started, and all
Wrangler probes used `--env-file /dev/null`; no dotenv file was inspected.

Pushed deployment-record commit
`4bcc69a9921bbb9b2078cc9d165360a4fff331d5` to `origin/main`. It triggered
Cloudflare build `9698f22d-08a0-4f1a-87f2-d88e884750a2`, which GitHub reports
completed successfully at 2026-09-17 22:25:58 UTC, publishing Worker version
`d7c536e5-74b2-42bc-af6c-ea24122ccf16`. This proves the restored GitHub trigger
works. No production source file changed during this deployment repair.

The first build after reconnection passed 12 of 14 live-file checks. The four
existing pages, stylesheet, and license on both domains exactly matched the
source; `learn.html` returned HTTP 404 on both domains. Direct `/learn` and
unique-query requests also returned 404.

Kyle then pasted the full saved Cloudflare build command. It still copied only
`index.html language.html examples.html get-started.html style.css LICENSE`,
which directly explains the absent Learn asset. He replaced the Cloudflare
Build command with the revised command above and explicitly confirmed
"saved in Cloudflare". The subsequent push successfully tested this corrected
upload list.

The verification script is `/tmp/attalambda-redesign/check-live-site.py`.
Evidence for the first, incomplete deployment is at
`/tmp/attalambda-redesign/publication-check/1789683979329121878/report.json`.
All downloaded responses and headers are outside the source repository.

### Verified publication

Commit `93f47d710768621903192ec24e19065ff330f4f4` triggered Cloudflare build
`55d6d4c8-611c-4ef3-b885-9efd9eb2586f`, which completed successfully at
2026-09-17 22:35:22 UTC and published Worker version
`88960041-53d4-4b92-aeeb-9206e7183329`.

The live verification report is
`/tmp/attalambda-redesign/publication-check/1789684540581614333/report.json`.
All seven files on both domain names returned HTTP 200 after redirects and
matched the source SHA-256 hashes byte-for-byte: five HTML pages, `style.css`,
and `LICENSE`. The new `learn.html` URL redirects successfully to `/learn`.
No application or teaching-content change was needed during deployment repair.

The original acceptance checks remain applicable to these identical published
files: executable examples, release-download instructions, local/external links,
real browser layouts and 200% zoom, keyboard navigation, and both fresh reviews.
No session verification server remains listening on ports 8765 or 9229.

The restored Cloudflare GitHub integration now demonstrably builds pushes to
`main` and publishes them to both domain names. Its Build command explicitly
lists upload files; add future public files there when adding them to the site.
Generated upload files remain outside the source repository. No required
implementation or publication work remains after the final record is pushed
and its automatic build succeeds.

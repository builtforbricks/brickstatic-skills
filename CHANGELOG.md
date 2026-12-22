# Changelog

Each release of this pack names the Brickstatic version it was checked against (`verifiedUpTo` in
`skills/brst-update/references/index.json`). Skills and plugin are released together; a pack never describes a
plugin that has not shipped.

## 0.11.1, 2026-12-22

Verified up to Brickstatic 1.10.1. It goes out with Brickstatic 1.10.1. `brst-static-export`, Runs and retention:
History's **Log** opens a past export's log with **Download log**, and the log is kept for every listed export after
its files are removed.

## 0.11.0, 2026-12-21

Verified up to Brickstatic 1.10.0. It goes out with Brickstatic 1.10.0. `brst-static-export`: a page per Bricks Events
date, every REST address and the addresses only WordPress answers kept on WordPress, the files a script loads by name,
what the check now reports, Bricks Events' popups left as AJAX popups. `brst-preflight-findings`: the rows for Bricks
Events' features and for Bricks Form actions that sign in or act on an account; `third_party_calls` and `popups_ajax`
as they read now. `brst-forms-routes`: what each Bricks Form action does from a static page.

## 0.10.2, 2026-12-15

Verified up to Brickstatic 1.9.2. It goes out with Brickstatic 1.9.2. `brst-github-deploy`: an export in which pages
failed deletes nothing from the branch; before 1.9.2 the push deleted those pages. A page update whose page failed says so.
`brst-static-export` and `brst-github-deploy`: an export that renders no page of its own (every page redirected, as
behind a login wall) publishes nothing and says why.

## 0.10.1, 2026-11-22

Verified up to Brickstatic 1.9.1. It goes out with Brickstatic 1.9.1. `brst-static-export`: SEOPress's sitemap is taken
from SEOPress itself, so it goes in even when `robots.txt` does not name it; before 1.9.1 such a site showed
`/wp-sitemap.xml` in Check the site and exported no sitemap.

## 0.10.0, 2026-11-15

Verified up to Brickstatic 1.9.0 (the Cloudflare target). It goes out with Brickstatic 1.9.0.

- `brst-cloudflare-deploy` (new): the Cloudflare card, Test connection, a Worker that already exists, what a publish
  sends and removes, the workers.dev address and a custom domain, limits, failures and the WP-CLI commands.
- `brst-start-here`: `export-start` takes `target: cloudflare`; publishing to Cloudflare is in the never-do list.
- `brst-static-export`: Cloudflare among the targets, the page-update choices and Where updates go.
- `brst-server-deploy`: Where updates go lists Cloudflare.

## 0.9.3, 2026-11-12

Verified up to Brickstatic 1.8.3. It goes out with Brickstatic 1.8.3. `brst-static-export`: a page that does not answer
in three minutes is given up and named, a step gets five minutes, and a screen left open overnight renews its login check.

## 0.9.2, 2026-11-09

Verified up to Brickstatic 1.8.2. It goes out with Brickstatic 1.8.2. `brst-preflight-findings`: the new
`network_folder` row (a site in a folder of a WordPress network keeps the folder), and the network causes under
`extras`.

## 0.9.1, 2026-11-06

Verified up to Brickstatic 1.8.1. It goes out with Brickstatic 1.8.1. No skill changed: 1.8.1 adds two read-only filters for other plugins.

## 0.9.0, 2026-11-05

Verified up to Brickstatic 1.8.0. It goes out with Brickstatic 1.8.0.

- `brst-static-export`, `brst-start-here`: JetSmartFilters and JetEngine's load more, calendars and maps work through WordPress,
  what was measured and what is not.
- `brst-preflight-findings`: the rows `filters_connected`, `filters_no_origin`, `filters_reload`, `filters_mixed`,
  `filters_provider`, `filters_untested`, `listing_asking`, `listing_lazy`; `forms_reachability` is labelled WordPress
  reachability and covers all of these.

## 0.8.0, 2026-11-05

Verified up to Brickstatic 1.7.0. It goes out with Brickstatic 1.7.0.

- `brst-forms-routes`: Fluent Forms is connected: it always sends to this WordPress site, what was measured and what is not.
- `brst-preflight-findings`: the row `forms_token`, and a connected plugin's forms are not `forms_unhandled`.

## 0.7.2, 2026-11-03

Verified up to Brickstatic 1.6.2. It goes out with Brickstatic 1.6.2.

- `brst-static-export`: a missing file line says `(used by <file>)`; on 1.6.1 and before, a missing file named like
  script code (`url, document.baseURI`) is a false finding from a page's inline script, and the export is whole.

## 0.7.1, 2026-11-03

Verified up to Brickstatic 1.6.1. It goes out with Brickstatic 1.6.1.

- `brst-forms-routes`: the WordPress address for forms is an install's address and refuses a form's own address; a form
  whose action is the site's REST API keeps it on the static site and gets its answer there (measured with WS Form Lite);
  what to say and what never to say about other form plugins.
- `brst-preflight-findings`: `forms_unhandled` and the 1.6.1 REST case.
- `brst-static-export`: the check's findings as log lines, and form actions that stay absolute.

## 0.7.0, 2026-11-03

Verified up to Brickstatic 1.6.0. It goes out with Brickstatic 1.6.0.

- `brst-static-export`: Query filters: the items come from the loop's own query, so an element that runs Bricks' Query
  Loop but prints no item per post is filtered too; the document event `brickstatic/filters/result` and its fields;
  what to say and what never to say about custom elements.

## 0.6.1, 2026-11-02

Verified up to Brickstatic 1.5.1. It goes out with Brickstatic 1.5.1.

- `brst-static-export`: Query filters: a loop at -1 is one page of every item; filters work with Bricks' Element ID &
  class set to as needed (the data attributes the script uses); what 1.5.0 did in both cases.

## 0.6.0, 2026-11-01

Verified up to Brickstatic 1.5.0. It goes out with Brickstatic 1.5.0.

- `brst-static-export`, `brst-start-here`: Query filters on the static copy: checkbox, radio, select and search filters
  on a page's post loop, with counts, pagination and the address, up to 1,000 items; the kinds left out, with the
  measured sizes.
- `brst-preflight-findings`: the rows `filters_static` and `filters_over_cap`; `filters` now names the reasons.

## 0.5.0, 2026-10-30

Verified up to Brickstatic 1.4.0. It goes out with Brickstatic 1.4.0.

- `brst-static-export`, `brst-start-here`: Other search forms, a CSS selector that gives site search to search forms
  that are not an element (a widget's, a shortcode's, the theme's).
- `brst-preflight-findings`: the `search_other` row.

## 0.4.1, 2026-10-30

Verified up to Brickstatic 1.3.1. It goes out with Brickstatic 1.3.1.

- `brst-static-export`, `brst-start-here`: site search works with another plugin's search element once that plugin
  names it with `brickstatic/search/elements`.
- `brst-server-deploy`: `server set-secret` needs the host saved first, and says so.

## 0.4.0, 2026-10-26

Verified up to Brickstatic 1.3.0 (the Your server target: SFTP, FTPS and FTP). It goes out with Brickstatic 1.3.0.

- `brst-server-deploy` (new): the Your server card, Test connection and accepting the SFTP server's key, a folder that
  already holds files, what an upload sends and removes, the manifest, failures and retries, automatic updates to the
  server, the WP-CLI server commands, and what the skill never does with the password or the key.
- `brst-start-here`: `export-start` takes `target: server`; uploading to the owner's server is in the never-do list.
- `brst-static-export`: the third target, `--target=server`, and Where updates go for automatic updates.

## 0.3.6, 2026-10-25

Verified up to Brickstatic 1.2.6 (the GitHub token on a PHP without the sodium extension, and the security review's
fixes). It goes out with Brickstatic
1.2.6.

- `brst-github-deploy`: a PHP without the sodium extension stores the token with WordPress's own copy of sodium; on
  1.2.5 and older, saving it there ended in a white page.
- `brst-static-export`: the fixes of Brickstatic's security review in 1.2.6 that change what an export does: export
  mode drops the browser's post password, comment and shop cookies; a file in a folder closed to visitors goes through
  the web server.

## 0.3.5, 2026-10-24

Verified up to Brickstatic 1.2.5 (GitHub pushes with identical files, History relists lost runs, form shortcodes in page
content). It goes out with Brickstatic 1.2.5.

- `brst-preflight-findings`: `forms_unhandled` also lists form shortcodes and blocks in ordinary page content; what a
  form plugin's own form does from a static copy (measured).
- `brst-forms-routes`: shortcodes in page content; a CRM fed through a Bricks Form's Webhook action (measured).

## 0.3.4, 2026-10-24

Verified up to Brickstatic 1.2.4 (Windows paths, the files count while files are fetched). It goes out with
Brickstatic 1.2.4.

- `brst-static-export`: Windows, and what an export made there before 1.2.4 may lack.

## 0.3.3, 2026-10-24

Verified up to Brickstatic 1.2.3 (no PHP warning on a fresh install). No skill changed: nothing the skills describe
moved. It goes out with Brickstatic 1.2.3.

## 0.3.2, 2026-10-23

Verified up to Brickstatic 1.2.2 (the ZIP without the PHP zip extension, a host that blocks the browser). It goes out
with Brickstatic 1.2.2.

- `brst-preflight-findings`: the note `zip_builtin` (a server without PHP's zip extension; Brickstatic builds the ZIP
  itself).
- `brst-static-export`: the ZIP without the zip extension, the reason when no ZIP is built, and the export pausing on a
  host that blocks the browser.

## 0.3.1, 2026-10-22

Verified up to Brickstatic 1.2.1 (two admin screen fixes: the GitHub Token field shows again, the export result's
spacing). No skill changed: nothing the skills describe moved. It goes out with Brickstatic 1.2.1.

## 0.3.0, 2026-10-20

Verified up to Brickstatic 1.2.0 (BFB Advanced Forms on the static site). It goes out with Brickstatic 1.2.0.

- `brst-forms-routes`: BFB Advanced Forms (always to this WordPress site, the Error message only, payments and Save for
  later back on the static site, what cannot work), and form elements the preflight lists as not handled.
- `brst-preflight-findings`: the rows `forms_advanced_cart`, `forms_advanced_login`, `forms_advanced_pay_address`,
  `forms_unhandled` (warnings) and `forms_advanced_pay` (a note); the `forms` row counts Advanced Forms.

## 0.2.0, 2026-10-20

Verified up to Brickstatic 1.1.0. It goes out with Brickstatic 1.1.0, and is the pack's first published release
(0.1.0 was prepared for 1.0.0 and never published).

- `brst-static-export`: automatic updates (the card, what starts one, where it goes, the background requests and the
  server cron line, the `auto` context, the failure email) and `wp brickstatic auto status|set|run`.
- `brst-start-here`: never switch automatic updates on or off, change their schedule or run one without the owner's
  word; leave a running one to finish.

## 0.1.0, 2026-10-12

Verified up to Brickstatic 1.0.0. It goes out with Brickstatic 1.0.0.

- First pack: `brst-start-here`, `brst-static-export`, `brst-preflight-findings`, `brst-forms-routes`,
  `brst-github-deploy` and `brst-update`.
- 2026-10-15: the plugin was "Bricks Extensions" with a second extension, Breakpoint Canvas, until this date; the canvas
  moved to BFB Elements Pro and its skill to the BFB Elements pack, and every name here moved to Bricks Static Export
  (`bricks-static-export`, skills `bse-*`).
- 2026-10-19: the plugin is named **Brickstatic**; every name moved again: the pack `brickstatic-skills` (repository `builtforbricks/brickstatic-skills`), the skills `brst-*`, the upgrade script `brst-skills-upgrade`, and every option, command and screen name the skills quote.
- Brought up to the release candidate: the header probe's cases, the
  Woo, language and JSON-with-a-file rows in `brst-preflight-findings`; caches, the link safety net, languages and the
  Woo catalogue in `brst-static-export`; popups, loops, components, file fields and `{{field}}` tokens in
  `brst-forms-routes`.
- Brought up to rc.5: the Brickstatic screen's three tabs and three steps in every skill that names a place on it;
  the download link on the screen's own address, the http:// note, the from-disk link script and the Google hints in
  `brst-static-export`.
- Brought up to rc.7 (the 1.0 additions, 2026-10-16): updating a page from Bricks and the changed files ZIP, site
  search, redirects, extra pages and files, SEO plugin sitemaps, redirected pages skipped, in `brst-static-export`; the
  `search_forms`, `redirects`, `extras` and `sitemaps` rows in `brst-preflight-findings`.
- Corrected after the review of rc.7 (2026-10-17): site search serves the Bricks Search element only, and its 3 MB
  holds up to about 7,500 pages; redirects come from renamed posts, not pages, a prefix redirect works only on a host
  that reads `_redirects`, and on GitHub the export's lines are a marked block below the owner's own; a page update
  fetches the sitemaps again, refuses after the address or archive settings changed, and removes pages now left out
  (a changed files ZIP lists them for deletion by hand); Extra pages and files name their new refusals (the whole
  site, wp-content or uploads folder, folders closed to visitors, the export's own files, a file under Extra pages,
  404 and redirected pages), and files in `.well-known` may have no extension; the new `search_engines` row and the
  no-sitemap note in `brst-preflight-findings`.

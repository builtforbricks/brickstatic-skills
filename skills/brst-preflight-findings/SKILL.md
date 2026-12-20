---
name: brst-preflight-findings
description: "Use when reading or explaining a Brickstatic preflight report (the brickstatic/preflight ability, wp brickstatic preflight, or step 1, Check the site, on the Brickstatic screen): every row id with its level, what it costs the static copy and the fix, in the plugin's own words."
---

# Brickstatic: the preflight findings

Read `brst-start-here` first. The preflight lists what on this site cannot go static and how to fix it. Running it
changes nothing; it stores the last report, which step 1, **Check the site**, and the dashboard show (the counts in view, the rows folded under
**Show what the check found**, open by themselves when there is a blocker). Every export runs it
first.

Each row has an `id` (stable, use it), a `level`, the `feature`, `where` (the pages, templates or menus it was found
on), the `consequence` and the `fix`. Levels: **blocker** (the export will not start until it is fixed), **warn**
(the export runs, but the static copy differs from the live site in a way the owner should decide on), **info** (a
note: what the export does on its own). Blockers sort first. Through the `brickstatic/preflight` ability the
info level is called `note`, and `where` is text: the titles with their addresses, ten at most.

Quote the consequence and the fix as the plugin words them. Propose a fix only in the plugin's terms below, and make
it only on the owner's word. A fix in a page or a form happens in Bricks; a fix of a setting happens on the screen
the fix names.

## Blockers

- **`permalinks`** (Permalinks). Every URL carries a query string, so the export cannot write one file per page.
  Fix: Choose a permalink structure under Settings > Permalinks, for example Post name.
- **`header_probe`** (Export header round trip). The server fetches its own front page with an export token (and a
  cookie page caches step aside for) and expects export mode; when it is missing, a second fetch asks past any cache.
  The row's `probe.case` names what was seen. Blockers:
  - Case `cache`: "A page cache answers even the export's fetches with stored copies (it ignores query strings and
    cookies), so export mode never runs and the cache may keep export pages for visitors." Fix: Make the cache step
    aside for requests that carry the X-BRST-Export header (on nginx: `fastcgi_cache_bypass $http_x_brst_export;` and
    `fastcgi_no_cache $http_x_brst_export;`), or let it cache by query string, or switch it off during the export.
  - Case `request`: "Export mode never ran: a firewall or proxy in front of the site removes the X-BRST-Export header
    from requests, so the export would ship live pages with lazy placeholders and REST calls." Fix: Allow the
    X-BRST-Export request header in the firewall or proxy (it carries a one-time token), or export from a copy of the
    site that is not behind it.
  - Another status: "The front page answered <status> to the probe instead of 200." Fix: Make sure the site address
    answers directly, without a redirect, and that no firewall blocks requests from the server.
  - No token: "No export token could be issued, so export mode cannot be switched on for the fetch." Fix: Check that
    the site can write options, then run the preflight again.

  Not blockers:
  - A request error is a **warn**: "The server could not fetch its own front page (<error>). The export from this
    screen is not affected: your browser fetches the pages. WP-CLI exports and agent abilities fetch from the server
    and would fail." Fix: Nothing to do for exports from this screen. For WP-CLI, ask the host why the site cannot
    reach itself; Site Health under Tools shows the loopback state.
  - Case `stripped`, **info**: "The host removes the export headers from answers. Each page carries its own proof of
    export mode, so the export goes on." Fix: Nothing to do.
  - Case `busted`, **info**: "A page cache answers ordinary requests to this site with stored copies. The export asks
    for every page past the cache, so it is not affected, and the cache never keeps an export page." Fix: Nothing to do.

  The browser export's own preflight skips this probe. Before the first page it checks that no cache answers its
  fetches, and it stops with one sentence when three pages in a row come back without export mode.

## Warnings

- **`render_wordpress`** (Pages that render with WordPress). These pages are set to render with the WordPress
  editor; their Bricks data is ignored and the export gets the WordPress output. Fix: Open each page in Bricks and set
  it to render with Bricks, or leave it if the WordPress output is what you want.
- **`menu_unpublished`** (Unpublished pages in a menu). The menu links to pages that are not published; on the static
  site those links lead to a 404. Fix: Publish the page or remove it from the menu under Appearance > Menus. Each
  place names the menu and the page's status.
- **`css_version`** (CSS files from another Bricks version). "The CSS files were generated by Bricks <old>; this site
  runs Bricks <current>.", or "Bricks has no record of generating its CSS files; pages may export without styles."
  Fix: Regenerate the CSS files so every page gets its styles from the current Bricks build.
- **`css_missing`** (Missing CSS files). These pages have no CSS file on disk, so they export without their styles.
  Fix: Regenerate the CSS files.
- **`css_stale`** (Stale CSS files). These CSS files lag the page content (after an import, a migration or a search
  and replace), so the export would carry old styles. Fix: Regenerate the CSS files.

  The three CSS rows appear only when Bricks loads its CSS as files, and carry the action **Regenerate CSS files** on
  step 1, Check the site (`wp brickstatic regenerate-css`). It writes Bricks' CSS files with Bricks' own generator
  and runs the preflight again; it refuses when the CSS loading method is inline.
- **`filters_static`** (Query filters, since 1.5.0). A note: "Filters work on the static site: <n> filtered loops,
  <m> items. Each page carries every item of its loop; the filters, the counts and the pagination run in the browser,
  and nothing asks WordPress." Fix: nothing; after the export, try a filter on the static copy. In scope: checkbox,
  radio and select filters on a taxonomy, the post type or the author, the search filter, submit, reset, active
  filters, the loop's pagination; the loop a post loop on a page or post of its own, up to 1,000 items.
- **`filters`** (Query filters the static site cannot drive). A warning for the filter elements out of scope; the
  consequence names the reasons: "These filters need WordPress to answer (<reasons>); the export leaves them out.
  Their loop keeps the filters the static site can drive, or is exported unfiltered with plain pagination when it has
  none." Reasons: Query filters switched off under Settings; a range or date filter; a sort or results-per-page
  filter; a filter on a custom field; a filter on a WordPress field other than the post type or the author; a loop that
  is not a post loop, a product loop, a load-more, infinite-scroll or live-search loop; a filter in a template; a loop
  with more items than one page can carry. Fix: use checkbox, radio, select or search filters on a taxonomy, the post
  type or the author, on a page or post of its own; or remove the filter elements; or keep them and accept the
  unfiltered loop.
- **`filters_no_origin`** (No static origin for filters and listings, since 1.8.0). A warning: JetSmartFilters and JetEngine's
  load more and calendars ask this WordPress site, and with no static origin browsers cannot read the answer. Fix: Enter the
  static site's origin under Settings, Address and forms.
- **`filters_reload`** (Filters set to Page reload, since 1.8.0). A warning: a static page always shows the full list. Fix: Set
  Apply type to AJAX on the filter in Bricks.
- **`filters_mixed`** (Filters set to Mixed, since 1.8.0). A warning: the filters work, but the address they write opens the full
  list. Fix: Set Apply type to AJAX, or accept this.
- **`filters_provider`** (Filters on another content source, since 1.8.0). A warning: every source Bricks offers is tested (a
  Bricks Query Loop, a Listing Grid, the two calendars, a map, a JSF Listing); this one is not. Fix: Try them on the static site
  before relying on them.
- **`filters_untested`** (Map filters, since 1.8.0). A warning: JetEngine's location and distance, map sync and user geolocation
  filters are not tested. Fix: Try them on the static site before relying on them.
- **`filters_over_cap`** (Query filters on a large loop, since 1.5.0). A warning: "A filtered loop with more than
  1000 items is exported unfiltered with plain pagination: one page cannot carry that many items." Fix: narrow the loop
  (a post type, a taxonomy, a date range), or split it over several pages with a loop each.
- **`live_search`** (Live search). Live search asks WordPress for results as you type; the export leaves it out. Fix:
  Remove the live search, or replace it with a search service that works from static pages.
- **`search_forms`** (Search forms). With **Site search** on, a note: "Search works on the static site: the export
  builds an index of the pages, shows results as you type and adds a results page. It searches the text of the exported
  pages, not WordPress." Fix: nothing; a page can stay out of the search from its Page settings in Bricks. With it off,
  a warning: "Site search is switched off, so the search form is left out of the static site." Fix: Switch on Site
  search under Settings, What goes in, or remove the search form.
- **`search_other`** (Other search forms, since 1.4.0). A note, site-wide, while Site search is on and a selector is set
  under **Other search forms**: "The forms matching <selector> get site search on the static site: results as you type
  and the results page. The search script goes on every page, since only a browser can tell which pages hold such a
  form." Fix: after the export, type two letters into such a form on the static copy; if no results show, the selector
  matches no form on that page. Never claim it found the forms: the server cannot see them.
- **`redirects`** (Redirects). A note when every redirect carries over: "<n> redirects go into the export (<sources>): a
  _redirects file for hosts that read one, and a redirect page at each old address for any other host." A
  warning when some cannot: "<n> redirects go into the export (<sources>); <m> need WordPress to answer and are left
  out." Each place names the address, its source and why. Both add, when some redirects cover every address under a
  prefix: "<k> of them cover every address under a prefix and work only on a host that reads _redirects." (a prefix
  redirect has no redirect page). Fix: Turn the listed ones into plain address-to-address redirects, or set them up on
  the static host.
- **`extras`** (Extra pages and files). A warning: "These lines under Extra pages or Extra files add nothing to the
  export, or only part of what they name; each one says why." The causes: a page on another site; a page WordPress
  answers with a 404 or a redirect (asked only when the preflight can reach the site); a file listed under Extra pages
  (it belongs under Extra files); a missing file, a PHP or dot file, an empty folder; a file the export writes itself
  (robots.txt, favicon.ico, the home page, the 404 page); the whole site, wp-content or uploads folder (name a folder
  inside it); a folder closed to visitors (an `.htaccess` that denies access, or a `web.config`), skipped with what is
  under it; the line where 5,000 files was reached. On a WordPress network (1.8.2): a page on another site of the
  network ("export it from that site"), and an extra file outside the site's own uploads folder (on the main site, one
  in the other sites' uploads). Fix: Correct or remove them under Settings, What goes in.
- **`network_folder`** (A site in a folder of a network, 1.8.2). A warning on a site that lives in a folder of a
  WordPress network (`/site2/`): the static copy keeps that folder in every address, so its home page is in the folder,
  not at the root of the static site, and it has no robots.txt or favicon.ico of its own (WordPress serves those at the
  network's root only). Fix: Enter the static site's address without the folder and publish the copy as it is, folder
  included; to have the site at the root of its own address, give it its own domain under Network Admin, Sites, Edit
  (Site Address), then export again.
- **`sitemaps`** (Sitemaps). A note naming who serves the sitemap (an SEO plugin or WordPress): it goes in with the
  static site's address, entries for pages the export does not have taken out. A warning instead when no address of the
  static site is set: its links and robots.txt would point at WordPress. Fix: Set the address of the static site under
  Settings, Address and forms. A note when the site serves no sitemap: "This site serves no sitemap, so the export has
  none." Fix: Switch the sitemap on in WordPress or in your SEO plugin if the static site should have one.
- **`hardlinks`** (One-page updates). A note shown only on a host where PHP cannot link files: "This host cannot link
  files, so each one-page update copies the whole last export; on a large site that can be too slow for one request."
  Fix: Nothing to do for small sites. On a large site, use full exports, or ask the host to allow PHP's link() function.
  On such a host, an update of a last export over 500 MB or 20,000 files is refused with a sentence asking for a full
  export.
- **`zip_builtin`** (ZIP download). A note shown only on a server without PHP's zip extension: "This server has no PHP
  zip extension, so Brickstatic builds the ZIP with its own writer. It works the same, a little slower on a large site,
  and holds at most 65,535 files or 4 GB." Fix: Nothing to do. For a very large site, ask your host to switch the zip
  extension on, or push the export to GitHub. (Since 1.2.2; before it, such a server built no ZIP at all.)
- **`search_engines`** (Search engines). A warning when WordPress is set to discourage search engines: "WordPress is set
  to discourage search engines, so every exported page asks them not to index it, and the export has no sitemap." (the
  last part only when no sitemap is served). Fix: If the static site should be found, untick "Discourage search engines
  from indexing this site" under Settings, Reading before you export.
- **`woo_buying`** (Buying on the static site). "The static copy cannot sell: products, the shop and categories keep
  their prices and descriptions, but add-to-cart buttons and forms, quantity fields, the mini cart and the sort menu are
  removed, with the scripts that call the cart." Fix: Keep the shop on WordPress, or leave the shop out of the export
  with patterns (the row lists them, such as `/shop/`, `/product/`).
- **`woo`** (WooCommerce cart, checkout and account elements). These elements need a shopper's cart or account; on an
  exported page they show an empty or broken state. Fix: Keep them on the cart, checkout and account pages, which the
  export leaves out, or exclude the pages they are on.
- **`login`** (Login and account forms). Login, registration and account forms cannot work on a static site. Fix:
  Remove them from exported pages, or exclude those pages. Read from element names only; Bricks' Form with a sign-in or
  account action has the `form_action_*` rows (1.10.0).
- **`form_action_login`** (Forms that sign in). Since 1.10.0, a Bricks Form with the Login action. "WordPress signs the
  visitor in, but a browser keeps no WordPress sign-in for a page on another address, so the visitor stays signed out;
  the form still shows its success message." Fix: Link to the login page on WordPress instead, or exclude the page.
- **`form_action_unlock`** (Forms that unlock a protected page). Since 1.10.0, the Unlock password protection action.
  "The protected content is not in the export, and the browser keeps no WordPress cookie for a page on another address,
  so nothing unlocks." Fix: Remove the password protection from the content you export, or exclude the page.
- **`form_action_create_post`** (Forms that create a post, for signed-in visitors). Since 1.10.0, Create post with
  Bricks' capability check on (the default). "Bricks shows this form only to a signed-in visitor allowed to write posts;
  the export is made as a visitor, so the static page has no form." Fix: Keep this form on WordPress, or turn off the
  capability check if anyone may send it.
- **`form_action_update_post`** (Forms that edit a post, for signed-in visitors). Since 1.10.0, Update post with the
  capability check on: the static page has no form, as above. Fix: Keep this form on WordPress.
- **`bricks_events_dates_capped`** (Bricks Events: events with very many dates). Since 1.10.0. "These events have more
  than 500 dates from the last month on; the later ones get no page, and their links open the event's first date." Fix:
  Shorten how far ahead the event repeats in Bricks Events.
- **`popups_ajax_loop`** (AJAX popups inside loops). An AJAX popup opened from inside a loop is inlined once per item,
  which multiplies the page weight. Fix: Set the popup template to render without AJAX, or move the trigger out of the
  loop.
- **`loops_in_components`** (Paginated loops in components). A loop inside a component or global element is not
  expanded; only the page it sits on is exported, not its pagination pages. Fix: Move the paginated loop into the page
  itself, or give the component a loop without pagination.
- **`third_party_calls`** (Calls to admin-ajax or the REST API). Since 1.10.0: "These elements reference admin-ajax or
  the REST API. REST addresses stay on WordPress (<address>), so a public route answers the static site while WordPress
  is online; a call that needs a nonce or a signed-in visitor fails, and admin-ajax answers the static site only for the
  forms and features Brickstatic connects." (Before 1.10.0: those calls fail.) Fix: After the export, try each one on
  the static site. Replace a call that fails with a service that works from static pages, or remove the element from
  exported pages.
- **`forms_endpoint_missing`** (Endpoint route without an address). These forms are set to send to another service but
  have no endpoint URL, so on the static site they have nowhere to send. Fix: Open the form in Bricks and paste the
  service's endpoint URL in the Brickstatic group, or set its destination to This WordPress site.
- **`forms_json_file`** (JSON with a file field). "These forms send to a service as JSON but have a file field. JSON
  cannot carry files, so the static page sends them as form fields (multipart) with the files instead; a service that
  reads JSON only may refuse those submissions." Fix: Choose Form fields as the encoding in the form's Brickstatic
  group, or remove the file field, then send one test submission with a file from the static site.
- **`forms_no_origin`** (No static origin for forms). "<n> forms post to this WordPress site, but no static origin is
  set, so browsers on the static site cannot read the answers and the forms show an error." Fix: Enter the static
  site's origin under Settings, Address and forms (the base URL or a static origin), or set the forms to send to a service.
- **`forms_token`** (Forms with token spam protection). Since 1.7.0, a connected form plugin with its token spam protection
  on. "The form plugin's token spam protection asks WordPress for a token with a code that expires within a day, so these
  forms are refused on the static site." Fix: Switch the token protection off in the form plugin's settings; a captcha or
  its honeypot still works.
- **`forms_advanced_cart`** (WooCommerce cart in a form). "These forms add a product to the WooCommerce cart. On the
  static site the button cannot: the cart lives in a cookie on this WordPress site, which a static page does not send."
  Fix: Switch off the WooCommerce cart in the Total element, or link to the product page on your shop instead, or
  exclude these pages.
- **`forms_advanced_login`** (Form actions for logged-in visitors). "These forms run actions that need a logged-in
  visitor (updating the user or a post, deleting a post, a webhook for logged-in visitors only). A static page sends
  this WordPress site no login, so those actions are skipped or refused." Each place names the actions. Fix: Keep these
  forms on pages people use while logged in to WordPress, and exclude those pages from the export.
- **`forms_advanced_pay_address`** (Payment addresses on WordPress). "After paying, or when they cancel, these forms
  send visitors to an address on this WordPress site instead of the static site. A path such as /thanks/ counts as this
  WordPress site." Each place names the address (Success, Cancel). Fix: In the form's Pay with Stripe group, enter the
  Success and Cancel addresses in full, on the static site (https://...), or leave them empty to come back to the page.
- **`forms_unhandled`** (Forms Brickstatic does not handle). "These elements and pages show a form that Brickstatic does
  not connect. Unless the form sends to a service of its own, sending it from the static site fails or does nothing."
  Any element other than Bricks' Form and a BFB Advanced Form whose name has a word ending in "form" or "forms" (since
  1.7.0, a connected plugin's shortcode and block are forms to this WordPress site instead), a
  shortcode element with such a tag, and (since 1.2.5) such a shortcode or block in the ordinary content of a page or
  post that shows its content (no Bricks layout, or one set to render with WordPress); a vendor embed named that way
  works if it sends to its own service. Measured with a form plugin's own form: the entry reaches WordPress, but the
  visitor sees no confirmation. Since 1.6.1 a form that posts to the site's own REST address with no login gets its
  answer on the static page (measured with WS Form Lite; `brst-forms-routes`); the row still lists it. Fix: Rebuild it
  with Bricks' Form element or BFB Advanced Forms, which Brickstatic connects, or exclude these pages. A form that sends
  to its own service needs nothing.
- **`forms_reachability`** as a warning (WordPress reachability): "admin-ajax.php at <address> answered <status>
  instead of 400, so forms and filters asking this WordPress site may fail." Fix: Make /wp-admin/admin-ajax.php publicly
  reachable at the WordPress address for forms (no password, access rule, redirect or IP allowlist on it), or correct
  that address under Settings, Address and forms.

## Notes

- **`woo_pages`** (WooCommerce cart, checkout and account). "These pages answer each shopper from WordPress, so the
  export leaves them and every address under them out, and leaves menu items that lead to them out of the exported
  pages." Each place names the page and its endpoints. Fix: Nothing to do. Link to the shop on the WordPress site if
  shoppers still need these pages.
- **`languages`** (Languages). One place per language with its address. Polylang (and plugins like it): "Each
  translation is exported at its own language address, with its own archives and pagination; the language switcher
  links stay inside the export." Fix: Nothing to do. TranslatePress: "Every page is exported once per language, under
  that language's folder, with the translations TranslatePress has stored; a string without a translation stays in the
  default language." (With automatic translation on, it adds that TranslatePress may send untranslated strings to its
  translation service while the export renders each page.) Fix: Translate what should be translated in TranslatePress
  before exporting.
- **`comments`** (Comments). The comments area (form and the closed-comments line) is removed; existing comments are
  not exported. Fix: Nothing to do. Keep WordPress online if readers must still comment.
- **`password_posts`** (Password-protected posts). Password-protected posts are left out of the export. Fix: Remove
  the password to export a post, or leave it out.
- **`reveal_over_cap`** (Load more and infinite scroll past the cap). A loop with load more or infinite scroll
  pre-renders up to 100 items; past that, a See all link leads to separately exported pages. Fix: Nothing to do,
  unless you prefer plain pagination for a loop this large.
- **`popups_ajax`** (AJAX popups). AJAX popups are rendered into the page at export time, so they open without a
  request. Fix: Nothing to do. Since 1.10.0 it leaves out Bricks Events' event popups (`bricks_events_popup`); on 1.9.2
  and before it listed them, wrongly: they were neither in the page nor opened.
- **`form_action_registration`** (Forms that create an account). Since 1.10.0. "The account is created on WordPress
  while it is online, but the visitor is not signed in afterwards, even with automatic login on." Fix: Say in the
  success message that the visitor can now log in on WordPress.
- **`form_action_lost_password`** (Lost password forms). Since 1.10.0. "The email is sent from WordPress while it is
  online. Its link opens your reset password page on the static site when one is set in Bricks' settings, else
  WordPress' own reset screen." Fix: Nothing to do.
- **`form_action_reset_password`** (Reset password forms). Since 1.10.0. "The form reads the reset key from the address
  of the emailed link and sends it to WordPress, which must be online." (On 1.9.2 and before it said "Invalid password
  reset key": the export has no key.) Fix: Nothing to do.
- **`form_action_update_post_open`** (Forms that edit a post). Since 1.10.0, Update post with the capability check off.
  "The post is updated on WordPress while it is online, but the form's fields show the values of the last export."
  Fix: Export again after the post changes, or turn on automatic updates.
- **`bricks_events_calendar`** (Bricks Events calendars). Since 1.10.0. "The calendar shows as exported. Its arrows,
  views, search, filters, date picker and mini calendar ask WordPress at <address>, so it has to stay online and
  reachable for them to work on the static site." Fix: After the export, try it on the static site. (On 1.9.2 those
  calls went to the static host and showed "Events could not be loaded. Try again.")
- **`bricks_events_near`** (Bricks Events: near me). Since 1.10.0. "Near me sends the visitor's location to WordPress for
  the events around it, so WordPress has to stay online and reachable." Fix: After the export, try it on the static site.
- **`bricks_events_map`** (Bricks Events: calendar map). Since 1.10.0. "The map's files are in the export; its map tiles
  and places come from WordPress, so it has to stay online and reachable." Fix: After the export, try it on the static
  site.
- **`bricks_events_feeds`** (Bricks Events: subscribe and add to calendar). Since 1.10.0. "The feed, webcal and .ics
  links point at WordPress, which writes them when asked, so it has to stay online for them to work. A single date's
  Google and Outlook links carry the date itself and work without it." Fix: After the export, try it on the static site.
- **`bricks_events_popup`** (Bricks Events: event popups). Since 1.10.0. "The popup loads the date that was clicked from
  WordPress, so it has to stay online and reachable; without it, the click opens the date's page." Fix: After the
  export, try it on the static site.
- **`bricks_events_register`** (Bricks Events: registration forms). Since 1.10.0. "Registrations go to WordPress, which
  sends every Bricks Events email. A page shows a date's places as of the last export: a date that fills shows its
  fully booked message after the next update, which automatic updates make on their own." Fix: Turn on automatic
  updates under Settings, or export again after a date fills.
- **`bricks_events_dates`** (Bricks Events: a page for each date). Since 1.10.0. "Each date of a repeating event gets a
  page of its own under the event's address, so its link, popup and registration form are that date's: <n> dates of
  <m> events." Fix: Nothing to do. (On 1.9.2 and before every date link showed the first date, and a registration
  from it booked the first date.)
- **`loops_in_templates`** (Paginated loops in templates). A paginated loop in a template is exported once per post
  the template applies to, with every one of its pages. Fix: Nothing to do. A larger page size keeps the export
  smaller.
- **`relative_dates`** (Relative dates). A relative date (3 days ago) is rendered once at export time and then stands
  still. Fix: Use an absolute date format where the age of a post matters.
- **`remote_fonts`** (Google Fonts). Google Fonts are copied into the export, so the static site never calls Google.
  Fix: Nothing to do. Switch Google Fonts local off in the export options to keep the Google links instead.
- **`avatars`** (Avatars). Avatars load from Gravatar on the static site too. Fix: Nothing to do, or switch the avatar
  off in the element.
- **`code_elements`** (Code elements that run PHP). Code elements run their PHP once at export time; the output is
  frozen in the page. Fix: Nothing to do, unless the code expects to run on every visit.
- **`pagination_ajax`** (AJAX pagination). AJAX pagination becomes plain links to pre-rendered pages. Fix: Nothing to
  do.
- **`pagination_main_on_page`** (Main query pagination on a page). A pagination element on a page points at the main
  query, which a page does not paginate; it exports as it renders. Fix: Give the pagination element the loop it
  belongs to.
- **`forms`** (Forms). "<n> forms found. To this WordPress site: <a>. To a service: <b>." Each place names the form's
  route ("to this WordPress site", "to a service, <host>", "to a service, no address"). BFB Advanced Forms are counted
  here too, always to this WordPress site (the row's `advanced` value is how many; one in quiet mode, a calculator that
  is never sent, is not a form). Fix: Each form's destination is chosen in the builder, in the form's Brickstatic group.
  Forms to this WordPress site need the static site's origin under Settings, Address and forms; forms to a service need its endpoint
  URL. See `brst-forms-routes`.
- **`forms_advanced_pay`** (Payments). "After paying, visitors come back to the page on the static site. The line BFB
  shows there while the payment is being confirmed does not appear on a static page." For a BFB Advanced Form with Pay
  with Stripe and no Success address. Fix: To thank them, enter a Success address on the static site (a thank-you page)
  in the form's Pay with Stripe group.
- **`forms_reachability`** as a note: admin-ajax.php answered 400 or 200 from this server, as it should (visitors'
  browsers must reach the same address: no password, access rule or IP allowlist on it); or it could not be checked
  from the server, which on a host that runs one PHP worker does not mean visitors cannot reach it; or, during an
  export run, "Not checked during an export run."
- **`forms_captcha`** (Captcha hostname). For forms to this WordPress site: captcha keys are tied to host names, so
  the static site's host name must be on the key's domain list, or the captcha fails on the static site. For forms to
  a service: only a service that holds the captcha secret can verify the token; keep the widget only when it does.
  Fix: Add the static host name in the captcha provider's dashboard for the site key set under Bricks > Settings > API
  keys.
- **`destination`** (Destination). No destination base URL is set, so sitemaps and canonical links keep this site's
  address. Fix: Enter the static site's address under Settings, Address and forms.

- **`filters_connected`** (JetSmartFilters, since 1.8.0). A note: these filters ask WordPress on every change, so it has to stay
  online and reachable. Fix: nothing; after the export, try each filter on the static site.
- **`listing_asking`** (JetEngine elements that ask WordPress, since 1.8.0). A note: a Listing Grid's load more, a calendar's month
  arrows and a map's popups ask WordPress, so it has to stay online and reachable. Fix: nothing; after the export, try each one on
  the static site.
- **`listing_lazy`** (Lazy Listing Grids, since 1.8.0). A note: the grids are rendered into the page at export. Fix: nothing.

## Reading a report

- Zero blockers means the export can start, not that the static copy behaves like the live site. Walk the owner
  through each warning and let them decide; most have two honest fixes (change the page, or accept the difference).
- A finding names where it was found. Open that page or template in Bricks to fix it; a fix in a template or a header
  changes every page that uses it.
- After a fix, run the preflight again and compare the counts.

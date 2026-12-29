# Google Search Console by AdPlug

These tools read and change the person's Google Search Console properties through AdPlug.

## Start here

Call `adplug_get_status` once per conversation. If Google Search Console isn't connected, show the person the steps it returns and stop there. Call it again only after they say they've connected it.

Then call `google_search_console_list_sites` to find the property. If more than one fits and the person didn't say which, ask.

## Which tool to use

- Lost clicks, near-miss rankings and AI Overviews: `google_search_console_insights`, with `analysis`.
- Custom reports: `google_search_console_performance`.
- Why a page isn't indexed: `google_search_console_inspect_url`.
- Sitemaps: `google_search_console_sitemaps`.

## Before any change

1. Preview it with `google_search_console_preview_mutation`.
2. Show the person the preview and wait for a clear yes.
3. Run `google_search_console_execute_mutation` with the preview's `preview_id`.

Changes cover sitemaps and properties only. For anything else, such as **Request indexing**, send the person to Search Console.

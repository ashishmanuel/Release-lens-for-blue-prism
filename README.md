# BP Release Lens

A free, single-page tool for looking inside Blue Prism releases, session logs and work-queue reports. Open it in a browser, drop a file on it, and see what depends on what, where a process is slow, which exceptions it can throw and how a queue is performing.

> **Unofficial community tool.** Not affiliated with, endorsed by or supported by SS&C Blue Prism. "Blue Prism" is a trademark of its owner and is used here only to say what the tool works with.

## Privacy

Everything runs inside your browser tab. Your files are never uploaded, the page makes no network calls, loads no outside scripts or fonts, and stores nothing between visits. You can also download `index.html` and open it offline.

## Try it

- **Online:** open the GitHub Pages link for this repository.
- **Offline:** download `index.html` and open it in Chrome, Edge or Firefox.
- **No files handy?** Every tab has a "try a made-up demo" link that loads the invented samples in [`samples/`](samples/).

## What each tab does

| Tab | Give it | What you get |
|---|---|---|
| **Dependency Lens** | A `.bprelease` file | A map of which processes call which objects, sub-processes, work queues and environment variables. Click any item to see what it uses, what uses it, and everything downstream that could break if it changes. Export the links as CSV, the model as JSON, or the graph as an SVG picture. |
| **Log Analyzer** | A session log exported as CSV or tab-separated text | How long every Object · Action took (from the gap between timestamps), ranked by total time, with errors listed and slow steps flagged against a threshold you set. Views by step sequence, stage and page. |
| **Process Exceptions** | The release you loaded in Dependency Lens | Every Exception stage in each process and object: page, stage, exception type and reason, in one table you can filter and export. |
| **Queue Report** | A work-queue report as CSV or tab-separated text | A dashboard of volume, completions, exceptions and their reasons, retries, work time, SLA breaches, bot comparison and a day-by-hour heatmap. Overview mode for managers, Analyze mode for controllers. |
| **Call Tree / Flow** | The release you loaded in Dependency Lens | For processes built in the status-driven style (the work-queue Status value names the page to run next), the chain of statuses and the conditions that move an item from one to the next. |

## File formats it accepts

- **Releases:** standard `.bprelease` XML exports.
- **Logs and queue reports:** comma, semicolon, tab or pipe separated, with or without a byte-order mark. Columns are found by name, in any order. Dates can be day/month/year, month/day/year or year-month-day; the tool guesses the order and lets you change it.
- **Session log columns it needs:** a timestamp (`Resource Start`, `Start Time` or `Date Time`) and a stage name (`Stage Name` or `Stage`). Object, Action, Result, Page and Process are used when present.
- **Queue report columns it needs:** `Status` or a loaded/created date. Key, Attempt, Completed, Exception, Exception Reason, Worktime, Resource and Tags are used when present.

If a column is missing, the tool says which one and lists the columns it found.

## Limits

- Releases up to 250 MB, logs and queue reports up to 300 MB. Very large files depend on your browser's memory.
- The Call Tree only understands the status-driven pattern. Other designs show partial results with notes.
- Inferred links (for example a queue name built from an expression) are marked as inferred and can be hidden.

## Feedback

Found a release, log or report shape it doesn't handle? Please open an issue and describe the pattern. Don't attach real releases, logs or reports: they can contain business data.

## Licence

MIT. See [LICENSE](LICENSE). Built by Ashish Manuel.

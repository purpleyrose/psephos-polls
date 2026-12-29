# Psephos poll feed

Opinion polls for the Psephos election models, updated daily by a GitHub
Action. Everything here comes from public pages:

- **Polls:** the opinion polling tables on Wikipedia (text available under
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)).
- **Regional numbers:** [338Canada](https://338canada.com)'s public poll
  pages, where a poll's own release has them. Polls whose regional numbers
  are for subscribers (Nanos) have province- or country-wide numbers only.
- **Election results:** each Canadian province's official results, as polls
  by "General Election". The averages start from the latest one.

## Files

| File | What |
|---|---|
| `manifest.json` | Each file's SHA-256 hash, poll count and when it last changed; the app downloads only files whose hash changed. `format` is the feed's version. |
| `polls/<model>.json` | One model's polls, oldest first: `Company`, `respondents`, `end_date`, `margin_of_error`, `regions` (region → party → share) and `regional_source` when 338Canada gave the regions. |
| `byelections/canada.json` | Federal by-elections: ridings, dates, candidates and results. |

Nothing entered by hand is ever published here: the feed is rebuilt only
from its own previous files, the public pages and the official results.

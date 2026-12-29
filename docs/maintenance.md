# Maintenance

## What runs by itself

| When | What | Where the result goes |
| --- | --- | --- |
| Every Monday | **Check links** tests every link in `content/` and the README files | One issue labelled `links`, updated each week and closed when everything passes |
| First of each month | **Look for new AI models** lists recent releases | One issue labelled `new-models` |
| Every pull request | The build checks IDs, threads, relations and routes | A red cross on the pull request, with the file named |

## When a links issue opens

1. **404 or "not found":** open the link first, because some publishers show robots a 404. If the page really is gone, find the publisher's page or DOI first, then a free copy.
2. **401, 403, 429 or 503:** usually a site refusing robots. Open the link in a browser. If it works, leave it.
3. **Timeout or connection refused:** run the check again from the Actions tab before changing anything.

Prefer the publisher's page or DOI, with a free copy beside it. Add a line to `content/changelog.yaml` for any link replaced.

## Look at by hand, twice a year

DOIs are checked against the doi.org registry, so a pass means that the DOI exists, not that the page opens or is the right work. The check also skips these sites, which refuse it:

- https://eprints.soton.ac.uk/253379/ (1.06, 1.13), https://eprints.soton.ac.uk/250382/ (2.13), https://eprints.soton.ac.uk/260424/ (2.04)
- https://web-archive.southampton.ac.uk/cogprints.org/1622/1/harnad00.searle.html (2.01, 2.06)
- https://web-archive.southampton.ac.uk/cogprints.org/356/1/lucas.html (3.01)
- https://link.springer.com/978-1-4020-1094-1 (3.03)

Also twice a year:

- **Rows that date quickly:** cluster 7, cluster 11, 9.15 and 10.16. Look for newer studies, and for preprints that have since been published.
- **`todo` fields** in the rows: open questions about sources.
- **AI on AI:** whether a model that readers use has had a major new version.

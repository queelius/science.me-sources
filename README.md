# science.me-sources

This collector saves successive versions of two public CDC datasets.
The original [science.me experiment](https://github.com/queelius/science.me)
is archived. The collector runs independently so researchers can
reconstruct which numbers were available when they made a prediction.

## What is captured

| Source | Dataset | Released |
|---|---|---|
| `nhsn-hrd` | [CDC NHSN Weekly Hospital Respiratory Data by jurisdiction](https://data.cdc.gov/Public-Health-Surveillance/Weekly-Hospital-Respiratory-Data-HRD-Metrics-by-Ju/ua7e-t2fy) | Fridays |
| `nhsn-hrd-preliminary` | [The same metrics, preliminary](https://data.cdc.gov/Public-Health-Surveillance/Weekly-Hospital-Respiratory-Data-HRD-Metrics-by-Ju/mpgq-jmmr) | Wednesdays |

Both tables record the week, jurisdiction, admissions for influenza,
COVID-19 and RSV, and the number of hospitals reporting each measure.
[Source definitions](sources.json) list the columns. Capture started on
2026-10-29. [Delphi Epidata](https://cmu-delphi.github.io/delphi-epidata/api/v5-signals/nhsn.html)
archives earlier versions.

## How it works

[GitHub Actions](.github/workflows/capture.yml) schedules `capture.py`
hourly. For each source it reads the metadata, rows, published row
count and metadata again. Any of these checks can rule out a capture.

- The publisher's row update time changed during retrieval.
- The server marked a response out of date.
- The rows and count came from different versions.
- The CSV was malformed or its columns differed from the source definition.
- The row count differed from the published count or reached the query limit.

If the CSV bytes match the last capture, the collector saves nothing.
Otherwise it compresses the original CSV and metadata under
`captures/<source>/` and appends one line to `captures/<source>/log.jsonl`.
The entry records the request URLs, row count, response headers and
SHA-256 hashes of the saved responses. It distinguishes three times.

| Field | Meaning |
|---|---|
| `retrieved_at` | When the capture run started |
| `rows_updated_at` | When the publisher says the rows changed |
| `data_last_modified` | The modification time the server reported for the version it served |

If the push fails, the workflow requests 90 days of retention for
the capture artifact.

## Using a capture to evaluate a prediction

Record the source ID, log entry and CSV hash. Keep the code that
transforms the rows with the experiment that uses them.

For a prospective test, establish that the prediction was fixed
before the answer first became available. A preliminary release
may already contain it. A later retrieval or Git commit alone
cannot establish that order. The log records the versions the
collector observed. It can miss revisions between runs.

To check for changes to the collection procedure since `e743af6`,
run `git diff e743af6..HEAD -- capture.py sources.json .github/workflows/capture.yml`.

## Running it

```
uv sync
uv run pytest
python -I capture.py          # captures into captures/
```

It has no dependencies beyond the Python standard library.

## License

The code is MIT. The NHSN data is a work of the U.S. government and in the public domain.

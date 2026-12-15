# Daniel sync — weekly prep assets

Supporting files for the cloud routine **"Monday prep — Daniel sync"**
(`trig_01B4fUrWUecWNfZHLc34DQ2h`), which runs Mondays at 11:00 UTC.

The routine runs in a cloud sandbox with **no access to Lance's local disk**, and
the Microsoft 365 connector returns extracted *text* rather than raw `.docx` /
`.xlsx` bytes. The templates therefore cannot be fetched from OneDrive at run
time — they have to live here, in the repo the routine checks out.

## Layout

```
daniel-sync/
  templates/
    agenda-template.docx        <- copy of "August 26 Agenda.docx"
    live-deals-template.xlsx    <- copy of "Live Deals Aug 19.xlsx"
  scripts/
    build_agenda_docx.py
    build_live_deals_xlsx.py
```

## Template fallback

If `templates/live-deals-template.xlsx` is ever missing, `build_live_deals_xlsx.py`
falls back to a fresh workbook from the style spec recorded in the script and
prints `[FRESH-WORKBOOK FALLBACK]` plus a stderr warning, so the run reports it.

## Usage

```bash
pip install openpyxl

python3 scripts/build_agenda_docx.py items.json "September 15 Agenda.docx"
python3 scripts/build_live_deals_xlsx.py deals.json "Live Deals Sep 15.xlsx" 2026-09-15
```

`items.json` — `[[level, text], ...]`, level `0` top-level, `1` sub-item.

`deals.json` — list of
`{dealname, stage, location, revenue, ebitda, valuation, multiple, description, deal_source}`.
Any number may be `null` or a HubSpot numeric string. `valuation` and `multiple`
come from the HubSpot deal fields `valuation_proposed_usd` and `multiple_num`;
when HubSpot is blank the cell stays blank. They must never be computed or inferred.

## Guarantees

`build_agenda_docx.py` copies the template package and replaces only the body
paragraphs. Verified: output namelist identical to the template, every
non-`document.xml` entry byte-identical, `sectPr` preserved, paragraph text and
`ilvl` reproduced exactly when fed the template's own content. If the
`w14:paraId="45034E33"` tail anchor is ever absent it aborts rather than emit a
mis-styled file — if that happens the template changed, and the script needs
updating, not the document.

`build_live_deals_xlsx.py` loads the template workbook itself, captures row 2's
per-column font / fill / number-format / alignment / border, clears the old data
rows and reapplies those styles cell by cell. Row heights follow the template
rule `ceil(len(description)/88) * 14.4`, floor `28.8`. Deals sort by stage
(Initial Meeting → NDA Sent → NDA Signed → Management Meeting → IOI → Due
Diligence → LOI), then alphabetically within a stage so week-to-week ordering is
stable.

## Handling note

Deal descriptions come verbatim from HubSpot and regularly contain internal
`KILL` diligence notes and price anchors. The generated spreadsheet is an
internal document — it must not be sent to a broker or seller as-is.

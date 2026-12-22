# Rent Roll Regression Kit

**Can your rent roll parser tell missing rent from zero rent?**

[Download the free RR04 test case](https://github.com/dereviankoandrey/luminary-product-hub/raw/refs/heads/main/rent-roll-regression/RentRoll-Sample.zip) · [See the reference output](RR04.json)

This synthetic rent roll has 17 records across two pages. The three PDFs in the ZIP show the same records in two native PDF layouts and one image-only copy. All three should produce the same normalized JSON.

| Unit | Contract rent | Adjustment | Expected lease_cents |
| --- | ---: | ---: | --- |
| 101 | Blank | $0.00 | `null` |
| 103 | $0.00 | $0.00 | `0` |

On line 1, the first dollar amount in the extracted text may belong to the adjustment column. Treating that amount as rent turns missing data into an explicit zero. Run the case before and after a model or OCR update to catch this error.

## Try it locally

1. Unzip the sample and open a terminal in the folder that contains `demo.py`.
2. Run `python demo.py` with Python 3.9 or newer. The demonstration uses mock predictions, then deliberately replaces a blank rent with zero. The scorer should catch the change on line 1.
3. Run your own extractor on the three files in `inputs/`. Keep the answer key separate. Map your output to the documented schema and save it as `predictions/RR04-A.json`, `predictions/RR04-B.json` and `predictions/RR04-C.json`.
4. Run `python score.py predictions --json` to see every mismatch. The scorer runs offline with the Python standard library.

The kit supplies test data and a scorer. Bring your own parser. A passing result covers this example only.

## More test cases

The full kit covers 24 scenarios, including duplicate unit numbers across buildings, credits, repeated lease lines and penny differences. It contains 72 PDFs representing 548 source rows. Planned price is $199 for one team's internal use. Checkout is pending.

[Register interest in the full kit](https://github.com/dereviankoandrey/luminary-product-hub/issues/new?title=Rent%20Roll%20Kit%20%E2%80%94%20full%20kit%20interest&body=I%20am%20interested%20in%20the%20full%20kit.%20No%20contact%20details%20or%20documents%20needed.) by opening a public GitHub issue. GitHub displays your username. Please keep client files and contact details private. No purchase is required.

Sample ZIP SHA-256 `30c71860146a34696bdda31efc433c83fad051e79dbd93ef5badbe0af77b7349`

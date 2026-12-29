# PyFeed Lab · Independent Python backend developer

I fix Python jobs that miss records, connect REST APIs and investigate payment mismatches. I work from a failing example through a tested patch and a written handoff.

[Portfolio](https://pandevweb3.github.io/market-data-lab/) · [One-page CV](https://pandevweb3.github.io/market-data-lab/PyFeed-Lab-Resume.pdf) · [Services and estimates](https://pandevweb3.github.io/market-data-lab/#services) · [Contact on CryptoJobsList](https://cryptojobslist.com/@pyfeedlab)

## Try a live check

[![Two APIs, ten Bitcoin heights and one check before publishing.](https://pandevweb3.github.io/market-data-lab/watch.png)](https://pandevweb3.github.io/market-data-lab/watch.html)

[Open the monitor](https://pandevweb3.github.io/market-data-lab/watch.html) · [Hourly Python runs](https://github.com/PanDevWeb3/market-data-lab/actions/workflows/bitcoin.yml) · [Read the implementation](https://github.com/PanDevWeb3/market-data-lab/blob/main/watch.py)

I compare the ten most recent block summaries from Blockstream and mempool.space. If one provider drops out or the data disagrees, the monitor shows what needs review and lets you export the evidence.

## How I approach backend problems

| Problem | Decision | Evidence |
| --- | --- | --- |
| An interrupted import skips records | Resume by block height after observing a timestamp reversal. | [Checkpointing and SQL](https://github.com/PanDevWeb3/python-backend-casebook) |
| An export has 60 rows but a wrong total | Compare distinct heights and aggregate counts. A simulated duplicate lowered the total by 722. | [Historical block data and fault replay](https://pandevweb3.github.io/market-data-lab/bitcoin.html) |
| A token payment looks settled after rounding | Keep amounts in integer units. Preserve a 0.000001-token excess. | [Invoice simulation](https://pandevweb3.github.io/market-data-lab/payments.html) |
| A webhook times out after sending | Hold the ambiguous result for review before retrying. | [Delivery simulation](https://pandevweb3.github.io/market-data-lab/webhooks.html) |

The [monitor and four case studies](https://github.com/PanDevWeb3/market-data-lab) include 60 automated Python tests. My [other independent projects](https://pandevweb3.github.io/market-data-lab/#pipeline) cover market feeds, scheduled SQLite jobs and Telegram reports.

## Work with me

Remote, part-time from Japan (JST) · **USD 30/hour**. Written communication in Chinese, English and Japanese. Calls in Chinese only.

Send a redacted input, the expected result and what went wrong. I will confirm the scope and estimate in writing. Please leave out secrets and personal data.

[Remote3](https://www.remote3.co/p/pyfeedlab) · [Superteam](https://superteam.fun/earn/t/pyfeedlab) · [Sample support handoff](https://github.com/PanDevWeb3/market-data-lab/blob/main/SUPPORT.md)

# Data

## Required File

```
data/deribit_book_snapshot_25_2020-04-01_BTC-PERPETUAL.csv.gz
```

A ~500MB gzipped CSV containing 5.2M order book snapshots from Deribit BTC-PERPETUAL on 1 April 2020. pandas `read_csv` handles `.gz` files natively — no manual decompression needed.

## How to Download

**Option 1 — Tardis.dev (recommended, free tier available)**
1. Sign up at https://tardis.dev
2. Navigate to: Data Feeds → Deribit → book_snapshot_25 → 2020-04-01 → BTC-PERPETUAL
3. Download and place in this `data/` directory

**Option 2 — Tardis Machine API**
```bash
pip install tardis-dev
tardis-machine --exchange deribit \
               --data-type book_snapshot_25 \
               --from 2020-04-01 \
               --to 2020-04-02 \
               --symbols BTC-PERPETUAL
```

## Column Format

The notebook expects Tardis snapshot format:
```
timestamp, local_timestamp, bids[0].price, bids[0].amount, bids[1].price, bids[1].amount, ..., asks[0].price, asks[0].amount, ...
```

25 levels of bid/ask depth. `bids[0]` = best bid, `asks[0]` = best ask.

## Porting to Other Venues

The signal methodology is venue-agnostic. To use Binance BTCUSDT data:
- Column mapping: rename Binance L2 columns to match Tardis format
- The signal math (QI, DWI, MPD, OFI) is identical
- Binance free REST API only provides 5 depth levels — use WebSocket for full depth

# XAUUSD Live

Chart emas (XAUUSD) satu file HTML, dirancang portrait untuk layar
HP ala aplikasi trading: candle full-screen, pan/zoom bebas,
timeframe M1–D1, indikator EMA20, serta penanda struktur pasar
SMC/ICT (BOS/CHoCH, order block, fair value gap, likuiditas,
support/resistance RBS/SBR) dan zona setup yang otomatis hilang
saat invalid lalu mencari zona baru.

Feed harga memakai PAXG/USDT publik Binance (token berbacking emas
fisik, diperdagangkan 24/7, tanpa API key) ditambah offset kalibrasi
transparan terhadap spot XAU/USD, karena PAXG bukan spot persis dan
basisnya bisa bergeser. Angka di chart adalah perkiraan dekat
ekuivalen spot, bukan pengganti harga broker untuk eksekusi.

## Cara pakai

Buka `index.html` di browser, atau sajikan sebagai file statis:

```bash
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

Tidak ada build step dan tidak ada dependensi yang perlu dipasang.

## Catatan

Alat bantu visualisasi dan belajar struktur pasar. Bukan sinyal
trading dan bukan nasihat keuangan; keputusan transaksi sepenuhnya
tanggung jawab pengguna.

## Lisensi

MIT — lihat [LICENSE](LICENSE).

---

## English summary

A single-file HTML gold (XAUUSD) chart built portrait-first for
phones: full-screen candles, free pan/zoom, M1–D1 timeframes, EMA20,
and SMC/ICT market-structure overlays (BOS/CHoCH, order blocks, fair
value gaps, liquidity, RBS/SBR levels) with self-invalidating setup
zones. Prices come from Binance's public PAXG/USDT feed (physically
backed gold token, 24/7, no API key) plus a transparent calibration
offset versus spot XAU/USD, so values are a close spot equivalent,
not a broker execution price. Just open `index.html` in a browser.
Visualization/learning tool only, not a trading signal. MIT licensed.

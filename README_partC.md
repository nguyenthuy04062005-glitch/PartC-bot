# Part C - Cross-Exchange Arbitrage Paper Bot

## Cài đặt

```bash
pip install requests
```

## Chạy

```bash
py partC_arbitrage_paper_bot.py
```

## Bot làm gì?
- Lấy best bid/ask từ Bitget và MEXC bằng Public API.
- Theo dõi 5 cặp: BTC/USDT, ETH/USDT, SOL/USDT, DOGE/USDT, XRP/USDT.
- Tính spread gross và spread net.
- Không đặt lệnh thật.
- Khi có cơ hội, ghi vào `partC_opportunity_log.csv`.
- Ghi latency vào `partC_latency_log.csv`.
- Ghi snapshot vào `partC_snapshot_log.csv`.

## File cần nộp
- `partC_arbitrage_paper_bot.py`
- `partC_opportunity_log.csv`
- `partC_latency_log.csv`
- `partC_snapshot_log.csv`
- Ảnh CMD bot đang chạy
- Báo cáo nhóm PDF

## Lưu ý test
Nếu chạy lâu không có cơ hội nào, có thể giảm:
```python
SPREAD_NET_THRESHOLD_PCT = 0.05
```
để test log. Khi chạy chính thức nên dùng ngưỡng đã giải trình trong báo cáo.

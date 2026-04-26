# Báo cáo nhóm - Arbitrage System Post-mortem

## 1. Kiến trúc hệ thống
Hệ thống gồm 4 module:
- Market Data Ingestion: lấy best bid/ask từ Bitget và MEXC bằng Public API.
- Real-time Spread Engine: tính spread gross và spread net theo hai chiều.
- Order Logger: không đặt lệnh thật, chỉ ghi cơ hội mô phỏng vào CSV.
- Latency & Profit Analysis: ghi timestamp để tính latency p50/p95/p99 và profit lý thuyết.

## 2. Ngưỡng Spread_net
Nhóm chọn `spread_net > 0.20%`.

Lý do: cần bù phí taker hai sàn, slippage và độ trễ mạng.

## 3. Thống kê từ file log
Điền sau khi chạy bot:
- Tổng số cơ hội:
- Tổng profit lý thuyết:
- Cặp sinh nhiều cơ hội nhất:
- Spread_net lớn nhất:
- Spread_net trung bình:

## 4. Latency profile
Điền từ `partC_latency_log.csv`:
- Latency trung bình:
- p50:
- p95:
- p99:
- Điểm nghẽn:

## 5. Lợi nhuận lý thuyết vs thực tế
Cơ hội có thể biến mất do slippage, phí thật, order rejection, latency, orderbook mỏng và không thể chuyển vốn tức thời giữa hai sàn.

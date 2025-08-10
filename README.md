# Inventory Agent (Paint/Chemicals/Tools) — Skeleton

Mục tiêu: tồn kho miễn phí trên Vercel (frontend) + Supabase (CSDL/Auth), có **AI agent** hiểu lệnh TV để nhập/xuất/chuyển kho, và **báo cáo tháng** (CSV).

## Nhanh tay chạy
1. **Tạo project Supabase** (free), lấy `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE`.
2. `psql` hoặc Supabase SQL editor: chạy file `supabase/schema.sql` + `supabase/rls.sql`.
3. `npm i` → `npm run dev`.
4. Deploy **Vercel**. Thiết lập biến môi trường như `.env.example`.

## Danh mục hàng hóa
- **paint**: sơn nước/dầu/lót/phủ… có `brand`, `color_code`, `size` (L).
- **chemical**: keo, phụ gia, dung môi… có hạn dùng `expiry_date` (tùy).
- **tool**: cọ, con lăn, máy khuấy… có `condition`.

## API chính
- `POST /api/agent` — AI agent parse lệnh tiếng Việt → gọi function.
- `POST /api/transactions` — tạo giao dịch in/out/move/adjust.
- `GET  /api/report?month=7&year=2025&category=paint` — CSV báo cáo.

> Skeleton này tối giản để bạn mở rộng an toàn.
(Generated 2025-08-10T10:33:19.832084 UTC)

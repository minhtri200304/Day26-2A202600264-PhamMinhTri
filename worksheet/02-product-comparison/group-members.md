# Thành viên nhóm Lab 2

## Danh sách thành viên

| # | Mã học viên | Họ tên đầy đủ | Phân công chính |
|---|---|---|---|
| 1 | 2A202600264 | Phạm Minh Trí | Test ChatGPT Search, kiểm tra nguồn, dựng S1-S3 |
| 2 | 2A202600263 | Phạm Minh Quang | Test Perplexity, kiểm tra pricing/user base, dựng S4-S5 |

---

## Nhiệm vụ thử nghiệm chung

So sánh hai sản phẩm AI search khi trả lời một câu hỏi cần cập nhật, có nguồn và có khuyến nghị hành động. Cả hai sản phẩm được test bằng cùng một prompt:

> "Tôi đang làm startup AI tại Việt Nam. Hãy tóm tắt Nghị định 13/2023 về bảo vệ dữ liệu cá nhân: 3 nghĩa vụ quan trọng nhất, rủi ro nếu vi phạm, và 3 việc startup nên làm ngay. Trả lời bằng tiếng Việt, có dẫn nguồn cụ thể."

**Ngành chọn**: A — Tìm kiếm

**Sản phẩm A**: ChatGPT Search — https://chatgpt.com

**Sản phẩm B**: Perplexity — https://www.perplexity.ai

---

## Phân chia screenshot

- Sản phẩm A → 2A202600264 - Phạm Minh Trí phụ trách chụp `product-A-1-entry.png`, `product-A-2-input.png`, `product-A-3-output.png`, `product-A-4-source.png`, `product-A-5-pricing.png`.
- Sản phẩm B → 2A202600263 - Phạm Minh Quang phụ trách chụp `product-B-1-entry.png`, `product-B-2-input.png`, `product-B-3-output.png`, `product-B-4-source.png`, `product-B-5-pricing.png`.

---

## Ghi chú

- Mỗi thành viên copy folder `02-product-comparison/` (đã hoàn thiện) vào repo cá nhân của mình.
- Slide deck `analysis-report.pdf` và `analysis-report-link.md` (nếu có) là sản phẩm chung — 2 thành viên cùng tên trong credits của slide deck.
- File `group-members.md` này phải giống nhau ở cả 2 repo cá nhân (cùng nội dung, cùng 2 mã học viên).

---

## Cấu trúc Analysis Report — S5 mở rộng

Slide deck Analysis Report có 5 mục bắt buộc (S1 → S5). Mục S5 (Product Judgment) được mở rộng thành 8 mục con để bám sát 5 chiều phân tích định lượng (user base, tăng trưởng, doanh thu, moat, data flywheel) đã làm ở Lab 1 Phần B.

- **S5.1 Verdict** — mỗi sản phẩm xếp loại Strong / Promising / Weak / At Risk, kèm lý do 1 câu.
- **S5.2 User base + tăng trưởng** — số liệu công khai (MAU, DAU, paid users, growth rate) cho cả 2 sản phẩm + nguồn.
- **S5.3 Doanh thu / pricing power** — mức giá so với value cung cấp; ARR/MRR nếu công khai; pricing strategy (freemium, premium, enterprise).
- **S5.4 Moat phân tích** — đánh giá 5 loại moat (data / network / switching cost / brand / distribution) cho từng sản phẩm; moat nào mạnh, moat nào dễ bị copy.
- **S5.5 Data flywheel + feedback loop** — hành động người dùng nào feed lại model; loop có compounding không; sản phẩm có thu thập feedback systematically.
- **S5.6 Niche Down + AI Feature Map** — sản phẩm có niche rõ không; map User Value / User Alignment / Business Value cho từng sản phẩm.
- **S5.7 Spark → Loop → System** — mỗi sản phẩm đang ở giai đoạn nào; dự báo 12 tháng tới.
- **S5.8 Liên hệ Lab 1 case** — 2 sản phẩm có rủi ro disruption-style tương tự case Lab 1 không; bài học rút từ Lab 1 áp dụng được gì?

Nhóm bắt buộc xong S5.1, S5.6, S5.7, S5.8 (giữ nguyên yêu cầu cốt lõi như bản gốc). S5.2–S5.5 là phần mở rộng cho yêu cầu phân tích sâu — nhóm khá phải hoàn thành đủ; nhóm Đạt có thể chấp nhận ghi "không có nguồn công khai" cho 1-2 số liệu, miễn có ghi rõ.

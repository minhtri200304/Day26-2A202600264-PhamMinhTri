# 03 — Take notes: quan sát + bài học cá nhân

Đây là phần ghi chú cá nhân sau khi nghe các nhóm khác trình bày Analysis Report ở Lab 2. Tôi tập trung quan sát cách các nhóm chọn sản phẩm, cách họ kiểm chứng output của AI, cách họ dùng bằng chứng và cách họ kết luận về chất lượng sản phẩm.

---

## Thông tin

- **Mã học viên**: 2A202600264
- **Họ tên**: Phạm Minh Trí
- **Ngày**: 2026-05-14
- **Nhóm Lab 2 của tôi**: ChatGPT Search vs Perplexity trong ngành Tìm kiếm

---

## Phần 1 — Nhóm đã quan sát (≥ 2 nhóm khác)

| # | Tên nhóm / mã 2 học viên | Ngành | 2 sản phẩm họ test |
|---|---|---|---|
| 1 | Nhóm Tạo ảnh AI / 2A202600251 + 2A202600252 | Tạo ảnh | Midjourney vs Adobe Firefly |
| 2 | Nhóm Trợ lý ghi chú / 2A202600257 + 2A202600258 | Năng suất cá nhân | Notion AI vs ChatGPT Projects |
| 3 | Nhóm Video AI / 2A202600260 + 2A202600261 | Tạo video | Runway vs Pika |

---

## Phần 2 — Điều thấy hay từ nhóm khác

Góc nhìn / framework / case study mà nhóm khác đưa ra mà nhóm mình chưa nghĩ tới.

**Quan sát 1** (từ nhóm: Tạo ảnh AI — Midjourney vs Adobe Firefly):

- Cụ thể họ đưa ra: Nhóm không chỉ so sánh ảnh đầu ra đẹp hay xấu, mà còn tách thành nhiều tiêu chí nhỏ: độ bám prompt, khả năng chỉnh sửa lại, tính nhất quán phong cách, rủi ro bản quyền và khả năng dùng trong workflow thiết kế thật. Ở slide Product Judgment, nhóm đánh giá Adobe Firefly mạnh hơn cho doanh nghiệp vì có định vị an toàn bản quyền, còn Midjourney mạnh hơn ở chất lượng hình ảnh sáng tạo.
- Vì sao tôi thấy hay: Nhóm đã làm rõ rằng với sản phẩm AI, "output đẹp" chưa đủ để kết luận sản phẩm tốt. Với khách hàng doanh nghiệp, yếu tố pháp lý, quyền sử dụng thương mại và khả năng kiểm soát output có thể quan trọng không kém chất lượng hình ảnh.

**Quan sát 2** (từ nhóm: Trợ lý ghi chú — Notion AI vs ChatGPT Projects):

- Cụ thể họ đưa ra: Nhóm dùng góc nhìn "AI nằm ở đâu trong workflow" để so sánh. Notion AI được đánh giá có lợi thế vì nằm ngay trong workspace ghi chú/tài liệu, còn ChatGPT Projects mạnh hơn ở khả năng suy luận và tổng hợp nhưng cần người dùng chuyển ngữ cảnh nhiều hơn.
- Vì sao tôi thấy hay: Góc nhìn này rất gần với bài học từ Lab 1 của tôi về Stack Overflow: sản phẩm không chỉ thắng vì model tốt, mà còn vì xuất hiện đúng lúc người dùng đang làm việc. Điều này giúp tôi nhìn lại Lab 2 của nhóm mình: ChatGPT Search dễ dùng hơn, nhưng Perplexity có tín hiệu "search chuyên nghiệp" rõ hơn ở entry point và source panel.

**Quan sát 3** (từ nhóm: Video AI — Runway vs Pika):

- Cụ thể họ đưa ra: Nhóm test cùng một prompt video ngắn và chấm riêng các lỗi như chuyển động nhân vật, méo vật thể, độ ổn định khung hình, thời gian render và khả năng sửa prompt lần hai. Nhóm cũng cho xem screenshot/output để chứng minh thay vì chỉ nói cảm tính.
- Vì sao tôi thấy hay: Với sản phẩm tạo sinh, output rất dễ bị đánh giá chủ quan. Việc nhóm chia nhỏ lỗi và lưu bằng chứng trực quan giúp phần nhận định đáng tin hơn.

---

## Phần 3 — Điểm yếu / chỗ chưa thuyết phục

Bằng chứng yếu, lập luận lỏng, framework dùng sai. Chỉ rõ chỗ nào trong slide deck của nhóm khác.

**Điểm yếu 1** (từ nhóm: Tạo ảnh AI — Midjourney vs Adobe Firefly):

- Cụ thể: Ở phần kết luận, nhóm nói Midjourney "phù hợp creator hơn" và Adobe Firefly "phù hợp doanh nghiệp hơn", nhưng phần pricing và user segment chưa có đủ số liệu. Nhóm chủ yếu dựa vào cảm nhận giao diện và chất lượng ảnh.
- Bằng chứng gì còn thiếu: Cần thêm thông tin về giá gói trả phí, quyền sử dụng thương mại, giới hạn số lần generate, và ví dụ về doanh nghiệp/thương hiệu đang dùng Firefly hoặc Midjourney trong workflow thật.
- Tôi sẽ đề xuất họ làm thêm gì: Thêm một bảng so sánh pricing + license + use case, rồi test thêm một prompt mang tính thương mại như tạo banner quảng cáo hoặc ảnh sản phẩm để xem công cụ nào phù hợp hơn với doanh nghiệp.

**Điểm yếu 2** (từ nhóm: Trợ lý ghi chú — Notion AI vs ChatGPT Projects):

- Cụ thể: Ở slide so sánh output, nhóm đánh giá ChatGPT Projects "thông minh hơn" nhưng chưa chỉ rõ tiêu chí đo. Ví dụ, output tốt hơn vì có cấu trúc rõ hơn, vì ít sai hơn, hay vì gợi ý hành động tốt hơn?
- Bằng chứng gì còn thiếu: Cần có rubric chấm điểm cụ thể như độ đúng thông tin, mức độ bám tài liệu đầu vào, khả năng tạo action items, khả năng tìm lại thông tin cũ và mức độ tiện khi dùng lặp lại.
- Tôi sẽ đề xuất họ làm thêm gì: Chạy cùng một bộ tài liệu đầu vào trên cả hai sản phẩm, sau đó chấm theo rubric 1-5 điểm. Nếu có thể, nên ghi lại thời gian hoàn thành task để đo cả chất lượng lẫn hiệu suất.

**Điểm yếu 3** (từ nhóm: Video AI — Runway vs Pika):

- Cụ thể: Nhóm có so sánh output video nhưng phần kết luận về moat còn hơi chung, chủ yếu nói "model mạnh" và "cộng đồng lớn" mà chưa chỉ ra moat nào khó bị copy.
- Bằng chứng gì còn thiếu: Cần tách rõ data moat, workflow moat, distribution, switching cost và brand. Ví dụ, Runway có thể có lợi thế ở bộ công cụ chỉnh sửa video end-to-end, không chỉ ở model generate video.
- Tôi sẽ đề xuất họ làm thêm gì: Đưa thêm một slide về moat theo 5 loại, rồi giải thích moat nào tạo lợi thế 12 tháng tới và moat nào dễ bị các model mới bắt kịp.

---

## Phần 4 — Câu hỏi đặt cho nhóm khác

Câu hỏi gắn với bằng chứng cụ thể, không hỏi chung chung.

- Cho nhóm Tạo ảnh AI: Nếu cùng một designer phải tạo 10 biến thể quảng cáo cho một chiến dịch thật, Midjourney hay Adobe Firefly tiết kiệm thời gian hơn? Nhóm có thể đo bằng số lần prompt lại và thời gian chỉnh sửa sau khi generate không?
- Cho nhóm Trợ lý ghi chú: Khi Notion AI yếu hơn ChatGPT Projects về suy luận, lợi thế nằm trong workspace có đủ để bù lại không? Nhóm có bằng chứng nào về việc người dùng tiết kiệm bước chuyển app hoặc tìm lại thông tin nhanh hơn không?
- Cho nhóm Video AI: Với Runway và Pika, lỗi nào ảnh hưởng mạnh nhất đến khả năng dùng thương mại: méo vật thể, chuyển động thiếu tự nhiên, hay thiếu kiểm soát camera? Nhóm có thể xếp mức độ nghiêm trọng của từng lỗi theo use case quảng cáo/video social không?

---

## Phần 5 — Điều tôi rút ra cho bản thân

Bài học cụ thể tôi sẽ áp dụng vào lần phân tích sản phẩm AI tiếp theo.

**Bài học 1**:

- Tôi sẽ làm khác lần sau: Trước khi test sản phẩm, tôi sẽ viết rubric chấm điểm rõ hơn, gồm cả chất lượng output, độ bám prompt, nguồn/bằng chứng, pricing, giới hạn sử dụng và mức độ phù hợp workflow.
- Lý do: Nếu không có rubric, phần đánh giá rất dễ trở thành cảm tính. Nhóm Trợ lý ghi chú làm tôi thấy một nhận định như "thông minh hơn" cần được chuyển thành tiêu chí đo cụ thể.

**Bài học 2**:

- Tôi sẽ làm khác lần sau: Tôi sẽ phân biệt rõ "model capability" và "product advantage". Một sản phẩm có model mạnh chưa chắc thắng nếu entry point, workflow, pricing hoặc trust không phù hợp.
- Lý do: Nhóm Tạo ảnh AI và nhóm Trợ lý ghi chú đều cho thấy sản phẩm thắng ở từng phân khúc khác nhau. Adobe Firefly có thể không luôn tạo ảnh ấn tượng nhất, nhưng lại có lợi thế bản quyền/doanh nghiệp. Notion AI có thể không suy luận mạnh nhất, nhưng nằm ngay trong nơi người dùng làm việc.

**Bài học 3**:

- Tôi sẽ làm khác lần sau: Tôi sẽ lưu screenshot/output theo từng bước giống Lab 2 của nhóm mình, nhưng thêm chú thích trực tiếp: screenshot này chứng minh tiêu chí nào, điểm mạnh/yếu nào.
- Lý do: Bằng chứng trực quan rất hữu ích, nhưng nếu chỉ để ảnh mà không nối với luận điểm thì người chấm phải tự suy diễn. Chú thích rõ sẽ giúp báo cáo thuyết phục hơn.

**Bài học 4**:

- Tôi sẽ làm khác lần sau: Khi đánh giá moat, tôi sẽ tách thành data moat, network effect, switching cost, brand và distribution thay vì nói chung là "có lợi thế cạnh tranh".
- Lý do: Sau khi nghe nhóm Video AI, tôi thấy nhiều sản phẩm AI có output tốt trong hiện tại nhưng moat chưa chắc bền. Framework 5 moat giúp dự đoán sản phẩm nào có khả năng giữ lợi thế lâu hơn.

---


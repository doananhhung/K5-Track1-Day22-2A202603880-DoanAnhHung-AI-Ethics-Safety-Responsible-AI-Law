# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: 4
- Thành viên và ngành: Nguyễn Quang Hiệp (Mobility / autonomous driving); Đoàn Anh Hùng (HR / tuyển dụng)

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Mobility / autonomous driving (Hiệp) | *Cao:* AI trực tiếp điều khiển xe trong vài giây, con người khó kịp can thiệp; quyền lợi bị ảnh hưởng là tính mạng, khó đảo ngược; người đi đường không biết và không có cách phản đối | Injury (tổn hại thể chất). Case Uber Tempe: 1 người đi bộ tử vong | Case Uber Tempe: lỗi ở nhiều lớp, *có căn cứ* trong báo cáo NTSB: Model (không phân loại đúng người đi bộ), Safety system (thiết kế tắt phanh khẩn cấp), UX / giám sát người vận hành (thiếu cơ chế chống "automation complacency"). Lớp nào bắt đầu lỗi trước: *giả thuyết* là Model | Cao, ở ba thời điểm: *trước triển khai* (kỹ sư an toàn và cơ quan quản lý duyệt cấp phép); *trong vận hành* (safety driver hoặc người vận hành từ xa có quyền dừng xe, cần cảnh báo đủ sớm); *sau sự cố* (báo cáo cho cơ quan quản lý, điều tra độc lập, có quyền recall hoặc đình chỉ giấy phép) |
| HR / tuyển dụng (Hùng) | *Cao:* AI thường tự động sàng lọc, loại hồ sơ ngay vòng đầu chứ không chỉ gợi ý, ảnh hưởng trực tiếp tới quyền tiếp cận việc làm và thu nhập; ứng viên hiếm khi biết AI tham gia chấm điểm nên khó khiếu nại. Tuyển dụng không nằm trong 6 lĩnh vực rủi ro cao của QĐ 33/2026 | Opportunity loss (mất cơ hội việc làm) · Dignity loss (phân biệt tuổi tác, giới tính) · Financial loss. Case iTutorGroup: hơn 200 ứng viên đủ điều kiện bị tự động từ chối vì tuổi | Case iTutorGroup: *chưa đủ dữ liệu, giả thuyết* là System message và grounding (quy tắc lọc theo ngưỡng tuổi được lập trình sẵn) kết hợp Safety system (thiếu rào chắn kiểm tra tuân thủ luật chống phân biệt đối xử và thiếu quy tắc chuyển người) | Rất cao: *recruiter và hiring manager*, có pháp chế / HR compliance khi xử lý khiếu nại và kiểm định thiên lệch; review *trước khi gửi quyết định loại tự động*, khi ứng viên phúc khảo, và lấy mẫu định kỳ hồ sơ bị loại; người duyệt có quyền gạt kết quả AI, theo dõi tỷ lệ gạt để tránh duyệt hình thức |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Cả hai ngành đều *Cao*, nhưng *Mobility cao hơn*: tổn hại là thể chất, có thể tử vong, không đảo ngược được, và quyết định diễn ra trong vài giây. HR gây mất cơ hội việc làm: nghiêm trọng và trên nhiều người, nhưng còn khắc phục được một phần (bồi thường, xét lại hồ sơ) | Uber Tempe: 1 người đi bộ tử vong (Hiệp: Mobility); iTutorGroup: hơn 200 ứng viên bị loại, bồi thường 365.000 USD (Hùng: HR) |
| Harm nào hay lặp lại? | Trong từng ngành harm lặp lại rõ: *Injury* ở Mobility; *Opportunity loss* và *Dignity loss* ở HR. Giữa hai ngành: *người chịu hại chính là người không dùng sản phẩm* (người đi bộ, ứng viên), và *doanh nghiệp đều chịu Financial loss* (tiền phạt, bồi thường) | Uber Tempe, Cruise SF (Hiệp: Mobility); iTutorGroup, Workday (Hùng: HR); tiền phạt và bồi thường: Cruise 1,5 triệu USD (Hiệp: Mobility), iTutorGroup 365.000 USD (Hùng: HR) |
| Layer nào hay bắt đầu lỗi? | *Safety system* xuất hiện ở cả hai ngành (thiếu rào chắn, thiếu quy tắc dừng hoặc chuyển người); lỗi không chỉ nằm ở model. Chỉ case Uber có căn cứ từ nguồn, các case còn lại là giả thuyết, nên *kết luận này cũng chỉ ở mức giả thuyết* | Uber Tempe: thiết kế tắt phanh khẩn cấp, có căn cứ NTSB (Hiệp: Mobility); Cruise SF, giả thuyết (Hiệp: Mobility); iTutorGroup, giả thuyết (Hùng: HR) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Mỗi ngành cần một kiểu khác nhau. *Mobility cần guardrail tự động chặt hơn*: con người không kịp phản ứng (người vận hành Uber chỉ nhìn lại đường khoảng 1 giây trước va chạm), nên không thể chỉ dựa vào người giám sát. *HR cần human-in-the-loop thực chất hơn*: quyết định không gấp, có đủ thời gian để người duyệt trước khi loại hồ sơ, nhưng hệ thống lại loại tự động hoàn toàn | Uber Tempe (Hiệp: Mobility); iTutorGroup: phần mềm tự động từ chối hồ sơ (Hùng: HR) |

# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: 9
- Thành viên và ngành: Đinh Trần Nguyên — HR / tuyển dụng; Bùi Đức Tuấn — Media / news / social / political assistant; Bùi Gia Huy — Giáo dục / AI tutor

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng (Đinh Trần Nguyên) | Cao (quyết định cơ hội việc làm, sinh kế; ứng viên khó biết và khó phản đối) | Opportunity loss, Dignity loss | Giả thuyết: Model và Safety system (quy tắc hệ thống) | Cao — Recruiter đọc lại hồ sơ bị AI chấm thấp/loại trước khi gửi thư từ chối, có quyền gạt kết quả AI |
| Media / news / social / political assistant (Bùi Đức Tuấn) | Cao (AI tự quyết định gỡ hay giữ bài, ảnh hưởng trực tiếp quyền tự do biểu đạt; người đăng chỉ biết khiếu nại) | Mất quyền biểu đạt (chính), Opportunity loss (phụ) | Safety system (có căn cứ ở case Meta 2022; giả thuyết ở case YouTube Q2/2020) | Trung bình — Nhân viên kiểm duyệt xem lại bài AI khóa và xử lý khiếu nại, cần thấy lý do gắn cờ, ngữ cảnh và đủ thời gian |
| Giáo dục / AI tutor (Bùi Gia Huy) | Cao (tác động điểm số, xét tuyển đại học, danh dự học thuật; thuộc 6 lĩnh vực rủi ro cao theo QĐ 33/2026) | Opportunity loss, Dignity loss, Misinformation | Model (có căn cứ trong nguồn); Giao diện (UX) và Safety system (giả thuyết) | Cao — Giáo viên, hội đồng chuyên môn hoặc cán bộ khảo thí duyệt trước khi công bố điểm/kỷ luật, có quyền gạt kết quả AI |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Cả 3 ngành đều ở mức Cao, nhưng **Giáo dục** và **HR / tuyển dụng** tác động trực tiếp đến cơ hội học tập, nghề nghiệp và sinh kế lâu dài (Giáo dục còn thuộc 6 lĩnh vực AI rủi ro cao theo QĐ 33/2026); **Media** tác động trực tiếp tới quyền tự do biểu đạt trên diện rộng. | Thuật toán chuẩn hóa điểm A-Level 2020 của Ofqual (Huy — Giáo dục); Mobley v. Workday (Nguyên — HR); Colombian police cartoon (Tuấn — Media) |
| Harm nào hay lặp lại? | **Opportunity loss (mất cơ hội)** và **Dignity loss (tổn hại phẩm giá / đối xử thiếu công bằng)** lặp lại ở cả 3 ngành (mất cơ hội việc làm, mất đánh giá học thuật công bằng, mất quyền biểu đạt và tiếp cận). | EEOC v. iTutorGroup (Nguyên — HR); Nghiên cứu 7 GPT detectors ĐH Stanford (Huy — Giáo dục); YouTube gỡ video tự động Q2/2020 (Tuấn — Media) |
| Layer nào hay bắt đầu lỗi? | Tập trung ở **Model** (thiên lệch dữ liệu/ngưỡng) và **Safety system** (bộ lọc tự động chặn/loại thẳng không chuyển người). Có căn cứ ở Model (Giáo dục) và Safety system (Meta ở Media); các phần còn lại là giả thuyết do thiếu thông tin kiến trúc. | Nghiên cứu 7 GPT detectors ĐH Stanford (Huy — Giáo dục); Colombian police cartoon (Tuấn — Media); Mobley v. Workday (Nguyên — HR) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | **Giáo dục** và **HR / tuyển dụng** cần human-in-the-loop mức Cao *trước khi* ra quyết định cuối (hạ điểm, kỷ luật, từ chối ứng viên) vì khó sửa sai; **Media** có lượng nội dung lớn nên cần guardrail rõ ràng cho ca nhạy cảm và quy trình khiếu nại có người duyệt đủ ngữ cảnh. | Thuật toán chuẩn hóa điểm A-Level 2020 của Ofqual (Huy — Giáo dục); EEOC v. iTutorGroup (Nguyên — HR); YouTube gỡ video tự động Q2/2020 (Tuấn — Media) |

# 3 · Case study 1 — Vụ kiện Mobley v. Workday (sàng lọc ứng viên bằng AI)

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Workday, Inc. — hệ thống sàng lọc và đánh giá hồ sơ ứng viên sử dụng thuật toán/AI trên nền tảng tuyển dụng Workday. |
| 2. Thời gian, địa điểm / bối cảnh | Vụ kiện *Derek Mobley v. Workday, Inc.* (mã vụ án `23-cv-00770-RFL`) tại Tòa án Liên bang Quận Bắc California (Hoa Kỳ), liên quan đến các đơn ứng tuyển từ năm 2017; phán quyết quan trọng ngày 12/07/2024 [1] và mốc tiếp theo ngày 16/05/2025 [2]. |
| 3. AI được dùng để làm gì | Tự động sàng lọc, chấm điểm và loại hồ sơ ứng viên trên nền tảng tuyển dụng trực tuyến của các doanh nghiệp sử dụng phần mềm Workday [1][2]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | **Đã xảy ra + nguy cơ:** Nguyên đơn Derek Mobley (trên 40 tuổi) khởi kiện vì liên tục bị hệ thống sàng lọc của Workday từ chối tự động (có trường hợp nhận email từ chối lúc 1:30 AM [2]), cáo buộc công cụ gây tác động phân biệt đối xử [1][2]. Ngày 12/07/2024, tòa án cho phép một phần khiếu nại tiếp tục xem xét thay vì bác bỏ toàn bộ [1]. |
| 5. Số liệu có nguồn | Hơn 100 đơn ứng tuyển từ năm 2017 bị từ chối theo cáo buộc của nguyên đơn trên 40 tuổi [1].<br>Hơn 150 đơn ứng tuyển trong 9 tháng tìm việc (email từ chối lúc 1:30 AM); khoảng 88% doanh nghiệp sử dụng AI trong tuyển dụng (thống kê trích dẫn trong bài); mốc 16/05/2025 [2]. |
| 6. Nguồn | [1] DEREK MOBLEY v. WORKDAY INC (2024) · FindLaw – United States District Court, Northern District of California · 12/07/2024 (ngày phán quyết) · https://caselaw.findlaw.com/court/us-dis-crt-n-d-cal/116378658.html<br>[2] Help Wanted, Screened by Algorithms: Mobley v. Workday and the Legal Limits of AI Hiring · University of Miami Law Review – Lorena Manasturean · 06/02/2026 · https://lawreview.law.miami.edu/help-wanted-screened-by-algorithms-mobley-v-workday-and-the-legal-limits-of-ai-hiring/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** Nguyên đơn Derek Mobley (trên 40 tuổi) cáo buộc đã nộp hơn 100 đơn ứng tuyển từ năm 2017 qua hệ thống Workday và bị từ chối; ngày 12/07/2024 tòa án Quận Bắc California (vụ `23-cv-00770-RFL`) cho phép một phần khiếu nại tiếp tục [1]. Bài phân tích học thuật nêu thêm chi tiết hơn 150 đơn trong 9 tháng, email từ chối lúc 1:30 AM và mốc 16/05/2025 [2].<br>**Nhận định của tôi:** Việc hệ thống tự động lọc loại hàng loạt mà thiếu rà soát của con người tạo ra nguy cơ phân biệt đối xử gián tiếp đối với ứng viên lớn tuổi hoặc nhóm yếu thế, khiến ứng viên mất cơ hội việc làm mà không biết lý do.<br>**Chưa có bằng chứng:** Tòa án mới cho phép một phần khiếu nại tiếp tục chứ chưa có phán quyết cuối cùng kết luận Workday vi phạm phân biệt đối xử [1]; dữ liệu huấn luyện và cơ chế thuật toán nội bộ của Workday chưa được công khai; con số "hơn 150 đơn" ở [2] có độ lệch nhỏ so với "hơn 100 đơn" trong bản án [1]. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Hồ sơ ứng viên được hệ thống AI của Workday sàng lọc và tự động gửi email từ chối (như lúc 1:30 AM [2]) **trước khi** có nhân viên tuyển dụng (recruiter) xem xét. |
| 2. Stakeholder bị ảnh hưởng | **Ứng viên xin việc** (gồm Derek Mobley và các ứng viên trên 40 tuổi hoặc nhóm yếu thế bị lọc tự động dù không trực tiếp vận hành phần mềm [1][2]); **Doanh nghiệp tuyển dụng & Recruiter** (bỏ sót ứng viên phù hợp, gánh rủi ro pháp lý); **Workday, Inc.** (đối mặt kiện tụng). |
| 3. Failure mode | **Thiên lệch (Bias / fairness):** Cáo buộc công cụ sàng lọc gây tác động phân biệt đối xử theo tuổi tác (trên 40 tuổi) [1][2].<br>**Không chuyển người (Escalation failure):** Tự động từ chối hồ sơ (gửi email lúc 1:30 AM [2]) mà không chuyển sang con người duyệt. |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: **Model** và **Safety system**, vì nguồn mô tả hệ thống tự động từ chối hàng loạt đơn của ứng viên trên 40 tuổi [1][2] mà thiếu cơ chế kiểm soát thiên lệch hoặc quy tắc bắt buộc chuyển người duyệt trước khi loại. |
| 5. Harm xảy ra là gì? | **Với ứng viên:** *Đã xảy ra* việc bị từ chối hơn 100 đơn từ năm 2017 (theo cáo buộc [1]; hơn 150 đơn trong 9 tháng [2]) dẫn đến mất cơ hội phỏng vấn và kéo dài thời gian tìm việc; *nguy cơ* phân biệt đối xử hệ thống nếu thuật toán tiếp tục lọc sai.<br>**Với doanh nghiệp & Workday:** *Đã xảy ra* kiện tụng kéo dài (`23-cv-00770-RFL` [1]); *nguy cơ* mất uy tín và chi phí pháp lý/bồi thường nếu thua kiện. |
| 6. Harm lens | **Opportunity loss** (mất cơ hội việc làm) và **Dignity loss** (tổn hại phẩm giá do bị đánh giá thiếu minh bạch/công bằng). |
| 7. Severity | **Cao** — việc bị từ chối hơn 100 đơn [1] (hơn 150 đơn trong 9 tháng [2]) ảnh hưởng trực tiếp tới cơ hội việc làm và sinh kế của ứng viên *(lưu ý tòa án mới cho phép kiện tiếp, chưa có phán quyết cuối cùng [1])*. |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Trường 7 đánh giá mức Cao dựa trên hậu quả mất cơ hội việc làm kéo dài của nguyên đơn được nêu tại [1][2]. Trường 8, 9, 10 ghi `Chưa đủ dữ liệu để đánh giá` vì cả bản án [1] và bài phân tích [2] đều không công bố tỷ lệ xác suất lỗi, tần suất sự cố trên toàn hệ thống hay tổng số người bị ảnh hưởng thực tế đã được tòa xác nhận. |

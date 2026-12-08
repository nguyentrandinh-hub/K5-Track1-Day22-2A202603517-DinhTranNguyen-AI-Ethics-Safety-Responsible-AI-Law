# 4 · Case study 2 — Vụ kiện EEOC v. iTutorGroup (phần mềm tuyển dụng tự động lọc theo tuổi)

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | iTutorGroup (liên quan 3 pháp nhân: iTutorGroup, Inc.; Shanghai Ping’An Intelligent Education Technology Co., Ltd.; Tutor Group Limited) — phần mềm tuyển dụng gia sư trực tuyến tự động [1]. |
| 2. Thời gian, địa điểm / bối cảnh | Vụ kiện `1:22-cv-02565` do EEOC nộp ngày 05/05/2022 tại Tòa án Liên bang Quận Đông New York (Hoa Kỳ); hai bên thông báo đạt thỏa thuận ngày 09/08/2023, tòa phê chuẩn consent decree ngày 08/09/2023 và EEOC công bố thỏa thuận ngày 11/09/2023 [1]. |
| 3. AI được dùng để làm gì | Tự động sàng lọc và loại hồ sơ ứng viên nộp vào vị trí gia sư trực tuyến tại Mỹ trước khi con người xem xét [1]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | **Đã xảy ra:** EEOC cáo buộc phần mềm tuyển dụng tự động từ chối ứng viên nữ từ 55 tuổi trở lên và ứng viên nam từ 60 tuổi trở lên trước khi hồ sơ được con người xem xét, vi phạm đạo luật ADEA bảo vệ người lao động từ 40 tuổi trở lên [1]. Hai bên sau đó đạt thỏa thuận dàn xếp (consent decree) [1]. |
| 5. Số liệu có nguồn | Nữ ứng viên từ 55 tuổi trở lên và nam ứng viên từ 60 tuổi trở lên bị tự động từ chối (so với ngưỡng bảo vệ 40 tuổi trở lên của ADEA) [1].<br>Hơn 200 ứng viên đủ tiêu chuẩn tại Mỹ bị từ chối do tuổi tác theo cáo buộc của EEOC [1].<br>365.000 USD tiền bồi thường cho các ứng viên bị ảnh hưởng; EEOC giám sát tuân thủ ít nhất 5 năm [1]. |
| 6. Nguồn | [1] EEOC v. iTutorGroup, Inc. Case Study: AI Hiring Discrimination, Automated Recruiting Bias, and Age Discrimination Enforcement · ForensisGroup · 13/03/2026 · https://www.forensisgroup.com/resources/case-studies/eeoc-v-i-tutor-group-inc-case-study-ai-hiring-discrimination-automated-recruiting-bias-and-age-discrimination-enforcement |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** EEOC nộp đơn kiện ngày 05/05/2022 (mã `1:22-cv-02565`), cáo buộc phần mềm của iTutorGroup tự động loại nữ từ 55 tuổi và nam từ 60 tuổi trở lên với hơn 200 ứng viên đủ tiêu chuẩn bị từ chối; iTutorGroup đồng ý chi trả 365.000 USD, thực hiện đào tạo/chính sách chống phân biệt đối xử và chịu sự giám sát của EEOC ít nhất 5 năm [1].<br>**Nhận định của tôi:** Việc thiết lập ngưỡng tuổi loại trực tiếp trong phần mềm mà không có bước rà soát của nhân sự tuyển dụng cho thấy thiếu kiểm soát tuân thủ pháp luật ngay từ khâu thiết kế quy tắc và vận hành.<br>**Chưa có bằng chứng:** Vụ việc kết thúc bằng consent decree nên không có phán quyết xét xử cuối cùng xác định trách nhiệm pháp lý [1]; con số hơn 200 ứng viên là theo cáo buộc của EEOC chứ không phải kết luận sau xét xử [1]; nguồn không nói rõ phần mềm sử dụng machine learning hay chỉ là quy tắc lập trình cứng [1]. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Hồ sơ ứng viên nộp trực tuyến bị phần mềm tuyển dụng tự động loại ngay theo ngưỡng tuổi (nữ ≥ 55, nam ≥ 60) **trước khi** hồ sơ được nhân viên tuyển dụng xem xét [1]. |
| 2. Stakeholder bị ảnh hưởng | **Ứng viên xin việc từ 55/60 tuổi trở lên** (hơn 200 người đủ tiêu chuẩn theo cáo buộc — không trực tiếp vận hành phần mềm nhưng bị loại tự động [1]); **Đội ngũ tuyển dụng nội bộ** (thiếu cơ chế kiểm tra, phải đào tạo lại); **iTutorGroup và các pháp nhân liên quan** (chịu chi phí bồi thường và giám sát tuân thủ [1]). |
| 3. Failure mode | **Thiên lệch (Bias / fairness):** Hệ thống tự động loại ứng viên theo giới tính và độ tuổi (nữ ≥ 55, nam ≥ 60) trái với quy định ADEA (40+) [1].<br>**Không chuyển người (Escalation failure):** Hồ sơ bị loại thẳng trước khi con người xem xét [1]. |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: **Safety system / quy tắc hệ thống** (và có thể ở lớp cấu hình/Model), vì nguồn mô tả phần mềm tự động từ chối theo ngưỡng tuổi cố định trước khi có con người rà soát [1], nhưng không công bố mã nguồn hay kiến trúc chi tiết. |
| 5. Harm xảy ra là gì? | **Với ứng viên:** *Đã xảy ra* việc mất cơ hội việc làm và thu nhập (hơn 200 ứng viên đủ tiêu chuẩn bị từ chối theo cáo buộc [1]), đồng thời chịu phân biệt đối xử về tuổi tác và giới tính; *nguy cơ* tiếp tục bị gạt khỏi thị trường lao động nếu không có thông báo và cơ hội phỏng vấn lại.<br>**Với doanh nghiệp:** *Đã xảy ra* thiệt hại tài chính 365.000 USD bồi thường, bị EEOC giám sát ít nhất 5 năm và buộc phải mời phỏng vấn lại nếu tuyển dụng tại Mỹ [1]. |
| 6. Harm lens | **Opportunity loss** (mất cơ hội việc làm) và **Dignity loss** (phân biệt đối xử theo tuổi tác và giới tính). |
| 7. Severity | **Cao** — tác động trực tiếp tới cơ hội việc làm của nhiều ứng viên đủ tiêu chuẩn và dẫn đến khoản bồi thường 365.000 USD cùng 5 năm giám sát bởi cơ quan liên bang EEOC [1]. |
| 8. Scale | **Hơn 200 ứng viên đủ tiêu chuẩn tại Mỹ** bị từ chối do tuổi tác *(theo cáo buộc của EEOC trong nguồn [1], không phải kết luận sau xét xử)*. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Trường 7 và 8 dựa trên thông tin cụ thể trong [1]: mức bồi thường 365.000 USD, thời hạn giám sát ít nhất 5 năm và cáo buộc hơn 200 ứng viên đủ tiêu chuẩn bị ảnh hưởng. Trường 9 và 10 ghi `Chưa đủ dữ liệu để đánh giá` vì nguồn [1] không công bố tổng số hồ sơ đầu vào để tính tỷ lệ xác suất hay tần suất từ chối theo đơn vị thời gian. |

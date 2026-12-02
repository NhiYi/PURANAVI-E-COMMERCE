# PURANAVI E-COMMERCE – MANUAL TESTING PROJECT

![Testing](https://img.shields.io/badge/Testing-Manual-blue)
![Test%20Cases](https://img.shields.io/badge/Test%20Cases-30-blue)
![Pass](https://img.shields.io/badge/Pass-23-green)
![Fail](https://img.shields.io/badge/Fail-5-red)
![Not%20Tested](https://img.shields.io/badge/Not%20Tested-2-yellow)

## 1. Giới thiệu dự án (Project Overview)

Puranavi E-commerce là hệ thống thương mại điện tử cho phép Quản trị viên (Admin) tạo chương trình khuyến mãi trực tiếp trên phần mềm. Dự án kiểm thử tập trung vào chức năng **Tạo chiến dịch Sale (Create Sales)**, dựa trên mục 2.4 của đặc tả `Puranavi_ tạo chiến dịch sale_spec_v1.3` được tham chiếu trong FRS.

| Thông tin | Chi tiết |
|---|---|
| Tên dự án | Puranavi E-commerce – Tạo chiến dịch Sale |
| Lĩnh vực | E-commerce |
| Người thực hiện | Nguyễn Thị Tuyết Nhi |
| Vai trò | Manual Tester |
| Đối tượng sử dụng | Quản trị viên (Admin) |
| Phương pháp | Manual Testing |
| Môi trường ghi nhận | Staging – Google Chrome |
| Thời gian kế hoạch | 4 ngày (dự kiến) |
| Ngày lập bộ tài liệu FRS/Scenarios/RTM | 02/12/2026 |

## 2. Mục tiêu kiểm thử (Test Objectives)

- Xác minh chức năng Create Sales đáp ứng các yêu cầu nghiệp vụ đã xác nhận.
- Kiểm tra tính hợp lệ của dữ liệu đầu vào, thông báo lỗi và giao diện.
- Đảm bảo công thức tính Amount và Total Price chính xác.
- Phát hiện, ghi nhận và truy vết lỗi đến từng Test Case và yêu cầu.
- Đánh giá mức độ sẵn sàng phát hành dựa trên kết quả kiểm thử.

## 3. Phạm vi kiểm thử (Test Scope)

### In Scope

| Scenario ID | Chức năng | Ưu tiên | Test Cases |
|---|---|---|---:|
| TS_001 | Coupon Code | P1 | 5 |
| TS_002 | Customer (Agency / Retail) | P1 | 3 |
| TS_003 | Promotion Discount | P0 | 5 |
| TS_004 | Add Product to Sale | P1 | 3 |
| TS_005 | Cases / Items và tính Amount | P0 | 4 |
| TS_006 | Xóa sản phẩm | P2 | 2 |
| TS_007 | Total Price | P0 | 1 |
| TS_008 | From / To | P1 | 5 |
| TS_009 | Create / Cancel | P0 | 2 |
| **Tổng** | | | **30** |

Bao gồm kiểm tra label, thông báo lỗi, đơn vị USD và định dạng ngày mm/dd/yyyy.

### Out of Scope

- Performance / Load Testing.
- Penetration Testing.
- Mobile Testing.
- Kiểm thử tích hợp với các module ngoài Create Sales (thanh toán, báo cáo doanh thu...).
- Automation Testing.

## 4. Quy trình nghiệp vụ và yêu cầu chính (Business Rules)

Admin đăng nhập → Sales → Create Sales → Nhập Coupon Code, Customer, Promotion Discount → Tìm kiếm và thêm sản phẩm → Nhập Cases / Items → Kiểm tra Amount và Total Price → Chọn From / To → Create → Danh sách chiến dịch Sale.

| Trường / chức năng | Quy tắc nghiệp vụ theo FRS |
|---|---|
| Coupon Code | Bắt buộc, duy nhất, tối đa 10 ký tự; trim khoảng trắng đầu/cuối; không cho ký tự đặc biệt. |
| Customer | Bắt buộc chọn Agency hoặc Retail; mặc định Select. |
| Promotion Discount | Bắt buộc, số nguyên dương, tối đa 10 ký tự, đơn vị USD. |
| Add Product to Sale | Tìm theo tên sản phẩm có sẵn; hiển thị mã, tên và giá; thêm trùng thì tăng số lượng thay vì tạo dòng mới. |
| Cases / Items | Nhập số lượng thùng và số lượng lẻ; tự động tính Amount. |
| Remove | Cho phép xóa sản phẩm và cập nhật tổng giá. |
| From / To | Bắt buộc, chọn qua Calendar, định dạng mm/dd/yyyy, không nhập bằng bàn phím. |
| Create | Yêu cầu ít nhất một sản phẩm; tạo thành công thì chuyển về danh sách. |
| Cancel | Không có popup xác nhận; xóa dữ liệu form và quay về danh sách. |

**Công thức tính giá:**

```text
Amount = Cases × Case Price + Items × Item Price
Total Price = Sum(Amount) – Promotion Discount
```

Ví dụ từ TC_SC_017 và TC_SC_023: Amount = 2 × 50 + 1 × 10 = 110 USD; Total Price = (60 + 110) – 10 = 160 USD.

## 5. Chiến lược và kỹ thuật kiểm thử (Test Strategy)

- Functional Testing, Positive Testing, Negative Testing, UI/UX Testing.
- Equivalence Partitioning (EP): phân nhóm dữ liệu hợp lệ và không hợp lệ.
- Boundary Value Analysis (BVA): kiểm tra giới hạn 10 ký tự của Coupon Code và Promotion Discount.
- Error Guessing: kiểm tra khoảng trắng, dữ liệu âm, ngày không hợp lệ và các tình huống dễ phát sinh lỗi.
- Risk-based Testing: ưu tiên các chức năng tính giá và tạo chiến dịch.
- Retesting và Regression Testing: thực hiện theo kế hoạch sau khi Developer sửa lỗi; chưa có kết quả retest trong bộ tài liệu hiện tại.

## 6. Môi trường và công cụ (Test Environment & Tools)

| Hạng mục | Chi tiết |
|---|---|
| Hệ điều hành | Windows |
| Môi trường | Staging / UAT theo kế hoạch |
| Trình duyệt chính | Google Chrome |
| Trình duyệt thay thế theo kế hoạch | Firefox, Microsoft Edge |
| Tài khoản | Admin có quyền tạo chiến dịch Sale |
| Microsoft Excel | Test Scenarios, Test Cases, RTM, Test Execution Results, Bug Report |
| Microsoft Word | FRS, Test Plan |
| Chrome DevTools | Công cụ kiểm tra validation theo kế hoạch |
| Jira | Công cụ quản lý lỗi tùy chọn theo Test Plan |

## 7. Quy trình kiểm thử (STLC)

1. Requirement Analysis – Phân tích FRS và xác định yêu cầu cần làm rõ.
2. Test Planning – Xác định phạm vi, chiến lược, nguồn lực và tiêu chí kiểm thử.
3. Test Design – Thiết kế 9 Test Scenarios, 30 Test Cases và Test Data; lập RTM.
4. Test Execution – Ghi nhận Actual Result và trạng thái PASS / FAIL / Not Tested.
5. Defect Reporting – Ghi nhận lỗi, bước tái hiện, Severity, Priority và Test Case liên quan.
6. Test Closure – Tổng hợp kết quả và đánh giá tiêu chí phát hành; retest và regression khi có bản sửa lỗi.

## 8. Tài liệu dự án (Project Deliverables)

| Tài liệu | Nội dung |
|---|---|
| [Functional Requirements Specification (FRS)](Puranavi_FRS.docx) | Đặc tả chức năng và quy tắc nghiệp vụ. |
| [Test Plan](Puranavi_Test%20Plan.docx) | Phạm vi, chiến lược, lịch kiểm thử, tiêu chí vào/ra và rủi ro. |
| [Test Scenarios](Puranavi_Test%20Scenarios.xlsx) | 9 kịch bản kiểm thử và mức ưu tiên. |
| [Test Cases](Puranavi_TestCases.xlsx) | 30 ca kiểm thử, điều kiện tiên quyết, bước thực hiện, dữ liệu và kết quả mong đợi. |
| [Requirement Traceability Matrix (RTM)](Puranavi_RTM.xlsx) | Liên kết yêu cầu, kịch bản và ca kiểm thử. |
| [Test Execution Results](Puranavi_TestExecutionResults.xlsx) | Kết quả thực tế và trạng thái từng ca kiểm thử. |
| [Bug Report](Puranavi_BugReport.xlsx) | 5 lỗi, bước tái hiện, mức độ nghiêm trọng, độ ưu tiên và trạng thái. |

### Cấu trúc repository đề xuất

```text
PURANAVI-E-COMMERCE/
├── README.md
├── Puranavi_FRS.docx
├── Puranavi_Test Plan.docx
├── Puranavi_Test Scenarios.xlsx
├── Puranavi_TestCases.xlsx
├── Puranavi_RTM.xlsx
├── Puranavi_TestExecutionResults.xlsx
└── Puranavi_BugReport.xlsx
```

## 9. Kết quả kiểm thử (Test Execution Summary)

| Chỉ số | Số lượng | Tỷ lệ trên tổng Test Case |
|---|---:|---:|
| Total Test Cases | 30 | 100% |
| Executed | 28 | 93,33% |
| PASS | 23 | 76,67% |
| FAIL | 5 | 16,67% |
| Not Tested | 2 | 6,67% |

Tỷ lệ Pass trên số ca đã thực thi: 23/28 = **82,14%**.

### Kết quả theo chức năng

| Scenario | Total | Pass | Fail | Not Tested |
|---|---:|---:|---:|---:|
| Coupon Code | 5 | 3 | 2 | 0 |
| Customer | 3 | 3 | 0 | 0 |
| Promotion Discount | 5 | 3 | 1 | 1 |
| Add Product to Sale | 3 | 3 | 0 | 0 |
| Cases / Items | 4 | 2 | 1 | 1 |
| Xóa sản phẩm | 2 | 2 | 0 | 0 |
| Total Price | 1 | 1 | 0 | 0 |
| From / To | 5 | 4 | 1 | 0 |
| Create / Cancel | 2 | 2 | 0 | 0 |
| **Tổng** | **30** | **23** | **5** | **2** |

### Requirement Traceability

RTM liên kết đủ 9/9 Test Scenarios và 30/30 Test Cases với 6 mã yêu cầu phân biệt (2.4, 2.4.1–2.4.5). Độ bao phủ truy vết ở cấp các mục yêu cầu trong RTM là 100%; không đồng nghĩa toàn bộ quy tắc chi tiết đã được kiểm thử hoặc đạt PASS.

## 10. Tổng hợp lỗi (Defect Summary)

| Bug ID | Mô tả | Severity | Priority | Test Case | Status |
|---|---|---|---|---|---|
| PURANAVI-BUG-1 | Coupon Code cho nhập quá 10 ký tự | Medium | P1 | TC_SC_003 | Open |
| PURANAVI-BUG-2 | Coupon Code không trim khoảng trắng | Minor | P2 | TC_SC_005 | Open |
| PURANAVI-BUG-3 | Promotion Discount cho phép lưu số âm | Major | P0 | TC_SC_011 | Open |
| PURANAVI-BUG-4 | Cases / Items cho phép số âm, tính sai giá | Major | P0 | TC_SC_019 | Open |
| PURANAVI-BUG-5 | Cho phép From sau To | Major | P0 | TC_SC_026 | Open |

Phân bố Severity: Major 3 (60%), Medium 1 (20%), Minor 1 (20%). Tất cả 5 lỗi đang Open. Ưu tiên xử lý ba lỗi P0 ảnh hưởng đến giá và thời gian áp dụng chiến dịch.

## 11. Yêu cầu cần làm rõ (Requirement Clarification)

| Vấn đề | Trạng thái theo FRS |
|---|---|
| Total Price âm khi Discount lớn hơn tổng Amount | Chờ khách hàng; TC_SC_013 Not Tested |
| Giới hạn Cases / Items và việc cho phép 0 hoặc số âm | Chờ Dev; TC_SC_018 Not Tested |
| From có được chọn trong quá khứ không | Chờ khách hàng |
| Validation phía server hay chỉ giao diện | Chờ Dev |

**Lưu ý:** TC_SC_019 và BUG-4 đã ghi nhận số lượng âm là lỗi, trong khi FRS vẫn liệt kê quy tắc này là chờ xác nhận. TC_SC_026 và TC_SC_027 sử dụng quy tắc From ≤ To nhưng FRS chưa nêu rõ quy tắc đó. Cần xác nhận lại với BA/Dev trước khi chốt kết luận nghiệp vụ. Requirement Clarification Log được tham chiếu trong tài liệu nhưng không nằm trong 7 file được cung cấp.

## 12. Đánh giá phát hành (Release Recommendation)

| Exit Criteria theo Test Plan | Kết quả hiện tại | Đánh giá |
|---|---|---|
| 100% Test Cases được thực thi | 93,33% | Không đạt |
| Không còn lỗi Critical / High ở trạng thái Open | 3 lỗi Cao (Major) đang Open | Không đạt |
| Pass ≥ 95% trên tổng Test Cases | 76,67% | Không đạt |

**Khuyến nghị: NO-GO – chưa sẵn sàng phát hành chức năng Create Sales.**

Cần làm rõ các yêu cầu còn mở, xử lý lỗi P0, retest các lỗi đã sửa, chạy regression và thực thi 2 ca còn lại trước khi đánh giá lại. Đây là khuyến nghị dựa trên hồ sơ kiểm thử, không phải quyết định phát hành đã được Team Lead phê duyệt.

## 13. Vai trò và kỹ năng (Responsibilities & Skills)

- Phân tích yêu cầu nghiệp vụ và xác định phạm vi kiểm thử.
- Lập Test Plan, thiết kế Test Scenarios, Test Cases và Test Data.
- Áp dụng kỹ thuật thiết kế kiểm thử và quản lý truy vết yêu cầu bằng RTM.
- Ghi nhận kết quả kiểm thử, phân loại lỗi theo Severity và Priority.
- Tổng hợp kết quả, đánh giá chất lượng và đề xuất hướng xử lý.

## 14. Ghi chú về bộ tài liệu

README tổng hợp số liệu từ 7 tài liệu được cung cấp, không thực hiện kiểm thử lại trên hệ thống. Ngày phát hiện lỗi trong Bug Report được ghi là `12/09/2026`, khác mốc lập FRS/RTM/Scenarios tháng 12/2026; cần kiểm tra lại định dạng và thời điểm trước khi công bố portfolio. Cột ảnh chụp màn hình trong Bug Report chưa có dữ liệu hiển thị dạng ô; cần bổ sung hoặc xác minh bằng chứng lỗi. Ngày phê duyệt trong RTM và Test Scenarios vẫn là placeholder. Test Summary Report và User Guide được liệt kê trong Test Plan nhưng không có trong bộ file gửi kèm.

## 15. Tác giả (Author)

**Nguyễn Thị Tuyết Nhi** — Manual Tester

Dự án trình bày năng lực phân tích yêu cầu, thiết kế kiểm thử, quản lý lỗi và đánh giá chất lượng phần mềm trong lĩnh vực thương mại điện tử.

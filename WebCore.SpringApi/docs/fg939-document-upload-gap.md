# FG939 – Document Upload LC/BG/BC: các điểm DMS chưa đáp ứng

- Tài liệu nghiệp vụ: `FG939_LCBGBCDocumentUpload_v1.0.docx` (FS v1.0, duyệt ngày 23/11/2026)
- Ngày rà soát: 04/12/2026
- Phạm vi: WebCore DMS (`docsvc`) đóng vai trò hệ thống DMS mà FCUBS gọi khi bấm Upload/View.
  Các màn FCUBS (LCDREGIN, LCDTRONL, LCDGUONL, LCDAMREG, LCDAMEND, LCDGUAMD, BCDTRGON, BCDTRONL) do bên FCUBS customize, không thuộc repo này.
- Cách rà soát: đọc code và file dump `db/web_core.sql`. **Chưa chạy thử API**, các điểm ghi "cần test" phải được kiểm chứng.

## Tổng hợp

| # | Hạng mục | Mức độ | Trạng thái |
|---|---|---|---|
| 1 | Thiếu object type BG và request type cho BC/BG | Chặn | Chưa làm |
| 2 | Số registration và số contract không được liên kết trong DMS | Trung bình | Chưa làm |
| 3 | Không có API để FCUBS xoá/huỷ tài liệu (nút "−", registration bị huỷ) | Trung bình | Chưa làm |
| 4 | DMS chưa khoá tài liệu khi FCUBS đã authorise (read-only) | Chặn | Cần chốt với BA |
| 5 | Upload trong luồng amendment có thể bị từ chối | Chặn | Cần test |
| 6 | Quyền của nút View (module 02D45) khác quyền Upload (03L45) | Trung bình | Cần chốt |
| 7 | DMS không có trường Remarks cho tài liệu | Thấp | Cần chốt với BA |

## Phần đã đáp ứng (để đối chiếu)

- Upload qua API: `POST /api/dms-docsvc/external/documents` ([ExternalDmsDocumentController.java](../src/main/java/com/webcore/api/controller/ExternalDmsDocumentController.java)), trả về `documentId` (UUID) để FCUBS điền vào Document Reference.
- View qua API: `GET /api/dms-docsvc/documents/{id}/content` ([DocsvcDmsController.java](../src/main/java/com/webcore/api/controller/DocsvcDmsController.java)).
- LOV Category/Type: bảng `doc_category`, `doc_type`, endpoint `GET /api/dms-docsvc/documents/metadata`.
- Document Reference: cột `reference_text` varchar(4000), đủ cho VARCHAR(255) của spec.
- Nhiều tài liệu cho một giao dịch, kiểm tra extension/dung lượng theo loại tài liệu, chống gửi trùng bằng `Idempotency-Key`.

---

## 1. Thiếu object type BG và request type cho BC/BG

**Hiện trạng**
- Object type chỉ có `TF_LC` và `TF_BC` (bảng `portal_workflow_definition`, `doc_category`, code list `DMS/OBJECT_TYPE`).
- `request_type` chỉ có `LC_ISSUANCE` (và `ACCOUNT_OPENING` của retail).
- Khi gọi API external mà không có `caseId`, `productTypeCode` + `requestTypeCode` là bắt buộc và được đối chiếu với `request_type` (`validateRequirementContext` trong [DocsvcReadService.java](../src/main/java/com/webcore/api/dms/DocsvcReadService.java)). Theo code, upload BC từ FCUBS hiện sẽ lỗi (cần test xác nhận).

**Quyết định đã chốt**
- Thêm object type riêng `TF_BG` (không dùng chung `TF_LC`), vì bộ hồ sơ BG khác LC và cần tách báo cáo.
- Amendment **không** tạo object type riêng; dùng amendment cycle (`portal_case.amendment_no`) trên chính `TF_LC` / `TF_BG`.

**Việc cần làm** (nên viết thành Flyway migration của schema `docsvc`)
- [ ] `portal_workflow_definition`: thêm `TF_BG`, version 1, copy definition từ `TF_LC`.
- [ ] `doc_category`: thêm `TF_BG_DOCS` (object_type = `TF_BG`).
- [ ] `doc_type`: thêm loại tài liệu BG. Chờ ngân hàng cung cấp danh sách; tên tạm: `BG_APPLICATION`, `BG_UNDERLYING_CONTRACT`, `BG_SUPPORTING`.
- [ ] Code list `DMS / OBJECT_TYPE`: thêm `TF_BG` / `OBJTYPE_TF_BG`.
- [ ] Bảng ngôn ngữ: nhãn VN/EN cho `CODE$DMS$OBJECT_TYPE.OBJTYPE_TF_BG` ("TF_BG- Bank Guarantee").
- [ ] `request_type`: thêm `BC_ISSUANCE`, `BG_ISSUANCE` (product `TRADE_FINANCE`).
- [ ] Tuỳ chọn: `LC_AMENDMENT`, `BG_AMENDMENT` và rule tương ứng trong `document_requirement_rule` nếu amendment có tài liệu bắt buộc riêng.
- [ ] Test upload qua API external cho cả LC, BG, BC.

## 2. Số registration và số contract không được liên kết trong DMS

**Hiện trạng**
- Tài liệu gắn theo cặp `document_link.object_type + object_ref`.
- Tại LCDREGIN / BCDTRGON, FCUBS chỉ có **số registration**. Sang LCDTRONL / LCDGUONL / BCDTRONL mới có **số contract**.
- Spec yêu cầu FCUBS tự chép danh sách tài liệu từ registration sang contract. Nếu FCUBS lưu UUID và View theo UUID thì luồng FCUBS vẫn chạy.
- Phía DMS: tra cứu theo số contract sẽ không thấy tài liệu. Không có API để thêm liên kết contract cho tài liệu đã upload.

**Hướng xử lý đề xuất**
- [ ] Chốt với FCUBS: lúc upload, `objectRef` dùng số registration hay số khác.
- [ ] Thêm API external liên kết thêm số contract, ví dụ `POST /api/dms-docsvc/external/links` (registrationRef → contractRef), FCUBS gọi khi lưu/authorise contract. Bảng `document_link` đã cho phép một tài liệu có nhiều liên kết.
- [ ] Hoặc: chấp nhận DMS chỉ biết số registration và ghi rõ trong tài liệu vận hành.

## 3. Không có API để FCUBS xoá/huỷ tài liệu

**Hiện trạng**
- Sau khi bấm Upload, file đã nằm trong DMS. Nếu user bấm "−" xoá dòng, hoặc registration bị xoá/reject trước khi authorise, file trong DMS vẫn còn (file mồ côi).
- `POST /api/dms-docsvc/documents/{id}/remove` cần quyền `Delete` của module `02D45` theo user DMS, không dành cho hệ thống ngoài.

**Hướng xử lý đề xuất**
- [ ] Thêm API external huỷ tài liệu, ví dụ `POST /api/dms-docsvc/external/documents/{id}/cancel`, kiểm tra quyền `03L45`, chỉ cho phép khi giao dịch chưa authorise, có ghi `audit_event`.
- [ ] Hoặc: job dọn tài liệu chưa được xác nhận sau N ngày (cần kết hợp với mục 4 để biết tài liệu nào đã được FCUBS xác nhận).

## 4. DMS chưa khoá tài liệu khi FCUBS đã authorise

**Hiện trạng**
- Spec: tài liệu từ registration chỉ đọc ở màn contract/amendment, không được thêm/sửa/xoá.
- DMS có workflow maker-checker riêng: `DRAFT → SUBMITTED → CHECKED → AUTHORISED` (nhóm G1/G2/G3).
- Tài liệu còn sửa/xoá được trên DMS portal cho tới khi case DMS ở trạng thái AUTHORISED (`canEditDocuments` trong [DocsvcReadService.java](../src/main/java/com/webcore/api/dms/DocsvcReadService.java)).
- FCUBS không có cách báo cho DMS biết registration đã authorise, nên có hai luồng authorise chạy song song.

**Cần chốt với BA**
- Phương án A: tài liệu đến từ FCUBS bỏ qua workflow DMS; DMS khoá ngay hoặc khoá khi nhận callback.
- Phương án B: giữ workflow DMS, thêm API external để FCUBS báo authorise, DMS chuyển case sang AUTHORISED và chụp `authorised_manifest`.

**Việc cần làm (sau khi chốt)**
- [ ] Thêm API external authorise/lock, ví dụ `POST /api/dms-docsvc/external/cases/{caseId}/authorise`.
- [ ] Chặn chỉnh sửa trên DMS portal với tài liệu đã khoá.

## 5. Upload trong luồng amendment có thể bị từ chối

**Hiện trạng**
- LCDAMREG upload tài liệu theo số contract LC/BG **đã authorise**.
- Upload chỉ được phép khi case ở trạng thái sửa được; case đã authorise thì không. Muốn upload phải mở amendment cycle (`openAmendment`), nhưng API external không tự mở.
- Theo code, upload amendment rất có thể bị từ chối. **Cần test.**

**Việc cần làm**
- [ ] Test: upload qua API external cho một `objectRef` đã AUTHORISED.
- [ ] Nếu lỗi: thêm tham số (ví dụ `requestTypeCode = LC_AMENDMENT`) để API external tự mở amendment cycle, hoặc thêm API external riêng để mở amendment.
- [ ] Màn LCDAMEND / LCDGUAMD cần thấy tài liệu của đúng lần amendment: xác nhận FCUBS dùng UUID hay cần DMS trả danh sách theo `amendment_no`.

## 6. Quyền của nút View khác quyền Upload

**Hiện trạng**
- Upload (external) kiểm tra quyền module `03L45` (hệ thống ngoài).
- View/content kiểm tra quyền `View` của module `02D45` (user DMS).
- Chưa rõ token FCUBS dùng (client credentials hay token user HO) có quyền `02D45` không.

**Việc cần làm**
- [ ] Chốt cơ chế xác thực FCUBS → DMS.
- [ ] Nếu token FCUBS không có quyền `02D45`: thêm `GET /api/dms-docsvc/external/documents/{id}/content` kiểm tra quyền `03L45`, ghi audit `PREVIEW`/`DOWNLOAD` như endpoint hiện có.

## 7. DMS không có trường Remarks

**Hiện trạng**
- Spec: Remarks VARCHAR(400) cho từng dòng tài liệu trên màn FCUBS.
- Bảng `docsvc.document` không có cột remarks; API upload không nhận remarks.

**Cần chốt với BA**
- Nếu Remarks chỉ lưu bên FCUBS: không cần làm gì.
- Nếu cần lưu sang DMS:
  - [ ] Thêm cột `remarks varchar(400)` vào `docsvc.document` (Flyway migration).
  - [ ] Thêm tham số `remarks` cho API external upload, kiểm tra độ dài ≤ 400.
  - [ ] Hiển thị Remarks trên màn chi tiết tài liệu DMS.

---

## Câu hỏi cần gửi BA / team FCUBS

1. Danh sách Document Category / Type thực tế cho BG (và có cần bổ sung cho LC, BC không)?
2. Khi upload ở màn registration, FCUBS truyền `objectRef` là số gì? Có cần DMS biết số contract không? (mục 2)
3. Khi user bấm "−" hoặc registration bị huỷ, DMS phải xoá tài liệu hay chỉ đánh dấu? (mục 3)
4. Tài liệu từ FCUBS có đi qua workflow maker-checker của DMS không, hay FCUBS là nơi authorise duy nhất? (mục 4)
5. Amendment có danh mục tài liệu bắt buộc riêng không? (mục 1, 5)
6. FCUBS xác thực với DMS bằng gì? (mục 6)
7. Remarks có cần lưu sang DMS không? (mục 7)

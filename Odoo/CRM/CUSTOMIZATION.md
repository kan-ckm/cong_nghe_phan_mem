# CRM — Kế hoạch custom Odoo và khai báo bắt buộc

Đọc [yêu cầu](REQUIREMENTS.md) và [hướng dẫn chung](../CUSTOMIZATION_GUIDE.md) trước khi làm. Bản kế hoạch này mô tả phần cần hiện thực, chưa phải khai báo app đã cài.

## 1. Native, custom và edition

| Thành phần | Phạm vi |
| --- | --- |
| Add-on nhóm | `erp_crm_student` trong `custom_addons/` |
| Public dependencies đã đối chiếu 19.0 | crm |
| Chứng từ/model native hoặc đề xuất mới | crm.lead |
| Phần có sẵn cần dùng | Đọc/tạo và chuyển trạng thái bằng ORM/action native có quyền; xác minh chức năng cụ thể trên edition cài. |
| Phần custom | Field/view/review/proposal/snapshot/job/validation còn thiếu so với RQ; không ghi đè chứng từ chuẩn bằng bảng song song. |
| Phần AI | Hai task CRM-AI-01/02 do SV train, model server nội bộ và review có nguồn. |

Giữ pipeline/lead của crm; custom thêm đề nghị AI, trace và review thay vì tạo một bảng lead độc lập.

## 2. Manifest và cấu trúc

Manifest khởi điểm cho phương án có model AI/review mới, cần tạo các file thật và đối chiếu dependencies trước install:

```python
{'name': 'ERP CRM Student', 'version': '19.0.1.0.0', 'license': 'LGPL-3', 'depends': ['base', 'crm'], 'data': ['security/groups.xml', 'security/ir.model.access.csv', 'security/rules.xml', 'views/student_views.xml'], 'demo': ['demo/student_demo.xml'], 'installable': True}
```

Thứ tự group → ACL → rules → views phải đúng reference XML ID. Với extension chỉ thêm field vào model native, dùng ACL/rule native; không thêm ACL rộng vào model cũ cho tiện. Import models/tests trong init; `demo` chỉ dữ liệu giả có XML ID ổn định.

## 3. Khai báo trước code

- FR/MF/RQ/AC và nguồn cụ thể cho hành vi; policy G0 còn thiếu phải chốt.
- Model native, field/state thực tế, external XML ID và điểm `_inherit`/view inheritance; xem developer mode/source đúng 19.0, không đoán ID từ tên màn hình.
- Model mới `erp.crm.ai.proposal/run` là gợi ý tên của đồ án, không phải model vendor đã có.
- Group riêng `erp_crm_student.group_student`, ACL và record rules cho model mới; ma trận effective groups của native app, quyền owner/company và attachment/export/RPC.
- Field input/output có kiểu, currency/timezone, related/compute/dependencies; constraint ở server, không chỉ onchange hoặc readonly UI.
- Snapshot bất biến, business key, expected version và xử lý conflict; thao tác native cần gọi, rollback và side effect.
- Job function/channel/runner, timeout/retry, actor/company, dữ liệu hết hiệu lực và chống lặp; network allowlist/local model.
- Demo/test data, TransactionCase/HttpCase, install/upgrade và chuyển đổi dữ liệu cũ; không dùng uninstall như rollback dữ liệu.

## 4. Hai task AI phải train

| Task | Input/nhãn phải chốt | Phần học bắt buộc | Output và tích hợp |
| --- | --- | --- | --- |
| CRM-AI-01: Chấm xác suất chuyển đổi lead theo snapshot | Lead/cơ hội: nguồn, ngành, loại nhu cầu, độ đầy đủ và hoạt động trước mốc chấm; không dùng trạng thái thắng/thua tương lai; nhãn: Won/lost sau một cửa sổ đủ quan sát; lead còn mở chưa đủ cửa sổ không bị gán lost. | Huấn luyện classifier cho dữ liệu bảng kết hợp nội dung nhu cầu; calibration và giải thích theo feature. | P(won), confidence, top factors, cutoff_at và cảnh báo thiếu dữ liệu; proposal gắn record/version, người dùng review. |
| CRM-AI-02: Phát hiện lead/khách trùng có sai khác thông tin | Tên, công ty, email/điện thoại chuẩn hóa, địa chỉ; chỉ hồ sơ trong phạm vi được phép tìm trùng; nhãn: Cặp cùng thực thể / khác thực thể do người duyệt; cùng công ty không mặc định cùng người. | Huấn luyện Siamese encoder hoặc pair classifier; blocking sinh ứng viên, learned reranking và ngưỡng abstain. | Top-k lead nghi trùng, matched fields, score và bằng chứng khác biệt; proposal gắn record/version, người dùng review. |

Áp dụng toàn bộ chuẩn AI: data/split hợp pháp chống leakage, hai baseline, hai ablation, metric/slices/CI và 30 ca tích hợp/task. Prompt/model nền nguyên trạng không đạt. Không gọi API bên thứ ba qua native AI field/provider/automation để thay phần phải tự train.

## 5. Bằng chứng để Leader review

- Ma trận 7 flows và AC tương ứng; tách native đã kiểm chứng với custom mới.
- Cài mới và upgrade trên Odoo/PostgreSQL test, manifest/import/XML ID hợp lệ.
- Ordinary user đúng group; user khác module, hai user cùng module, hai company; cả RPC/export/download/job và thu hồi quyền.
- Hai request cùng business key, source đổi version giữa job, model down/timeout, transaction rollback và queue delivery lặp.
- Model artifacts/train logs/heldout evaluation; chạy offline và kiểm tra redirect/fallback/telemetry.
- PR từ fork, các file/chức năng đang thiếu ghi rõ; chỉ Leader tích hợp.

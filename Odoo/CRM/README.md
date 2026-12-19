# Odoo / CRM — Quan hệ khách hàng

Baseline Odoo 19.0, tài liệu ngày 16/12/2026. Add-on custom: `erp_crm_student`.

1. [REQUIREMENTS.md](REQUIREMENTS.md): 7 main flow, 5 RQ-CORE, 20 RQ-AI và AC.
2. [CUSTOMIZATION.md](CUSTOMIZATION.md): native/custom/model/data/security/queue/tests và phần phải khai báo.
3. [EXAMPLES.md](EXAMPLES.md): bài mẫu cần hiện thực theo native Odoo, dữ kiện hợp lệ/ngoại lệ.
4. [Hướng dẫn custom chung](../CUSTOMIZATION_GUIDE.md), [chuẩn AI](../AI_REQUIREMENTS_STANDARD.md), [nguồn](../REFERENCE_SOURCES.md).

**Đích native/dự kiến:** crm.lead. **Dependencies public:** crm.

Giữ pipeline/lead của crm; custom thêm đề nghị AI, trace và review thay vì tạo một bảng lead độc lập.

Hai task: **CRM-AI-01** Chấm xác suất chuyển đổi lead theo snapshot; **CRM-AI-02** Phát hiện lead/khách trùng có sai khác thông tin. Mỗi task phải có phần học, checkpoint, baseline, ablation và đánh giá riêng; source vendor không cho phép gọi API cloud.

Tài liệu chưa phải add-on đã cài. Trước code phải chốt edition/models/field/state/XML ID thực tế; Leader duyệt kế hoạch và chỉ Leader merge repo gốc.

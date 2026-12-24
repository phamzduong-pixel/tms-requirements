# TMS - Hệ thống Quản lý Đào tạo (ICTU)

## Thông tin dự án

- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian dự án:** 12 tháng
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)

## Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu

- **NEED:** Nhu cầu của stakeholder.
- **FEAT:** Tính năng sản phẩm, được quản lý bằng Epic Issue và label `feature`.
- **UC:** Ca sử dụng, được quản lý bằng Issue và label `use-case`.
- **SUPL:** Yêu cầu phi chức năng, được quản lý bằng Issue và label `non-functional`.

### Trạng thái yêu cầu

| Cột Projects | Ý nghĩa |
|---|---|
| Backlog | Chưa được ưu tiên cho sprint hiện tại |
| In Analysis | BA đang phân tích |
| Specified | Đã có tiêu chí chấp nhận |
| In Development | Developer đang phát triển |
| In Review | QA đang kiểm tra |
| Done | Đã hoàn thành |

### Traceability

- Mỗi UC liên kết đến FEAT liên quan.
- Mỗi Epic FEAT chứa task list liên kết đến các UC con.
- Mỗi Pull Request cần đề cập đến ít nhất một Issue liên quan.

## Liên kết nhanh

- [Kanban Board](https://github.com/users/phamzduong-pixel/projects/1)
- [Tạo Issue theo mẫu](https://github.com/phamzduong-pixel/tms-requirements/issues/new/choose)

# Day 21 — DMS Annotation & Quality Lab (Bài nộp nhóm)

- **Chủ đề:** Gán nhãn trạng thái/sự kiện và 50 điểm mốc khuôn mặt cho hệ thống giám sát tài xế (DMS), kiểm tra chất lượng và ra quyết định QC.
- **Mã nhóm:** `g03`
- **Số thành viên:** 4 người (Nhóm trưởng: Nguyễn Thế Anh).
- **Phạm vi thực hiện:** Phần lõi (100 điểm) theo `STUDENT_LAB.md`, `RULES.md`, `CHECKPOINTS.md` và `SUBMISSION.md`.

## 1. Phiên bản công cụ & guideline

| Thành phần | Phiên bản | Ghi chú |
|---|---|---|
| CVAT | `2.74.1` | Chạy cục bộ qua Docker (`http://localhost:8080`) |
| Toolkit `dms_lab` | `1.1.0` | Theo `pyproject.toml` |
| Guideline | `dms-lab-v1.1` | Theo `config/lab.yaml` (`config/taxonomy.v1.1.yaml`, `config/skeleton50.yaml`) |
| Python | `3.12.10` | Môi trường `.venv` Windows PowerShell |

## 2. Phân công công việc & bảng đóng góp

| Thành viên | Vai trò | Đóng góp |
|---|---|---|
| Nguyễn Thế Anh (Nhóm trưởng) | Annotator A (`c1`) + Data Engineer / QC & Nộp bài | - Gán nhãn `c1` (`480` frame state + `4` ảnh landmark gồm `3` tổng hợp và `1` ảnh thật LaPa quay nghiêng `g03-c1r`).<br>- Làm sạch PII (`<owner>`/`<assignee>`) trong `6/8` ZIP export; gom đủ `6` ZIP `before`, `6` ZIP `after`, `2` ZIP `overlap`; chạy `normalize`, `check`, `compare --intersect` (`qc/agreement.json`), `dms_lab qc` (`qc/qc_summary.json` = `Hold`).<br>- Gom `submission/`, kiểm tra sạch media/PII/secrets, commit, push và gắn tag `day21-submission` lên fork public. |
| Nguyễn Quốc Hưng | Annotator B (`c2`) + Reviewer / Adjudicator | - Gán nhãn chuẩn xác `c2` (`480` frame state, `1` event, `4` box `face` + `28` cụm skeleton đúng group trên `4` ảnh gồm ảnh thật LaPa đeo kính râm `g03-c2r`; `0` lỗi hệ thống).<br>- Review toàn bộ `11/11` flag trong `reports/before/issues.csv` và lập `qc/review_log.csv` (xác nhận `BAD_FRAME_MAP`, `BAD_GROUP` là `confirmed`; `VISIBILITY_MIN` trên `g03-c2r` là `false_positive`).<br>- Điền đầy đủ `54/54` dòng phiếu `qc/qc_form.csv`. |
| Nguyễn Hoàng Nhân | Annotator C (`c3`) + Report & Documentation | - Gán nhãn `c3` (`480` frame state + `4` ảnh landmark gồm `3` tổng hợp và `1` ảnh thật LaPa biểu cảm mạnh `g03-c3r`).<br>- Tổng hợp số liệu trước/sau theo từng tầng, phân tích ca khó, đối chiếu đồng thuận, quyết định `Hold` và hạn chế trong `submission/report.md` và `submission/README.md`. |
| Trần Minh Quang | Annotator độc lập (`c1 -r2`) + Hỗ trợ Review / QC | - Gán **độc lập** `c1 -r2` (`480` frame state, `4` event, `3` box `face` + `21` cụm skeleton / `150` điểm trên `3` ảnh tổng hợp `c1`, xuất đúng mức Task).<br>- Phối hợp đối chiếu số liệu `qc/agreement.json`, rà soát danh mục tệp `submission/` theo `SUBMISSION.md`. |

## 3. Lộ trình thực hiện & bàn giao theo mốc

| Mốc thời gian | Công việc chính theo thành viên | Sản phẩm / đầu ra & bàn giao |
|---|---|---|
| `0:00–0:15` | Cả 4 thành viên giải nén gói đề cục bộ, cấu hình `.env`, chạy `prepare`, `preflight --cvat on`, tạo task và thực hành E1–E4 trên task của mình. | `0 FAIL`, `[PASS] CVAT auth`; dry-run đúng 2 task/người (Trần Minh Quang có đuôi `-r2`). |
| `0:15–1:15` | Nguyễn Thế Anh gán `c1`; Nguyễn Quốc Hưng gán `c2`; Nguyễn Hoàng Nhân gán `c3`; Trần Minh Quang gán **độc lập** `c1 -r2`. | Đã Save toàn bộ nhãn vòng 1 trên CVAT của từng máy (`c1 -r2` giữ độc lập hoàn toàn). |
| `1:15–1:35` | A/B/C xuất `exports/before` (tắt "Save images"), tự `normalize` + `check` trên máy mình, xóa PII trong ZIP rồi gửi cho Nguyễn Thế Anh; Nguyễn Thế Anh gom đủ 6 ZIP chạy `normalize` + `check` tổng. | `exports/before/` đủ 6 ZIP; `work/before/` và `reports/before/` (`issues.csv`, `summary.json`, `report.html`) không còn NOTE thiếu export. |
| `1:35–2:15` | Nguyễn Quốc Hưng review `reports/before/report.html`, lập `qc/review_log.csv`; A/B/C sửa lỗi thật trên `c1`/`c2`/`c3`, Save, xuất `exports/after` sạch PII; Nguyễn Thế Anh chạy lại `normalize` + `check` vòng `after`. | `qc/review_log.csv` (≥ 3 flag đủ `status`, `decision`, `evidence_ref`); `exports/after/` (6 ZIP), `work/after/`, `reports/after/`. |
| `2:15–2:35` | Trần Minh Quang xuất `exports/overlap` (2 ZIP `-r2`, sạch PII) gửi Nguyễn Thế Anh; Nguyễn Thế Anh chạy `compare --intersect` ra `qc/agreement.json`; Nguyễn Quốc Hưng cùng A & Quang phân xử bất đồng `c1` và điền `qc/qc_form.csv`; Nguyễn Thế Anh chạy `dms_lab qc` ra `qc/qc_summary.json`. | `exports/overlap/` (2 ZIP), `work/overlap/`, `qc/agreement.json`, `qc/qc_form.csv`, `qc/qc_summary.json` (có mẫu số theo từng tầng và quyết định Release/Hold/Rework). |
| `2:35–3:00` | Nguyễn Hoàng Nhân viết `submission/report.md` và hoàn thiện `submission/README.md`; Trần Minh Quang kiểm tra chéo đủ tệp theo `SUBMISSION.md`; Nguyễn Thế Anh gom `submission/`, kiểm tra không có media/`.env`/PII, commit, push, gắn tag `day21-submission` và nộp link LMS. | Thư mục `submission/` đầy đủ, sạch dữ liệu nhạy cảm; fork public có tag `day21-submission` trỏ đúng commit nộp bài. |

### Nguyên tắc bắt buộc khi bàn giao & nộp bài

1. **Giữ độc lập overlap:** Trần Minh Quang không xem nhãn `c1` của Nguyễn Thế Anh trước khi xuất xong 2 ZIP `exports/overlap/`.
2. **Làm sạch PII trong ZIP trước khi chia sẻ/chuẩn hóa:** Kiểm tra `annotations.xml` trong từng ZIP (chỉ annotations-only, không kèm ảnh); xóa giá trị email và tên thật trong `<owner>` hoặc `<assignee>` nếu có, giữ nguyên tên task, số frame và nhãn.
3. **Không commit dữ liệu cấm lên fork public:** Ảnh, video, `.env`, token CVAT và `day21-g03-package.zip` chỉ giữ cục bộ trên máy; chỉ đưa nhãn dạng text và báo cáo vào `submission/`.

## 4. Lệnh chạy lại kết quả (`python -m dms_lab`)

### A. Chuẩn bị & tạo task trên máy từng thành viên

```bash
# Chạy tại gốc repo sau khi giải nén day21-g03-package.zip và cấu hình .env
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# Annotator A — Nguyễn Thế Anh (c1)
python -m dms_lab create-tasks --clips c1
python -m dms_lab create-tasks --clips c1 --apply

# Annotator B — Nguyễn Quốc Hưng (c2)
python -m dms_lab create-tasks --clips c2
python -m dms_lab create-tasks --clips c2 --apply

# Annotator C — Nguyễn Hoàng Nhân (c3)
python -m dms_lab create-tasks --clips c3
python -m dms_lab create-tasks --clips c3 --apply

# Annotator độc lập — Trần Minh Quang (c1 -r2)
python -m dms_lab create-tasks --clips c1 --replica 2
python -m dms_lab create-tasks --clips c1 --replica 2 --apply
```

### B. Xuất nhãn, kiểm tra trước/sau, đo đồng thuận & quyết định QC

```bash
# 1. Mỗi annotator A/B/C xuất vòng before (tự kiểm trước khi gửi Data Engineer)
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# 2. Data Engineer (Nguyễn Thế Anh) gom đủ 6 ZIP vòng before vào exports/before/
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# 3. Reviewer (Nguyễn Quốc Hưng) khởi tạo review_log.csv (PowerShell)
# New-Item -ItemType Directory -Force -Path 'qc' | Out-Null
# Copy-Item -LiteralPath 'reports/before/issues.csv' -Destination 'qc/review_log.csv'

# 4. A/B/C sửa nhãn trên CVAT, xuất vòng after; Data Engineer gom đủ 6 ZIP vào exports/after/
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# 5. Người gán độc lập (Trần Minh Quang) xuất overlap; Data Engineer đo đồng thuận
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# 6. Sinh mẫu phiếu QC và tính quyết định QC trước/sau theo từng tầng
python -m dms_lab qc --form-template qc/qc_form.csv
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```

### C. Tái lập trực tiếp từ thư mục `submission/`

Khi có sẵn `submission/manifest/` (`clips.csv`, `frame_map.csv`) và các ZIP trong `submission/exports/`, có thể chạy lại toàn bộ bước chuẩn hóa, kiểm tra và đối chiếu không cần kết nối CVAT:

```bash
python -m dms_lab normalize --input submission/exports/before --manifest submission/manifest --out work/repro_before
python -m dms_lab check --input work/repro_before --out reports/repro_before

python -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out work/repro_after
python -m dms_lab check --input work/repro_after --out reports/repro_after

python -m dms_lab normalize --input submission/exports/overlap --manifest submission/manifest --out work/repro_overlap
python -m dms_lab compare --ref work/repro_after --pred work/repro_overlap --intersect --out reports/repro_agreement.json
```

# Báo cáo Thực hành Day 21 — DMS Annotation & Quality Lab (Nhóm `g03`)

- **Mã nhóm:** `g03`
- **Guideline & Schema:** `dms-lab-v1.1` (`config/taxonomy.v1.1.yaml`, `config/skeleton50.yaml`)
- **Công cụ:** `dms_lab 1.1.0`, `CVAT 2.74.1`, `Python 3.12.10`
- **Quyết định QC cuối cùng:** **`Hold`** (trung thực theo số liệu thực tế của dữ liệu đã xuất)

---

## 1. Tổng quan dữ liệu & phạm vi kiểm tra

Gói dữ liệu `day21-g03` gồm:
- **3 video tổng hợp** (`g03-c1`, `g03-c2`, `g03-c3`, mỗi clip `480` frame ở `30 fps`, thời lượng `16.00 s`, `modality=synthetic_rgb`, `driver_id=drv-g03`).
- **9 ảnh landmark tổng hợp** (3 ảnh/clip: `g03-c1_f00028/081/191`, `g03-c2_f00120/216/261`, `g03-c3_f00178/233/319`).
- **3 ảnh mặt người thật từ dataset công khai LaPa** (`g03-c1r_lapa_8604096936_0.jpg` quay nghiêng, `g03-c2r_lapa_11895262983_1.jpg` đeo kính râm, `g03-c3r_lapa_6590115311_3.jpg` há miệng/biểu cảm mạnh), có đầy đủ `license_id`, `permission_ref` trong `manifest/clips.csv` và không đưa ảnh gốc vào repo public.
- **Bản gán độc lập (overlap `-r2`):** video `g03-c1` (`480` frame) và `3` ảnh landmark tổng hợp của `g03-c1` (`150` điểm mốc) do Trần Minh Quang thực hiện độc lập.

Trước khi chuẩn hóa, toàn bộ `6/8` tệp ZIP bị dính thông tin tài khoản CVAT (`<owner><username>`, `<owner><email>`) trong `annotations.xml` đã được làm sạch PII, đảm bảo `8/8` ZIP chỉ chứa XML nhãn (0 ảnh/video).

---

## 2. Số liệu kiểm tra trước/sau theo từng tầng riêng (`before` vs `after`)

Theo quy tắc QC mục 7.2, mẫu số của từng tầng được tách riêng tuyệt đối (không cộng gộp frame state, điểm landmark và event). Do sát hạn nộp nhóm chưa kịp hoàn tất thao tác sửa trên CVAT và xuất lại ở mức Task, kết quả `after` phản ánh trung thực hiện trạng dữ liệu đã kiểm tra:

| Tầng kiểm tra | Mẫu số (`n`) | Lỗi xác nhận (`before`) | Lỗi xác nhận (`after`) | Trạng thái / Ghi chú |
|---|---:|---:|---:|---|
| **A — State frames (`A_state_frames`)** | `480` | `0` *(+2 clip `c1`, `c3` chưa map được)* | `0` *(+2 clip `c1`, `c3` chưa map được)* | `critical_unresolved = 2` (`BAD_FRAME_MAP` do `c1`, `c3` xuất ở mức Job nên `states.csv` chỉ đọc được `480` frame của `g03-c2`, trong đó `469` frame `visible_track=1`). |
| **A — Landmark points (`A_landmark_points`)** | `556` | `356` (`64.0%`, `systemic: true`) | `356` (`64.0%`, `systemic: true`) | `200` điểm của `c2` + `c2r` đạt chuẩn (`group_id != 0`, có box `face`). `356` điểm của `c1`/`c1r` (`200`) và `c3`/`c3r` (`156`, thiếu `44` điểm ở 3 ảnh tổng hợp) nằm ở `group_id=0` và thiếu box `face`. |
| **B — Events (`B_events`)** | `1` | `0` *(+2 clip `c1`, `c3` chưa map được)* | `0` *(+2 clip `c1`, `c3` chưa map được)* | `critical_unresolved = 2` (`g03-c2` có `1` event hợp lệ, `0` lỗi; `c1` và `c3` chưa map được do xuất mức Job). |

**Tổng hợp flag từ `dms_lab check` (`reports/before/summary.json` & `reports/after/summary.json`):**
- Tổng cộng **`11` flag**: **`1` blocker** (`BAD_FRAME_MAP`), **`8` error** (`BAD_GROUP` trên `g03-c1`, `g03-c1r`, `g03-c3`, `g03-c3r`), **`2` review** (`VISIBILITY_MIN` trên `g03-c2r`).

---

## 3. Phân tích ca khó & kết quả review (`qc/review_log.csv`)

Reviewer (Nguyễn Quốc Hưng) đã kiểm tra toàn bộ `11/11` flag và ghi rõ quyết định kèm `evidence_ref` trong `qc/review_log.csv`:

1. **`VISIBILITY_MIN` trên ảnh thật LaPa đeo kính râm `g03-c2r_lapa_11895262983_1.jpg` (`VISIBILITY_MIN-fe096a16bc`, `VISIBILITY_MIN-85b6d69986`) → `false_positive`:**
   - Công cụ cảnh báo `mattrai` và `matphai` có `0 visible < min 4`.
   - Khi đối chiếu ảnh và thuộc tính XML: tài xế đeo kính râm tối màu (`visibility_reason=sunglasses`), annotator đặt cả `8/8` điểm mỗi mắt là `occluded` kèm tọa độ ước lượng hợp lý. Theo mục 4.4 `STUDENT_LAB.md`, phần ảnh thật chấm vị trí theo nhãn gốc LaPa (điểm `outside` tính sai vị trí), vì vậy giữ trạng thái `occluded` cho ước lượng hợp lý là hợp lệ và không phải lỗi.
2. **`BAD_FRAME_MAP` trên `day21-g03-state-g03-c1.zip` (`job_id=11`) và `day21-g03-state-g03-c3.zip` (`job_id=18`) → `confirmed`:**
   - Nguyên nhân do xuất bằng **Export job dataset** bên trong màn hình gán nhãn thay vì **Export task dataset** từ màn hình Tasks, làm mất thẻ `<meta><task><name>`. Công cụ fail-closed đúng thiết kế để không đoán nhầm clip.
3. **`BAD_GROUP` trên `c1`/`c1r` (`4` ảnh) và `c3`/`c3r` (`4` ảnh) → `confirmed`:**
   - Annotator vẽ các cụm skeleton nhưng chưa tạo box `face` (`role=driver`, `face_uid=<clip_id>-drv`) và chưa dùng phím `G` gộp group; riêng `c3` bị thiếu `44` điểm ở 3 ảnh tổng hợp do bỏ qua cụm bị che thay vì đặt `outside` + `visibility_reason`.

---

## 4. Kết quả đo đồng thuận (`qc/agreement.json`) & phương án phân xử

Chạy `python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json` giữa bản chính `work/after` và bản gán độc lập `work/overlap` (`day21-g03-state-g03-c1-r2.zip`, `day21-g03-landmark-g03-c1-r2.zip`):

- **Tầng State & Event (`g03-c1`):** `frames = 0`, `events TP/FP/FN = 0/0/0`, `F1 = null` do bản `g03-c1` trong `work/after` bị chặn bởi `BAD_FRAME_MAP` (chỉ có bản `-r2` xuất mức Task là chuẩn hóa được `480` frame và `4` event).
- **Tầng Landmark (`3` ảnh tổng hợp `g03-c1@28`, `g03-c1@81`, `g03-c1@191`):**
  - `faces_ref = 3`, `points_expected = 150`, `faces_pred_matched = 0`, `point_errors = 150`, `nme = null`.
  - Nguyên nhân kỹ thuật: bản `work/after` của `c1` landmark thiếu box `face` và có `group_id = 0` (`face_uid = ""`), trong khi bản `-r2` cũng có `group_id = 0` dù có box `face`, nên bộ khớp theo `face_uid`/`group_id` không ghép cặp được mặt để tính `NME`.
- **Nguyên tắc phân xử khi hoàn thiện rework:** Với phần `c1`, Reviewer đối chiếu song song 2 bản (ví dụ các đoạn `eye=closed` `14–15` frame gần ngưỡng `16` frame hoặc điểm bên má khuất trên ca nghiêng), dựa vào bằng chứng từng frame trên video/ảnh để chốt một nhãn chuẩn cuối cùng theo `guideline dms-lab-v1.1`, không tự suy đoán hay lấy trung bình cơ học.

---

## 5. Quyết định QC & kế hoạch khắc phục

Từ `qc/qc_summary.json` (chạy qua `python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json`):
- **Quyết định cả vòng `before` và `after`:** **`Hold`**
- **Lý do định lượng:**
  1. `reference_ok = false` và `coverage_ok = false`: mới chuẩn hóa được `1/3` clip state (`480/1440` frame) và chưa hoàn tất phân xử bất đồng `c1` vs `c1-r2`.
  2. `critical_unresolved = 2` ở cả tầng `A_state_frames` và `B_events` (do `BAD_FRAME_MAP` ở `c1` và `c3`).
  3. `A_landmark_points` có lỗi hệ thống (`systemic = true`, `356/556 = 64.0%` điểm ở `group_id = 0` do thiếu box `face` và chưa gộp group).

**Hành động cần làm nếu mở lại đợt Rework:**
1. Xuất lại `c1` và `c3` ở mức **Task** (`Tasks → Actions → Export task dataset`, tắt `Save images`).
2. Bổ sung box `face` + gộp group (`G`) cho toàn bộ 4 ảnh `c1`, 4 ảnh `c3` và 3 ảnh `c1-r2`; bổ sung đủ 7 cụm skeleton cho 3 ảnh `c3`.
3. Rà lại các thuộc tính `unknown` và biên sự kiện (`start` / `end+1`) trên `c1` và `c3` rồi chạy lại `normalize` → `check` → `compare --intersect` → `qc`.

---

## 6. Hạn chế của dữ liệu và quy trình

1. **Giới hạn của dữ liệu tổng hợp:** 3 video và 9 ảnh anchor là dữ liệu tổng hợp (`synthetic_rgb`), không phản ánh nhiễu cảm biến hồng ngoại (NIR), ánh sáng chói ngược hay biến thiên sinh lý của người lái thật ngoài thực tế.
2. **Giới hạn của bộ kiểm tự động (`dms_lab check`):** Công cụ chỉ kiểm tra tính hợp lệ cấu trúc/schema/logic (`accuracy: not_evaluated`), không đo được độ chính xác ngữ nghĩa so với gold — ví dụ một box gán sai nhãn `mouth=talk` thành `closed` không vi phạm luật logic vẫn lọt qua checker nếu không có review thủ công và đo đồng thuận.
3. **Lỗi quy trình xuất dữ liệu trong nhóm:** Việc xuất nhầm ở mức **Job** trên CVAT UI thay vì mức **Task** làm gián đoạn chuỗi `normalize` và `compare --intersect`, cho thấy cần bắt buộc kiểm tra chạy `dms_lab normalize` cá nhân đạt `0 blocker` trước khi gom bài cho Data Engineer.

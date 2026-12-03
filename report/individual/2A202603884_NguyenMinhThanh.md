# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyễn Minh Thành
- MSSV: 2A202603884
- Lớp: K5 - L3/L4 - Track2
- Repo bài nộp: https://github.com/thanhhy98/K5-L3L4-Track2-DAY19-NguyenMinhThanh-2A202603884-Lakehouse-AI-Data
- Commit được nộp: cập nhật sau commit
- Python / hệ điều hành: Python 3.14.4; Linux
- Dependency: pytest 8.4.2, NumPy 2.5.4

## 2. Tóm tắt cách làm

Tôi hoàn thiện các hàm TODO trong `lab/src/template.py`. M1 tạo manifest và ghim snapshot v1 trước khi cập nhật v2. M2 so sánh direct-path read-only với ghi atomically qua catalog/CAS. M3 kiểm tra lifecycle logical delete, expire snapshot và orphan cleanup. M4 tái nhúng incremental theo khóa `(chunk_hash, model_id, dimension)`. M5 tạo 4 data file theo partition và kiểm tra pruning. M1, M3 và M4 đạt yêu cầu bắt buộc.

Các component được cung cấp mô phỏng khái niệm lakehouse bằng JSON/JSONL; engine không tạo bảng Iceberg hoặc Puffin chuẩn và embedder là DeterministicMrlEmbedder bằng hash, không tải model ngữ nghĩa.

## 3. Kết quả và bằng chứng

Các log chạy thật được lưu trong `../../lab/results/`.

### M1 — Time Travel và Run Manifest

M1 ghim snapshot v1 trong `run_manifest.json`, sau đó thay v2 bằng `replace_rows_by_key`. Đọc snapshot cũ trả nội dung COD `1.5%`, snapshot mới trả `2.0%`, và time-travel read không làm thay đổi current snapshot.

- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q`
- Bằng chứng: `../../lab/results/pytest-core.txt`
- Manifest: `../../lab/results/run_manifest.json`
- Code: `../../lab/src/template.py`

### M2 — Direct Path và Catalog

Direct path đọc đủ 8 dòng và cố ghi bị `PermissionError`. Ghi một chunk thứ 9 qua catalog tạo snapshot mới và đọc được 9 dòng.

- Lệnh: kiểm tra cùng autograder M2
- Bằng chứng: `../../lab/results/pytest-core.txt`
- Code: `../../lab/src/template.py`

### M3 — Delete-But-Still-There

Sau logical delete, chunk thu hồi không còn ở latest nhưng vẫn đọc được ở snapshot cũ và file vật lý còn tồn tại. Sau `expire_snapshots(keep_last=1)`, snapshot cũ không còn truy cập được; file vẫn còn trước orphan cleanup. Sau `remove_orphan_files()`, file thu hồi được xóa.

- Lệnh: kiểm tra cùng autograder M3
- Bằng chứng: `../../lab/results/pytest-core.txt`
- Code: `../../lab/src/template.py`

### M4 — Hash-Keyed Incremental Re-Embed

Kết quả embed:

- v1 64d: 8 lần gọi
- v2 64d: 2 lần gọi cho hai chunk đổi hash
- cutover 128d: 8 lần gọi
- Tổng: 18 hàng vector, có đồng thời 64d và 128d

- Bằng chứng: `../../lab/results/pytest-core.txt`
- Code: `../../lab/src/template.py`

### M5 — Partition Pruning

Bảng partitioned có 4 data file. Plan pruning giữ file `HN-CG` và loại ít nhất 2 file không phù hợp; trả đúng `CHUNK-COD-01A` và `CHUNK-COD-01B`.

- Bằng chứng: `../../lab/results/pytest-core.txt`
- Code: `../../lab/src/template.py`

### Stretch S1: v2→v3

Stretch được chạy và cả hai test đạt. Kết quả nâng metadata lên format-version 3, snapshot v2 có 8 dòng, snapshot v3 có 7 dòng, tạo sidecar Puffin deletion-vector mô phỏng và gắn `_row_id`.

- Bằng chứng: `../../lab/results/pytest-stretch.txt`
- Điểm bonus: +5 nếu được công nhận riêng ngoài 100 điểm core.

## 4. Quyết định kỹ thuật

Quyết định quan trọng nhất là dùng composite key `(chunk_hash, model_id, dimension)` thay vì cache chỉ theo chunk ID. Cách này cho phép tài liệu không đổi tái sử dụng vector, vector cũ và mới cùng tồn tại, đồng thời cutover sang 128d không ghi đè vector 64d. Trade-off là số hàng vector tăng do lưu nhiều cấu hình, nhưng đổi lại là truy hồi cũ và so sánh cutover được rõ ràng.

## 5. Khó khăn và cách xử lý

Lần đầu môi trường shell dùng `/usr/bin/python3.14` không thấy pytest dù pip hệ thống có ở virtual environment. Tôi kích hoạt `/home/look-pagoda/.venv/bin/activate` trước các lệnh test và thu log, giúp test dùng đúng pytest và NumPy.

## 6. Tự đánh giá và sử dụng AI

Các 5 core milestone đều đạt trên `pytest-core.txt`; edge/FROZEN tests cũng đạt. Stretch đạt cả 2 test riêng. Tôi đã tự kiểm chứng bằng smoke runner, core tests, edge tests, frozen check và smoke output.

AI được dùng để phân tích contract hàm, triển khai TODO trong template.py và tổ chức lệnh kiểm thử/log. Tôi kiểm tra code và kết quả test; không sửa engine, test, dữ liệu hoặc frozen manifest.

## 7. Tài liệu tham khảo

- `README.md`
- `docs/exercises.md`
- `docs/student_guide.md`
- `docs/RUBRIC.md`
- `docs/SUBMISSION.md`
- Mã nguồn `lab/src/lakehouse_engine.py` trong repo đề bài

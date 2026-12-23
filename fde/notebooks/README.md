# Notebook thực hành — Lộ trình 20 tuần Forward Deployed Engineer

Các notebook đi kèm [lộ trình FDE](../lo_trinh_fde_20_tuan.md).

## 1. Cài đặt (một lần)

Dự án dùng [uv](https://docs.astral.sh/uv/) để quản lý Python, package và môi trường ảo. File cấu hình là `pyproject.toml` trong thư mục `fde/` (thư mục cha của `notebooks/`). Môi trường này tách riêng với `math/`.

```bash
cd ai-roadmap/fde
uv sync                 # tạo .venv (Python 3.12) và cài thư viện theo uv.lock
```

Các thư viện đã khai báo: `numpy`, `matplotlib`, `ipykernel`, `jupyterlab`.

Thêm hoặc bớt thư viện:

```bash
uv add pandas           # thêm
uv remove pandas        # bớt
```

## 2. Mở notebook

**Cách A — VS Code:** mở thư mục `fde/`, mở file `.ipynb`, bấm **Select Kernel** → *Python Environments* → chọn `.venv (Python 3.12)` của `fde/`.

**Cách B — JupyterLab:**

```bash
cd ai-roadmap/fde
uv run jupyter lab notebooks/
```

## 3. Cách làm mỗi notebook

1. Chạy cell **⚙️ Thiết lập chung**. Cell này import thư viện, đặt seed `rng` và định nghĩa hàm tự chấm `check(name, got, expected)`.
2. Với mỗi phần: đọc giải thích bằng lời và ví dụ tính tay, chạy cell code minh hoạ.
3. Ở mỗi **✍️ Bài tập**: thay `None` bằng đáp án của bạn rồi chạy cell. ⏳ là chưa làm, ✅ là đúng, ❌ là cần sửa.
4. Đáp án nằm ở mục **Đáp án** cuối notebook. Hãy tự làm trước.

## 4. Danh sách notebook

| Notebook | Chủ đề | Dùng ở tuần FDE |
| :--- | :--- | :--- |
| [eval_math_101](eval_math_101.ipynb) | Toán cho eval: precision/recall, Bayes, kappa, khoảng tin cậy, quy tắc số 3, bootstrap, so sánh ghép cặp, temperature, perplexity | 1, 5, 6 |

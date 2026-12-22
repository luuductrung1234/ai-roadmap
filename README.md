# Học Toán Nền Tảng Cho AI — Lộ trình 24 tuần + Notebook thực hành

Repo này gồm hai phần:

1. **Lộ trình học** ([lo_trinh_toan_ai_24_tuan.md](lo_trinh_toan_ai_24_tuan.md)): Tuần 0 + 24 tuần, khoảng 18 giờ/tuần, chia thành 5 giai đoạn: Giải tích 1 biến → Đại số tuyến tính → Giải tích nhiều biến & Tối ưu → Xác suất, Thống kê & Lý thuyết thông tin → Dự án tổng kết. Mỗi buổi học có link tới video, bài Khan Academy hoặc trang sách cụ thể.
2. **Notebook thực hành** ([notebooks/](notebooks/)): 25 notebook Jupyter, mỗi notebook ứng với buổi **Chủ nhật (Python, 4h)** của một tuần. Các notebook có sẵn khung code để bạn tự cài đặt thuật toán từ lõi toán học.

---

## 1. Cấu trúc thư mục

```
learn-ai/
├── README.md                     # file này
├── lo_trinh_toan_ai_24_tuan.md   # lộ trình chính (bản hiện hành)
├── lo_trinh_toan_ai_20_tuan.md   # bản cũ, giữ để tham khảo
├── pyproject.toml                # khai báo Python version + thư viện (uv)
├── uv.lock                       # phiên bản chính xác của mọi thư viện (do uv sinh, không sửa tay)
├── .python-version               # Python 3.12
├── .gitignore
├── .venv/                        # môi trường ảo (uv tạo, không commit)
├── data/                         # dữ liệu tải thêm (không commit, trừ .gitkeep)
└── notebooks/
    ├── README.md                 # danh sách 25 notebook + chủ đề từng tuần
    ├── mylib.py                  # thư viện cá nhân: gom các hàm dùng lại giữa các tuần
    ├── week_00_khoi_dong_log_broadcasting.ipynb
    ├── week_01_limits_numerical_derivative.ipynb
    ├── …
    └── week_24_review_portfolio.ipynb
```

**Quy ước đặt tên notebook:** `week_XX_<chu_de>.ipynb`. Số tuần `XX` luôn có 2 chữ số, nên khi sắp xếp theo tên, các file đúng thứ tự từ tuần 0 tới 24.

---

## 2. Cấu trúc mỗi notebook

Mọi notebook có chung bố cục:

| Thành phần | Nội dung |
| :--- | :--- |
| **Tiêu đề** | `# Tuần XX — <tên tiếng Việt>`, kèm tên tiếng Anh in nghiêng; link về đúng tuần và đúng buổi Chủ nhật trong lộ trình. |
| **⚙️ Thiết lập chung** | Cell code đầu tiên: import thư viện của tuần, `%matplotlib inline`, seed cố định `rng = np.random.default_rng(42)`, cấu hình hình vẽ, và hàm tự chấm `check()`. |
| **Bài 1, 2, 3…** | Mỗi bài là một mục gồm: **(a)** ô Markdown nêu đề bài và phần *Toán* (công thức LaTeX); **(b)** ô code khung có chỗ `TODO` và `raise NotImplementedError`; **(c)** ô kiểm tra so kết quả của bạn với đáp án chuẩn (NumPy, SciPy, PyTorch hoặc scikit-learn). |
| **✍️ Ghi chú** | Một số bài có ô ghi chú để bạn tự giải thích hiện tượng quan sát được. |
| **📝 Ghi chú & tự kiểm tra** | Ô cuối: câu hỏi ôn tập của tuần và chỗ để viết 3–5 dòng kết luận. |

**Hàm tự chấm `check`:**

```python
check("tên phép kiểm tra", got, expected, atol=1e-6, rtol=1e-5)
# ✅ tên phép kiểm tra   → kết quả của bạn ≈ đáp án
# ❌ tên phép kiểm tra   → cần sửa
```

Dữ liệu phụ (giá nhà giả lập, XOR, spiral, ảnh mẫu, corpus spam nhỏ…) đã được viết sẵn trong notebook. Bạn chỉ cần tập trung vào phần toán và thuật toán.

---

## 3. Hướng dẫn sử dụng

### 3.1. Cài đặt lần đầu

Yêu cầu: đã cài [uv](https://docs.astral.sh/uv/getting-started/installation/). Bạn không cần tự cài Python vì uv sẽ tải Python 3.12 nếu máy chưa có.

```bash
cd ~/Downloads/learn-ai
uv sync
```

Lệnh `uv sync` tạo `.venv/` và cài đúng các phiên bản ghi trong `uv.lock`. Lần đầu mất vài phút (PyTorch khá nặng), dung lượng khoảng 1.1 GB.

### 3.2. Mở notebook

**Cách A: VS Code (khuyên dùng)**

1. Mở thư mục `learn-ai/` (*File → Open Folder*). Phải mở thư mục gốc để VS Code tìm thấy `.venv`.
2. Mở một file `.ipynb` trong `notebooks/`.
3. Bấm **Select Kernel** (góc trên bên phải) → *Python Environments* → chọn **`.venv (Python 3.12)`**.

**Cách B: JupyterLab**

```bash
cd ~/Downloads/learn-ai
uv run jupyter lab notebooks/
```

### 3.3. Quy trình mỗi Chủ nhật

1. Mở notebook của tuần, chạy cell **⚙️ Thiết lập chung**.
2. Với từng bài: đọc phần *Toán*, điền code vào chỗ `TODO`, **xóa dòng `raise NotImplementedError`**.
3. Chạy ô kiểm tra. Các dòng `check(...)` hoặc lệnh vẽ đang bị comment (`# ...`) thì bỏ comment khi đã làm xong phần tương ứng.
4. Viết kết luận ở ô cuối, rồi chạy lại toàn bộ (*Restart & Run All*) để chắc notebook chạy từ đầu tới cuối.
5. Đánh dấu `[x]` buổi Chủ nhật tương ứng trong [lộ trình](lo_trinh_toan_ai_24_tuan.md).

### 3.4. Dùng lại code giữa các tuần với `mylib.py`

Một số tuần cần code của tuần trước, ví dụ Tuần 13 dùng `num_grad` (Tuần 11), Tuần 16 dùng `MLP` (Tuần 13), Tuần 23 dùng `Adam` (Tuần 16). Khi một hàm đã chạy đúng, hãy chép nó vào [notebooks/mylib.py](notebooks/mylib.py), rồi trong notebook sau:

```python
%load_ext autoreload
%autoreload 2            # tự nạp lại mylib.py khi bạn sửa file
from mylib import num_grad, rel_error
```

`mylib.py` nằm cùng thư mục với notebook nên import được ngay.

### 3.5. Theo dõi tiến độ

Notebook [week_24_review_portfolio.ipynb](notebooks/week_24_review_portfolio.ipynb) có cell quét mọi notebook và báo còn bao nhiêu chỗ `TODO`. Bạn có thể chạy cell đó bất kỳ lúc nào để biết mình đã làm tới đâu.

---

## 4. Thêm hoặc bớt thư viện

Luôn dùng `uv` để `pyproject.toml` và `uv.lock` luôn khớp với `.venv`:

```bash
cd ~/Downloads/learn-ai
uv add seaborn              # thêm thư viện (ghi vào pyproject.toml + uv.lock, cài vào .venv)
uv add "jax>=0.4"           # thêm kèm ràng buộc phiên bản
uv remove seaborn           # gỡ thư viện
uv sync                     # đồng bộ lại .venv theo uv.lock (ví dụ sau khi git pull)
uv lock --upgrade           # nâng cấp toàn bộ lên phiên bản mới nhất hợp lệ, rồi chạy uv sync
uv pip list                 # xem các gói đang cài
```

Sau khi thêm thư viện, nếu notebook đang mở thì **khởi động lại kernel** (*Restart Kernel*) để import được thư viện mới.

Thư viện đã khai báo sẵn:

| Nhóm | Thư viện |
| :--- | :--- |
| Tính toán | `numpy`, `scipy`, `sympy`, `pandas` |
| Vẽ hình | `matplotlib`, `pillow` |
| ML / DL | `scikit-learn`, `torch` |
| Tối ưu | `cvxpy` |
| Jupyter | `jupyterlab`, `ipykernel`, `ipywidgets` |

---

## 5. Lưu ý

- **Đừng dùng `pip install` trực tiếp** (kể cả `!pip install` trong notebook). Gói cài kiểu đó không được ghi vào `pyproject.toml` và sẽ mất khi chạy `uv sync`. Hãy dùng `uv add`.
- **Luôn mở VS Code từ thư mục `learn-ai/`**. Nếu chỉ mở thư mục `notebooks/`, VS Code có thể không thấy `.venv` trong danh sách kernel.
- **Thư mục làm việc của notebook là `notebooks/`**. Đường dẫn tới dữ liệu vì thế có dạng `../data/...`.
- **Dữ liệu:** hầu hết sinh ngay trong notebook hoặc lấy từ `scikit-learn` (không cần mạng). Tuần 22 tự tải `names.txt` vào `data/`; nếu không có mạng thì dùng danh sách tên mẫu. Dữ liệu thêm (ví dụ SMS Spam cho Tuần 17) đặt vào `data/`.
- **Không commit `.venv/` và `data/`**: hai thư mục này đã có trong `.gitignore`. Cần commit `pyproject.toml` và `uv.lock` để máy khác chỉ cần chạy `uv sync` là có đúng môi trường.
- **Python 3.12–3.13** (khai báo `requires-python = ">=3.12,<3.14"`) để PyTorch có sẵn bản cài. Đừng đổi `.python-version` sang phiên bản mới hơn khi PyTorch chưa hỗ trợ.
- **Kết quả lặp lại được:** dùng `rng` có sẵn trong cell thiết lập (`rng.normal(...)`, `rng.uniform(...)`) thay cho `np.random.*`. Nếu chạy lại một cell nhiều lần, số ngẫu nhiên sẽ khác. Muốn ra đúng kết quả ban đầu thì chạy lại từ cell thiết lập.
- **Chỗ `None` trong code khung** (ví dụ `prod_p = None  # TODO`) là chỗ bạn cần thay bằng biểu thức đúng. Nếu chưa điền, các cell phía sau có thể báo `TypeError`; điều này là bình thường.
- **Không cần GPU:** mọi bài đều chạy nhanh trên CPU.
- **Trước khi đẩy lên GitHub:** nên *Restart & Run All* từng notebook để output hiển thị đúng. Nếu không muốn lưu output (hình ảnh) vào git, dùng *Clear All Outputs* trước khi commit.

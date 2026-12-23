# Lộ trình học AI — bắt đầu từ Toán nền tảng

Repo được tổ chức theo **lộ trình học AI gồm 8 chặng** (Python → xử lý dữ liệu → **Toán cho AI** → ML cổ điển → Deep Learning → CV & NLP → AI ứng dụng → triển khai; xem [Mục 6](#so-do-tu-duy)). Mỗi chặng nằm trong **một thư mục riêng ở gốc repo** và là một dự án `uv` riêng (có `pyproject.toml`, `uv.lock`, `.venv/` của nó), để thư viện của chặng này không làm hỏng chặng khác.

| Thư mục | Chặng | Nội dung |
| :--- | :--- | :--- |
| [math/](math/) | 3 · Toán cho AI | Lộ trình 24 tuần + 25 notebook thực hành |
| *(thêm dần)* | 1–2, 4–8 | Khi bắt đầu chặng mới, tạo thư mục mới cùng cấp với `math/` |

Thư mục `math/` gồm hai phần:

1. **Lộ trình học** ([math/lo_trinh_toan_ai_24_tuan.md](math/lo_trinh_toan_ai_24_tuan.md)): Tuần 0 + 24 tuần, khoảng 18 giờ/tuần, chia thành 5 giai đoạn: Giải tích 1 biến → Đại số tuyến tính → Giải tích nhiều biến & Tối ưu → Xác suất, Thống kê & Lý thuyết thông tin → Dự án tổng kết. Mỗi buổi học có link tới video, bài Khan Academy hoặc trang sách cụ thể.
2. **Notebook thực hành** ([math/notebooks/](math/notebooks/)): 25 notebook Jupyter, mỗi notebook ứng với buổi **Chủ nhật (Python, 4h)** của một tuần. Các notebook có sẵn khung code để bạn tự cài đặt thuật toán từ lõi toán học.

Mục 1–5 dưới đây hướng dẫn dùng thư mục `math/`.

---

## Mục lục

1. [Cấu trúc thư mục](#muc-1)
2. [Cấu trúc mỗi notebook](#muc-2)
3. [Hướng dẫn sử dụng](#muc-3)
4. [Thêm hoặc bớt thư viện](#muc-4)
5. [Lưu ý](#muc-5)
6. 🌳 [Sơ đồ tư duy: Toán ↔ Lộ trình AI theo kiểu "mượn thân treo lá"](#so-do-tu-duy): từng buổi học toán treo vào ứng dụng nào của ML, DL, LLM, Generative AI, RAG, AI Agent

---

<a id="muc-1"></a>
## 1. Cấu trúc thư mục

```
ai-roadmap/
├── README.md                         # file này: tổng quan repo + sơ đồ tư duy Toán ↔ AI
├── .gitignore                        # dùng chung cho mọi chặng: .venv/, data/, __pycache__…
└── math/                             # Chặng 3 · Toán cho AI (một dự án uv riêng)
    ├── lo_trinh_toan_ai_24_tuan.md   # lộ trình chính (bản hiện hành)
    ├── lo_trinh_toan_ai_20_tuan.md   # bản cũ, giữ để tham khảo
    ├── pyproject.toml                # khai báo Python version + thư viện (uv)
    ├── uv.lock                       # phiên bản chính xác của mọi thư viện (do uv sinh, không sửa tay)
    ├── .venv/                        # môi trường ảo (uv tạo khi chạy uv sync, không commit)
    ├── data/                         # dữ liệu tải thêm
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

<a id="muc-2"></a>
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

<a id="muc-3"></a>
## 3. Hướng dẫn sử dụng

### 3.1. Cài đặt lần đầu

Yêu cầu: đã cài [uv](https://docs.astral.sh/uv/getting-started/installation/). Bạn không cần tự cài Python vì uv sẽ tải Python 3.12 nếu máy chưa có.

```bash
cd ai-roadmap/math
uv sync
```

Lệnh `uv sync` (chạy trong `math/`) tạo `math/.venv/` và cài đúng các phiên bản ghi trong `uv.lock`. Lần đầu mất vài phút (PyTorch khá nặng), dung lượng khoảng 1.1 GB.

### 3.2. Mở notebook

**Cách A: VS Code (khuyên dùng)**

1. Mở thư mục `math/` (*File → Open Folder*). Phải mở đúng thư mục chứa `.venv` để VS Code tự tìm thấy môi trường. Nếu mở cả repo `ai-roadmap/`, hãy chọn kernel bằng đường dẫn `math/.venv/bin/python`.
2. Mở một file `.ipynb` trong `math/notebooks/`.
3. Bấm **Select Kernel** (góc trên bên phải) → *Python Environments* → chọn **`.venv (Python 3.12)`**.

**Cách B: JupyterLab**

```bash
cd ai-roadmap/math
uv run jupyter lab notebooks/
```

### 3.3. Quy trình mỗi Chủ nhật

1. Mở notebook của tuần, chạy cell **⚙️ Thiết lập chung**.
2. Với từng bài: đọc phần *Toán*, điền code vào chỗ `TODO`, **xóa dòng `raise NotImplementedError`**.
3. Chạy ô kiểm tra. Các dòng `check(...)` hoặc lệnh vẽ đang bị comment (`# ...`) thì bỏ comment khi đã làm xong phần tương ứng.
4. Viết kết luận ở ô cuối, rồi chạy lại toàn bộ (*Restart & Run All*) để chắc notebook chạy từ đầu tới cuối.
5. Đánh dấu `[x]` buổi Chủ nhật tương ứng trong [lộ trình](math/lo_trinh_toan_ai_24_tuan.md).

### 3.4. Dùng lại code giữa các tuần với `mylib.py`

Một số tuần cần code của tuần trước, ví dụ Tuần 13 dùng `num_grad` (Tuần 11), Tuần 16 dùng `MLP` (Tuần 13), Tuần 23 dùng `Adam` (Tuần 16). Khi một hàm đã chạy đúng, hãy chép nó vào [notebooks/mylib.py](math/notebooks/mylib.py), rồi trong notebook sau:

```python
%load_ext autoreload
%autoreload 2            # tự nạp lại mylib.py khi bạn sửa file
from mylib import num_grad, rel_error
```

`mylib.py` nằm cùng thư mục với notebook nên import được ngay.

### 3.5. Theo dõi tiến độ

Notebook [week_24_review_portfolio.ipynb](math/notebooks/week_24_review_portfolio.ipynb) có cell quét mọi notebook và báo còn bao nhiêu chỗ `TODO`. Bạn có thể chạy cell đó bất kỳ lúc nào để biết mình đã làm tới đâu.

---

<a id="muc-4"></a>
## 4. Thêm hoặc bớt thư viện

Luôn dùng `uv` để `pyproject.toml` và `uv.lock` luôn khớp với `.venv`:

```bash
cd ai-roadmap/math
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

<a id="muc-5"></a>
## 5. Lưu ý

- **Đừng dùng `pip install` trực tiếp** (kể cả `!pip install` trong notebook). Gói cài kiểu đó không được ghi vào `pyproject.toml` và sẽ mất khi chạy `uv sync`. Hãy dùng `uv add`.
- **Mở VS Code từ thư mục `math/`**. Nếu chỉ mở thư mục `math/notebooks/` hoặc mở cả repo, VS Code có thể không tự thấy `math/.venv` trong danh sách kernel; khi đó chọn kernel bằng đường dẫn `math/.venv/bin/python`.
- **Thư mục làm việc của notebook là `math/notebooks/`**. Đường dẫn tới dữ liệu vì thế có dạng `../data/...` (tức `math/data/`).
- **Dữ liệu:** hầu hết sinh ngay trong notebook hoặc lấy từ `scikit-learn` (không cần mạng). Tuần 22 tự tải `names.txt` vào `math/data/`; nếu không có mạng thì dùng danh sách tên mẫu. Dữ liệu thêm (ví dụ SMS Spam cho Tuần 17) đặt vào `math/data/`.
- **Không commit `.venv/` và `data/`**: hai thư mục này đã có trong [.gitignore](.gitignore) ở gốc repo. Cần commit `pyproject.toml` và `uv.lock` để máy khác chỉ cần chạy `uv sync` là có đúng môi trường.
- **Python 3.12–3.13** (khai báo `requires-python = ">=3.12,<3.14"`) để PyTorch có sẵn bản cài. Đừng đổi `.python-version` sang phiên bản mới hơn khi PyTorch chưa hỗ trợ.
- **Kết quả lặp lại được:** dùng `rng` có sẵn trong cell thiết lập (`rng.normal(...)`, `rng.uniform(...)`) thay cho `np.random.*`. Nếu chạy lại một cell nhiều lần, số ngẫu nhiên sẽ khác. Muốn ra đúng kết quả ban đầu thì chạy lại từ cell thiết lập.
- **Chỗ `None` trong code khung** (ví dụ `prod_p = None  # TODO`) là chỗ bạn cần thay bằng biểu thức đúng. Nếu chưa điền, các cell phía sau có thể báo `TypeError`; điều này là bình thường.
- **Không cần GPU:** mọi bài đều chạy nhanh trên CPU.
- **Trước khi đẩy lên GitHub:** nên *Restart & Run All* từng notebook để output hiển thị đúng. Nếu không muốn lưu output (hình ảnh) vào git, dùng *Clear All Outputs* trước khi commit.

---

<a id="so-do-tu-duy"></a>
## 6. Sơ đồ tư duy: Toán ↔ Lộ trình AI theo kiểu "mượn thân treo lá"

Mục này nối **từng buổi học toán** trong [lộ trình 24 tuần](math/lo_trinh_toan_ai_24_tuan.md) với **chỗ kiến thức đó được dùng** trong **lộ trình học AI 8 chặng** (Python → dữ liệu → toán → ML cổ điển → Deep Learning → CV & NLP → AI ứng dụng: API, RAG, Agent & MCP, LoRA, evaluation → triển khai).

| Mục | Nội dung | Dùng khi |
| :--- | :--- | :--- |
| [6.1](#y-tuong) | Ý tưởng "mượn thân treo lá" và ký hiệu | Đọc một lần |
| [6.2](#cay-tong-the) | Cây tổng thể: rễ, thân, cành (thứ tự học và các tuần phụ thuộc nhau) | Muốn thấy toàn cảnh 25 tuần |
| [6.3](#cau-noi) | Cầu nối: thân toán (chặng 3) → 7 chặng còn lại của lộ trình AI | Muốn biết môn toán nào nuôi chặng AI nào |
| [6.4](#canh-qua) | Cành → Quả: mỗi tuần cho ra ứng dụng AI nào | Đầu mỗi tuần |
| [6.5](#cay-tung-tuan) | Lá → Quả: chi tiết **từng buổi** (T2–T6, T7, CN) | Trước mỗi buổi học |
| [6.6](#tra-nguoc) | Tra ngược theo từng chặng: học AI gặp khái niệm X thì ôn lá nào | Khi đã sang học AI |
| [6.7](#nghe-va-du-an) | Hai hướng nghề (AI Engineer, ML Engineer) và 3 dự án portfolio: ưu tiên lá nào | Khi chọn hướng đi |

<a id="y-tuong"></a>
### 6.1. Ý tưởng "mượn thân treo lá"

Hình ảnh "mượn thân treo lá" gợi từ video [Cách Elon Musk học mọi thứ cực nhanh (kể cả khi mất gốc)](https://youtu.be/z3Av-Mabin4) của kênh Đồn Như Lời. Mục này hiểu hình ảnh đó theo lời khuyên Elon Musk [từng đưa ra trong một buổi hỏi đáp trên Reddit](https://www.businessinsider.in/elon-musk-just-gave-an-amazing-tip-on-how-to-learn-a-lot-quickly/articleshow/45784381.cms): hãy xem kiến thức như một **cây ngữ nghĩa (*semantic tree*)**. Phải nắm chắc **thân và các cành lớn** (nguyên lý nền tảng) trước khi đi vào **lá** (chi tiết); nếu không có thân, lá không có chỗ nào để treo. (Nội dung chi tiết của video chưa được đối chiếu; mục này chỉ dựa trên tiêu đề video và lời khuyên gốc của Musk.)

Mục này đọc lộ trình toán theo hình ảnh cái cây như sau (đây là cách repo ánh xạ, không phải trích nguyên văn video):

| Bộ phận cây | Trong lộ trình | Ví dụ |
| :--- | :--- | :--- |
| 🌱 **Rễ** | Tuần 0: hàm số, log, ký hiệu, NumPy | log ∏pᵢ = Σ log pᵢ |
| 🪵 **Thân** | 4 môn toán: Giải tích 1 biến · Đại số tuyến tính · Giải tích nhiều biến & Tối ưu · Xác suất, Thống kê & Lý thuyết thông tin | Đại số tuyến tính |
| 🌿 **Cành** | Một tuần học | Tuần 10: SVD & hạng thấp |
| 🍃 **Lá** | Một buổi học (T2–T6 lý thuyết, T7 bài tập tay, CN Python) | Tuần 10, buổi T4: định lý Eckart–Young |
| 🍎 **Quả** | Ứng dụng cụ thể trong AI mà lá đó nuôi | LoRA: fine-tune LLM bằng ma trận hạng thấp |

**Cách "mượn thân treo lá" khi học:**

1. **Trước mỗi buổi toán:** mở bảng của tuần đó ở [Mục 6.5](#cay-tung-tuan), đọc cột *Quả* để biết lá sắp học sẽ treo vào đâu trong AI. Học có đích đến thì nhớ lâu hơn.
2. **Khi đã sang học AI:** gặp khái niệm lạ (LoRA, RLHF, perplexity, reparameterization…) thì tra [Mục 6.6](#tra-nguoc). Bảng chỉ ra lá toán cần ôn, tức là **mượn thân toán đã có để treo kiến thức AI mới**.
3. **Thẻ Anki:** mỗi thẻ nên có một mặt "dùng ở đâu trong AI", lấy từ cột *Quả*.

**Ký hiệu dùng trong các bảng:**

* **Mức liên hệ:** 🟢 dùng trực tiếp · 🟡 nền tảng, gián tiếp · ⚪ ôn tập, cài đặt, luyện tay (không gắn quả riêng)
* **Mảng AI (kèm chặng tương ứng trong lộ trình 8 chặng):** 🐍 Python & dữ liệu (chặng 1–2) · 📊 ML cổ điển (chặng 4) · 🧠 Deep Learning (chặng 5) · 👁️ Thị giác máy tính (chặng 6) · 💬 NLP & Transformer (chặng 6) · 🤖 LLM: hiểu mô hình, gọi API, fine-tune LoRA (chặng 6–7) · 🔎 Embedding & RAG (chặng 7) · 🕹️ AI Agent & MCP (chặng 7; phần RL là mở rộng) · 🚀 Evaluation, triển khai & MLOps (chặng 7–8) · 🎨 Generative AI: VAE, diffusion, flow (mở rộng, ngoài 8 chặng)
* **Cách ghi buổi:** `6·T5` nghĩa là Tuần 6, buổi Thứ 5; `21·CN` nghĩa là Tuần 21, buổi Chủ nhật.

> [!NOTE]
> **Lộ trình AI 8 chặng** lấy từ video [Học AI từ con số 0: Lộ trình từ Python đến ứng dụng AI đầu tiên](https://www.youtube.com/watch?v=VMyShkRbG8k) (kênh Học Giải Thuật Cùng HPN), đối chiếu theo transcript của video:
>
> | Chặng | Nội dung trong video |
> | :--- | :--- |
> | 1 · Python cốt lõi | biến, rẽ nhánh, vòng lặp, hàm, list/dict, đọc ghi file, class; môi trường ảo, Git |
> | 2 · Xử lý dữ liệu | NumPy, Pandas, Matplotlib/Seaborn, SQL cơ bản |
> | **3 · Toán cho AI** | đại số tuyến tính, giải tích (đạo hàm, xuống dốc), xác suất & thống kê |
> | 4 · ML cổ điển | hồi quy, phân loại, phân cụm; cây quyết định, Random Forest, K-means, XGBoost/LightGBM; chia train/test, chấm điểm đúng cách (scikit-learn) |
> | 5 · Deep Learning | mạng nơ-ron, backpropagation, PyTorch |
> | 6 · CV & NLP | CNN; token, embedding, Transformer và attention |
> | 7 · AI ứng dụng | gọi API và ép trả JSON, RAG, AI Agent & MCP, fine-tune LoRA, evaluation |
> | 8 · Triển khai | FastAPI, Docker, MLOps (theo dõi chi phí, độ trễ, dữ liệu thay đổi) |
>
> **Chặng 3 chính là thân cây 24 tuần của repo này**; 7 chặng còn lại là nơi treo quả. Generative AI (VAE, diffusion) và học tăng cường (RL) không thành chặng riêng trong video nên được ghi là *mở rộng*.

> [!TIP]
> **Đi nhanh hay đi sâu?** Video khuyên chỉ cần 2–3 tuần để có trực giác toán (ví dụ qua 3Blue1Brown), còn công thức chi tiết thì tra khi gặp thuật toán. Cây này dùng được cho cả hai cách:
>
> * **Đi nhanh (theo video):** đọc các sơ đồ [6.2](#cay-tong-the) đến [6.4](#canh-qua) để có khung thân, rồi khi gặp khái niệm ở chặng 4–8 thì tra [6.6](#tra-nguoc) để treo đúng lá. Đây chính là "mượn thân treo lá".
> * **Đi sâu (theo lộ trình 24 tuần):** học lần lượt từng buổi ở [6.5](#cay-tung-tuan). Cách này hợp với hướng ML Engineer (xem [6.7](#nghe-va-du-an)).

> [!TIP]
> **Tương tác trên GitHub:** rê chuột vào sơ đồ Mermaid để hiện nút phóng to, thu nhỏ, kéo và xem toàn màn hình. Ở sơ đồ 6.2, bấm vào một tuần để mở tuần đó trong lộ trình (nếu trình hiển thị cho phép); link Markdown thường luôn có ngay dưới sơ đồ. Mỗi tuần ở Mục 6.5 là một khối thu gọn: bấm vào tiêu đề để mở.

<a id="cay-tong-the"></a>
### 6.2. Cây tổng thể: rễ → thân → cành

Đọc từ trái sang phải: rễ (Tuần 0) nuôi thân, thân lớn dần theo thứ tự học GĐ1 → GĐ5 (đường nâu), mỗi đoạn thân mọc ra các cành là các tuần.

```mermaid
flowchart LR
    R["🌱 RỄ · Tuần 0<br/>hàm số, log, Σ/∏, argmax, NumPy, broadcasting"]:::rootc
    G1["🪵 THÂN 1 · Giải tích 1 biến"]:::trunk
    G2["🪵 THÂN 2 · Đại số tuyến tính"]:::trunk
    G3["🪵 THÂN 3 · Giải tích nhiều biến & Tối ưu"]:::trunk
    G4["🪵 THÂN 4 · Xác suất, Thống kê & Thông tin"]:::trunk
    G5["🍎 NGỌN · Tổng hợp"]:::topc

    R --> G1 --> G2 --> G3 --> G4 --> G5
    linkStyle 0,1,2,3,4 stroke:#8d6e63,stroke-width:4px

    G1 --> W01["Tuần 1<br/>Giới hạn, đạo hàm"]:::branch
    G1 --> W02["Tuần 2<br/>Chain Rule"]:::branch
    G1 --> W03["Tuần 3<br/>Cực trị, lồi, GD"]:::branch
    G1 --> W04["Tuần 4<br/>Tích phân"]:::branch
    G1 --> W05["Tuần 5<br/>Taylor, Monte Carlo"]:::branch

    G2 --> W06["Tuần 6<br/>Vector, chuẩn, dot"]:::branch
    G2 --> W07["Tuần 7<br/>Ma trận, einsum"]:::branch
    G2 --> W08["Tuần 8<br/>Least squares, QR"]:::branch
    G2 --> W09["Tuần 9<br/>Trị riêng, PSD"]:::branch
    G2 --> W10["Tuần 10<br/>SVD, PCA, hạng thấp"]:::branch

    G3 --> W11["Tuần 11<br/>Gradient"]:::branch
    G3 --> W12["Tuần 12<br/>Jacobian, Matrix Calculus"]:::branch
    G3 --> W13["Tuần 13<br/>Backprop, Autodiff"]:::branch
    G3 --> W14["Tuần 14<br/>Hessian, Newton"]:::branch
    G3 --> W15["Tuần 15<br/>Tối ưu lồi, KKT"]:::branch
    G3 --> W16["Tuần 16<br/>Adam, tích phân bội"]:::branch

    G4 --> W17["Tuần 17<br/>Bayes"]:::branch
    G4 --> W18["Tuần 18<br/>Biến ngẫu nhiên, CLT"]:::branch
    G4 --> W19["Tuần 19<br/>Gaussian nhiều chiều"]:::branch
    G4 --> W20["Tuần 20<br/>MLE, MAP"]:::branch
    G4 --> W21["Tuần 21<br/>Ước lượng, lấy mẫu"]:::branch
    G4 --> W22["Tuần 22<br/>Entropy, KL"]:::branch

    G5 --> W23["Tuần 23<br/>Dự án Softmax Regression"]:::branch
    G5 --> W24["Tuần 24<br/>Tổng ôn, portfolio"]:::branch

    click W01 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w01" "Mở Tuần 1" _blank
    click W02 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w02" "Mở Tuần 2" _blank
    click W03 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w03" "Mở Tuần 3" _blank
    click W04 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w04" "Mở Tuần 4" _blank
    click W05 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w05" "Mở Tuần 5" _blank
    click W06 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w06" "Mở Tuần 6" _blank
    click W07 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w07" "Mở Tuần 7" _blank
    click W08 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w08" "Mở Tuần 8" _blank
    click W09 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w09" "Mở Tuần 9" _blank
    click W10 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w10" "Mở Tuần 10" _blank
    click W11 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w11" "Mở Tuần 11" _blank
    click W12 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w12" "Mở Tuần 12" _blank
    click W13 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w13" "Mở Tuần 13" _blank
    click W14 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w14" "Mở Tuần 14" _blank
    click W15 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w15" "Mở Tuần 15" _blank
    click W16 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w16" "Mở Tuần 16" _blank
    click W17 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w17" "Mở Tuần 17" _blank
    click W18 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w18" "Mở Tuần 18" _blank
    click W19 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w19" "Mở Tuần 19" _blank
    click W20 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w20" "Mở Tuần 20" _blank
    click W21 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w21" "Mở Tuần 21" _blank
    click W22 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w22" "Mở Tuần 22" _blank
    click W23 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w23" "Mở Tuần 23" _blank
    click W24 href "https://github.com/luuductrung1234/ai-roadmap/blob/main/math/lo_trinh_toan_ai_24_tuan.md#w24" "Mở Tuần 24" _blank

    classDef rootc fill:#8d6e63,stroke:#3e2723,color:#ffffff
    classDef trunk fill:#5d4037,stroke:#3e2723,color:#ffffff
    classDef topc fill:#c62828,stroke:#7f0000,color:#ffffff
    classDef branch fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20
```

**Các cành mượn nhau** (tuần sau dùng lại lá của tuần trước; để sơ đồ gọn nên các mối nối này được ghi ở bảng):

| Cành trước | Mượn sang | Lá được mượn |
| :--- | :--- | :--- |
| Tuần 2 · Chain Rule | Tuần 12 → Tuần 13 | Chain rule 1 biến → nhiều biến → backprop |
| Tuần 3 · GD 1 biến | Tuần 14, Tuần 16 | Gradient Descent → Momentum, Adam |
| Tuần 4–5 · tích phân, Monte Carlo | Tuần 18, Tuần 21 | Kỳ vọng là tích phân; ước lượng kỳ vọng bằng mẫu |
| Tuần 7 · định thức | Tuần 16 → Tuần 19 | Định thức Jacobian → đổi biến mật độ (normalizing flow) |
| Tuần 9 · dạng toàn phương, PSD | Tuần 14, Tuần 19 | Hessian; ma trận hiệp phương sai |
| Tuần 10 · SVD, PCA | Tuần 23 | PCA bằng SVD trong dự án cuối khóa |
| Tuần 11 · `num_grad` | Tuần 12, Tuần 13 | Gradient check |
| Tuần 13 · MLP | Tuần 16 | Huấn luyện MLP bằng optimizer tự viết |
| Tuần 15 · KKT, đối ngẫu | Tuần 23 | SVM đối ngẫu |
| Tuần 20 · MLE | Tuần 22 | Tối thiểu Cross-Entropy ⇔ MLE |
| Tuần 21 · bootstrap, A/B | Tuần 23 | Khoảng tin cậy và so sánh hai mô hình |

Mở nhanh từng tuần: [0](math/lo_trinh_toan_ai_24_tuan.md#w00) · [1](math/lo_trinh_toan_ai_24_tuan.md#w01) · [2](math/lo_trinh_toan_ai_24_tuan.md#w02) · [3](math/lo_trinh_toan_ai_24_tuan.md#w03) · [4](math/lo_trinh_toan_ai_24_tuan.md#w04) · [5](math/lo_trinh_toan_ai_24_tuan.md#w05) · [6](math/lo_trinh_toan_ai_24_tuan.md#w06) · [7](math/lo_trinh_toan_ai_24_tuan.md#w07) · [8](math/lo_trinh_toan_ai_24_tuan.md#w08) · [9](math/lo_trinh_toan_ai_24_tuan.md#w09) · [10](math/lo_trinh_toan_ai_24_tuan.md#w10) · [11](math/lo_trinh_toan_ai_24_tuan.md#w11) · [12](math/lo_trinh_toan_ai_24_tuan.md#w12) · [13](math/lo_trinh_toan_ai_24_tuan.md#w13) · [14](math/lo_trinh_toan_ai_24_tuan.md#w14) · [15](math/lo_trinh_toan_ai_24_tuan.md#w15) · [16](math/lo_trinh_toan_ai_24_tuan.md#w16) · [17](math/lo_trinh_toan_ai_24_tuan.md#w17) · [18](math/lo_trinh_toan_ai_24_tuan.md#w18) · [19](math/lo_trinh_toan_ai_24_tuan.md#w19) · [20](math/lo_trinh_toan_ai_24_tuan.md#w20) · [21](math/lo_trinh_toan_ai_24_tuan.md#w21) · [22](math/lo_trinh_toan_ai_24_tuan.md#w22) · [23](math/lo_trinh_toan_ai_24_tuan.md#w23) · [24](math/lo_trinh_toan_ai_24_tuan.md#w24)

<a id="cau-noi"></a>
### 6.3. Cầu nối: thân toán (chặng 3) → 7 chặng còn lại

Trong lộ trình 8 chặng, toán là chặng 3. Sơ đồ dưới đi theo đúng thứ tự 8 chặng (mũi tên liền); chặng 3 được vẽ thành thân cây 24 tuần, và các **mũi tên nét đứt** cho thấy thân đó nuôi những chặng nào, qua các tuần nào. Chi tiết từng môn toán nuôi từng kỹ năng nằm ở bảng ngay dưới sơ đồ.

```mermaid
flowchart TB
    S1["Chặng 1 · 🐍 Python cốt lõi<br/>biến, vòng lặp, hàm, list/dict, class · venv, Git"]:::data
    S2["Chặng 2 · 🐍 Xử lý dữ liệu<br/>NumPy, Pandas, biểu đồ, SQL"]:::data
    S3["📐 Chặng 3 · Toán cho AI = THÂN CÂY 24 tuần<br/>🌱 Tuần 0 · Giải tích 1 biến · Đại số tuyến tính<br/>Giải tích nhiều biến & Tối ưu · Xác suất, Thống kê & Thông tin"]:::trunk
    S4["Chặng 4 · 📊 ML cổ điển<br/>hồi quy, phân loại, phân cụm, XGBoost · chống học vẹt"]:::ml
    S5["Chặng 5 · 🧠 Deep Learning<br/>mạng nơ-ron, backprop, PyTorch"]:::dl
    S6["Chặng 6 · 👁️ CV & 💬 NLP<br/>CNN · token, embedding, Transformer"]:::nlp
    S7["Chặng 7 · 🤖 AI ứng dụng<br/>API & JSON · 🔎 RAG · 🕹️ Agent & MCP · LoRA · 🚀 Evaluation"]:::llm
    S8["Chặng 8 · 🚀 Triển khai<br/>FastAPI, Docker, MLOps"]:::evalc
    X["Mở rộng · 🎨 Generative AI, RL"]:::gen

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8

    S3 -.->|"Tuần 0, 6, 7, 18, 19"| S2
    S3 -.->|"Tuần 3, 5, 8–10, 12, 15, 17, 20–22"| S4
    S3 -.->|"Tuần 2, 3, 7–9, 11–16, 18, 20, 22"| S5
    S3 -.->|"Tuần 6, 7, 10, 11, 13, 17, 22"| S6
    S3 -.->|"Tuần 3, 4, 6, 10, 13, 15–18, 21, 22"| S7
    S3 -.->|"Tuần 18, 21, 22"| S8
    S3 -.->|"Tuần 5, 7, 9, 16, 19, 21, 22"| X

    linkStyle 0,1,2,3,4,5,6 stroke:#455a64,stroke-width:3px

    classDef trunk fill:#5d4037,stroke:#3e2723,color:#ffffff
    classDef data fill:#eceff1,stroke:#455a64,color:#263238
    classDef ml fill:#bbdefb,stroke:#1565c0,color:#0d47a1
    classDef dl fill:#e1bee7,stroke:#6a1b9a,color:#4a148c
    classDef nlp fill:#ffccbc,stroke:#bf360c,color:#3e2723
    classDef llm fill:#ffe0b2,stroke:#e65100,color:#4e2600
    classDef gen fill:#f8bbd0,stroke:#ad1457,color:#880e4f
    classDef evalc fill:#fff9c4,stroke:#f9a825,color:#4e342e
```

**Môn toán nào nuôi kỹ năng nào** (số trong ngoặc là tuần; Tuần 0 là rễ chung, Tuần 23–24 là dự án tổng hợp dùng lại tất cả):

| Chặng · kỹ năng | Giải tích 1 biến (T1–5) | Đại số tuyến tính (T6–10) | Giải tích nhiều biến & Tối ưu (T11–16) | Xác suất, Thống kê & Thông tin (T17–22) |
| :--- | :--- | :--- | :--- | :--- |
| **2 · Xử lý dữ liệu** | — | bảng dữ liệu là ma trận, broadcasting (6, 7) | — | thống kê mô tả, ngoại lai (18), tương quan (19) |
| **4 · ML cổ điển** | GD, hàm lồi (3); Taylor bậc 2 cho XGBoost (5) | hồi quy (8), kernel (9), PCA (10) | gradient của hồi quy (12), SVM/KKT, L1/L2 (15) | Naive Bayes (17), MLE/MAP (20), bias–variance, bootstrap (21), entropy cho cây (22) |
| **5 · Deep Learning** | chain rule (2), GD (3) | lớp Linear (7), khởi tạo trực giao (8), gradient bùng nổ (9) | Jacobian (12), backprop (13), momentum (14), Adam (16) | dropout, khởi tạo (18), loss đến từ MLE (20), cross-entropy (22) |
| **6 · CV (CNN)** | — | tích chập (6), ảnh là ma trận (7), nén ảnh (10) | adversarial example (11) | học tương phản, CLIP (22) |
| **6 · NLP & Transformer** | — | embedding (6), attention QKᵀ (7) | softmax (13) | xác suất token (17), cross-entropy, perplexity (22) |
| **7 · Gọi API, ép JSON** | — | — | softmax, temperature, chặn token sai (13) | log-prob, entropy khi sinh văn bản (22) |
| **7 · RAG** | — | cosine, top-k (6), giảm chiều (10) | — | học tương phản, InfoNCE (22) |
| **7 · Agent & MCP** | — | bộ nhớ vector (6) | chọn hành động bằng softmax (13) | Bayes (17), kỳ vọng (18) |
| **7 · Fine-tune LoRA** | learning rate warmup (3) | hạng thấp (10) | ràng buộc KL (15), AdamW (16) | REINFORCE (21), KL trong RLHF, distillation (22) |
| **7 · Evaluation** | AUC (4) | — | — | CLT (18), kiểm định, bootstrap CI, A/B (21), perplexity (22) |
| **8 · Triển khai & MLOps** | — | — | — | data drift: thống kê mô tả (18), kiểm định (21), KL (22) |
| **Mở rộng · GenAI, RL** | Gaussian, Monte Carlo (5) | định thức (7), spectral norm (9) | định thức Jacobian (16) | Gaussian nhiều chiều, flow (19), reparameterization, REINFORCE (21), KL (22) |

> [!IMPORTANT]
> **Về chặng 7 và 8:** phần lớn kỹ năng ở đây (gọi API, ép trả JSON, gọi công cụ, chuẩn MCP, điều phối nhiều bước, FastAPI, Docker) là **kỹ thuật phần mềm**, không phải toán. Toán vào agent qua các điểm: truy xuất bộ nhớ (cosine), chọn hành động theo xác suất (softmax, temperature), cập nhật niềm tin (Bayes), học từ phản hồi (policy gradient, KL trong RLHF/PPO) và **evaluation có khoảng tin cậy** (bootstrap, A/B: chỉ duyệt thay đổi khi điểm tăng *đáng kể*). Ở chặng 8, toán quay lại qua việc **phát hiện dữ liệu thay đổi** (data drift, ví dụ hành vi mua sắm dịp Tết khác ngày thường): so sánh phân phối bằng kiểm định và KL. Phần nền của RL như chuỗi Markov, MDP và phương trình Bellman **nằm ngoài 24 tuần**; xem [Mục 6 của lộ trình](math/lo_trinh_toan_ai_24_tuan.md#muc-6) để học thêm khi cần.

<a id="canh-qua"></a>
### 6.4. Cành → Quả: mỗi tuần cho ra ứng dụng AI nào

Mỗi sơ đồ là một đoạn thân. Nút xanh lá là **cành** (tuần học); các nút màu là **quả** (ứng dụng AI), tô màu theo mảng như [chú giải ở 6.1](#y-tuong).

#### 🌱 Rễ + 🪵 Thân 1: Giải tích 1 biến (Tuần 0–5)

```mermaid
flowchart LR
    W00["🌱 Tuần 0<br/>log, Σ/∏, broadcasting"]:::branch
    W01["Tuần 1<br/>giới hạn, đạo hàm"]:::branch
    W02["Tuần 2<br/>Chain Rule, σ′, tanh′"]:::branch
    W03["Tuần 3<br/>cực trị, lồi, GD, Newton"]:::branch
    W04["Tuần 4<br/>tích phân, định lý cơ bản"]:::branch
    W05["Tuần 5<br/>tích phân suy rộng, Taylor, Monte Carlo"]:::branch

    W00 --> F1["📊 Log-likelihood, log-softmax<br/>chống underflow"]:::ml
    W00 --> F2["🐍 Tính theo batch"]:::data
    W00 --> F3["🔎 Ma trận khoảng cách<br/>k-NN, tìm kiếm vector"]:::rag
    W01 --> F4["🧠 Gradient check"]:::dl
    W01 --> F5["🤖 Sai số dấu phẩy động<br/>fp16, bf16"]:::llm
    W02 --> F6["🧠 Backpropagation, autograd"]:::dl
    W02 --> F7["🧠 Hàm kích hoạt<br/>vanishing gradient"]:::dl
    W03 --> F8["🧠 Gradient Descent<br/>learning rate, warmup"]:::dl
    W03 --> F9["📊 Loss lồi: cực tiểu địa phương<br/>cũng là toàn cục"]:::ml
    W04 --> F10["📊 CDF, kỳ vọng liên tục"]:::ml
    W04 --> F11["🚀 AUC bằng quy tắc hình thang"]:::evalc
    W05 --> F12["🎨 Chuẩn hóa Gaussian<br/>nhiễu của diffusion"]:::gen
    W05 --> F13["🧠 Xấp xỉ bậc 1, bậc 2<br/>nguồn gốc GD và Newton"]:::dl
    W05 --> F14["🕹️ Monte Carlo<br/>rollout, chạy agent nhiều lần"]:::agent
    W05 --> F15["📊 XGBoost, LightGBM<br/>Taylor bậc 2 của loss"]:::ml

    classDef branch fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20
    classDef data fill:#eceff1,stroke:#455a64,color:#263238
    classDef ml fill:#bbdefb,stroke:#1565c0,color:#0d47a1
    classDef dl fill:#e1bee7,stroke:#6a1b9a,color:#4a148c
    classDef llm fill:#ffe0b2,stroke:#e65100,color:#4e2600
    classDef gen fill:#f8bbd0,stroke:#ad1457,color:#880e4f
    classDef rag fill:#b2ebf2,stroke:#00838f,color:#004d40
    classDef agent fill:#ffcdd2,stroke:#c62828,color:#7f0000
    classDef evalc fill:#fff9c4,stroke:#f9a825,color:#4e342e
```

#### 🪵 Thân 2: Đại số tuyến tính (Tuần 6–10)

```mermaid
flowchart LR
    W06["Tuần 6<br/>vector, chuẩn, tích vô hướng"]:::branch
    W07["Tuần 7<br/>ma trận, biến đổi, einsum"]:::branch
    W08["Tuần 8<br/>4 không gian con, least squares, QR"]:::branch
    W09["Tuần 9<br/>trị riêng, PSD, dạng toàn phương"]:::branch
    W10["Tuần 10<br/>SVD, hạng thấp, PCA"]:::branch

    W06 --> F1["🔎 Embedding, cosine similarity<br/>RAG, bộ nhớ của agent"]:::rag
    W06 --> F2["🧠 Nơ-ron w·x + b"]:::dl
    W06 --> F3["📊 Regularization L1/L2"]:::ml
    W07 --> F4["🧠 Lớp Linear = Wx"]:::dl
    W07 --> F5["💬 Attention QKᵀ<br/>multi-head bằng einsum"]:::nlp
    W07 --> F6["👁️ Data augmentation<br/>xoay, lật ảnh"]:::cv
    W08 --> F7["📊 Hồi quy tuyến tính"]:::ml
    W08 --> F8["🐍 Chuẩn hóa đặc trưng<br/>ổn định số"]:::data
    W09 --> F9["📊 Ma trận hiệp phương sai<br/>kernel của SVM"]:::ml
    W09 --> F10["🧠 Gradient bùng nổ/biến mất<br/>trong RNN"]:::dl
    W09 --> F11["🎨 Spectral normalization<br/>trong GAN"]:::gen
    W10 --> F12["🤖 LoRA: ΔW ≈ BA"]:::llm
    W10 --> F13["📊 PCA, giảm chiều"]:::ml
    W10 --> F14["👁️ Nén ảnh"]:::cv
    W10 --> F15["🔎 Matrix factorization<br/>hệ gợi ý"]:::rag

    classDef branch fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20
    classDef data fill:#eceff1,stroke:#455a64,color:#263238
    classDef ml fill:#bbdefb,stroke:#1565c0,color:#0d47a1
    classDef dl fill:#e1bee7,stroke:#6a1b9a,color:#4a148c
    classDef cv fill:#dcedc8,stroke:#558b2f,color:#33691e
    classDef nlp fill:#ffccbc,stroke:#bf360c,color:#3e2723
    classDef llm fill:#ffe0b2,stroke:#e65100,color:#4e2600
    classDef gen fill:#f8bbd0,stroke:#ad1457,color:#880e4f
    classDef rag fill:#b2ebf2,stroke:#00838f,color:#004d40
```

#### 🪵 Thân 3: Giải tích nhiều biến & Tối ưu (Tuần 11–16)

```mermaid
flowchart LR
    W11["Tuần 11<br/>đạo hàm riêng, gradient"]:::branch
    W12["Tuần 12<br/>Jacobian, giải tích ma trận"]:::branch
    W13["Tuần 13<br/>backprop, autodiff, softmax"]:::branch
    W14["Tuần 14<br/>Hessian, saddle, Newton"]:::branch
    W15["Tuần 15<br/>tối ưu lồi, KKT, đối ngẫu"]:::branch
    W16["Tuần 16<br/>Adam, tích phân bội"]:::branch

    W11 --> F1["🧠 Loss landscape, ∇θL"]:::dl
    W11 --> F2["👁️ Adversarial example<br/>FGSM"]:::cv
    W12 --> F3["🧠 Vector–Jacobian product<br/>lõi của autograd"]:::dl
    W12 --> F4["📊 Gradient của hồi quy tuyến tính"]:::ml
    W13 --> F5["🧠 Backprop, MLP từ đầu"]:::dl
    W13 --> F6["🤖 Softmax + Cross-Entropy<br/>đầu ra LLM, temperature"]:::llm
    W14 --> F7["🧠 Momentum, saddle point<br/>L-BFGS"]:::dl
    W15 --> F8["📊 SVM, kernel trick"]:::ml
    W15 --> F9["📊 Lasso, weight decay"]:::ml
    W15 --> F10["🕹️ Tối ưu policy có ràng buộc KL<br/>TRPO"]:::agent
    W16 --> F11["🤖 Adam/AdamW để train LLM"]:::llm
    W16 --> F12["🧠 Minibatch SGD"]:::dl
    W16 --> F13["🎨 Normalizing flow<br/>log-det Jacobian"]:::gen

    classDef branch fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20
    classDef ml fill:#bbdefb,stroke:#1565c0,color:#0d47a1
    classDef dl fill:#e1bee7,stroke:#6a1b9a,color:#4a148c
    classDef cv fill:#dcedc8,stroke:#558b2f,color:#33691e
    classDef llm fill:#ffe0b2,stroke:#e65100,color:#4e2600
    classDef gen fill:#f8bbd0,stroke:#ad1457,color:#880e4f
    classDef agent fill:#ffcdd2,stroke:#c62828,color:#7f0000
```

#### 🪵 Thân 4: Xác suất, Thống kê & Lý thuyết thông tin (Tuần 17–22)

```mermaid
flowchart LR
    W17["Tuần 17<br/>xác suất có điều kiện, Bayes"]:::branch
    W18["Tuần 18<br/>biến ngẫu nhiên, LLN, CLT"]:::branch
    W19["Tuần 19<br/>Gaussian nhiều chiều, đổi biến"]:::branch
    W20["Tuần 20<br/>MLE, MAP, họ mũ"]:::branch
    W21["Tuần 21<br/>ước lượng, kiểm định, lấy mẫu"]:::branch
    W22["Tuần 22<br/>entropy, cross-entropy, KL"]:::branch

    W17 --> F1["🤖 LLM = p(token tiếp theo ∣ ngữ cảnh)"]:::llm
    W17 --> F2["💬 Naive Bayes lọc spam"]:::nlp
    W17 --> F3["🕹️ Agent cập nhật niềm tin"]:::agent
    W18 --> F4["🧠 Dropout, khởi tạo trọng số"]:::dl
    W18 --> F5["🕹️ Reward kỳ vọng"]:::agent
    W18 --> F6["🚀 Sai số chuẩn khi đánh giá"]:::evalc
    W19 --> F7["🎨 VAE, GMM, Gaussian Process"]:::gen
    W19 --> F8["🎨 Normalizing flow"]:::gen
    W19 --> F9["🕹️ Hàm giá trị V(s)"]:::agent
    W20 --> F10["📊 MSE và CE sinh ra từ MLE"]:::ml
    W20 --> F11["📊 Regularization = prior"]:::ml
    W20 --> F12["🕹️ Thompson sampling<br/>khám phá và khai thác"]:::agent
    W21 --> F13["📊 Bias–variance, overfitting"]:::ml
    W21 --> F14["🚀 A/B test, bootstrap CI<br/>benchmark LLM, agent"]:::evalc
    W21 --> F15["🎨 Reparameterization trick"]:::gen
    W21 --> F16["🕹️ REINFORCE, importance ratio<br/>PPO, RLHF"]:::agent
    W22 --> F17["🤖 Loss CE và perplexity của LLM"]:::llm
    W22 --> F18["🤖 KL penalty trong RLHF<br/>distillation"]:::llm
    W22 --> F19["👁️ Học tương phản, CLIP"]:::cv
    W22 --> F20["📊 Information gain<br/>cây quyết định"]:::ml
    W18 --> F21["🐍 Phát hiện ngoại lai<br/>khi làm sạch dữ liệu"]:::data
    W22 --> F22["🚀 Phát hiện data drift<br/>MLOps"]:::evalc

    classDef branch fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20
    classDef ml fill:#bbdefb,stroke:#1565c0,color:#0d47a1
    classDef dl fill:#e1bee7,stroke:#6a1b9a,color:#4a148c
    classDef cv fill:#dcedc8,stroke:#558b2f,color:#33691e
    classDef nlp fill:#ffccbc,stroke:#bf360c,color:#3e2723
    classDef llm fill:#ffe0b2,stroke:#e65100,color:#4e2600
    classDef gen fill:#f8bbd0,stroke:#ad1457,color:#880e4f
    classDef agent fill:#ffcdd2,stroke:#c62828,color:#7f0000
    classDef evalc fill:#fff9c4,stroke:#f9a825,color:#4e342e
    classDef data fill:#eceff1,stroke:#455a64,color:#263238
```

#### 🍎 Ngọn: Tổng hợp (Tuần 23–24)

Dự án cuối khóa **mượn lá của nhiều cành trước** để ra quả đầu tiên: một ứng dụng AI tự viết từ toán.

```mermaid
flowchart LR
    P10["Tuần 10 · PCA bằng SVD"]:::branch
    P13["Tuần 13 · softmax + CE ổn định số"]:::branch
    P16["Tuần 16 · Adam"]:::branch
    P20["Tuần 20 · L2 = MAP"]:::branch
    P21["Tuần 21 · bootstrap CI, A/B"]:::branch
    P15["Tuần 15 · KKT"]:::branch

    W23["🍎 Tuần 23<br/>Softmax Regression end-to-end"]:::topc
    W24["Tuần 24<br/>tổng ôn, portfolio"]:::topc

    P10 -.-> W23
    P13 -.-> W23
    P16 -.-> W23
    P20 -.-> W23
    P21 -.-> W23
    P15 -.->|"SVM đối ngẫu"| W23

    W23 --> F1["📊 Bộ phân loại hoàn chỉnh<br/>dữ liệu → mô hình → đánh giá"]:::ml
    W23 --> F2["🎨 GMM-EM: biến ẩn → VAE"]:::gen
    W23 --> F3["🚀 So sánh hai mô hình<br/>bằng permutation test"]:::evalc
    W24 --> F4["🚀 Portfolio 25 notebook"]:::evalc
    W24 --> F5["🧭 Chọn chặng AI tiếp theo<br/>ML, DL hoặc RL"]:::data

    classDef branch fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20
    classDef topc fill:#c62828,stroke:#7f0000,color:#ffffff
    classDef data fill:#eceff1,stroke:#455a64,color:#263238
    classDef ml fill:#bbdefb,stroke:#1565c0,color:#0d47a1
    classDef gen fill:#f8bbd0,stroke:#ad1457,color:#880e4f
    classDef evalc fill:#fff9c4,stroke:#f9a825,color:#4e342e
```

<a id="cay-tung-tuan"></a>
### 6.5. Lá → Quả: chi tiết từng buổi

Mỗi tuần là một cành. Bấm vào tiêu đề để mở; bấm vào tên buổi để mở lộ trình: T2–T6 mở khối lý thuyết của tuần, T7 và CN mở đúng khối bài tập tay và Python.

#### 🌱 Rễ — Tuần 0: Khởi động

<details>
<summary><b>🌿 Tuần 0 — Khởi động: hàm số, log, ký hiệu, NumPy</b> · 🍎 log-likelihood, tính theo batch, tìm kiếm vector</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w00-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w00-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w00-cn) · 📓 [Notebook](math/notebooks/week_00_khoi_dong_log_broadcasting.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w00-lt) | Hàm số, hàm hợp, hàm ngược | Mạng nơ-ron là một hàm hợp nhiều lớp f₃(f₂(f₁(x))); hàm ngược là ý tưởng của normalizing flow | 🟡 🧠 🎨 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w00-lt) | Hàm mũ, log, quy tắc log(ab) = log a + log b | Log-likelihood, log-softmax, log-prob của từng token trong LLM; dò learning rate theo thang log | 🟢 📊 🤖 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w00-lt) | Ký hiệu Σ, ∏, tập hợp, ℝⁿ, argmax | Đọc được công thức trong paper; argmax là chọn lớp dự đoán, cũng là greedy decoding của LLM | 🟢 📊 🤖 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w00-lt) | Cài Python, Jupyter, NumPy: shape, indexing, slicing | Công cụ cho mọi chặng sau; tensor PyTorch dùng đúng cách đánh chỉ số này | ⚪ 🐍 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w00-lt) | Broadcasting | Tính theo batch, cộng bias cho cả batch, ma trận khoảng cách của k-NN và tìm kiếm vector | 🟢 🐍 🧠 🔎 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w00-t7) | Bài log/mũ, Σ/∏; chứng minh argmax f = argmax log f | Lý do mọi thư viện tối ưu log-likelihood thay cho likelihood | 🟡 📊 |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w00-cn) | Log-trick chống underflow; `pairwise_sq_dist` bằng broadcasting | Log-sum-exp trong softmax và Naive Bayes; khoảng cách cho k-NN, k-means, vector database | 🟢 📊 🔎 |

</details>

#### 🪵 Thân 1 — Giải tích 1 biến (Tuần 1–5)

<details>
<summary><b>🌿 Tuần 1 — Giới hạn & bản chất đạo hàm</b> · 🍎 gradient check, độ nhạy của loss</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w01-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w01-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w01-cn) · 📓 [Notebook](math/notebooks/week_01_limits_numerical_derivative.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w01-lt) | Bức tranh lớn của giải tích; đạo hàm tức thời | Đạo hàm là độ nhạy của loss theo tham số: ý tưởng chung của mọi thuật toán học bằng gradient | 🟡 🧠 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w01-lt) | Giới hạn, giới hạn một phía | Sigmoid bão hòa khi x → ±∞ nên gradient tiến về 0 (vanishing gradient); đạo hàm của ReLU có giới hạn trái/phải khác nhau tại 0 (0 và 1) | 🟡 🧠 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w01-lt) | Quy tắc giới hạn, liên tục, ε–δ | Điều kiện để loss khả vi; lý do hàm bậc thang (accuracy) không tối ưu trực tiếp bằng gradient được | 🟡 🧠 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w01-lt) | Định nghĩa đạo hàm, cát tuyến và tiếp tuyến | Đạo hàm số là cơ sở của gradient check khi tự viết layer | 🟢 🧠 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w01-lt) | Đạo hàm là một hàm số | Mỗi layer có một hàm `backward` riêng: đạo hàm được cài như một hàm | 🟡 🧠 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w01-t7) | OS1: giới hạn, đạo hàm theo định nghĩa, tiếp tuyến | Luyện phản xạ tính tay | ⚪ |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w01-cn) | `num_diff`, sai số theo h trên thang log-log | Gradient check với h ≈ 1e-5; hiểu sai số dấu phẩy động, nền để hiểu khi nào fp16/bf16 khi train LLM gây lỗi | 🟢 🧠 🤖 |

</details>

<details>
<summary><b>🌿 Tuần 2 — Quy tắc đạo hàm & Chain Rule</b> · 🍎 backpropagation, hàm kích hoạt</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w02-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w02-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w02-cn) · 📓 [Notebook](math/notebooks/week_02_chain_rule_backprop_1d.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w02-lt) | Trực quan quy tắc tích và Chain Rule | Lan truyền "thay đổi nhỏ" qua từng lớp: trực giác của backprop | 🟢 🧠 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w02-lt) | Quy tắc lũy thừa, tổng, tích, thương; số e | Đạo hàm của MSE; e^x là thành phần của softmax | 🟡 📊 🧠 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w02-lt) | **Chain Rule** d/dx f(g(x)) = f′(g(x))·g′(x) | Backpropagation và `autograd` của PyTorch | 🟢 🧠 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w02-lt) | Đạo hàm eˣ, ln x, sigmoid, tanh, softplus | Gradient của hàm kích hoạt; σ′ ≤ 0.25 gây vanishing gradient; các cổng (gate) của LSTM/GRU | 🟢 🧠 💬 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w02-lt) | Đạo hàm ẩn; xem trước backprop | Viết ∂C/∂w cho mạng 1 nơ-ron: phiên bản nhỏ nhất của backprop | 🟢 🧠 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w02-t7) | OS1: quy tắc đạo hàm, Chain Rule, exp/log | Đạo hàm hàm hợp 3 lớp bằng tay chính là backward của mạng 3 lớp | 🟡 🧠 |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w02-cn) | Backprop 1D so với `torch.autograd`, 100 bước GD | Vòng huấn luyện thu nhỏ: forward → loss → backward → update | 🟢 🧠 |

</details>

<details>
<summary><b>🌿 Tuần 3 — Ứng dụng đạo hàm: cực trị, lồi, Gradient Descent</b> · 🍎 Gradient Descent, learning rate, loss lồi</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w03-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w03-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w03-cn) · 📓 [Notebook](math/notebooks/week_03_gradient_descent_1d.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w03-lt) | Đạo hàm bậc cao; xấp xỉ tuyến tính | Tuyến tính hóa cục bộ: lý do bước GD phải nhỏ; giải thích mô hình bằng gradient (saliency map) | 🟡 🧠 👁️ |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w03-lt) | Cực trị địa phương/toàn cục, điểm tới hạn | Huấn luyện là đi tìm cực tiểu của loss | 🟢 📊 🧠 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w03-lt) | Đơn điệu, lồi/lõm, kiểm định đạo hàm bậc 2 | Loss lồi (hồi quy tuyến tính, logistic): mọi cực tiểu địa phương đều là toàn cục; loss của mạng sâu thì không lồi | 🟢 📊 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w03-lt) | Newton 1D; Gradient Descent trực quan | Gradient Descent: gốc của mọi optimizer (SGD, Adam…) | 🟢 📊 🧠 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w03-lt) | GD từng bước, learning rate | Chọn learning rate, lịch learning rate và warmup khi train/fine-tune LLM | 🟢 🧠 🤖 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w03-t7) | OS1: cực trị, lồi, Newton | Luyện tay | ⚪ |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w03-cn) | GD 1D với nhiều learning rate; kẹt gần x = 0; so với Newton | Thấy tận mắt: lr lớn thì phân kỳ, vùng phẳng làm GD bò chậm (phiên bản 1D của saddle point trong DL) | 🟢 🧠 |

</details>

<details>
<summary><b>🌿 Tuần 4 — Tích phân & định lý cơ bản của giải tích</b> · 🍎 CDF, kỳ vọng, AUC</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w04-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w04-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w04-cn) · 📓 [Notebook](math/notebooks/week_04_numerical_integration.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w04-lt) | Tích phân là diện tích tích lũy | CDF và xác suất của biến liên tục | 🟡 📊 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w04-lt) | Tổng Riemann, tích phân xác định | Kỳ vọng ≈ trung bình mẫu; rời rạc hóa thời gian liên tục (các bước của diffusion) | 🟡 📊 🎨 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w04-lt) | Định lý cơ bản của giải tích | PDF là đạo hàm của CDF | 🟡 📊 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w04-lt) | Đổi biến (u-substitution) | Mầm của công thức đổi biến mật độ (Tuần 19) dùng trong normalizing flow | 🟡 🎨 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w04-lt) | Tích phân từng phần | Tính E[X], Var[X] của phân phối liên tục | 🟡 📊 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w04-t7) | OS1/OS2: tích phân xác định, u-sub, từng phần | Luyện tay | ⚪ |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w04-cn) | Hình thang, Simpson; diện tích 95% dưới Gaussian | AUC của đường ROC được tính bằng quy tắc hình thang (`sklearn.metrics.auc`) | 🟢 🚀 📊 |

</details>

<details>
<summary><b>🌿 Tuần 5 — Tích phân suy rộng, Taylor, Monte Carlo</b> · 🍎 Gaussian, xấp xỉ bậc 2, Monte Carlo</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w05-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w05-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w05-cn) · 📓 [Notebook](math/notebooks/week_05_taylor_monte_carlo.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w05-lt) | Tích phân suy rộng, hội tụ/phân kỳ | Mật độ phải có ∫p = 1; kỳ vọng trên miền vô hạn | 🟡 📊 🎨 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w05-lt) | ∫e^(−x²) = √π: vì sao có π trong phân phối chuẩn | Hằng số chuẩn hóa của Gaussian: nhiễu trong diffusion, khởi tạo trọng số | 🟡 🎨 🧠 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w05-lt) | Chuỗi Taylor | Xấp xỉ loss bậc 1 sinh ra GD, bậc 2 sinh ra Newton; XGBoost/LightGBM dùng khai triển bậc 2 của loss (gradient và Hessian) | 🟢 🧠 📊 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w05-lt) | Maclaurin của eˣ, sin, cos, ln(1+x) | ln(1+x) ≈ x khi x nhỏ: lý do có `log1p` và softplus ổn định số | 🟡 🧠 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w05-lt) | 🏁 Ôn GĐ1 | — | ⚪ |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w05-t7) | OS2 §3.7, §6.3 + bài kiểm tra GĐ1 | — | ⚪ |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w05-cn) | Đa thức Taylor; Monte Carlo ước lượng π; E[X] bằng mẫu | Monte Carlo: ước lượng kỳ vọng bằng mẫu, sai số ~ 1/√N; dùng trong RL (rollout) và khi chạy agent nhiều lần để đánh giá | 🟢 🕹️ 🚀 |

</details>

#### 🪵 Thân 2 — Đại số tuyến tính (Tuần 6–10)

<details>
<summary><b>🌿 Tuần 6 — Vector, chuẩn, tích vô hướng</b> · 🍎 embedding, cosine similarity, RAG</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w06-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w06-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w06-cn) · 📓 [Notebook](math/notebooks/week_06_vectors_cosine_similarity.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w06-lt) | Vector (3 góc nhìn); tổ hợp tuyến tính, span, cơ sở | Mỗi mẫu dữ liệu là một vector đặc trưng; embedding của từ, ảnh, token | 🟢 📊 🔎 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w06-lt) | Span, độc lập tuyến tính | Đặc trưng dư thừa (đa cộng tuyến) trong hồi quy | 🟡 📊 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w06-lt) | Không gian vector, không gian con, cơ sở, hạng | Hạng của ma trận trọng số: mầm của LoRA (Tuần 10) | 🟡 🤖 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w06-lt) | Tích vô hướng là một phép chiếu | Nơ-ron tính w·x + b; điểm attention là q·k | 🟢 🧠 💬 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w06-lt) | Chuẩn L1, L2, L∞; góc; cosine similarity | Tìm kiếm ngữ nghĩa, RAG, bộ nhớ dài hạn của agent (cosine); regularization L1/L2; gradient clipping theo chuẩn | 🟢 🔎 🕹️ 🧠 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w06-t7) | MML Ch.2–3 + 15 bài tự luyện | Luyện tay | ⚪ |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w06-cn) | Gợi ý phim bằng cosine; ma trận khoảng cách bằng broadcasting | Hệ gợi ý, k-NN, truy xuất top-k trong vector database | 🟢 🔎 📊 |

</details>

<details>
<summary><b>🌿 Tuần 7 — Ma trận & phép biến đổi tuyến tính</b> · 🍎 lớp Linear, attention, augmentation</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w07-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w07-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w07-cn) · 📓 [Notebook](math/notebooks/week_07_matrices_transformations_einsum.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w07-lt) | Ma trận là phép biến đổi; nhân ma trận là hợp phép biến đổi | Lớp Linear là phép biến đổi Wx; mạng sâu là chuỗi phép biến đổi | 🟢 🧠 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w07-lt) | Ax: xoay, chiếu, co giãn | Data augmentation (xoay, lật ảnh); các phép chiếu Q, K, V trong attention | 🟢 👁️ 💬 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w07-lt) | Định thức, nghịch đảo, không gian cột/hạt nhân | Định thức là hệ số co giãn thể tích: log-det trong normalizing flow | 🟡 🎨 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w07-lt) | Chuyển vị, vết, tr(AB) = tr(BA) | Backward của lớp Linear dùng Wᵀ; mẹo vết để suy đạo hàm ma trận (Tuần 12) | 🟡 🧠 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w07-lt) | Ma trận không vuông, đổi cơ sở, `einsum` | `einsum` cho multi-head attention; đổi cơ sở là ý tưởng của PCA và whitening | 🟢 💬 🤖 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w07-t7) | Nhân, định thức, nghịch đảo 3×3; chứng minh tr(AB) = tr(BA) | Đẳng thức vết dùng lại ở Tuần 12 | 🟡 🧠 |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w07-cn) | Biến đổi ảnh bằng ma trận; attention QKᵀ theo batch bằng `einsum` | Augmentation trong CV; tính điểm attention như trong Transformer | 🟢 👁️ 💬 |

</details>

<details>
<summary><b>🌿 Tuần 8 — Hệ phương trình, 4 không gian con, bình phương tối thiểu</b> · 🍎 hồi quy tuyến tính, ổn định số</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w08-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w08-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w08-cn) · 📓 [Notebook](math/notebooks/week_08_least_squares_conditioning.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w08-lt) | Hệ phương trình, khử Gauss | Bài toán giải hệ tuyến tính nằm bên dưới `lstsq`, Ridge | 🟡 📊 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w08-lt) | C(A), N(A), hạng, 4 không gian con | Vì sao có vô số nghiệm khi số đặc trưng lớn hơn số mẫu (mô hình quá nhiều tham số) | 🟡 📊 🧠 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w08-lt) | Trực giao, chiếu lên không gian con | Hình học của hồi quy tuyến tính và PCA | 🟡 📊 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w08-lt) | **Bình phương tối thiểu** = chiếu y lên C(X); phương trình chuẩn | Hồi quy tuyến tính: mô hình ML đầu tiên | 🟢 📊 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w08-lt) | Ma trận trực giao, Gram–Schmidt, QR | Giải hồi quy ổn định số; khởi tạo trọng số trực giao (orthogonal init) | 🟢 📊 🧠 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w08-t7) | Khử Gauss, null space, chiếu, fit đường thẳng bằng tay | Hồi quy tuyến tính làm tay | 🟡 📊 |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w08-cn) | Hồi quy 3 cách (Normal Equation, `lstsq`, QR); ill-conditioning | Lý do thư viện dùng `lstsq`/QR và lý do phải chuẩn hóa đặc trưng (feature scaling) | 🟢 📊 🐍 |

</details>

<details>
<summary><b>🌿 Tuần 9 — Trị riêng, ma trận đối xứng, PSD</b> · 🍎 hiệp phương sai, Hessian, gradient bùng nổ</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w09-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w09-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w09-cn) · 📓 [Notebook](math/notebooks/week_09_eigen_quadratic_forms.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w09-lt) | Trị riêng, vector riêng: trục bất biến | PageRank, phân cụm phổ (spectral clustering) | 🟡 📊 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w09-lt) | Đa thức đặc trưng, không gian riêng | Tính tay để kiểm tra kết quả | ⚪ |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w09-lt) | Chéo hóa A = PDP⁻¹, lũy thừa ma trận | Aᵏ trong RNN: trị riêng > 1 làm gradient bùng nổ, < 1 làm gradient biến mất; chuỗi Markov hội tụ | 🟢 🧠 🕹️ |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w09-lt) | Định lý phổ A = QΛQᵀ; PD/PSD | Ma trận hiệp phương sai, ma trận kernel (Gram) của SVM | 🟢 📊 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w09-lt) | Dạng toàn phương xᵀAx; Cholesky | Cầu nối sang Hessian (Tuần 14); lấy mẫu Gaussian nhiều chiều qua Cholesky | 🟢 🧠 🎨 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w09-t7) | Trị riêng 2×2, 3×3; kiểm tra PD; Cholesky tay | Luyện tay | ⚪ |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w09-cn) | Power iteration; bề mặt xᵀAx; GD trên hàm bậc 2 với κ khác nhau | Spectral normalization trong GAN dùng power iteration; số điều kiện κ làm GD zig-zag | 🟢 🎨 🧠 |

</details>

<details>
<summary><b>🌿 Tuần 10 — SVD, hạng thấp, PCA</b> · 🍎 LoRA, PCA, nén ảnh</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w10-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w10-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w10-cn) · 📓 [Notebook](math/notebooks/week_10_svd_pca_lora.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w10-lt) | SVD A = UΣVᵀ: xoay, co giãn, xoay | Phân rã ma trận dữ liệu và ma trận trọng số | 🟡 📊 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w10-lt) | SVD rút gọn, tổng các ma trận hạng 1 | Matrix factorization cho hệ gợi ý; LSA (NLP cổ điển) | 🟢 🔎 💬 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w10-lt) | **Xấp xỉ hạng thấp (Eckart–Young)** | LoRA: fine-tune LLM bằng ΔW ≈ BA; nén mô hình | 🟢 🤖 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w10-lt) | Chuẩn ma trận, số điều kiện, giả nghịch đảo | Nghiệm `lstsq` là A⁺y; spectral norm; ổn định số khi train | 🟡 🧠 📊 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w10-lt) | PCA (phương sai cực đại); 🏁 ôn GĐ2 | Giảm chiều; vẽ embedding xuống 2D | 🟢 📊 🔎 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w10-t7) | SVD 2×2 tay, giả nghịch đảo + kiểm tra GĐ2 | — | ⚪ |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w10-cn) | Nén ảnh bằng SVD; PCA từ đầu; minh họa LoRA | Nén ảnh (CV), PCA trên `load_digits`, xấp xỉ ΔW với hạng r = 4, 8, … | 🟢 👁️ 📊 🤖 |

</details>

#### 🪵 Thân 3 — Giải tích nhiều biến & Tối ưu (Tuần 11–16)

<details>
<summary><b>🌿 Tuần 11 — Đạo hàm riêng & Gradient</b> · 🍎 loss landscape, ∇θL, adversarial example</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w11-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w11-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w11-cn) · 📓 [Notebook](math/notebooks/week_11_gradient_rosenbrock.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w11-lt) | Hàm nhiều biến, mặt cong 3D, đường đồng mức | Bề mặt loss (loss landscape) | 🟡 🧠 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w11-lt) | Đạo hàm riêng | ∂L/∂wᵢ: ảnh hưởng của từng tham số lên loss | 🟢 🧠 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w11-lt) | Gradient ∇f, đạo hàm có hướng | Hướng cập nhật của GD; adversarial example (FGSM lấy dấu của gradient theo ảnh đầu vào) | 🟢 🧠 👁️ |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w11-lt) | Gradient trong ngôn ngữ ML | Đọc ký hiệu ∇θL trong paper | 🟡 🧠 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w11-lt) | Mặt phẳng tiếp xúc; gradient vuông góc với đường đồng mức | Lý do GD đi vuông góc với đường đồng mức của loss | 🟡 🧠 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w11-t7) | OS3 §4.3–4.6 + MML Ch.5 | Luyện tay | ⚪ |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w11-cn) | Rosenbrock 3D, `quiver`, `num_grad` | `num_grad` dùng để gradient check ở mọi tuần sau | 🟢 🧠 |

</details>

<details>
<summary><b>🌿 Tuần 12 — Chain Rule nhiều biến, Jacobian, giải tích ma trận</b> · 🍎 autograd (VJP), gradient của lớp Linear</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w12-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w12-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w12-cn) · 📓 [Notebook](math/notebooks/week_12_matrix_calculus_gradcheck.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w12-lt) | Chain Rule nhiều biến | Backprop qua đồ thị có nhiều nhánh: gradient từ các nhánh được cộng lại (residual connection) | 🟢 🧠 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w12-lt) | Ma trận Jacobian | Vector–Jacobian product (VJP): phép toán lõi của autograd | 🟢 🧠 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w12-lt) | Gradient theo ma trận | ∂L/∂W của lớp Linear | 🟢 🧠 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w12-lt) | Giải tích ma trận cho DL; Jacobian của phép toán từng phần tử | Backward của hàm kích hoạt từng phần tử (Jacobian đường chéo) | 🟢 🧠 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w12-lt) | Tự suy ra ∇(aᵀx), ∇(xᵀAx), ∇‖Xw − y‖², ∇tr(AB) | ∇‖Xw − y‖² chính là gradient của hồi quy tuyến tính | 🟢 📊 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w12-t7) | 12 bài suy ra đạo hàm ma trận + Khan Jacobian | Kỹ năng đọc paper có đạo hàm ma trận | 🟡 🧠 |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w12-cn) | Gradient dạng ma trận + gradient check với `torch.autograd` | Kiểm tra layer/op tự viết trong PyTorch | 🟢 🧠 |

</details>

<details>
<summary><b>🌿 Tuần 13 — Backprop & Autodiff</b> · 🍎 backprop, MLP, softmax + cross-entropy</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w13-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w13-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w13-cn) · 📓 [Notebook](math/notebooks/week_13_mlp_backprop_numpy.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w13-lt) | Backprop trực quan và bằng giải tích | Cách mọi mạng nơ-ron học | 🟢 🧠 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w13-lt) | Autodiff: đồ thị tính toán, forward/reverse mode | PyTorch/JAX autograd; vì sao một lần backward cho gradient của hàng tỷ tham số | 🟢 🧠 🤖 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w13-lt) | micrograd phần 1: lớp `Value`, backward thủ công | Tự viết một engine autograd thu nhỏ | 🟢 🧠 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w13-lt) | micrograd phần 2: topological sort, MLP, vòng lặp huấn luyện | Vòng huấn luyện chuẩn của Deep Learning | 🟢 🧠 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w13-lt) | Softmax, Cross-Entropy, ∂L/∂z = p − y; log-sum-exp | Lớp đầu ra của bộ phân loại và của LLM (xác suất token tiếp theo); temperature khi sinh văn bản và khi agent chọn hành động; ép LLM trả đúng JSON bằng cách chặn token sai trước softmax | 🟢 🤖 🧠 🕹️ |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w13-t7) | Suy ra backward cho Linear, ReLU, Sigmoid, Softmax + CE | Viết được layer mới khi đọc paper | 🟢 🧠 |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w13-cn) | MLP NumPy từ đầu (XOR, spiral) + gradient check + softmax ổn định số | Bộ phân loại phi tuyến đầu tiên; đường biên quyết định | 🟢 🧠 |

</details>

<details>
<summary><b>🌿 Tuần 14 — Hessian, saddle point, Newton</b> · 🍎 momentum, saddle point, phương pháp bậc 2</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w14-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w14-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w14-cn) · 📓 [Notebook](math/notebooks/week_14_hessian_newton_momentum.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w14-lt) | Hessian; Taylor bậc 2 nhiều biến | Độ cong của loss; learning rate ổn định tối đa ≈ 2/λ_max của Hessian | 🟡 🧠 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w14-lt) | Cực trị nhiều biến, điểm yên ngựa | Loss của mạng sâu có rất nhiều điểm yên ngựa | 🟢 🧠 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w14-lt) | Đạo hàm bậc cao, tuyến tính hóa (MML) | Nền cho phân tích hội tụ của optimizer | 🟡 🧠 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w14-lt) | GD nhiều chiều, momentum; κ của Hessian và zig-zag | Lý do dùng momentum; chuẩn hóa dữ liệu làm loss "tròn" hơn nên train nhanh hơn | 🟢 🧠 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w14-lt) | Newton nhiều biến x ← x − H⁻¹∇f | Phương pháp bậc 2 (L-BFGS); lý do DL không dùng Newton thuần (chi phí O(n³)) | 🟡 🧠 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w14-t7) | OS3 §4.7: Hessian, phân loại điểm tới hạn, một bước Newton | Luyện tay | ⚪ |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w14-cn) | GD vs Momentum vs Newton trên Rosenbrock và hàm bậc 2 có κ lớn | Chọn optimizer bằng thí nghiệm | 🟢 🧠 |

</details>

<details>
<summary><b>🌿 Tuần 15 — Tối ưu lồi, Lagrange, KKT, đối ngẫu</b> · 🍎 SVM, Lasso, tối ưu có ràng buộc</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w15-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w15-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w15-cn) · 📓 [Notebook](math/notebooks/week_15_convex_constrained_lasso.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w15-lt) | Tập lồi, hàm lồi | Hồi quy logistic, SVM là bài toán lồi: mọi cực tiểu địa phương đều là toàn cục | 🟢 📊 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w15-lt) | Điều kiện bậc 1, bậc 2 (H ⪰ 0); phép toán bảo toàn tính lồi | Chứng minh một loss là lồi | 🟡 📊 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w15-lt) | Nhân tử Lagrange | Bài toán có ràng buộc; cực đại entropy với ràng buộc cho ra softmax | 🟡 📊 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w15-lt) | Ràng buộc bất đẳng thức & KKT | Support vector của SVM (complementary slackness); TRPO tối ưu policy với ràng buộc KL | 🟢 📊 🕹️ |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w15-lt) | Đối ngẫu; L1 so với L2; subgradient | SVM đối ngẫu + kernel trick; Lasso chọn đặc trưng thưa; weight decay; subgradient của ReLU và L1 | 🟢 📊 🧠 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w15-t7) | Kiểm tra tính lồi, Lagrange, KKT, viết bài toán đối ngẫu | Viết đối ngẫu bằng tay chính là bước suy ra SVM đối ngẫu | 🟡 📊 |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w15-cn) | `scipy.optimize` có ràng buộc; quả cầu L1/L2; Ridge vs Lasso (ISTA) | Regularization path; chọn đặc trưng | 🟢 📊 |

</details>

<details>
<summary><b>🌿 Tuần 16 — Tuần đệm: optimizer, tích phân bội</b> · 🍎 Adam/AdamW, minibatch SGD, normalizing flow</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w16-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w16-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w16-cn) · 📓 [Notebook](math/notebooks/week_16_optimizers_sgd_adam.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w16-lt) | Momentum, RMSProp, Adam; bias correction | Optimizer mặc định để train DL và LLM (Adam/AdamW) | 🟢 🧠 🤖 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w16-lt) | So sánh optimizer; minibatch SGD là ước lượng gradient không chệch | Chọn batch size; train trên dữ liệu lớn | 🟢 🧠 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w16-lt) | Tích phân 2 lớp | Xác suất đồng thời, chuẩn hóa mật độ 2D | 🟡 📊 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w16-lt) | Đổi biến trong tích phân bội: \|det J\| là hệ số co giãn diện tích | Normalizing flow (log-det Jacobian) | 🟢 🎨 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w16-lt) | 🏁 Ôn GĐ3 | — | ⚪ |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w16-t7) | Bài kiểm tra GĐ3 + tích phân bội | — | ⚪ |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w16-cn) | Tự viết SGD, Momentum, RMSProp, Adam cho MLP Tuần 13 | So với `torch.optim.Adam`: hiểu bên trong optimizer bạn sẽ dùng hằng ngày | 🟢 🧠 |

</details>

#### 🪵 Thân 4 — Xác suất, Thống kê & Lý thuyết thông tin (Tuần 17–22)

<details>
<summary><b>🌿 Tuần 17 — Xác suất cơ bản & Bayes</b> · 🍎 LLM là mô hình xác suất có điều kiện, Naive Bayes</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w17-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w17-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w17-cn) · 📓 [Notebook](math/notebooks/week_17_naive_bayes_monty_hall.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w17-lt) | Không gian mẫu, biến cố; đếm (hoán vị, tổ hợp) | Ước lượng độ lớn không gian tìm kiếm (beam search, kế hoạch của agent) | 🟡 🕹️ |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w17-lt) | Tiên đề xác suất, không gian xác suất | Ngôn ngữ chung của mọi mô hình xác suất | 🟡 📊 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w17-lt) | Xác suất có điều kiện, độc lập | LLM là mô hình p(token tiếp theo ∣ ngữ cảnh); precision và recall là xác suất có điều kiện, cần khi dữ liệu lệch (ví dụ 5 giao dịch gian lận trên 1000) | 🟢 🤖 🚀 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w17-lt) | Xác suất toàn phần, **Bayes** (prior, likelihood, posterior) | Bộ phân loại Bayes; agent cập nhật niềm tin (belief) khi có quan sát mới | 🟢 📊 🕹️ |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w17-lt) | Quy tắc tích, độc lập có điều kiện; Naive Bayes | LLM tự hồi quy phân rã p(x₁…x_T) = ∏ p(x_t ∣ x_<t); Naive Bayes | 🟢 🤖 📊 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w17-t7) | BH Ch.1–2 + 15 bài Bayes | Phản xạ Bayes cần cho Naive Bayes và cho việc đọc kết quả xét nghiệm, bộ lọc spam | 🟡 📊 |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w17-cn) | Naive Bayes lọc spam (log-prob, Laplace smoothing); Monty Hall | Bộ lọc spam (NLP cổ điển); smoothing cũng dùng trong mô hình ngôn ngữ n-gram | 🟢 💬 📊 |

</details>

<details>
<summary><b>🌿 Tuần 18 — Biến ngẫu nhiên, kỳ vọng, LLN, CLT</b> · 🍎 dropout, khởi tạo, reward kỳ vọng, sai số đánh giá</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w18-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w18-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w18-cn) · 📓 [Notebook](math/notebooks/week_18_distributions_lln_clt.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w18-lt) | Biến ngẫu nhiên, PMF, CDF; Bernoulli, Binomial | Nhãn nhị phân; dropout là mặt nạ Bernoulli | 🟢 🧠 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w18-lt) | Kỳ vọng, tính tuyến tính, phương sai | Loss là kỳ vọng của sai số; agent tối đa reward kỳ vọng | 🟢 📊 🕹️ |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w18-lt) | Poisson; PDF; Uniform, Exponential | Khởi tạo trọng số Uniform (Xavier); mô hình hóa số sự kiện | 🟡 🧠 📊 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w18-lt) | Phân phối chuẩn, LOTUS E[g(X)] | Nhiễu Gaussian, khởi tạo He/Xavier; mọi loss viết dưới dạng E[g(X)] | 🟢 🧠 🎨 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w18-lt) | LLN, CLT | Gradient minibatch xấp xỉ gradient thật; sai số chuẩn của accuracy khi đánh giá trên test set; trung bình, trung vị, phân vị để phát hiện ngoại lai khi làm sạch dữ liệu | 🟢 🧠 🚀 🐍 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w18-t7) | Tính E, Var cho 6 phân phối; BH Ch.3–5 | Loss kỳ vọng; phương sai dùng để chọn thang khởi tạo trọng số | 🟡 📊 |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w18-cn) | Mô phỏng phân phối, LLN, CLT với `scipy.stats` | Hiểu vì sao phải chạy nhiều lần (nhiều seed) khi đánh giá mô hình và agent | 🟢 🚀 |

</details>

<details>
<summary><b>🌿 Tuần 19 — Xác suất nhiều chiều, Gaussian nhiều chiều</b> · 🍎 VAE/GMM, normalizing flow, hàm giá trị</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w19-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w19-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w19-cn) · 📓 [Notebook](math/notebooks/week_19_multivariate_gaussian_flows.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w19-lt) | Phân phối đồng thời, biên, có điều kiện | Mô hình sinh p(x, y) và mô hình phân biệt p(y ∣ x); lấy biên theo biến ẩn | 🟢 📊 🎨 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w19-lt) | Hiệp phương sai, tương quan, Σ ⪰ 0 | PCA trên ma trận hiệp phương sai; đọc biểu đồ phân tán để thấy hai cột tương quan | 🟢 📊 🐍 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w19-lt) | Gaussian nhiều chiều: lấy biên, lấy điều kiện | Gaussian Process, GMM, không gian ẩn của VAE | 🟢 📊 🎨 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w19-lt) | Đổi biến cho mật độ; tích chập | Normalizing flow | 🟢 🎨 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w19-lt) | Kỳ vọng có điều kiện; luật Adam và luật Eve | Hàm giá trị V(s) = E[G ∣ s] trong RL; tách độ bất định của dự đoán | 🟡 🕹️ |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w19-t7) | Hiệp phương sai tay, chứng minh PSD, Gaussian có điều kiện | Công thức Gaussian có điều kiện chính là công thức dự đoán của Gaussian Process | 🟡 📊 |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w19-cn) | Gaussian 2D, lấy mẫu qua Cholesky, p(x₁ ∣ x₂), flow 1D | Lấy mẫu từ không gian ẩn; flow 1D đầu tiên | 🟢 🎨 |

</details>

<details>
<summary><b>🌿 Tuần 20 — MLE, MAP & Bayes</b> · 🍎 nguồn gốc của MSE/CE, regularization = prior</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w20-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w20-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w20-cn) · 📓 [Notebook](math/notebooks/week_20_mle_map_bayesian.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w20-lt) | Xác suất và likelihood; MLE | Huấn luyện mô hình là tối đa likelihood | 🟢 📊 🧠 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w20-lt) | ERM; MLE và MAP trong ngôn ngữ ML | Khung chung của chữ "train" | 🟢 📊 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w20-lt) | MAP; Beta và tính liên hợp Beta–Bernoulli | Regularization chính là prior; Thompson sampling giúp agent/bandit cân bằng khám phá và khai thác | 🟢 📊 🕹️ |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w20-lt) | Họ mũ, thống kê đủ | Mô hình tuyến tính tổng quát: vì sao hồi quy dùng MSE, phân loại dùng CE | 🟡 📊 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w20-lt) | Hồi quy góc nhìn xác suất: Ridge = MAP; Logistic = MLE Bernoulli | MSE và Cross-Entropy đến từ đâu | 🟢 📊 🧠 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w20-t7) | Suy ra MLE Bernoulli/Gaussian/Poisson; MAP Gaussian ≡ L2 | Tự suy ra được vì sao dùng MSE, CE và weight decay L2 | 🟡 📊 |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w20-cn) | MLE bằng gradient ascent; hậu nghiệm Beta; hồi quy tuyến tính Bayes | Dự đoán kèm độ bất định | 🟢 📊 |

</details>

<details>
<summary><b>🌿 Tuần 21 — Thống kê ước lượng & lấy mẫu</b> · 🍎 A/B test, REINFORCE, reparameterization</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w21-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w21-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w21-cn) · 📓 [Notebook](math/notebooks/week_21_ab_test_bootstrap_sampling.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w21-lt) | Bias, variance; MSE = Var + Bias² | Overfitting/underfitting, chọn độ phức tạp mô hình | 🟢 📊 🧠 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w21-lt) | Kiểm định giả thuyết, p-value | Kiểm tra mô hình mới có tốt hơn thật hay chỉ do may: chỉ duyệt thay đổi khi điểm evaluation tăng đáng kể; phát hiện data drift khi vận hành | 🟢 🚀 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w21-lt) | Khoảng tin cậy, bootstrap, power | A/B testing; khoảng tin cậy cho điểm benchmark của LLM và agent; bootstrap là nền của bagging trong Random Forest | 🟢 🚀 🕹️ 📊 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w21-lt) | Bất đẳng thức Markov, Chebyshev, Jensen | Jensen chứng minh KL ≥ 0 và suy ra ELBO của VAE | 🟡 🎨 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w21-lt) | Monte Carlo, importance sampling, MCMC, reparameterization | Reparameterization trick (VAE, diffusion); tỷ số importance trong PPO (RLHF) và RL off-policy | 🟢 🎨 🕹️ 🤖 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w21-t7) | Chứng minh không chệch, n vs n−1, z-test A/B, Chebyshev | z-test dùng để so sánh accuracy của hai mô hình | 🟡 🚀 |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w21-cn) | A/B test, bootstrap CI, importance sampling, reparameterization vs REINFORCE | REINFORCE chính là policy gradient (RL, RLHF); đánh giá agent kèm khoảng tin cậy | 🟢 🕹️ 🚀 |

</details>

<details>
<summary><b>🌿 Tuần 22 — Lý thuyết thông tin</b> · 🍎 cross-entropy loss, perplexity, KL trong RLHF</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w22-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w22-cn) · 📓 [Notebook](math/notebooks/week_22_information_theory_bigram.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) | Thông tin, Entropy, Cross-Entropy, KL qua hình vẽ | Lý do Cross-Entropy là loss của bài toán phân loại | 🟢 📊 🧠 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) | Entropy → Cross-Entropy → KL | Information gain: tiêu chí chia nút của cây quyết định | 🟢 📊 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) | KL: bất đối xứng; KL thuận (mode-covering) và nghịch (mode-seeking) | KL penalty trong RLHF, knowledge distillation, VAE; đo độ lệch giữa dữ liệu train và dữ liệu thật (data drift) | 🟢 🤖 🎨 🚀 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) | Thông tin tương hỗ; chứng minh KL ≥ 0 | Chọn đặc trưng; học tương phản (InfoNCE, CLIP) cho embedding ảnh–văn bản | 🟢 🔎 👁️ |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) | CE là loss của LLM; perplexity = e^CE; MLE ↔ CE | Pretraining LLM; đánh giá mô hình ngôn ngữ bằng perplexity | 🟢 🤖 🚀 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w22-t7) | Tính H, CE, KL, MI tay; chứng minh KL ≥ 0 + kiểm tra GĐ4 | Tính tay loss CE của LLM và KL dùng trong distillation | 🟡 🤖 |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w22-cn) | Bigram LM theo ký tự với CE và perplexity; KL thuận vs nghịch | Mô hình ngôn ngữ đầu tiên (kiểu makemore); entropy của phân phối token khi sinh văn bản | 🟢 🤖 💬 |

</details>

#### 🍎 Ngọn — Tổng hợp (Tuần 23–24)

<details>
<summary><b>🌿 Tuần 23 — Tổng hợp: đọc MML Phần II & dự án cuối khóa</b> · 🍎 ứng dụng AI đầu tiên tự viết từ toán</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w23-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w23-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w23-cn) · 📓 [Notebook](math/notebooks/week_23_capstone_softmax_regression.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w23-lt) | Hồi quy tuyến tính hoàn chỉnh: MLE là phép chiếu | Nối ĐSTT với Xác suất trong một mô hình | 🟢 📊 |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w23-lt) | SVM nguyên thủy/đối ngẫu (KKT của Tuần 15) | Bộ phân loại lề cực đại, kernel | 🟢 📊 |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w23-lt) | PCA đầy đủ | Bước giảm chiều trong pipeline thật | 🟢 📊 |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w23-lt) | GMM & thuật toán EM (biến ẩn) | Phân cụm mềm; biến ẩn dẫn tới VAE | 🟢 📊 🎨 |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w23-lt) | Lên kế hoạch dự án: dữ liệu, chỉ số, thiết kế thí nghiệm | Thiết kế thí nghiệm ML như ngoài thực tế | 🟢 🚀 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w23-t7) | Gradient, Hessian của Logistic; gradient Softmax; phác thảo SVM đối ngẫu | Gradient Softmax là thứ được dùng để huấn luyện bộ phân loại ở buổi CN | 🟡 📊 |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w23-cn) | Softmax Regression end-to-end: PCA + Adam + L2 + bootstrap CI + A/B | **Ứng dụng AI đầu tiên** tự viết từ toán: dữ liệu → mô hình → huấn luyện → đánh giá | 🟢 🐍 📊 🚀 |

</details>

<details>
<summary><b>🌿 Tuần 24 — Tuần đệm, tổng ôn & thi cuối khóa</b> · 🍎 portfolio, chọn chặng AI tiếp theo</summary>

📖 [Lý thuyết T2–T6](math/lo_trinh_toan_ai_24_tuan.md#w24-lt) · ✍️ [Bài tập tay T7](math/lo_trinh_toan_ai_24_tuan.md#w24-t7) · 🐍 [Python CN](math/lo_trinh_toan_ai_24_tuan.md#w24-cn) · 📓 [Notebook](math/notebooks/week_24_review_portfolio.ipynb)

| Buổi | 🍃 Lá: kiến thức của buổi | 🍎 Quả: treo vào đâu trong AI | Mức · Mảng |
| :-: | :--- | :--- | :--- |
| [T2](math/lo_trinh_toan_ai_24_tuan.md#w24-lt) | Học bù / ôn GĐ1–2 | — | ⚪ |
| [T3](math/lo_trinh_toan_ai_24_tuan.md#w24-lt) | Ôn GĐ3: giải tích ma trận, backprop, tối ưu lồi | — | ⚪ |
| [T4](math/lo_trinh_toan_ai_24_tuan.md#w24-lt) | Ôn GĐ4: Gaussian nhiều chiều, MLE/MAP, KL | — | ⚪ |
| [T5](math/lo_trinh_toan_ai_24_tuan.md#w24-lt) | Ôn thẻ Anki hay quên | — | ⚪ |
| [T6](math/lo_trinh_toan_ai_24_tuan.md#w24-lt) | Chọn bước tiếp: ML cổ điển, Deep Learning hoặc RL | Chọn chặng AI tiếp theo; dùng [bảng tra ngược](#tra-nguoc) để biết cần ôn lá nào | 🟡 |
| [T7](math/lo_trinh_toan_ai_24_tuan.md#w24-t7) | 🏁 Thi cuối khóa trên giấy | — | ⚪ |
| [CN](math/lo_trinh_toan_ai_24_tuan.md#w24-cn) | Dọn repo, viết README tổng | Portfolio 25 notebook để xin việc hoặc làm nền cho dự án AI | ⚪ 🚀 |

</details>

<a id="tra-nguoc"></a>
### 6.6. Tra ngược theo từng chặng: học AI gặp khái niệm X thì mượn lá nào

Dùng khi đã sang học AI: tìm chặng đang học, tìm khái niệm ở cột giữa, rồi ôn đúng các lá ở cột phải. Mỗi link mở buổi lý thuyết, bài tập hoặc Python tương ứng.

| Chặng AI | Gặp khái niệm | Mượn lá toán |
| :--- | :--- | :--- |
| 🐍 **Chặng 1 · Python cốt lõi** | Cài Python, môi trường ảo, Jupyter | [0·T5](math/lo_trinh_toan_ai_24_tuan.md#w00-lt) |
|  | Biến, vòng lặp, hàm, list/dict, file, class; Git | Không cần lá toán riêng; phần Python của mỗi buổi CN là chỗ luyện |
| 🐍 **Chặng 2 · Xử lý dữ liệu** | NumPy: tính cả mảng một lúc, broadcasting | [0·T5–T6](math/lo_trinh_toan_ai_24_tuan.md#w00-lt), [0·CN](math/lo_trinh_toan_ai_24_tuan.md#w00-cn), [6·CN](math/lo_trinh_toan_ai_24_tuan.md#w06-cn) |
|  | Pandas: gom nhóm, tính trung bình, tổng | [18·T3](math/lo_trinh_toan_ai_24_tuan.md#w18-lt), [18·T6](math/lo_trinh_toan_ai_24_tuan.md#w18-lt) |
|  | Phát hiện ngoại lai, trung bình bị kéo lệch | [18·T5–T6](math/lo_trinh_toan_ai_24_tuan.md#w18-lt), [18·CN](math/lo_trinh_toan_ai_24_tuan.md#w18-cn) |
|  | Biểu đồ phân tán, hai cột tương quan | [19·T3](math/lo_trinh_toan_ai_24_tuan.md#w19-lt), [19·CN](math/lo_trinh_toan_ai_24_tuan.md#w19-cn) |
|  | Chuẩn hóa đặc trưng, ổn định số | [8·CN](math/lo_trinh_toan_ai_24_tuan.md#w08-cn), [10·T5](math/lo_trinh_toan_ai_24_tuan.md#w10-lt), [14·T5](math/lo_trinh_toan_ai_24_tuan.md#w14-lt) |
|  | SQL | Không cần lá toán riêng |
| 📐 **Chặng 3 · Toán cho AI** | Ảnh, ngôi nhà thành vector; nhiều mẫu thành ma trận | [6·T2](math/lo_trinh_toan_ai_24_tuan.md#w06-lt), [7·T2](math/lo_trinh_toan_ai_24_tuan.md#w07-lt) |
|  | Thung lũng hình bát: đạo hàm là cảm nhận độ dốc | [1·T5](math/lo_trinh_toan_ai_24_tuan.md#w01-lt), [3·T5–T6](math/lo_trinh_toan_ai_24_tuan.md#w03-lt), [11·T4](math/lo_trinh_toan_ai_24_tuan.md#w11-lt) |
|  | "85% là mèo, 15% là cáo": dự đoán là xác suất | [13·T6](math/lo_trinh_toan_ai_24_tuan.md#w13-lt), [17·T4](math/lo_trinh_toan_ai_24_tuan.md#w17-lt) |
|  | Toàn bộ chặng này | Chính là cây 24 tuần: đi nhanh qua [6.2](#cay-tong-the)–[6.4](#canh-qua), đi sâu qua [6.5](#cay-tung-tuan) |
| 📊 **Chặng 4 · ML cổ điển** | Hồi quy tuyến tính (dự đoán giá nhà) | [8·T5–T6](math/lo_trinh_toan_ai_24_tuan.md#w08-lt), [12·T6](math/lo_trinh_toan_ai_24_tuan.md#w12-lt), [20·T6](math/lo_trinh_toan_ai_24_tuan.md#w20-lt), [23·T2](math/lo_trinh_toan_ai_24_tuan.md#w23-lt) |
|  | Logistic regression, phân loại | [2·T5](math/lo_trinh_toan_ai_24_tuan.md#w02-lt), [13·T6](math/lo_trinh_toan_ai_24_tuan.md#w13-lt), [15·T2](math/lo_trinh_toan_ai_24_tuan.md#w15-lt), [20·T6](math/lo_trinh_toan_ai_24_tuan.md#w20-lt), [23·CN](math/lo_trinh_toan_ai_24_tuan.md#w23-cn) |
|  | Cây quyết định | [22·T3](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) |
|  | Random Forest (bagging) | [21·T4](math/lo_trinh_toan_ai_24_tuan.md#w21-lt), [22·T3](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) |
|  | XGBoost, LightGBM (gradient boosting) | [3·T5](math/lo_trinh_toan_ai_24_tuan.md#w03-lt), [5·T4](math/lo_trinh_toan_ai_24_tuan.md#w05-lt), [14·T2](math/lo_trinh_toan_ai_24_tuan.md#w14-lt), [22·T3](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) |
|  | K-means, phân cụm khách hàng | [0·CN](math/lo_trinh_toan_ai_24_tuan.md#w00-cn), [6·T6](math/lo_trinh_toan_ai_24_tuan.md#w06-lt), [6·CN](math/lo_trinh_toan_ai_24_tuan.md#w06-cn), [23·T5](math/lo_trinh_toan_ai_24_tuan.md#w23-lt) |
|  | SVM, kernel | [9·T5](math/lo_trinh_toan_ai_24_tuan.md#w09-lt), [15·T5–T6](math/lo_trinh_toan_ai_24_tuan.md#w15-lt), [23·T3](math/lo_trinh_toan_ai_24_tuan.md#w23-lt) |
|  | PCA, giảm chiều | [10·T6](math/lo_trinh_toan_ai_24_tuan.md#w10-lt), [10·CN](math/lo_trinh_toan_ai_24_tuan.md#w10-cn), [19·T3](math/lo_trinh_toan_ai_24_tuan.md#w19-lt), [23·T4](math/lo_trinh_toan_ai_24_tuan.md#w23-lt) |
|  | Naive Bayes (lọc thư rác, tin lừa đảo) | [17·T5–T6](math/lo_trinh_toan_ai_24_tuan.md#w17-lt), [17·CN](math/lo_trinh_toan_ai_24_tuan.md#w17-cn) |
|  | Học vẹt (overfitting), chia train/test, regularization | [15·T6](math/lo_trinh_toan_ai_24_tuan.md#w15-lt), [20·T4](math/lo_trinh_toan_ai_24_tuan.md#w20-lt), [21·T2](math/lo_trinh_toan_ai_24_tuan.md#w21-lt) |
|  | Accuracy đánh lừa khi dữ liệu lệch: precision, recall, AUC | [17·T4–T5](math/lo_trinh_toan_ai_24_tuan.md#w17-lt), [4·CN](math/lo_trinh_toan_ai_24_tuan.md#w04-cn) |
| 🧠 **Chặng 5 · Deep Learning (PyTorch)** | Mạng nơ-ron: nhiều hàng "núm vặn" xếp lớp | [0·T2](math/lo_trinh_toan_ai_24_tuan.md#w00-lt), [6·T5](math/lo_trinh_toan_ai_24_tuan.md#w06-lt), [7·T2](math/lo_trinh_toan_ai_24_tuan.md#w07-lt) |
|  | Đo sai lệch so với đáp án (loss) | [20·T6](math/lo_trinh_toan_ai_24_tuan.md#w20-lt), [22·T2](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) |
|  | Backpropagation | [2·T4](math/lo_trinh_toan_ai_24_tuan.md#w02-lt), [12·T2–T5](math/lo_trinh_toan_ai_24_tuan.md#w12-lt), [13·T2–T5](math/lo_trinh_toan_ai_24_tuan.md#w13-lt), [13·CN](math/lo_trinh_toan_ai_24_tuan.md#w13-cn) |
|  | PyTorch autograd | [2·CN](math/lo_trinh_toan_ai_24_tuan.md#w02-cn), [12·CN](math/lo_trinh_toan_ai_24_tuan.md#w12-cn), [13·T3](math/lo_trinh_toan_ai_24_tuan.md#w13-lt) |
|  | SGD, Momentum, Adam, learning rate | [3·T5–T6](math/lo_trinh_toan_ai_24_tuan.md#w03-lt), [14·T5](math/lo_trinh_toan_ai_24_tuan.md#w14-lt), [16·T2–T3](math/lo_trinh_toan_ai_24_tuan.md#w16-lt), [16·CN](math/lo_trinh_toan_ai_24_tuan.md#w16-cn) |
|  | Hàm kích hoạt, vanishing/exploding gradient | [1·T3](math/lo_trinh_toan_ai_24_tuan.md#w01-lt), [2·T5](math/lo_trinh_toan_ai_24_tuan.md#w02-lt), [9·T4](math/lo_trinh_toan_ai_24_tuan.md#w09-lt) |
|  | Khởi tạo ngẫu nhiên, dropout | [8·T6](math/lo_trinh_toan_ai_24_tuan.md#w08-lt), [18·T2](math/lo_trinh_toan_ai_24_tuan.md#w18-lt), [18·T5](math/lo_trinh_toan_ai_24_tuan.md#w18-lt) |
| 👁️ **Chặng 6 · Thị giác máy tính (CNN)** | Ảnh là bảng số độ sáng, augmentation | [7·T3](math/lo_trinh_toan_ai_24_tuan.md#w07-lt), [7·CN](math/lo_trinh_toan_ai_24_tuan.md#w07-cn) |
|  | CNN: "kính lúp" quét ảnh = tích vô hướng trượt | [6·T5](math/lo_trinh_toan_ai_24_tuan.md#w06-lt), [19·T5](math/lo_trinh_toan_ai_24_tuan.md#w19-lt) |
|  | Nén ảnh, hạng thấp | [10·CN](math/lo_trinh_toan_ai_24_tuan.md#w10-cn) |
|  | Adversarial example | [11·T4](math/lo_trinh_toan_ai_24_tuan.md#w11-lt) |
| 💬 **Chặng 6 · NLP & Transformer** | Token và xác suất token tiếp theo | [17·T4–T6](math/lo_trinh_toan_ai_24_tuan.md#w17-lt), [22·CN](math/lo_trinh_toan_ai_24_tuan.md#w22-cn) |
|  | Embedding: từ gần nghĩa nằm gần nhau (phở, bún, cơm) | [6·T2](math/lo_trinh_toan_ai_24_tuan.md#w06-lt), [6·T6](math/lo_trinh_toan_ai_24_tuan.md#w06-lt), [10·T3](math/lo_trinh_toan_ai_24_tuan.md#w10-lt) |
|  | Attention: từ "nó" nối mạnh nhất tới "con mèo" | [6·T5](math/lo_trinh_toan_ai_24_tuan.md#w06-lt), [7·T6](math/lo_trinh_toan_ai_24_tuan.md#w07-lt), [7·CN](math/lo_trinh_toan_ai_24_tuan.md#w07-cn), [13·T6](math/lo_trinh_toan_ai_24_tuan.md#w13-lt) |
|  | LayerNorm (trung bình, phương sai) | [18·T3](math/lo_trinh_toan_ai_24_tuan.md#w18-lt) |
|  | Cross-entropy, perplexity | [20·T6](math/lo_trinh_toan_ai_24_tuan.md#w20-lt), [22·T6](math/lo_trinh_toan_ai_24_tuan.md#w22-lt), [22·CN](math/lo_trinh_toan_ai_24_tuan.md#w22-cn) |
|  | Tự viết mô hình ngôn ngữ nhỏ (Karpathy *Zero to Hero*) | [13·T4–T5](math/lo_trinh_toan_ai_24_tuan.md#w13-lt), [22·CN](math/lo_trinh_toan_ai_24_tuan.md#w22-cn) |
| 🤖 **Chặng 7 · Gọi LLM qua API** | Temperature, greedy, top-k | [0·T4](math/lo_trinh_toan_ai_24_tuan.md#w00-lt), [13·T6](math/lo_trinh_toan_ai_24_tuan.md#w13-lt), [22·T2](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) |
|  | Ép trả đúng JSON (chặn token sai trước softmax) | [13·T6](math/lo_trinh_toan_ai_24_tuan.md#w13-lt) |
|  | Log-prob của token, độ tự tin của câu trả lời | [0·T3](math/lo_trinh_toan_ai_24_tuan.md#w00-lt), [22·T6](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) |
|  | Viết prompt, gọi API từ Python | Không cần lá toán riêng |
| 🔎 **Chặng 7 · RAG & vector database** | Cắt tài liệu, lưu "tọa độ ý nghĩa" (embedding) | [6·T2](math/lo_trinh_toan_ai_24_tuan.md#w06-lt), [6·T6](math/lo_trinh_toan_ai_24_tuan.md#w06-lt) |
|  | Tìm các đoạn liên quan nhất (cosine, top-k) | [0·CN](math/lo_trinh_toan_ai_24_tuan.md#w00-cn), [6·T6](math/lo_trinh_toan_ai_24_tuan.md#w06-lt), [6·CN](math/lo_trinh_toan_ai_24_tuan.md#w06-cn) |
|  | Huấn luyện embedding (contrastive, InfoNCE) | [13·T6](math/lo_trinh_toan_ai_24_tuan.md#w13-lt), [22·T5](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) |
|  | Giảm chiều, trực quan hóa embedding | [10·T6](math/lo_trinh_toan_ai_24_tuan.md#w10-lt) |
| 🕹️ **Chặng 7 · AI Agent & MCP** | Gọi công cụ, chuẩn MCP, điều phối nhiều bước | Không cần lá toán riêng (kỹ thuật phần mềm) |
|  | Bộ nhớ dài hạn (truy xuất bằng vector) | [6·T6](math/lo_trinh_toan_ai_24_tuan.md#w06-lt) |
|  | Chọn hành động theo xác suất | [13·T6](math/lo_trinh_toan_ai_24_tuan.md#w13-lt), [22·T2](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) |
|  | Cập nhật niềm tin, xử lý bất định | [17·T5](math/lo_trinh_toan_ai_24_tuan.md#w17-lt), [20·T4](math/lo_trinh_toan_ai_24_tuan.md#w20-lt) |
|  | Kiểm tra kết quả qua nhiều lần chạy | [5·CN](math/lo_trinh_toan_ai_24_tuan.md#w05-cn), [18·CN](math/lo_trinh_toan_ai_24_tuan.md#w18-cn) |
| 🤖 **Chặng 7 · Fine-tune LoRA** | LoRA: tinh chỉnh mà không train lại toàn bộ tham số | [6·T4](math/lo_trinh_toan_ai_24_tuan.md#w06-lt), [10·T4](math/lo_trinh_toan_ai_24_tuan.md#w10-lt), [10·CN](math/lo_trinh_toan_ai_24_tuan.md#w10-cn) |
|  | AdamW, learning rate warmup | [3·T6](math/lo_trinh_toan_ai_24_tuan.md#w03-lt), [16·T2](math/lo_trinh_toan_ai_24_tuan.md#w16-lt) |
|  | Huấn luyện fp16/bf16 | [1·CN](math/lo_trinh_toan_ai_24_tuan.md#w01-cn), [13·T6](math/lo_trinh_toan_ai_24_tuan.md#w13-lt) |
|  | RLHF, PPO, DPO | [15·T5](math/lo_trinh_toan_ai_24_tuan.md#w15-lt), [21·T6](math/lo_trinh_toan_ai_24_tuan.md#w21-lt), [21·CN](math/lo_trinh_toan_ai_24_tuan.md#w21-cn), [22·T4](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) |
|  | Knowledge distillation | [22·T4](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) |
| 🚀 **Chặng 7 · Evaluation** | Bộ câu hỏi test, chấm điểm tự động | [18·T6](math/lo_trinh_toan_ai_24_tuan.md#w18-lt), [18·CN](math/lo_trinh_toan_ai_24_tuan.md#w18-cn) |
|  | Chỉ duyệt khi điểm tăng *đáng kể* (kiểm định, p-value) | [21·T3](math/lo_trinh_toan_ai_24_tuan.md#w21-lt), [21·CN](math/lo_trinh_toan_ai_24_tuan.md#w21-cn) |
|  | Khoảng tin cậy cho điểm benchmark | [18·T6](math/lo_trinh_toan_ai_24_tuan.md#w18-lt), [21·T4](math/lo_trinh_toan_ai_24_tuan.md#w21-lt) |
|  | So sánh hai phiên bản (A/B, permutation test) | [21·T3–T4](math/lo_trinh_toan_ai_24_tuan.md#w21-lt), [21·CN](math/lo_trinh_toan_ai_24_tuan.md#w21-cn), [23·CN](math/lo_trinh_toan_ai_24_tuan.md#w23-cn) |
|  | Perplexity | [22·T6](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) |
|  | AUC, ROC | [4·CN](math/lo_trinh_toan_ai_24_tuan.md#w04-cn) |
| 🚀 **Chặng 8 · Triển khai & MLOps** | FastAPI, Docker | Không cần lá toán riêng (kỹ thuật phần mềm) |
|  | Theo dõi độ trễ, chi phí (trung vị, phân vị thay vì trung bình) | [18·T6](math/lo_trinh_toan_ai_24_tuan.md#w18-lt) |
|  | Data drift: dữ liệu dịp Tết khác ngày thường | [18·T6](math/lo_trinh_toan_ai_24_tuan.md#w18-lt), [21·T3](math/lo_trinh_toan_ai_24_tuan.md#w21-lt), [22·T4](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) |
| 🎨 **Mở rộng · Generative AI** | VAE, ELBO | [19·T4](math/lo_trinh_toan_ai_24_tuan.md#w19-lt), [21·T5–T6](math/lo_trinh_toan_ai_24_tuan.md#w21-lt), [22·T4](math/lo_trinh_toan_ai_24_tuan.md#w22-lt), [23·T5](math/lo_trinh_toan_ai_24_tuan.md#w23-lt) |
|  | Diffusion | [5·T3](math/lo_trinh_toan_ai_24_tuan.md#w05-lt), [18·T5](math/lo_trinh_toan_ai_24_tuan.md#w18-lt), [19·T4](math/lo_trinh_toan_ai_24_tuan.md#w19-lt), [21·T6](math/lo_trinh_toan_ai_24_tuan.md#w21-lt) |
|  | Normalizing flow | [7·T4](math/lo_trinh_toan_ai_24_tuan.md#w07-lt), [16·T5](math/lo_trinh_toan_ai_24_tuan.md#w16-lt), [19·T5](math/lo_trinh_toan_ai_24_tuan.md#w19-lt), [19·CN](math/lo_trinh_toan_ai_24_tuan.md#w19-cn) |
|  | GAN (spectral normalization) | [9·CN](math/lo_trinh_toan_ai_24_tuan.md#w09-cn), [10·T5](math/lo_trinh_toan_ai_24_tuan.md#w10-lt) |
| 🕹️ **Mở rộng · Học tăng cường (RL)** | Reward kỳ vọng, hàm giá trị | [5·CN](math/lo_trinh_toan_ai_24_tuan.md#w05-cn), [18·T3](math/lo_trinh_toan_ai_24_tuan.md#w18-lt), [19·T6](math/lo_trinh_toan_ai_24_tuan.md#w19-lt) |
|  | Policy gradient, PPO | [15·T5](math/lo_trinh_toan_ai_24_tuan.md#w15-lt), [21·T6](math/lo_trinh_toan_ai_24_tuan.md#w21-lt), [21·CN](math/lo_trinh_toan_ai_24_tuan.md#w21-cn), [22·T4](math/lo_trinh_toan_ai_24_tuan.md#w22-lt) |
|  | Khám phá và khai thác (bandit) | [20·T4](math/lo_trinh_toan_ai_24_tuan.md#w20-lt), [20·CN](math/lo_trinh_toan_ai_24_tuan.md#w20-cn) |
|  | MDP, Bellman, chuỗi Markov | Ngoài 24 tuần: [lộ trình Mục 6](math/lo_trinh_toan_ai_24_tuan.md#muc-6); nền ở [9·T4](math/lo_trinh_toan_ai_24_tuan.md#w09-lt), [19·T6](math/lo_trinh_toan_ai_24_tuan.md#w19-lt) |

<a id="nghe-va-du-an"></a>
### 6.7. Hai hướng nghề và 3 dự án portfolio: ưu tiên lá nào

Video chia người học AI thành hai hướng. Bốn chặng đầu (Python, dữ liệu, toán, ML cổ điển) giống nhau; khác nhau ở độ sâu toán cần mượn.

| Hướng | Công việc (theo video) | Lá toán nên ưu tiên |
| :--- | :--- | :--- |
| **AI Engineer** (kỹ sư ứng dụng AI) | Dùng mô hình lớn có sẵn, nối dữ liệu, công cụ và kiểm soát chất lượng để thành sản phẩm | Trực giác cho phần lớn cây; học kỹ embedding và cosine ([6·T2](math/lo_trinh_toan_ai_24_tuan.md#w06-lt), [6·T6](math/lo_trinh_toan_ai_24_tuan.md#w06-lt)), softmax và temperature ([13·T6](math/lo_trinh_toan_ai_24_tuan.md#w13-lt)), cross-entropy và perplexity ([22·T6](math/lo_trinh_toan_ai_24_tuan.md#w22-lt)), thống kê cho evaluation ([18·T6](math/lo_trinh_toan_ai_24_tuan.md#w18-lt), [21·T3–T4](math/lo_trinh_toan_ai_24_tuan.md#w21-lt), [21·CN](math/lo_trinh_toan_ai_24_tuan.md#w21-cn)) |
| **ML Engineer** | Tự xử lý dữ liệu, tự huấn luyện, sửa thuật toán cho bài toán riêng của công ty | Cả 24 tuần, đặc biệt Tuần 8 (hồi quy), 10 (SVD, PCA), 12–16 (gradient, backprop, tối ưu), 20–22 (MLE, kiểm định, entropy) |

Ba dự án portfolio video đề xuất, và các cành toán nên ôn trước khi làm:

| Dự án | Cành toán cần mượn | Notebook gần nhất để tái dùng code |
| :--- | :--- | :--- |
| **1 · ML cổ điển trên dữ liệu bảng thật** (từ làm sạch dữ liệu tới giải thích vì sao chọn mô hình) | Tuần 8, 15, 18, 20, 21, 22 (cây quyết định) | [Tuần 8](math/notebooks/week_08_least_squares_conditioning.ipynb), [Tuần 21](math/notebooks/week_21_ab_test_bootstrap_sampling.ipynb), [Tuần 23](math/notebooks/week_23_capstone_softmax_regression.ipynb) |
| **2 · Deep Learning xử lý ảnh hoặc văn bản bằng PyTorch** | Tuần 7, 12, 13, 16, 22 | [Tuần 13](math/notebooks/week_13_mlp_backprop_numpy.ipynb), [Tuần 16](math/notebooks/week_16_optimizers_sgd_adam.ipynb), [Tuần 22](math/notebooks/week_22_information_theory_bigram.ipynb) |
| **3 · Trợ lý hỏi đáp tài liệu (RAG) hoặc agent nhỏ, có bộ câu hỏi chấm điểm** | Tuần 6, 10, 13 (softmax), 18, 21 | [Tuần 6](math/notebooks/week_06_vectors_cosine_similarity.ipynb), [Tuần 10](math/notebooks/week_10_svd_pca_lora.ipynb), [Tuần 21](math/notebooks/week_21_ab_test_bootstrap_sampling.ipynb) |

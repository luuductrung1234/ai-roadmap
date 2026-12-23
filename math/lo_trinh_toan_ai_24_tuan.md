# Lộ Trình 24 Tuần (+ Tuần 0) Học Toán Nền Tảng Cho AI — Bản "Mở Ra Là Học"

> Bản nâng cấp của [lo_trinh_toan_ai_20_tuan.md](lo_trinh_toan_ai_20_tuan.md). Bản này đã sửa các tham chiếu sách bị sai và bổ sung phần còn thiếu: giải tích ma trận, ma trận PSD, SVD và hạng thấp, tối ưu lồi (KKT, đối ngẫu), autodiff, xác suất nhiều chiều, MLE/MAP, thống kê ước lượng, lấy mẫu và thông tin tương hỗ. Bản này cũng thêm tuần khởi động, hai tuần đệm và mốc kiểm tra cuối mỗi giai đoạn.

* **Thời lượng:** Tuần 0 + 24 tuần (25 tuần, ~6 tháng) | **18 giờ/tuần → ~450 giờ**
* **Lịch mỗi tuần:**
  * **Thứ 2 – Thứ 6 (2 giờ/tối):** xem video, đọc sách, làm bài trắc nghiệm ngắn.
  * **Thứ 7 (4 giờ):** giải bài tự luận bằng tay.
  * **Chủ nhật (4 giờ):** lập trình Python (`NumPy`, `SciPy`, `Matplotlib`, `PyTorch`).
* **Cách dùng file này:**
  1. Mở **[Mục 3 – Bảng lộ trình](#muc-3)** và tìm tuần đang học.
  2. Bấm link trong ô của buổi muốn học. Link sẽ nhảy xuống **[Phụ lục A](#phu-luc-a)**, nơi có từng buổi với đầu mục nội dung, link mở đúng video, bài Khan hoặc trang sách, và **đầu ra cần đạt**.
  3. Học xong buổi nào thì đánh dấu `[x]` vào ô checklist của buổi đó.
  4. Tên tiếng Anh của mỗi thuật ngữ được ghi *nghiêng* trong ngoặc ngay sau tiếng Việt, ví dụ giới hạn (*limit*). Tra đầy đủ ở **[Phụ lục B – Bảng thuật ngữ Việt–Anh](#phu-luc-b)**.

### Quy ước ký hiệu

| Ký hiệu | Ý nghĩa |
| :--- | :--- |
| ▶️ | Video YouTube (link mở thẳng video) |
| 🧩 | Bài học / bài luyện tập trên Khan Academy |
| 📘 | Sách. Link PDF có đuôi `#page=N` sẽ nhảy thẳng tới trang N. **Số trang là số trang của trình đọc PDF**, không phải số in trên giấy |
| 📄 | Bài viết / tài liệu web |
| **MML** | *Mathematics for Machine Learning*, Deisenroth, Faisal & Ong ([PDF](https://mml-book.github.io/book/mml-book.pdf)). Bài tập nằm **cuối mỗi chương** |
| **OS1 / OS2 / OS3** | *OpenStax Calculus* Volume 1 / 2 / 3. Bài tập nằm **cuối mỗi mục**; đáp án các bài **lẻ** có trong *Answer Key* cuối sách |
| **BH** | *Introduction to Probability* (2nd ed.), Blitzstein & Hwang, PDF miễn phí tại [probabilitybook.net](http://probabilitybook.net). Bài tập cuối mỗi chương; các bài đánh dấu Ⓢ có lời giải công khai. Số mục (§) trong file khớp mục lục của cả bản 1 và bản 2 |
| **Stat 110** | Harvard Statistics 110 (Joe Blitzstein), bài giảng trên YouTube. Đi kèm sách BH |
| **18.06 / 18.065** | MIT 18.06 *Linear Algebra* và MIT 18.065 *Matrix Methods in Data Analysis, Signal Processing, and ML* (Gilbert Strang) |
| **Boyd** | *Convex Optimization*, Boyd & Vandenberghe ([PDF](https://web.stanford.edu/~boyd/cvxbook/bv_cvxbook.pdf)) |
| **Thứ tự ưu tiên** | Trong cột *Học ở đâu*, tài nguyên được **xếp theo mức ưu tiên**. Không đủ 2 giờ thì học theo thứ tự từ trái sang phải và bỏ các mục ghi *(tùy chọn)*; phần còn dở dời sang tuần đệm (16, 24). Video MIT và Stat 110 dài 40–50 phút, có thể xem ở tốc độ 1.25–1.5x |

---

<a id="muc-1"></a>
## 1. Tổng Quan Lộ Trình & Ứng Dụng Trong AI

Thứ tự học: **Tiền giải tích → Giải tích 1 biến → Đại số tuyến tính → Giải tích nhiều biến & Tối ưu → Xác suất, Thống kê & Lý thuyết thông tin → Dự án tổng hợp**. Học ĐSTT trước giải tích nhiều biến vì Gradient, Jacobian và Hessian đều cần ngôn ngữ ma trận. Học tối ưu trước xác suất vì MLE/MAP thực chất là bài toán tối ưu.

| Giai đoạn | Thời lượng | Trọng tâm cốt lõi | Phần có thể lướt nhanh | Ứng dụng trực tiếp trong AI |
| :--- | :--- | :--- | :--- | :--- |
| **Tuần 0: Khởi động** | 1 tuần (~18h) | Hàm mũ (*exponential function*)/log, ký hiệu (*notation*) $\sum$, $\prod$, $\arg\max$, tập hợp (*sets*); cài đặt Python/NumPy, broadcasting. | — | Đọc được ký hiệu trong paper; tránh tràn số khi nhân nhiều xác suất (dùng log). |
| **GĐ1: Giải tích 1 biến (*Single-variable Calculus*)** | 5 tuần (T1–T5, ~90h) | Giới hạn (*limit*), đạo hàm (*derivative*), **Chain Rule**, tính lồi (*convexity*), xấp xỉ tuyến tính (*linear approximation*), tích phân (*integral*) và định lý cơ bản (*Fundamental Theorem of Calculus*), tích phân suy rộng (*improper integral*), **chuỗi Taylor (*Taylor series*)**, tích phân số (*numerical integration*) và Monte Carlo. | Related rates, thể tích tròn xoay, mẹo lượng giác, phân thức hữu tỉ. | Gradient Descent, lan truyền đạo hàm qua hàm hợp, kỳ vọng của biến liên tục, xấp xỉ hàm trong tối ưu bậc 2. |
| **GĐ2: Đại số tuyến tính (*Linear Algebra*)** | 5 tuần (T6–T10, ~90h) | Vector, chuẩn (*norm*), tích vô hướng (*dot product*); ma trận (*matrix*) là phép biến đổi (*transformation*); vết (*trace*); **4 không gian con (*four fundamental subspaces*)**, chiếu trực giao (*orthogonal projection*), **bình phương tối thiểu (*least squares*), QR**; trị riêng (*eigenvalue*), **ma trận đối xứng (*symmetric matrix*), PSD, dạng toàn phương (*quadratic form*), Cholesky**; **SVD, Eckart–Young, giả nghịch đảo (*pseudo-inverse*), số điều kiện (*condition number*)**, PCA; `einsum`. | Chứng minh tiên đề (*axioms*) không gian vector (*vector space*) trừu tượng, tích có hướng, quy tắc Cramer. | Embedding, cosine similarity, tính theo batch, attention ($QK^T$), PCA, **LoRA (xấp xỉ hạng thấp)**, hồi quy tuyến tính ổn định số. |
| **GĐ3: Giải tích nhiều biến (*Multivariable Calculus*) & Tối ưu (*Optimization*)** | 6 tuần (T11–T16, ~108h) | Đạo hàm riêng (*partial derivative*), Gradient, **Chain Rule nhiều biến, Jacobian, giải tích ma trận (*Matrix Calculus*)**, **Backprop & Autodiff**, Hessian, Taylor nhiều biến (*multivariate Taylor*), Newton, **tối ưu lồi (*Convex Optimization*), Lagrange, KKT, đối ngẫu (*duality*)**, SGD/Momentum/Adam, tích phân bội (*multiple integrals*). | Định lý Stokes/Green/Divergence, tích phân (*integral*) mặt, tọa độ cầu. | Backpropagation, PyTorch autograd, softmax ổn định số, điểm yên ngựa, SVM, regularization L1/L2, các bộ tối ưu của DL. |
| **GĐ4: Xác suất (*Probability*), Thống kê (*Statistics*) & Lý thuyết thông tin (*Information Theory*)** | 6 tuần (T17–T22, ~108h) | Bayes, độc lập có điều kiện (*conditional independence*); biến ngẫu nhiên (*random variable*), LLN, CLT; **phân phối đồng thời/biên/có điều kiện (*joint/marginal/conditional distributions*), ma trận hiệp phương sai (*covariance matrix*), Gaussian nhiều chiều (*multivariate Gaussian*), đổi biến mật độ (*change of variables for densities*)**; **MLE, MAP, tiên nghiệm liên hợp (*conjugate prior*), họ mũ (*exponential family*)**; bias–variance, khoảng tin cậy (*confidence interval*), kiểm định (*hypothesis test*), bootstrap; **importance sampling, MCMC, reparameterization trick**; Entropy, Cross-Entropy, KL, **thông tin tương hỗ (*mutual information*)**, perplexity. | Tra bảng phân phối bằng tay, các kiểm định (*hypothesis test*) cổ điển ít dùng (ANOVA nhiều nhân tố…). | Hàm Loss (MSE, Cross-Entropy), Naive Bayes, Gaussian Process, VAE/Diffusion/Normalizing Flow, A/B testing, đánh giá LLM (perplexity). |
| **GĐ5: Tổng hợp (*Capstone*)** | 2 tuần (T23–T24, ~36h) | Logistic/Softmax Regression end-to-end, SVM đối ngẫu (*duality*), PCA, GMM-EM (đọc), ôn tập và thi cuối khóa (*final exam*). | — | Một portfolio gồm 24 notebook tự viết thuật toán từ lõi toán học. |

### Những gì thay đổi so với bản 20 tuần

* **Thêm:** Tuần 0; Tuần 9 (ma trận đối xứng, PSD); Tuần 13 (Backprop & Autodiff); Tuần 15 (tối ưu lồi, KKT, đối ngẫu); Tuần 19 (xác suất nhiều chiều); Tuần 21 (thống kê ước lượng & lấy mẫu); tuần đệm 16 và 24; mốc kiểm tra cuối mỗi giai đoạn.
* **Gộp lại:** 3 tuần tích phân còn 2 tuần (T4–T5); Partial derivatives + Gradient thành 1 tuần (T11).
* **Sửa tham chiếu sai:**
  * MLE/MAP nằm ở **MML §8.3**, không phải §6.3.
  * Kỳ vọng và hiệp phương sai nằm ở **MML §6.4**, không phải §6.2.
  * Bổ sung MML §5.4–5.8 và cả Chương 7, trước đây chưa được giao.
  * SVD học bằng MML và MIT, vì **Khan Academy không dạy SVD**.
  * Thêm OS1 §5.5 (u-substitution), OS1 §4.2, §4.5 và OS3 §4.5.
  * Playlist "StatQuest – Probability" cũ không phải playlist chính thức của kênh StatQuest (chỉ có 6 video), nên bản này thay bằng link từng video.

---

<a id="muc-2"></a>
## 2. Tài Nguyên (Tất Cả Miễn Phí)

| Nhóm | Tài nguyên | Dùng ở tuần |
| :--- | :--- | :--- |
| **Sách xương sống** | 📘 [Mathematics for Machine Learning (PDF)](https://mml-book.github.io/book/mml-book.pdf) · [trang chủ + code](https://mml-book.github.io/) | 0, 6–15, 17–23 |
| Giải tích (sách bài tập) | 📘 [OpenStax Calculus Vol 1](https://openstax.org/details/books/calculus-volume-1) · [Vol 2](https://openstax.org/details/books/calculus-volume-2) · [Vol 3](https://openstax.org/details/books/calculus-volume-3) | 0–5, 11–16 |
| Giải tích (trực quan) | ▶️ [3Blue1Brown – Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) | 1–5 |
| Giải tích (luyện tập) | 🧩 [Khan Academy – AP Calculus BC](https://www.khanacademy.org/math/ap-calculus-bc) · [Multivariable Calculus](https://www.khanacademy.org/math/multivariable-calculus) | 1–5, 11–16 |
| ĐSTT (trực quan) | ▶️ [3Blue1Brown – Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) | 6–10 |
| ĐSTT (bài giảng đại học) | ▶️ [MIT 18.06 – Strang (OCW)](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) · [MIT 18.065 (OCW)](https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-analysis-signal-processing-and-machine-learning-spring-2018/) | 8–10 |
| ĐSTT (luyện tập) | 🧩 [Khan Academy – Linear Algebra](https://www.khanacademy.org/math/linear-algebra) | 6–9 |
| Giải tích ma trận | 📄 [The Matrix Calculus You Need For Deep Learning (Parr & Howard)](https://explained.ai/matrix-calculus/) · 📘 [The Matrix Cookbook (PDF)](https://www.math.uwaterloo.ca/~hwolkowi/matrixcookbook.pdf) | 12–13 |
| Tối ưu | 📘 [Boyd & Vandenberghe – Convex Optimization (PDF)](https://web.stanford.edu/~boyd/cvxbook/bv_cvxbook.pdf) | 15 |
| Xác suất (giáo trình chính) | ▶️ [Harvard Stat 110 – playlist](https://www.youtube.com/playlist?list=PL2SOU6wwxB0uwwH80KTQ6ht66KWxbzTIo) · 📘 [Blitzstein & Hwang (PDF)](http://probabilitybook.net) | 17–21 |
| Thống kê (trực quan) | ▶️ [StatQuest – Statistics Fundamentals](https://www.youtube.com/playlist?list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9) · 📄 [Seeing Theory (Brown Univ.)](https://seeing-theory.brown.edu/) | 17–22 |
| Thống kê (luyện tập) | 🧩 [Khan Academy – Statistics and Probability](https://www.khanacademy.org/math/statistics-probability) | 17–21 |
| Lý thuyết thông tin | 📄 [Visual Information Theory (Chris Olah)](https://colah.github.io/posts/2015-09-Visual-Information/) · 📄 [D2L – Information Theory](https://d2l.ai/chapter_appendix-mathematics-for-deep-learning/information-theory.html) | 22 |
| Nối sang Deep Learning | ▶️ [3Blue1Brown – Neural Networks](https://www.youtube.com/watch?v=aircAruvnKk) · ▶️ [Karpathy – micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) · 📄 [D2L – Math for DL](https://d2l.ai/chapter_appendix-mathematics-for-deep-learning/index.html) | 0, 3, 13, 22 |
| Tóm tắt ôn tập | 📘 [CS229 Linear Algebra Review](https://cs229.stanford.edu/section/cs229-linalg.pdf) · 📘 [CS229 Probability Review](https://cs229.stanford.edu/section/cs229-prob.pdf) | 10, 16, 22, 24 |
| Kiểm tra bước giải | [WolframAlpha](https://www.wolframalpha.com/) · [Symbolab](https://www.symbolab.com/) | Mọi Thứ 7 |

> **Lưu ý về Khan Academy:** Khan đôi khi sắp xếp lại khóa học. Nếu link tới một bài lẻ bị hỏng, hãy mở link **Unit** cùng dòng rồi tìm đúng tên bài đã ghi.

---

<a id="muc-3"></a>
## 3. Bảng Lộ Trình Chi Tiết (Tuần 0 + 24 Tuần)

> Mỗi ô có link nhảy tới **[Phụ lục A](#phu-luc-a)**, nơi liệt kê từng buổi kèm link tài liệu.

### Tuần 0: Khởi động

| Tuần | Thứ 2 – Thứ 6 (Lý thuyết, 2h/tối) | Thứ 7 (Bài tập tay, 4h) | Chủ nhật (Python, 4h) |
| :--- | :--- | :--- | :--- |
| **Tuần 0** | **Tiền giải tích (*Precalculus*) & ký hiệu (*notation*):** hàm số (*function*), mũ/log, $\sum$/$\prod$, tập hợp (*sets*), $\arg\max$; cài Python, NumPy cơ bản, broadcasting. → [Chi tiết T2–T6](#w00-lt) | 25 bài log/mũ và $\sum$. → [Chi tiết T7](#w00-t7) | **Log-trick:** nhân 1000 xác suất bị tràn số dưới (underflow) so với cộng log. → [Chi tiết CN](#w00-cn) |

### Giai đoạn 1: Giải tích 1 biến (*Single-variable Calculus*) (Tuần 1 – Tuần 5)

| Tuần | Thứ 2 – Thứ 6 (Lý thuyết, 2h/tối) | Thứ 7 (Bài tập tay, 4h) | Chủ nhật (Python, 4h) |
| :--- | :--- | :--- | :--- |
| **Tuần 1** | **Giới hạn (*limit*) & bản chất đạo hàm (*derivative*):** giới hạn, liên tục (*continuity*), đạo hàm qua tiếp tuyến (*tangent line*) và tốc độ biến thiên (*rate of change*). → [Chi tiết](#w01-lt) | OS1 §2.2, §2.4, §3.1, §3.2 + Khan. → [Chi tiết](#w01-t7) | **Đạo hàm số:** sai phân trung tâm, sai số theo $h$ (log-log), vẽ tiếp tuyến. → [Chi tiết](#w01-cn) |
| **Tuần 2** | **Quy tắc đạo hàm (*differentiation rules*) & Chain Rule:** $e^x$, $\ln x$, quy tắc tích/thương (*product/quotient rule*), **Chain Rule**, đạo hàm (*derivative*) sigmoid/tanh/softplus. → [Chi tiết](#w02-lt) | OS1 §3.3, §3.6, §3.9 + Khan. → [Chi tiết](#w02-t7) | **Backprop 1D:** $L=(\sigma(wx+b)-t)^2$, tính tay rồi so với `torch.autograd`. → [Chi tiết](#w02-cn) |
| **Tuần 3** | **Ứng dụng đạo hàm (*applications of derivatives*):** xấp xỉ tuyến tính (*linear approximation*), cực trị (*extrema*), **tính lồi (*convexity*)**, đạo hàm bậc 2 (*second derivative*), Newton 1D, Gradient Descent. → [Chi tiết](#w03-lt) | OS1 §4.2, §4.3, §4.5, §4.7 + Khan. → [Chi tiết](#w03-t7) | **GD 1 biến** trên $x^4-3x^3+2$: ảnh hưởng của learning rate, kẹt gần $x=0$, so với Newton. → [Chi tiết](#w03-cn) |
| **Tuần 4** | **Tích phân (*integral*):** $\sum$ và tổng Riemann (*Riemann sum*), tích phân xác định (*definite integral*), **định lý cơ bản (*Fundamental Theorem of Calculus*)**, đổi biến (u-sub), tích phân từng phần (*integration by parts*). → [Chi tiết](#w04-lt) | OS1 §5.2, §5.3, §5.5; OS2 §3.1. → [Chi tiết](#w04-t7) | **Tích phân số:** hình thang, Simpson; diện tích dưới Gaussian PDF so với `scipy.integrate.quad`. → [Chi tiết](#w04-cn) |
| **Tuần 5** | **Tích phân suy rộng (*improper integral*) & Taylor:** cận $\pm\infty$, tích phân Gauss (*Gaussian integral*), chuỗi Taylor (*Taylor series*)/Maclaurin. 🏁 **Kiểm tra GĐ1.** → [Chi tiết](#w05-lt) | OS2 §3.7, §6.3 + bài kiểm tra GĐ1. → [Chi tiết](#w05-t7) | **Taylor & Monte Carlo:** xấp xỉ $e^x$, $\ln(1+x)$; Monte Carlo ước lượng $\pi$, sai số $\sim 1/\sqrt N$; tính $E[X]$. → [Chi tiết](#w05-cn) |

### Giai đoạn 2: Đại số tuyến tính (*Linear Algebra*) (Tuần 6 – Tuần 10)

| Tuần | Thứ 2 – Thứ 6 (Lý thuyết, 2h/tối) | Thứ 7 (Bài tập tay, 4h) | Chủ nhật (Python, 4h) |
| :--- | :--- | :--- | :--- |
| **Tuần 6** | **Vector & tích vô hướng (*dot product*):** tổ hợp tuyến tính (*linear combination*), span, độc lập tuyến tính (*linear independence*), cơ sở (*basis*), hạng (*rank*); chuẩn (*norm*) $L_1, L_2, L_\infty$, tích vô hướng, góc, cosine similarity. → [Chi tiết](#w06-lt) | MML bài tập Ch.2–3 + 15 bài tự luyện. → [Chi tiết](#w06-t7) | **Gợi ý bằng Cosine Similarity** + ma trận khoảng cách dùng broadcasting (không vòng lặp). → [Chi tiết](#w06-cn) |
| **Tuần 7** | **Ma trận (*matrix*) & phép biến đổi (*transformation*):** nhân ma trận (*matrix multiplication*) là hợp các phép biến đổi, định thức (*determinant*), nghịch đảo (*inverse*), chuyển vị (*transpose*), **vết (*trace*)**, đổi cơ sở (*change of basis*), `einsum`. → [Chi tiết](#w07-lt) | Nhân, định thức, nghịch đảo $3\times3$; chứng minh $\mathrm{tr}(AB)=\mathrm{tr}(BA)$. → [Chi tiết](#w07-t7) | **Biến đổi ảnh bằng ma trận** + tính attention $QK^T$ theo batch bằng `einsum`. → [Chi tiết](#w07-cn) |
| **Tuần 8** | **Hệ phương trình (*system of linear equations*) & không gian con (*subspace*):** khử Gauss (*Gaussian elimination*), hạng (*rank*), **4 không gian con (*four fundamental subspaces*)**, trực giao (*orthogonal*), chiếu, **bình phương tối thiểu (*least squares*)**, Gram–Schmidt/QR. → [Chi tiết](#w08-lt) | Khử Gauss, tìm cơ sở null space, chiếu lên mặt phẳng, fit đường thẳng bằng tay, Gram–Schmidt. → [Chi tiết](#w08-t7) | **Hồi quy tuyến tính 3 cách:** Normal Equation, `lstsq`, QR; thí nghiệm ill-conditioning. → [Chi tiết](#w08-cn) |
| **Tuần 9** | **Trị riêng (*eigenvalue*) & ma trận đối xứng (*symmetric matrix*):** eigen, chéo hóa (*diagonalization*), **định lý phổ (*spectral theorem*), PD/PSD, dạng toàn phương (*quadratic form*)**, Cholesky. → [Chi tiết](#w09-lt) | Trị riêng $2\times2$, $3\times3$ đối xứng; kiểm tra PD; Cholesky bằng tay. → [Chi tiết](#w09-t7) | **Power iteration** + vẽ $x^TAx$ (lòng chảo/yên ngựa) + GD trên hàm bậc 2. → [Chi tiết](#w09-cn) |
| **Tuần 10** | **SVD & hạng thấp (*low-rank*):** SVD, Eckart–Young, chuẩn ma trận (*matrix norm*), **số điều kiện (*condition number*), giả nghịch đảo (*pseudo-inverse*)**, PCA. 🏁 **Kiểm tra GĐ2.** → [Chi tiết](#w10-lt) | SVD $2\times2$ bằng tay, giả nghịch đảo + bài kiểm tra GĐ2. → [Chi tiết](#w10-t7) | **Nén ảnh bằng SVD + PCA từ đầu** + minh họa ý tưởng LoRA. → [Chi tiết](#w10-cn) |

### Giai đoạn 3: Giải tích nhiều biến (*Multivariable Calculus*) & Tối ưu (*Optimization*) (Tuần 11 – Tuần 16)

| Tuần | Thứ 2 – Thứ 6 (Lý thuyết, 2h/tối) | Thứ 7 (Bài tập tay, 4h) | Chủ nhật (Python, 4h) |
| :--- | :--- | :--- | :--- |
| **Tuần 11** | **Đạo hàm riêng (*partial derivative*) & Gradient:** hàm nhiều biến (*multivariable function*), đường đồng mức (*contour lines / level curves*), đạo hàm riêng, **Gradient**, đạo hàm có hướng (*directional derivative*), mặt phẳng tiếp xúc (*tangent plane*). → [Chi tiết](#w11-lt) | OS3 §4.3, §4.4, §4.6 + MML bài tập Ch.5. → [Chi tiết](#w11-t7) | **Bề mặt Rosenbrock 3D**, contour và trường gradient `quiver` (gradient vuông góc với đường đồng mức). → [Chi tiết](#w11-cn) |
| **Tuần 12** | **Chain Rule nhiều biến, Jacobian & giải tích ma trận (*Matrix Calculus*):** $\nabla_x(x^TAx)$, $\nabla_W\lVert XW-y\rVert^2$, mẹo dùng vết (*trace*). → [Chi tiết](#w12-lt) | 12 bài suy ra đạo hàm ma trận + Khan Jacobian. → [Chi tiết](#w12-t7) | **Gradient dạng ma trận + gradient check** đối chiếu với `torch.autograd`. → [Chi tiết](#w12-cn) |
| **Tuần 13** | **Backprop & Autodiff:** đồ thị tính toán (*computational graph*), forward/reverse mode, micrograd, softmax + cross-entropy, log-sum-exp. → [Chi tiết](#w13-lt) | Suy ra backward cho Linear, ReLU, Sigmoid, Softmax+CE ($\partial L/\partial z=p-y$). → [Chi tiết](#w13-t7) | **MLP NumPy từ đầu** (XOR + spiral) + gradient check + softmax ổn định số. → [Chi tiết](#w13-cn) |
| **Tuần 14** | **Hessian & tối ưu bậc 2 (*second-order optimization*):** Hessian, Taylor nhiều biến (*multivariate Taylor*), **điểm yên ngựa (*saddle point*)**, kiểm định đạo hàm bậc 2 (*second derivative test*), Newton, quan hệ trị riêng (*eigenvalue*) của Hessian với tốc độ hội tụ. → [Chi tiết](#w14-lt) | OS3 §4.7 + Hessian, phân loại điểm tới hạn, một bước Newton bằng tay. → [Chi tiết](#w14-t7) | **GD vs Momentum vs Newton** trên Rosenbrock và hàm bậc 2 có số điều kiện lớn. → [Chi tiết](#w14-cn) |
| **Tuần 15** | **Tối ưu lồi (*Convex Optimization*) & có ràng buộc (*constrained*):** tập lồi (*convex set*), hàm lồi (*convex function*), **Lagrange, KKT, đối ngẫu (*duality*)**, subgradient, vì sao L1 cho nghiệm thưa (*sparse solution*). → [Chi tiết](#w15-lt) | Kiểm tra tính lồi, Lagrange, KKT, viết bài toán đối ngẫu bằng tay; MML bài tập Ch.7. → [Chi tiết](#w15-t7) | **`scipy.optimize` có ràng buộc** + vẽ quả cầu L1 và L2 + Ridge so với Lasso (ISTA). → [Chi tiết](#w15-cn) |
| **Tuần 16** | 🟦 **Tuần đệm (*buffer week*):** Momentum, RMSProp, Adam; tích phân bội (*multiple integrals*), đổi biến (*substitution / change of variables*) bằng định thức Jacobian (*Jacobian determinant*). 🏁 **Kiểm tra GĐ3.** → [Chi tiết](#w16-lt) | Bài kiểm tra GĐ3 + vài bài tích phân bội. → [Chi tiết](#w16-t7) | **SGD, Momentum, RMSProp, Adam tự viết** cho MLP của Tuần 13. → [Chi tiết](#w16-cn) |

### Giai đoạn 4: Xác suất (*Probability*), Thống kê (*Statistics*) & Lý thuyết thông tin (*Information Theory*) (Tuần 17 – Tuần 22)

| Tuần | Thứ 2 – Thứ 6 (Lý thuyết, 2h/tối) | Thứ 7 (Bài tập tay, 4h) | Chủ nhật (Python, 4h) |
| :--- | :--- | :--- | :--- |
| **Tuần 17** | **Xác suất cơ bản (*probability basics*) & Bayes:** đếm (*counting*), tiên đề (*axioms*), xác suất có điều kiện (*conditional probability*), xác suất toàn phần (*law of total probability*), **Bayes**, **độc lập có điều kiện (*conditional independence*)**. → [Chi tiết](#w17-lt) | BH Ch.1–2 + 15 bài Bayes. → [Chi tiết](#w17-t7) | **Naive Bayes lọc spam từ đầu** (log-prob, Laplace smoothing) + mô phỏng Monty Hall. → [Chi tiết](#w17-cn) |
| **Tuần 18** | **Biến ngẫu nhiên (*random variable*):** PMF/PDF/CDF, kỳ vọng (*expectation*), phương sai (*variance*), LOTUS, Bernoulli/Binomial/Poisson/Uniform/Exponential/Normal, **LLN, CLT**. → [Chi tiết](#w18-lt) | Tính $E$, $\mathrm{Var}$ cho 6 phân phối bằng tay; BH Ch.3–5. → [Chi tiết](#w18-t7) | **Mô phỏng phân phối, LLN, CLT** với `scipy.stats`. → [Chi tiết](#w18-cn) |
| **Tuần 19** | **Xác suất nhiều chiều (*multivariate probability*):** phân phối đồng thời/biên/có điều kiện (*joint/marginal/conditional distributions*), hiệp phương sai (*covariance*), tương quan (*correlation*), **Gaussian nhiều chiều (*multivariate Gaussian*) (lấy biên và điều kiện)**, **đổi biến mật độ (*change of variables for densities*)**, kỳ vọng có điều kiện (*conditional expectation*). → [Chi tiết](#w19-lt) | Ma trận hiệp phương sai bằng tay, chứng minh nó PSD, Gaussian có điều kiện, đổi biến mật độ. → [Chi tiết](#w19-t7) | **Gaussian 2D:** contour, lấy mẫu qua Cholesky, phân phối có điều kiện, Normalizing Flow 1D. → [Chi tiết](#w19-cn) |
| **Tuần 20** | **MLE, MAP & Bayes:** likelihood, MLE, ERM, MAP, **tiên nghiệm liên hợp (Beta–Bernoulli), họ mũ (*exponential family*)**, nguồn gốc MSE và Cross-Entropy, hồi quy tuyến tính Bayes (*Bayesian linear regression*). → [Chi tiết](#w20-lt) | Suy ra MLE cho Bernoulli/Gaussian/Poisson; MAP với tiên nghiệm Gaussian tương đương L2. → [Chi tiết](#w20-t7) | **MLE bằng gradient ascent** + cập nhật hậu nghiệm Beta–Bernoulli + hồi quy tuyến tính Bayes. → [Chi tiết](#w20-cn) |
| **Tuần 21** | **Thống kê ước lượng (*statistical estimation*) & lấy mẫu:** bias/variance, MSE = Var + Bias², kiểm định (*hypothesis test*), p-value, khoảng tin cậy (*confidence interval*), power, bootstrap, bất đẳng thức (*inequality*) Markov/Chebyshev/Jensen, **importance sampling, MCMC, reparameterization trick**. → [Chi tiết](#w21-lt) | Chứng minh tính không chệch, $n$ so với $n-1$, z-test cho A/B, cận Chebyshev. → [Chi tiết](#w21-t7) | **A/B test mô phỏng** (permutation test, bootstrap CI) + importance sampling + reparameterization. → [Chi tiết](#w21-cn) |
| **Tuần 22** | **Lý thuyết thông tin (*Information Theory*):** Entropy, Cross-Entropy, **KL** (tính bất đối xứng), **thông tin tương hỗ (*mutual information*)**, perplexity, loss của LLM. 🏁 **Kiểm tra GĐ4.** → [Chi tiết](#w22-lt) | Tính H, CE, KL, MI bằng tay; chứng minh $KL\ge0$ + bài kiểm tra GĐ4. → [Chi tiết](#w22-t7) | **Bigram LM theo ký tự** với CE loss và perplexity + so sánh KL thuận và KL nghịch. → [Chi tiết](#w22-cn) |

### Giai đoạn 5: Tổng hợp (*Capstone*) (Tuần 23 – Tuần 24)

| Tuần | Thứ 2 – Thứ 6 (Lý thuyết, 2h/tối) | Thứ 7 (Bài tập tay, 4h) | Chủ nhật (Python, 4h) |
| :--- | :--- | :--- | :--- |
| **Tuần 23** | **Đọc MML Phần II:** Logistic Regression, SVM nguyên thủy/đối ngẫu (*duality*), PCA, GMM-EM. → [Chi tiết](#w23-lt) | Suy ra gradient và Hessian của Logistic Regression (chứng minh lồi), gradient của Softmax Regression, phác thảo đối ngẫu của SVM. → [Chi tiết](#w23-t7) | **Dự án tổng kết:** Softmax Regression end-to-end (PCA + Adam + L2 + bootstrap CI + so sánh A/B hai mô hình). → [Chi tiết](#w23-cn) |
| **Tuần 24** | 🟦 **Tuần đệm (*buffer week*) và tổng ôn:** học bù, ôn lại các mốc kiểm tra. → [Chi tiết](#w24-lt) | 🏁 **Thi cuối khóa trên giấy**. → [Chi tiết](#w24-t7) | **Dọn GitHub repo** và viết README tổng hợp. → [Chi tiết](#w24-cn) |

---

<a id="muc-4"></a>
## 4. Mốc Kiểm Tra Cuối Mỗi Giai Đoạn (Tự Làm Trên Giấy, Không Xem Tài Liệu)

Chỉ chuyển sang giai đoạn sau khi làm được **ít nhất 80%** số câu. Câu nào chưa làm được thì quay lại đúng tuần tương ứng.

<a id="cp1"></a>
**🏁 GĐ1 – Giải tích 1 biến (cuối Tuần 5)**
- [ ] Tính $\sigma'(x)$ và biểu diễn qua chính $\sigma$: $\sigma'=\sigma(1-\sigma)$.
- [ ] Tính đạo hàm của $\ln(1+e^{x})$ (softplus) và của $\tanh x$.
- [ ] Giải thích bằng hình vẽ vì sao learning rate quá lớn làm GD phân kỳ.
- [ ] Viết khai triển Taylor bậc 2 của $f$ quanh $x_0$ và dùng nó để suy ra bước Newton.
- [ ] Tính $\int_0^\infty x e^{-\lambda x}dx$ (kỳ vọng của phân phối mũ) bằng tích phân từng phần.

<a id="cp2"></a>
**🏁 GĐ2 – Đại số tuyến tính (cuối Tuần 10)**
- [ ] Chứng minh $X^TX$ luôn PSD.
- [ ] Từ SVD $X=U\Sigma V^T$, chỉ ra các thành phần chính (PCA) và phương sai mà mỗi thành phần giữ lại.
- [ ] Chứng minh nghiệm bình phương tối thiểu là hình chiếu của $y$ lên $C(X)$.
- [ ] Giải thích vì sao $\mathrm{cond}(X^TX)=\mathrm{cond}(X)^2$ và vì sao nên dùng `lstsq` hoặc QR thay cho nghịch đảo.
- [ ] Nêu ba cách kiểm tra một ma trận đối xứng là PD.

<a id="cp3"></a>
**🏁 GĐ3 – Nhiều biến & Tối ưu (cuối Tuần 16)**
- [ ] Suy ra $\nabla_w \frac{1}{n}\lVert Xw-y\rVert^2$ dạng ma trận.
- [ ] Suy ra backprop đầy đủ cho MLP 2 lớp (Linear → ReLU → Linear → Softmax + CE).
- [ ] Chứng minh gradient của Softmax + Cross-Entropy theo logits bằng $p-y$.
- [ ] Phân loại điểm tới hạn của $f(x,y)=x^2-y^2$ và $x^2+y^2$ bằng Hessian.
- [ ] Viết điều kiện KKT cho $\min x^2+y^2$ với ràng buộc $x+2y\ge5$ và giải.
- [ ] Giải thích bằng hình học vì sao L1 tạo nghiệm thưa còn L2 thì không.

<a id="cp4"></a>
**🏁 GĐ4 – Xác suất & Thống kê (cuối Tuần 22)**
- [ ] Suy ra MLE của Gaussian: $\hat\mu$ và $\hat\sigma^2$ (và giải thích vì sao $\hat\sigma^2$ bị chệch).
- [ ] Chứng minh MAP với tiên nghiệm $w\sim\mathcal N(0,\tau^2I)$ tương đương hồi quy Ridge.
- [ ] Chứng minh tối thiểu hóa Cross-Entropy tương đương MLE của phân phối Categorical.
- [ ] Chứng minh $KL(p\Vert q)\ge0$ bằng bất đẳng thức Jensen.
- [ ] Cho Gaussian 2D, viết công thức của $p(x_1\mid x_2)$.
- [ ] Giải thích reparameterization trick và vì sao nó giúp lan truyền gradient qua phép lấy mẫu.

---

<a id="muc-5"></a>
## 5. Lời Khuyên Để Duy Trì Kỷ Luật

1. **Quy tắc 15 phút:** gặp bài tính tay mất quá 15 phút thì xem hướng giải trên WolframAlpha hoặc Symbolab rồi chuyển bài. Mục tiêu là hiểu quy luật biến đổi, không phải thành thạo kỹ năng tính.
2. **Buổi tối nhẹ, cuối tuần sâu:** Thứ 2 – Thứ 6 chủ yếu xem video và đọc; dồn tập trung cao cho Thứ 7 và Chủ nhật.
3. **Mỗi Chủ nhật làm một notebook** (`week_XX.ipynb`), ghi công thức (LaTeX) kèm code. Đặt chung trong một repo GitHub. Sau 25 tuần bạn sẽ có một portfolio.
4. **Không bỏ học 2 ngày liên tiếp.** Nếu tụt quá 1 tuần, dùng tuần đệm (16, 24) để bù, **đừng bỏ qua mốc kiểm tra**.
5. **Ôn ngắt quãng:** sau mỗi buổi, viết 3 thẻ ghi nhớ (Anki) gồm định nghĩa, công thức và "dùng ở đâu trong AI". Mỗi tối dành 10 phút đầu để ôn thẻ.
6. **Luôn hỏi "Dùng ở đâu trong AI?":** đối chiếu với cột *Ứng dụng* ở Mục 1.

---

<a id="muc-6"></a>
## 6. Sau 24 Tuần: Học Thêm Khi Cần (Just-in-time)

Lộ trình này đủ để học **CS229, *Deep Learning* (Goodfellow) Phần I, *ISL/ESL*, phần lớn *Bishop PRML*** mà không bị hổng. Những mảng dưới đây chuyên sâu hơn, nên học khi bắt đầu chủ đề tương ứng:

| Khi bắt đầu học… | Thì học thêm | Nguồn gợi ý |
| :--- | :--- | :--- |
| Reinforcement Learning | Chuỗi Markov, MDP, phương trình Bellman | ▶️ Stat 110 [Lec 31](https://www.youtube.com/watch?v=8AJPs3gvNlY), [Lec 32](https://www.youtube.com/watch?v=aBGOyZv2pZE), [Lec 33](https://www.youtube.com/watch?v=Q-pCzTpwPBU); 📘 BH Ch.11–12 |
| VAE, Diffusion | Variational Inference / ELBO, SDE cơ bản, score matching | 📘 MML §8.4 ([trang 278](https://mml-book.github.io/book/mml-book.pdf#page=278)), các bài tổng quan về diffusion |
| Kernel methods, SVM nâng cao | RKHS (mức trực giác), kernel trick | 📘 MML §12.4 ([trang 394](https://mml-book.github.io/book/mml-book.pdf#page=394)) |
| Graph Neural Networks | Lý thuyết đồ thị, Graph Laplacian | Sách *Spectral Graph Theory* (chương đầu) |
| Gaussian Process, Bayesian DL | Gaussian nhiều chiều nâng cao, MCMC | 📘 BH Ch.12; *GPML* (Rasmussen & Williams) Ch.2 |
| Đọc paper lý thuyết | Lý thuyết học thống kê (PAC, VC, Rademacher), bất đẳng thức tập trung | *Understanding Machine Learning* (Shalev-Shwartz & Ben-David) |

---

<a id="phu-luc-a"></a>
## Phụ Lục A — Nội Dung Chi Tiết Từng Buổi Học

> **Cách đọc:** mỗi tuần có 3 khối: **Lý thuyết T2–T6**, **Bài tập tay T7** và **Python CN**. Mỗi dòng là một buổi, ghi rõ *học gì*, *mở link nào* và *đầu ra cần đạt*. Học xong đánh dấu `[x]`.
>
> ↩︎ Bấm "**Về bảng lộ trình**" ở cuối mỗi tuần để quay lại [Mục 3](#muc-3).

---

<a id="w00"></a>
### Tuần 0 — Khởi động: Tiền giải tích (*Precalculus*), ký hiệu (*Notation*) & công cụ

<a id="w00-lt"></a>
**Lý thuyết (T2–T6, 2h/tối)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu (mở đúng chỗ) | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Hàm số (*function*), miền xác định, hàm hợp (*composite function*), hàm ngược (*inverse function*); đồ thị hàm cơ bản. | 📘 [OS1 §1.1 Review of Functions](https://openstax.org/books/calculus-volume-1/pages/1-1-review-of-functions) | Vẽ tay được $f(g(x))$, tìm $f^{-1}$ |
| [ ] | **T3** | Hàm mũ (*exponential function*), hàm log (*logarithm*), $e$, quy tắc log: $\log(ab)=\log a+\log b$, đổi cơ số. | 📘 [OS1 §1.5 Exponential and Logarithmic Functions](https://openstax.org/books/calculus-volume-1/pages/1-5-exponential-and-logarithmic-functions) · ▶️ [StatQuest – Logs, Clearly Explained](https://www.youtube.com/watch?v=VSi0Z04fWj0) · 🧩 [Khan – Intro to logarithm properties (1/2)](https://www.khanacademy.org/math/algebra2/x2ec2f6f830c9fb89:logs/x2ec2f6f830c9fb89:log-prop/v/introduction-to-logarithm-properties), [(2/2)](https://www.khanacademy.org/math/algebra2/x2ec2f6f830c9fb89:logs/x2ec2f6f830c9fb89:log-prop/v/introduction-to-logarithm-properties-part-2) | Biến $\log\prod p_i$ thành $\sum\log p_i$ |
| [ ] | **T4** | Ký hiệu (*notation*) $\sum$, $\prod$, chỉ số; tập hợp ($\in,\subset,\cup,\cap$), $\mathbb R^n$, $\arg\max$; cách đọc ký hiệu trong sách ML. | 🧩 [Khan – Summation notation (article)](https://www.khanacademy.org/math/ap-calculus-ab/ab-integration-new/ab-6-3/a/review-summation-notation) · 🧩 [Khan – Understanding summation notation (video)](https://www.khanacademy.org/math/ap-calculus-ab/ab-integration-new/ab-6-3/v/sigma-notation-sum) · 📘 [MML Ch.1 Introduction and Motivation (trang 17–22)](https://mml-book.github.io/book/mml-book.pdf#page=17) | Đọc hiểu $\hat\theta=\arg\max_\theta\sum_i\log p(x_i\mid\theta)$ |
| [ ] | **T5** | Cài Python (Anaconda hoặc `uv`), Jupyter, NumPy; mảng, `shape`, indexing, slicing. | 📄 [NumPy: the absolute basics for beginners](https://numpy.org/doc/stable/user/absolute_beginners.html) | Tạo được mảng 2D, cắt hàng/cột |
| [ ] | **T6** | **Broadcasting** (nền tảng của mọi phép tính theo batch); xem trước động lực học toán. | 📄 [NumPy – Broadcasting](https://numpy.org/doc/stable/user/basics.broadcasting.html) · ▶️ [3B1B – But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk) | Dự đoán đúng `shape` của `(3,1)+(1,4)` |

<a id="w00-t7"></a>
**Bài tập tay (T7, 4h)**
- [ ] OS1 §1.5: làm **15 bài lẻ** cuối mục (rút gọn log/mũ, giải phương trình mũ). Đáp án ở Answer Key.
- [ ] 10 bài $\sum$/$\prod$ tự đặt: khai triển $\sum_{i=1}^3\sum_{j=1}^2 a_ib_j$; tính $\log\prod_{i=1}^n \theta^{x_i}(1-\theta)^{1-x_i}$.
- [ ] Chứng minh $\arg\max_\theta f(\theta)=\arg\max_\theta \log f(\theta)$ khi $f>0$.

<a id="w00-cn"></a>
**Python (CN, 4h)**
- [ ] Vẽ $e^x$, $\ln x$, $\sigma(x)=1/(1+e^{-x})$, $\tanh x$ trên cùng một hình bằng `matplotlib`.
- [ ] Tạo 1000 xác suất ngẫu nhiên trong $(0,1)$: tính `np.prod(p)` (sẽ thấy ra `0.0` do underflow) so với `np.sum(np.log(p))`. Ghi chú vì sao mọi thư viện ML đều làm việc với log-likelihood.
- [ ] Viết `pairwise_sq_dist(X, Y)` bằng broadcasting, không dùng vòng lặp.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w01"></a>
### Tuần 1 — Giới hạn (*Limit*) & bản chất đạo hàm (*Derivative*)

<a id="w01-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Bức tranh lớn của giải tích; nghịch lý "đạo hàm (*derivative*) tức thời". | ▶️ [3B1B Ch.1 – The essence of calculus](https://www.youtube.com/watch?v=WUvTyaaNkzM) · ▶️ [3B1B Ch.2 – The paradox of the derivative](https://www.youtube.com/watch?v=9vKqVkMQHKk) | Giải thích được $dy/dx$ bằng lời |
| [ ] | **T3** | Giới hạn (*limit*): định nghĩa trực giác, giới hạn một phía (*one-sided limit*), ước lượng từ đồ thị và bảng. | 🧩 [Khan BC Unit 1 – Limits and continuity](https://www.khanacademy.org/math/ap-calculus-bc/bc-limits-new) (làm các bài đầu tới hết *Estimating limits from graphs/tables*) · 📘 [OS1 §2.2 The Limit of a Function](https://openstax.org/books/calculus-volume-1/pages/2-2-the-limit-of-a-function) | Tính được giới hạn đơn giản |
| [ ] | **T4** | Quy tắc giới hạn (*limit*); tính liên tục (*continuity*); giới hạn và $\varepsilon$–$\delta$ (chỉ cần hiểu ý tưởng). | 📘 [OS1 §2.3 The Limit Laws](https://openstax.org/books/calculus-volume-1/pages/2-3-the-limit-laws) · 📘 [OS1 §2.4 Continuity](https://openstax.org/books/calculus-volume-1/pages/2-4-continuity) · ▶️ [3B1B Ch.7 – Limits, L'Hôpital, epsilon-delta](https://www.youtube.com/watch?v=kfF40MiS7zA) | Nhận ra điểm gián đoạn |
| [ ] | **T5** | Định nghĩa đạo hàm (*derivative*) $f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}{h}$; cát tuyến (*secant line*) và tiếp tuyến (*tangent line*). | 📘 [OS1 §3.1 Defining the Derivative](https://openstax.org/books/calculus-volume-1/pages/3-1-defining-the-derivative) · 🧩 [Khan BC Unit 2 – Differentiation: definition and basic rules](https://www.khanacademy.org/math/ap-calculus-bc/bc-differentiation-1-new) (các bài *Average vs instantaneous rate*, *Secant lines*, *Derivative definition*) | Tính $f'$ từ định nghĩa cho $x^2$, $1/x$ |
| [ ] | **T6** | Đạo hàm (*derivative*) là một hàm số (*function*); công thức đạo hàm qua hình học ($x^n$, $\sin$). | 📘 [OS1 §3.2 The Derivative as a Function](https://openstax.org/books/calculus-volume-1/pages/3-2-the-derivative-as-a-function) · ▶️ [3B1B Ch.3 – Derivative formulas through geometry](https://www.youtube.com/watch?v=S0_qX4VJhMQ) | Vẽ phác $f'$ từ đồ thị $f$ |

<a id="w01-t7"></a>
**Bài tập tay (T7)**
- [ ] OS1 §2.2 + §2.4: mỗi mục **8 bài lẻ** (cuối trang mục).
- [ ] OS1 §3.1 + §3.2: mỗi mục **8 bài lẻ** (tính đạo hàm bằng định nghĩa, phương trình tiếp tuyến).
- [ ] Hoàn thành bài luyện tập trong 🧩 [Khan BC Unit 1](https://www.khanacademy.org/math/ap-calculus-bc/bc-limits-new) phần đã học.

<a id="w01-cn"></a>
**Python (CN)**
- [ ] Viết `num_diff(f, x, h)` theo sai phân tiến $\frac{f(x+h)-f(x)}{h}$ và sai phân trung tâm $\frac{f(x+h)-f(x-h)}{2h}$.
- [ ] Vẽ đồ thị **log-log của sai số theo $h$** (từ $10^{-1}$ tới $10^{-15}$) cho $f=\sin$ tại $x=1$. Quan sát sai số giảm rồi tăng lại: đó là sai số cắt cụt so với sai số làm tròn dấu phẩy động. Đây là lý do gradient check dùng $h\approx10^{-5}$.
- [ ] Vẽ $f(x)=x^3-2x$ cùng tiếp tuyến tại 3 điểm.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w02"></a>
### Tuần 2 — Quy tắc đạo hàm (*Differentiation rules*) & Chain Rule

<a id="w02-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Trực quan quy tắc tích (*product rule*) và **Chain Rule**. | ▶️ [3B1B Ch.4 – Visualizing the chain rule and product rule](https://www.youtube.com/watch?v=YG15m2VwSjA) | Giải thích chain rule bằng "chuỗi các thay đổi nhỏ" |
| [ ] | **T3** | Quy tắc lũy thừa (*power rule*), tổng, tích, thương; số $e$ và vì sao $(e^x)'=e^x$. | 📘 [OS1 §3.3 Differentiation Rules](https://openstax.org/books/calculus-volume-1/pages/3-3-differentiation-rules) · ▶️ [3B1B Ch.5 – What's so special about e?](https://www.youtube.com/watch?v=m2MIpDrF7Es) | Đạo hàm đa thức và phân thức nhanh |
| [ ] | **T4** | **Chain Rule** (trọng tâm): $\frac{d}{dx}f(g(x))=f'(g(x))g'(x)$. | 📘 [OS1 §3.6 The Chain Rule](https://openstax.org/books/calculus-volume-1/pages/3-6-the-chain-rule) · 🧩 [Khan BC Unit 3 – Chain rule lesson](https://www.khanacademy.org/math/ap-calculus-bc/bc-differentiation-2-new/bc-3-1b) | Đạo hàm hàm hợp 3 lớp |
| [ ] | **T5** | Đạo hàm (*derivative*) $e^x$, $a^x$, $\ln x$, $\log_a x$; **đạo hàm sigmoid, tanh, softplus**. | 📘 [OS1 §3.9 Derivatives of Exponential and Logarithmic Functions](https://openstax.org/books/calculus-volume-1/pages/3-9-derivatives-of-exponential-and-logarithmic-functions) · 📘 [OS1 §3.5 Derivatives of Trig Functions](https://openstax.org/books/calculus-volume-1/pages/3-5-derivatives-of-trigonometric-functions) (lướt) | $\sigma'=\sigma(1-\sigma)$, $\tanh'=1-\tanh^2$ |
| [ ] | **T6** | Đạo hàm ẩn (*implicit differentiation*) (lướt); **xem trước backprop**: chain rule trong mạng nơ-ron. | ▶️ [3B1B Ch.6 – Implicit differentiation](https://www.youtube.com/watch?v=qb40J4N1fa4) (tùy chọn) · ▶️ [3B1B DL Ch.4 – Backpropagation calculus](https://www.youtube.com/watch?v=tIeHLnjs5U8) | Viết $\partial C/\partial w$ cho mạng 1 nơ-ron |

<a id="w02-t7"></a>
**Bài tập tay (T7)**
- [ ] OS1 §3.3: **10 bài lẻ**. OS1 §3.6: **12 bài lẻ** (ưu tiên hàm hợp nhiều lớp). OS1 §3.9: **10 bài lẻ**.
- [ ] Tự suy ra: $\frac{d}{dx}\ln(1+e^x)$, $\frac{d}{dx}\sigma(x)$, $\frac{d}{dx}\tanh(x)$, $\frac{d}{dw}(\sigma(wx+b)-t)^2$.
- [ ] Hoàn thành bài luyện tập trong 🧩 [Khan BC Unit 3 – bc-3-1b](https://www.khanacademy.org/math/ap-calculus-bc/bc-differentiation-2-new/bc-3-1b).

<a id="w02-cn"></a>
**Python (CN)**
- [ ] Cài đặt forward của $z=wx+b$, $a=\sigma(z)$, $L=(a-t)^2$ bằng NumPy.
- [ ] Tính tay $\partial L/\partial w=2(a-t)\,a(1-a)\,x$ và $\partial L/\partial b$, rồi so với `torch.autograd` (`requires_grad=True`, `L.backward()`) và với `num_diff` của Tuần 1.
- [ ] Chạy 100 bước GD cập nhật $w, b$ và vẽ đường loss.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w03"></a>
### Tuần 3 — Ứng dụng đạo hàm (*Applications of derivatives*): cực trị (*Extrema*), tính lồi (*Convexity*), Gradient Descent

<a id="w03-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Đạo hàm bậc cao (*higher-order derivatives*); **xấp xỉ tuyến tính (*linear approximation*)** $f(x)\approx f(a)+f'(a)(x-a)$. | ▶️ [3B1B Ch.10 – Higher order derivatives](https://www.youtube.com/watch?v=BLkz5LGWihw) · 📘 [OS1 §4.2 Linear Approximations and Differentials](https://openstax.org/books/calculus-volume-1/pages/4-2-linear-approximations-and-differentials) | Xấp xỉ $\sqrt{4.1}$ |
| [ ] | **T3** | Cực trị (*extrema*) địa phương/toàn cục, điểm tới hạn (*critical point*). | 📘 [OS1 §4.3 Maxima and Minima](https://openstax.org/books/calculus-volume-1/pages/4-3-maxima-and-minima) · 🧩 [Khan BC Unit 5 – Analytical applications of differentiation](https://www.khanacademy.org/math/ap-calculus-bc/bc-diff-analytical-applications-new) (các bài *Extreme value theorem*, *Critical points*) | Tìm cực trị của đa thức bậc 3 |
| [ ] | **T4** | Tính đơn điệu (*monotonicity*), **lồi/lõm (convexity)**, điểm uốn (*inflection point*), kiểm định đạo hàm bậc 2 (*second derivative test*). | 📘 [OS1 §4.5 Derivatives and the Shape of a Graph](https://openstax.org/books/calculus-volume-1/pages/4-5-derivatives-and-the-shape-of-a-graph) · 🧩 Khan BC Unit 5 (các bài *Concavity*, *Second derivative test*) | Nêu được: $f''\ge0$ thì $f$ lồi, nên mọi cực tiểu địa phương đều là toàn cục |
| [ ] | **T5** | **Phương pháp Newton (*Newton's method*)** 1D; **Gradient Descent** trực quan. | 📘 [OS1 §4.9 Newton's Method](https://openstax.org/books/calculus-volume-1/pages/4-9-newtons-method) · ▶️ [3B1B DL Ch.2 – Gradient descent, how neural networks learn](https://www.youtube.com/watch?v=IHZwWFHWa-w) | So sánh cập nhật của GD và Newton |
| [ ] | **T6** | Gradient Descent từng bước, learning rate. | ▶️ [StatQuest – Gradient Descent, Step-by-Step](https://www.youtube.com/watch?v=sDv4f4s2SB8) · 📘 [OS1 §4.7 Applied Optimization Problems](https://openstax.org/books/calculus-volume-1/pages/4-7-applied-optimization-problems) (đọc 2 ví dụ) | Tự chạy tay 3 bước GD |

<a id="w03-t7"></a>
**Bài tập tay (T7)**
- [ ] OS1 §4.2: **6 bài lẻ**. §4.3: **8 bài lẻ**. §4.5: **10 bài lẻ** (tính lồi, điểm uốn). §4.7: **4 bài lẻ**.
- [ ] Phân tích $f(x)=x^4-3x^3+2$: $f'(x)=x^2(4x-9)$. Tìm điểm tới hạn; giải thích vì sao $x=0$ **không** phải cực trị (điểm uốn có $f'=0$) và $x=9/4$ là cực tiểu.
- [ ] Làm bài luyện tập 🧩 [Khan BC Unit 5](https://www.khanacademy.org/math/ap-calculus-bc/bc-diff-analytical-applications-new).

<a id="w03-cn"></a>
**Python (CN)**
- [ ] Viết GD 1 biến cho $f(x)=x^4-3x^3+2$ với `lr ∈ {0.001, 0.01, 0.05, 0.1}`; vẽ quỹ đạo $x_t$ và $f(x_t)$.
- [ ] Khởi tạo $x_0=0.1$: quan sát GD **bò rất chậm** gần $x=0$ vì gradient gần bằng 0. Đây là phiên bản 1D của vùng phẳng và điểm yên ngựa trong DL.
- [ ] Viết Newton 1D $x\leftarrow x-f'(x)/f''(x)$ và so sánh số bước hội tụ.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w04"></a>
### Tuần 4 — Tích phân (*Integral*) & định lý cơ bản của giải tích (*Fundamental Theorem of Calculus*)

<a id="w04-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Tích phân (*integral*) là diện tích tích lũy; ý tưởng định lý cơ bản (*Fundamental Theorem of Calculus*). | ▶️ [3B1B Ch.8 – Integration and the fundamental theorem of calculus](https://www.youtube.com/watch?v=rfG8ce4nNh0) · 🧩 [Khan – Riemann sums in summation notation](https://www.khanacademy.org/math/ap-calculus-ab/ab-integration-new/a/riemann-sums-with-summation-notation) | Viết tổng Riemann bằng $\sum$ |
| [ ] | **T3** | Tổng Riemann (*Riemann sum*) và tích phân xác định (*definite integral*). | 📘 [OS1 §5.1 Approximating Areas](https://openstax.org/books/calculus-volume-1/pages/5-1-approximating-areas) · 📘 [OS1 §5.2 The Definite Integral](https://openstax.org/books/calculus-volume-1/pages/5-2-the-definite-integral) · 🧩 [Khan – Definite integral as limit of Riemann sum](https://en.khanacademy.org/math/ap-calculus-ab/ab-integration-new/ab-6-3/v/riemann-sums-and-integrals) | Tính tổng trái/phải |
| [ ] | **T4** | **Định lý cơ bản của giải tích (*Fundamental Theorem of Calculus*)**; nguyên hàm (*antiderivative*) cơ bản. | 📘 [OS1 §5.3 The Fundamental Theorem of Calculus](https://openstax.org/books/calculus-volume-1/pages/5-3-the-fundamental-theorem-of-calculus) · ▶️ [3B1B Ch.9 – What does area have to do with slope?](https://www.youtube.com/watch?v=FnJqaIESC2s) | $\int_a^b f=F(b)-F(a)$ |
| [ ] | **T5** | **Đổi biến (u-substitution)**. | 📘 [OS1 §5.5 Substitution](https://openstax.org/books/calculus-volume-1/pages/5-5-substitution) · 🧩 [Khan – u-substitution: definite integrals](https://www.khanacademy.org/math/ap-calculus-ab/ab-integration-new/ab-6-9/v/u-substitution-definite-integrals) | $\int x e^{-x^2}dx$ |
| [ ] | **T6** | **Tích phân từng phần (*integration by parts*)** (quy tắc LIPET). | 🧩 [Khan – Integration by parts (review)](https://www.khanacademy.org/math/ap-calculus-bc/bc-integration-new/bc-6-11/a/integration-by-parts-review) · 🧩 [Khan – Integrating by parts intro (video)](https://www.khanacademy.org/math/ap-calculus-bc/bc-integration-new/bc-6-11/v/deriving-integration-by-parts-formula) · 📘 [OS2 §3.1 Integration by Parts](https://openstax.org/books/calculus-volume-2/pages/3-1-integration-by-parts) | $\int x e^{x}dx$, $\int \ln x\,dx$ |

<a id="w04-t7"></a>
**Bài tập tay (T7)**
- [ ] OS1 §5.2: **6 bài lẻ**. §5.3: **8 bài lẻ**. §5.5: **10 bài lẻ**.
- [ ] OS2 §3.1: **10 bài lẻ**, ưu tiên dạng $x^n e^{ax}$ và $x^n\ln x$. **Bỏ qua** các bài lượng giác phức tạp.
- [ ] Kiểm tra kết quả bằng [WolframAlpha](https://www.wolframalpha.com/) (`integrate x*exp(-x^2) dx`).

<a id="w04-cn"></a>
**Python (CN)**
- [ ] Đọc nhanh 📘 [OS2 §3.6 Numerical Integration](https://openstax.org/books/calculus-volume-2/pages/3-6-numerical-integration). Cài đặt quy tắc hình thang và Simpson.
- [ ] Tính $\int_{-1.96}^{1.96}\mathcal N(x;0,1)dx\approx0.95$ bằng hai cách trên và so với `scipy.integrate.quad`. Vẽ sai số theo số khoảng chia $n$.
- [ ] Kiểm chứng định lý cơ bản bằng số: lấy đạo hàm số của $F(x)=\int_0^x f$ và so với $f$.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w05"></a>
### Tuần 5 — Tích phân suy rộng (*Improper integral*), chuỗi Taylor (*Taylor series*) & 🏁 kiểm tra GĐ1

<a id="w05-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | **Tích phân suy rộng (*improper integral*)** cận $\pm\infty$, hội tụ/phân kỳ. | 📘 [OS2 §3.7 Improper Integrals](https://openstax.org/books/calculus-volume-2/pages/3-7-improper-integrals) · 🧩 [Khan – Introduction to improper integrals](https://en.khanacademy.org/math/ap-calculus-bc/bc-integration-new/bc-6-13/v/introduction-to-improper-integrals) | $\int_0^\infty e^{-\lambda x}dx=1/\lambda$ |
| [ ] | **T3** | Tích phân hàm mũ/log (*integrals of exp/log*); **vì sao có $\pi$ trong phân phối chuẩn (*normal distribution*)** ($\int e^{-x^2}=\sqrt\pi$). | 📘 [OS1 §5.6 Integrals Involving Exponential and Log Functions](https://openstax.org/books/calculus-volume-1/pages/5-6-integrals-involving-exponential-and-logarithmic-functions) · ▶️ [3B1B – Why π is in the normal distribution](https://www.youtube.com/watch?v=cy8r7WSuT1I) | Hiểu hằng số chuẩn hóa $\frac{1}{\sqrt{2\pi}\sigma}$ |
| [ ] | **T4** | **Chuỗi Taylor (*Taylor series*)**: ý tưởng xấp xỉ bằng đa thức. | ▶️ [3B1B Ch.11 – Taylor series](https://www.youtube.com/watch?v=3d6DsjIBzJ4) · 🧩 [Khan – Taylor & Maclaurin series formula (intro)](https://www.khanacademy.org/math/ap-calculus-bc/bc-series-new/bc-10-11/v/maclaurin-and-taylor-series-intuition) · 🧩 [Khan – Visualizing Taylor polynomial approximations](https://www.khanacademy.org/math/ap-calculus-bc/bc-series-new/bc-10-11/v/visualizing-taylor-series-for-e-x) | Viết Taylor bậc 2 quanh $a$ |
| [ ] | **T5** | Maclaurin của $e^x$, $\sin$, $\cos$, $\ln(1+x)$. | 📘 [OS2 §6.3 Taylor and Maclaurin Series](https://openstax.org/books/calculus-volume-2/pages/6-3-taylor-and-maclaurin-series) · 🧩 [Khan – Maclaurin series of eˣ](https://www.khanacademy.org/math/ap-calculus-bc/bc-series-new/bc-10-14/v/taylor-series-at-0-maclaurin-for-e-to-the-x) · 🧩 [Khan – Practice: Maclaurin of sin, cos, eˣ](https://www.khanacademy.org/math/ap-calculus-bc/bc-series-new/bc-10-14/e/maclaurin-series-for-sin-x--cos-x--and-e-x) | $\ln(1+x)\approx x-\frac{x^2}{2}$ |
| [ ] | **T6** | 🏁 **Ôn tập GĐ1** và làm thử [mốc kiểm tra GĐ1](#cp1); (tùy chọn) góc nhìn khác về đạo hàm (*derivative*). | ▶️ [3B1B Ch.12 – The other way to visualize derivatives](https://www.youtube.com/watch?v=CfW845LNObM) (tùy chọn) | Đánh dấu câu nào còn yếu |

<a id="w05-t7"></a>
**Bài tập tay (T7)**
- [ ] OS2 §3.7: **8 bài lẻ**. OS2 §6.3: **8 bài lẻ**.
- [ ] 🏁 Làm **[Mốc kiểm tra GĐ1](#cp1)** trên giấy, không xem tài liệu. Câu nào sai thì quay lại tuần tương ứng.

<a id="w05-cn"></a>
**Python (CN)**
- [ ] Vẽ $e^x$ cùng các đa thức Taylor bậc 1, 3, 5 quanh 0; vẽ $\ln(1+x)$ cùng Taylor bậc 1, 2.
- [ ] Monte Carlo: ước lượng $\pi$ bằng cách gieo điểm ngẫu nhiên trong hình vuông; vẽ log sai số theo log $N$ và thấy độ dốc $\approx -1/2$.
- [ ] Tính $E[X]=\int_0^\infty x\lambda e^{-\lambda x}dx$ bằng `quad` và bằng Monte Carlo (`np.random.exponential`), so với $1/\lambda$.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w06"></a>
### Tuần 6 — Vector, độc lập tuyến tính (*Linear independence*), chuẩn (*Norm*) & tích vô hướng (*Dot product*)

<a id="w06-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Vector (3 góc nhìn: mũi tên, danh sách số, phần tử không gian); tổ hợp tuyến tính (*linear combination*), span, cơ sở (*basis*). | ▶️ [3B1B LA Ch.1 – Vectors](https://www.youtube.com/watch?v=fNk_zzaMoSs) · ▶️ [3B1B LA Ch.2 – Linear combinations, span, and basis vectors](https://www.youtube.com/watch?v=k7RM-ot2NWY) | Mô tả span của 2 vector trong $\mathbb R^3$ |
| [ ] | **T3** | Span và độc lập tuyến tính (*linear independence*) (bài giảng + luyện tập). | 🧩 [Khan – Linear combinations and span](https://www.khanacademy.org/math/linear-algebra/vectors-and-spaces/linear-combinations/v/linear-combinations-and-span) · 🧩 [Khan – Introduction to linear independence](https://www.khanacademy.org/math/linear-algebra/vectors-and-spaces/linear-independence/v/linear-algebra-introduction-to-linear-independence) | Kiểm tra 3 vector có độc lập không |
| [ ] | **T4** | Không gian vector (*vector space*), không gian con (*subspace*), cơ sở (*basis*), **hạng (*rank*)**. | 🧩 [Khan – Basis of a subspace](https://www.khanacademy.org/math/linear-algebra/vectors-and-spaces/subspace-basis/v/linear-algebra-basis-of-a-subspace) · 📘 [MML §2.4–2.6 Vector Spaces, Linear Independence, Basis and Rank (trang 41–53)](https://mml-book.github.io/book/mml-book.pdf#page=41) | Tìm một cơ sở cho span |
| [ ] | **T5** | **Tích vô hướng** và đối ngẫu (*duality*) (dot product là một phép chiếu). | ▶️ [3B1B LA Ch.9 – Dot products and duality](https://www.youtube.com/watch?v=LyGKycYT2v0) · 🧩 [Khan – Vectors and spaces unit](https://www.khanacademy.org/math/linear-algebra/vectors-and-spaces) (lesson *Vector dot and cross products*, chỉ học phần dot) | $a\cdot b=\lVert a\rVert\lVert b\rVert\cos\theta$ |
| [ ] | **T6** | **Chuẩn (*norm*) $L_1, L_2, L_\infty$**, tích trong (*inner product*) tổng quát, khoảng cách, góc, trực giao (*orthogonal*), **cosine similarity**. | 📘 [MML §3.1–3.4 Norms, Inner Products, Lengths and Distances, Angles and Orthogonality (trang 77–83)](https://mml-book.github.io/book/mml-book.pdf#page=77) | Tính được 3 loại chuẩn |

<a id="w06-t7"></a>
**Bài tập tay (T7)**
- [ ] 📘 [MML Exercises Ch.2 (trang 70)](https://mml-book.github.io/book/mml-book.pdf#page=70): **Bài 2.9** (không gian con), **2.10** (độc lập tuyến tính), **2.11** (tổ hợp tuyến tính), **2.12**, **2.15** (cơ sở, giao của hai không gian con).
- [ ] 📘 [MML Exercises Ch.3 (trang 102)](https://mml-book.github.io/book/mml-book.pdf#page=102): **Bài 3.1, 3.2** (tích trong), **3.3** (khoảng cách), **3.4** (góc), **3.9** (Cauchy–Schwarz).
- [ ] 15 bài tự luyện: chuẩn $L_1/L_2/L_\infty$ của 5 vector; góc giữa 5 cặp vector; kiểm tra độc lập tuyến tính của 5 bộ vector.
- [ ] Vẽ tay "quả cầu đơn vị" $\lVert x\rVert_1=1$, $\lVert x\rVert_2=1$, $\lVert x\rVert_\infty=1$ trong $\mathbb R^2$ (sẽ dùng lại ở Tuần 15).

<a id="w06-cn"></a>
**Python (CN)**
- [ ] Biểu diễn 10 người dùng × 8 bộ phim thành ma trận rating; viết `cosine_sim(u, v)` và `euclidean(u, v)`; tìm top-3 người giống nhau nhất.
- [ ] Viết ma trận khoảng cách $N\times N$ **chỉ bằng broadcasting**, dựa trên $\lVert x-y\rVert^2=\lVert x\rVert^2+\lVert y\rVert^2-2x^Ty$; so sánh tốc độ với vòng lặp `for` khi $N=2000$.
- [ ] Kiểm tra độc lập tuyến tính bằng `np.linalg.matrix_rank`.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w07"></a>
### Tuần 7 — Ma trận (*Matrix*) & phép biến đổi tuyến tính (*Linear transformation*)

<a id="w07-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Ma trận (*matrix*) là phép biến đổi (*transformation*); nhân ma trận (*matrix multiplication*) là hợp các phép biến đổi. | ▶️ [3B1B LA Ch.3 – Linear transformations and matrices](https://www.youtube.com/watch?v=kYB8IZa5AuE) · ▶️ [3B1B LA Ch.4 – Matrix multiplication as composition](https://www.youtube.com/watch?v=XkY2DOUCWMU) | Đọc được cột của ma trận là ảnh của các vector cơ sở |
| [ ] | **T3** | Phép biến đổi tuyến tính (*linear transformation*) dưới dạng $Ax$; ví dụ xoay, chiếu, co giãn; hợp phép biến đổi (*transformation*). | 🧩 [Khan – Linear transformations as matrix-vector products](https://www.khanacademy.org/math/linear-algebra/matrix-transformations/linear-transformations/v/linear-transformations-as-matrix-vector-products) · 🧩 [Khan – Introduction to projections](https://www.khanacademy.org/math/linear-algebra/matrix-transformations/lin-trans-examples/v/introduction-to-projections) · 🧩 [Khan – Matrix product examples](https://www.khanacademy.org/math/linear-algebra/matrix-transformations/composition-of-transformations/v/linear-algebra-matrix-product-examples) | Viết ma trận xoay góc $\theta$ |
| [ ] | **T4** | **Định thức (*determinant*)** (hệ số co giãn thể tích), ma trận nghịch đảo (*inverse matrix*), không gian cột (*column space*)/hạt nhân (giới thiệu). | ▶️ [3B1B LA Ch.6 – The determinant](https://www.youtube.com/watch?v=Ip3X9LOh2dk) · ▶️ [3B1B LA Ch.7 – Inverse matrices, column space and null space](https://www.youtube.com/watch?v=uQhTuRlWMxw) · 🧩 [Khan – Formula for 2x2 inverse](https://en.khanacademy.org/math/linear-algebra/matrix-transformations/inverse-of-matrices/v/linear-algebra-formula-for-2x2-inverse) · 🧩 [Khan – 3x3 determinant](https://www.khanacademy.org/math/linear-algebra/matrix-transformations/inverse-of-matrices/v/linear-algebra-3x3-determinant) | $\det=0$ tương đương không khả nghịch |
| [ ] | **T5** | Chuyển vị (*transpose*), $(AB)^T=B^TA^T$; **vết (*trace*)** và $\mathrm{tr}(AB)=\mathrm{tr}(BA)$; định thức (*determinant*) và vết dưới góc nhìn trị riêng (*eigenvalue*) (xem trước). | 🧩 [Khan – Transpose of a matrix](https://www.khanacademy.org/math/linear-algebra/matrix-transformations/matrix-transpose/v/linear-algebra-transpose-of-a-matrix) · 📘 [MML §2.2 Matrices (trang 28–32)](https://mml-book.github.io/book/mml-book.pdf#page=28) · 📘 [MML §4.1 Determinant and Trace (trang 105–110)](https://mml-book.github.io/book/mml-book.pdf#page=105) | Chứng minh được $(AB)^{-1}=B^{-1}A^{-1}$ |
| [ ] | **T6** | Ma trận không vuông (*non-square matrix*); **đổi cơ sở (*change of basis*)**; ký hiệu (*notation*) Einstein và `einsum`. | ▶️ [3B1B LA Ch.8 – Nonsquare matrices](https://www.youtube.com/watch?v=v8VSDg_WQlA) · ▶️ [3B1B LA Ch.13 – Change of basis](https://www.youtube.com/watch?v=P2LTAUO1TdA) · ▶️ [Einsum Is All You Need (Aladdin Persson)](https://www.youtube.com/watch?v=pkVwUVEHmfI) · 📄 [numpy.einsum docs](https://numpy.org/doc/stable/reference/generated/numpy.einsum.html) | Viết `einsum` cho matmul, trace, outer product |

<a id="w07-t7"></a>
**Bài tập tay (T7)**
- [ ] Nhân 5 cặp ma trận $3\times3$; tính 5 định thức $3\times3$ (khai triển cofactor); tìm nghịch đảo 3 ma trận $2\times2$ và 2 ma trận $3\times3$ (bằng Gauss–Jordan).
- [ ] Chứng minh $\mathrm{tr}(AB)=\mathrm{tr}(BA)$ cho trường hợp tổng quát dùng $\sum$; suy ra $x^TAx=\mathrm{tr}(Axx^T)$.
- [ ] 📘 [MML Exercises Ch.4 (trang 143)](https://mml-book.github.io/book/mml-book.pdf#page=143): **Bài 4.1, 4.2** (định thức). 📘 [MML Exercises Ch.2 (trang 70)](https://mml-book.github.io/book/mml-book.pdf#page=70): **Bài 2.4** (nhân ma trận), **2.8** (nghịch đảo), **2.17** (ma trận của ánh xạ, hạng, kernel, image), **2.20** (đổi cơ sở).
- [ ] Làm các bài luyện tập trong 🧩 [Khan – Matrix transformations unit](https://www.khanacademy.org/math/linear-algebra/matrix-transformations).

<a id="w07-cn"></a>
**Python (CN)**
- [ ] Đọc ảnh bằng `matplotlib.image.imread`, lấy tọa độ pixel thành ma trận $2\times N$, áp dụng ma trận xoay, kéo nghiêng (shear) và lật; vẽ lại kết quả.
- [ ] `einsum`: viết batch matmul `'bij,bjk->bik'` và attention scores `'bqd,bkd->bqk'` cho $Q,K\in\mathbb R^{B\times T\times d}$; kiểm tra bằng `Q @ K.transpose(0,2,1)`.
- [ ] Kiểm chứng $\det(AB)=\det A\det B$ và $\mathrm{tr}(AB)=\mathrm{tr}(BA)$ bằng số với ma trận ngẫu nhiên.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w08"></a>
### Tuần 8 — Hệ phương trình (*System of linear equations*), 4 không gian con (*Four fundamental subspaces*), phép chiếu (*Projection*) & bình phương tối thiểu (*Least squares*)

<a id="w08-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Hệ phương trình tuyến tính (*system of linear equations*), **khử Gauss (*Gaussian elimination*)**, dạng bậc thang rút gọn (*reduced row echelon form*), nghiệm tổng quát. | 📘 [MML §2.1 + §2.3 Systems of Linear Equations (trang 25–27, 33–40)](https://mml-book.github.io/book/mml-book.pdf#page=25) · ▶️ [MIT 18.06 Lec 1 – The Geometry of Linear Equations](https://www.youtube.com/watch?v=J7DzL2_Na80) | Giải hệ $3\times3$ bằng khử Gauss |
| [ ] | **T3** | Không gian cột (*column space*) $C(A)$, không gian hạt nhân (*null space*) $N(A)$, **hạng (*rank*)**; **4 không gian con (*four fundamental subspaces*) cơ bản**. | 🧩 [Khan – Column space of a matrix](https://www.khanacademy.org/math/linear-algebra/vectors-and-spaces/null-column-space/v/column-space-of-a-matrix) · 🧩 [Khan – Dimension of the column space or rank](https://www.khanacademy.org/math/linear-algebra/vectors-and-spaces/null-column-space/v/dimension-of-the-column-space-or-rank) · ▶️ [MIT 18.06 Lec 10 – The Four Fundamental Subspaces](https://www.youtube.com/watch?v=nHlE7EgJFds) | Nêu được $\dim C(A)+\dim N(A)=n$ |
| [ ] | **T4** | Trực giao (*orthogonal*) giữa các không gian con (*subspace*); **chiếu lên không gian con (*projection onto a subspace*)**. | ▶️ [MIT 18.06 Lec 15 – Projections onto Subspaces](https://www.youtube.com/watch?v=Y_Ac6KiQ1t0) · 🧩 [Khan – Visualizing a projection onto a plane](https://www.khanacademy.org/math/linear-algebra/alternate-bases/orthogonal-projections/v/linear-alg-visualizing-a-projection-onto-a-plane) · ▶️ [MIT 18.06 Lec 14 – Orthogonal Vectors and Subspaces](https://www.youtube.com/watch?v=YzZUIYRCE38) *(tùy chọn)* | $P=A(A^TA)^{-1}A^T$ |
| [ ] | **T5** | **Bình phương tối thiểu (*least squares*)** = chiếu $y$ lên $C(X)$; phương trình chuẩn (*norm*). | ▶️ [MIT 18.06 Lec 16 – Projection Matrices and Least Squares](https://www.youtube.com/watch?v=osh80YCg_GM) · 🧩 [Khan – Projection is closest vector in subspace](https://www.khanacademy.org/math/linear-algebra/alternate-bases/orthogonal-projections/v/linear-alg-projection-is-closest-vector-in-subspace) · 📘 [MML §3.8 Orthogonal Projections (trang 87–96)](https://mml-book.github.io/book/mml-book.pdf#page=87) | Suy ra $X^TX\hat w=X^Ty$ |
| [ ] | **T6** | Ma trận trực giao (*orthogonal matrix*), **Gram–Schmidt**, phân rã **QR**; ý tưởng hồi quy tuyến tính (*linear regression*). | ▶️ [MIT 18.06 Lec 17 – Orthogonal Matrices and Gram-Schmidt](https://www.youtube.com/watch?v=0MtwqhIwdrI) · 🧩 [Khan – The Gram-Schmidt process](https://www.khanacademy.org/math/linear-algebra/alternate-bases/orthonormal-basis/v/linear-algebra-the-gram-schmidt-process) · ▶️ [StatQuest – Fitting a Line (Least Squares)](https://www.youtube.com/watch?v=PaFPbb66DxQ) | Trực chuẩn hóa 3 vector |

<a id="w08-t7"></a>
**Bài tập tay (T7)**
- [ ] Giải 4 hệ $3\times3$ bằng khử Gauss (có trường hợp vô nghiệm và vô số nghiệm); tìm cơ sở của $N(A)$ và $C(A)$ cho 3 ma trận.
- [ ] Chiếu một vector lên đường thẳng và lên mặt phẳng trong $\mathbb R^3$ (2 bài mỗi loại).
- [ ] **Fit tay** đường thẳng $y=w_0+w_1x$ qua 4 điểm bằng phương trình chuẩn.
- [ ] Gram–Schmidt cho 3 vector trong $\mathbb R^3$, rồi viết thành $A=QR$.
- [ ] 📘 [MML Exercises Ch.2 (trang 70)](https://mml-book.github.io/book/mml-book.pdf#page=70): **Bài 2.5, 2.6** (khử Gauss), **2.13** (null space, số chiều). 📘 [MML Exercises Ch.3 (trang 102)](https://mml-book.github.io/book/mml-book.pdf#page=102): **Bài 3.5** (chiếu lên không gian con), **3.8** (Gram–Schmidt).

<a id="w08-cn"></a>
**Python (CN)**
- [ ] Sinh dữ liệu giá nhà giả lập ($y=Xw+\varepsilon$). Giải bằng 3 cách: (a) `np.linalg.inv(X.T@X)@X.T@y`, (b) `np.linalg.lstsq`, (c) `np.linalg.qr` rồi giải hệ tam giác.
- [ ] **Thí nghiệm ill-conditioning:** thêm một cột gần trùng cột khác (`x2 = x1 + 1e-8*noise`), in `np.linalg.cond(X)` và `cond(X.T@X)` (≈ bình phương), rồi so sai số của 3 cách.
- [ ] Vẽ dữ liệu, đường hồi quy và các vector phần dư (vuông góc với $C(X)$: kiểm tra $X^T r\approx0$).

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w09"></a>
### Tuần 9 — Trị riêng (*Eigenvalue*), ma trận đối xứng (*Symmetric matrix*), xác định dương (*Positive definite*, PD/PSD) & Cholesky

<a id="w09-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Trị riêng (*eigenvalue*) và vector riêng (*eigenvector*): trục bất biến; mẹo tính nhanh cho $2\times2$. | ▶️ [3B1B LA Ch.14 – Eigenvectors and eigenvalues](https://www.youtube.com/watch?v=PFDu9oVAE-g) · ▶️ [3B1B LA Ch.15 – A quick trick for computing eigenvalues](https://www.youtube.com/watch?v=e50Bj7jn9IQ) | $\lambda_1+\lambda_2=\mathrm{tr}$, $\lambda_1\lambda_2=\det$ |
| [ ] | **T3** | Đa thức đặc trưng (*characteristic polynomial*) $\det(A-\lambda I)=0$; không gian riêng (*eigenspace*). | 🧩 [Khan – Eigen-everything: Proof of formula for eigenvalues](https://www.khanacademy.org/math/linear-algebra/alternate-bases/eigen-everything/v/linear-algebra-proof-of-formula-for-determining-eigenvalues) (học tiếp các video sau trong lesson) · 📘 [MML §4.2 Eigenvalues and Eigenvectors (trang 111–119)](https://mml-book.github.io/book/mml-book.pdf#page=111) | Tìm eigen của ma trận $3\times3$ |
| [ ] | **T4** | **Chéo hóa (*diagonalization*)** $A=PDP^{-1}$; lũy thừa ma trận (*matrix powers*). | ▶️ [MIT 18.06 Lec 22 – Diagonalization and Powers of A](https://www.youtube.com/watch?v=13r9QY6cmjc) · 📘 [MML §4.4 Eigendecomposition and Diagonalization (trang 121–124)](https://mml-book.github.io/book/mml-book.pdf#page=121) · ▶️ [MIT 18.06 Lec 21 – Eigenvalues and Eigenvectors](https://www.youtube.com/watch?v=cdZnhQjJu4I) *(tùy chọn)* | Tính $A^{100}$ qua chéo hóa |
| [ ] | **T5** | **Ma trận đối xứng (*symmetric matrix*) & định lý phổ (*spectral theorem*)** $A=Q\Lambda Q^T$; **xác định dương (*positive definite*)** (PD/PSD). | ▶️ [MIT 18.06 Lec 25 – Symmetric Matrices and Positive Definiteness](https://www.youtube.com/watch?v=UCc9q_cAhho) | Nêu 3 tiêu chí PD: trị riêng $>0$, pivot $>0$, các định thức con chính $>0$ |
| [ ] | **T6** | **Dạng toàn phương (*quadratic form*)** $x^TAx$ và cực tiểu (*minimum*) (cầu nối sang Hessian); **Cholesky** $A=LL^T$. | ▶️ [MIT 18.06 Lec 27 – Positive Definite Matrices and Minima](https://www.youtube.com/watch?v=vF7eyJ2g3kU) · 📘 [MML §4.3 Cholesky Decomposition (trang 120)](https://mml-book.github.io/book/mml-book.pdf#page=120) | Phân biệt hình lòng chảo, yên ngựa và máng |

<a id="w09-t7"></a>
**Bài tập tay (T7)**
- [ ] Tìm trị riêng và vector riêng cho 4 ma trận $2\times2$ và 2 ma trận **đối xứng** $3\times3$; kiểm tra các vector riêng trực giao với nhau.
- [ ] Với 4 ma trận đối xứng, kiểm tra PD/PSD/không xác định bằng cả 3 tiêu chí.
- [ ] Cholesky bằng tay cho 1 ma trận $2\times2$ và 1 ma trận $3\times3$.
- [ ] Chứng minh: (a) $A^TA$ luôn PSD; (b) ma trận đối xứng có trị riêng thực.
- [ ] 📘 [MML Exercises Ch.4 (trang 143)](https://mml-book.github.io/book/mml-book.pdf#page=143): **Bài 4.3, 4.4** (không gian riêng), **4.5, 4.6, 4.7** (chéo hóa được hay không).

<a id="w09-cn"></a>
**Python (CN)**
- [ ] Cài đặt **power iteration** tìm trị riêng lớn nhất; so với `np.linalg.eigh`.
- [ ] Vẽ bề mặt 3D và contour của $x^TAx$ với $A$ PD, PSD, không xác định; vẽ các vector riêng đè lên contour (trùng với trục của elip).
- [ ] Chạy GD trên $f(x)=\frac12x^TAx$ với $A=\mathrm{diag}(1,\kappa)$, $\kappa\in\{1,10,100\}$; vẽ quỹ đạo zig-zag và số bước hội tụ theo $\kappa=\lambda_{\max}/\lambda_{\min}$ (cầu nối sang Tuần 14).

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w10"></a>
### Tuần 10 — SVD, xấp xỉ hạng thấp (*Low-rank approximation*), giả nghịch đảo (*Pseudo-inverse*), PCA & 🏁 kiểm tra GĐ2

<a id="w10-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | **SVD**: $A=U\Sigma V^T$, ý nghĩa hình học (xoay, co giãn, xoay). | ▶️ [Steve Brunton – SVD: Overview](https://www.youtube.com/watch?v=gXbThCXjZFM) · ▶️ [MIT 18.06 Lec 29 – Singular Value Decomposition](https://www.youtube.com/watch?v=TX_vooSnhm8) | Liên hệ được SVD với eigen của $A^TA$ |
| [ ] | **T3** | SVD chi tiết: SVD rút gọn, dạng tổng các ma trận hạng 1 (*rank-1 matrix*). | 📘 [MML §4.5 Singular Value Decomposition (trang 125–134)](https://mml-book.github.io/book/mml-book.pdf#page=125) · ▶️ [MIT 18.065 Lec 6 – SVD](https://www.youtube.com/watch?v=rYz83XPxiZo) *(tùy chọn)* | $A=\sum_i\sigma_iu_iv_i^T$ |
| [ ] | **T4** | **Xấp xỉ hạng thấp (Eckart–Young)**, nền tảng của nén dữ liệu và LoRA. | 📘 [MML §4.6 Matrix Approximation (trang 135–139)](https://mml-book.github.io/book/mml-book.pdf#page=135) · ▶️ [MIT 18.065 Lec 7 – Eckart-Young](https://www.youtube.com/watch?v=Y4f7K9XF04k) | Sai số $\lVert A-A_k\rVert_2=\sigma_{k+1}$ |
| [ ] | **T5** | **Chuẩn ma trận (*matrix norm*)**, **số điều kiện (*condition number*)** $\kappa=\sigma_{\max}/\sigma_{\min}$, **giả nghịch đảo (*pseudo-inverse*)** $A^+=V\Sigma^+U^T$. | ▶️ [Matrix Condition Number (Blake Tabian)](https://www.youtube.com/watch?v=GDYmWtWWtNQ) · ▶️ [MIT 18.06 Lec 33 – Pseudoinverse](https://www.youtube.com/watch?v=Go2aLo7ZOlU) · ▶️ [MIT 18.065 Lec 8 – Norms of Vectors and Matrices](https://www.youtube.com/watch?v=NcPUI7aPFhA) *(tùy chọn)* | Giải thích vì sao $\kappa$ lớn thì nghiệm nhạy với nhiễu |
| [ ] | **T6** | **PCA** từ góc nhìn phương sai cực đại (*maximum variance*); 🏁 ôn GĐ2. | ▶️ [StatQuest – PCA Step-by-Step](https://www.youtube.com/watch?v=FgakZw6K1QQ) · 📘 [MML §10.1–10.2 PCA (trang 324–330)](https://mml-book.github.io/book/mml-book.pdf#page=324) · 📘 [CS229 Linear Algebra Review](https://cs229.stanford.edu/section/cs229-linalg.pdf) (đọc lướt để ôn) | PCA = SVD của dữ liệu đã trừ trung bình |

<a id="w10-t7"></a>
**Bài tập tay (T7)**
- [ ] SVD bằng tay cho 2 ma trận $2\times2$ (qua eigen của $A^TA$ và $AA^T$).
- [ ] Tính giả nghịch đảo của một ma trận $2\times1$ và một ma trận hạng 1; kiểm tra $AA^+A=A$.
- [ ] 📘 [MML Exercises Ch.4 (trang 143)](https://mml-book.github.io/book/mml-book.pdf#page=143): **Bài 4.8, 4.9** (SVD), **4.10** (xấp xỉ hạng 1), **4.11** ($A^TA$ và $AA^T$ có cùng trị riêng khác 0).
- [ ] 🏁 Làm **[Mốc kiểm tra GĐ2](#cp2)** trên giấy.

<a id="w10-cn"></a>
**Python (CN)**
- [ ] Nén ảnh xám bằng `np.linalg.svd`: tái tạo với $k=5,10,30,50$; vẽ phổ $\sigma_i$ và % năng lượng $\sum_{i\le k}\sigma_i^2/\sum\sigma_i^2$; tính tỷ lệ nén $k(m+n+1)/(mn)$.
- [ ] **PCA từ đầu** (trừ trung bình → SVD → chiếu) trên `sklearn.datasets.load_digits`, vẽ 2D; so với `sklearn.decomposition.PCA`.
- [ ] **Minh họa LoRA:** với $W\in\mathbb R^{512\times512}$ và một cập nhật $\Delta W$ có hạng thấp cộng nhiễu, xấp xỉ $\Delta W\approx BA$ với hạng $r=4,8,16$; so số tham số và sai số.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w11"></a>
### Tuần 11 — Hàm nhiều biến (*Multivariable function*), đạo hàm riêng (*Partial derivative*), Gradient & đạo hàm có hướng (*Directional derivative*)

<a id="w11-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Hàm nhiều biến (*multivariable function*), mặt cong (*surface*) 3D, **đường đồng mức (*contour lines / level curves*)** (contour). | ▶️ [Khan – Multivariable functions](https://www.youtube.com/watch?v=TrcCbdWwCBc) · 📘 [OS3 §4.1 Functions of Several Variables](https://openstax.org/books/calculus-volume-3/pages/4-1-functions-of-several-variables) | Vẽ tay contour của $x^2+y^2$ và $x^2-y^2$ |
| [ ] | **T3** | **Đạo hàm riêng (*partial derivative*)**: giữ cố định các biến khác. | 🧩 [Khan – Partial derivatives, introduction (video)](https://www.khanacademy.org/math/multivariable-calculus/multivariable-derivatives/partial-derivatives/v/partial-derivatives-introduction) · 🧩 [Khan – Introduction to partial derivatives (article)](https://www.khanacademy.org/math/multivariable-calculus/multivariable-derivatives/partial-derivative-and-gradient-articles/a/introduction-to-partial-derivatives) · 📘 [OS3 §4.3 Partial Derivatives](https://openstax.org/books/calculus-volume-3/pages/4-3-partial-derivatives) | Tính $f_x, f_y, f_{xy}$ |
| [ ] | **T4** | **Vector Gradient** $\nabla f$; hướng tăng nhanh nhất; đạo hàm có hướng (*directional derivative*) $D_uf=\nabla f\cdot u$. | 🧩 [Khan – Gradient](https://www.khanacademy.org/math/multivariable-calculus/multivariable-derivatives/gradient-and-directional-derivatives/v/gradient) · ▶️ [Khan – Gradient and graphs](https://www.youtube.com/watch?v=_-02ze7tf08) · 🧩 [Khan – Directional derivative](https://en.khanacademy.org/math/multivariable-calculus/multivariable-derivatives/gradient-and-directional-derivatives/v/directional-derivative) · 🧩 [Khan – The gradient vector (article)](https://www.khanacademy.org/math/multivariable-calculus/multivariable-derivatives/partial-derivative-and-gradient-articles/a/the-gradient) | Chứng minh $\nabla f$ là hướng dốc nhất |
| [ ] | **T5** | Gradient trong ngôn ngữ ML (vector hàng, ký hiệu Jacobian). | 📘 [OS3 §4.6 Directional Derivatives and the Gradient](https://openstax.org/books/calculus-volume-3/pages/4-6-directional-derivatives-and-the-gradient) · 📘 [MML §5.1–5.2 Differentiation, Partial Differentiation and Gradients (trang 147–154)](https://mml-book.github.io/book/mml-book.pdf#page=147) | Đọc được quy ước ký hiệu của MML |
| [ ] | **T6** | **Mặt phẳng tiếp xúc (*tangent plane*)** và xấp xỉ tuyến tính (*linear approximation*) nhiều biến; gradient luôn vuông góc với đường đồng mức (*contour lines / level curves*). | 📘 [OS3 §4.4 Tangent Planes and Linear Approximations](https://openstax.org/books/calculus-volume-3/pages/4-4-tangent-planes-and-linear-approximations) · ▶️ [3B1B DL Ch.2 – Gradient descent](https://www.youtube.com/watch?v=IHZwWFHWa-w) (xem lại với góc nhìn nhiều biến) | $f(x+\Delta)\approx f(x)+\nabla f^T\Delta$ |

<a id="w11-t7"></a>
**Bài tập tay (T7)**
- [ ] OS3 §4.3: **10 bài lẻ**. §4.4: **6 bài lẻ**. §4.6: **8 bài lẻ**.
- [ ] 📘 [MML Exercises Ch.5 (trang 176)](https://mml-book.github.io/book/mml-book.pdf#page=176): **Bài 5.1, 5.2, 5.3** (ôn đạo hàm 1 biến: sigmoid, Gaussian) và **5.5** (đạo hàm riêng, kích thước của Jacobian).
- [ ] Tính gradient của hàm Rosenbrock $f(x,y)=(1-x)^2+100(y-x^2)^2$ bằng tay.

<a id="w11-cn"></a>
**Python (CN)**
- [ ] Dùng `np.meshgrid` vẽ bề mặt 3D (`plot_surface`) và contour của hàm Rosenbrock.
- [ ] Vẽ trường gradient bằng `plt.quiver` đè lên contour; xác nhận bằng hình rằng gradient vuông góc với đường đồng mức.
- [ ] Viết `num_grad(f, x)` (sai phân trung tâm theo từng chiều) và so với gradient tính tay.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w12"></a>
### Tuần 12 — Chain Rule nhiều biến, Jacobian & giải tích ma trận (*Matrix Calculus*)

<a id="w12-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | **Chain Rule nhiều biến**, dạng vector $\frac{d}{dt}f(g(t))=\nabla f\cdot g'(t)$. | 🧩 [Khan – Multivariable chain rule](https://www.khanacademy.org/math/multivariable-calculus/multivariable-derivatives/multivariable-chain-rule/v/multivariable-chain-rule) · ▶️ [Khan – Multivariable chain rule intuition](https://www.youtube.com/watch?v=hFvBZf-Jx28) · ▶️ [Khan – Vector form of the multivariable chain rule](https://www.youtube.com/watch?v=qZlBjnC3iro) · 📘 [OS3 §4.5 The Chain Rule](https://openstax.org/books/calculus-volume-3/pages/4-5-the-chain-rule) | Áp dụng chain rule cho $f(x(t),y(t))$ |
| [ ] | **T3** | **Ma trận (*matrix*) Jacobian**: xấp xỉ tuyến tính (*linear approximation*) địa phương của hàm $\mathbb R^n\to\mathbb R^m$. | ▶️ [Khan – Jacobian prerequisite knowledge](https://www.youtube.com/watch?v=VmfTXVG9S0U) · 🧩 [Khan – Local linearity for a multivariable function](https://www.khanacademy.org/math/multivariable-calculus/multivariable-derivatives/jacobian/v/local-linearity-for-a-multivariable-function) · ▶️ [Khan – The Jacobian matrix](https://www.youtube.com/watch?v=bohL918kXQk) · 📘 [MML §5.3 Gradients of Vector-Valued Functions (trang 155–160)](https://mml-book.github.io/book/mml-book.pdf#page=155) | Jacobian của $Ax$ là $A$ |
| [ ] | **T4** | **Gradient theo ma trận (*matrix*)**; các đẳng thức gradient hữu ích. | 📘 [MML §5.4 Gradients of Matrices (trang 161–163)](https://mml-book.github.io/book/mml-book.pdf#page=161) · 📘 [MML §5.5 Useful Identities for Computing Gradients (trang 164)](https://mml-book.github.io/book/mml-book.pdf#page=164) | Học thuộc 6 đẳng thức ở §5.5 |
| [ ] | **T5** | Giải tích ma trận (*Matrix Calculus*) cho DL: Jacobian của phép toán từng phần tử, chain rule cho vector. | 📄 [The Matrix Calculus You Need For Deep Learning](https://explained.ai/matrix-calculus/): đọc các phần *Review: Scalar derivative rules* → *Vector calculus and partial derivatives* → *Matrix calculus* (Jacobian) → *Derivatives of vector element-wise binary operators* → *The Chain Rules* | Đạo hàm của $\max(0,w^Tx+b)$ theo $w$ |
| [ ] | **T6** | Tự suy ra: $\nabla_x(a^Tx)$, $\nabla_x(x^TAx)=(A+A^T)x$, $\nabla_w\lVert Xw-y\rVert^2$, $\nabla_A\mathrm{tr}(AB)=B^T$. | 📘 [The Matrix Cookbook – Chương 2 *Derivatives*](https://www.math.uwaterloo.ca/~hwolkowi/matrixcookbook.pdf) (dùng để tra cứu và đối chiếu) · 📄 explained.ai phần *The gradient of neuron activation* và *The gradient of the neural network loss function* | 4 đẳng thức tự suy ra được |

<a id="w12-t7"></a>
**Bài tập tay (T7)**
- [ ] 12 bài giải tích ma trận: (1) $\nabla_x a^Tx$; (2) $\nabla_x x^Tx$; (3) $\nabla_x x^TAx$; (4) $\nabla_w\lVert Xw-y\rVert^2$; (5) $\nabla_w(\lVert Xw-y\rVert^2+\lambda\lVert w\rVert^2)$; (6) Jacobian của $\sigma(Wx)$ theo $x$; (7) Jacobian của softmax; (8) $\nabla_A\mathrm{tr}(AB)$; (9) $\nabla_A\mathrm{tr}(A^TA)$; (10) $\nabla_\mu(x-\mu)^T\Sigma^{-1}(x-\mu)$; (11) $\nabla_x\log\sum_ie^{x_i}$; (12) Jacobian của $f(g(x))$ với $f,g:\mathbb R^n\to\mathbb R^n$.
- [ ] 🧩 [Khan – Practice: Finding the Jacobian](https://www.khanacademy.org/math/multivariable-calculus/multivariable-derivatives/jacobian/e/computing-the-jacobian).
- [ ] 📘 [MML Exercises Ch.5 (trang 176)](https://mml-book.github.io/book/mml-book.pdf#page=176): **Bài 5.6** (đạo hàm theo vector và theo ma trận, $\mathrm{tr}(AXB)$), **5.7, 5.8** (chain rule, ghi rõ kích thước từng đạo hàm riêng).

<a id="w12-cn"></a>
**Python (CN)**
- [ ] Cài đặt loss hồi quy tuyến tính $L(w)=\frac1n\lVert Xw-y\rVert^2$ cùng gradient dạng ma trận $\frac2nX^T(Xw-y)$; viết hàm **gradient check** tổng quát (sai số tương đối $<10^{-6}$).
- [ ] Kiểm chứng cả 12 đẳng thức ở buổi T7 bằng `torch.autograd` (hoặc `torch.func.jacrev`).
- [ ] Chạy GD dạng ma trận cho hồi quy tuyến tính, so nghiệm với `lstsq` của Tuần 8.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w13"></a>
### Tuần 13 — Backpropagation & Automatic Differentiation

<a id="w13-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Backprop trực quan và backprop bằng giải tích. | ▶️ [3B1B DL Ch.3 – Backpropagation, intuitively](https://www.youtube.com/watch?v=Ilg3gGewQ5U) · ▶️ [3B1B DL Ch.4 – Backpropagation calculus](https://www.youtube.com/watch?v=tIeHLnjs5U8) | Viết công thức đệ quy $\delta^{(l)}$ |
| [ ] | **T3** | **Autodiff**: đồ thị tính toán (*computational graph*), forward mode và reverse mode, vì sao DL dùng reverse mode. | 📘 [MML §5.6 Backpropagation and Automatic Differentiation (trang 165–169)](https://mml-book.github.io/book/mml-book.pdf#page=165) · ▶️ [Ari Seff – What is Automatic Differentiation?](https://www.youtube.com/watch?v=wG_nF1awSSY) | Vẽ đồ thị tính toán cho $f=\sigma(w^Tx+b)$ |
| [ ] | **T4** | **micrograd (phần 1):** xây lớp `Value` và backward thủ công. | ▶️ [Karpathy – Building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) (xem **nửa đầu**, tới khi cài xong `backward()` cho một nơ-ron) · 📄 [github.com/karpathy/micrograd](https://github.com/karpathy/micrograd) | Code theo được video |
| [ ] | **T5** | **micrograd (phần 2):** topological sort, MLP, vòng lặp huấn luyện, so với PyTorch. | ▶️ [Karpathy – Building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) (xem **nửa sau**) · 📄 [D2L – Automatic Differentiation](https://d2l.ai/chapter_preliminaries/autograd.html) | Huấn luyện được MLP nhỏ bằng micrograd tự viết |
| [ ] | **T6** | **Softmax, Cross-Entropy**, $\partial L/\partial z=p-y$; **log-sum-exp** và softmax ổn định số. | ▶️ [StatQuest – ArgMax and SoftMax](https://www.youtube.com/watch?v=KpKog-L9veg) · ▶️ [StatQuest – Cross Entropy](https://www.youtube.com/watch?v=6ArSys5qHAU) · ▶️ [The log-sum-exp trick (Herman Kamper)](https://www.youtube.com/watch?v=MZ2VM32h37g) | $\mathrm{LSE}(z)=m+\log\sum e^{z_i-m}$ |

<a id="w13-t7"></a>
**Bài tập tay (T7)**
- [ ] Vẽ đồ thị tính toán của MLP 2 lớp: $h=\mathrm{ReLU}(W_1x+b_1)$, $z=W_2h+b_2$, $p=\mathrm{softmax}(z)$, $L=-\log p_y$.
- [ ] Suy ra backward cho từng khối: **Linear** ($\partial L/\partial W=\delta x^T$, $\partial L/\partial x=W^T\delta$), **ReLU**, **Sigmoid**, **Softmax + CE** (chứng minh $\partial L/\partial z=p-y$).
- [ ] Chứng minh $\mathrm{softmax}(z)=\mathrm{softmax}(z-c)$ và suy ra cách tính ổn định số.
- [ ] Chạy tay forward và backward cho mạng $2\to2\to1$ với số cụ thể.

<a id="w13-cn"></a>
**Python (CN)**
- [ ] **MLP NumPy từ đầu** với các lớp `Linear`, `ReLU`, `Sigmoid`, `SoftmaxCrossEntropy`, mỗi lớp có `forward` và `backward`.
- [ ] Gradient check cho mọi tham số (dùng `num_grad` của Tuần 11).
- [ ] Giải **XOR** và bài **phân loại 2 vòng xoắn (spiral)**; vẽ đường biên quyết định.
- [ ] So `softmax` ngây thơ với `softmax` ổn định khi logits $=[1000, 1001]$.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w14"></a>
### Tuần 14 — Hessian, Taylor nhiều biến (*Multivariate Taylor*), điểm yên ngựa (*Saddle point*) & phương pháp Newton (*Newton's method*)

<a id="w14-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | **Ma trận (*matrix*) Hessian**; xấp xỉ bậc 2 (*quadratic approximation*) (Taylor nhiều biến) dạng vector. | ▶️ [Khan – The Hessian matrix](https://www.youtube.com/watch?v=LbBcuZukCAw) · 🧩 [Khan – The Hessian (article)](https://www.khanacademy.org/math/multivariable-calculus/applications-of-multivariable-derivatives/quadratic-approximations/a/the-hessian) · ▶️ [Khan – Quadratic approximation formula, part 1](https://www.youtube.com/watch?v=UV5yj5A3QIM) · ▶️ [Khan – Vector form of multivariable quadratic approximation](https://www.youtube.com/watch?v=ClFrIg0PpnM) | $f(x+\Delta)\approx f+\nabla f^T\Delta+\frac12\Delta^TH\Delta$ |
| [ ] | **T3** | Cực trị (*extrema*) nhiều biến, **điểm yên ngựa (*saddle point*)**, kiểm định đạo hàm bậc 2 (*second derivative test*). | ▶️ [Khan – Second partial derivative test](https://www.youtube.com/watch?v=m1FhUjMMv30) · 🧩 [Khan – Second partial derivative test intuition](https://www.khanacademy.org/math/multivariable-calculus/applications-of-multivariable-derivatives/optimizing-multivariable-functions-videos/v/second-partial-derivative-test-intuition) · 🧩 [Khan – Examples: Second partial derivative test](https://www.khanacademy.org/math/multivariable-calculus/applications-of-multivariable-derivatives/optimizing-multivariable-functions/a/examples-second-partial-derivative-test) · 📘 [OS3 §4.7 Maxima/Minima Problems](https://openstax.org/books/calculus-volume-3/pages/4-7-maxima-minima-problems) | Phân loại điểm tới hạn qua trị riêng của $H$ |
| [ ] | **T4** | Đạo hàm bậc cao (*higher-order derivatives*), tuyến tính hóa (*linearization*) và Taylor nhiều biến (*multivariate Taylor*) (ngôn ngữ MML). | 📘 [MML §5.7–5.8 Higher-Order Derivatives, Linearization and Multivariate Taylor Series (trang 170–176)](https://mml-book.github.io/book/mml-book.pdf#page=170) | Viết Taylor bậc 2 cho $f:\mathbb R^2\to\mathbb R$ |
| [ ] | **T5** | **Gradient Descent nhiều chiều**: kích thước bước (*step size*), momentum; quan hệ giữa số điều kiện (*condition number*) của Hessian và hiện tượng zig-zag. | 📘 [MML §7.1 Optimization Using Gradient Descent (trang 233–238)](https://mml-book.github.io/book/mml-book.pdf#page=233) · 🧩 [Khan – Gradient descent (article)](https://www.khanacademy.org/math/multivariable-calculus/applications-of-multivariable-derivatives/optimizing-multivariable-functions/a/what-is-gradient-descent) | Giải thích được vì sao momentum giảm zig-zag |
| [ ] | **T6** | **Phương pháp Newton (*Newton's method*)** nhiều biến $x\leftarrow x-H^{-1}\nabla f$: ưu điểm (hội tụ bậc 2) và nhược điểm (chi phí $O(n^3)$, bị hút về điểm yên ngựa (*saddle point*)). | 📘 [OS1 §4.9 Newton's Method](https://openstax.org/books/calculus-volume-1/pages/4-9-newtons-method) (ôn lại 1D) · 📘 [Boyd §9.5 Newton's method (trang 498–509)](https://web.stanford.edu/~boyd/cvxbook/bv_cvxbook.pdf#page=498) (đọc phần định nghĩa bước Newton) | Suy ra bước Newton từ Taylor bậc 2 |

<a id="w14-t7"></a>
**Bài tập tay (T7)**
- [ ] Tính Hessian cho 6 hàm (gồm Rosenbrock, $x^TAx$, $\log\sum e^{x_i}$).
- [ ] OS3 §4.7: **8 bài lẻ** (tìm và phân loại điểm tới hạn).
- [ ] Viết Taylor bậc 2 của Rosenbrock quanh $(0,0)$; chạy tay **một bước Newton**.
- [ ] 🧩 [Khan – Practice: Classifying critical points](https://www.khanacademy.org/math/multivariable-calculus/applications-of-multivariable-derivatives/optimizing-multivariable-functions-videos/e/classifying-critical-points).

<a id="w14-cn"></a>
**Python (CN)**
- [ ] Cài đặt GD, GD + Momentum và Newton 2D; chạy trên (a) Rosenbrock, (b) hàm bậc 2 với $\kappa=100$.
- [ ] Vẽ quỹ đạo của cả 3 trên contour; vẽ loss theo số bước (thang log).
- [ ] Thử Newton trên $f=x^2-y^2+0.1y^4$ xuất phát gần điểm yên ngựa để thấy Newton có thể bị hút về điểm yên ngựa.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w15"></a>
### Tuần 15 — Tối ưu lồi (*Convex Optimization*), Lagrange, KKT & đối ngẫu (*Duality*)

<a id="w15-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Bài toán tối ưu (*optimization problem*) là gì; **tập lồi (*convex set*)**, **hàm lồi (*convex function*)**; vì sao lồi thì dễ tối ưu (*optimization*). | ▶️ [Visually Explained – What Is Mathematical Optimization?](https://www.youtube.com/watch?v=AM6BY4btj-M) · ▶️ [Steve Brunton – Convexity 101](https://www.youtube.com/watch?v=9WXVgQFFsDI) · 📘 [Boyd §2.1–2.2 Affine and convex sets, Examples (trang 35–48)](https://web.stanford.edu/~boyd/cvxbook/bv_cvxbook.pdf#page=35) *(tùy chọn: chỉ xem định nghĩa và hình vẽ)* | Nêu định nghĩa tập lồi và hàm lồi |
| [ ] | **T3** | Điều kiện bậc 1 và bậc 2 của hàm lồi ($H\succeq0$); các phép toán bảo toàn tính lồi (*convexity*). | 📘 [MML §7.3 Convex Optimization (trang 242–251)](https://mml-book.github.io/book/mml-book.pdf#page=242) · 📘 [Boyd §3.1 Basic properties and examples (trang 81–92)](https://web.stanford.edu/~boyd/cvxbook/bv_cvxbook.pdf#page=81) *(tùy chọn)* | Chứng minh $\log\sum e^{x_i}$ lồi |
| [ ] | **T4** | **Nhân tử Lagrange (*Lagrange multipliers*)** (ràng buộc đẳng thức), ý nghĩa tiếp xúc của đường đồng mức (*contour lines / level curves*). | ▶️ [Serpentine Integral – Understanding Lagrange Multipliers Visually](https://www.youtube.com/watch?v=5A39Ht9Wcu0) · 🧩 [Khan – Lagrange multipliers, using tangency](https://en.khanacademy.org/math/multivariable-calculus/applications-of-multivariable-derivatives/lagrange-multipliers-and-constrained-optimization/v/lagrange-multipliers-using-tangency-to-solve-constrained-optimization) · 🧩 [Khan – The Lagrangian](https://www.khanacademy.org/math/multivariable-calculus/applications-of-multivariable-derivatives/lagrange-multipliers-and-constrained-optimization/v/the-lagrangian) · 📘 [OS3 §4.8 Lagrange Multipliers](https://openstax.org/books/calculus-volume-3/pages/4-8-lagrange-multipliers) | $\nabla f=\lambda\nabla g$ |
| [ ] | **T5** | **Ràng buộc bất đẳng thức (*inequality constraints*) & KKT** (stationarity, primal/dual feasibility, complementary slackness). | 📘 [MML §7.2 Constrained Optimization and Lagrange Multipliers (trang 239–241)](https://mml-book.github.io/book/mml-book.pdf#page=239) · ▶️ [Visually Explained – The KKT Conditions](https://www.youtube.com/watch?v=uh1Dk68cfWs) · 📘 [Boyd §5.5 Optimality conditions (trang 255–262)](https://web.stanford.edu/~boyd/cvxbook/bv_cvxbook.pdf#page=255) (đọc mục 5.5.3 KKT) | Viết được 4 điều kiện KKT |
| [ ] | **T6** | **Đối ngẫu (*duality*)** (hàm đối ngẫu, đối ngẫu yếu/mạnh), nền tảng của SVM; **L1 so với L2**, subgradient. | ▶️ [Visually Explained – Convexity and The Principle of Duality](https://www.youtube.com/watch?v=d0CF3d5aEGc) · 📘 [Boyd §5.1–5.2 Lagrange dual function & dual problem (trang 229–245)](https://web.stanford.edu/~boyd/cvxbook/bv_cvxbook.pdf#page=229) *(tùy chọn)* · ▶️ [StatQuest – Ridge (L2)](https://www.youtube.com/watch?v=Q81RR3yKn30) · ▶️ [StatQuest – Lasso (L1)](https://www.youtube.com/watch?v=NGf0voTMlcs) | Giải thích vì sao L1 cho nghiệm thưa |

<a id="w15-t7"></a>
**Bài tập tay (T7)**
- [ ] Kiểm tra tính lồi của 8 hàm qua Hessian: $x^2$, $e^x$, $-\log x$, $x\log x$, $\lVert x\rVert_2^2$, $\log\sum e^{x_i}$, $x^TAx$ (khi nào lồi?), logistic loss $\log(1+e^{-yw^Tx})$.
- [ ] OS3 §4.8: **6 bài lẻ** (một ràng buộc).
- [ ] Bài kinh điển: $\min x^2+y^2$ với ràng buộc $x+2y=5$ (đẳng thức), rồi với $x+2y\ge5$ (dùng KKT).
- [ ] Viết bài toán đối ngẫu cho $\min\frac12\lVert x\rVert^2$ với ràng buộc $Ax=b$.
- [ ] 📘 [MML Exercises Ch.7 (trang 253)](https://mml-book.github.io/book/mml-book.pdf#page=253): **Bài 7.1** (điểm dừng), **7.3, 7.4** (tập lồi, hàm lồi: đúng/sai), **7.6** (đối ngẫu của LP), **7.8** (đối ngẫu Lagrange, dạng giống SVM); **7.7** (đối ngẫu của QP) *(tùy chọn)*.

<a id="w15-cn"></a>
**Python (CN)**
- [ ] Vẽ $f=x^2+y^2$ cùng ràng buộc $x+2y=5$; giải bằng `scipy.optimize.minimize` (`constraints=[{'type':'eq',...}]`), rồi đổi sang `'ineq'`; đối chiếu với nghiệm tay.
- [ ] Vẽ quả cầu L1 và L2 giao với contour của loss bậc 2 để thấy vì sao L1 chạm trúng góc (nghiệm thưa).
- [ ] Ridge (nghiệm đóng) và Lasso (ISTA: GD + soft-thresholding) trên dữ liệu có 50 đặc trưng nhưng chỉ 5 đặc trưng có ích; vẽ *regularization path*.
- [ ] (Tùy chọn) Giải lại bằng `cvxpy`.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w16"></a>
### Tuần 16 — 🟦 Tuần đệm (*Buffer week*): Optimizers, tích phân bội (*Multiple integrals*) & 🏁 kiểm tra GĐ3

> Nếu bạn đang chậm tiến độ, hãy dùng T2–T3 để học bù, **nhưng không bỏ** T7 (mốc kiểm tra).

<a id="w16-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | **Momentum, RMSProp, Adam**: trung bình trượt mũ (*exponential moving average*), hiệu chỉnh độ chệch (bias correction). | ▶️ [DeepLearningAI – Gradient Descent With Momentum](https://www.youtube.com/watch?v=k8fTYJPd3_I) · ▶️ [DeepLearningAI – RMSProp](https://www.youtube.com/watch?v=_e-LFe_igno) · ▶️ [DeepLearningAI – Adam](https://www.youtube.com/watch?v=JXQT_vxqwIs) | Viết được công thức cập nhật của Adam |
| [ ] | **T3** | So sánh các optimizer; SGD theo minibatch như một ước lượng gradient không chệch. | ▶️ [Sourish Kundu – Who's Adam and What's He Optimizing?](https://www.youtube.com/watch?v=MD2fYip6QsQ) | Giải thích vì sao minibatch gradient là ước lượng không chệch |
| [ ] | **T4** | **Tích phân 2 lớp (*double integrals*)** (cần cho xác suất đồng thời). | ▶️ [Khan – Double integral 1](https://www.youtube.com/watch?v=85zGYB-34jQ) · 🧩 [Khan – Double integrals 2](https://www.khanacademy.org/math/multivariable-calculus/integrating-multivariable-functions/double-integrals-topic/v/double-integrals-2) · 📘 [OS3 §5.1 Double Integrals over Rectangular Regions](https://openstax.org/books/calculus-volume-3/pages/5-1-double-integrals-over-rectangular-regions) | $\iint xy\,dA$ trên hình chữ nhật |
| [ ] | **T5** | **Đổi biến trong tích phân bội (*change of variables in multiple integrals*)**: định thức Jacobian (*Jacobian determinant*) là hệ số co giãn diện tích (nền tảng của Normalizing Flows). | ▶️ [Khan – The Jacobian Determinant](https://www.youtube.com/watch?v=p46QWyHQE6M) · ▶️ [Trefor Bazett – Change of Variables & The Jacobian](https://www.youtube.com/watch?v=wUF-lyyWpUc) · 📘 [OS3 §5.7 Change of Variables in Multiple Integrals](https://openstax.org/books/calculus-volume-3/pages/5-7-change-of-variables-in-multiple-integrals) | Đổi sang tọa độ cực: $dA=r\,dr\,d\theta$ |
| [ ] | **T6** | 🏁 Ôn GĐ3: xem lại các bài T7 của Tuần 12–15 đã làm sai. | Ghi chú của bạn + 📘 [MML Ch.5 (trang 145)](https://mml-book.github.io/book/mml-book.pdf#page=145) và [Ch.7 (trang 231)](https://mml-book.github.io/book/mml-book.pdf#page=231) (đọc lại phần tóm tắt) | Danh sách "điểm yếu" |

<a id="w16-t7"></a>
**Bài tập tay (T7)**
- [ ] 🏁 Làm **[Mốc kiểm tra GĐ3](#cp3)** trên giấy.
- [ ] OS3 §5.1: **4 bài lẻ**. OS3 §5.7: **4 bài lẻ** (tọa độ cực là đủ).
- [ ] Tính $\int_{-\infty}^{\infty}e^{-x^2}dx=\sqrt\pi$ bằng tọa độ cực (nối lại với Tuần 5).

<a id="w16-cn"></a>
**Python (CN)**
- [ ] Nâng cấp MLP của Tuần 13: thêm vòng lặp **minibatch SGD**, rồi tự cài **Momentum**, **RMSProp**, **Adam** (có bias correction).
- [ ] Huấn luyện trên dữ liệu spiral hoặc `load_digits`; vẽ loss theo epoch cho 4 optimizer trên cùng một hình.
- [ ] So kết quả Adam tự viết với `torch.optim.Adam` (cùng khởi tạo, cùng dữ liệu).

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w17"></a>
### Tuần 17 — Xác suất cơ bản (*Probability basics*), đếm (*Counting*), xác suất có điều kiện (*Conditional probability*) & Định lý Bayes (*Bayes' theorem*)

<a id="w17-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Không gian mẫu (*sample space*), biến cố (*event*), định nghĩa xác suất (*probability*) cổ điển; **đếm (*counting*)** (hoán vị, tổ hợp). | ▶️ [Stat 110 Lec 1 – Probability and Counting](https://www.youtube.com/watch?v=KbB0FjPg0mw) · 📘 BH **Ch.1** *Probability and counting* (§1.1–1.4) | Tính $\binom{n}{k}$ và áp dụng |
| [ ] | **T3** | **Tiên đề xác suất (*probability axioms*)**, chứng minh bằng câu chuyện (story proofs); không gian xác suất (*probability*). | ▶️ [Stat 110 Lec 2 – Story Proofs, Axioms of Probability](https://www.youtube.com/watch?v=FJd_1H3rZGg) · 📘 BH Ch.1 (§1.5–1.6) · 📘 [MML §6.1 Construction of a Probability Space (trang 178–183)](https://mml-book.github.io/book/mml-book.pdf#page=178) · 🧩 [Khan – Counting, permutations, and combinations](https://www.khanacademy.org/math/statistics-probability/counting-permutations-and-combinations/permutation-lib) | Nêu được 2 tiên đề |
| [ ] | **T4** | **Xác suất có điều kiện (*conditional probability*)**, tính độc lập (*independence*). | ▶️ [Stat 110 Lec 4 – Conditional Probability](https://www.youtube.com/watch?v=P7NE4WF8j-Q) · ▶️ [StatQuest – Conditional Probabilities](https://www.youtube.com/watch?v=_IgyaD7vOOA) · 🧩 [Khan – Conditional probability and independence](https://www.khanacademy.org/math/statistics-probability/probability-library/conditional-probability-independence/a/check-independence-conditional-probability) | $P(A\mid B)=P(A\cap B)/P(B)$ |
| [ ] | **T5** | **Xác suất toàn phần (*law of total probability*)** và **Định lý Bayes (*Bayes' theorem*)** (prior, likelihood, posterior). | ▶️ [3B1B – Bayes theorem, the geometry of changing beliefs](https://www.youtube.com/watch?v=HZGCoVF3YvM) · 📘 BH **Ch.2** *Conditional probability* (§2.1–2.4, trọng tâm §2.3) · ▶️ [Stat 110 Lec 5 – Conditioning Continued, Law of Total Probability](https://www.youtube.com/watch?v=JzDvVgNDxo8) · ▶️ [StatQuest – Bayes' Theorem](https://www.youtube.com/watch?v=9wCnvr7Xw4E) *(tùy chọn)* | Giải được bài chẩn đoán y khoa |
| [ ] | **T6** | Quy tắc tổng (*sum rule*) và quy tắc tích (*product rule*); **độc lập có điều kiện (*conditional independence*)**; nghịch lý Monty Hall và Simpson; Naive Bayes. | 📘 [MML §6.3 Sum Rule, Product Rule, and Bayes' Theorem (trang 189–191)](https://mml-book.github.io/book/mml-book.pdf#page=189) · 📘 BH Ch.2 (§2.5 *Independence of events*) · ▶️ [StatQuest – Naive Bayes](https://www.youtube.com/watch?v=O2L2Uv9pdDA) · ▶️ [Stat 110 Lec 6 – Monty Hall, Simpson's Paradox](https://www.youtube.com/watch?v=fDcjhAKuhqQ) *(tùy chọn)* | Phân biệt độc lập và độc lập có điều kiện |

<a id="w17-t7"></a>
**Bài tập tay (T7)**
- [ ] 📘 BH bài tập cuối **Ch.1**: 6 bài có Ⓢ. Bài tập cuối **Ch.2**: 9 bài có Ⓢ (đối chiếu với lời giải).
- [ ] 📘 [MML Exercises Ch.6 (trang 228)](https://mml-book.github.io/book/mml-book.pdf#page=228): **Bài 6.4** (hai túi trái cây, Bayes).
- [ ] Tự giải 5 bài Bayes ứng dụng: xét nghiệm bệnh hiếm, lọc spam, camera phát hiện lỗi sản phẩm, hai bước xét nghiệm liên tiếp, Monty Hall.
- [ ] Viết công thức Naive Bayes $P(y\mid x_1..x_n)\propto P(y)\prod_iP(x_i\mid y)$ và chỉ ra chỗ dùng giả định độc lập có điều kiện.

<a id="w17-cn"></a>
**Python (CN)**
- [ ] **Multinomial Naive Bayes từ đầu** bằng NumPy trên tập SMS Spam (hoặc tự tạo khoảng 200 câu): bag-of-words, **Laplace smoothing**, tính bằng **tổng log-prob**; đo accuracy.
- [ ] Mô phỏng Monte Carlo cho Monty Hall và bài toán ngày sinh, so với kết quả giải tích.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w18"></a>
### Tuần 18 — Biến ngẫu nhiên (*Random variable*), kỳ vọng (*Expectation*), các phân phối (*Probability distributions*), LLN & CLT

<a id="w18-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Biến ngẫu nhiên (*random variable*), PMF, CDF; Bernoulli, Binomial. | ▶️ [Stat 110 Lec 8 – Random Variables and Their Distributions](https://www.youtube.com/watch?v=k2BB0p8byGA) · ▶️ [StatQuest – Main Ideas behind Probability Distributions](https://www.youtube.com/watch?v=oI3hZJqXJuc) · 📘 BH **Ch.3** (§3.1–3.3, §3.6) · ▶️ [Stat 110 Lec 7 – Gambler's Ruin and Random Variables](https://www.youtube.com/watch?v=PNrqCdslGi4) *(tùy chọn)* | Viết PMF của Binomial |
| [ ] | **T3** | **Kỳ vọng (*expectation*)**, **tính tuyến tính của kỳ vọng (*linearity of expectation*)**, biến chỉ thị (*indicator variable*), phương sai (*variance*). | ▶️ [Stat 110 Lec 9 – Expectation, Indicator RVs, Linearity](https://www.youtube.com/watch?v=LX2q356N2rU) · ▶️ [StatQuest – Expected Values](https://www.youtube.com/watch?v=KLs_7b7SKi4) · 🧩 [Khan – Practice: Expected value](https://www.khanacademy.org/math/statistics-probability/random-variables-stats-library/random-variables-discrete/e/expected_value) · 📘 BH **Ch.4** (§4.1–4.6) | $E[X+Y]=E[X]+E[Y]$ luôn đúng |
| [ ] | **T4** | Poisson; biến liên tục (*continuous random variable*): **PDF**, Uniform, Exponential. | ▶️ [Stat 110 Lec 12 – Discrete vs. Continuous, the Uniform](https://www.youtube.com/watch?v=Tci---bVs60) · 📘 [MML §6.2 Discrete and Continuous Probabilities (trang 184–188)](https://mml-book.github.io/book/mml-book.pdf#page=184) · ▶️ [StatQuest – Expected Values for Continuous Variables](https://www.youtube.com/watch?v=OSPr6G6Ka-U) · ▶️ [Stat 110 Lec 11 – The Poisson Distribution](https://www.youtube.com/watch?v=TD1N4hxqMzY) *(tùy chọn)* · 📘 BH **Ch.4** §4.7 (Poisson), **Ch.5** §5.1–5.2, §5.5 *(tùy chọn)* | Hiểu vì sao PDF có thể lớn hơn 1 |
| [ ] | **T5** | **Phân phối chuẩn (*normal distribution*)**, LOTUS ($E[g(X)]$), tham số vị trí và tỷ lệ. | ▶️ [Stat 110 Lec 13 – Normal Distribution](https://www.youtube.com/watch?v=72QjzHnYvL0) · ▶️ [StatQuest – The Normal Distribution](https://www.youtube.com/watch?v=rzFX5NWojp0) · 📘 BH Ch.5 (§5.4), Ch.4 (§4.5 LOTUS) · ▶️ [Stat 110 Lec 14 – Location, Scale, and LOTUS](https://www.youtube.com/watch?v=9vp1Ll2NpRw) *(tùy chọn)* | $Z=(X-\mu)/\sigma$ |
| [ ] | **T6** | **Luật số lớn (*Law of Large Numbers*, LLN)** và **Định lý giới hạn trung tâm (*Central Limit Theorem*, CLT)**; các đại lượng thống kê tóm tắt (*summary statistics*). | ▶️ [Stat 110 Lec 29 – LLN and CLT](https://www.youtube.com/watch?v=OprNqnHsVIA) · ▶️ [3B1B – But what is the Central Limit Theorem?](https://www.youtube.com/watch?v=zeJD6dqJ5lo) · 🧩 [Khan – Central limit theorem](https://www.khanacademy.org/math/statistics-probability/sampling-distributions-library/sampling-distributions/a/central-limit-theorem) · 📘 [MML §6.4 Summary Statistics and Independence (trang 192–202)](https://mml-book.github.io/book/mml-book.pdf#page=192) (phần 6.4.1–6.4.2) | Phân biệt LLN và CLT |

<a id="w18-t7"></a>
**Bài tập tay (T7)**
- [ ] Tính $E[X]$, $\mathrm{Var}(X)$ **bằng tay** (bằng tổng hoặc tích phân) cho: Bernoulli, Binomial (dùng biến chỉ thị), Poisson, Uniform$(a,b)$, Exponential$(\lambda)$ (tích phân từng phần, ôn Tuần 4), Normal (chỉ $E$).
- [ ] 📘 BH bài tập cuối **Ch.3, Ch.4, Ch.5**: mỗi chương 4 bài có Ⓢ.
- [ ] 📘 [MML Exercises Ch.6 (trang 228)](https://mml-book.github.io/book/mml-book.pdf#page=228): **Bài 6.6, 6.7** (các công thức tương đương của phương sai).

<a id="w18-cn"></a>
**Python (CN)**
- [ ] Dùng `scipy.stats` sinh mẫu từ 6 phân phối; vẽ histogram đè lên PDF/PMF lý thuyết; kiểm chứng $E$ và $\mathrm{Var}$ thực nghiệm so với công thức.
- [ ] **LLN:** vẽ trung bình chạy $\bar X_n$ theo $n$ cho Exponential.
- [ ] **CLT:** lấy trung bình của $n\in\{1,2,5,30\}$ mẫu từ phân phối lệch (Exponential, Bernoulli$(0.1)$); vẽ histogram và so với Normal; tham khảo minh họa ở 📄 [Seeing Theory](https://seeing-theory.brown.edu/).

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w19"></a>
### Tuần 19 — Xác suất nhiều chiều (*Multivariate probability*): đồng thời, hiệp phương sai (*Covariance*), Gaussian nhiều chiều (*Multivariate Gaussian*) & đổi biến mật độ (*Change of variables for densities*)

<a id="w19-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | **Phân phối đồng thời, biên, có điều kiện (*joint, marginal, conditional distributions*)** (rời rạc và liên tục); độc lập giữa các biến ngẫu nhiên (*random variable*). | ▶️ [Stat 110 Lec 19 – Joint, Conditional, and Marginal Distributions](https://www.youtube.com/watch?v=J70dP_AECzQ) · 📘 BH **Ch.7** (§7.1 *Joint, marginal, and conditional*) | Lấy biên từ bảng đồng thời |
| [ ] | **T3** | **Hiệp phương sai (*covariance*), tương quan (*correlation*), ma trận hiệp phương sai (*covariance matrix*)**; $\mathrm{Var}(a^TX)=a^T\Sigma a$, suy ra $\Sigma\succeq0$. | ▶️ [Stat 110 Lec 21 – Covariance and Correlation](https://www.youtube.com/watch?v=IujCYxtpszU) · ▶️ [StatQuest – Covariance](https://www.youtube.com/watch?v=qtaqvPAeEJY) · ▶️ [StatQuest – Pearson's Correlation](https://www.youtube.com/watch?v=xZ_z8KWkhXE) · 📘 BH Ch.7 (§7.3) · 📘 [MML §6.4 (trang 192–202)](https://mml-book.github.io/book/mml-book.pdf#page=192) (phần covariance, phép biến đổi tuyến tính của biến ngẫu nhiên) | Chứng minh $\Sigma$ là PSD |
| [ ] | **T4** | **Gaussian nhiều chiều (*multivariate Gaussian*)**: hình dạng do $\Sigma$ quyết định, **lấy biên và lấy điều kiện (*marginalization & conditioning*)**, phép biến đổi tuyến tính (*linear transformation*), tổng các Gaussian. | 📘 [MML §6.5 Gaussian Distribution (trang 203–210)](https://mml-book.github.io/book/mml-book.pdf#page=203) · ▶️ [Marginal & Conditional for the Multivariate Normal – Full Derivation](https://www.youtube.com/watch?v=H9ETCyDx80g) · 📘 BH Ch.7 (§7.5 *Multivariate Normal*) · ▶️ [Stat 110 Lec 30 – Chi-Square, Student-t, Multivariate Normal](https://www.youtube.com/watch?v=MF-XSJOsGqw) *(tùy chọn)* · ▶️ [3B1B – Why Gaussian + Gaussian = Gaussian](https://www.youtube.com/watch?v=d_qvLDhkg00) *(tùy chọn)* | Công thức $\mu_{1\mid2}$, $\Sigma_{1\mid2}$ |
| [ ] | **T5** | **Đổi biến cho mật độ (*change of variables for densities*)** $p_Y(y)=p_X(f^{-1}(y))\,\lvert\det J_{f^{-1}}\rvert$; tích chập (*convolution*) (tổng của biến độc lập). | 📘 [MML §6.7 Change of Variables/Inverse Transform (trang 220–227)](https://mml-book.github.io/book/mml-book.pdf#page=220) · ▶️ [Stat 110 Lec 22 – Transformations and Convolutions](https://www.youtube.com/watch?v=yXwPUAIvFyg) · 📘 BH **Ch.8** (§8.1–8.2) *(tùy chọn)* · ▶️ [3B1B – Convolutions: why X+Y is a beautiful mess](https://www.youtube.com/watch?v=IaSGqQa5O-M) *(tùy chọn)* | Mật độ của $Y=e^X$ khi $X\sim\mathcal N$ |
| [ ] | **T6** | **Kỳ vọng có điều kiện (*conditional expectation*)**; luật Adam $E[E[Y\mid X]]=E[Y]$ và luật Eve $\mathrm{Var}(Y)=E[\mathrm{Var}(Y\mid X)]+\mathrm{Var}(E[Y\mid X])$. | ▶️ [Stat 110 Lec 27 – Conditional Expectation given an R.V.](https://www.youtube.com/watch?v=gjBvCiRt8QA) · 📘 BH **Ch.9** (§9.3 Adam's law, §9.5 Eve's law) | Phát biểu và áp dụng 2 luật |

<a id="w19-t7"></a>
**Bài tập tay (T7)**
- [ ] Cho bảng phân phối đồng thời $3\times3$: tính các biên, $P(X\mid Y)$, $\mathrm{Cov}(X,Y)$, kiểm tra độc lập.
- [ ] Tính ma trận hiệp phương sai mẫu của 5 điểm 2D bằng tay; chứng minh $\Sigma\succeq0$ trong trường hợp tổng quát.
- [ ] Gaussian 2D với $\mu=(1,2)$, $\Sigma=\begin{pmatrix}2&1\\1&2\end{pmatrix}$: tính $p(x_1\mid x_2=3)$.
- [ ] Đổi biến: $Y=aX+b$; $Y=e^X$ (lognormal); $Y=X^2$ khi $X\sim U(0,1)$.
- [ ] 📘 [MML Exercises Ch.6 (trang 228)](https://mml-book.github.io/book/mml-book.pdf#page=228): **Bài 6.1** (biên và có điều kiện từ bảng đồng thời), **6.2** (biên của hỗn hợp Gaussian), **6.11** (kỳ vọng lặp), **6.12** (biến đổi tuyến tính của Gaussian), **6.13** (probability integral transform). 📘 BH cuối **Ch.7**: 4 bài có Ⓢ.

<a id="w19-cn"></a>
**Python (CN)**
- [ ] Vẽ contour Gaussian 2D với 4 dạng $\Sigma$ (đẳng hướng, đường chéo, tương quan dương, tương quan âm); vẽ các vector riêng của $\Sigma$ đè lên (nối với Tuần 9).
- [ ] **Lấy mẫu qua Cholesky:** $x=\mu+Lz$ với $z\sim\mathcal N(0,I)$; kiểm tra hiệp phương sai mẫu bằng $\Sigma$.
- [ ] Minh họa $p(x_1\mid x_2)$: chọn các mẫu có $x_2\approx3$, vẽ histogram của $x_1$, so với công thức.
- [ ] **Normalizing flow 1D:** $y=f(x)$ với $f$ khả nghịch (ví dụ $f(x)=x+0.5\tanh x$); tính $p_Y$ theo công thức đổi biến và so với histogram.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w20"></a>
### Tuần 20 — Ước lượng tham số (*Parameter estimation*): MLE, MAP, tiên nghiệm liên hợp (*Conjugate prior*) & họ mũ (*Exponential family*)

<a id="w20-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Phân biệt xác suất (*probability*) và likelihood; **MLE**; MLE cho phân phối chuẩn (*normal distribution*). | ▶️ [StatQuest – Probability is not Likelihood](https://www.youtube.com/watch?v=pYxNSUDSFH4) · ▶️ [StatQuest – Maximum Likelihood](https://www.youtube.com/watch?v=XepXtl9YKwc) · ▶️ [StatQuest – MLE for the Normal Distribution](https://www.youtube.com/watch?v=Dn6b9fCIUpM) | Tự suy ra $\hat\mu_{MLE}$ |
| [ ] | **T3** | Dữ liệu, mô hình, học; **Empirical Risk Minimization**; **MLE và MAP** trong ngôn ngữ ML. | 📘 [MML §8.1–8.2 Data, Models, Learning; ERM (trang 257–270)](https://mml-book.github.io/book/mml-book.pdf#page=257) · 📘 [MML §8.3 Parameter Estimation (trang 271–277)](https://mml-book.github.io/book/mml-book.pdf#page=271) | Thấy rằng MLE với nhiễu Gaussian chính là tối thiểu hóa MSE |
| [ ] | **T4** | **MAP** = MLE + log-prior; **phân phối Beta** và tính liên hợp (*conjugacy*) Beta–Bernoulli/Binomial. | ▶️ [DataMListic – MAP: Why L2 Regularization is Bayesian in Disguise](https://www.youtube.com/watch?v=Ovuszur2uzk) · ▶️ [Stat 110 Lec 23 – Beta Distribution](https://www.youtube.com/watch?v=UZjlBQbV1KU) · ▶️ [ritvikmath – Conjugate Priors](https://www.youtube.com/watch?v=mvGj4OKbDcY) · 📘 BH **Ch.8** (§8.3 *Beta*) | Hậu nghiệm $\mathrm{Beta}(a+k,\,b+n-k)$ |
| [ ] | **T5** | **Tính liên hợp (*conjugacy*) & họ mũ** (exponential family): thống kê đủ (*sufficient statistics*), vì sao Gaussian, Bernoulli và Categorical đều thuộc họ này. | 📘 [MML §6.6 Conjugacy and the Exponential Family (trang 211–219)](https://mml-book.github.io/book/mml-book.pdf#page=211) · ▶️ [Mutual Information – The Exponential Family (Part 1)](https://www.youtube.com/watch?v=xwM9XcnQ4Us) | Viết Bernoulli về dạng họ mũ, suy ra sigmoid |
| [ ] | **T6** | Hồi quy tuyến tính (*linear regression*) dưới góc nhìn xác suất (*probability*): MLE, MAP (Ridge), hồi quy Bayes; Logistic Regression = MLE của Bernoulli. | 📘 [MML §9.1–9.3 Linear Regression: Problem, Parameter Estimation, Bayesian LR (trang 297–318)](https://mml-book.github.io/book/mml-book.pdf#page=297) (§9.3 đọc lướt) · ▶️ [StatQuest – Logistic Regression](https://www.youtube.com/watch?v=yIYKR4sgzI8) | Nối được MSE ↔ Gaussian, CE ↔ Bernoulli, L2 ↔ prior Gaussian |

<a id="w20-t7"></a>
**Bài tập tay (T7)**
- [ ] Suy ra MLE cho: Bernoulli ($\hat p=k/n$), Gaussian ($\hat\mu$, $\hat\sigma^2$), Poisson ($\hat\lambda$), Exponential ($\hat\lambda$).
- [ ] MAP cho Bernoulli với prior $\mathrm{Beta}(a,b)$; so với MLE khi $n$ nhỏ và $n$ lớn.
- [ ] Chứng minh: MAP với $w\sim\mathcal N(0,\tau^2I)$ và nhiễu $\mathcal N(0,\sigma^2)$ tương đương Ridge với $\lambda=\sigma^2/\tau^2$; prior Laplace tương đương Lasso.
- [ ] Chứng minh: negative log-likelihood của Categorical **chính là** Cross-Entropy loss.
- [ ] 📘 [MML Exercises Ch.6 (trang 228)](https://mml-book.github.io/book/mml-book.pdf#page=228): **Bài 6.3** (Bernoulli + tiên nghiệm, hậu nghiệm), **6.8, 6.9** (Bernoulli, Binomial, Beta dưới dạng họ mũ).

<a id="w20-cn"></a>
**Python (CN)**
- [ ] Sinh dữ liệu $\mathcal N(\mu=3,\sigma=2)$; viết log-likelihood; ước lượng $(\mu,\log\sigma)$ bằng **gradient ascent** tự viết và bằng `scipy.optimize.minimize`; so với nghiệm đóng.
- [ ] Mô phỏng tung đồng xu: cập nhật hậu nghiệm Beta sau mỗi lần tung; vẽ các đường hậu nghiệm sau 0, 1, 5, 20, 100 lần.
- [ ] Hồi quy tuyến tính Bayes 1D: vẽ phân phối dự đoán (trung bình ± 2 độ lệch chuẩn) khi tăng số điểm dữ liệu.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w21"></a>
### Tuần 21 — Thống kê ước lượng (*Statistical estimation*), kiểm định (*Hypothesis test*), bất đẳng thức (*Inequality*) & phương pháp lấy mẫu (*Sampling*)

<a id="w21-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | **Độ chệch và phương sai của ước lượng**, $\mathrm{MSE}=\mathrm{Var}+\mathrm{Bias}^2$; **bias–variance tradeoff** trong ML. | ▶️ [math et al – Proof: MSE = Variance + Bias²](https://www.youtube.com/watch?v=qmVT35gFW-Q) · ▶️ [StatQuest – Bias and Variance](https://www.youtube.com/watch?v=EuBBz3bI-aA) · 📘 [MML §8.6 Model Selection (trang 289–294)](https://mml-book.github.io/book/mml-book.pdf#page=289) | Tự chứng minh phân rã MSE |
| [ ] | **T3** | **Kiểm định giả thuyết (*hypothesis testing*)**: $H_0$, $H_1$, **p-value**, mức ý nghĩa (*significance level*). | ▶️ [StatQuest – Hypothesis Testing and The Null Hypothesis](https://www.youtube.com/watch?v=0oc49DyA3hU) · ▶️ [StatQuest – Alternative Hypotheses](https://www.youtube.com/watch?v=5koKb5B_YWo) · ▶️ [StatQuest – p-values](https://www.youtube.com/watch?v=vemZtEM63GY) · 🧩 [Khan – Significance tests (hypothesis testing)](https://www.khanacademy.org/math/statistics-probability/significance-tests-one-sample) | Diễn giải đúng p-value |
| [ ] | **T4** | **Khoảng tin cậy (*confidence interval*)**, **bootstrap**, **statistical power**; nền tảng của A/B testing. | ▶️ [StatQuest – Confidence Intervals](https://www.youtube.com/watch?v=TqOeMYtOc1w) · ▶️ [StatQuest – Bootstrapping Main Ideas](https://www.youtube.com/watch?v=Xz0x-8-cgaQ) · ▶️ [StatQuest – Statistical Power](https://www.youtube.com/watch?v=Rsc5znwR5FA) · 🧩 [Khan – Z-statistics vs. T-statistics](https://www.khanacademy.org/math/statistics-probability/significance-tests-one-sample/more-significance-testing-videos/v/z-statistics-vs-t-statistics) | Tính được CI 95% cho trung bình |
| [ ] | **T5** | **Bất đẳng thức (*inequality*)** Markov, Chebyshev, **Jensen** (sẽ dùng để chứng minh $KL\ge0$), Cauchy–Schwarz. | ▶️ [Stat 110 Lec 28 – Inequalities](https://www.youtube.com/watch?v=UtXK_EQ3Pow) · 📘 BH **Ch.10** (§10.1 *Inequalities*) | Phát biểu Jensen cho hàm lồi |
| [ ] | **T6** | **Lấy mẫu**: Monte Carlo, **importance sampling**, MCMC (trực giác), **reparameterization trick** (VAE, diffusion). | ▶️ [Mutual Information – Importance Sampling](https://www.youtube.com/watch?v=C3p2wI4RAi8) · ▶️ [ritvikmath – MCMC](https://www.youtube.com/watch?v=yApmR-c_hKU) · ▶️ [ML & DL Explained – The Reparameterization Trick](https://www.youtube.com/watch?v=vy8q-WnHa9A) | $z=\mu+\sigma\varepsilon$, $\varepsilon\sim\mathcal N(0,1)$ |

<a id="w21-t7"></a>
**Bài tập tay (T7)**
- [ ] Chứng minh $\bar X$ không chệch; chứng minh $\frac1n\sum(X_i-\bar X)^2$ **chệch** còn $\frac1{n-1}\sum(\cdot)$ thì không chệch.
- [ ] Bài A/B: nhóm A có 120/1000 chuyển đổi, nhóm B có 150/1000. Thực hiện z-test cho hai tỷ lệ bằng tay, tính p-value và CI 95% cho hiệu số.
- [ ] So cận Chebyshev $P(\lvert X-\mu\rvert\ge2\sigma)\le1/4$ với giá trị thực của Normal (≈0.046).
- [ ] 📘 BH bài tập cuối **Ch.10**: 4 bài có Ⓢ (Jensen, Markov, Chebyshev).
- [ ] 📘 [MML Exercises Ch.5 (trang 176)](https://mml-book.github.io/book/mml-book.pdf#page=176): **Bài 5.9** (gradient qua phép reparameterization $z=t(\epsilon,\nu)$, đúng dạng ELBO của VAE).

<a id="w21-cn"></a>
**Python (CN)**
- [ ] **Mô phỏng A/B test:** p-value bằng **permutation test** và bằng z-test; vẽ phân phối thống kê dưới $H_0$; mô phỏng **power** theo kích thước mẫu.
- [ ] **Bootstrap CI** cho median và cho accuracy của một mô hình.
- [ ] **Importance sampling:** ước lượng $P(Z>4)$ với $Z\sim\mathcal N(0,1)$ bằng Monte Carlo thường (gần như luôn ra 0) và bằng proposal $\mathcal N(4,1)$.
- [ ] **Reparameterization:** ước lượng $\nabla_\mu E_{z\sim\mathcal N(\mu,1)}[z^2]$ bằng reparameterization và bằng score-function (REINFORCE); so phương sai của hai cách.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w22"></a>
### Tuần 22 — Lý thuyết thông tin (*Information Theory*): Entropy, Cross-Entropy, KL, thông tin tương hỗ (*Mutual information*) & 🏁 kiểm tra GĐ4

<a id="w22-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Thông tin, **Entropy**, độ dài mã (*code length*), Cross-Entropy, KL: nhìn bằng hình. | 📄 [Chris Olah – Visual Information Theory](https://colah.github.io/posts/2015-09-Visual-Information/) (đọc trọn bài) | Giải thích entropy là "số bit trung bình" |
| [ ] | **T3** | Entropy cho Data Science; Entropy → Cross-Entropy → KL. | ▶️ [StatQuest – Entropy Clearly Explained](https://www.youtube.com/watch?v=YtebGVx-Fxw) · ▶️ [Aurélien Géron – Entropy, Cross-Entropy and KL-Divergence](https://www.youtube.com/watch?v=ErfnhcEV1O8) | $H(p,q)=H(p)+KL(p\Vert q)$ |
| [ ] | **T4** | **KL Divergence**: bất đối xứng (*asymmetric*), KL thuận và KL nghịch (mode-covering và mode-seeking). | ▶️ [Adian Liusie – Intuitively Understanding the KL Divergence](https://www.youtube.com/watch?v=SxGYPqCgJWM) · 📄 [D2L – Information Theory](https://d2l.ai/chapter_appendix-mathematics-for-deep-learning/information-theory.html) (các mục Self-information → Entropy → Mutual Information → KL Divergence → Cross-Entropy) | Cho ví dụ $KL(p\Vert q)\ne KL(q\Vert p)$ |
| [ ] | **T5** | **Thông tin tương hỗ (*mutual information*)** $I(X;Y)=KL(p_{XY}\Vert p_Xp_Y)$; chứng minh $KL\ge0$ bằng Jensen. | ▶️ [StatQuest – Mutual Information](https://www.youtube.com/watch?v=eJIp_mgVLwE) · 📘 BH Ch.10 (§10.1, phần Jensen) | $I(X;Y)=0$ khi và chỉ khi độc lập |
| [ ] | **T6** | Cross-Entropy là loss của LLM (dự đoán token tiếp theo); **perplexity** $=e^{\text{CE}}$; MLE ↔ CE. 🏁 Ôn GĐ4. | ▶️ [3B1B – Transformers, the tech behind LLMs](https://www.youtube.com/watch?v=wjZofJX0v4M) · 📄 [D2L – Maximum Likelihood](https://d2l.ai/chapter_appendix-mathematics-for-deep-learning/maximum-likelihood.html) · 📘 [CS229 Probability Review](https://cs229.stanford.edu/section/cs229-prob.pdf) (đọc lướt để ôn) | Giải thích perplexity = 10 nghĩa là gì |

<a id="w22-t7"></a>
**Bài tập tay (T7)**
- [ ] Tính $H(p)$ cho: đồng xu đều, đồng xu $0.9/0.1$, xúc xắc đều; tính $H(p,q)$, $KL(p\Vert q)$, $KL(q\Vert p)$ cho 2 phân phối rời rạc 3 trạng thái.
- [ ] Tính $I(X;Y)$ từ một bảng đồng thời $2\times2$.
- [ ] Chứng minh $KL(p\Vert q)\ge0$ (Jensen) và $H(p,q)=H(p)+KL(p\Vert q)$.
- [ ] Một mô hình ngôn ngữ gán xác suất $0.5, 0.25, 0.1, 0.4$ cho 4 token đúng; tính CE trung bình và perplexity.
- [ ] 🏁 Làm **[Mốc kiểm tra GĐ4](#cp4)** trên giấy.

<a id="w22-cn"></a>
**Python (CN)**
- [ ] Viết `entropy`, `cross_entropy`, `kl` bằng NumPy (xử lý $0\log0=0$, tính từ logits qua log-softmax); kiểm tra với `scipy.stats.entropy`.
- [ ] **Bigram LM theo ký tự:** đếm bigram trên một tập tên (hoặc văn bản tiếng Việt không dấu), chuẩn hóa thành xác suất có smoothing; tính CE và **perplexity** trên tập train và test; sinh tên mới.
- [ ] **KL thuận và KL nghịch:** fit một Gaussian vào hỗn hợp 2 Gaussian bằng cách tối thiểu $KL(p\Vert q)$ và $KL(q\Vert p)$ (lưới tham số hoặc gradient); vẽ để thấy mode-covering và mode-seeking.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w23"></a>
### Tuần 23 — Tổng hợp (*Capstone*): đọc MML Phần II & dự án cuối khóa (*Capstone project*)

<a id="w23-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Hồi quy tuyến tính (*linear regression*) hoàn chỉnh, MLE là phép chiếu trực giao (*orthogonal projection*) (nối ĐSTT với Xác suất). | 📘 [MML §9.2 Parameter Estimation (trang 298–308)](https://mml-book.github.io/book/mml-book.pdf#page=298) · 📘 [MML §9.4 Maximum Likelihood as Orthogonal Projection (trang 319–320)](https://mml-book.github.io/book/mml-book.pdf#page=319) | Thấy Tuần 8 và Tuần 20 là cùng một bài toán |
| [ ] | **T3** | **SVM**: siêu phẳng phân tách (*separating hyperplane*), SVM nguyên thủy, **SVM đối ngẫu (*duality*)** (áp dụng KKT của Tuần 15). | 📘 [MML §12.1–12.3 Separating Hyperplanes, Primal SVM, Dual SVM (trang 378–393)](https://mml-book.github.io/book/mml-book.pdf#page=378) | Giải thích support vector qua complementary slackness |
| [ ] | **T4** | **PCA** đầy đủ: góc nhìn phương sai cực đại (*maximum variance*), góc nhìn phép chiếu (*projection*), quy trình thực tế. | 📘 [MML §10.2–10.3 (trang 326–338)](https://mml-book.github.io/book/mml-book.pdf#page=326) · 📘 [MML §10.6 Key Steps of PCA in Practice (trang 342–344)](https://mml-book.github.io/book/mml-book.pdf#page=342) | Hai góc nhìn cho cùng một nghiệm |
| [ ] | **T5** | **GMM & thuật toán EM** (biến ẩn, nền tảng của VAE). | 📘 [MML §11.1–11.3 GMM, MLE, EM Algorithm (trang 355–368)](https://mml-book.github.io/book/mml-book.pdf#page=355) | Mô tả bước E và bước M |
| [ ] | **T6** | Lên kế hoạch dự án Chủ nhật: chọn dữ liệu, chỉ số đánh giá, thiết kế thí nghiệm. | Ghi chú các Tuần 10, 13, 16, 20, 21 | Một trang kế hoạch dự án |

<a id="w23-t7"></a>
**Bài tập tay (T7)**
- [ ] Logistic Regression: suy ra gradient $X^T(\sigma(Xw)-y)$ và Hessian $X^TSX$ với $S=\mathrm{diag}(\sigma_i(1-\sigma_i))$; **chứng minh loss lồi**.
- [ ] Softmax Regression: suy ra gradient $X^T(P-Y)$.
- [ ] SVM: viết Lagrangian và phác thảo cách suy ra bài toán đối ngẫu (đối chiếu MML §12.3).

<a id="w23-cn"></a>
**Python (CN) – Dự án tổng kết**
- [ ] Dữ liệu: `sklearn.datasets.load_digits` (hoặc Fashion-MNIST thu nhỏ).
- [ ] Pipeline **chỉ dùng NumPy**: chuẩn hóa → **PCA bằng SVD** (Tuần 10) → **Softmax Regression** với CE loss ổn định số (Tuần 13, 22) + **L2/MAP** (Tuần 20) → huấn luyện bằng **Adam tự viết** (Tuần 16) → gradient check (Tuần 12).
- [ ] Đánh giá: accuracy + **bootstrap CI 95%** (Tuần 21); **so sánh A/B** hai cấu hình (có và không có PCA) bằng permutation test.
- [ ] Viết README cho notebook: mỗi bước chỉ ra **kiến thức toán ở tuần nào**.

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="w24"></a>
### Tuần 24 — 🟦 Tuần đệm (*Buffer week*), tổng ôn & thi cuối khóa (*Final exam*)

<a id="w24-lt"></a>
**Lý thuyết (T2–T6)**

| ✔ | Buổi | Đầu mục nội dung | Học ở đâu | Đầu ra |
| :-: | :--- | :--- | :--- | :--- |
| [ ] | **T2** | Học bù các buổi còn thiếu (nếu có). Nếu không thiếu: ôn GĐ1–2. | [Mốc GĐ1](#cp1) · [Mốc GĐ2](#cp2) · 📘 [CS229 Linear Algebra Review](https://cs229.stanford.edu/section/cs229-linalg.pdf) | — |
| [ ] | **T3** | Ôn GĐ3: giải tích ma trận (*Matrix Calculus*), backprop, tối ưu lồi (*Convex Optimization*). | [Mốc GĐ3](#cp3) · 📘 [MML Ch.5 (trang 145)](https://mml-book.github.io/book/mml-book.pdf#page=145), [Ch.7 (trang 231)](https://mml-book.github.io/book/mml-book.pdf#page=231) | — |
| [ ] | **T4** | Ôn GĐ4: Gaussian nhiều chiều (*multivariate Gaussian*), MLE/MAP, KL. | [Mốc GĐ4](#cp4) · 📘 [CS229 Probability Review](https://cs229.stanford.edu/section/cs229-prob.pdf) | — |
| [ ] | **T5** | Ôn thẻ Anki: lọc các thẻ hay quên nhất. | Bộ thẻ Anki của bạn | — |
| [ ] | **T6** | Xem trước bước tiếp theo (chọn 1 trong 3): ML cổ điển, Deep Learning hoặc RL. | [Mục 6](#muc-6) | Chọn được khóa học tiếp theo |

<a id="w24-t7"></a>
**Thi cuối khóa (T7, 3–4h, trên giấy)**
- [ ] Làm lại toàn bộ 4 mốc kiểm tra [GĐ1](#cp1), [GĐ2](#cp2), [GĐ3](#cp3), [GĐ4](#cp4) **không xem tài liệu**. Mục tiêu: đúng ≥ 80%.
- [ ] Câu tổng hợp: *"Suy ra toàn bộ Logistic Regression từ đầu: mô hình xác suất → likelihood → NLL = Cross-Entropy → gradient → chứng minh lồi → cập nhật GD → thêm prior Gaussian thành L2."*

<a id="w24-cn"></a>
**Python (CN)**
- [ ] Dọn repo GitHub: 25 notebook `week_00` → `week_24`, mỗi notebook có phần **Toán** (LaTeX) và **Code**.
- [ ] Viết `README.md` tổng: bảng "Notebook ↔ khái niệm toán ↔ ứng dụng AI".
- [ ] (Tùy chọn) Viết 1 bài blog giải thích một chủ đề bạn thấy hay nhất (ví dụ: "Vì sao Cross-Entropy là MLE").

↩︎ [Về bảng lộ trình](#muc-3)

---

<a id="phu-luc-b"></a>
## Phụ Lục B — Bảng Thuật Ngữ Việt – Anh (Vietnamese – English Glossary)

> Dùng khi tìm video, sách hoặc bài báo tiếng Anh. Trong toàn bộ file, tên tiếng Anh được ghi *nghiêng* trong ngoặc ngay sau thuật ngữ tiếng Việt, ví dụ: giới hạn (*limit*).

### Tên các môn học (Subjects)

| Tiếng Việt | English |
| :--- | :--- |
| Tiền giải tích | Precalculus |
| Giải tích 1 biến (vi phân + tích phân) | Single-variable Calculus (Differential + Integral Calculus), Calculus I–II |
| Giải tích nhiều biến | Multivariable Calculus, Calculus III |
| Giải tích ma trận | Matrix Calculus |
| Đại số tuyến tính (ĐSTT) | Linear Algebra |
| Tối ưu / Tối ưu lồi | Optimization / Convex Optimization |
| Xác suất | Probability |
| Thống kê | Statistics |
| Lý thuyết thông tin | Information Theory |

### Giai đoạn 1 — Giải tích 1 biến (Single-variable Calculus)

| Tiếng Việt | English | Tiếng Việt | English |
| :--- | :--- | :--- | :--- |
| Giới hạn | Limit | Giới hạn một phía | One-sided limit |
| Tính liên tục | Continuity | Đạo hàm | Derivative |
| Tiếp tuyến / Cát tuyến | Tangent line / Secant line | Tốc độ biến thiên | Rate of change |
| Quy tắc lũy thừa / tích / thương | Power / Product / Quotient rule | Quy tắc dây chuyền | Chain rule |
| Đạo hàm ẩn | Implicit differentiation | Đạo hàm bậc 2 / bậc cao | Second / Higher-order derivative |
| Xấp xỉ tuyến tính | Linear approximation | Cực trị (cực đại, cực tiểu) | Extrema (maximum, minimum) |
| Điểm tới hạn | Critical point | Điểm uốn | Inflection point |
| Tính lồi / lõm | Convexity / Concavity | Phương pháp Newton | Newton's method |
| Tích phân xác định | Definite integral | Nguyên hàm | Antiderivative |
| Tổng Riemann | Riemann sum | Định lý cơ bản của giải tích | Fundamental Theorem of Calculus |
| Đổi biến (tích phân) | u-substitution | Tích phân từng phần | Integration by parts |
| Tích phân suy rộng | Improper integral | Chuỗi Taylor / Maclaurin | Taylor / Maclaurin series |
| Tích phân số | Numerical integration | Sai phân hữu hạn / trung tâm | Finite / Central difference |

### Giai đoạn 2 — Đại số tuyến tính (Linear Algebra)

| Tiếng Việt | English | Tiếng Việt | English |
| :--- | :--- | :--- | :--- |
| Tổ hợp tuyến tính | Linear combination | Độc lập tuyến tính | Linear independence |
| Không gian vector / con | Vector space / Subspace | Cơ sở / Số chiều | Basis / Dimension |
| Hạng | Rank | Chuẩn (vector, ma trận) | Norm (vector, matrix) |
| Tích vô hướng / Tích trong | Dot product / Inner product | Trực giao / Trực chuẩn | Orthogonal / Orthonormal |
| Phép biến đổi tuyến tính | Linear transformation | Nhân ma trận | Matrix multiplication |
| Định thức | Determinant | Ma trận nghịch đảo | Inverse matrix |
| Chuyển vị / Vết | Transpose / Trace | Đổi cơ sở | Change of basis |
| Hệ phương trình tuyến tính | System of linear equations | Khử Gauss | Gaussian elimination |
| Dạng bậc thang rút gọn | Reduced row echelon form (RREF) | 4 không gian con cơ bản | Four fundamental subspaces |
| Không gian cột / hạt nhân | Column space / Null space | Phép chiếu trực giao | Orthogonal projection |
| Bình phương tối thiểu | Least squares | Phân rã QR | QR decomposition |
| Trị riêng / Vector riêng | Eigenvalue / Eigenvector | Chéo hóa | Diagonalization |
| Ma trận đối xứng | Symmetric matrix | Định lý phổ | Spectral theorem |
| Xác định dương / nửa xác định dương | Positive definite / Positive semi-definite (PD / PSD) | Dạng toàn phương | Quadratic form |
| Phân rã giá trị suy biến | Singular Value Decomposition (SVD) | Xấp xỉ hạng thấp | Low-rank approximation |
| Giả nghịch đảo | Pseudo-inverse | Số điều kiện | Condition number |
| Phân tích thành phần chính | Principal Component Analysis (PCA) | Phân rã Cholesky | Cholesky decomposition |

### Giai đoạn 3 — Giải tích nhiều biến & Tối ưu (Multivariable Calculus & Optimization)

| Tiếng Việt | English | Tiếng Việt | English |
| :--- | :--- | :--- | :--- |
| Hàm nhiều biến | Multivariable function | Đường đồng mức | Contour lines / Level curves |
| Đạo hàm riêng | Partial derivative | Vector gradient | Gradient |
| Đạo hàm có hướng | Directional derivative | Mặt phẳng tiếp xúc | Tangent plane |
| Quy tắc dây chuyền nhiều biến | Multivariable chain rule | Ma trận Jacobian / Hessian | Jacobian / Hessian matrix |
| Đồ thị tính toán | Computational graph | Lan truyền ngược | Backpropagation |
| Vi phân tự động | Automatic differentiation (autodiff) | Taylor nhiều biến | Multivariate Taylor series |
| Điểm yên ngựa | Saddle point | Kiểm định đạo hàm bậc 2 | Second derivative test |
| Tập lồi / Hàm lồi | Convex set / Convex function | Tối ưu có ràng buộc | Constrained optimization |
| Nhân tử Lagrange | Lagrange multipliers | Điều kiện KKT | Karush–Kuhn–Tucker conditions |
| Đối ngẫu | Duality | Đạo hàm dưới | Subgradient |
| Kích thước bước / Tốc độ học | Step size / Learning rate | Trung bình trượt mũ | Exponential moving average |
| Tích phân bội | Multiple integrals | Định thức Jacobian | Jacobian determinant |

### Giai đoạn 4 — Xác suất, Thống kê & Lý thuyết thông tin (Probability, Statistics & Information Theory)

| Tiếng Việt | English | Tiếng Việt | English |
| :--- | :--- | :--- | :--- |
| Không gian mẫu / Biến cố | Sample space / Event | Hoán vị / Tổ hợp | Permutation / Combination |
| Xác suất có điều kiện | Conditional probability | Công thức xác suất toàn phần | Law of total probability |
| Định lý Bayes | Bayes' theorem | Độc lập có điều kiện | Conditional independence |
| Tiên nghiệm / Hậu nghiệm / Hợp lý | Prior / Posterior / Likelihood | Biến ngẫu nhiên (rời rạc / liên tục) | Random variable (discrete / continuous) |
| Hàm khối / mật độ / phân phối tích lũy | PMF / PDF / CDF | Kỳ vọng / Phương sai | Expectation / Variance |
| Hiệp phương sai / Tương quan | Covariance / Correlation | Ma trận hiệp phương sai | Covariance matrix |
| Phân phối đồng thời / biên / có điều kiện | Joint / Marginal / Conditional distribution | Phân phối chuẩn nhiều chiều | Multivariate Gaussian (Normal) |
| Kỳ vọng có điều kiện | Conditional expectation | Đổi biến cho mật độ | Change of variables (for densities) |
| Luật số lớn | Law of Large Numbers (LLN) | Định lý giới hạn trung tâm | Central Limit Theorem (CLT) |
| Ước lượng hợp lý cực đại | Maximum Likelihood Estimation (MLE) | Ước lượng hậu nghiệm cực đại | Maximum A Posteriori (MAP) |
| Tiên nghiệm liên hợp | Conjugate prior | Họ mũ | Exponential family |
| Độ chệch / Không chệch | Bias / Unbiased | Đánh đổi độ chệch – phương sai | Bias–variance tradeoff |
| Kiểm định giả thuyết | Hypothesis testing | Khoảng tin cậy | Confidence interval |
| Mức ý nghĩa / Lực kiểm định | Significance level / Statistical power | Bất đẳng thức | Inequality (Markov, Chebyshev, Jensen) |
| Lấy mẫu / Lấy mẫu theo trọng số | Sampling / Importance sampling | Thủ thuật tái tham số hóa | Reparameterization trick |
| Entropy chéo | Cross-entropy | Phân kỳ KL | Kullback–Leibler (KL) divergence |
| Thông tin tương hỗ | Mutual information | Độ hỗn loạn của mô hình ngôn ngữ | Perplexity |

↩︎ [Về bảng lộ trình](#muc-3)

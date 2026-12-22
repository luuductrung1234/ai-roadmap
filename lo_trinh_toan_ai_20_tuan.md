# Lộ Trình 20 Tuần Ôn Tập Toán Nền Tảng Cho Ngành AI (Dành Cho Người Đi Làm)

* **Thời lượng:** 20 tuần (~5 tháng) | **Tổng thời gian:** 360 giờ (18 giờ/tuần)
* **Phân bổ lịch học:**
  * **Thứ 2 – Thứ 6:** 2 giờ/tối (10 giờ/tuần) — Học lý thuyết, xem video trực quan và làm bài tập trắc nghiệm ngắn.
  * **Thứ 7:** 4 giờ — Luyện giải bài tập tự luận bằng tay để nắm chắc quy luật biến đổi.
  * **Chủ nhật:** 4 giờ — Lập trình Python (`NumPy`, `SymPy`, `Matplotlib`, `SciPy`, `PyTorch`) để hiện thực hóa khái niệm toán học thành thuật toán AI.

---

## 1. Tổng Quan Lộ Trình & Ứng Dụng Trong AI

Thứ tự các giai đoạn được sắp xếp để kiến thức móc nối chặt chẽ: học **Giải tích 1 biến** trước, chèn **Đại số tuyến tính** ở giữa để làm chủ Vector và Ma trận, sau đó mới học **Giải tích nhiều biến** và **Xác suất thống kê**.

| Giai đoạn | Thời lượng | Trọng tâm cốt lõi | Phần có thể lướt nhanh (không cần cày sâu) | Ứng dụng trực tiếp trong AI |
| :--- | :--- | :--- | :--- | :--- |
| **Giai đoạn 1: Differential Calculus**<br>*(Giải tích vi phân 1 biến)* | **3 tuần**<br>(Tuần 1–3)<br>~54 giờ | Giới hạn, bản chất đạo hàm, quy tắc tính đạo hàm, **Chain Rule** (quy tắc dây chuyền), tìm cực trị & tối ưu hóa. | Các bài toán hình học cổ điển (*related rates* kiểu thang trượt tường). | Tiền đề của thuật toán **Gradient Descent** (tìm cực tiểu hàm mất mát) và cơ chế lan truyền đạo hàm qua các lớp hàm hợp. |
| **Giai đoạn 2: Integral Calculus**<br>*(Giải tích tích phân)* | **3 tuần**<br>(Tuần 4–6)<br>~54 giờ | Ý nghĩa diện tích dưới đường cong, nguyên hàm cơ bản, định lý cơ bản của giải tích, tích phân suy rộng, **Chuỗi Taylor**. | Mẹo biến đổi lượng giác phức tạp, tính thể tích vật thể tròn xoay. | Nền tảng của **Xác suất & Thống kê** (tính xác suất trên phân phối liên tục, kỳ vọng, phương sai) và xấp xỉ hàm số trong tối ưu hóa. |
| **Giai đoạn 3: Linear Algebra**<br>*(Đại số tuyến tính)* | **4 tuần**<br>(Tuần 7–10)<br>~72 giờ | Vector, tích vô hướng, phép nhân ma trận, hệ phương trình tuyến tính, chiếu trực giao, **Trị riêng/Vector riêng**, **SVD**. | Chứng minh định lý không gian vector trừu tượng quá hàn lâm. | Biểu diễn dữ liệu (Tensor, Embedding), tính toán song song trong mạng nơ-ron, **PCA** giảm chiều dữ liệu và hệ thống gợi ý (*Cosine Similarity*). |
| **Giai đoạn 4: Multivariable Calculus**<br>*(Giải tích nhiều biến)* | **6 tuần**<br>(Tuần 11–16)<br>~108 giờ | Đạo hàm riêng, **Vector Gradient**, **Ma trận Jacobian & Hessian**, Chain Rule nhiều biến, nhân tử Lagrange, tích phân bội. | Giải tích vectơ nâng cao (*Định lý Stokes, Green, Divergence*). | Cốt lõi của **Backpropagation** (lan truyền ngược) trong Neural Networks với hàng triệu tham số, tối ưu có ràng buộc (*SVM, Regularization*) và *Normalizing Flows*. |
| **Giai đoạn 5: Probability & Statistics**<br>*(Xác suất & Thống kê)* | **4 tuần**<br>(Tuần 17–20)<br>~72 giờ | **Định lý Bayes**, phân phối chuẩn (1D & Multivariate), **MLE & MAP**, **Entropy / Cross-Entropy / KL Divergence**, kiểm định giả thuyết. | Các bảng tra cứu phân phối thống kê cổ điển bằng tay. | Xây dựng hàm Loss (*Cross-Entropy* cho phân loại & LLM), phân loại *Naive Bayes*, mô hình sinh (*Generative AI*) và đánh giá mô hình (*A/B Testing*). |

---

## 2. Tài Nguyên Học Gọn Và Sát Nhất Cho Từng Giai Đoạn

Tất cả tài nguyên dưới đây đều **miễn phí**, chia nhỏ theo từng chủ đề, rất phù hợp để người đi làm học vào buổi tối.

### Tài nguyên dùng xuyên suốt (Sách & Công cụ)
* **Sách giáo trình chính cho AI:** [Mathematics for Machine Learning (Free PDF)](https://mml-book.github.io/book/mml-book.pdf) — Cuốn sách kinh điển kết nối trực tiếp toán học với thuật toán Machine Learning (kèm code tại [GitHub mml-book](https://github.com/mml-book/mml-book.github.io)).
* **Công cụ kiểm tra bước giải nhanh:** [WolframAlpha](https://www.wolframalpha.com/) hoặc [Symbolab](https://www.symbolab.com/) (dùng để kiểm tra kết quả giải tay ngày Thứ 7).

### Tài nguyên chi tiết theo từng giai đoạn
1. **Giai đoạn 1 & 2 (Differential & Integral Calculus):**
   * **Khóa học tương tác & Bài tập:** [Khan Academy – AP®︎/College Calculus BC](https://www.khanacademy.org/math/ap-calculus-bc) (gộp gọn cả Giải tích 1 và 2).
   * **Video hiểu bản chất trực quan:** [3Blue1Brown – Essence of Calculus (YouTube Playlist)](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr).
   * **Sách bài tập giải tay (có đáp án):** [OpenStax Calculus Volume 1](https://openstax.org/details/books/calculus-volume-1) và [OpenStax Calculus Volume 2](https://openstax.org/details/books/calculus-volume-2) (chỉ làm các bài lẻ ở cuối mỗi mục).
2. **Giai đoạn 3 (Linear Algebra):**
   * **Video hiểu bản chất trực quan (Bắt buộc xem):** [3Blue1Brown – Essence of Linear Algebra (YouTube Playlist)](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab).
   * **Khóa học tương tác & Bài tập:** [Khan Academy – Linear Algebra](https://www.khanacademy.org/math/linear-algebra).
   * **Sách tham khảo:** *Mathematics for Machine Learning* (Chương 2: Linear Algebra, Chương 3: Analytic Geometry, Chương 4: Matrix Decompositions).
3. **Giai đoạn 4 (Multivariable Calculus):**
   * **Khóa học tương tác & Bài tập:** [Khan Academy – Multivariable Calculus](https://www.khanacademy.org/math/multivariable-calculus).
   * **Sách bài tập giải tay:** [OpenStax Calculus Volume 3](https://openstax.org/details/books/calculus-volume-3) (Chương 4 & 5) và *Mathematics for Machine Learning* (Chương 5: Vector Calculus).
4. **Giai đoạn 5 (Probability & Statistics):**
   * **Video giải thích trực quan, dễ hiểu:** [StatQuest – Statistics Fundamentals (YouTube Playlist)](https://www.youtube.com/playlist?list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9) và [StatQuest – Probability (YouTube Playlist)](https://www.youtube.com/playlist?list=PLDonZNdHoJq5buZE9NcLDFk69OC0811oL).
   * **Khóa học tương tác & Bài tập:** [Khan Academy – Statistics and Probability](https://www.khanacademy.org/math/statistics-probability).
   * **Sách tham khảo:** *Mathematics for Machine Learning* (Chương 6: Probability and Distributions).

---

## 3. Bảng Lộ Trình Chi Tiết 5 Giai Đoạn (20 Tuần)

### Giai đoạn 1: Differential Calculus (Tuần 1 – Tuần 3)

| Tuần | Thứ 2 – Thứ 6 (Lý thuyết - 2h/tối) | Thứ 7 (Bài tập giải tay - 4h) | Chủ nhật (Thực hành Python - 4h) |
| :--- | :--- | :--- | :--- |
| **Tuần 1** | **Giới hạn & Bản chất đạo hàm:**<br>• Khái niệm Limit, tính liên tục.<br>• Định nghĩa đạo hàm qua tiếp tuyến & tốc độ biến thiên.<br>• Xem *Essence of Calculus* (Tập 1–3). | **Khan Academy:** Unit *Limits and continuity* + nửa đầu *Differentiation: definition*.<br>**OpenStax Vol 1:** Mục 2.2, 3.1, 3.2. | **Xấp xỉ đạo hàm số:**<br>• Tự viết hàm tính đạo hàm qua sai phân hữu hạn $\frac{f(x+h)-f(x-h)}{2h}$.<br>• Dùng `Matplotlib` vẽ đồ thị hàm số và đường tiếp tuyến. |
| **Tuần 2** | **Quy tắc đạo hàm & Chain Rule:**<br>• Đạo hàm hàm mũ ($e^x$), logarit ($\ln x$), lượng giác.<br>• Quy tắc tích, thương và **Chain Rule** (trọng tâm). | **Khan Academy:** Unit *Differentiation: composite, implicit, and inverse functions*.<br>**OpenStax Vol 1:** Mục 3.3, 3.6, 3.9. | **Mô phỏng 1D Backpropagation:**<br>• Viết chuỗi hàm hợp $y = \sigma(w \cdot x + b)$ bằng `NumPy`.<br>• Tính đạo hàm thủ công theo Chain Rule và đối chiếu với `torch.autograd`. |
| **Tuần 3** | **Ứng dụng đạo hàm & Tối ưu hóa:**<br>• Cực trị địa phương/toàn cục, tính lồi/lõm (Convexity), đạo hàm bậc 2, xấp xỉ tuyến tính. | **Khan Academy:** Unit *Analytical applications of differentiation*.<br>**OpenStax Vol 1:** Mục 4.3, 4.7. | **Thuật toán Gradient Descent 1 biến:**<br>• Tự code Gradient Descent tìm cực tiểu hàm $f(x) = x^4 - 3x^3 + 2$.<br>• Vẽ biểu đồ ảnh hưởng của *Learning Rate* (quá nhỏ, vừa đủ, quá lớn). |

### Giai đoạn 2: Integral Calculus (Tuần 4 – Tuần 6)

| Tuần | Thứ 2 – Thứ 6 (Lý thuyết - 2h/tối) | Thứ 7 (Bài tập giải tay - 4h) | Chủ nhật (Thực hành Python - 4h) |
| :--- | :--- | :--- | :--- |
| **Tuần 4** | **Tích phân xác định & Định lý cơ bản:**<br>• Tổng Riemann (diện tích dưới đường cong), nguyên hàm cơ bản, định lý cơ bản của Giải tích. | **Khan Academy:** Unit *Integration and accumulation of change*.<br>**OpenStax Vol 1:** Mục 5.1, 5.2, 5.3. | **Tính tích phân số:**<br>• Tự code quy tắc hình thang (Trapezoidal) và quy tắc Simpson.<br>• Tính diện tích dưới đường cong phân phối chuẩn (Gaussian PDF), so sánh với `scipy.integrate.quad`. |
| **Tuần 5** | **Kỹ thuật tính tích phân cốt lõi:**<br>• Đổi biến số (*u-substitution*), tích phân từng phần (*Integration by parts*).<br>• *(Bỏ qua mẹo lượng giác phức tạp)*. | **Khan Academy:** Luyện tập *u-substitution* và *Integration by parts*.<br>**OpenStax Vol 2:** Mục 3.1 (chọn lọc 15–20 bài). | **Tích phân Monte Carlo:**<br>• Dùng lấy mẫu ngẫu nhiên trong `NumPy` để ước lượng số $\pi$ và tích phân phức tạp.<br>• Vẽ đồ thị độ hội tụ sai số theo số lượng điểm mẫu. |
| **Tuần 6** | **Tích phân suy rộng & Chuỗi Taylor:**<br>• Tích phân suy rộng cận $\pm\infty$.<br>• Khái niệm chuỗi vô hạn và **Khai triển Taylor/Maclaurin**. | **Khan Academy:** Unit *Infinite sequences and series* (phần Taylor series).<br>**OpenStax Vol 2:** Mục 3.7, 6.3. | **Xấp xỉ Taylor & Tính kỳ vọng:**<br>• Vẽ đồ thị xấp xỉ $e^x$ bằng đa thức Taylor bậc 1, 3, 5.<br>• Code tính kỳ vọng $E[X] = \int x f(x)dx$ của biến ngẫu nhiên liên tục. |

### Giai đoạn 3: Linear Algebra – Đại số tuyến tính (Tuần 7 – Tuần 10)

| Tuần | Thứ 2 – Thứ 6 (Lý thuyết - 2h/tối) | Thứ 7 (Bài tập giải tay - 4h) | Chủ nhật (Thực hành Python - 4h) |
| :--- | :--- | :--- | :--- |
| **Tuần 7** | **Vector, Không gian Vector & Tích vô hướng:**<br>• Phép cộng vector, nhân vô hướng, tổ hợp tuyến tính, độc lập tuyến tính, cơ sở (Basis).<br>• Tích vô hướng (Dot product), chuẩn vector ($L_1, L_2$ norms), Cosine Similarity. | **Khan Academy:** Unit *Vectors and spaces* (phần đầu).<br>• Tự giải tay 15 bài tính chuẩn $L_1/L_2$, góc giữa 2 vector, kiểm tra độc lập tuyến tính. | **Hệ thống gợi ý đơn giản (Cosine Similarity):**<br>• Biểu diễn văn bản hoặc sở thích người dùng thành vector `NumPy`.<br>• Viết hàm tính khoảng cách Euclidean và Cosine Similarity để tìm các mục tương đồng nhất. |
| **Tuần 8** | **Ma trận & Phép biến đổi tuyến tính:**<br>• Phép nhân ma trận như phép biến đổi không gian (xoay, co giãn, chiếu).<br>• Ma trận chuyển vị, ma trận nghịch đảo, định thức (Determinant). | **Khan Academy:** Unit *Matrix transformations*.<br>• Giải tay các bài nhân ma trận $3\times 3$, tính định thức và tìm ma trận nghịch đảo $2\times 2, 3\times 3$. | **Biến đổi ảnh bằng Ma trận:**<br>• Đọc một bức ảnh bằng `NumPy`/`OpenCV`, biểu diễn tọa độ điểm ảnh dưới dạng ma trận.<br>• Áp dụng ma trận xoay (Rotation), kéo nghiêng (Shear) và lật ảnh thủ công bằng phép nhân ma trận. |
| **Tuần 9** | **Hệ phương trình tuyến tính & Không gian con:**<br>• Khử Gauss, hạng ma trận (Rank).<br>• Không gian cột (Column space), không gian hạt nhân (Null space), phép chiếu trực giao (Orthogonal projection). | **Khan Academy:** Phần *Null space and column space* và *Orthogonal projections*.<br>• Giải tay hệ phương trình tuyến tính bằng khử Gauss, tìm hình chiếu của vector lên mặt phẳng. | **Hồi quy tuyến tính bằng Đại số (Normal Equation):**<br>• Áp dụng công thức nghiệm chính xác $\hat{w} = (X^T X)^{-1} X^T y$ bằng `np.linalg` để giải bài toán dự đoán giá nhà trên tập dữ liệu giả lập. |
| **Tuần 10** | **Trị riêng, Vector riêng & Phân rã ma trận (SVD):**<br>• Eigenvalues & Eigenvectors (ý nghĩa trục bất biến).<br>• Phân rã giá trị suy biến (**SVD - Singular Value Decomposition**) — cốt lõi của giảm chiều dữ liệu. | **Khan Academy:** Unit *Alternate coordinate systems (bases)* (phần Eigenvalues/Eigenvectors).<br>• Giải tay tìm trị riêng và vector riêng cho ma trận $2\times 2$ và ma trận đối xứng $3\times 3$. | **Nén ảnh & Giảm chiều dữ liệu (PCA/SVD):**<br>• Dùng `np.linalg.svd` phân rã một bức ảnh thang độ xám thành 3 ma trận $U, \Sigma, V^T$.<br>• Tái tạo ảnh chỉ giữ lại top $k = 10, 30, 50$ giá trị suy biến để thấy trực quan cách nén dữ liệu. |

### Giai đoạn 4: Multivariable Calculus – Giải tích nhiều biến (Tuần 11 – Tuần 16)

| Tuần | Thứ 2 – Thứ 6 (Lý thuyết - 2h/tối) | Thứ 7 (Bài tập giải tay - 4h) | Chủ nhật (Thực hành Python - 4h) |
| :--- | :--- | :--- | :--- |
| **Tuần 11** | **Hàm nhiều biến & Đạo hàm riêng:**<br>• Không gian $\mathbb{R}^n$, mặt cong 3D, đường đồng mức (Contour plots), đạo hàm riêng (Partial Derivatives). | **Khan Academy:** Unit *Derivatives of multivariable functions* (Partial derivatives).<br>**OpenStax Vol 3:** Mục 4.1, 4.3. | **Trực quan hóa bề mặt hàm Loss 3D:**<br>• Dùng `np.meshgrid` và `Matplotlib` vẽ bề mặt 3D + đường đồng mức của hàm Rosenbrock.<br>• Tính đạo hàm riêng tại các tọa độ bất kỳ. |
| **Tuần 12** | **Vector Gradient & Đạo hàm có hướng:**<br>• Vector Gradient ($\nabla f$) và tính chất chỉ hướng tăng nhanh nhất, đạo hàm có hướng. | **Khan Academy:** Phần *Gradient and directional derivatives*.<br>**OpenStax Vol 3:** Mục 4.6. | **Vẽ trường Vector Gradient:**<br>• Dùng `plt.quiver` vẽ mũi tên Gradient đè lên bản đồ đường đồng mức để thấy Gradient luôn vuông góc với đường đồng mức. |
| **Tuần 13** | **Chain Rule nhiều biến & Ma trận Jacobian:**<br>• Quy tắc dây chuyền nhiều biến, đạo hàm hàm vector theo vector (**Ma trận Jacobian**). | **Khan Academy:** *Multivariable chain rule* & *The Jacobian*.<br>**Sách *Math for ML*:** Bài tập mục 5.2, 5.3. | **Tự xây dựng Mạng nơ-ron (MLP) bằng NumPy:**<br>• Tự viết Forward pass và Backward pass (tính ma trận Jacobian cho các lớp tuyến tính và ReLU/Sigmoid) để giải bài toán phân loại XOR. |
| **Tuần 14** | **Ma trận Hessian & Tối ưu hóa bậc 2:**<br>• Đạo hàm riêng bậc 2, Ma trận Hessian, điểm cực trị vs. **điểm yên ngựa (Saddle points)**. | **Khan Academy:** *Applications of multivariable derivatives* (Second partial derivative test).<br>**OpenStax Vol 3:** Mục 4.7. | **Gradient Descent vs. Phương pháp Newton:**<br>• Cài đặt Gradient Descent 2D và phương pháp Newton (dùng nghịch đảo ma trận Hessian).<br>• So sánh tốc độ hội tụ trên đồ thị đường đồng mức. |
| **Tuần 15** | **Tối ưu hóa có ràng buộc (Lagrange Multipliers):**<br>• Phương pháp nhân tử Lagrange, ý nghĩa tiếp xúc đường đồng mức (cơ sở của SVM và Regularization $L_1, L_2$). | **Khan Academy:** Phần *Lagrange multipliers*.<br>**OpenStax Vol 3:** Mục 4.8 (giải 10–12 bài có 1 ràng buộc). | **Trực quan hóa Nhân tử Lagrange:**<br>• Vẽ hàm mục tiêu $f(x,y) = x^2 + y^2$ cùng ràng buộc $x + 2y = 5$.<br>• Dùng `scipy.optimize.minimize` giải tối ưu có ràng buộc và đối chiếu nghiệm tay. |
| **Tuần 16** | **Tích phân bội & Đổi biến Jacobian:**<br>• Tích phân 2 lớp/3 lớp (xác suất đồng thời), công thức đổi biến qua định thức Jacobian (nền tảng *Normalizing Flows*). | **Khan Academy:** Unit *Integrating multivariable functions* (Double integrals & Change of variables).<br>**OpenStax Vol 3:** Mục 5.1, 5.7. | **Tối ưu hóa Mạng nơ-ron (SGD & Momentum):**<br>• Nâng cấp code mạng nơ-ron ở Tuần 13 với các bộ tối ưu Stochastic Gradient Descent (SGD), Momentum và Adam tự viết bằng `NumPy`. |

### Giai đoạn 5: Probability & Statistics – Xác suất & Thống kê (Tuần 17 – Tuần 20)

| Tuần | Thứ 2 – Thứ 6 (Lý thuyết - 2h/tối) | Thứ 7 (Bài tập giải tay - 4h) | Chủ nhật (Thực hành Python - 4h) |
| :--- | :--- | :--- | :--- |
| **Tuần 17** | **Xác suất cơ bản & Định lý Bayes:**<br>• Xác suất có điều kiện, tính độc lập, quy tắc nhân/cộng.<br>• **Định lý Bayes (Bayes' Theorem)**: Prior, Likelihood, Posterior. | **Khan Academy:** Unit *Probability* & *Conditional probability*.<br>• Giải tay 15 bài toán áp dụng Định lý Bayes (chẩn đoán y khoa, lọc thư rác). | **Bộ phân loại Naive Bayes từ đầu:**<br>• Tự code thuật toán Multinomial Naive Bayes bằng `NumPy` để phân loại tin nhắn Spam / Không Spam trên một tập dữ liệu văn bản nhỏ. |
| **Tuần 18** | **Biến ngẫu nhiên & Các phân phối xác suất:**<br>• Biến rời rạc vs. liên tục (PMF, PDF, CDF).<br>• Phân phối Bernoulli, Nhị thức (Binomial), Poisson, **Phân phối Chuẩn (Gaussian 1D & Multivariate)**. | **Khan Academy:** Unit *Random variables*.<br>**Sách *Math for ML*:** Bài tập mục 6.2, 6.5 (tính kỳ vọng, phương sai, ma trận hiệp phương sai). | **Mô phỏng Phân phối & Định lý giới hạn trung tâm:**<br>• Dùng `scipy.stats` và `NumPy` sinh dữ liệu từ nhiều phân phối khác nhau.<br>• Trực quan hóa Định lý giới hạn trung tâm (Central Limit Theorem) và phân phối chuẩn 2 chiều (2D Gaussian contours). |
| **Tuần 19** | **Ước lượng tham số (MLE & MAP):**<br>• Hợp lý cực đại (**Maximum Likelihood Estimation - MLE**).<br>• Ước lượng hậu nghiệm cực đại (**MAP**) — hiểu tại sao tối đa hóa MLE lại tương đương tối thiểu hóa hàm Loss (MSE/Cross-Entropy). | **Sách *Math for ML*:** Đọc kỹ mục 6.3 và giải tay bài toán tìm ước lượng MLE cho phân phối Bernoulli và phân phối Chuẩn (Gaussian). | **Code MLE tìm tham số phân phối:**<br>• Sinh dữ liệu nhiễu Gaussian, viết hàm Log-Likelihood và dùng Gradient Ascent (hoặc `scipy.optimize`) để tự ước lượng lại giá trị trung bình $\mu$ và độ lệch chuẩn $\sigma$. |
| **Tuần 20** | **Lý thuyết thông tin & Kiểm định giả thuyết:**<br>• Khái niệm Entropy, **Cross-Entropy**, **KL Divergence** (hàm Loss cốt lõi của mọi mô hình AI/LLM hiện nay).<br>• p-value, khoảng tin cậy (Confidence Intervals) và A/B Testing. | **Khan Academy:** Unit *Significance tests (hypothesis testing)*.<br>• Giải tay các bài tính Entropy, Cross-Entropy và KL Divergence giữa 2 phân phối rời rạc đơn giản. | **Dự án tổng kết (End-to-End Logistic Regression):**<br>• Xây dựng mô hình **Logistic Regression** hoàn chỉnh bằng `NumPy`: kết hợp nhân ma trận (ĐSTT), hàm Sigmoid + Cross-Entropy Loss (Xác suất), và Gradient Descent (Giải tích) để phân loại dữ liệu thực tế. |

---

## 4. Lời Khuyên Để Duy Trì Kỷ Luật Suốt 20 Tuần

1. **Đừng sa đà vào tính toán thủ công quá khó:** Ở các ngày Thứ 7, nếu gặp bài tích phân hoặc định thức ma trận $4\times 4$ mất quá 15 phút biến đổi đại số, hãy dùng công cụ kiểm tra bước giải (như Symbolab hoặc WolframAlpha) để xem hướng đi rồi chuyển bài tiếp theo. Trong AI, máy tính làm phần tính toán, bạn chỉ cần hiểu quy luật biến đổi.
2. **Tách biệt năng lượng ngày thường và cuối tuần:** Sau giờ làm việc buổi tối, não bộ dễ mệt mỏi. Hãy giữ các buổi tối Thứ 2 – Thứ 6 ở mức nhẹ nhàng (xem video 3Blue1Brown, làm trắc nghiệm ngắn trên Khan Academy) và dồn sự tập trung cao độ cho sáng Thứ 7 và sáng Chủ nhật.
3. **Lưu trữ code Chủ nhật thành một kho (GitHub Repo):** Mỗi Chủ nhật hãy tạo một file Jupyter Notebook (`.ipynb`) ghi chú lại công thức toán kèm code minh họa. Sau 20 tuần, bạn sẽ có một bộ sưu tập 20 bài thực hành tự code các thuật toán AI từ lõi toán học — đây là tài sản cực kỳ giá trị khi học sâu hơn hoặc phỏng vấn.
4. **Quy tắc "Không bỏ lỡ 2 ngày liên tiếp":** Nếu một buổi tối bận việc công ty hoặc quá mệt, hãy cho phép mình nghỉ, nhưng tuyệt đối không nghỉ sang tối thứ hai liên tiếp để giữ nhịp thói quen.
5. **Luôn đặt câu hỏi "Khái niệm này dùng ở đâu trong AI?":** Mỗi khi học một định nghĩa mới (ví dụ: *Jacobian*, *SVD*, *KL Divergence*), hãy nhìn lại cột *Ứng dụng trong AI* hoặc tự chạy đoạn code minh họa nhỏ để duy trì động lực thực tế.

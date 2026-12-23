# Notebook thực hành — Lộ trình 24 tuần Toán nền tảng cho AI

Mỗi notebook ứng với buổi **Chủ nhật (Python, 4h)** của một tuần trong [lộ trình](../lo_trinh_toan_ai_24_tuan.md).

## 1. Cài đặt (một lần)

Dự án dùng [uv](https://docs.astral.sh/uv/) để quản lý Python, package và môi trường ảo. File cấu hình là `pyproject.toml` trong thư mục `math/` (thư mục cha của `notebooks/`).

```bash
cd ai-roadmap/math
uv sync                 # tạo .venv (Python 3.12) và cài toàn bộ thư viện theo uv.lock
```

Các thư viện đã khai báo: `numpy`, `scipy`, `matplotlib`, `sympy`, `pandas`, `scikit-learn`, `pillow`, `torch`, `cvxpy`, `ipykernel`, `ipywidgets`, `jupyterlab`.

Thêm hoặc bớt thư viện:

```bash
uv add seaborn          # thêm
uv remove seaborn       # bớt
```

## 2. Mở notebook

**Cách A — VS Code:** mở thư mục `math/`, mở file `.ipynb`, bấm **Select Kernel** → *Python Environments* → chọn `.venv (Python 3.12)`.

**Cách B — JupyterLab:**

```bash
cd ai-roadmap/math
uv run jupyter lab notebooks/
```

## 3. Cách làm mỗi notebook

1. Chạy cell **⚙️ Thiết lập chung**. Cell này import thư viện, đặt seed `rng` và định nghĩa hàm tự chấm `check(name, got, expected)`.
2. Với mỗi bài: đọc phần **Toán**, điền code vào chỗ `TODO`, xóa dòng `raise NotImplementedError`.
3. Chạy cell kiểm tra: ✅ là đúng, ❌ là cần sửa. Các dòng `check(...)` đang bị comment thì bỏ comment khi đã làm xong.
4. Cuối notebook, viết 3–5 dòng kết luận ở mục **📝 Ghi chú & tự kiểm tra**.
5. Hàm muốn dùng lại ở tuần sau (`num_grad`, `MLP`, `Adam`…) thì chuyển vào [`mylib.py`](mylib.py) rồi `from mylib import ...`.

## 4. Danh sách notebook

| Tuần | Notebook | Chủ đề |
| :--- | :--- | :--- |
| 0 | [week_00_khoi_dong_log_broadcasting](week_00_khoi_dong_log_broadcasting.ipynb) | Hàm mũ/log, log-trick, broadcasting |
| 1 | [week_01_limits_numerical_derivative](week_01_limits_numerical_derivative.ipynb) | Đạo hàm số, sai số theo $h$ |
| 2 | [week_02_chain_rule_backprop_1d](week_02_chain_rule_backprop_1d.ipynb) | Chain Rule, backprop 1 nơ-ron, `torch.autograd` |
| 3 | [week_03_gradient_descent_1d](week_03_gradient_descent_1d.ipynb) | Gradient Descent 1D, Newton |
| 4 | [week_04_numerical_integration](week_04_numerical_integration.ipynb) | Hình thang, Simpson, định lý cơ bản |
| 5 | [week_05_taylor_monte_carlo](week_05_taylor_monte_carlo.ipynb) | Taylor, Monte Carlo, kỳ vọng |
| 6 | [week_06_vectors_cosine_similarity](week_06_vectors_cosine_similarity.ipynb) | Cosine similarity, ma trận khoảng cách |
| 7 | [week_07_matrices_transformations_einsum](week_07_matrices_transformations_einsum.ipynb) | Biến đổi ảnh, `einsum`, attention |
| 8 | [week_08_least_squares_conditioning](week_08_least_squares_conditioning.ipynb) | Bình phương tối thiểu, QR, ill-conditioning |
| 9 | [week_09_eigen_quadratic_forms](week_09_eigen_quadratic_forms.ipynb) | Power iteration, dạng toàn phương |
| 10 | [week_10_svd_pca_lora](week_10_svd_pca_lora.ipynb) | Nén ảnh SVD, PCA, LoRA |
| 11 | [week_11_gradient_rosenbrock](week_11_gradient_rosenbrock.ipynb) | Gradient, contour, `num_grad` |
| 12 | [week_12_matrix_calculus_gradcheck](week_12_matrix_calculus_gradcheck.ipynb) | Giải tích ma trận, gradient check |
| 13 | [week_13_mlp_backprop_numpy](week_13_mlp_backprop_numpy.ipynb) | MLP NumPy từ đầu |
| 14 | [week_14_hessian_newton_momentum](week_14_hessian_newton_momentum.ipynb) | GD, Momentum, Newton, điểm yên ngựa |
| 15 | [week_15_convex_constrained_lasso](week_15_convex_constrained_lasso.ipynb) | Lagrange/KKT, Ridge, Lasso (ISTA) |
| 16 | [week_16_optimizers_sgd_adam](week_16_optimizers_sgd_adam.ipynb) | SGD, Momentum, RMSProp, Adam |
| 17 | [week_17_naive_bayes_monty_hall](week_17_naive_bayes_monty_hall.ipynb) | Naive Bayes, Monty Hall, ngày sinh |
| 18 | [week_18_distributions_lln_clt](week_18_distributions_lln_clt.ipynb) | Phân phối, LLN, CLT |
| 19 | [week_19_multivariate_gaussian_flows](week_19_multivariate_gaussian_flows.ipynb) | Gaussian 2D, Cholesky, normalizing flow |
| 20 | [week_20_mle_map_bayesian](week_20_mle_map_bayesian.ipynb) | MLE, Beta–Bernoulli, hồi quy Bayes |
| 21 | [week_21_ab_test_bootstrap_sampling](week_21_ab_test_bootstrap_sampling.ipynb) | A/B test, bootstrap, importance sampling |
| 22 | [week_22_information_theory_bigram](week_22_information_theory_bigram.ipynb) | Entropy, KL, bigram LM, perplexity |
| 23 | [week_23_capstone_softmax_regression](week_23_capstone_softmax_regression.ipynb) | Dự án tổng kết |
| 24 | [week_24_review_portfolio](week_24_review_portfolio.ipynb) | Tổng ôn, sinh bảng portfolio |

## 5. Dữ liệu

- Hầu hết dữ liệu được sinh ngay trong notebook hoặc lấy từ `scikit-learn` (`load_digits`, `load_sample_image`), không cần tải về.
- Tuần 22 tự tải `names.txt` vào `../data/`. Nếu không có mạng, notebook dùng danh sách tên mẫu.
- Dữ liệu thêm (ví dụ SMS Spam cho Tuần 17) đặt vào `math/data/`. Thư mục này đã có trong [.gitignore](../../.gitignore) ở gốc repo.

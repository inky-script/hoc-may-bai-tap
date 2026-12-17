# Bài tập thực hành Học máy — Tuần 1 đến Tuần 6

Lời giải bài tập ở lớp và bài tập về nhà của 6 buổi thực hành Học máy, mỗi tuần một notebook Google Colab.
Các notebook đã được chạy sẵn, có đầy đủ kết quả, bảng và biểu đồ.

| Tuần | Chủ đề | Mở trên Colab |
|---|---|---|
| 1 | Hồi quy: Linear Regression, Logistic Regression | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/inky-script/hoc-may-bai-tap/blob/main/Tuan1_HoiQuy.ipynb) |
| 2 | Phân lớp: KNN, SVM | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/inky-script/hoc-may-bai-tap/blob/main/Tuan2_KNN_SVM.ipynb) |
| 3 | Phân lớp: Naive Bayes, Cây quyết định | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/inky-script/hoc-may-bai-tap/blob/main/Tuan3_NaiveBayes_CayQuyetDinh.ipynb) |
| 4 | Phân cụm: Hierarchical, K-Means | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/inky-script/hoc-may-bai-tap/blob/main/Tuan4_PhanCum.ipynb) |
| 5 | Giảm chiều dữ liệu: PCA, LDA | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/inky-script/hoc-may-bai-tap/blob/main/Tuan5_GiamChieu.ipynb) |
| 6 | Học tăng cường: MDP, Value/Policy Iteration, Q-Learning | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/inky-script/hoc-may-bai-tap/blob/main/Tuan6_HocTangCuong.ipynb) |

## Nội dung từng tuần

- **Tuần 1:** hồi quy giá nhà theo diện tích (thêm dữ liệu, nhiễu, nhiều biến); logistic dự đoán bệnh theo BMI; California Housing; ảnh hưởng của nhiễu; đổi ngưỡng xác suất; Boston Housing.
- **Tuần 2:** KNN trên Iris (chọn K, chuẩn hóa, các loại khoảng cách); KNN hồi quy trên Boston; SVM với nhiều cách chia dữ liệu; SVR linear/rbf; so sánh kernel; GridSearchCV; KNN và SVM trên Digits.
- **Tuần 3:** Gaussian, Multinomial và Bernoulli Naive Bayes; lọc tin nhắn spam (SMS Spam Collection); Diabetes; Decision Tree với nhiều cách chia; lưu mô hình bằng joblib; Bank Marketing; Digits.
- **Tuần 4:** phân cụm phân cấp khách hàng, sinh viên, thành phố; K-Means với phương pháp Elbow; phân cụm sản phẩm kèm đề xuất; phân cụm khách hàng cho tiếp thị; phân cụm văn bản bằng TF-IDF; phân cụm hình ảnh; K-Means trên Iris.
- **Tuần 5:** PCA giữ 95% phương sai (Wine); PCA 2D và 3D (Iris); LDA (Wine); PCA kết hợp K-Means (Digits); LDA kết hợp Logistic Regression (Digits).
- **Tuần 6:** tối ưu lộ trình xe giao hàng có tắc đường (Value Iteration); quản lý hàng tồn kho (Value Iteration và Policy Iteration); chiến lược quảng cáo (Q-Learning); làm lại các bài bằng Q-Learning; robot trong mê cung có trượt; kế hoạch sản xuất 3 tháng (Policy Iteration).

## Ghi chú

- Chạy trên Colab: **Runtime → Run all**. Không cần tải file dữ liệu. Dữ liệu được lấy từ `sklearn.datasets` hoặc tải tự động từ UCI và CMU StatLib.
- `load_boston` đã bị gỡ khỏi scikit-learn từ bản 1.2, nên dữ liệu Boston được tải từ nguồn gốc CMU StatLib.
- Các bài mở đầu bằng "giả sử có dữ liệu…" dùng **dữ liệu giả lập** có seed cố định. Các bài ở Tuần 6 là tình huống giả định, tham số được ghi rõ ở đầu mỗi bài. Số liệu thành phố ở Tuần 4 là minh họa, không phải thống kê chính thức.
- Mọi bộ tiền xử lý (chuẩn hóa, LDA, vectorizer) chỉ được fit trên tập train để tránh rò rỉ dữ liệu.

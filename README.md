# Flower Recognition

## 1. Giới thiệu

Đây là project nhận diện loài hoa bằng mô hình **Convolutional Neural Network (CNN)**.

Mục tiêu của project là train model để phân loại ảnh hoa theo từng loài khác nhau.

---

## 2. File chính

```text
flowers_train.ipynb
```

File này dùng để:

* Load dataset ảnh hoa.
* Tiền xử lý dữ liệu ảnh.
* Train mô hình CNN.
* Đánh giá model.
* Dự đoán loài hoa từ ảnh mới.

---

## 3. Cài đặt môi trường

Mở Terminal trong thư mục project:

```bash
cd /Users/nguyenngockimtuyet/AI_HW
```

Cài các thư viện cần thiết:

```bash
python3 -m pip install tensorflow keras opencv-python numpy matplotlib
```

Nếu dùng Windows:

```bash
pip install tensorflow keras opencv-python numpy matplotlib
```

---

## 4. Cấu trúc dữ liệu

Dataset được chia thành các class theo tên loài hoa.

Ví dụ:

```text
flowers_data/
├── daisy/
├── dandelion/
├── rose/
├── sunflower/
└── tulip/
```

Mỗi folder chứa ảnh của đúng loài hoa tương ứng.

---

## 5. Quy trình xử lý

```text
Ảnh hoa
→ Resize ảnh
→ Chuẩn hóa dữ liệu
→ Train CNN
→ Đánh giá model
→ Dự đoán loài hoa
```

Model học các đặc trưng như màu cánh hoa, hình dạng cánh hoa, bố cục bông hoa và nền ảnh.

---

## 6. Cách chạy

Mở file notebook:

```text
flowers_train.ipynb
```

Sau đó chạy lần lượt các cell trong notebook để train và test model.

---

## 7. Output mẫu

```text
Predicted flower: sunflower
Confidence: 91.25%
```

---

## 8. Kết luận

Project Flower Recognition giúp áp dụng CNN vào bài toán nhận diện loài hoa. Đây là bài phù hợp để luyện tập xử lý ảnh, phân loại nhiều class và đánh giá model bằng accuracy/loss.

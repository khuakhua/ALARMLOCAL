# 🛡️ SafeNation — Hệ Sinh Thái Điều Phối Cứu Trợ & An Sinh Khẩn Cấp Tự Động

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Version: v3.0 Full-Stack MVP](https://img.shields.io/badge/Version-v3.0%20Full--Stack%20MVP-emerald.svg)]()
[![Deploy: GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-indigo.svg)]()

> **"Chính phục thế giới theo thiết kế của bạn"** — Ứng dụng AI, bản đồ số và tự động hóa quy trình để rút ngắn độ trễ điều phối cứu trợ từ **hàng giờ đồng hồ xuống còn vài giây**.

---

## 🌟 1. Tổng Quan & Giá Trị Cốt Lõi (Value Proposition)

Trong các tình huống khủng hoảng diện rộng (dịch bệnh, phong tỏa cục bộ, thiên tai, ngập lụt), điểm nghẽn lớn nhất nằm ở **độ trễ truyền tin và điều phối thủ công**:
- Đường dây nóng truyền thống quá tải; tin nhắn cầu cứu trên mạng xã hội tự phát dễ bị trôi và trùng lặp.
- Cán bộ cơ sở và tình nguyện viên mất nhiều giờ tổng hợp thủ công, gây chậm trễ trong các ca cấp cứu y tế hoặc thiếu hụt nhu yếu phẩm cục bộ.

**SafeNation** giải quyết bài toán này bằng **Mô hình Hệ sinh thái 4 Trong 1**:
1. **AI Tầm Soát Y Tế & Phân Loại Khẩn Cấp (`KHAN_CAP`):** Tự động nhận diện ca nguy kịch (khó thở, tai biến, ngập sâu) và kích hoạt cảnh báo đỏ ngay lập tức.
2. **Cầu Nối Nhu Yếu Phẩm Tự Động (`AN_SINH`):** Gom nhóm đơn hàng lương thực, thuốc men thiết yếu theo từng phường/xã để tối ưu tuyến vận chuyển.
3. **Mạng Lưới Tình Nguyện Viên Cục Bộ (`TINH_NGUYEN`):** Khớp lệnh ngang hàng (Peer-to-Peer) kết nối người dân cần hỗ trợ với tình nguyện viên có phương tiện gần nhất.
4. **Giám Sát Tâm Lý & Chấn Chỉnh Tin Giả:** Theo dõi dấu hiệu hoang mang tại địa phương và phát thông cáo đính chính chính thống kịp thời.

---

## 🖥️ 2. Kiến Trúc Sản Phẩm: Bản Demo Tĩnh & Bản Production Thực Chiến

Để minh bạch cho cộng đồng mã nguồn mở và nhà phát triển:
- **Bản Web Demo (`index.html` trên GitHub Pages):** Chạy trực tiếp trên trình duyệt sử dụng `localStorage` và bản đồ OpenStreetMap/Leaflet, tích hợp trọn vẹn **7 phân hệ** (Trung tâm Chỉ huy, Cổng SOS Người dân, Ứng dụng Tình nguyện viên, Trung tâm Tâm lý & Tin giả, Mô phỏng Bot AI, Biểu đồ Điểm nóng, và Tài liệu Kiến trúc/Diễn tập).
- **Bản Production Thực Chiến (`automation/` + `database/`):** Kết nối Zalo OA / Telegram Bot $ightarrow$ AI phân loại JSON (có kiểm tra thiếu SĐT/địa chỉ & chống trùng lặp) $ightarrow$ Make.com Router $ightarrow$ Google Sheets hoặc PostgreSQL (`database/schema.sql`) + Cảnh báo Telegram tức thì.

---

## 📂 3. Cấu Trúc Kho Mã Nguồn (Repository Structure)

```text
safenation-crisis-response/
├── index.html                        # Ứng dụng Web MVP hoàn chỉnh (7 phân hệ + Bản đồ Leaflet)
├── README.md                         # Tài liệu tổng quan dự án chuẩn GitHub
├── LICENSE                           # Giấy phép mã nguồn mở xã hội (MIT License)
├── docs/
│   └── MASTER_PLAN.md                # Bản kế hoạch tổng thể 4 giai đoạn & Kịch bản diễn tập
├── database/
│   └── schema.sql                    # Cấu trúc bảng CSDL PostgreSQL chuẩn cho giai đoạn mở rộng
└── automation/
    ├── system_prompt.txt             # System Prompt chuẩn JSON có cơ chế hỏi bổ sung thông tin
    ├── make_blueprint.json           # Cấu trúc mẫu kịch bản Webhook -> AI -> Router -> Sheets/Telegram
    └── make_integration_guide.md     # Hướng dẫn tích hợp Zalo OA + Make.com + Google Sheets
```

---

## 🚀 4. Hướng Dẫn Đưa Lên GitHub Pages Trong 60 Giây

1. Tạo một Repository mới trên GitHub (ví dụ: `safenation-crisis-response`) ở chế độ **Public**.
2. Upload toàn bộ các file và thư mục trong gói dự án này lên nhánh `main`.
3. Vào **Settings** $ightarrow$ **Pages** trên GitHub.
4. Tại mục **Build and deployment**, chọn **Deploy from a branch**, chọn nhánh `main` và thư mục `/ (root)`, nhấn **Save**.
5. Truy cập đường dẫn `https://<ten-tai-khoan>.github.io/safenation-crisis-response/` để trải nghiệm hệ thống trực tuyến.

# Landing Page - Cuộc Đời Của Tôi

Landing page cá nhân về cuộc đời, kỷ niệm và trải nghiệm. Hoàn hảo để chia sẻ trên Facebook!

## 🚀 Cách Deploy

### 1. Deploy lên GitHub Pages (Miễn phí)

1. Tạo tài khoản GitHub (nếu chưa có)
2. Tạo repository mới
3. Upload tất cả các file lên repository
4. Vào Settings > Pages
5. Chọn branch `main` và folder `/root`
6. Website sẽ có địa chỉ: `https://username.github.io/repository-name`

### 2. Deploy lên Netlify (Miễn phí, dễ nhất)

1. Truy cập [netlify.com](https://netlify.com)
2. Kéo thả thư mục chứa file vào Netlify
3. Website sẽ có địa chỉ: `https://random-name.netlify.app`
4. Có thể đổi tên miền tùy chỉnh

### 3. Deploy lên Vercel (Miễn phí)

1. Truy cập [vercel.com](https://vercel.com)
2. Import project từ GitHub hoặc upload trực tiếp
3. Deploy tự động

## ✏️ Tùy chỉnh nội dung

### Thay đổi thông tin cá nhân:

1. **Tên của bạn**: Tìm `[Tên của bạn]` trong `index.html` và thay thế
2. **Thông tin về bản thân**: Sửa phần "Về Tôi" trong `index.html`
3. **Timeline**: Cập nhật các mốc thời gian trong phần "Hành Trình Cuộc Đời"
4. **Sở thích**: Thay đổi các sở thích trong phần "Sở Thích & Đam Mê"
5. **Kỷ niệm**: Thêm ảnh và mô tả trong phần "Kỷ Niệm Đáng Nhớ"
6. **Liên kết mạng xã hội**: Cập nhật các link Facebook, Instagram, Email, Zalo

### Thêm ảnh:

1. Tạo thư mục `images` trong project
2. Thêm ảnh của bạn vào thư mục
3. Thay thế các placeholder bằng thẻ `<img>`:
   ```html
   <img src="images/your-photo.jpg" alt="Mô tả">
   ```

## 📱 Tối ưu cho Facebook

Website đã được tối ưu với Open Graph tags để hiển thị đẹp khi chia sẻ trên Facebook:

- **og:title**: Tiêu đề khi chia sẻ
- **og:description**: Mô tả khi chia sẻ
- **og:image**: Ảnh hiển thị (nên là 1200x630px)

### Cập nhật ảnh chia sẻ:

1. Tạo ảnh 1200x630px
2. Upload lên hosting hoặc dùng link ảnh online
3. Cập nhật trong `index.html`:
   ```html
   <meta property="og:image" content="URL_ẢNH_CỦA_BẠN">
   ```

## 🎨 Tùy chỉnh màu sắc

Mở file `style.css` và thay đổi các biến màu:

```css
:root {
    --primary-color: #667eea;    /* Màu chính */
    --secondary-color: #764ba2;  /* Màu phụ */
    --accent-color: #f093fb;     /* Màu nhấn */
}
```

## 📂 Cấu trúc file

```
├── index.html      # File HTML chính
├── style.css       # File CSS styling
├── script.js       # File JavaScript
└── README.md       # File hướng dẫn này
```

## 🌟 Tính năng

- ✅ Responsive design (hoạt động trên mọi thiết bị)
- ✅ Smooth scrolling
- ✅ Scroll animations
- ✅ Timeline cuộc đời
- ✅ Gallery kỷ niệm
- ✅ Form liên hệ
- ✅ Nút chia sẻ Facebook
- ✅ Tối ưu SEO và Facebook sharing

## 💡 Mẹo

- Thêm ảnh thật để website sinh động hơn
- Cập nhật nội dung thường xuyên
- Kiểm tra trên mobile để đảm bảo hiển thị đẹp
- Sử dụng ảnh chất lượng cao cho phần chia sẻ Facebook

## 📞 Hỗ trợ

Nếu cần hỗ trợ, hãy liên hệ qua các kênh trong website!

---

Made with ❤️ for sharing your life story



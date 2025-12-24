# 🚀 HƯỚNG DẪN TRIỂN KHAI WEBSITE NHẬT NAM DECOR

## 📋 MỤC LỤC
1. [Cấu trúc dự án](#cấu-trúc-dự-án)
2. [Cài đặt & Chạy local](#cài-đặt--chạy-local)
3. [Tùy chỉnh nội dung](#tùy-chỉnh-nội-dung)
4. [Thêm ảnh](#thêm-ảnh)
5. [Triển khai lên hosting](#triển-khai-lên-hosting)
6. [Tối ưu SEO](#tối-ưu-seo)
7. [Bảo trì & Nâng cấp](#bảo-trì--nâng-cấp)

---

## 📁 CẤU TRÚC DỰ ÁN

```
nhatnamdecor/
├── index.html          # Trang chủ chính
├── styles.css          # CSS toàn bộ website
├── script.js           # JavaScript interactions
├── hero.html           # Component hero section (tham khảo)
├── readme.md           # Design system & guidelines
├── DEPLOYMENT.md       # File này
└── images/             # Thư mục chứa hình ảnh
    ├── README.md       # Hướng dẫn về ảnh
    ├── hero-aluminum.jpg
    ├── tran-nhom-to-ong.jpg
    ├── vach-nhom.jpg
    ├── lam-nhom.jpg
    ├── decor-nhom.jpg
    ├── project-1.jpg
    ├── project-2.jpg
    ├── project-3.jpg
    ├── project-4.jpg
    └── project-5.jpg
```

---

## 🖥️ CÀI ĐẶT & CHẠY LOCAL

### Cách 1: Mở trực tiếp (Đơn giản nhất)
```bash
# Mở file index.html bằng trình duyệt
open index.html
# Hoặc double-click vào file index.html
```

### Cách 2: Dùng Live Server (Khuyên dùng - hot reload)

#### Với VS Code:
1. Cài extension "Live Server" của Ritwick Dey
2. Right-click vào `index.html`
3. Chọn "Open with Live Server"
4. Website tự động mở tại `http://localhost:5500`

#### Với Python:
```bash
# Python 3
python3 -m http.server 8000

# Mở browser: http://localhost:8000
```

#### Với Node.js:
```bash
# Cài http-server global
npm install -g http-server

# Chạy server
http-server -p 8000

# Mở browser: http://localhost:8000
```

---

## ✏️ TÙY CHỈNH NỘI DUNG

### 1. Thay đổi thông tin liên hệ

**File**: `index.html`

Tìm và thay đổi:
```html
<!-- Trong CTA Section -->
<a href="tel:+84123456789" class="btn btn-primary btn-large">

<!-- Trong Footer -->
Email: contact@nhatnamdecor.vn
Hotline: +84 123 456 789
Địa chỉ: Huế, Thừa Thiên Huế
```

### 2. Thay đổi màu sắc chủ đạo

**File**: `styles.css` - Dòng 8-14

```css
/* Thay đổi accent color */
.btn-primary {
  background: linear-gradient(135deg, #c9ab7a, #b9965a);
}

/* Thay đổi màu hover, border, v.v. */
```

### 3. Thêm/Sửa section

Mỗi section trong `index.html` được bao bởi tag `<section>`:
- Copy section tương tự
- Đổi class name nếu cần style riêng
- Thay nội dung text & image

### 4. Thay đổi font chữ

**File**: `index.html` - Dòng 11

```html
<!-- Thay Google Fonts link -->
<link href="https://fonts.googleapis.com/css2?family=TÊN_FONT_MỚI&display=swap">
```

**File**: `styles.css` - Dòng 23, 37

```css
/* Thay font family */
font-family: 'TÊN_FONT_MỚI', sans-serif;
```

---

## 🖼️ THÊM ẢNH

### 1. Chuẩn bị ảnh

Xem hướng dẫn chi tiết trong: `images/README.md`

**Yêu cầu tối thiểu:**
- Hero: 1920x1080px, < 500KB
- Solution: 1200x900px, < 300KB
- Projects: 1200x900px hoặc 1600x900px, < 300KB

### 2. Tối ưu ảnh

**Tool online:**
- TinyPNG: https://tinypng.com
- Squoosh: https://squoosh.app

**Sau khi tối ưu:**
- Đặt ảnh vào thư mục `/images/`
- Đảm bảo tên file khớp với code trong HTML

### 3. Kiểm tra ảnh

Mở DevTools (F12) > Console:
- Nếu có lỗi 404: tên file không đúng
- Nếu ảnh mờ: độ phân giải thấp
- Nếu tải chậm: dung lượng quá lớn

---

## 🌐 TRIỂN KHAI LÊN HOSTING

### Option 1: Netlify (Khuyên dùng - Free & Dễ)

1. **Tạo tài khoản**: https://netlify.com
2. **Kéo thả folder dự án** vào Netlify Drop
3. **Hoặc kết nối Git:**
   ```bash
   # Init git (nếu chưa có)
   git init
   git add .
   git commit -m "Initial commit"
   
   # Push lên GitHub
   git remote add origin YOUR_REPO_URL
   git push -u origin main
   
   # Trong Netlify: New site from Git > Chọn repo
   ```
4. **Setup domain tùy chỉnh** (nếu có)

**Ưu điểm:**
- Free SSL/HTTPS tự động
- Deploy tự động khi push code
- CDN toàn cầu
- Form submission (có thể dùng cho contact form)

### Option 2: Vercel

Tương tự Netlify:
1. https://vercel.com
2. Import Git repository
3. Deploy

### Option 3: GitHub Pages (Free)

```bash
# Push code lên GitHub
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin YOUR_REPO_URL
git push -u origin main

# Settings > Pages > Source: main branch
# Website sẽ có tại: https://USERNAME.github.io/nhatnamdecor
```

### Option 4: Hosting truyền thống (cPanel/FTP)

1. Nén toàn bộ folder thành `.zip`
2. Upload lên hosting qua FTP/File Manager
3. Giải nén vào thư mục `public_html`
4. Point domain đến hosting

**FTP Tools:**
- FileZilla (free)
- Cyberduck (free)

---

## 🔍 TỐI ƯU SEO

### 1. Meta Tags (Đã có sẵn trong index.html)

Tùy chỉnh:
```html
<title>Nhật Nam Decor - Giải Pháp Nhôm Cao Cấp Tại Huế</title>
<meta name="description" content="MÔ TẢ CỦA BẠN">
```

### 2. Thêm Open Graph (Social Share)

Thêm vào `<head>`:
```html
<meta property="og:title" content="Nhật Nam Decor">
<meta property="og:description" content="Giải pháp nhôm cao cấp">
<meta property="og:image" content="https://yoursite.com/images/og-image.jpg">
<meta property="og:url" content="https://yoursite.com">
<meta name="twitter:card" content="summary_large_image">
```

### 3. Google Analytics (Tracking)

Trước tag `</head>`:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### 4. Sitemap.xml (Optional)

Tạo file `sitemap.xml`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://yoursite.com/</loc>
    <lastmod>2025-12-25</lastmod>
    <priority>1.0</priority>
  </url>
</urlset>
```

### 5. Google Search Console

1. Đăng ký: https://search.google.com/search-console
2. Verify domain
3. Submit sitemap

---

## 🛠️ BẢO TRÌ & NÂNG CẤP

### Checklist định kỳ

**Hàng tháng:**
- [ ] Kiểm tra broken links
- [ ] Update dự án mới (gallery)
- [ ] Kiểm tra tốc độ tải trang
- [ ] Xem Google Analytics

**Hàng quý:**
- [ ] Update nội dung (giá, dịch vụ mới)
- [ ] Tối ưu ảnh mới
- [ ] Kiểm tra responsive trên thiết bị mới
- [ ] Backup website

### Nâng cấp tương lai

**Phase 2 (Sau 3 tháng):**
- [ ] Thêm trang con (Giải pháp, Dự án, Về chúng tôi)
- [ ] Contact form với backend (Netlify Forms / Formspree)
- [ ] Blog/Tin tức
- [ ] Filter gallery theo dự án

**Phase 3 (Sau 6 tháng):**
- [ ] Admin dashboard (CMS nhẹ)
- [ ] Multi-language (English)
- [ ] Lightbox cho gallery
- [ ] Chatbot/Live chat

---

## 🐛 TROUBLESHOOTING

### Vấn đề thường gặp

**1. Ảnh không hiển thị:**
- Kiểm tra path: `images/TÊN_FILE.jpg` (phân biệt hoa thường)
- Kiểm tra file tồn tại trong folder
- Clear cache browser (Ctrl + Shift + R)

**2. CSS không áp dụng:**
- Kiểm tra link CSS trong HTML
- Clear cache
- Kiểm tra syntax CSS (dùng VS Code format)

**3. JavaScript không chạy:**
- Mở Console (F12) xem lỗi
- Kiểm tra `<script src="script.js">` trước `</body>`

**4. Responsive không đúng:**
- Test trên Chrome DevTools (F12 > Device toolbar)
- Kiểm tra viewport meta tag
- Review CSS media queries

**5. Font không load:**
- Kiểm tra Google Fonts link
- Kiểm tra internet connection
- Thử font dự phòng (sans-serif)

---

## 📞 HỖ TRỢ

### Tài nguyên học thêm

**HTML/CSS:**
- MDN Web Docs: https://developer.mozilla.org
- W3Schools: https://w3schools.com

**Performance:**
- PageSpeed Insights: https://pagespeed.web.dev
- GTmetrix: https://gtmetrix.com

**Design:**
- Awwwards: https://awwwards.com
- Dribbble: https://dribbble.com

---

## ✅ CHECKLIST TRƯỚC KHI DEPLOY

- [ ] Tất cả ảnh đã được thêm và tối ưu
- [ ] Thông tin liên hệ đã được cập nhật
- [ ] Test trên Chrome, Safari, Firefox
- [ ] Test responsive (mobile, tablet, desktop)
- [ ] Meta tags SEO đã setup
- [ ] Google Analytics đã cài (nếu cần)
- [ ] Domain đã point đúng
- [ ] SSL certificate đã active (HTTPS)
- [ ] Đã backup source code

---

## 🎉 HOÀN THÀNH!

Website của bạn đã sẵn sàng triển khai. Chúc bạn thành công!

**Cần hỗ trợ thêm?**
- Đọc lại `readme.md` để hiểu design system
- Xem `hero.html` để tham khảo component
- Test thường xuyên trên nhiều thiết bị

---

**Version**: 1.0  
**Last updated**: December 25, 2025  
**Author**: AI Assistant for Nhật Nam Decor

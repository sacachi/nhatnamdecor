# HƯỚNG DẪN TẠO LOGO.PNG VÀ FAVICON

## 📋 YÊU CẦU

### Logo chính (logo.png)
- **Kích thước**: 360x100px (có thể scale down)
- **Format**: PNG với transparent background
- **Màu sắc**: 
  - Primary: Champagne Gold (#C9AB7A)
  - Text: White (#FFFFFF) hoặc Dark (#0E0E0E)
- **Nội dung**: 
  - Text "NHẬT NAM" hoặc "NHẬT NAM DECOR"
  - Font: Montserrat Bold hoặc tương tự
  - Có thể có icon/symbol aluminum

### Favicon (nhiều sizes)
- **favicon-16x16.png**: 16x16px
- **favicon-32x32.png**: 32x32px
- **apple-touch-icon.png**: 180x180px
- **og-image.jpg**: 1200x630px (for social media)

---

## 🎨 CÁCH TẠO LOGO

### Option 1: Canva (Dễ nhất)
1. Vào canva.com
2. Tạo design 360x100px
3. Text: "NHẬT NAM DECOR"
   - Font: Montserrat Bold
   - Color: #C9AB7A (champagne gold)
4. Thêm icon nhôm/geometric shape nếu muốn
5. Download PNG transparent background

### Option 2: Figma (Professional)
```
1. Create frame 360x100px
2. Add text "NHẬT NAM"
   - Font: Montserrat Semi-Bold
   - Size: 32px
   - Letter spacing: 8%
   - Color: #C9AB7A
3. Optional: Add geometric icon (hexagon/line pattern)
4. Export PNG @2x
```

### Option 3: AI Generate (Nhanh)
**Midjourney Prompt:**
```
minimalist logo design for "NHAT NAM DECOR", champagne gold color #C9AB7A, modern sans-serif font, geometric aluminum symbol, transparent background, luxury brand identity, clean professional style --ar 18:5 --v 6
```

**DALL-E Prompt:**
```
Professional minimalist logo design for "NHẬT NAM DECOR" aluminum company. Champagne gold color (#C9AB7A) on transparent background. Modern sans-serif font, clean geometric symbol, luxury architectural brand, horizontal layout 360x100 pixels
```

---

## 🔧 CÁCH TẠO FAVICON

### Sử dụng Favicon Generator
1. Tạo logo vuông 512x512px
2. Vào: https://realfavicongenerator.net
3. Upload logo
4. Customize:
   - iOS: Solid background #0E0E0E
   - Android: Transparent
   - Windows: Solid background
5. Generate và download package

### Manual với Photoshop/Figma
```
1. Tạo logo vuông 512x512px
2. Export các sizes:
   - 16x16px → favicon-16x16.png
   - 32x32px → favicon-32x32.png
   - 180x180px → apple-touch-icon.png
3. Ensure sharp edges (no blur)
```

---

## 📱 OG IMAGE (Social Media)

### Kích thước: 1200x630px

**Nội dung:**
- Background: Dark gradient (#0E0E0E to #1A1A1A)
- Logo lớn ở giữa
- Text: "Giải Pháp Nhôm Cao Cấp"
- Tagline: "Nhôm Tổ Ong · Nhôm Định Hình · Thi Công Chuyên Nghiệp"
- Visual: Subtle aluminum texture hoặc geometric pattern

**Tool:**
- Canva: Template "Facebook Post" resize to 1200x630
- Figma: Frame 1200x630px

---

## 💡 THIẾT KẾ ĐƠN GIẢN

Nếu không có designer, đây là thiết kế tối giản:

### Logo text-only:
```
┌────────────────────┐
│                    │
│  NHẬT NAM DECOR    │
│                    │
└────────────────────┘

Font: Montserrat Bold
Color: #C9AB7A
Size: 32px
Letter-spacing: 12%
All caps
```

### Logo với icon:
```
┌────────────────────┐
│   ◇                │
│   │  NHẬT NAM      │
│                    │
└────────────────────┘

◇ = Hexagon shape (aluminum honeycomb)
Color: #C9AB7A
```

---

## 📦 FILE CẦN TẠO

```
images/
├── logo.png              (360x100px, transparent)
├── logo-dark.png         (nếu cần cho bg sáng)
├── og-image.jpg          (1200x630px, for social)
favicon-16x16.png         (root folder)
favicon-32x32.png         (root folder)
apple-touch-icon.png      (root folder)
```

---

## ✅ CHECKLIST

- [ ] Logo.png đã có transparent background
- [ ] Logo rõ nét ở size 180px width (hiển thị nav)
- [ ] Logo visible trên background tối (#0E0E0E)
- [ ] Favicon sharp ở 16x16px
- [ ] OG image có đầy đủ thông tin
- [ ] Tất cả file đã được optimize (<100KB)
- [ ] Test logo trên mobile và desktop

---

## 🎯 NẾU KHÔNG CÓ LOGO

Tạm thời dùng text logo trong CSS:

```css
.nav-logo a {
  font-size: 20px;
  font-weight: 600;
  letter-spacing: 0.15em;
  color: #c9ab7a;
  text-transform: uppercase;
}
```

HTML:
```html
<div class="nav-logo">
  <a href="/">NHẬT NAM</a>
</div>
```

---

## 📞 TÙY CHỌN THUÊ DESIGNER

Nếu cần logo professional:
- Fiverr: $20-50 (3-5 ngày)
- 99designs: $299+ (contest)
- Upwork: $100-300
- Designer Việt Nam: 500k-2tr VNĐ

**Brief gửi designer:**
- Tên: NHẬT NAM DECOR
- Ngành: Vật liệu nhôm kiến trúc
- Màu: Champagne Gold (#C9AB7A), Black (#0E0E0E)
- Style: Minimal, luxury, architectural
- Deliverables: PNG transparent, multiple sizes, source file

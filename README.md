# 🎨 Portfolio Website - Trần Tuấn Anh

Portfolio website tĩnh hiện đại và chuyên nghiệp cho Senior Software Engineer.

## 📋 Tổng quan

Website portfolio single-page responsive với:
- ✨ Modern gradient design
- 🎭 Smooth animations & transitions
- 📱 Fully responsive (Desktop, Tablet, Mobile)
- ⚡ Fast loading & lightweight
- 🎯 SEO-friendly HTML5 semantic structure

## 🚀 Tính năng

### 1. **Hero Section**
- Typing animation effect với nhiều job titles
- Counter animation cho thống kê (80+ apps, 700+ users, etc.)
- Gradient background với parallax effect
- Call-to-action buttons

### 2. **About Section**
- Giới thiệu chi tiết
- Danh sách achievements với icons
- Placeholder cho ảnh cá nhân (dễ dàng thay thế)

### 3. **Skills Section**
- 6 categories: Frontend, Backend, Database & Cloud, AI & Automation, Integration, Mobile
- Interactive hover effects
- Icon-based design

### 4. **Projects Section**
- Featured project với Application Center screenshot
- 6 project cards khác với icons và impact metrics
- Technology tags
- Hover animations

### 5. **Timeline Section**
- Vertical timeline với gradient line
- Career journey từ 2013 đến nay
- 3 phases at TTT Corporation

### 6. **Contact Section**
- Contact information cards
- Download CV button
- Social media links (placeholder)

### 7. **Navigation**
- Fixed navbar với blur effect
- Smooth scroll to sections
- Active link highlighting
- Mobile hamburger menu

## 📁 Cấu trúc thư mục

```
portfolio/
├── index.html          # Main HTML file
├── css/
│   └── style.css      # All styles
├── js/
│   └── main.js        # JavaScript interactions
└── images/
    └── application-center.png  # Application Center screenshot
```

## ✏️ Customization Guide

### 🖼️ Thay thế hình ảnh

#### 1. Ảnh cá nhân
Trong file `index.html`, tìm phần:
```html
<div class="image-placeholder">
```

Thay thế bằng:
```html
<img src="images/my-photo.jpg" alt="Trần Tuấn Anh" style="width: 100%; height: 100%; object-fit: cover; border-radius: 20px;">
```

Upload ảnh của bạn vào thư mục `images/` với tên `my-photo.jpg`

#### 2. Screenshots dự án
- Upload screenshots vào thư mục `images/`
- Đặt tên như: `crm-dashboard.png`, `hrm-system.png`, etc.
- Update trong file HTML ở phần project cards:

```html
<div class="project-card-header">
    <img src="images/crm-dashboard.png" alt="CRM Dashboard" style="width: 100%; height: 100%; object-fit: cover; border-radius: 12px;">
</div>
```

### 📄 Thêm CV để download

1. Upload file CV PDF vào thư mục `portfolio/`
2. Đổi tên thành `CV_TranTuanAnh.pdf`
3. Trong `index.html`, tìm dòng:
```html
<a href="#" class="btn btn-primary" id="downloadCV">
```

Thay bằng:
```html
<a href="CV_TranTuanAnh.pdf" download class="btn btn-primary">
```

### 🔗 Update social media links

Trong file `index.html`, tìm phần:
```html
<div class="social-links">
    <a href="#" class="social-link"><i class="fab fa-linkedin"></i></a>
    <a href="#" class="social-link"><i class="fab fa-github"></i></a>
    <a href="#" class="social-link"><i class="fab fa-facebook"></i></a>
</div>
```

Update các links:
```html
<div class="social-links">
    <a href="https://www.linkedin.com/in/your-profile" target="_blank" class="social-link">
        <i class="fab fa-linkedin"></i>
    </a>
    <a href="https://github.com/your-username" target="_blank" class="social-link">
        <i class="fab fa-github"></i>
    </a>
    <a href="https://www.facebook.com/your-profile" target="_blank" class="social-link">
        <i class="fab fa-facebook"></i>
    </a>
</div>
```

### 🎨 Thay đổi màu sắc

Trong file `css/style.css`, tìm phần `:root` và update colors:

```css
:root {
    --primary-color: #667eea;      /* Màu chính */
    --secondary-color: #764ba2;    /* Màu phụ */
    --accent-color: #f093fb;       /* Màu nhấn */
    /* ... */
}
```

### ✍️ Chỉnh sửa nội dung

Tất cả nội dung text đều ở trong file `index.html`. Bạn có thể:
- Sửa text trực tiếp trong HTML
- Thêm/xóa project cards
- Update thông tin contact
- Chỉnh sửa timeline

## 🔧 Advanced Customization

### Thêm Google Analytics
Thêm trước tag `</head>` trong `index.html`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_TRACKING_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_TRACKING_ID');
</script>
```

### Thêm Favicon
1. Tạo favicon (16x16, 32x32, 64x64 pixels)
2. Upload vào thư mục portfolio
3. Thêm trong `<head>`:

```html
<link rel="icon" type="image/png" sizes="32x32" href="favicon-32x32.png">
<link rel="icon" type="image/png" sizes="16x16" href="favicon-16x16.png">
```

### Optimize cho Production

#### 1. Minify CSS & JS
Sử dụng online tools hoặc build tools để minify files

#### 2. Optimize Images
- Compress images với tools như TinyPNG
- Convert sang WebP format cho file size nhỏ hơn
- Sử dụng responsive images:

```html
<img src="image-small.jpg" 
     srcset="image-small.jpg 400w, image-medium.jpg 800w, image-large.jpg 1200w"
     sizes="(max-width: 640px) 400px, (max-width: 1024px) 800px, 1200px"
     alt="Description">
```

## 📱 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🐛 Troubleshooting

### Issue: Images không hiển thị
- Check path trong HTML có đúng không
- Verify files đã upload đúng thư mục `images/`
- Check permissions trên NAS

### Issue: CSS/JS không load
- Clear browser cache (Ctrl+F5)
- Check paths trong HTML có đúng không
- Verify Web Station đã enable

### Issue: Mobile menu không hoạt động
- Check JavaScript có load không (F12 Developer Tools)
- Verify không có JavaScript errors

## 📊 Performance Tips

1. **Enable Gzip compression** trên Synology Web Station
2. **Browser caching**: Thêm vào `.htaccess` (nếu dùng Apache)
3. **Lazy loading images**: Thêm `loading="lazy"` vào img tags
4. **CDN**: Sử dụng CDN cho Font Awesome (đã có sẵn)

## 🔒 Security Tips cho Synology

1. Enable HTTPS trên Web Station
2. Restrict access với firewall rules nếu cần
3. Regular backup website files
4. Update Synology DSM thường xuyên

## 💡 Tips & Best Practices

1. **Regular Updates**: Update thông tin và dự án thường xuyên
2. **Analytics**: Monitor traffic với Google Analytics
3. **Mobile Testing**: Test trên nhiều devices
4. **SEO**: Add meta descriptions, Open Graph tags
5. **Accessibility**: Ensure good contrast ratios, alt texts

## 🆘 Support

Nếu gặp vấn đề, bạn có thể:
1. Check browser console (F12) for errors
2. Verify file paths và permissions
3. Test trên local machine trước
4. Check Synology Web Station logs

## 📝 Changelog

### Version 1.0.0 (2025-11-09)
- ✨ Initial release
- 🎨 Modern gradient design
- 📱 Fully responsive
- ⚡ Smooth animations
- 🖼️ Application Center screenshot included
- 📋 Easy customization structure

---

**Created by Trần Tuấn Anh**  
Portfolio Template v1.0 - November 2025

**Happy customizing! 🚀**

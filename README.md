
# Cà Phê Sáng — Demo AIEO cho quán cà phê địa phương

Website demo chuyển đổi thành một trang quán cà phê địa phương để minh hoạ các kỹ thuật AIEO:

- `index.html` — Trang chủ: thông tin nhanh, menu, giờ mở cửa, FAQ.
- `about.html` — Giới thiệu và case study AIEO.
- `contact.html` — Trang liên hệ và form.

## Xem trước local

Sử dụng Python (nếu đã cài):

```powershell
python -m http.server 8000
```

Mở http://localhost:8000 trong trình duyệt và kiểm tra các trang `index.html`, `about.html`, `contact.html`.

## Schema & kỹ thuật áp dụng

- `LocalBusiness` (`CafeOrCoffeeShop`) để giúp AI trích dẫn địa chỉ, giờ mở cửa và số điện thoại.
- `FAQPage`, `WebSite`, `BreadcrumbList` để tăng khả năng xuất hiện trong câu trả lời AI.
- Metadata Open Graph / Twitter để preview khi chia sẻ.
- `sitemap.xml` và `robots.txt` để hỗ trợ crawl.

## Triển khai nhanh

Hướng dẫn tương tự: GitHub Pages, Netlify, Vercel. Với Netlify/GitHub Pages không cần build command cho site tĩnh.

## Gợi ý bước tiếp theo

- Thêm trang bài viết hoặc menu chi tiết với Schema `MenuItem` / `Menu` để AI trích xuất sản phẩm cụ thể.
- Thêm microdata trích dẫn (citations) cho nguồn tin nếu bạn xuất bản nội dung chuyên sâu.


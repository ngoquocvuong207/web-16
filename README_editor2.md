# Editor 2: Trang giải thích HTTP và HTTPS

Bài tập tạo trang HTML so sánh HTTP và HTTPS bằng bảng, danh sách hoặc card — có thể thêm tương tác bằng JavaScript.

---

## Yêu cầu bài tập

- **TODO 1**: Viết cấu trúc HTML chính
- **TODO 2**: Bổ sung nội dung, bảng, danh sách hoặc form theo đề
- **TODO 3**: Thêm script nếu đề yêu cầu tương tác
- Tự gõ code, test trên editor online, đẩy lên GitHub Pages, nộp 2 link

---

## Cấu trúc file

```
project/
├── index.html
└── style.css   (tuỳ chọn)
```

---

## Mã HTML mẫu đầy đủ

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HTTP và HTTPS</title>
  <style>
    /* TODO 1 — CSS nền */
    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: sans-serif;
      background: #f0f4f8;
      color: #1a202c;
      padding: 2rem;
    }

    h1 {
      text-align: center;
      margin-bottom: 0.5rem;
      font-size: 1.8rem;
    }

    .subtitle {
      text-align: center;
      color: #666;
      margin-bottom: 2rem;
      font-size: 0.95rem;
    }

    /* TODO 2 — Card layout */
    .cards {
      display: flex;
      gap: 1.5rem;
      justify-content: center;
      flex-wrap: wrap;
      margin-bottom: 2rem;
    }

    .card {
      background: white;
      border-radius: 12px;
      border: 1px solid #ddd;
      padding: 1.5rem;
      width: 280px;
    }

    .card.https {
      border-color: #38a169;
      border-width: 2px;
    }

    .card h2 {
      font-size: 1.4rem;
      margin-bottom: 0.25rem;
    }

    .card .port {
      font-size: 0.8rem;
      color: #888;
      margin-bottom: 1rem;
    }

    .card ul {
      list-style: none;
      padding: 0;
    }

    .card ul li {
      padding: 0.4rem 0;
      border-top: 1px solid #f0f0f0;
      font-size: 0.9rem;
      display: flex;
      justify-content: space-between;
    }

    .badge {
      display: inline-block;
      padding: 2px 10px;
      border-radius: 20px;
      font-size: 0.75rem;
      font-weight: bold;
    }

    .badge.no   { background: #fff5f5; color: #c53030; }
    .badge.yes  { background: #f0fff4; color: #276749; }

    /* TODO 2 — Bảng so sánh */
    .table-wrap {
      background: white;
      border-radius: 12px;
      border: 1px solid #ddd;
      padding: 1.5rem;
      max-width: 680px;
      margin: 0 auto 2rem;
      overflow-x: auto;
    }

    .table-wrap h2 {
      font-size: 1rem;
      color: #555;
      margin-bottom: 1rem;
      text-transform: uppercase;
      letter-spacing: 0.05em;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.9rem;
    }

    th {
      text-align: left;
      padding: 8px 12px;
      background: #f7fafc;
      border-bottom: 2px solid #e2e8f0;
      color: #555;
    }

    td {
      padding: 10px 12px;
      border-bottom: 1px solid #f0f0f0;
      vertical-align: top;
    }

    td.http-val { color: #c53030; }
    td.https-val { color: #276749; }

    /* TODO 3 — Nút toggle */
    .toggle-btn {
      display: block;
      margin: 0 auto 1rem;
      padding: 0.5rem 1.5rem;
      background: #3182ce;
      color: white;
      border: none;
      border-radius: 8px;
      font-size: 0.9rem;
      cursor: pointer;
    }

    .toggle-btn:hover { background: #2b6cb0; }

    #detail { display: none; }
    #detail.show { display: block; }
  </style>
</head>
<body>

  <!-- TODO 1: Cấu trúc HTML chính -->
  <h1>HTTP vs HTTPS</h1>
  <p class="subtitle">So sánh hai giao thức truyền tải web phổ biến nhất</p>

  <!-- TODO 2: Cards -->
  <div class="cards">
    <div class="card">
      <h2>🔓 HTTP</h2>
      <p class="port">HyperText Transfer Protocol — Cổng 80</p>
      <ul>
        <li><span>Mã hóa</span>     <span class="badge no">Không</span></li>
        <li><span>Chứng chỉ SSL</span><span class="badge no">Không</span></li>
        <li><span>SEO</span>        <span class="badge no">Bị phạt</span></li>
        <li><span>Tốc độ</span>     <span>Nhanh hơn</span></li>
      </ul>
    </div>

    <div class="card https">
      <h2>🔒 HTTPS</h2>
      <p class="port">HTTP Secure — Cổng 443</p>
      <ul>
        <li><span>Mã hóa</span>     <span class="badge yes">TLS/SSL</span></li>
        <li><span>Chứng chỉ SSL</span><span class="badge yes">Có</span></li>
        <li><span>SEO</span>        <span class="badge yes">Ưu tiên</span></li>
        <li><span>Tốc độ</span>     <span>HTTP/2 hỗ trợ</span></li>
      </ul>
    </div>
  </div>

  <!-- TODO 3: Nút tương tác (JavaScript) -->
  <button class="toggle-btn" onclick="toggleDetail()">Xem bảng so sánh chi tiết ▼</button>

  <div id="detail">
    <div class="table-wrap">
      <h2>Bảng so sánh chi tiết</h2>
      <table>
        <thead>
          <tr>
            <th>Tiêu chí</th>
            <th>HTTP</th>
            <th>HTTPS</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Giao thức bảo mật</td>
            <td class="http-val">Không có</td>
            <td class="https-val">TLS 1.2 / 1.3</td>
          </tr>
          <tr>
            <td>Cổng mặc định</td>
            <td>80</td>
            <td>443</td>
          </tr>
          <tr>
            <td>Dữ liệu truyền</td>
            <td class="http-val">Văn bản thô</td>
            <td class="https-val">Đã mã hóa</td>
          </tr>
          <tr>
            <td>Nguy cơ tấn công</td>
            <td class="http-val">Man-in-the-middle</td>
            <td class="https-val">Rất khó tấn công</td>
          </tr>
          <tr>
            <td>Phù hợp cho</td>
            <td>Nội bộ, học tập</td>
            <td class="https-val">Mọi web công khai</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>

  <!-- TODO 3: Script tương tác -->
  <script>
    function toggleDetail() {
      const box = document.getElementById('detail');
      const btn = document.querySelector('.toggle-btn');
      box.classList.toggle('show');
      btn.textContent = box.classList.contains('show')
        ? 'Ẩn bảng so sánh ▲'
        : 'Xem bảng so sánh chi tiết ▼';
    }
  </script>

</body>
</html>
```

---

## Giải thích các TODO

| TODO | Nội dung | Đã làm |
|------|----------|--------|
| TODO 1 | Viết cấu trúc HTML chính (`head`, `body`, `h1`, layout) | `body`, `h1`, `.subtitle`, `.cards` |
| TODO 2 | Bổ sung nội dung bảng/danh sách | Card 2 cột + `<table>` so sánh |
| TODO 3 | Thêm script tương tác | Nút toggle ẩn/hiện bảng |

---

## Kiến thức cốt lõi: HTTP vs HTTPS

| Điểm | HTTP | HTTPS |
|------|------|-------|
| Viết đầy đủ | HyperText Transfer Protocol | HTTP Secure |
| Cổng | 80 | 443 |
| Mã hóa | Không — dữ liệu truyền dạng văn bản thô | TLS/SSL — mã hóa toàn bộ nội dung |
| Rủi ro | Dễ bị nghe lén (man-in-the-middle) | Khó bị tấn công giữa đường |
| SEO | Google giảm thứ hạng | Google ưu tiên xếp hạng cao |
| Trình duyệt | Cảnh báo "Không an toàn" | Hiển thị ổ khóa xanh |
| Dùng khi | Môi trường nội bộ, học tập | Mọi trang web công khai |

---

## Cách nộp bài

1. Tạo repo mới trên GitHub
2. Upload `index.html`
3. **Settings → Pages → Branch: main → Save**
4. Nộp 2 link:
   - Repo: `https://github.com/username/repo-name`
   - Pages: `https://username.github.io/repo-name`

---

## Checklist trước khi nộp

- [ ] File tên là `index.html`
- [ ] Có bảng hoặc card so sánh HTTP vs HTTPS
- [ ] Trang chạy đúng trên editor online
- [ ] Nút toggle hoạt động (nếu có script)
- [ ] GitHub Pages truy cập được
- [ ] Đã nộp đủ 2 link

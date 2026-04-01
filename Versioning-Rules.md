<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Versioning Rules (Semantic Versioning)</h1>
<p>Dự án tuân theo sơ đồ versioning <strong>Major.Minor.Patch (X.Y.Z)</strong>.</p>
<hr>
<h2>📌 Quy tắc tăng version</h2>
<h3>🔹 Patch (Z) — Tăng khi:</h3>
<ul>
<li>Áp dụng hotfix</li>
<li>Sửa bug</li>
</ul>
<h3>🔹 Minor (Y) — Tăng khi:</h3>
<ul>
<li>Thêm tính năng mới</li>
<li>Thêm thay đổi hoặc cải tiến gameplay</li>
<li>Thêm hệ thống mới mà không ảnh hưởng đến chức năng hiện có</li>
</ul>
<blockquote>
<p>⚠️ Khi Minor tăng, <strong>Patch reset về 0</strong>.</p>
</blockquote>
<h3>🔹 Major (X) — Tăng khi:</h3>
<ul>
<li>Có thay đổi lớn</li>
<li>Thực hiện refactor lớn</li>
<li>Thay đổi ảnh hưởng đến hệ thống, dữ liệu, hoặc tích hợp hiện có</li>
</ul>
<blockquote>
<p>⚠️ Khi Major tăng, <strong>cả Minor và Patch đều reset về 0</strong>.</p>
</blockquote>
<hr>
<h2>📖 Ví dụ</h2>
<h3>Patch — Sửa bug / Hotfix</h3>

Trước | Sau | Lý do
-- | -- | --
1.2.3 | 1.2.4 | Fix crash khi bắt đầu level
1.2.4 | 1.2.5 | Fix lỗi UI
1.2.5 | 1.2.6 | Cải thiện hiệu năng nhỏ

</body></html><!--EndFragment-->
</body>
</html>
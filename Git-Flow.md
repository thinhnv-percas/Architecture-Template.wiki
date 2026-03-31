<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Git Branching Strategy</h1>
<h2>Branch Structure</h2>
<pre><code>main
├── develop
│   ├── feature/*
│   └── release/*
└── hotfix/*
</code></pre>
<hr>
<h2>🔵 Main</h2>
<p><strong>Mục đích:</strong> Chứa code sẵn sàng cho production.</p>
<p><strong>Quy tắc:</strong></p>
<ul>
<li>❌ Không được commit trực tiếp.</li>
<li>✅ Chỉ được merge qua <strong>Pull Request</strong>.</li>
<li>✅ Chỉ <code>release/*</code> và <code>hotfix/*</code> mới được merge vào <code>main</code>.</li>
<li>✅ Mỗi lần merge vào <code>main</code> phải được <strong>tag version</strong>.</li>
</ul>
<p><strong>Ví dụ tags:</strong></p>
<pre><code>v1.0.0
v1.1.0
v1.1.1
</code></pre>
<hr>
<h2>🟡 Develop</h2>
<p><strong>Mục đích:</strong> Branch tích hợp chính cho toàn bộ quá trình phát triển.</p>
<p><strong>Quy tắc:</strong></p>
<ul>
<li>✅ Tất cả feature branches phải được tạo từ <code>develop</code>.</li>
<li>✅ Tất cả features hoàn thành phải được merge trở lại vào <code>develop</code>.</li>
<li>✅ <code>develop</code> phải luôn ở trạng thái <strong>có thể build được</strong>.</li>
</ul>
<hr>
<h2>🟢 Feature Branches</h2>
<p><strong>Đặt tên:</strong></p>
<pre><code>feature/&lt;feature-name&gt;
</code></pre>
<p><strong>Ví dụ:</strong></p>
<pre><code>feature/new-shop-ui
feature/daily-reward
feature/economy-balance
</code></pre>
<p><strong>Quy tắc:</strong></p>
<ul>
<li>✅ Phải được tạo từ <code>develop</code>.</li>
<li>✅ Phải được merge trở lại <code>develop</code> qua <strong>Pull Request</strong>.</li>
</ul>
<p><strong>Flow:</strong></p>
<pre><code>develop
  ↓
feature/&lt;feature&gt;
  ↓
Pull Request
  ↓
develop
</code></pre>
<hr>
<h2>🟠 Release Branches</h2>
<p><strong>Mục đích:</strong> Chuẩn bị cho một bản release production.</p>
<p><strong>Đặt tên:</strong></p>
<pre><code>release/&lt;version&gt;
</code></pre>
<p><strong>Ví dụ:</strong></p>
<pre><code>release/1.2.0
release/1.3.0
</code></pre>
<p><strong>Quy tắc:</strong></p>
<ul>
<li>✅ Tạo từ <code>develop</code> khi tất cả features đã hoàn thành.</li>
<li>✅ Chỉ được phép thực hiện công việc stabilization:
<ul>
<li>Bug fixes</li>
<li>Balancing</li>
<li>Điều chỉnh cấu hình</li>
<li>Cập nhật version</li>
</ul>
</li>
<li>❌ Không thêm tính năng mới.</li>
</ul>
<p><strong>Release Process:</strong></p>
<pre><code>1. Tạo release branch từ develop
   → release/1.3.0

2. QA kiểm thử trên release branch

3. Khi sẵn sàng:
   → merge release/1.3.0 vào main
   → merge release/1.3.0 vào develop

4. Tag release
   → v1.3.0
</code></pre>
<hr>
<h2>🔴 Hotfix Branches</h2>
<p><strong>Mục đích:</strong> Sửa các lỗi nghiêm trọng trên production.</p>
<p><strong>Đặt tên:</strong></p>
<pre><code>hotfix/&lt;issue&gt;
</code></pre>
<p><strong>Ví dụ:</strong></p>
<pre><code>hotfix/crash-on-start
hotfix/ios-purchase-fix
</code></pre>
<p><strong>Quy tắc:</strong></p>
<ul>
<li>✅ Phải được tạo từ <code>main</code>.</li>
<li>✅ Chỉ dùng cho các lỗi nghiêm trọng trên production.</li>
<li>✅ Sau khi fix và test xong, phải được merge vào cả:
<ul>
<li><code>main</code></li>
<li><code>develop</code></li>
</ul>
</li>
</ul>
<hr>
<h2>📊 Flow Tổng Quan</h2>
<h3>Release Flow</h3>
<pre><code>feature/* → develop → release/x.y.z → main
                                    ↘
                                    develop
</code></pre>
<h3>Hotfix Flow</h3>
<pre><code>main → hotfix/* → main
               ↘
               develop
</code></pre>
<hr>
<h2>📋 Quy Tắc Chung</h2>

Quy tắc | Chi tiết
-- | --
🔒 Pull Request | Tất cả các merge đều phải qua Pull Request
👀 Code Review | Ít nhất 1 lượt review trước khi merge
🚫 No Direct Commits | Không được commit trực tiếp vào main hoặc develop
🏷️ Version Tag | Mọi bản release production phải có version tag

</body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Voodoo Optimisation Manual</h1>
<blockquote>
<p>Boost the global launch of your game!<br>
<em>© Voodoo 2021 - All Rights Reserved</em><br>
<em>Tác giả: Antony Oms, Thibaud Friedrich — Game Ops Team</em></p>
</blockquote>
<p>Tài liệu này dành cho các studio bên ngoài hợp tác với Voodoo. Các hướng dẫn không bắt buộc nhưng được khuyến nghị cao để cải thiện tốc độ phát triển, hiệu năng game và KPIs khi scaling.</p>
<hr>
<h2>1. Optimise Quality Settings</h2>
<ul>
<li>Hầu hết các game <strong>không cần cài đặt chất lượng cao</strong>.</li>
<li>Có thể <strong>tắt Shadows</strong> và thay bằng hình tròn giả phía dưới nhân vật cho các dự án nặng.</li>
</ul>
<p><strong>Cài đặt Voodoo khuyên dùng:</strong></p>

Mục | Giá trị
-- | --
Pixel Light Count | 1
Texture Quality | Full Res
Anisotropic Textures | Disabled
Anti Aliasing | Disabled
Soft Particles | Off
Realtime Reflection Probes | Off
Shadowmask Mode | Distance Shadowmask
Shadows | Hard Shadows Only
Shadow Resolution | Medium Resolution
Shadow Cascades | No Cascades
Skin Weights | 2 Bones
VSync Count | Don't Sync


<hr>
<h2>3. Keep your Update() Light</h2>
<ul>
<li>Dùng <strong>caching</strong> — các getter của Unity Component chỉ nên gọi 1 lần để lấy Reference.</li>
<li>Chỉ chạy code <strong>khi cần thiết</strong>, không gọi hàm mỗi frame nếu không cần.</li>
</ul>
<p><strong>❌ Sai — gọi <code>DisplayScore</code> mỗi frame:</strong></p>
<pre><code class="language-csharp">void Update() {
    DisplayScore(score);
}
</code></pre>
<p><strong>✅ Đúng — chỉ gọi khi score thay đổi:</strong></p>
<pre><code class="language-csharp">public void IncrementScore(int incrementBy) {
    score += incrementBy;
    DisplayScore(score);
}
</code></pre>
<hr>
<h2>4. Get the Power of 2! (Po2 Textures)</h2>
<ul>
<li>Luôn dùng <strong>texture có kích thước là lũy thừa của 2</strong>, kể cả UI (nếu không, compression sẽ bị vô hiệu hóa).</li>
<li>Ví dụ: <code>128x128</code>, <code>256x256</code>, <code>512x512</code>, <code>1024x1024</code>.</li>
<li>Điều chỉnh độ phân giải theo <strong>diện tích chiếm trên màn hình</strong>: ảnh full-screen dùng 1024px, ảnh chiếm 25% màn hình chỉ cần 256px.</li>
<li>Ảnh không phải Po2 thường <strong>nặng gấp 4 lần</strong> trong bộ nhớ điện thoại.</li>
</ul>
<hr>
<h2>5. Android's Shy Haptics</h2>
<ul>
<li>Nhiều thiết bị Android phản ứng quá mức với haptic, gây <strong>nóng máy hoặc lag</strong>.</li>
<li>Chỉ dùng <strong>Light Haptic</strong> trên Android.</li>
<li><strong>Không dùng Continuous Haptic</strong> trên Android.</li>
<li>Đặt <strong>timer tối thiểu 0.5 giây</strong> giữa hai lần gọi haptic.</li>
</ul>
<hr>
<h2>6. 9-Slice Your Sprites</h2>
<ul>
<li>9-Slice rất quan trọng cho UI: ngăn các góc của sprite Po2 bị biến dạng khi tạo button hoặc popup.</li>
<li>Ví dụ: có thể 9-slice ảnh tròn để tạo hình chữ nhật.</li>
<li>Tải miễn phí trên <strong>Unity Package Manager</strong>.</li>
</ul>
<hr>
<h2>7. Use the Profiler</h2>
<ul>
<li>Truy cập: <strong>Window → Analysis → Profiler</strong>.</li>
<li>Dùng <strong>CPU Usage</strong> để tìm vấn đề hiệu năng.</li>
<li>Giúp phát hiện: code không hiệu quả, vấn đề Render/Physics, đồ họa nặng.</li>
<li>Dùng <strong>Deep Profile</strong> để điều tra chậm hơn nhưng chính xác hơn.</li>
</ul>
<hr>
<h2>8. Profile on Device</h2>
<ul>
<li>Hiệu năng trên Editor và thiết bị thật <strong>rất khác nhau</strong>, đặc biệt với Physics và Render.</li>
<li>Bật <strong>Development Build</strong> &amp; <strong>Autoconnect Profiler</strong> khi build để profile trên thiết bị.</li>
<li>Chọn thiết bị đang chạy trong Profiler để theo dõi.</li>
</ul>
<hr>
<h2>9. Optimise Your Meshes</h2>
<ul>
<li>Cẩn thận với external packages — <strong>polycount có thể tăng rất nhanh</strong>. Mỗi quad = gấp đôi số triangle.</li>
<li>Chọn mesh trong Inspector để xem số triangle ở phía dưới.</li>
<li>Tất cả mesh <strong>không thể di chuyển</strong> phải được đặt thành <strong>"Static"</strong> để tối ưu scene.</li>
</ul>
<hr>
<h2>10. The Compression Tool (Mesh Combine)</h2>
<ul>
<li>Game có nhiều <strong>draw calls</strong> sẽ gặp vấn đề hiệu năng trên Android → Dùng <strong>Merge Meshes</strong> để giảm draw calls.</li>
<li>Có thể "Release" mesh đã gộp nếu cần sửa → nên giữ bản scene gốc.</li>
<li><strong>Tránh chỉ có 1 mesh lớn duy nhất</strong> để Unity vẫn có thể ẩn object phía sau camera.</li>
</ul>
<hr>
<h2>11. Memory Profiling</h2>
<ul>
<li>Dùng phần <strong>Memory</strong> trong Profiler để tìm asset làm dự án nặng và load chậm.</li>
<li>Click vào asset trong danh sách để chọn nó trong hierarchy.</li>
<li>Dùng <strong>Memory Profiler package</strong> (preview) để điều tra sâu hơn.</li>
</ul>
<hr>
<h2>12. Optimise Rendering</h2>
<ul>
<li>Dùng <strong>Frame Debugger</strong> để theo dõi Rendering Process: <strong>Window → Analysis → Frame Debugger</strong>.</li>
<li>Thiết bị mobile bắt đầu gặp vấn đề khi vượt quá <strong>150 render passes</strong>.</li>
<li><strong>Tránh</strong> dùng Camera post processes nặng.</li>
</ul>
<hr>
<h2>13. Optimise Physics</h2>
<ul>
<li><strong>Tránh Mesh Collider</strong> khi Primitive Collider là đủ.</li>
<li><strong>Xóa Collider và Rigidbody</strong> trên các element trang trí không có tương tác.</li>
<li>Dùng <strong>Layers</strong> để phân nhóm các element theo tương tác.</li>
<li>Nếu game không cần độ chính xác vật lý cao → tăng <strong>Fixed Timestep</strong> và <strong>Maximum Allowed Timestep</strong> để tránh nhiều physics pass trong 1 frame.</li>
</ul>
<hr>
<h2>14. Physics Settings</h2>
<ul>
<li><strong>Tránh thay đổi Gravity</strong> — nếu cần đổi, thường là do game bị sai tỉ lệ kích thước.</li>
<li>Giữ collider với <strong>tỉ lệ 1/1</strong> càng nhiều càng tốt.</li>
<li><strong>Điền đầy đủ Collision Matrix</strong> để tránh tính toán thừa giữa các layer không tương tác.</li>
</ul>
<hr>
<h2>15. A Few Good Practices</h2>
<ul>
<li>Dùng <strong>Object Pooling</strong> thay vì Instantiate/Destroy liên tục trong gameplay.</li>
<li>Bật <strong>Dynamic Batching</strong> trong Player Settings và <strong>GPU Instancing</strong> cho shader dùng lặp lại nhiều.</li>
<li>Dồn <strong>các tính toán nặng vào thời điểm loading</strong> để gameplay mượt hơn.</li>
<li><strong>Thích ứng với thiết bị</strong>: nếu FPS dưới 25 liên tục, chuyển sang trạng thái nhẹ hơn (tắt shadow, particle nặng, ẩn background...).</li>
<li>Theo dõi <strong>memory leaks</strong> gây Garbage Collection.</li>
<li>Xóa code chết, asset cũ, plugin không dùng khỏi project.</li>
</ul>
<hr>
<h2>16. More Good Practices</h2>
<ul>
<li><strong>Tránh <code>foreach</code></strong> — dùng <code>for</code> và <code>while</code> nhanh hơn và ít garbage hơn.</li>
<li>Dùng <strong><code>SqrMagnitude</code></strong> thay vì <code>Magnitude</code> khi so sánh khoảng cách Vector.</li>
<li><strong>Tránh nhiều <code>Update()</code></strong> — gom vào 1 element duy nhất quản lý và gọi hàm public cho các object khác.</li>
<li>Xóa phần tử khỏi list lớn bằng <strong><code>list.RemoveAt(index)</code></strong> thay vì <code>list.Remove(element)</code>.</li>
<li>Dùng <strong><code>Component.CompareTag</code></strong> thay vì <code>Component.tag == "tag string"</code>.</li>
<li><strong>Bỏ tick RaycastTarget</strong> trên các UI element không dùng cho input.</li>
</ul>
<hr>
<h2>17. Download Optimised Models</h2>
<ul>
<li>Ưu tiên các platform cho phép <strong>kiểm tra model trước khi tải</strong> để kiểm soát polycount.</li>
<li>Nền tảng nổi tiếng: <strong><a href="https://sketchfab.com/">Sketchfab</a></strong> — xem model từ mọi góc, kiểm tra wireframe trước khi tải về.</li>
</ul>
<hr>
<h2>📞 Questions?</h2>
<p>Liên hệ PM của bạn để được kết nối với <strong>Game Ops team</strong> nếu cần thêm thông tin.</p></body></html><!--EndFragment-->
</body>
</html># Voodoo Optimisation Manual
> Boost the global launch of your game!  
> *© Voodoo 2021 - All Rights Reserved*  
> *Tác giả: Antony Oms, Thibaud Friedrich — Game Ops Team*

Tài liệu này dành cho các studio bên ngoài hợp tác với Voodoo. Các hướng dẫn không bắt buộc nhưng được khuyến nghị cao để cải thiện tốc độ phát triển, hiệu năng game và KPIs khi scaling.

---

## 1. Optimise Quality Settings

- Hầu hết các game **không cần cài đặt chất lượng cao**.
- Có thể **tắt Shadows** và thay bằng hình tròn giả phía dưới nhân vật cho các dự án nặng.

**Cài đặt Voodoo khuyên dùng:**

| Mục | Giá trị |
|-----|---------|
| Pixel Light Count | 1 |
| Texture Quality | Full Res |
| Anisotropic Textures | Disabled |
| Anti Aliasing | Disabled |
| Soft Particles | Off |
| Realtime Reflection Probes | Off |
| Shadowmask Mode | Distance Shadowmask |
| Shadows | Hard Shadows Only |
| Shadow Resolution | Medium Resolution |
| Shadow Cascades | No Cascades |
| Skin Weights | 2 Bones |
| VSync Count | Don't Sync |

---

## 2. Use the LOD (Level of Detail)

- LOD là script đơn giản giúp **đơn giản hóa mesh** tùy theo khoảng cách camera → tiết kiệm hiệu năng đáng kể.
- Có **script miễn phí** trong Unity Package Manager (thủ công), hoặc mua bản tự động trên Asset Store.

**LOD Levels tham khảo:**

| Level | Polycount |
|-------|-----------|
| LOD 0 | 100% |
| LOD 1 | 60% |
| LOD 2 | 30% |
| Culled | 10% |

---

## 3. Keep your Update() Light

- Dùng **caching** — các getter của Unity Component chỉ nên gọi 1 lần để lấy Reference.
- Chỉ chạy code **khi cần thiết**, không gọi hàm mỗi frame nếu không cần.

**❌ Sai — gọi `DisplayScore` mỗi frame:**
```csharp
void Update() {
    DisplayScore(score);
}
```

**✅ Đúng — chỉ gọi khi score thay đổi:**
```csharp
public void IncrementScore(int incrementBy) {
    score += incrementBy;
    DisplayScore(score);
}
```

---

## 4. Get the Power of 2! (Po2 Textures)

- Luôn dùng **texture có kích thước là lũy thừa của 2**, kể cả UI (nếu không, compression sẽ bị vô hiệu hóa).
- Ví dụ: `128x128`, `256x256`, `512x512`, `1024x1024`.
- Điều chỉnh độ phân giải theo **diện tích chiếm trên màn hình**: ảnh full-screen dùng 1024px, ảnh chiếm 25% màn hình chỉ cần 256px.
- Ảnh không phải Po2 thường **nặng gấp 4 lần** trong bộ nhớ điện thoại.

---

## 5. Android's Shy Haptics

- Nhiều thiết bị Android phản ứng quá mức với haptic, gây **nóng máy hoặc lag**.
- Chỉ dùng **Light Haptic** trên Android.
- **Không dùng Continuous Haptic** trên Android.
- Đặt **timer tối thiểu 0.5 giây** giữa hai lần gọi haptic.

---

## 6. 9-Slice Your Sprites

- 9-Slice rất quan trọng cho UI: ngăn các góc của sprite Po2 bị biến dạng khi tạo button hoặc popup.
- Ví dụ: có thể 9-slice ảnh tròn để tạo hình chữ nhật.
- Tải miễn phí trên **Unity Package Manager**.

---

## 7. Use the Profiler

- Truy cập: **Window → Analysis → Profiler**.
- Dùng **CPU Usage** để tìm vấn đề hiệu năng.
- Giúp phát hiện: code không hiệu quả, vấn đề Render/Physics, đồ họa nặng.
- Dùng **Deep Profile** để điều tra chậm hơn nhưng chính xác hơn.

---

## 8. Profile on Device

- Hiệu năng trên Editor và thiết bị thật **rất khác nhau**, đặc biệt với Physics và Render.
- Bật **Development Build** & **Autoconnect Profiler** khi build để profile trên thiết bị.
- Chọn thiết bị đang chạy trong Profiler để theo dõi.

---

## 9. Optimise Your Meshes

- Cẩn thận với external packages — **polycount có thể tăng rất nhanh**. Mỗi quad = gấp đôi số triangle.
- Chọn mesh trong Inspector để xem số triangle ở phía dưới.
- Tất cả mesh **không thể di chuyển** phải được đặt thành **"Static"** để tối ưu scene.

---

## 10. The Compression Tool (Mesh Combine)

- Game có nhiều **draw calls** sẽ gặp vấn đề hiệu năng trên Android → Dùng **Merge Meshes** để giảm draw calls.
- Có thể "Release" mesh đã gộp nếu cần sửa → nên giữ bản scene gốc.
- **Tránh chỉ có 1 mesh lớn duy nhất** để Unity vẫn có thể ẩn object phía sau camera.

---

## 11. Memory Profiling

- Dùng phần **Memory** trong Profiler để tìm asset làm dự án nặng và load chậm.
- Click vào asset trong danh sách để chọn nó trong hierarchy.
- Dùng **Memory Profiler package** (preview) để điều tra sâu hơn.

---

## 12. Optimise Rendering

- Dùng **Frame Debugger** để theo dõi Rendering Process: **Window → Analysis → Frame Debugger**.
- Thiết bị mobile bắt đầu gặp vấn đề khi vượt quá **150 render passes**.
- **Tránh** dùng Camera post processes nặng.

---

## 13. Optimise Physics

- **Tránh Mesh Collider** khi Primitive Collider là đủ.
- **Xóa Collider và Rigidbody** trên các element trang trí không có tương tác.
- Dùng **Layers** để phân nhóm các element theo tương tác.
- Nếu game không cần độ chính xác vật lý cao → tăng **Fixed Timestep** và **Maximum Allowed Timestep** để tránh nhiều physics pass trong 1 frame.

---

## 14. Physics Settings

- **Tránh thay đổi Gravity** — nếu cần đổi, thường là do game bị sai tỉ lệ kích thước.
- Giữ collider với **tỉ lệ 1/1** càng nhiều càng tốt.
- **Điền đầy đủ Collision Matrix** để tránh tính toán thừa giữa các layer không tương tác.

---

## 15. A Few Good Practices

- Dùng **Object Pooling** thay vì Instantiate/Destroy liên tục trong gameplay.
- Bật **Dynamic Batching** trong Player Settings và **GPU Instancing** cho shader dùng lặp lại nhiều.
- Dồn **các tính toán nặng vào thời điểm loading** để gameplay mượt hơn.
- **Thích ứng với thiết bị**: nếu FPS dưới 25 liên tục, chuyển sang trạng thái nhẹ hơn (tắt shadow, particle nặng, ẩn background...).
- Theo dõi **memory leaks** gây Garbage Collection.
- Xóa code chết, asset cũ, plugin không dùng khỏi project.

---

## 16. More Good Practices

- **Tránh `foreach`** — dùng `for` và `while` nhanh hơn và ít garbage hơn.
- Dùng **`SqrMagnitude`** thay vì `Magnitude` khi so sánh khoảng cách Vector.
- **Tránh nhiều `Update()`** — gom vào 1 element duy nhất quản lý và gọi hàm public cho các object khác.
- Xóa phần tử khỏi list lớn bằng **`list.RemoveAt(index)`** thay vì `list.Remove(element)`.
- Dùng **`Component.CompareTag`** thay vì `Component.tag == "tag string"`.
- **Bỏ tick RaycastTarget** trên các UI element không dùng cho input.

---

## 17. Download Optimised Models

- Ưu tiên các platform cho phép **kiểm tra model trước khi tải** để kiểm soát polycount.
- Nền tảng nổi tiếng: **[[Sketchfab](https://sketchfab.com/)](https://sketchfab.com)** — xem model từ mọi góc, kiểm tra wireframe trước khi tải về.

---

## 📞 Questions?

Liên hệ PM của bạn để được kết nối với **Game Ops team** nếu cần thêm thông tin.
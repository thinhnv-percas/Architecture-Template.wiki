# Voodoo Optimisation Manual
> Boost the global launch of your game!  
> *© Voodoo 2021 - All Rights Reserved*  
> *Tác giả: Antony Oms, Thibaud Friedrich — Game Ops Team*
 
Tài liệu này dành cho các studio bên ngoài hợp tác với Voodoo. Các hướng dẫn không bắt buộc nhưng được khuyến nghị cao để cải thiện tốc độ phát triển, hiệu năng game và KPIs khi scaling.
 
---
 
## 1. Optimise Quality Settings
 
- Hầu hết các game **không cần cài đặt chất lượng cao**.
- Có thể **tắt Shadows** và thay bằng hình tròn giả phía dưới nhân vật cho các dự án nặng.
 
**Cài đặt Voodoo khuyên dùng:**
 <table>
  <tr>
    <td valign="top">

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
 
  </td>
  <td valign="top">
    <img src="https://github.com/user-attachments/assets/6f6773bb-fbf8-48a6-8af6-881401886586" width="450"/>
  </td>
  </tr>
</table>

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
- Nền tảng nổi tiếng: **[Sketchfab](https://sketchfab.com)** — xem model từ mọi góc, kiểm tra wireframe trước khi tải về.
 
---
 
## 📞 Questions?
 
Liên hệ PM của bạn để được kết nối với **Game Ops team** nếu cần thêm thông tin.
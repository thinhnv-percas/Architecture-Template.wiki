# Unity C# Job System — Tổng hợp kiến thức thực chiến

> Nguồn: [Unity Discussions – FM-Productions (2018)](https://discussions.unity.com/t/i-tried-unitys-job-system-the-last-2-days-here-is-what-i-found-out-695240/695240)  
> Tác giả thử nghiệm Job System trong 2 ngày để xử lý va chạm hitbox giữa các nhân vật trong game fighting. Với 16 nhân vật trên màn hình, hàm collision resolution được gọi tới **92 lần/frame**.

---

## 1. Tổng quan về Job System

- Có thể sử dụng từ **Unity 2018.1 beta**.
- Cho phép chạy code **an toàn trên nhiều thread** (worker threads).
- Jobs sử dụng worker threads hiệu quả — nếu schedule đúng cách, tất cả worker threads đều được tận dụng.
- Có **overhead nhỏ** khi schedule job trên các thread khác nhau — ít nhưng cần lưu ý.

---

## 2. Jobs là Struct — Những điều cần biết

Jobs được định nghĩa dưới dạng **struct**, không phải class. Điều này ảnh hưởng đến cách truyền và truy cập dữ liệu:

- Struct luôn **truyền theo giá trị (by value)**, không phải by reference.
- Truy cập `list[index].someProperty` → trả về **bản sao** của struct, không phải chính nó.
- Với **array** (không phải list): có thể gán trực tiếp `array[index].someProperty = 6` ✅
- Với **list**: KHÔNG thể gán trực tiếp như trên ❌

```csharp
// ❌ Với List — trả về bản copy
list[index].someProperty; // không thay đổi giá trị gốc

// ✅ Với Array — hợp lệ
array[index].someProperty = 6;
```

- Nếu cần truy cập nhiều thuộc tính của một struct trong list, **lưu vào biến tạm** trước:

```csharp
var s = list[index];
var a = s.someProperty;
var b = s.someOtherProperty;
```

- Dùng từ khóa `ref` khi truyền struct vào hàm để tránh .NET tạo bản copy:

```csharp
void Method(ref MyStruct param) { }
```

---

## 3. Data-Oriented Design (DOD) với Job System

Để tận dụng tối đa Job System, nên thiết kế dữ liệu theo hướng **Data-Oriented Design**:

- Thay vì một mảng struct chứa nhiều trường, hãy dùng **nhiều mảng riêng biệt** cho từng trường.
- Cách này giúp CPU truy cập bộ nhớ liên tục → **tránh cache miss** → hiệu năng cao hơn.

```csharp
// ✅ DOD-friendly: tách thành các NativeArray riêng
NativeArray<Quaternion> rotations;
NativeArray<Vector3>    localPositions;
NativeArray<Vector3>    parentPositions;
NativeArray<Vector3>    results;

// Thay vì một mảng Transform chứa tất cả
```

> Truy cập biến từ RAM tốn kém hơn rất nhiều so với từ CPU cache (tính theo chu kỳ CPU).

---

## 4. NativeArray — Những điều cần biết

### Kiểu dữ liệu được hỗ trợ

- Chỉ hỗ trợ **blittable types** (kiểu dữ liệu có cùng biểu diễn trong unmanaged code).
- `bool` **KHÔNG** được hỗ trợ → thay bằng `int` (0 = false, khác 0 = true).
- Hỗ trợ **nested struct** miễn là tất cả trường đều là blittable.

```csharp
public struct DataContainer {
    public Vector3 position;
    public float   radius;
    public int     instanceId;
}
```

### Quản lý bộ nhớ

- NativeArray phải được **giải phóng thủ công** bằng `Dispose()`.
- Nếu dùng `Allocator.Temp` / `TempJob`: gọi `Dispose()` cuối frame.
- Nếu dùng `Allocator.Persistent`: gọi `Dispose()` khi kết thúc vòng đời (chuyển scene, thoát app...).
- Dùng **try/catch** để đảm bảo `Dispose()` luôn được gọi dù có exception:

```csharp
try {
    // Sử dụng NativeArray
} catch (Exception e) {
    if (nativeArray.IsCreated) nativeArray.Dispose();
    throw;
}
```

### Copy dữ liệu

- Dùng `CopyTo()` / `CopyFrom()` để chuyển dữ liệu giữa managed array và NativeArray.
- **Cẩn thận**: copy lượng dữ liệu lớn rất tốn kém và có thể **triệt tiêu hiệu năng** từ multithreading.

---

## 5. Giao diện IJob và IJobParallelFor

### IJob

- Job chạy trên **một thread**.
- Các IJob được schedule cùng lúc sẽ chạy **song song với nhau**.

### IJobParallelFor

- Dùng khi cần **lặp qua mảng lớn** — mỗi lần gọi `Execute(index)` xử lý một phần tử.
- Mỗi `Execute(index)` có thể chạy trên **thread khác nhau** → không dùng biến toàn cục bên trong.

```csharp
public void Execute(int index) {
    position[index] = rotations[index] * localPosition[index];
    // ❌ KHÔNG truy cập shared array từ nhiều index cùng lúc
}
```

---

## 6. Job Dependencies

- Có thể tạo **chuỗi phụ thuộc** giữa các job: job B chỉ chạy sau khi job A hoàn thành.
- Truyền `JobHandle` của job trước vào `Schedule()` của job sau.
- Chỉ cần gọi `JobHandle.Complete()` trên job **cuối cùng** trong chuỗi — Unity tự giải quyết toàn bộ chuỗi.

```csharp
JobHandle handleA = jobA.Schedule();
JobHandle handleB = jobB.Schedule(handleA); // B phụ thuộc A
handleB.Complete(); // Tự động hoàn thành cả A và B
```

---

## 7. Thread Safety

- Biến dùng trong job và biến dùng trên main thread phải **tách biệt hoàn toàn**.
- Đọc/ghi cùng biến từ nhiều thread đồng thời → **lỗi hoặc hành vi không xác định**.

---

## 8. Chiến lược sử dụng Job System hiệu quả

```
[Đầu frame] Schedule jobs
      ↓
[Main thread] Làm việc khác (logic game, render prep...)
      ↓
[Cuối frame] Complete() + áp dụng kết quả
```

- Schedule jobs **sớm nhất có thể** trong frame.
- **Không** complete ngay sau khi schedule (tránh main thread bị block chờ).
- Để main thread làm việc khác trong khi jobs chạy song song.

---

## 9. Benchmark thực tế

Tác giả test 82 lần collision check/frame với 3 môi trường:

| Môi trường | Single Thread | Multi Thread (Jobs) |
|---|---|---|
| **Editor** | ~14,500 ticks | ~26,700 ticks ❌ chậm hơn |
| **Mono Standalone** | ~3,200 ticks | ~3,500 ticks ≈ tương đương |
| **IL2CPP Standalone** | ~3,078 ticks | ~3,386 ticks ≈ tương đương |

**Nhận xét:**
- Build standalone nhanh hơn editor **hơn 400%** do editor có nhiều safety check.
- **Không benchmark trong Editor** — kết quả không đại diện.
- Với use case này, Job System không cho lợi thế rõ ràng do chi phí copy dữ liệu lớn (>1ms/frame).

---

## 10. Những sai lầm phổ biến cần tránh

| Sai lầm | Hậu quả |
|---|---|
| Copy quá nhiều dữ liệu trước mỗi job | Triệt tiêu hiệu năng multithreading |
| Complete() ngay sau Schedule() | Main thread bị block, mất lợi thế |
| Dùng shared variable trong IJobParallelFor | Race condition, kết quả sai |
| Không Dispose() NativeArray | Memory leak |
| Benchmark trong Editor | Kết quả bị lệch do safety overhead |
| Thiếu DOD trong thiết kế dữ liệu | Cache miss, hiệu năng kém |

---

## 11. Kết luận và khuyến nghị

- **Luôn dùng Profiler** để xác nhận có cải thiện hiệu năng hay không.
- **Thiết kế dữ liệu** theo DOD từ đầu để tận dụng tối đa Job System.
- Job System phát huy tối đa khi kết hợp với **ECS** (Entity Component System) và **Burst Compiler**.
- Nếu lượng tính toán nhỏ nhưng dữ liệu copy nhiều → **chạy single thread** thường hiệu quả hơn.
- Càng nhiều iterations, Job System **scale càng tốt**.

> 💬 **Joachim Ante (Unity CTO)** bình luận trong thread: "Mục tiêu là scale tuyến tính với số core. Đây là lý do chúng tôi xây dựng ECS. Hiệu năng thực sự đến từ sự kết hợp của **C# Jobs + Burst Compiler + ECS**."

---

## Tài nguyên tham khảo

- [IJob API Reference](https://docs.unity3d.com/2018.1/Documentation/ScriptReference/Unity.Jobs.IJob.html)
- [IJobParallelFor API Reference](https://docs.unity3d.com/2018.1/Documentation/ScriptReference/Unity.Jobs.IJobParallelFor.html)
- [Blittable and Non-Blittable Types (.NET)](https://docs.microsoft.com/en-us/dotnet/framework/interop/blittable-and-non-blittable-types)
- [CppCon 2014: Mike Acton "Data-Oriented Design" (YouTube)](https://www.youtube.com/watch?v=16ZF9XqkfRY)
- [Unity Optimizing with C# Job System (Tech Demo)](https://www.youtube.com/watch?v=gibqhg0wMA0)
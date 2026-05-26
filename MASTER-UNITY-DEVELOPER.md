# BẢN ĐỒ LỘ TRÌNH TOÀN DIỆN: TRỞ THÀNH MASTER UNITY DEVELOPER

Tài liệu này hệ thống hóa toàn bộ kiến thức, kỹ năng và tư duy cốt lõi từ cơ bản, nâng cao cho đến cấp độ Chuyên gia (Master) trong hệ sinh thái Unity và kỹ nghệ lập trình Game. Toàn bộ nội dung được thiết kế mạch lạc, chuyên sâu và không trùng lặp.

---

## CHƯƠNG 1: NỀN TẢNG NGÔN NGỮ C# CHUYÊN SÂU (ADVANCED C#)

Để làm chủ Unity, bạn không chỉ học cú pháp C# mà phải hiểu cách ngôn ngữ này vận hành dưới bộ nhớ và cách tối ưu hóa nó cho môi trường runtime thời gian thực.

### 1. Quản lý Bộ nhớ & Cơ chế Garbage Collection (GC)
* **Stack vs Heap:** * *Stack:* Lưu trữ các kiểu dữ liệu tham trị (Value types - `struct`, `int`, `float`, `bool`) và các con trỏ tham chiếu. Tự động giải phóng khi thoát khỏi scope. tốc độ truy cập cực nhanh.
    * *Heap:* Lưu trữ các kiểu dữ liệu tham chiếu (Reference types - `class`, `string`, `array`). Được quản lý bởi Garbage Collector.
* **Cơ chế hoạt động của GC (Garbage Collector) trong Unity:**
    * Unity sử dụng Boehm-Demers-Weiser GC (hoặc trạng thái tiệm tiến Incremental GC). GC sẽ quét qua Heap để tìm các đối tượng không còn root reference nào và giải phóng chúng.
    * *Trạng thái Incremental GC:* Chia nhỏ quá trình quét thành nhiều frame để tránh hiện tượng sụt giảm FPS (CPU spikes).
* **Kỹ thuật Lập trình Zero-GC (Không tạo rác ở Runtime):**
    * Tránh sử dụng toán tử `new` trong các hàm lặp lại nhiều lần (`Update`, `FixedUpdate`).
    * Thay vì dùng `string` nối chuỗi (`"Score: " + score`), hãy sử dụng `System.Text.StringBuilder` hoặc các giải pháp Zero-Allocation String chuyên dụng.
    * Sử dụng `struct` thay cho `class` đối với các gói dữ liệu nhỏ, ngắn hạn để đưa chúng vào Stack thay vì Heap.
    * Cẩn trọng với **Boxing và Unboxing**: Xảy ra khi chuyển đổi giữa Value Type và Reference Type (Ví dụ: truyền một `struct` vào hàm nhận tham số `object`).

### 2. Các Tính năng Nâng cao của C# (Advanced Features)
* **Generics & Constraints:** Thiết kế các Class/Hàm có khả năng tái sử dụng cao với nhiều kiểu dữ liệu khác nhau mà vẫn đảm bảo Type-safety và không bị Boxing/Unboxing. Sử dụng các từ khóa ràng buộc (`where T : class`, `where T : MonoBehaviour`, `where T : new()`).
* **Delegates, Events, Actions & Funcs:** Nền tảng của kiến trúc hướng sự kiện (Event-Driven Architecture). Hiểu rõ sự khác biệt giữa `delegate` nguyên bản, `System.Action` (không trả về giá trị), `System.Func` (có trả về giá trị) và từ khóa `event` (giúp bảo vệ delegate khỏi việc bị ghi đè hoặc gọi từ bên ngoài class định nghĩa).
* **LINQ & Bản chất Phía sau:** LINQ (`Where`, `Select`, `OrderBy`) giúp code ngắn gọn nhưng tạo ra một lượng lớn rác (GC Alloc) do tạo ra các đối tượng IEnumerator tạm thời. **Quy tắc Master:** Tuyệt đối không dùng LINQ trong các hàm chạy mỗi frame (Runtime loop); chỉ dùng trong quá trình Initialization (Khởi tạo) hoặc Editor Scripting.
* **Bất đồng bộ: Coroutines vs Async/Await (Tasks) vs UniTask:**
    * *Coroutines:* Phụ thuộc hoàn toàn vào Unity Lifecycle (chạy trên Main Thread), sử dụng cơ chế `IEnumerator` và `yield return`. Không thể trả về giá trị trực tiếp và khó xử lý lỗi (Try-Catch).
    * *Async/Await (System.Threading.Tasks):* Cơ chế đa luồng chuẩn của C#. Tuy nhiên, mặc định nó không đồng bộ tốt với vòng đời của Unity và tạo ra các Task allocation.
    * *UniTask:* Thư viện tối ưu hóa cấu trúc cấp thấp (struct-based) dành riêng cho Unity. Thay thế hoàn toàn Coroutine, hỗ trợ giải phóng bộ nhớ tự động theo `CancellationToken`, chạy mượt mà, không tạo rác.

---

## CHƯƠNG 2: KIẾN TRÚC CORE ENGINE & VÒNG ĐỜI UNITY

Hiểu sâu về cách Unity tương tác với phần cứng và thứ tự thực thi của các thành phần hệ thống.

### 1. Unity PlayerLoop & Thứ tự Thực thi (Order of Execution)
Mọi Master Developer phải nằm lòng thứ tự chạy nội bộ của `MonoBehaviour`:
1.  **Initialization:** `Awake` -> `OnEnable` -> `Start`.
2.  **Physics Loop:** `FixedUpdate` -> Nội bộ xử lý Physics -> `OnTrigger...` / `OnCollision...`. (Chạy theo chu kỳ thời gian cố định `fixedTimestep`, độc lập với FPS).
3.  **Input Events:** Xử lý các sự kiện đầu vào từ chuột, bàn phím, controller.
4.  **Game Logic Loop:** `Update` (Chạy mỗi frame, phụ thuộc vào tốc độ phần cứng) -> Yield lệnh Coroutine (`yield return null`, `yield return WaitForSeconds`).
5.  **Late Logic:** `LateUpdate` (Chạy sau tất cả các hàm Update, lý tưởng cho việc điều khiển Camera di chuyển theo nhân vật).
6.  **Rendering:** `OnPreCull` -> `OnBecomeVisible` -> `OnRenderObject` -> `OnPostRender`.
7.  **Decommissioning:** `OnDisable` -> `OnDestroy` -> `OnApplicationQuit`.

### 2. Hệ thống Vật lý (Physics Engine 2D/3D - PhysX & Box2D)
* **Rigidbodies & Colliders:** Nguyên tắc: Mọi vật thể có di chuyển và va chạm bắt buộc phải có `Rigidbody`. Nếu di chuyển một `Collider` mà không có `Rigidbody`, Unity sẽ buộc phải tính toán lại toàn bộ thế giới vật lý static, gây sụt giảm hiệu năng nghiêm trọng (Static Collider Overhead).
* **Interpolate vs Extrapolate:** * *Interpolate (Nội suy):* Dựa vào vị trí của frame trước để làm mượt chuyển động (Trễ 1 frame nhưng mượt).
    * *Extrapolate (Ngoại suy):* Dự đoán vị trí của frame tiếp theo dựa trên vận tốc hiện tại (Dễ bị giật nếu có va chạm đột ngột).
* **Tối ưu hóa Truy vấn Vật lý:** * Hạn chế sử dụng `Shatter/Mesh Collider` phức tạp, thay thế bằng tổ hợp các Primitive Colliders (`Box`, `Sphere`, `Capsule`).
    * Sử dụng Cài đặt `Layer Collision Matrix` trong Project Settings để tắt các va chạm không cần thiết giữa các Layer (Ví dụ: Item va chạm với Item).
    * Sử dụng các hàm Non-Alloc như `Physics.RaycastNonAlloc`, `Physics.OverlapSphereNonAlloc` để truyền mảng kết quả có sẵn, tránh việc cấp phát mảng mới gây rác hệ thống sau mỗi cú quét.

### 3. Hệ thống Giao diện (UI Systems)
* **UGUI (Unity UI):** Hệ thống UI truyền thống dựa trên GameObject và Canvas. Tối ưu hóa bằng cách chia nhỏ Canvas (Sub-Canvases) để tránh hiện tượng một phần tử UI thay đổi bắt buộc toàn bộ Canvas phải Render lại (Canvas Rebuild).
* **UI Toolkit:** Hệ thống UI hiện đại dựa trên chuẩn Web (HTML/CSS - UXML/USS). Hoạt động bằng cơ chế Retained-Mode, hiệu năng cao hơn rất nhiều so với UUGI, giữ giao diện tách biệt hoàn toàn khỏi Logic code. Đây là xu hướng bắt buộc cho các dự án lớn hiện nay.

---

## CHƯƠNG 3: KIẾN TRÚC PHẦN MỀM & ĐÁP ỨNG MÔ HÌNH THIẾT KẾ TRONG GAME

Kiến trúc tốt quyết định một dự án có thể scale lên hàng trăm nhân vật, tính năng hay không, hay sẽ biến thành một "đống mì Ý" (Spaghetti Code).

### 1. Áp dụng Nguyên lý SOLID trong Unity
* **Single Responsibility Principle (SRP):** Một Script chỉ làm một việc duy nhất. Tách riêng `PlayerInput`, `PlayerMovement`, `PlayerHealth`, `PlayerAudio` thay vì gộp chung vào một class `Player.cs` khổng lồ.
* **Open/Closed Principle (OCP):** Mở rộng tính năng bằng kế thừa hoặc interface, không sửa đổi code cũ. Ví dụ: Tạo ra một interface `IDamageable` có hàm `TakeDamage()`. Bất kể là Quái vật, Thùng gỗ hay Người chơi, chỉ cần implement interface này, hệ thống tấn công không cần biết đối tượng cụ thể là ai.
* **Liskov Substitution Principle (LSP):** Các lớp con phải thay thế được lớp cha mà không làm hỏng tính đúng đắn của chương trình.
* **Interface Segregation Principle (ISP):** Chia nhỏ các interface lớn thành nhiều interface nhỏ, chuyên biệt. Không bắt một class implement những hàm nó không bao giờ dùng.
* **Dependency Inversion Principle (DIP):** Các module cấp cao không nên phụ thuộc vào các module cấp thấp, cả hai nên phụ thuộc vào abstractions (interface).

### 2. Các Mẫu Thiết kế (Design Patterns) Kinh điển trong Game
* **Singleton Pattern:** Đảm bảo chỉ có một Instance duy nhất tồn tại toàn cục (Ví dụ: `GameManager`, `AudioManager`). 
    * *Master Level:* Triển khai Generic Singleton để tái sử dụng, hoặc tốt hơn là sử dụng **ScriptableObject-Driven Architecture** để hạn chế sự phụ thuộc quá mức vào Singleton (chống biến Singleton thành thùng chứa biến toàn cục vô tội vạ).
* **Object Pooling Pattern:** Tránh việc `Instantiate` và `Destroy` liên tục các Object lặp đi lặp lại nhiều lần (đạn, hiệu ứng cháy nổ, quái vật nhỏ). Thay vào đó, tạo sẵn một danh sách các Object, khi cần thì Kích hoạt (`SetActive(true)`), dùng xong thì Ẩn đi (`SetActive(false)`). Tận dụng hệ thống `UnityEngine.Pool` được tích hợp sẵn từ bản Unity 2021+.
* **State Pattern (Finite State Machine - FSM):** Quản lý trạng thái phức tạp của AI hoặc Nhân vật (Idle, Run, Jump, Attack, Die). Mỗi trạng thái là một Class riêng biệt kế thừa từ một Base State, giúp loại bỏ hoàn toàn các cấu trúc `switch-case` hay `if-else` dài hàng ngàn dòng.
* **Observer Pattern (Hệ thống Event-Driven):** Giúp các thành phần giao tiếp với nhau một cách lỏng lẻo (Decoupling). Khi người chơi thăng cấp, `PlayerLevel` sẽ kích hoạt một Event. Hệ thống UI, Hệ thống Âm thanh, Hệ thống Thành tựu tự động lắng nghe Event này và cập nhật theo mà không cần tham chiếu trực tiếp tới `PlayerLevel`.
* **Command Pattern:** Đóng gói một hành động thành một Object. Rất hữu ích cho việc xây dựng tính năng Undo/Redo, Replay hệ thống game, hoặc xử lý Input tùy biến (Mappable Controls).

### 3. Quản lý Phụ thuộc (Dependency Injection - DI)
* Sử dụng framework **Zenject / Extenject** để tự động hóa việc truyền (inject) các tham chiếu và phụ thuộc vào các class. Giúp code dễ dàng Unit Test, tăng tính mô-đun hóa, loại bỏ hoàn toàn việc lạm dụng Singleton bừa bãi.

---

## CHƯƠNG 4: ĐỒ HỌA, RENDERING PIPELINE NÂNG CAO & SHADER

Một Master Developer cần nắm rõ cách đưa các pixel lên màn hình và kiểm soát hoàn toàn chất lượng thị giác của game.

### 1. Hiểu Sâu về Scriptable Render Pipeline (SRP)
* **Built-in Render Pipeline:** Đường ống kết xuất cũ, lỗi thời, không khuyến khích sử dụng cho dự án mới.
* **Universal Render Pipeline (URP):** Tối ưu hóa hiệu năng, đa nền tảng từ Mobile, WebGL đến PC và Console. Sử dụng cơ chế Single-pass forward rendering để giảm số lượng Draw Call đáng kể.
* **High Definition Render Pipeline (HDRP):** Dành riêng cho đồ họa chất lượng AAA đỉnh cao trên PC và Console cao cấp. Hỗ trợ các công nghệ phần cứng tiên tiến như Ray Tracing, vật liệu phức tạp (Subsurface Scattering, Volumetric Effects).

### 2. Lập trình Shader (Shader Development)
* Hiểu rõ cấu trúc Đồ họa: **Vertex Shader** (Xử lý hình học, vị trí các đỉnh) -> **Fragment/Pixel Shader** (Xử lý màu sắc, ánh sáng của từng pixel).
* **Shader Graph:** Công cụ lập trình Shader trực quan bằng Node của Unity. Cần làm chủ các kỹ thuật tạo hiệu ứng môi trường, hòa trộn texture, hiệu ứng hòa tan (Dissolve), lá cây đung đưa, mặt nước chuyển động.
* **HLSL (High-Level Shader Language):** Khi Shader Graph không đủ tối ưu hoặc cần các thuật toán tùy biến cao, bạn phải viết mã code HLSL thủ công.
* **Compute Shaders:** Viết code chạy trực tiếp trên card đồ họa (GPU) để xử lý các thuật toán tính toán song song cực kỳ nặng (Ví dụ: Mô phỏng hàng triệu hạt particle vật lý, thuật toán tạo procedural terrain) tách biệt khỏi luồng CPU chính.

### 3. Hệ thống Chiếu sáng & Tối ưu hóa Ánh sáng (Lighting)
* **Realtime vs Baked Lightmaps:** Realtime tốn tài nguyên GPU khủng khiếp. Master Developer luôn tìm cách Bake ánh sáng môi trường static vào các tấm Texture (Lightmaps) để đạt hiệu năng tối đa.
* **Light Probes & Reflection Probes:**
    * *Light Probes:* Lưu trữ thông tin ánh sáng gián tiếp của không gian static, áp dụng lên các vật thể dynamic di chuyển qua vùng không gian đó, giúp nhân vật hòa nhập vào môi trường đã bake.
    * *Reflection Probes:* Chụp lại môi trường xung quanh để tạo hiệu ứng phản chiếu chân thực trên bề mặt kim loại hoặc chất lỏng.

---

## CHƯƠNG 5: DOTS (DATA-ORIENTED TECHNOLOGY STACK) - TƯ DUY HIỆU NĂNG ĐỈNH CAO

DOTS dịch chuyển tư duy lập trình từ Hướng Đối Tượng (OOP) truyền thống sang Hướng Dữ Liệu (DOD), cho phép Unity tận dụng tối đa sức mạnh của CPU đa nhân hiện đại.

```
+-------------------------------------------------------------+
|               DATA-ORIENTED TECHNOLOGY STACK                |
|                                                             |
|  +------------------+  +----------------+  +-------------+  |
|  |       ECS        |  |   JOB SYSTEM   |  |    BURST    |  |
|  | (Entity-Comp-Sys)|  | (Multi-threading) |  | (Compiler)  |  |
|  +------------------+  +----------------+  +-------------+  |
+-------------------------------------------------------------+
```

### 1. Entity Component System (ECS)
* **Entity:** Chỉ là một ID (định danh) duy nhất đại diện cho một đối tượng (Không phải GameObject, không chứa logic).
* **Component:** Chỉ chứa dữ liệu thô dạng `struct` (Không chứa logic, được sắp xếp liên tục trên bộ nhớ đệm Cache L1/L2/L3 của CPU).
* **System:** Nơi chứa toàn bộ Logic xử lý. Hệ thống sẽ truy vấn qua bộ lọc gom các Entities có chung các Components cần thiết để xử lý hàng loạt theo mảng tuần tự.

### 2. C# Job System
* Cơ chế an toàn (Safety Handle) giúp viết mã code đa luồng (Multi-threading) mà không sợ rơi vào trạng thái tranh chấp dữ liệu (Race Conditions) hoặc Deadlocks.
* Sử dụng các cấu trúc dữ liệu không được quản lý chuyên dụng (Unmanaged Native Containers) như `NativeArray`, `NativeList`, `NativeHashMap` để trao đổi dữ liệu mượt mà giữa các luồng.

### 3. Burst Compiler
* Trình biên dịch sử dụng công nghệ LLVM để chuyển đổi mã C# đã được tối ưu hóa (sử dụng Job System và định dạng toán học `Unity.Mathematics`) thành mã máy siêu tối ưu, tận dụng tối đa các tập lệnh phần cứng tiên tiến của CPU như SIMD (Single Instruction, Multiple Data).

---

## CHƯƠNG 6: CHIẾN LƯỢC TỐI ƯU HÓA HIỆU NĂNG TOÀN DIỆN (PERFORMANCE OPTIMIZATION)

Sự khác biệt lớn nhất giữa một Developer thông thường và một Master chính là khả năng tối ưu hóa một tựa game giật lag trở nên mượt mà 60/120 FPS trên các thiết bị mục tiêu.

### 1. Hồ sơ Hiệu năng (Profiling Tools)
* **Unity Profiler:** Sử dụng để chẩn đoán chính xác nút thắt cổ chai (Bottleneck) nằm ở CPU, GPU hay do RAM.
* **Memory Profiler:** Phân tích chi tiết bộ nhớ Heap, phát hiện rò rỉ bộ nhớ (Memory Leaks), xem những Asset nào đang chiếm dụng dung lượng RAM nhiều nhất.
* **Frame Debugger:** Xem từng bước (Draw Call) mà GPU dựng hình một frame cụ thể, phát hiện các lỗi overdraw hoặc dựng hình thừa thải.

### 2. Tối ưu hóa CPU (CPU Optimization)
* Tránh sử dụng các API nội bộ có hiệu năng kém trong các vòng lặp Update:
    * Không dùng `Camera.main` (nó gọi hàm `FindWithTag` ngầm dưới background, cực kỳ chậm). Hãy cache lại reference.
    * Không dùng `GetComponent` trong Update.
    * Sử dụng `CompareTag("Tag")` thay cho `tag == "Tag"`.
* Sử dụng các toán tử băm chuỗi nội bộ như `Animator.StringToHash("ParamName")` hay `Shader.PropertyToID("_Color")` thay vì truyền chuỗi string trực tiếp vào các hàm thay đổi trạng thái hình ảnh/hoạt họa.

### 3. Tối ưu hóa GPU & Giảm Draw Calls
* **Batching:** Gom các đối tượng riêng lẻ có cùng Material lại để dựng hình trong một Draw Call duy nhất.
    * *Static Batching:* Dành cho vật thể đứng yên, đánh dấu checkbox Static.
    * *Dynamic Batching:* Dành cho vật thể nhỏ di chuyển (Unity tự tính toán, giới hạn số lượng vertex).
    * *SRP Batching:* Cơ chế tối ưu của URP/HDRP, giữ dữ liệu Material trên bộ nhớ GPU và chỉ thay đổi dữ liệu thuộc tính hình học, tăng tốc kết xuất vượt trội.
* **GPU Instancing:** Cho phép vẽ hàng ngàn bản sao của cùng một Mesh có chung một Material nhưng có các biến thể thông số (như vị trí, màu sắc ngẫu nhiên) trong một Draw Call đơn lẻ. Rất phù hợp làm bãi cỏ, rừng cây, đàn quái vật đông đảo.
* **Overdraw:** Xảy ra khi một pixel trên màn hình được vẽ đè lên nhiều lần bởi các hệ thống Particle đè lớp hoặc UI trong suốt chồng chéo. Tối ưu bằng cách thu nhỏ kích thước bounding box của hạt và hạn chế khoảng trống trong suốt trong Sprite UI.
* **Tối ưu hóa Texture:**
    * Luôn bật tính năng tạo **Mipmaps** cho vật thể 3D trong không gian (để tự động giảm độ phân giải texture khi vật thể ở xa). Tắt Mipmaps cho giao diện UI 2D.
    * Sử dụng định dạng nén tối ưu theo nền tảng phần cứng: **ASTC** cho các thiết bị di động hiện đại (iOS/Android), **DXT** hoặc **BC7** cho PC/Console.

### 4. Hệ thống Quản lý Tài nguyên Addressable Assets (Addressables)
* Thay thế hoàn toàn thư mục `Resources` truyền thống (thư mục này làm tăng kích thước file thực thi và thời gian khởi động app khởi điểm).
* Addressables cho phép tải (Load) và giải phóng (Unload) các Asset (Prefab, Audio, Texture) ra khỏi RAM theo cơ chế bất đồng bộ theo cơ chế On-Demand (khi nào cần mới tải).
* Hỗ trợ quản lý và cập nhật nội dung game từ xa qua CDN (Content Delivery Network) mà không cần người dùng phải tải lại toàn bộ file cài đặt mới từ Store (App Store/Google Play).

---

## CHƯƠNG 7: LẬP TRÌNH CÔNG CỤ CUSTOM (EDITOR SCRIPTING & TOOLING)

Master Developer luôn xây dựng các công cụ tự động hóa giải phóng sức lao động cho toàn bộ Team sản xuất (Game Designers, Artists).

### 1. Tùy biến Inspector & Giao diện biên tập
* **Custom Inspectors:** Viết code để thay đổi giao diện hiển thị mặc định của một Component. Thêm các Button, thanh trượt logic trực quan, hiển thị cảnh báo lỗi dữ liệu trực tiếp trên Inspector.
* **Property Drawers:** Tạo ra các cách hiển thị tùy biến riêng cho các kiểu dữ liệu `struct` hoặc các thuộc tính tự tạo (Custom Attributes) để kiểm soát dữ liệu đầu vào.

### 2. Tạo Cửa sổ Tiện ích Hệ thống (Editor Windows)
* Sử dụng **UI Toolkit (Editor)** để thiết kế các cửa sổ công cụ độc lập phức tạp như: Hệ thống quản lý hội thoại (Dialogue Graph Editor), Công cụ sinh bản đồ tự động (Procedural Map Generator), Trình quản lý chỉ số cân bằng Game (Balance Balance Sheet Importer).

### 3. Tự động hóa Quy trình Nhập tài nguyên (Asset Pipeline Automation)
* Sử dụng `AssetPostprocessor` để can thiệp trực tiếp vào quá trình import file của Unity. Tự động cấu hình cài đặt chuẩn cho Texture khi kéo từ ngoài vào (Ví dụ: Tự động set max size, định dạng nén, bật/tắt mipmap theo đúng quy ước của dự án).

---

## CHƯƠNG 8: LẬP TRÌNH MẠNG & MULTIPLAYER (NETWORKING)

Lập trình game nhiều người chơi đòi hỏi tư duy logic cực kỳ nghiêm ngặt về đồng bộ hóa dữ liệu và bảo mật hệ thống.

### 1. Kiến trúc Kiến trúc Mạng Game (Network Architectures)
* **Server-Authoritative (Máy chủ làm chủ hoàn toàn):** Mọi tính toán logic (vị trí, sát thương, vật phẩm) đều thực hiện trên Server. Client chỉ gửi Input (bấm phím) và nhận kết quả hiển thị về màn hình. Đây là kiến trúc chống hack/cheat bắt buộc cho các game thi đấu cạnh tranh.
* **Client-Authority / Peer-to-Peer:** Client tự quyết định trạng thái của mình và đồng bộ sang các máy khác. Dễ bị hack nhưng chi phí vận hành server thấp, phù hợp game Co-op nhẹ nhàng.

### 2. Unity Netcode Suite
* Làm chủ giải pháp mạng chính chủ: **Netcode for GameObjects (NGO)** hoặc **Netcode for Entities (DOTS)**.
* Hiểu rõ các khái niệm cốt lõi:
    * **NetworkVariable:** Các biến tự động đồng bộ hóa trạng thái từ Server xuống tất cả các Client khi có sự thay đổi.
    * **RPC (Remote Procedure Call):**
        * `ServerRpc`: Hàm được gọi từ Client nhưng thực thi chạy hoàn toàn trên Server.
        * `ClientRpc`: Hàm được gọi từ Server nhưng thực thi chạy đồng loạt trên tất cả các Client.

### 3. Kỹ thuật Xử lý Độ trễ mạng (Lag Compensation & Synchronization)
* **Client-Side Prediction (Dự đoán phía Client):** Client ngay lập tức thực hiện hành động di chuyển của nhân vật dựa trên input của người chơi mà không cần đợi gói tin xác nhận phản hồi về từ Server, tạo cảm giác mượt mà không độ trễ.
* **Reconciliation (Hòa giải dữ liệu):** Khi Server phản hồi gói tin vị trí chính xác về, nếu vị trí thực tế khác biệt so với vị trí Client tự dự đoán trước đó, Client sẽ tự động sửa đổi và cập nhật mịn mượt lại theo dữ liệu chuẩn của Server.
* **Interpolation (Nội suy trạng thái mạng):** Làm mịn chuyển động của các người chơi khác (Remote Players) bằng cách hiển thị họ lùi lại một khoảng thời gian ngắn (ví dụ: 100ms) để nội suy mượt mà giữa các gói dữ liệu mạng nhận được, tránh hiện tượng người chơi khác bị dịch chuyển tức thời (teleport/giật hình).

---

## CHƯƠNG 9: QUY TRÌNH KỸ NGHỆ PHẦN MỀM, KIỂM THỬ & DEVOPS TRONG UNITY

Một Chuyên gia không làm việc cảm tính mà vận hành theo các chuẩn mực kỹ nghệ phần mềm chuyên nghiệp.

### 1. Hệ thống Kiểm thử Tự động (Automated Testing)
* Sử dụng **Unity Test Framework (UTF)** dựa trên nền tảng NUnit để viết mã kiểm thử:
    * **EditMode Tests:** Kiểm thử các hàm logic logic thuần túy C#, thuật toán, cấu trúc dữ liệu không cần khởi chạy Runtime của Game. Thực thi cực nhanh.
    * **PlayMode Tests:** Kiểm thử các hành vi tương tác trong môi trường Runtime của Unity (Ví dụ: Kiểm tra xem sau khi đạn va chạm quái vật thì máu của quái vật có bị trừ chính xác hay không).

### 2. Quản lý Mã nguồn Nâng cao (Advanced Git / Version Control)
* Cấu hình file `.gitignore` và `.gitattributes` chuẩn xác dành riêng cho dự án Unity.
* Sử dụng **Git LFS (Large File Storage)** để quản lý các file tài nguyên dung lượng lớn như 3D Models, Texture, Audio một cách hiệu quả, tránh làm phình to dung lượng ổ đĩa của kho chứa Git chính.
* Sử dụng các công cụ giải quyết xung đột file cấu trúc đặc thù của Unity như **Unity SmartMerge (YAMLMerge)** để gộp các file Scene (`.unity`) hoặc Prefab (`.prefab`) khi xảy ra xung đột giữa các thành viên trong nhóm làm việc.

### 3. CI/CD Pipeline & Tự động hóa Build (Automation)
* Xây dựng hệ thống tự động hóa sử dụng **GitHub Actions**, **Jenkins** hoặc **Unity Cloud Build**.
* Sử dụng mã Command Line Interface (CLI) của Unity để viết kịch bản tự động kích hoạt quá trình Build game ra các định dạng đích khác nhau (Android APK, iOS Xcode project, Windows Standalone, WebGL), tự động ký số bảo mật (Signing) và đẩy trực tiếp bản build lên các hệ thống thử nghiệm TestFlight hoặc Google Play Console Alpha/Beta.
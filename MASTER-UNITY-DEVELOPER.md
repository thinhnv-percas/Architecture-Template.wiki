# BẢN ĐỒ LỘ TRÌNH TOÀN DIỆN: TRỞ THÀNH MASTER UNITY DEVELOPER (BẢN CHUYÊN SÂU & TRỰC QUAN)

Tài liệu chuyên sâu hệ thống hóa toàn bộ kiến thức, kỹ năng, kiến trúc phần mềm và tư duy tối ưu hóa hiệu năng cao cấp trong hệ sinh thái Unity. Toàn bộ nội dung được biên soạn mạch lạc, không lặp lại và tích hợp sơ đồ trực quan.

---

## CHƯƠNG 1: NỀN TẢNG NGÔN NGỮ C# CHUYÊN SÂU (ADVANCED C#)

Để làm chủ Unity, việc hiểu cú pháp C# là chưa đủ. Bạn cần làm chủ cách ngôn ngữ này tương tác với bộ nhớ phần cứng dưới môi trường thực thi thời gian thực.

### 1. Quản lý Bộ nhớ & Cơ chế Garbage Collection (GC)
* **Kiến trúc Stack vs Heap:**
    * **Stack (Bộ nhớ ngăn xếp):** Lưu trữ các kiểu dữ liệu tham trị (Value types: `struct`, `int`, `float`, `bool`, `Vector3`). Vùng nhớ tự động giải phóng ngay khi thoát khỏi phạm vi hàm (Scope). Tốc độ truy cập cực nhanh nhờ cơ chế dịch chuyển con trỏ ngăn xếp.
    * **Heap (Bộ nhớ đống):** Lưu trữ các kiểu dữ liệu tham chiếu (Reference types: `class`, `string`, `Array`, các `MonoBehaviour`). Được quản lý bởi Garbage Collector (GC). Truy cập chậm hơn do phải thông qua con trỏ địa chỉ.
* **Cơ chế Incremental GC trong Unity:**
    * Unity sử dụng cấu hình *Incremental GC* (mặc định từ các phiên bản gần đây). Thay vì dừng toàn bộ luồng xử lý của game để quét rác (gây ra hiện tượng đứng hình đột ngột - CPU Spikes), GC sẽ chia nhỏ công việc dọn dẹp thành các lát cắt thời gian cực ngắn (Time-slices) phân bổ đều qua các khung hình (Frames).
* **Chiến lược Lập trình "Zero-GC" ở Runtime:**
    * **Khắc phục Boxing/Unboxing:** Xảy ra khi ép kiểu từ Value Type sang Reference Type. Ví dụ phổ biến: `string.Format("Score: {0}", score)` trong đó biến int `score` bị đóng hộp thành object. Cách tối ưu: Sử dụng hàm `.ToString()` tường minh hoặc các giải pháp Zero-Alloc String.
    * **Cẩn trọng với toán tử `new`:** Tuyệt đối không khởi tạo mảng, danh sách hoặc đối tượng class trong các hàm lặp đi lặp lại liên tục như `Update()`, `FixedUpdate()`, hoặc bên trong vòng lặp lớn.
    * **Tối ưu hóa Collection Loops:** Tránh dùng vòng lặp `foreach` trên các cấu trúc dữ liệu không tối ưu hoặc phiên bản cũ vì nó âm thầm tạo ra một đối tượng `IEnumerator` trên Heap. Hãy ưu tiên vòng lặp `for` truyền thống với biến đếm cho `List<T>` và mảng (`Array`).

### 2. Các Tính năng Nâng cao của C# (Advanced C# Features)
* **Generics & Constraints:** Thiết kế mã nguồn có tính tái sử dụng cao, đảm bảo Type-safety mà không bị trả giá về mặt hiệu năng do Boxing. Sử dụng từ khóa ràng buộc để tối ưu hóa việc biên dịch (`where T : class`, `where T : struct`, `where T : Component`).
* **Event-Driven Architecture (Delegates, Actions, Funcs & Events):**
    * Sử dụng cấu trúc `System.Action` (không trả về giá trị) và `System.Func<T>` (có trả về giá trị) để thiết kế hệ thống callback.
    * Luôn bọc ngoài các Delegate bằng từ khóa `event`. Điều này ngăn chặn các Class bên ngoài vô tình ghi đè toàn bộ danh sách lắng nghe (bằng toán tử `=`), bắt buộc phải sử dụng toán tử cộng/trừ (`+=`, `-=`) để đăng ký hoặc hủy đăng ký sự kiện một cách an toàn.
* **Xử lý Bất đồng bộ: Coroutines vs Async/Await vs UniTask:**

```mermaid
graph TD
    A[Asynchronous Options in Unity] --> B[Coroutine]
    A --> C[Async/Await System.Threading]
    A --> D[UniTask struct-based]
    B --> B1[Phụ thuộc vào Unity Main Thread / Tạo rác từ IEnumerator]
    C --> C1[Chạy đa luồng / Tạo đối tượng Task Allocation trên Heap]
    D --> D1[Tối ưu riêng cho Unity / Cấu trúc Struct / Không sinh rác]
```

* **Quy tắc Master:** Thay thế toàn bộ Coroutine truyền thống bằng thư viện **UniTask**. UniTask sử dụng cấu trúc dựa trên `struct` (ValueTask), giúp triệt tiêu hoàn toàn rác thải cấp phát bộ nhớ, hỗ trợ cơ chế giải phóng tự động theo `CancellationToken` và cho phép bắt lỗi bằng khối lệnh `try-catch` chuẩn hóa.

---

## CHƯƠNG 2: CORE ENGINE, PLAYERLOOP & HỆ THỐNG VÒNG ĐỜI

Hiểu sâu cách Unity tương tác với phần cứng và thứ tự thực thi của các thành phần hệ thống để tránh xung đột logic logic.

### 1. Chi tiết Vòng đời Unity PlayerLoop

```mermaid
graph TD
    subgraph Initialization
        Awake --> OnEnable --> Start
    end
    subgraph Physics_Loop
        Start --> FixedUpdate
        FixedUpdate --> Internal_Physics_Update
        Internal_Physics_Update --> OnTrigger_OnCollision
    end
    subgraph Input_&_Logic
        OnTrigger_OnCollision --> Input_Events
        Input_Events --> Update
        Update --> Coroutine_Yield_Null
    end
    subgraph Special_Features
        Coroutine_Yield_Null --> Animation_Update[Mecanim/Playables Update]
        Animation_Update --> LateUpdate
    end
    subgraph Rendering_&_Cleanup
        LateUpdate --> OnPreCull --> OnRenderObject --> OnPostRender
        OnPostRender --> OnDisable --> OnDestroy
    end
```

### 2. Hệ thống Vật lý Cao cấp (PhysX & Box2D)
* **Hiện tượng Static Collider Overhead:** Khi bạn dịch chuyển một GameObject có chứa thành phần `Collider` nhưng lại **không có** thành phần `Rigidbody`, Unity sẽ coi đó là một vật thể tĩnh (Static Collider). Việc dịch chuyển này buộc công cụ vật lý phải tính toán và dựng lại toàn bộ cây phân cấp không gian (Spatial Partitioning Tree - BVH) của toàn thế giới vật lý tĩnh, gây sụt giảm FPS cực kỳ nghiêm trọng.
    * *Giải pháp:* Bất kỳ vật thể nào có di chuyển và có va chạm, bắt buộc phải đính kèm `Rigidbody` (có thể bật `isKinematic = true` nếu không muốn chịu tác động của trọng lực).
* **Interpolate vs Extrapolate:**
    * **Interpolate (Nội suy):** Dựa vào vị trí của khung hình trước để làm mượt chuyển động. Thích hợp cho Camera đi theo nhân vật (Trễ 1 frame nhưng mượt).
    * **Extrapolate (Ngoại suy):** Dự đoán vị trí của khung hình tiếp theo dựa trên vận tốc hiện tại. Thích hợp cho các vật thể chuyển động thẳng, vận tốc nhanh (Dễ bị giật nếu va chạm đột ngột).
* **Truy vấn Vật lý Không cấp phát (Non-Alloc APIs):**
    * Không bao giờ sử dụng `Physics.RaycastAll` hoặc `Physics.OverlapSphere` trong các hàm chạy liên tục vì chúng trả về một mảng mới mỗi khi gọi, trực tiếp ép Heap tạo rác.
    * *Giải pháp:* Sử dụng `Physics.RaycastNonAlloc()` hoặc `Physics.OverlapSphereNonAlloc()`. Các hàm này yêu cầu bạn truyền vào một mảng cố định tạo sẵn từ trước để chứa kết quả, đảm bảo số lượng rác sinh ra bằng không.

---

## CHƯƠNG 3: KIẾN TRÚC PHẦN MỀM ĐẶC THỦ TRONG UNITY

Kiến trúc tốt quyết định một dự án có thể mở rộng lên hàng trăm tính năng hay không, tránh việc mã nguồn biến thành một đống "mì Ý" (Spaghetti Code).

### 1. Kiến trúc Hướng ScriptableObject (ScriptableObject-Driven Architecture)
ScriptableObject không chỉ đơn thuần là các thùng chứa dữ liệu tĩnh (Data Containers). Ở cấp độ Master, chúng được sử dụng để thiết kế một hệ thống kiến trúc module hóa hoàn toàn, giúp loại bỏ hiện tượng phụ thuộc chéo (Decoupling) và lạm dụng Singleton.

```mermaid
graph LR
    subgraph ScriptableObject_Architecture
        GE[Game Event Object ScriptableObject]
        GEL[Game Event Listener Component]
        Emitter[System Phát Event: Player/Enemy]
        Responder[System Phản Hồi: UI/Audio/Logic]
    end
    Emitter -- Kích hoạt hàm Raise() --> GE
    GE -- Thông báo qua danh sách Đăng ký --> GEL
    GEL -- Gọi UnityEvent phản hồi --> Responder
```

* **Xử lý Bộ nhớ của ScriptableObject:**
    * > ⚠️ **CẢNH BÁO QUAN TRỌNG:** Trong môi trường Unity Editor, bất kỳ thay đổi nào thực hiện trên biến của ScriptableObject ở Playmode sẽ **bị ghi đè vĩnh viễn** vào file asset trên ổ cứng. Tuy nhiên, trong bản Build ứng dụng thực tế (Standalone/Mobile), các thay đổi dữ liệu này **chỉ tồn tại trên RAM** và tự động hoàn tác về giá trị mặc định ban đầu khi người dùng tắt Game.
* **Runtime Sets:** Dùng ScriptableObject giữ danh sách tham chiếu của các đối tượng đang hoạt động (Ví dụ: Một file ScriptableObject tên `ActiveEnemiesList`). Khi kẻ địch sinh ra, chúng tự thêm mình vào danh sách này. Khi chết, chúng tự xóa mình đi. Các hệ thống khác như Radar hoặc UI tính điểm chỉ cần đọc trực tiếp từ file này, loại bỏ hoàn toàn các hàm tìm kiếm tốn kém như `GameObject.FindGameObjectsWithTag()`.

### 2. Nguyên lý SOLID trong Phát triển Game
* **Single Responsibility Principle (SRP):** Tách biệt `PlayerInput` (đọc dữ liệu đầu vào), `PlayerMovement` (xử lý lực vật lý) và `PlayerHealth` (quản lý chỉ số máu) thành các Class riêng biệt.
* **Open/Closed Principle (OCP):** Thiết kế hệ thống thông qua `Interface` hoặc `Abstract Class`. Ví dụ: Tạo interface `IDamageable` với hàm `TakeDamage(float amount)`. Khi vũ khí tấn công, nó chỉ cần gọi `GetComponent<IDamageable>().TakeDamage()`. Bất kể đối tượng bị chém là Quái vật, Người chơi hay Thùng gỗ, hệ thống vũ khí không cần thay đổi code.

### 3. Quản lý Phụ thuộc với Dependency Injection (DI)
* Sử dụng framework **Zenject / Extenject** để tự động truyền (inject) các tham chiếu phụ thuộc vào các class ngay khi khởi tạo. Giải pháp này giúp loại bỏ việc lạm dụng Singleton toàn cục, đơn giản hóa việc viết kịch bản kiểm thử tự động (**Unit Testing**) và tăng tính mô-đun hóa của mã nguồn.

---

## CHƯƠNG 4: HỆ THỐNG ANIMATION CHUYÊN SÂU

Làm chủ cả hai giải pháp xử lý chuyển động để áp dụng tối ưu cho từng loại dự án cụ thể.

| Tiêu chí | Mecanim (Animator Component) | Playables API (Mã nguồn C#) |
| :--- | :--- | :--- |
| **Cơ chế điều khiển** | Trực quan qua biểu đồ trạng thái (State Machine Graph) | Lập trình hoàn toàn bằng code C# dạng cây (`PlayableGraph`) |
| **Hiệu năng Bộ nhớ** | Khá nặng, tiêu tốn tài nguyên để duy trì đồ thị trạng thái phức tạp | Siêu nhẹ, linh hoạt, giải phóng bộ nhớ cực nhanh |
| **Khả năng mở rộng** | Khó tùy biến linh hoạt khi số lượng trạng thái lên đến hàng trăm | Cực cao, cho phép tạo và hòa trộn hoạt họa động theo thuật toán |
| **Ứng dụng tối ưu** | Nhân vật chính trong game RPG, Đối tượng có logic chuyển động phức tạp | Game đám đông (Crowd), Hệ thống chiến đấu động, Kết hợp với DOTS |

### 1. Làm chủ Mecanim Nâng cao
* **Animator Layers & Avatar Masking:** Tách biệt các bộ phận chuyển động của nhân vật (ví dụ: Base Layer cho di chuyển chạy/nhảy của chân, UpperBody Layer cho hoạt họa bắn súng hoặc nạp đạn). Sử dụng `Avatar Mask` để giới hạn các vùng xương chịu ảnh hưởng, tránh việc phải làm riêng biệt quá nhiều file animation tổng thể.
* **Blend Trees (1D & 2D):** Hòa trộn mượt mà các trạng thái di chuyển (Đi bộ, Chạy nhanh, Cúi người, Né sang trái/phải) dựa trên các tham số động đầu vào như `HorizontalSpeed` và `VerticalSpeed`.
* **Inverse Kinematics (IK):** Tận dụng hàm callback `OnAnimatorIK()` để điều chỉnh vị trí bàn tay bám chính xác vào vũ khí, hoặc vị trí bàn chân bám sát theo độ dốc gồ ghề của địa hình thực tế (Foot Placement).

### 2. Làm chủ Playables API Cấp cao
* Xây dựng cấu trúc `PlayableGraph` thủ công bao gồm các node chức năng như `AnimationScriptPlayable` và `AnimationMixerPlayable`.
* Cơ chế này cho phép bạn can thiệp trực tiếp vào dữ liệu xương của Animation ở tầng thấp (low-level), cho phép pha trộn các clip hoạt họa bất kỳ lúc nào bằng mã code C# mà không cần tạo hàng loạt các đường mũi tên chuyển trạng thái (Transitions) rối rắm trong cửa sổ đồ thị Animator.

---

## CHƯƠNG 5: ĐỒ HỌA, RENDERING PIPELINE & HỆ THỐNG HIỆU ỨNG (VFX)

### 1. Scriptable Render Pipeline (URP vs HDRP)
* **URP (Universal Render Pipeline):** Cơ chế **Single-Pass Forward Rendering** gom tất cả ánh sáng chiếu lên vật thể và tính toán trong một lượt duy nhất, giảm triệt đề Draw Calls, tối ưu tối đa cho Mobile và VR.
* **HDRP (High Definition Render Pipeline):** Sử dụng **Deferred Shading**, tính toán ánh sáng sau khi đã xác định được cấu trúc chiều sâu màn hình (G-Buffer), thích hợp xử lý hàng trăm nguồn sáng thời gian thực trên PC/Console cao cấp.

### 2. Kỹ thuật Lập trình Shader & Compute Shader
* **HLSL & Shader Graph:** Tạo ra các vật liệu tùy biến chuyên sâu. Nắm vững kỹ thuật toán học Vector (Dot Product để làm hiệu ứng Rim Light, Cross Product để tính toán góc bề mặt).
* **Compute Shaders (Tối ưu hóa GPU đồ họa):** Viết mã code chạy trực tiếp trên card đồ họa (GPU) để xử lý song song các thuật toán cực nặng độc lập với luồng CPU (Ví dụ: Mô phỏng hàng triệu hạt particle vật lý, thuật toán tạo procedural terrain).

### 3. So sánh Hệ thống Hiệu ứng: Shuriken vs VFX Graph

```mermaid
graph TD
    A[VFX Options in Unity] --> B[Shuriken Particle System]
    A --> C[Visual Effect Graph - VFX Graph]
    B --> B1[Chạy trên CPU / Giới hạn số lượng hạt thấp / Tương tác vật lý tốt với C#]
    C --> C1[Chạy trên GPU / Xử lý hàng triệu hạt cùng lúc / Không hỗ trợ thiết bị quá cũ]
```

* **Chiến lược Áp dụng:**
    * Sử dụng **Shuriken** cho các hiệu ứng gameplay cốt lõi đòi hỏi tương tác vật lý phức tạp với code C# (ví dụ: Hạt lửa va chạm làm cháy quái vật).
    * Sử dụng **VFX Graph** cho các hiệu ứng môi trường hoành tráng (bão cát, luồng năng lượng ma thuật, khói bụi chi tiết) nơi hiệu năng vẽ hạt của GPU được phát huy tối đa.

---

## CHƯƠNG 6: DOTS (DATA-ORIENTED TECHNOLOGY STACK)

DOTS dịch chuyển hoàn toàn tư duy lập trình từ Hướng Đối Tượng (OOP) truyền thống sang Hướng Dữ Liệu (DOD), cho phép Unity khai thác tối đa 100% hiệu năng phần cứng CPU hiện đại.

```mermaid
classDiagram
    class Entity {
        <<ID Định Danh>>
        +int Index
        +int Version
    }
    class ComponentData {
        <<Struct - Chứa Dữ Liệu Thô>>
        +float3 Position
        +float3 Velocity
    }
    class SystemBase {
        <<Class - Chứa Logic Xử Lý>>
        +OnUpdate()
    }
    Entity --> ComponentData : Gắn kèm trên bộ nhớ đệm
    SystemBase ..> ComponentData : Truy vấn và xử lý hàng loạt tuần tự
```

* **Bộ nhớ tuần tự (Cache Locality):** Lập trình hướng dữ liệu sắp xếp các thành phần `struct` nằm san sát nhau trên bộ nhớ RAM. Khi CPU đọc dữ liệu, nó sẽ nạp toàn bộ khối dữ liệu này vào bộ nhớ đệm tốc độ cao (Cache L1/L2/L3), hạn chế tối đa hiện tượng "hụt cache" (Cache Misses) - nguyên nhân chính gây giảm hiệu năng ở các dự án OOP lớn.
* **C# Job System & Burst Compiler:** Khai thác tối đa kiến trúc chip đa nhân. Burst Compiler dịch mã nguồn IL của C# sang mã máy dạng hợp ngữ siêu tối ưu thông qua các tập lệnh SIMD (Single Instruction, Multiple Data).

---

## CHƯƠNG 7: TỐI ƯU HÓA HIỆU NĂNG & HỆ THỐNG ASSET NÂNG CAO

### 1. Hệ thống Quản lý Tài nguyên Addressable Assets (Addressables)
Addressables giải quyết triệt để bài toán bộ nhớ của dự án lớn bằng cách quản lý tài nguyên dựa trên chuỗi định danh (Address) thay vì đường dẫn file cứng hoặc tham chiếu trực tiếp.

```mermaid
sequenceDiagram
    participant Code as C# Script
    participant Addr as Addressables System
    participant RAM as Memory (RAM/VRAM)
    participant CDN as Remote Server (Cloud)

    Code->>Addr: LoadAssetAsync("Prefab_Player")
    Note over Addr: Kiểm tra xem Asset đã ở Local chưa?
    alt Chưa có hoặc có cập nhật mới
        Addr->>CDN: Tải gói AssetBundle chứa Prefab
        CDN-->>Addr: Trả về dữ liệu gói nén
    end
    Addr->>RAM: Cấp phát bộ nhớ & Nạp Asset vào RAM
    Addr-->>Code: Trả về Object Handle sẵn sàng Instantiate
    Note over Code: Game chơi xong phân cảnh...
    Code->>Addr: Addressables.Release(Handle)
    Addr->>RAM: Giải phóng vùng nhớ RAM ngay lập tức
```

* **Cơ chế Reference Counting (Đếm tham chiếu):** Mỗi khi gọi `LoadAssetAsync`, một bộ đếm nội bộ của Asset đó sẽ tăng lên 1. Khi gọi `Release`, bộ đếm giảm đi 1. Khi bộ đếm về đúng bằng 0, Unity tự động giải phóng hoàn toàn asset đó khỏi RAM/VRAM mà không cần đợi GC quét qua.
* **Chiến lược Phân mảnh Catalogs:** Cấu hình hệ thống tự động kiểm tra và tải các bản cập nhật nhỏ từ Server từ xa mà không bắt người chơi phải tải lại toàn bộ file cài đặt của Game từ các chợ ứng dụng.

### 2. Chiến lược Tối ưu hóa Đồ họa & Giảm Thiếu Draw Calls
* **GPU Instancing:** Cho phép vẽ hàng ngàn mesh giống hệt nhau (như các viên đá, ngọn cỏ, lính lác) chỉ với **1 Draw Call duy nhất**. Toàn bộ mảng dữ liệu về vị trí, màu sắc biến thể được đẩy thẳng lên GPU qua một mảng đệm dữ liệu.
* **UI Canvas Rebuild Optimization:** Khi một thành phần UI biến động (ví dụ: Text lượng máu thay đổi liên tục), toàn bộ Canvas chứa nó sẽ bị buộc phải vẽ lại (Rebuild cấu trúc hình học Mesh UI). 
    * *Giải pháp Master:* Chia nhỏ UI thành các **Sub-Canvases**. Tách biệt các thành phần UI tĩnh (Khung Avatar, Nền Map) sang một Canvas riêng và các thành phần UI động (Thanh máu, Điểm số) sang một Sub-Canvas riêng biệt.
* **Mipmapping & Texture Compression:** Luôn bật `Generate Mip Maps` cho Texture của vật thể 3D trong không gian để tự động giảm độ phân giải hình ảnh khi vật thể ở xa Camera. Luôn nén Texture theo đúng định dạng tối ưu phần cứng của nền tảng mục tiêu: **ASTC** cho các thiết bị di động (iOS/Android), **DXT** hoặc **BC7** cho hệ máy PC/Console.

---

## CHƯƠNG 8: LẬP TRÌNH CÔNG CỤ CUSTOM (EDITOR SCRIPTING)

* **UI Toolkit (Editor):** Sử dụng các file bố cục `UXML` và file tạo kiểu phong cách `USS` để thiết kế giao diện các cửa sổ mở rộng tự tạo trong Unity Editor tương tự như lập trình Web.
* **AssetPostprocessor:** Viết script tự động định hình lại các thiết lập của Asset ngay khi chúng được import vào dự án. 
    ```csharp
    public class TextureAutoImporter : AssetPostprocessor {
        void OnPreprocessTexture() {
            TextureImporter importer = (TextureImporter)assetImporter;
            // Tự động ép tất cả Texture kéo vào thư mục UI thành Sprite 2D và nén chuẩn ASTC
            if (assetPath.Contains("UI/")) {
                importer.textureType = TextureImporterType.Sprite;
                importer.textureCompression = TextureImporterCompression.CompressedHQ;
            }
        }
    }
    ```

---

## CHƯƠNG 9: LẬP TRÌNH MẠNG & MULTIPLAYER

### 1. Kiến trúc Server-Authoritative
* Máy chủ (Server) độc quyền nắm quyền tính toán toàn bộ logic của trò chơi. Máy trạm (Client) chỉ đóng vai trò gửi dữ liệu nút bấm (Input) lên và nhận về thông tin trạng thái để kết xuất hình ảnh lên màn hình. Triệt tiêu hoàn toàn khả năng hack/cheat thông số game từ phía client.

### 2. Kỹ thuật Đồng bộ Hóa & Bù Trừ Độ Trễ (Netcode)
* **Client-Side Prediction:** Khi người chơi nhấn nút di chuyển tới trước, Client lập tức di chuyển nhân vật đó ngay trên màn hình nội bộ mà không cần chờ gói tin phản hồi từ Server gửi về, triệt tiêu cảm giác trễ mạng.
* **Server Reconciliation:** Server liên tục gửi trạng thái vị trí chuẩn xác về cho Client. Nếu vị trí dự đoán trước đó của Client bị lệch quá ngưỡng cho phép so với Server (do lag hoặc va chạm đột ngột), Client sẽ thực hiện thuật toán hồi ngược dữ liệu và di chuyển mịn mượt nhân vật về đúng vị trí chuẩn của Server.
* **Interpolation (Nội suy trạng thái mạng):** Làm mịn chuyển động của các người chơi khác (Remote Players) bằng cách hiển thị họ lùi lại một khoảng thời gian ngắn (ví dụ: 100ms) để nội suy mượt mà giữa các gói dữ liệu mạng nhận được, tránh hiện tượng người chơi khác bị dịch chuyển tức thời (teleport/giật hình).

---

## CHƯƠNG 10: QUY TRÌNH KỸ NGHỆ PHẦN MỀM & DEVOPS

### 1. Kiểm thử Tự động (Automated Testing)
* **EditMode Tests:** Viết các đoạn mã Test chạy ngay trong môi trường Editor không cần nhấn Playmode, dùng để kiểm thử các thuật toán độc lập, cấu trúc dữ liệu, các hàm toán học.
* **PlayMode Tests:** Chạy các kịch bản test kiểm thử trong môi trường runtime thời gian thực, mô phỏng hành động bấm nút, va chạm vật lý để kiểm tra tính đúng đắn của Gameplay.

### 2. Tự động hóa CI/CD Pipeline
* Xây dựng hệ thống tự động hóa sử dụng **GitHub Actions** kết hợp với Docker chứa Unity Engine cài đặt sẵn bản quyền dòng lệnh (CLI).
* Mỗi khi có thao tác Git Push hoặc Merge Request vào nhánh `main`, hệ thống CI/CD sẽ tự động kích hoạt quá trình chạy toàn bộ Unit Test, nếu vượt qua thành công sẽ tự động xuất bản (Build) ra các file cài đặt `.apk`, `.ipa`, hoặc PC Standalone và tự động tải lên các hệ thống phân phối thử nghiệm như TestFlight hoặc Google Play Internal Testing.
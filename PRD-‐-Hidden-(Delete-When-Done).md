> Audience: internal-dev | Language: VI | Scope: Full PRD | Feature: Hidden Obstacle

# Hidden — Tài liệu Yêu cầu Sản phẩm

**Version:** 1.1
**Author:** Percas Studio
**Date:** 2026-04-12
**Status:** Approved

---

## 1. Tổng quan

**Vấn đề cần giải quyết:**
Toàn bộ obstacle trong Sand Loop hiện tại đều hiển thị ngay từ đầu level, làm giảm chiều sâu chiến lược và hạn chế khả năng tạo ra các khoảnh khắc "aha" giúp duy trì engagement ở mid-game.

**Giải pháp đề xuất:**
Thêm obstacle Hidden Bucket — bucket hoàn toàn vô hình, player không biết bên trong là màu gì. Chỉ được reveal khi player tap vào bucket kề cạnh và thu thập nó. Booster collect bucket kề cạnh cũng trigger reveal.

**Scope:**
- In scope: trạng thái visual Hidden/Revealed, logic trigger reveal, tích hợp ObstacleRegistry, level editor tagging, analytics events
- Out of scope: chained reveal (hidden reveals hidden), server-side level config

**Introduced at:** Level 5, version 1.0.0

**Cross-obstacle notes:**
- **Stack:** Hidden Bucket có thể ẩn một Stack bên trong — khi reveal, Stack hoạt động theo cơ chế Stack bình thường.
- **Ice:** Hidden và Ice là hai layer độc lập; một bucket không thể vừa Hidden vừa Ice cùng lúc.
- **Roped Buckets:** Nếu một bucket trong cặp Roped bị ẩn, khi reveal thì rope vẫn giữ nguyên liên kết.
- **Cloth:** Cloth che 2x2 và Hidden che từng bucket — không overlap; không dùng cùng ô.

---

## 2. Yêu cầu Gameplay / UX

### Core Behavior

Khi level load, bucket nào được tag `ElementType.HiddenBucket` render hoàn toàn vô hình — player không thấy màu sắc hay nội dung bên trong. Bucket không phản hồi tap. Khi player tap vào bucket ở ô kề 4-directional (hoặc booster thu thập bucket đó), Hidden Bucket chuyển sang **Revealed**, play animation reveal, và trở thành tappable.

### Logic Diagram

```
Level Load
    ↓
Cell có ElementType.HiddenBucket?
    ├─ Có → Spawn hoàn toàn vô hình (UsesCellSlot = true, interactable = false)
    └─ Không → Spawn flow thông thường

Player tap HOẶC Booster collect bucket kề cạnh
    ↓
GameEventService.OnBucketCollected fires (payload: GridCell)
    ↓
HiddenBucketElement kiểm tra: cell vừa collect có kề 4-directional không?
    ├─ Không → No-op
    └─ Có → Transition Hidden → Revealed
                ↓
            Play reveal VFX + audio
            Hiển thị màu/nội dung thật
            Set interactable = true
            Fire OnHiddenBucketRevealed (payload: GridCell)
```

### States & Transitions

| State | Trigger vào | Trigger ra | Behavior |
|---|---|---|---|
| `Hidden` | Level load | Bucket kề 4-dir bị collect (tap hoặc booster) | Hoàn toàn vô hình; tap bị chặn |
| `Revealed` | `OnBucketCollected` từ cell kề | Player tap & collect | Reveal animation; màu thật hiển thị; interactable = true |
| `Collected` | Player tap khi Revealed | — (terminal) | Flow thu thập bucket thông thường |

### Adjacency Definition

**4-directional:** trên, dưới, trái, phải. Diagonal không tính.

### Edge Cases

- [ ] App kill + reopen → level restart, tất cả Hidden Bucket reset về Hidden
- [ ] Nhiều hidden bucket kề cùng 1 cell → tất cả reveal đồng thời
- [ ] Hidden bucket là bucket cuối cùng → win condition check fire **sau** reveal
- [ ] Booster collect bucket kề → trigger reveal bình thường
- [ ] Hidden bucket chứa Stack bên trong → sau reveal, Stack hoạt động theo cơ chế Stack

---

## 3. Yêu cầu Kỹ thuật

### Architecture

```
Obstacle class : HiddenBucketElement : IObstacleElement
Config         : ObstacleDefinition (ElementType.HiddenBucket) trong ObstacleRegistry SO
Events (mới)   : GameEventService.OnHiddenBucketRevealed (Action<GridCell>)
Events (dùng)  : GameEventService.OnBucketCollected (Action<GridCell>) — đã có
```

```csharp
public class HiddenBucketElement : MonoBehaviour, IObstacleElement
{
    #region Fields
    private bool _isRevealed = false;
    private GameEventService _events;
    private GridCell _myCell;
    #endregion

    #region IObstacleElement
    public bool UsesCellSlot => true;

    public void SpawnFromCellData(CellData cell, GridCell gridCell)
    {
        _myCell = gridCell;
        SetVisualState(revealed: false); // hide color and type entirely
    }

    public void OnPostInit(SlotsController controller)
    {
        _events = ServiceLocator.Get<GameEventService>();
        _events.OnBucketCollected += HandleBucketCollected;
    }
    #endregion

    #region Private Methods
    private void HandleBucketCollected(GridCell collectedCell)
    {
        if (_isRevealed) return;
        if (!IsAdjacent4Dir(collectedCell, _myCell)) return;
        Reveal();
    }

    private void Reveal()
    {
        _isRevealed = true;
        SetVisualState(revealed: true);
        _events.OnHiddenBucketRevealed?.Invoke(_myCell);
    }

    private void SetVisualState(bool revealed) { /* swap renderer/animator state */ }

    private bool IsAdjacent4Dir(GridCell a, GridCell b)
    {
        int dx = Mathf.Abs(a.X - b.X);
        int dy = Mathf.Abs(a.Y - b.Y);
        return dx + dy == 1;
    }
    #endregion

    #region Unity Callbacks
    private void OnDestroy()
    {
        if (_events != null) _events.OnBucketCollected -= HandleBucketCollected;
    }
    #endregion
}
```

### Dependencies

| Dependency | Loại | Lý do |
|---|---|---|
| `GameEventService` | Service | Subscribe `OnBucketCollected`; fire `OnHiddenBucketRevealed` |
| `ObstacleRegistry` SO | ScriptableObject | Đăng ký `ElementType.HiddenBucket` |

### Data Persistence

Không cần. State hoàn toàn runtime.

### Asset Requirements

| Asset | Loại | Spec | Ghi chú |
|---|---|---|---|
| Hidden bucket sprite | Sprite | Khớp atlas size; opaque đồng nhất, không hint màu | Technical Art review |
| Reveal animation | Animator state | ~0.3–0.5s; opaque cover → màu thật | Technical Art review |
| Reveal VFX | Particle/Shader | ≤ 20 particles, < 1ms GPU mid-range Android | Technical Art review |
| Reveal SFX | Audio clip | ~0.3s, "uncover" cue | Confirm với audio lead |

---

## 4. Definition of Done

- [ ] `HiddenBucketElement` implement `IObstacleElement`; đăng ký trong `ObstacleRegistry` SO
- [ ] `ElementType.HiddenBucket` thêm vào enum, không sửa value cũ
- [ ] `OnHiddenBucketRevealed` thêm vào `GameEventService`
- [ ] Hidden state: hoàn toàn vô hình, tap bị chặn
- [ ] Reveal trigger đúng 4-directional cho cả tap lẫn booster; không false positive
- [ ] `OnDestroy` unsubscribe `OnBucketCollected`
- [ ] Win condition fire đúng khi hidden bucket là bucket cuối (check sau reveal)
- [ ] Analytics events verify qua debug log
- [ ] Asset deliver + Technical Art approved
- [ ] Test iOS 13 + Android 7.0 real device
- [ ] Namespace: `YourGame.Obstacles.Hidden`; regions đầy đủ

---

## 5. QA Debug Tools

> Chỉ active trong Development Build.

| Tính năng | Mô tả | Cách trigger |
|---|---|---|
| Reveal all | Reveal toàn bộ Hidden Bucket trong level | Debug menu → "Obstacles" → "Reveal All Hidden" |
| Reset hidden state | Reset về Hidden không reload | Debug menu → "Obstacles" → "Reset Hidden State" |
| Show adjacency gizmos | Vẽ gizmo lines đến 4 cell kề | Debug menu → "Obstacles" → "Show Adjacency Gizmos" |

---

## 6. Câu hỏi còn mở

| # | Câu hỏi | Owner |
|---|---|---|
| 1 | Hidden Bucket có thể chứa Stack hoặc Roped Bucket bên trong không? | Design Lead |
| 2 | Switching Bucket bị ẩn có switch màu trong khi đang Hidden không? | Design Lead |

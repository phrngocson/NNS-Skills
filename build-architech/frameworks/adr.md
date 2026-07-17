# Framework: Architecture Decision Record (ADR)

ADR là tài liệu ngắn gọn ghi lại một quyết định kiến trúc quan trọng — tại sao chọn nó, thay vì gì, và hệ quả là gì. Mỗi ADR là bất biến: không xóa, chỉ thêm ADR mới để supersede.

## Khi nào tạo ADR?

Tạo ADR khi quyết định thỏa một trong các điều kiện:
- Khó đảo ngược (chọn database, chọn protocol)
- Ảnh hưởng nhiều hơn 1 module
- Sẽ bị hỏi lại sau 3 tháng "tại sao lại làm vậy?"

## Template ADR

```markdown
# ADR-[NNN]: [Tiêu đề quyết định]

**Ngày:** YYYY-MM-DD  
**Trạng thái:** Proposed | Accepted | Deprecated | Superseded by ADR-[NNN]

## Bối cảnh

[Mô tả tình huống đặt ra quyết định. Tại sao phải chọn? Ràng buộc là gì?]

## Các lựa chọn đã xem xét

| Lựa chọn | Ưu điểm | Nhược điểm |
|---|---|---|
| A — [Tên] | ... | ... |
| B — [Tên] | ... | ... |
| C — [Tên] | ... | ... |

## Quyết định

**Chọn [Lựa chọn X]** vì [lý do gắn trực tiếp với ràng buộc bài toán].

## Hệ quả

- ✅ [Điều được: ...]
- ✅ [Điều được: ...]
- ⚠️ [Đánh đổi chấp nhận được: ...]
- ❌ [Rủi ro cần theo dõi: ...]
```

## Ví dụ từ CRM-ThienTai

```markdown
# ADR-001: Dùng MCP thay vì gọi DMIS API trực tiếp từ Agent

**Ngày:** 2026-07-17
**Trạng thái:** Accepted

## Bối cảnh
Có ≥ 4 Agent cần gọi DMIS API. Nếu mỗi Agent tự gọi, sẽ có 4 nơi
cần update khi DMIS thay đổi API. Đề bài yêu cầu "chuyển nguyên mạch
giữa các phân hệ không mất context".

## Quyết định
Dùng MCP Server làm adapter duy nhất. Tất cả Agent gọi qua MCP tools.

## Hệ quả
- ✅ Swap DMIS Sandbox → Production chỉ đổi config MCP, không đụng Agent
- ✅ Tất cả DMIS calls đi qua 1 điểm → dễ audit log
- ⚠️ Thêm 1 lớp latency (~50ms) — chấp nhận được với yêu cầu ≤15s
```

## Lưu trữ ADR

Đặt tất cả ADR trong `docs/decisions/` hoặc `docs/adr/`:
```
docs/decisions/
├── ADR-001-mcp-adapter.md
├── ADR-002-chromadb-vector-store.md
└── ADR-003-degraded-mode-redis-cache.md
```

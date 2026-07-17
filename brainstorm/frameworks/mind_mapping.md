# Bản đồ tư duy (Mind Mapping)

Mind Mapping là phương pháp tư duy phi tuyến tính (non-linear) giúp hình ảnh hóa các mối liên hệ giữa các luồng thông tin, từ một ý tưởng gốc (hạt nhân).

## Hướng dẫn cho AI Agent
Khi người dùng yêu cầu phân tích theo Mind Map, AI hãy tưởng tượng hoặc in ra cấu trúc dạng Cây (Tree structure):

1. **Ý Tưởng Trung Tâm (Core Idea):** Chủ đề chính hoặc vấn đề gốc nằm ở chính giữa.
2. **Các Nhánh Chính (Main Branches):** Phân rã ý tưởng trung tâm thành 3-5 khía cạnh lớn nhất. Mỗi nhánh là một danh mục chính.
3. **Các Nhánh Con (Sub-branches):** Đi sâu vào từng nhánh chính, đào ra các chi tiết cụ thể, nguyên nhân, hệ quả, hoặc ý tưởng chi tiết hơn.

## Cách trình bày
Agent nên xuất ra dưới dạng Markdown nested list (danh sách lồng nhau) hoặc cú pháp Mermaid Mindmap để người dùng dễ đọc:
```markdown
- [Ý tưởng trung tâm]
  - [Nhánh chính 1]
    - [Ý con 1.1]
    - [Ý con 1.2]
  - [Nhánh chính 2]
    - [Ý con 2.1]
```

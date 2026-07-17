# Changelog

## [Unreleased] - 2026-07-08
### Added
- Cập nhật global skill `brainstorm`: Bổ sung **Vòng lặp Tư duy Cốt lõi** (Core Cognitive Loop) gồm 4 bước (Hiểu vấn đề -> Tìm kiến thức -> Kết nối -> Đánh giá) và áp dụng vòng lặp vô hạn này cho mỗi bước trong quy trình 9 bước.
- Mở rộng phạm vi skill `brainstorm`: Không chỉ giới hạn ở quy trình Business 9 bước mà linh hoạt áp dụng "Vòng lặp Tư duy" cho **MỌI LĨNH VỰC** (nghiên cứu, học thuật, giải quyết vấn đề cuộc sống).
- Nâng cấp Vòng lặp Tư duy của skill `brainstorm` lên **5 bước**, bổ sung:
  - **Tư duy Đa chiều (Divergent Expansion)**: Đề xuất nhiều góc nhìn đa dạng (an toàn, rủi ro, ngoại đạo) thay vì 1 giải pháp duy nhất.
  - **Phản biện nội tâm (Devil's Advocate)**: Tự bới móc lỗ hổng của ý tưởng để chống ảo giác (hallucination) và thiên kiến.
  - **Lưu trữ trạng thái (Stateful Memory)**: Bắt buộc dùng Artifact `Brainstorm_Tree.md` như một bảng trắng ghi chú lại các nhánh ý tưởng qua nhiều vòng lặp.
- Tiếp tục nâng cấp skill `brainstorm` lên **Vòng lặp Lục giác (6 bước)** dựa trên insight của người dùng:
  - Tích hợp **First Principles** (Tư duy từ nguyên lý cơ bản) vào Bước 1.
  - Bổ sung **Agentic Swarm** vào Bước 2: Cho phép spawn sub-agent (`invoke_subagent`) để đào sâu nghiên cứu, hi sinh tốc độ lấy chất lượng.
  - Tích hợp **Inversion** (Tư duy ngược) vào Bước 4: Chống rủi ro bằng cách tìm điểm chết của ý tưởng.
  - Bổ sung **Lập bản đồ Thực thi** (Execution Mapping) thành Bước 6: Chốt tiêu chí thành công và hành động cụ thể ở cuối quá trình.
- Cập nhật triết lý **Nhận thức Đệ quy (Fractal Cognitive Loop)** cho skill `brainstorm`:
  - Khẳng định bản chất đệ quy "Loop in the loop": Tại bất kỳ bước nào (từ tìm kiếm, mở rộng, đến phản biện) đều phải liên tục kích hoạt lại tổ hợp `Search + Think`.
  - Bổ sung **Điều kiện thoát (Exit Condition)**: Vòng lặp chỉ kết thúc khi tìm ra giải pháp có tỷ lệ thành công cao (đã qua kiểm chứng thực tế và phản biện) hoặc tạo ra sự đột phá (breakthrough).

# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Công Tú (cá nhân) · Máy: Colab T4 · Adapter: live, tự train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-NguyenCongTu-2A202604008-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1D8u35kuE8H1xci4QmPkA-kaM1fj-fVz_?usp=sharing · Công cụ AI đã dùng: Claude (hướng dẫn các bước, giải thích khái niệm, soạn nháp nhận xét và báo cáo; số liệu lấy từ `results/` và `train_meta.json`)

## 1 · Mask audit
Ở task A-0002, chỉ 37/1194 token (3.1%) được tính loss: lệnh gọi `assign_vehicle` và token dừng `<|im_end|>`. System prompt, câu của khách, các lượt gọi tool trước và tool result đều bị loại. Tool result do database trả về, nên tính loss lên đó là dạy model tự bịa kết quả.

## 2 · Train
Config: r=16, α=32, all-linear, lr 0.0002, 1 epoch · rows: 1040 · thời gian: 12.1 phút.
Dữ liệu: 1058 trajectory → 782 PASS → 727 sau khử trùng → 1040 dòng tool-call (mỗi quyết định một dòng). Train và dev tách theo `task_id`, không task dev nào nằm trong train.
Loss giảm từ 0.6458 (step 5) xuống 0.0053 (step 130). Đây là loss trên tập train, chỉ cho biết model khớp dữ liệu đã thấy, nên kết luận phải dựa vào pass^k trên dev.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 1.00 | 3396 |
| regression: contract còn lại (SQL) | few: base → adapted | 0.17 → 0.28 | |

Số task dev: 60 tool và 60 SQL. Mọi run có nhãn live.

Kết luận: trên contract tool, adapter thắng prompt tốt nhất của base (0.27 → 1.00) và tốn ít token hơn khoảng 3.9 lần cho mỗi task giải được. Base đã đúng định dạng (format 1.00) nhưng pass^k vẫn thấp, nên điểm yếu nằm ở quyết định nghiệp vụ chứ không ở cú pháp JSON. Trên SQL không thấy regression. Điểm tăng 0.12 đi cùng format tăng 0.68 → 0.97, nên có thể một phần do trả lời đúng khuôn hơn; chưa đủ cơ sở để nói model giỏi SQL hơn. Đổi lại, phải có dữ liệu đã kiểm, 12.1 phút train trên GPU và một adapter cần quản lý.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 30 task) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.93 |

Có file giảm điểm so với trước export: n21-Q4_K_M.gguf 1.00 → 0.93. Chat template có nằm trong GGUF.

## 5 · Điều chúng tôi chưa chắc
- Dev chỉ có 60 task mỗi contract, k = 3, một seed train. Chênh lệch nhỏ như ở SQL có thể là nhiễu.
- Dev và train cùng một bộ sinh dữ liệu synthetic. Điểm 1.00 không đảm bảo model làm đúng với yêu cầu thật, cách diễn đạt lạ hoặc tool mới.
- Export chỉ đo trên 30 task đầu, bằng llama.cpp thay vì Transformers và ở một phiên Colab khác với lúc train, nên chênh lệch nhỏ giữa các file chưa đủ để kết luận.
- Base chỉ được thử prompt zero và few, chưa thử many-shot; prompt tốt hơn có thể thu hẹp khoảng cách.
- Regression chỉ đo trên SQL, chưa đo các khả năng khác của model.

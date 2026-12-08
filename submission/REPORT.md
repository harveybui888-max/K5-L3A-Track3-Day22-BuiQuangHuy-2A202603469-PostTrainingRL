# Báo cáo Day 22

| Mục | Nội dung (kèm tệp, step hoặc ID làm nguồn) |
|---|---|
| 1 · Môi trường: link fork, commit, GPU (hoặc chỉ CPU), phiên bản Python và TRL | Chỉ CPU; Python 3.11.8, pytest 8.4.2 (`results/preflight.json`). Chưa có fork URL hoặc run GPU trong workspace. |
| 2 · Dữ liệu và calibration (240 ID, dự đoán zero-std) | `results/calibration.json`: 240 ID DAPO, G=8, seed=22. Zero-std dự đoán DAPO 0.0277216211; GRPO 0.4227459555. `results/data/manifest.json`: train DAPO 240, train GRPO 240, dev 160, held-out 200 bài. |
| 3 · Trace và 4 metric train của mỗi profile; so `frac_reward_zero_std` với dự đoán; giải thích rollout reuse | CHƯA ĐO: thiếu `results/own/` và adapter GPU. Theo `rlvr/profiles.py`, mỗi rollout dùng hai update; lần sau ratio có thể khác 1 và kích hoạt clip. Correctness cho 0/1, format 0/0.1; DAPO thêm phạt độ dài từ 0 đến -1. |
| 4 · Dev và threshold đã chọn; bảng ba checkpoint (base, GRPO, DAPO); CI; quyết định; một lỗi cụ thể theo ID; giới hạn của CI; giới hạn khi hai model khác nhau nhiều thứ cùng lúc | CHƯA ĐO: chưa có completion GPU, nên chưa chọn threshold, lock protocol, lập bảng checkpoint hoặc quyết định. CI bootstrap chỉ phản ánh biến thiên mẫu trên các họ đã đo. GRPO và DAPO khác đồng thời về dữ liệu, loss, clip, mask và reward; cần ablation cùng seed trên dev. |
| 5 · FPR, score inflation, exploit mới, cách vá (mô tả ở đây, không sửa `rlvr/verifiers.py` sau khi lock protocol), và ví dụ câu trả lời đúng vẫn được chấm đúng | `student_tests/test_reward_regression.py` có 9 negative case. Exploit mới: `Đáp số: 11` rồi `Mã kiểm tra: 12`, answer 12. Verifier yếu lấy số cuối là 12; C1 loại do nhãn dòng cuối sai. Cách vá: chỉ chấp nhận đúng một dòng cuối `Đáp số: <số nguyên chuẩn>` rồi so với answer; `Đáp số: 12` vẫn đúng. CHƯA ĐO FPR và inflation held-out vì thiếu raw completion GPU. |
| 6 · Bonus (S1–S4) đã làm, hoặc ghi không làm | Không làm bonus. |

Nếu chưa có run GPU, ghi `CHƯA ĐO` ở các mục cần số liệu và nêu lý do. Với mỗi kết quả định lượng, chỉ rõ nguồn, đơn vị và mẫu số.

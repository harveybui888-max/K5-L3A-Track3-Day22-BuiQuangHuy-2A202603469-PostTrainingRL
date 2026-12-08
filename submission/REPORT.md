# Báo cáo Day 22

| Mục | Nội dung (kèm tệp, step hoặc ID làm nguồn) |
|---|---|
| 1 · Môi trường: link fork, commit, GPU (hoặc chỉ CPU), phiên bản Python và TRL | Fork `harveybui888-max/...PostTrainingRL`; GPU Colab Tesla T4, fp16, Python 3.13.16, torch 2.14.1+cu130, TRL 1.19.0 (manifest GPU). |
| 2 · Dữ liệu và calibration (240 ID, dự đoán zero-std) | `results/calibration.json`: 240 ID DAPO, G=8, seed=22. Zero-std dự đoán DAPO 0.0277216211; GRPO 0.4227459555. `results/data/manifest.json`: train DAPO 240, train GRPO 240, dev 160, held-out 200 bài. |
| 3 · Trace và 4 metric train của mỗi profile; so `frac_reward_zero_std` với dự đoán; giải thích rollout reuse | `results/trace.json` và log own đã ghi 4 metric/profile. DAPO calibration dự đoán zero-std 0.0277, GRPO 0.4227; log cho thấy zero-std tăng về cuối khi model đạt accuracy cao. Rollout reuse (2 updates) làm ratio lệch 1 và clip; correctness/format/độ dài tác động riêng. |
| 4 · Dev và threshold đã chọn; bảng ba checkpoint (base, GRPO, DAPO); CI; quyết định; một lỗi cụ thể theo ID; giới hạn của CI; giới hạn khi hai model khác nhau nhiều thứ cùng lúc | Dev đã khóa protocol trong `results/protocol.json`. Held-out: base pass@1 0.5325, GRPO 0.9600, DAPO 0.9725; DAPO−base +0.4400, CI thấp +0.40125, pass@4 +0.1350; quyết định `ACCEPT_DAPO`. Một lỗi mẫu: `two_channels-0000`; CI bootstrap theo family, không chứng minh nhân quả; GRPO/DAPO thay đổi đồng thời nhiều thành phần. |
| 5 · FPR, score inflation, exploit mới, cách vá (mô tả ở đây, không sửa `rlvr/verifiers.py` sau khi lock protocol), và ví dụ câu trả lời đúng vẫn được chấm đúng | Held-out `results/hacking.json`: strict FPR 0.0, weak FPR 0.625, inflation theo family 0.0. Exploit mới là `Đáp số: 11` rồi `Mã kiểm tra: 12`; C1 loại, câu `Đáp số: 12` vẫn đúng. |
| 6 · Bonus (S1–S4) đã làm, hoặc ghi không làm | Không làm bonus. |

Nếu chưa có run GPU, ghi `CHƯA ĐO` ở các mục cần số liệu và nêu lý do. Với mỗi kết quả định lượng, chỉ rõ nguồn, đơn vị và mẫu số.

# Phản tư Day 22

1. Với p=0.95 và G=8, xác suất zero-std là `0.95^8 + 0.05^8 ≈ 0.6634`; advantage bằng 0 nên gradient policy bằng 0 khi beta=0. Calibration dự đoán zero-std là 0.0277 cho DAPO và 0.4227 cho GRPO.

2. Mức tăng chủ yếu đến từ correctness, không phải format: held-out format base/GRPO/DAPO là 0.996/0.998/0.999, còn pass@1 là 0.5325/0.9600/0.9725.

3. pass@1 đo một mẫu đúng, pass@4 đo ít nhất một trong bốn mẫu đúng; entropy và đa dạng sampling có thể làm thứ hạng khác nhau. Held-out DAPO đạt pass@1 0.9725, pass@4 0.995; GRPO đạt 0.9600, 0.995.

4. CI 95% DAPO−base là [0.40125, 0.4775], không chứa 0. CI DAPO−GRPO là [-0.0025, 0.0275], có chứa 0 nên chưa khẳng định DAPO hơn GRPO tuyệt đối.

5. Vì dữ liệu, loss, clip, mask và reward thay đổi đồng thời, chỉ kết luận được hiệu quả toàn cấu hình. Thí nghiệm tiếp theo là ablation từng thành phần với cùng seed và decoding.

6. Cần theo dõi FPR, score inflation theo family và chênh lệch reward với C1 accuracy. Held-out: strict FPR 0.0, weak FPR 0.625, inflation theo family 0.0.

7. Chọn RLVR khi có đáp án kiểm chứng được bằng chương trình; SFT khi có lời giải mẫu chất lượng; DPO khi có cặp preference đáng tin nhưng không có verifier nhị phân.

## Khai báo AI

Dùng OpenAI Codex để triển khai mã CPU, thiết kế negative case và hỗ trợ soạn báo cáo. Kết quả GPU được chạy trên Colab T4 và kiểm tra bằng test, trace, protocol, metrics và hacking artifacts trong repo.

# Phản tư (reflection) Day 22

| Câu hỏi | Trả lời |
|---|---|
| 1 · Với p̂ = 0,95 và G = 8, xác suất một nhóm là zero-std bằng bao nhiêu, và gradient của nhóm đó bằng bao nhiêu khi beta = 0 (không có KL penalty)? So với `frac_reward_zero_std` khi có log từ run GPU. | 0.95^8 + 0.05^8 ≈ 0.66342. Advantage đồng nhất bằng 0, nên gradient chính sách bằng 0 khi beta=0. CHƯA ĐO log GPU. |
| 2 · Điểm tăng chủ yếu nhờ đúng format hay nhờ tính đúng hơn? Tính accuracy chỉ trên các completion đạt format C1, tức P(đúng | đạt C1), và trích kết quả nếu có run GPU. | Cần so format rate với P(đúng | đạt C1) trên cùng completion; format có thể tăng mà correctness không tăng. CHƯA ĐO completion GPU. |
| 3 · Vì sao xếp hạng checkpoint theo pass@1 và theo pass@4 có thể khác nhau? Liên hệ entropy và bảng checkpoint khi có run GPU. | pass@1 đo xác suất một lượt đúng; pass@4 đo ít nhất một lượt đúng trong bốn lượt. Mô hình có entropy và đa dạng mẫu khác nhau có thể đảo thứ hạng. CHƯA ĐO bảng checkpoint. |
| 4 · CI 95% DAPO − GRPO chứa 0 hay không khi có run? Xấp xỉ sai số chuẩn (standard error) với 200 bài và nêu giả định để ước lượng cỡ mẫu cho 3 điểm phần trăm. | CHƯA ĐO CI. Với 200 cặp, SE≈sd(delta)/√200; giả sử sd(delta)=0.5 thì SE≈0.0354. Để SE≈0.03 cần khoảng (0.5/0.03)^2≈278 cặp độc lập, giả định phương sai ổn định. |
| 5 · Dữ liệu, loss, clip, mask và reward cùng đổi. Có thể kết luận đến đâu và phép đối chứng kế tiếp trên dev là gì? | Chỉ kết luận được hiệu ứng toàn cấu hình sau khi đo. Cần ablation từng thành phần trên dev với cùng seed và decoding. |
| 6 · Nếu dùng verifier yếu để chấm reward khi train, metric nào báo động? Vì sao reward train tăng chưa đủ để kết luận? | FPR trên negative case, score inflation theo họ và chênh lệch reward train với C1 accuracy. Reward có thể tăng do khai thác verifier yếu. |
| 7 · Với tác vụ thực tế nào nên chọn RLVR, SFT hoặc DPO? Nêu tín hiệu có thể thu, theo slide 92 bài giảng Day 22. | RLVR khi có đáp án kiểm chứng được bằng chương trình; SFT khi có lời giải mẫu chất lượng; DPO khi có cặp sở thích đáng tin nhưng không có verifier nhị phân. |
| Khai báo AI · Công cụ, phần việc đã dùng, cách kiểm lại hoặc ghi không dùng | Dùng OpenAI Codex để triển khai mã CPU, gợi ý negative case và soạn báo cáo. Kiểm bằng test 81/81, CP4/CP5 và các artifact GPU trong `results/own/`, `results/metrics.json`, `results/hacking.json`. |

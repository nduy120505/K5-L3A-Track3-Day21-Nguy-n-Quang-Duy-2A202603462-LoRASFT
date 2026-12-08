# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Quang Duy (cá nhân, 2A202603462) · Máy: Colab T4 (fp16) · Adapter: live do tôi tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-Nguy-n-Quang-Duy-2A202603462-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: Google Drive, thư mục `Lab21` (n21-lora.zip, n21-Q8_0.gguf, n21-Q4_K_M.gguf): https://drive.google.com/drive/folders/1xAR8kixGYC9eRTvQmgGvubhniahFZbjS · Công cụ AI đã dùng: Claude (Cowork) để viết notebook chạy Colab, đọc log lỗi và soạn nháp báo cáo; mọi số liệu lấy từ `results/` và `logs/`.

> **Trạng thái:** CP1 và CP2 hoàn thành. CP3 chỉ chạy xong run `base · tool · zero`; run `base · tool · few` bị **CUDA OOM** trên T4 (batch 16, prompt few-shot dài; xem `logs/3_compare.log`) nên chưa có `adapted-*`, `compare.json`, regression. CP4 đã merge + convert + quantize nhưng chưa chạy lại dev slice vì bước này cần `adapted-tool-zero.json` của CP3. Bản sửa (`--batch 4`) nằm trong `notebooks/Lab21_finish.ipynb`, chưa chạy được do không xin lại được GPU trên Colab.

## 1 · Mask audit
Ở row mẫu (A-0002, quyết định 3/4) chỉ 37 / 1194 token (3.1%) mang loss: đúng một khối `<tool_call>…</tool_call><|im_end|>`. System prompt, câu hỏi người dùng, các lượt gọi tool trước và mọi `<tool_response>` bị loại, vì tool result là lời của thế giới chứ không phải của model; train lên nó là dạy model tự bịa observation. Prompt lúc inference là prefix của text training (True); render cả trajectory chỉ 1/4 lượt có prefix đúng, nên mỗi quyết định phải là một row riêng.

## 2 · Train
Config: r = 16, α = 32, dropout 0.05, target all-linear, lr 2e-4, 1 epoch, effective batch 8, max length 1536, seed 21 · rows: 1040 (1058 trajectory → 782 PASS → 727 sau khử trùng → 1040 row tool-call; split theo `task_id`) · 34,400 / 1,118,648 token được tính loss (3.1%) · 10,092,544 tham số train · thời gian: 11.7 phút (130 step).
Loss giảm từ 0.645 (step 5) xuống 0.0038 (step 130), tức model chép lại rất tốt quyết định trên dữ liệu train. Điều này không nói model gọi tool đúng trên task dev chưa thấy, nên không dùng loss để chọn adapter hay kết luận; chỉ bước 3 trả lời được.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)

60 dev task contract tool, temperature 0.7, nhãn `live`.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base · zero (run duy nhất đã xong) | zero | 0.0833 | 14425 |
| base · few | few | chưa đo (CUDA OOM) | — |
| adapted | zero | chưa đo | — |
| regression: contract SQL | base → adapted | chưa đo → chưa đo | |

Base zero-shot: pass@1 = 0.1222, pass^3 = 0.0833 (5/60 task đúng cả 3 lượt), format hợp lệ 100%, 947 token prompt mỗi call.
Kết luận: **chưa kết luận được** train có thắng prompt tốt nhất của base hay không. Base few-shot chưa đo nên baseline mạnh nhất chưa xác định; adapted và regression SQL cũng chưa có số. Nguyên nhân là OOM khi chạy few-shot với batch 16 trên T4 15 GB.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | chưa đo (cần adapted-tool-zero) |
| n21-f16.gguf | 1143 | chưa chạy lại |
| n21-Q8_0.gguf | 610 | chưa chạy lại |
| n21-Q4_K_M.gguf | 378 | chưa chạy lại |

Merge (W + α/r·BA) → convert f16 → quantize Q8_0 / Q4_K_M chạy thành công, và chat template **có** nằm trong GGUF (4168 ký tự). Round-trip trên dev slice chưa chạy nên chưa biết export có làm mất điểm hay không.

## 5 · Điều chúng tôi chưa chắc
- Phần so sánh chính (base few vs adapted, regression SQL) và round-trip GGUF chưa có số; mọi kết luận về hiệu quả LoRA đều để ngỏ.
- Số base zero dựa trên 60 task, k = 3, một seed, temperature 0.7: 5/60 task là cỡ mẫu nhỏ, sai số lớn.
- Model đã train hai lần với cùng config và seed 21 qua các phiên Colab; `results/train_meta.json` và `logs/2_train.log` là lần train 11.7 phút, adapter trên Drive được lưu từ cùng runtime đó.
- Đang chạy trên Colab miễn phí: GPU bị cấp/thu hồi không ổn định, đó là lý do CP3–CP4 chưa xong.

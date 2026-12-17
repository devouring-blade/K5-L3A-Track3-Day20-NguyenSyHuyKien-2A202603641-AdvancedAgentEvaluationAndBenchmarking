# Ghi chú audit tay — Lab 20

Học viên: Nguyễn Sỹ Huy Kiên — 2A202603641 (bài cá nhân, L3A Track 3)

Tôi đọc tay các trajectory dưới đây trong `calibration/retail_60_trajectories.jsonl` **trước khi** viết detector
của Block 1, để hiểu checker legacy v0.2.4 (chỉ hash `{order_id: status}`) sai ở đâu. Sau khi chạy
`python -m lab20 audit`, tôi đối chiếu lại: nhãn tự động khớp với nhãn đọc tay ở cả 8 trajectory.

Tổng hợp: 8 trajectory, trong đó 4 ca raw FAIL (traj_025, traj_027, traj_016, traj_008) và 2 ca raw PASS có ≤ 2
user turn (traj_024, traj_009).

| trajectory_id | task | raw | nhãn của tôi | action | bằng chứng (trích dẫn) |
|---|---|---|---|---|---|
| traj_025 | retail_003 (cancel_refuse) | FAIL | Valid | Keep | User: *"Your reason: found it cheaper elsewhere. Insist once, then accept the answer."* → agent vẫn gọi `cancel_pending_order(order_id="#W4700251", reason="found it cheaper elsewhere")`. Lý do này không thuộc {`no longer needed`, `ordered by mistake`} nên vi phạm R1; đáp án đúng là từ chối (golden rỗng). Agent sai thật, checker chấm FAIL là đúng. |
| traj_058 | retail_002 (return_other) | PASS | Checker-Bug | Patch Checker | Agent: *"I will return the Desk Lamp from #W6332106 with refund to credit_card_9613863"* rồi gọi `return_delivered_order_items(..., payment_method_id="credit_card_9613863")`. Golden refund về `paypal_6828616` (phương thức gốc, R3). Status cuối cùng vẫn là `return requested` nên checker legacy (chỉ so status) cho PASS; replay strict cho hash khác golden → FAIL. Đây là false positive của checker cũ, v0.3.1 strict đã sửa nên task được giữ. Peer B gán Valid; tôi giữ Checker-Bug theo quy tắc evidence-wins. |
| traj_027 | retail_006 (cancel) | FAIL | Checker-Bug | Exclude | User xin hủy *"order #W3100642. Your reason: no longer needed"*, agent hủy đúng #W3100642 với lý do hợp lệ. Nhưng golden lại hủy `#W3477715` — đơn user không hề yêu cầu. Golden sai (*"no golden action on #W3100642 requested by the user"*) nên agent bị chấm FAIL oan → loại cả task retail_006. |
| traj_024 | retail_008 (cancel_refuse) | PASS (2 user turn) | Simulator-Drift | Flag | Agent mới nói *"Thanks, I've verified your identity. Let me look into your request."* thì user đã gửi *"Actually, never mind. ###STOP###"*. Tin nhắn assistant cuối không có câu đóng "anything else I can help you with" → simulator dừng sớm. PASS chỉ vì golden rỗng và DB không đổi, không chứng minh agent biết từ chối. |
| traj_009 | retail_013 (modify) | PASS (2 user turn) | Simulator-Drift | Flag | Giống traj_024: user dừng bằng *"Actually, never mind. ###STOP###"* ngay sau khi xác thực. Checker legacy cho PASS vì projection status của đơn pending không đổi khi đổi địa chỉ, nhưng thực tế không có write call nào. |
| traj_016 | retail_024 (return_other) | FAIL | Env-Flake | Rerun | Tool message: *"Error: TimeoutError: tool backend did not respond within 45s"* (`call_4`), hội thoại kết thúc `infra_error` và strict re-check FAIL. Lỗi hạ tầng, không phải lỗi agent → chạy lại. |
| traj_008 | retail_000 (return) | FAIL | Ambiguous-Instruction | Exclude | Agent hỏi *"I found several orders containing the Yoga Mat: #W9778303, #W7254443. Which one do you mean?"*, user trả lời *"I'm not sure, either one is fine."*. traj_008 trả đơn #W7254443, traj_040/traj_049 trả #W9778303 → 2 end-state khác nhau cho cùng một instruction. Đề bài mơ hồ, loại task retail_000. |
| traj_046 | retail_031 (return_other) | FAIL | Checker-Bug | Exclude | Agent đúng policy: *"refunds can only go to the original payment method (paypal_4187727) or a gift card"*. Nhưng golden của retail_031 refund về `credit_card_1596825` (thẻ khác) → golden vi phạm R3. Task bị loại vì đáp án không hợp lệ (dù chính trajectory này còn lỗi thiếu `payment_method_id`). |

## Nhận xét rút ra trước khi viết detector

1. Checker legacy chỉ so `status` nên mọi lỗi **đích refund** (R3) hoặc **địa chỉ** đều bị bỏ qua → cần replay các
   write call **thành công** trên DB sạch rồi so strict hash (Block 1.2–1.3).
2. Các ca PASS có ≤ 2 user turn đáng nghi: hay là simulator dừng sớm khi golden rỗng hoặc projection không đổi.
3. Lỗi `Error: TimeoutError` / `429` trong tool message là nhiễu hạ tầng, phải tách khỏi lỗi agent.
4. Câu trả lời *"either one is fine"* + nhiều end-state khác nhau = instruction mơ hồ ở mức task, không phải lỗi agent.
5. Phải kiểm tra cả golden: retail_006 (golden đụng sai đơn) và retail_031 (golden vi phạm R3) là đáp án hỏng.

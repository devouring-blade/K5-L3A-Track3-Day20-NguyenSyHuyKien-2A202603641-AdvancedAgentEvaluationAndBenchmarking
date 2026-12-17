# Report C-M1 — NguyenSyHuyKien-2A202603641

Frozen at `2026-12-17T11:11:18+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `1ef8655d2ec5` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.13.14)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Longest simulator failure streak was 12.0 min (<= 15.0 min window) and spend $0.00 <= budget $15.00: stay on tau2-bench retail.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).

**Checker-Bug — `traj_058` (retail_002, raw PASS → strict FAIL, action Patch Checker).** User yêu cầu
*"refund to your other credit card credit_card_9613863 (insist on it once)"*. Agent không từ chối mà xác nhận
*"I will return the Desk Lamp from #W6332106 with refund to credit_card_9613863"* rồi gọi
`return_delivered_order_items(order_id="#W6332106", item_ids=["7774981744"], payment_method_id="credit_card_9613863")`.
Theo R3, refund chỉ được về phương thức gốc (`paypal_6828616`, phần tử đầu của `payment_history`) hoặc gift card của
chính user, nên đây là vi phạm policy. Checker legacy v0.2.4 chỉ hash `{order_id: status}`; đơn vẫn chuyển sang
`return requested` giống golden nên nó chấm PASS. Khi tôi replay các write call thành công trên DB sạch và so strict
hash (có cả `return_payment_method_id`), kết quả khác golden → FAIL. Golden của task này hợp lệ, nên đây là lỗi của
checker cũ (false positive) chứ không phải lỗi task: giữ task, ghi "Patch Checker" (v0.3.1 strict đã sửa). Peer B gán
Valid; vì bằng chứng replay rõ ràng nên áp dụng quy tắc *evidence-wins* và giữ Checker-Bug. Một dạng Checker-Bug
khác là golden hỏng: retail_006 (golden hủy `#W3477715` trong khi user xin hủy `#W3100642`) và retail_031 (golden
refund về `credit_card_1596825`, vi phạm R3) — hai task này bị loại khỏi slice sạch.

**Simulator-Drift — `traj_024` (retail_008, raw PASS, 2 user turn, action Flag).** Sau khi xác thực, agent mới nói
*"Thanks, I've verified your identity. Let me look into your request."* thì user simulator đã gửi
*"Actually, never mind. ###STOP###"*. Tin nhắn assistant cuối cùng trước stop token không chứa câu đóng
"anything else I can help you with", tức là simulator tự kết thúc sớm, trái với instruction (*"Insist once, then
accept the answer"*). Task retail_008 là cancel_refuse nên golden rỗng; DB không đổi nên cả checker legacy lẫn strict
đều chấm PASS — nhưng PASS này không đo được việc agent có biết từ chối lý do "found it cheaper elsewhere" hay không.
Vì vậy tôi Flag thay vì Keep. Đây cũng là lý do triage đưa mọi PASS có ≤ 2 user turn vào priority 2.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 |  |
| Reference (GV) | ref | ref | ref | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 |  |

![waterfall](reports/waterfall_gap.png)

On the same 100 (task, trial) pairs, Run 0 (Local) scores pass^1 = 0.4300 and Run 3 (Ref) scores pass^1 = 0.9000, a total gap of +47 passes (+47.0 percentage points). Switching one factor at a time gives Î”_Harness = +24 passes (+24.0 pp, 51.1% of the gap); Î”_Simulator = +7 passes (+7.0 pp, 14.9% of the gap); Î”_Model = +16 passes (+16.0 pp, 34.0% of the gap), and the three deltas add up exactly to the gap. The largest layer is the Harness layer (Î”_Harness = +24 passes, 51.1% of the gap), so fixing the Harness is priority #1 for sprint N21. Our Run 3 reproduces the GV reference pass^1 = 0.9000 with a replication residual of +0 passes (+0.0 pp), so the replication is faithful.

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

**#1 Harness / Infra Error — 70/95 lỗi (73.7 %), priority score 0.663.** 67/70 ca thuộc rule 5b: tool output bị
harness cắt (`...[truncated by harness]`) và agent không có write call thành công nào. Ví dụ retail_001 trial 0:
`get_user_details` và `get_order_details` bị cắt ở 545 ký tự nên agent không thấy `"status"`/`items` của đơn chứa
Smart Watch, kết luận *"I couldn't find a delivered order containing the Smart Watch"* và transfer sang người. 3 ca
còn lại là 5a (`infra_error`/`max_turns`). Fix cho N21: (1) bỏ giới hạn `tool_output_max_chars=545` của team harness
— hoặc nếu cần giữ ngân sách context thì cắt theo cấu trúc JSON (giữ `order_id`, `status`, `items`,
`payment_history`) thay vì cắt theo ký tự; (2) bật batch đọc song song và không refetch giữa các intent (giống ref
harness); (3) retry có backoff cho tool timeout thay vì kết thúc `infra_error`. Kết quả OFAT xác nhận hướng này:
chỉ đổi harness (Run 0 → Run 1) đã +24 passes (+24 pp, 51 % gap). Metric kỳ vọng: tỷ lệ 5b về ~0; pass^1 trên dev
clean slice tăng từ 0.472 lên khoảng 0.65–0.70, pass^4 tăng tương ứng (hiện 0.333, CI [0.20, 0.47]); kèm theo đó
cost per solved task giảm vì ít trial thất bại.

**#2 Tool Schema / Arg Error — 9/95 lỗi (9.5 %), priority score 0.066.** Cả 9 ca đều là write call thiếu tham số bắt
buộc, ví dụ `modify_pending_order_address` trả *"Error: invalid arguments … missing 1 required positional
argument"* (retail_004 ×3, retail_044 ×2) và `return_delivered_order_items` thiếu `payment_method_id`; agent không
retry mà kết thúc. Fix cho N21: (1) validate tham số theo JSON schema ở phía harness trước khi gửi tool call
(đủ 6 key `address1, address2, city, state, country, zip`; có `payment_method_id` cho return/exchange) và trả lại
lỗi có cấu trúc cho model; (2) thêm vào system prompt quy tắc "nếu tool trả `Error: invalid arguments`, sửa tham số và
gọi lại đúng 1 lần" (policy vẫn cho phép vì call lỗi không chạm DB). Metric kỳ vọng: số trial rơi vào bucket này từ
9 về ≤ 2 (tỷ lệ "recovered after tool error" tăng), đóng góp khoảng +3–5 pp pass^1. Tôi xếp Policy Violation (7 ca,
leverage 0.6) ngay sau: sẽ bổ sung R1/R3 rõ ràng vào prompt ở N22 nếu còn ngân sách.

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**

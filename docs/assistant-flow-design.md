# Thiết kế luồng Trợ lý (Assistant) – CBV Station

Trợ lý đảm nhiệm 5 việc: **Giao việc · Ghi nhớ hệ thống · Tổng hợp · Báo cáo · Đánh giá**.
Nguyên tắc: AI *đề xuất*, con người *duyệt* với các hành động có hậu quả (giao việc, đánh giá chính thức).

## 1. Tổng quan kiến trúc

```mermaid
flowchart LR
  U[Quản lý / Nhân viên] -->|Chat, Zalo, Slack, Web| GW[Worker: Gateway + Auth/RBAC]
  GW --> ORC[Orchestrator<br/>phân loại ý định + chọn công cụ]
  ORC --> T1[Tool: Giao việc]
  ORC --> T2[Tool: Truy vấn trí nhớ]
  ORC --> T3[Tool: Tổng hợp]
  ORC --> T4[Tool: Báo cáo]
  ORC --> T5[Tool: Đánh giá]
  T1 & T3 & T4 & T5 --> D1[(D1: tasks, users,<br/>events, reviews)]
  T2 --> VEC[(Vectorize: embeddings)]
  T2 --> KV[(KV: ngữ cảnh ngắn hạn)]
  CRON[Cron Triggers] --> Q[Queue: jobs]
  Q --> T3 & T4 & T5
  T1 -->|nhắc việc / thông báo| NOTI[Kênh thông báo]
```

| Thành phần | Công nghệ | Vai trò |
|---|---|---|
| Gateway | Worker | Nhận tin, xác thực, phân quyền (RBAC) |
| Orchestrator | Worker + LLM (tool calling) | Hiểu yêu cầu → gọi đúng tool |
| Dữ liệu có cấu trúc | D1 (SQLite) | Việc, người, sự kiện, đánh giá |
| Trí nhớ dài hạn | Vectorize + D1 | Tìm theo ngữ nghĩa, lưu tri thức hệ thống |
| Ngữ cảnh ngắn hạn | KV / Durable Object | Hội thoại đang diễn ra |
| Việc định kỳ | Cron Triggers + Queues | Nhắc việc, báo cáo ngày/tuần/tháng |

## 2. Luồng 1 – Giao việc cho nhân viên

```mermaid
sequenceDiagram
  participant QL as Quản lý
  participant AI as Trợ lý
  participant DB as D1
  participant NV as Nhân viên
  QL->>AI: "Nhờ Lan làm báo cáo doanh thu tuần, hạn thứ 6"
  AI->>DB: Tra nhân viên, tải/khả năng, việc đang mở
  AI->>QL: Đề xuất: người nhận, hạn, ưu tiên, tiêu chí hoàn thành
  QL->>AI: Duyệt / chỉnh
  AI->>DB: Tạo task (status=assigned)
  AI->>NV: Thông báo + checklist
  NV->>AI: Nhận / hỏi lại / từ chối kèm lý do
  loop Đến hạn
    AI->>NV: Nhắc (T-1 ngày, T-2 giờ), leo thang nếu trễ
  end
  NV->>AI: Báo hoàn thành + kết quả
  AI->>QL: Tóm tắt kết quả, xin xác nhận đóng
```

**Các bước chính**
1. **Hiểu yêu cầu**: trích xuất `người nhận, nội dung, hạn, ưu tiên, liên quan dự án`. Thiếu thông tin → hỏi lại 1 câu.
2. **Gợi ý người nhận** (nếu chưa chỉ định): theo kỹ năng, số việc đang mở, lịch nghỉ, lịch sử làm việc tương tự (lấy từ trí nhớ).
3. **Xác nhận** của quản lý trước khi tạo.
4. **Theo dõi**: trạng thái `assigned → accepted → in_progress → review → done / blocked / cancelled`.
5. **Nhắc & leo thang**: trễ hạn → nhắc nhân viên → báo quản lý.

## 3. Luồng 2 – Ghi nhớ toàn hệ thống

Ba tầng trí nhớ:

| Tầng | Nội dung | Lưu ở | Thời hạn |
|---|---|---|---|
| Ngắn hạn | Hội thoại hiện tại | KV / DO | Phiên |
| Sự kiện (episodic) | Mọi hành động: giao, nhận, hoàn thành, trễ, phản hồi | D1 `events` (append-only) | Vĩnh viễn |
| Tri thức (semantic) | Quy trình, quy định, quyết định, thói quen từng người, bài học | D1 + Vectorize | Có phiên bản, có thể sửa |

```mermaid
flowchart TD
  A[Sự kiện / tin nhắn / tài liệu mới] --> B[Ghi vào events]
  B --> C{Có đáng nhớ lâu?}
  C -- Không --> Z[Chỉ giữ log]
  C -- Có --> D[LLM trích 'ghi nhớ': thực thể, sự thật, nguồn, ngày]
  D --> E[Chống trùng / xử lý mâu thuẫn<br/>bản mới thay bản cũ, giữ lịch sử]
  E --> F[Embedding → Vectorize + metadata D1]
  G[Câu hỏi của người dùng] --> H[Truy xuất: ngữ nghĩa + lọc theo quyền]
  H --> I[Đưa vào ngữ cảnh LLM, kèm nguồn trích dẫn]
```

Quy tắc: mỗi ghi nhớ có `nguồn`, `ngày`, `độ tin cậy`, `quyền xem`. Dữ liệu cá nhân/nhạy cảm chỉ truy xuất khi đúng quyền. Có lệnh "quên điều này" và "tại sao bạn nhớ vậy?". Định kỳ gộp/nén ghi nhớ cũ.

## 4. Luồng 3 – Tổng hợp

- **Kích hoạt**: theo lịch (cuối ngày/tuần) hoặc theo yêu cầu ("tuần này team làm được gì?").
- **Pipeline**: truy vấn D1 (số liệu chính xác) → truy xuất trí nhớ (ngữ cảnh) → LLM tóm tắt.
- **Đầu ra**: việc hoàn thành / đang chạy / trễ / bị chặn, rủi ro, quyết định cần đưa ra, điểm đáng chú ý.
- Con số lấy bằng SQL, **không để LLM tự tính**; LLM chỉ diễn giải và nêu nhận xét.

## 5. Luồng 4 – Báo cáo

```mermaid
flowchart LR
  CRON[Cron: ngày 17h, tuần T6, tháng cuối tháng] --> Q[Queue]
  Q --> AGG[Tổng hợp số liệu SQL]
  AGG --> LLM[LLM viết báo cáo theo mẫu]
  LLM --> REVIEW{Cần duyệt?}
  REVIEW -- Có --> QL[Quản lý duyệt/sửa]
  REVIEW -- Không --> SEND
  QL --> SEND[Gửi: chat / email / web]
  SEND --> ARCH[Lưu D1 + R2 để tra cứu]
```

| Loại | Người nhận | Nội dung |
|---|---|---|
| Hằng ngày – cá nhân | Nhân viên | Việc hôm nay, việc quá hạn |
| Hằng ngày – team | Quản lý | Tiến độ, điểm nghẽn |
| Hằng tuần | Quản lý, lãnh đạo | KPI, hoàn thành vs kế hoạch, rủi ro |
| Hằng tháng | Lãnh đạo | Xu hướng, so kỳ trước, đề xuất |
| Theo yêu cầu | Bất kỳ ai có quyền | Theo dự án / người / khoảng thời gian |

## 6. Luồng 5 – Đánh giá

Đánh giá **hỗ trợ** quản lý, không tự quyết định nhân sự.

**Tiêu chí (cấu hình được, có trọng số)**
| Tiêu chí | Nguồn dữ liệu |
|---|---|
| Hoàn thành đúng hạn | `tasks.due_at` vs `done_at` |
| Chất lượng | Quản lý chấm khi đóng việc, số lần phải sửa lại |
| Khối lượng & độ khó | Số việc, điểm độ khó |
| Chủ động/phối hợp | Báo blocked sớm, hỗ trợ đồng đội |
| Tiến bộ | So với kỳ trước |

```mermaid
flowchart TD
  A[Cuối kỳ hoặc khi yêu cầu] --> B[Tính điểm từ dữ liệu D1]
  B --> C[Lấy ví dụ cụ thể từ trí nhớ làm bằng chứng]
  C --> D[LLM soạn nhận xét: điểm mạnh, cần cải thiện, gợi ý đào tạo]
  D --> E[Quản lý xem, chỉnh, thêm ý kiến]
  E --> F[Chia sẻ với nhân viên + nhân viên phản hồi]
  F --> G[Lưu thành bản ghi đánh giá chính thức]
```

Chống thiên lệch: luôn dẫn chứng bằng sự kiện cụ thể; chuẩn hoá theo độ khó/khối lượng; ghi rõ khi dữ liệu ít ("chưa đủ cơ sở"); mọi đánh giá có nhật ký sửa đổi.

## 7. Mô hình dữ liệu (D1, rút gọn)

```sql
users(id, name, role, skills, manager_id, channel_ref)
projects(id, name, owner_id)
tasks(id, title, description, assignee_id, assigner_id, project_id,
      priority, difficulty, status, due_at, accepted_at, done_at,
      acceptance_criteria, quality_score)
events(id, ts, actor_id, type, task_id, payload_json)      -- append-only
memories(id, kind, subject, content, source_event_id, confidence,
         visibility, version, superseded_by, created_at)
reports(id, type, period_start, period_end, audience, body, status)
reviews(id, user_id, period, scores_json, narrative, status,
        reviewer_id, created_at)
```

## 8. Phân quyền & an toàn

| Vai trò | Giao việc | Xem báo cáo | Đánh giá |
|---|---|---|---|
| Nhân viên | Chỉ việc của mình | Của mình | Xem của mình |
| Quản lý | Cho team mình | Team | Soạn & duyệt cho team |
| Lãnh đạo | Toàn bộ | Toàn bộ | Xem tổng quan |

- Hành động ghi (tạo/sửa/đóng task, đánh giá) cần xác nhận rõ ràng.
- Ghi log mọi truy cập dữ liệu nhạy cảm; che thông tin cá nhân khi gửi cho LLM nếu không cần.
- Giới hạn tần suất nhắc để không làm phiền.

## 9. Lộ trình triển khai

1. **MVP (1–2 tuần)**: D1 schema, giao việc + nhắc việc + báo cáo ngày qua một kênh chat.
2. **Trí nhớ**: bảng `events`, `memories`, Vectorize, truy xuất có trích nguồn.
3. **Tổng hợp & báo cáo tuần/tháng** bằng Cron + Queues.
4. **Đánh giá** với quy trình duyệt của quản lý.
5. **Hoàn thiện**: dashboard web, đo chất lượng trợ lý (tỉ lệ đề xuất được chấp nhận, độ chính xác báo cáo).

## 10. Câu hỏi cần chốt

1. Kênh giao tiếp chính: Zalo, Slack, Telegram hay web?
2. Quy mô: bao nhiêu nhân viên, bao nhiêu nhóm?
3. Tiêu chí đánh giá và trọng số: dùng mặc định ở mục 6 hay có KPI riêng?
4. Ai được xem đánh giá, và nhân viên có xem được đánh giá của chính mình không?
5. Dùng LLM nào (Claude API hay Workers AI) và dữ liệu có được gửi ra ngoài không?

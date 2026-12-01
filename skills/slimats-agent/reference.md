# SlimATS Agent Reference

Use case & prompt: [usecases.md](usecases.md) · [examples.md](examples.md) · [SKILL.md](SKILL.md)

## Base endpoint

```text
/api/agent.php?path=...
```

## Auth

```http
Authorization: Bearer <agent_api_key>
```

Nếu sai key, API trả `401 Unauthorized`.

## Endpoint thường dùng

### Kiểm tra kết nối

```text
GET health
GET meta
```

`GET meta` trả về: `pipeline_statuses`, `interview_statuses`, `email_templates`, `jobs`, `tests`, `profile_sources`, `endpoints`.

### Mã trạng thái

Luôn lấy mã hợp lệ từ `GET meta` (`pipeline_statuses`, `interview_statuses`). Admin có thể thêm hoặc đổi tên trạng thái, nên mỗi instance có thể khác nhau.

Từ API 1.2.2, mã không tồn tại bị từ chối với HTTP **422** kèm danh sách `valid_statuses` (khi lọc hồ sơ, bài nộp và khi tạo, `PATCH` hồ sơ, bài nộp, lịch phỏng vấn). Bản cũ hơn **không báo lỗi** mà tự thay bằng trạng thái mặc định (thường là `new`): lọc `["reviewing","shortlisted"]` trên instance đã bỏ `shortlisted` sẽ thành lọc `["reviewing","new"]`. Kiểm tra phiên bản bằng `GET health`.

Bộ mặc định:

- Pipeline (hồ sơ, bài nộp): `new`, `reviewing`, `rejected`, `test_invited`, `test_confirmed`, `fail_test`, `interview_invited`, `interview_confirmed`, `fail_interview`, `offer_invited`, `offer_declined`, `hired`, `archived`
- Lịch phỏng vấn: `scheduled`, `completed`, `cancelled`, `no_show`

Mã cũ đã gộp vào bộ mới, không dùng nữa:

| Mã cũ | Mã thay thế |
|-------|-------------|
| `shortlisted` | `reviewing` |
| `interview_scheduled` | `interview_invited` |
| `interviewed` | `interview_confirmed` |
| `passed` | `offer_invited` |
| `fail` | `fail_interview` |
| `invite` | `test_invited` |
| `passed_test` | `test_confirmed` |
| `accept_offer` | `hired` |
| `reject_offer` | `offer_declined` |

### Ứng viên

```text
GET profiles
POST profiles
POST profiles/bulk
POST profiles/search
GET profiles/{id}
PATCH profiles/{id}
POST profiles/{id}/email
POST profiles/{id}/test-invite
POST profiles/{id}/attachments          (multipart/form-data)
GET profiles/{id}/attachments/{attachment_id}
```

#### Upload file đính kèm

```http
POST /api/agent.php?path=profiles/{id}/attachments
Authorization: Bearer <agent_api_key>
Content-Type: multipart/form-data
```

| Field | Bắt buộc | Mô tả |
|-------|----------|--------|
| `file` | Có* | File upload (field thay thế: `cv_file`, `attachment`) |
| `kind` | Không | `cv`, `portfolio`, `image`, `test`, `document`, `other` — tự suy từ đuôi file nếu bỏ trống |
| `is_primary_cv` | Không | `1`/`0`/`true`/`false` — mặc định `true` khi `kind=cv`; cập nhật `profile.cv_link` nếu là CV chính |

**Định dạng file:** PDF, DOC, DOCX, PNG, JPG, JPEG, WEBP  
**Giới hạn:** mặc định 10MB/file — setting `profile_upload_max_mb`

**Response `201`:**

```json
{
  "ok": true,
  "attachment": {
    "id": 12,
    "profile_id": 15,
    "filename": "cv.pdf",
    "mime_type": "application/pdf",
    "file_size": 245760,
    "kind": "cv",
    "admin_url": "https://.../admin.php?page=attachment&id=12",
    "download_url": "https://.../api/agent.php?path=profiles/15/attachments/12",
    "created_at": "2026-07-17 10:00:00"
  },
  "cv_link_updated": true,
  "profile": { "id": 15, "cv_link": "...", "...": "..." },
  "attachments": [ "..."]
}
```

**Lỗi thường gặp:** `404` hồ sơ không tồn tại · `422` thiếu file / sai định dạng / vượt dung lượng

### Bài test

```text
GET tests
POST tests
GET tests/{id}
GET tests/{id}?expand=1
PATCH tests/{id}
POST tests/{id}/copy
POST tests/{id}/sections
PATCH/DELETE sections/{id}
POST sections/{id}/questions
POST sections/{id}/import
PATCH/DELETE questions/{id}
```

### Tin tuyển dụng

```text
GET jobs
POST jobs
GET jobs/{id}
PATCH jobs/{id}
POST jobs/{id}/copy
```

### Bài nộp và phỏng vấn

```text
GET submissions
GET submissions/{id}
PATCH submissions/{id}

GET interviews
POST interviews
GET interviews/{id}
PATCH interviews/{id}
DELETE interviews/{id}
POST interviews/{id}/send-email
```

### Cài đặt

```text
GET settings
PATCH settings
POST operations/imap-scan
```

## Endpoint bổ sung từ API 1.3.0

Kiểm tra bằng `GET health` (`version` ≥ `1.3.0`). Danh sách đầy đủ: `GET meta` → `endpoints_v13`.

Quy ước chung:

- Danh sách trả `count`, `total`, `offset`, `limit`, `next_offset`. Gửi `offset=<next_offset>` để lấy trang tiếp (tối đa `limit=200`).
- Mã lỗi: `404` không tồn tại, `405` sai method, `409` xung đột (slug trùng, còn dữ liệu liên quan), `422` dữ liệu không hợp lệ.
- Mọi route `DELETE` nhận `dry_run=1` để xem trước những gì sẽ bị xoá. Chạy `dry_run` và hỏi user trước khi xoá thật.

```text
# Xoá (dry_run=1 để xem trước)
DELETE jobs/{id}
DELETE tests/{id}                       # 409 nếu còn bài nộp; force=1 để xoá luôn bài nộp
DELETE profiles/{id}
DELETE submissions/{id}
DELETE profiles/{id}/attachments/{attachment_id}

# File CV
GET  profiles/{id}/attachments
POST profiles/{id}/attachments          # JSON {filename, content_base64 | source_url (https), kind, is_primary_cv}
GET  profiles/{id}/attachments/{attachment_id}/text?offset=0&max_chars=20000   # chữ trích từ PDF/DOCX

# Email
POST profiles/{id}/email/preview        # {template, hr_note, start_date, interview_schedule_id}; không gửi, không tạo link
GET  profiles/{id}/email-history
GET  email-logs?profile_id=&type=&is_sent=&since=

# Hồ sơ, bài nộp
POST profiles/bulk-status               # {ids: [...], status, hr_note?, skip_missing?, dry_run?}
GET  test-invites?profile_id=&test_id=&state=valid|used|expired
GET  submissions/{id}/answers           # câu hỏi + trả lời theo phần, tóm tắt hành vi làm bài

# Phỏng vấn
POST interviews/{id}/complete           # {result: pass|fail|"", result_note}
POST interviews/{id}/cancel             # {reason}
GET  interviews/{id}/brief-link         # POST để tạo link brief cho người phỏng vấn

# Cấu hình
GET/POST     statuses
PATCH/DELETE statuses/{pipeline|interview}/{key}
GET/PATCH    workflow-rules             # {rules: {"email_offer": "offer_invited", ...}}
GET/POST     brands, interviewers
GET/PATCH/DELETE brands/{id}, interviewers/{id}

# Bài test, tin tuyển dụng
GET  tests/{id}/export
POST tests/import                       # {package}
POST tests/{id}/sections/reorder        # {order: [section_id, ...]}
POST sections/{id}/questions/reorder    # {order: [question_id, ...]}
GET  job-templates
POST jobs/from-template                 # {key, title?, test_id?}

# Thống kê, vận hành
GET  dashboard
GET  audit-log
POST operations/smtp-test               # {to}
POST operations/imap-test
POST operations/imap-scan               # {dry_run, since, include_seen, max_messages}
```

## Ví dụ curl

### Health

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
  "https://your-domain.com/path/api/agent.php?path=health"
```

### Danh sách bài test

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
  "https://your-domain.com/path/api/agent.php?path=tests"
```

### Chi tiết bài test có phần + câu hỏi

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
  "https://your-domain.com/path/api/agent.php?path=tests/5&expand=1"
```

### Tìm ứng viên tiềm năng

```bash
curl -X POST \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"statuses":["reviewing","interview_invited"],"sort":"priority"}' \
  "https://your-domain.com/path/api/agent.php?path=profiles/search"
```

### Tạo lịch phỏng vấn

```bash
curl -X POST \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"profile_id":5,"scheduled_at":"2026-07-20 14:00:00","location":"Văn phòng","meeting_link":"","interviewer":"HR team","status":"scheduled"}' \
  "https://your-domain.com/path/api/agent.php?path=interviews"
```

Thêm `"send_email":true` trong body để gửi email mời PV ngay khi tạo lịch.

### Gửi email mời phỏng vấn (profile)

```bash
curl -X POST \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"template_type":"interview","scheduled_at":"2026-07-20 14:00:00","meeting_link":"https://meet.google.com/xxx"}' \
  "https://your-domain.com/path/api/agent.php?path=profiles/15/email"
```

### Upload file đính kèm ứng viên

```bash
curl -X POST \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -F "file=@/path/to/cv.pdf" \
  -F "kind=cv" \
  -F "is_primary_cv=1" \
  "https://your-domain.com/path/api/agent.php?path=profiles/15/attachments"
```

Field `file` (hoặc `cv_file`, `attachment`). `kind`: `cv`, `portfolio`, `image`, `test`, `document`, `other`. Khi `is_primary_cv=1` và `kind=cv`, API cập nhật `profile.cv_link`.

Định dạng: PDF, DOC, DOCX, PNG, JPG, JPEG, WEBP. Giới hạn mặc định 10MB/file (`settings.profile_upload_max_mb`).

### Tải file đính kèm

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
  -o cv.pdf \
  "https://your-domain.com/path/api/agent.php?path=profiles/15/attachments/12"
```

## Prompt ngắn cho agent ngoài

```text
Bạn đang điều khiển SlimATS qua REST API.
Base URL: https://your-domain.com/path/api/agent.php
Authorization: Bearer YOUR_API_KEY

Khi cần dữ liệu thật, hãy gọi API thay vì suy đoán.
Ưu tiên: health, meta, profiles, profiles/search, profiles/{id}/attachments, tests, tests/{id}?expand=1, interviews, jobs, settings.
Prompt user đầy đủ: examples.md
```

# Thử nghiệm & Nghiên cứu: Claude Code — Agent Teams

> **Người thực hiện:** Vũ Đăng Khoa · **Ngày:** 09/02/2026 · **Phiên bản:** Claude Code v2.1.37 · **Gói:** Pro $20/tháng

---

## 1. Claude Code là gì?

Công cụ AI coding chạy trong **Terminal**, đọc/ghi file trực tiếp, chạy lệnh, tích hợp git — hoạt động như một lập trình viên thực thụ trong dự án.

## 2. So sánh Opus 4.5 vs Opus 4.6

| Tiêu chí | Opus 4.5 | Opus 4.6 _(đang dùng)_ |
|---|---|---|
| Context window | 200K tokens | **1M tokens** (gấp 5 lần) |
| Tốc độ | Chậm hơn | **Nhanh hơn đáng kể** |
| Coding | Tốt | **Vượt trội** — benchmark SWE-bench cao nhất |
| Agent Teams | Chưa hỗ trợ tốt | **Tối ưu cho multi-agent** |
| Chi phí/token | Cao hơn | Thấp hơn ~30% |
| Khuyến nghị | Không nên dùng nữa | **Dùng cho production** |

## 3. Agent Teams — Đội kỹ sư AI song song

### Cơ chế hoạt động

```
Lead (bạn) ──┬── Frontend Engineer ──→ HTML, CSS, assets
              ├── Backend Engineer  ──→ JS/TS, APIs, logic
              ├── DevOps Engineer   ──→ Docker, nginx, CI/CD
              └── QA Engineer       ──→ Tests, chất lượng
        (+ Code Reviewer & Security Reviewer theo yêu cầu)
```

- Mỗi agent là **1 instance Claude riêng**, chạy song song trong cùng project
- Lead **chỉ điều phối** (Delegate Mode), không tự code
- Mỗi agent **chỉ sửa file mình sở hữu** → không xung đột

### Thách thức & Giải pháp đã thiết kế

| Thách thức | Giải pháp |
|---|---|
| Teammates biến mất khi hết session | **Persistent Team** — role định nghĩa vĩnh viễn trong `.claude/agents/` |
| Không thể `--resume` teammates | Skill `/team-resume` — tạo prompt nối tiếp với đầy đủ context |
| Teammates code chồng chéo | **Shared Contract** + phân quyền file rõ ràng |
| Không kiểm soát chất lượng | **Hooks** tự động chặn nếu code lỗi hoặc task trống |

### Kết quả demo thực tế

Đã thử nghiệm 2 website demo với Agent Teams:

| Chỉ số | Demo A | Demo B |
|---|---|---|
| Thời gian AI xử lý | 1m 19s | 3m 53s |
| Tổng code tạo ra | 263 dòng | 522 dòng |
| File ownership (không xung đột) | 100% | 100% |
| Docker build & chạy thành công | ✓ | ✓ |

## 4. Cấu trúc framework đã xây dựng

```
.claude/
├── agents/          ← 6 role definitions (vĩnh viễn trong repo)
├── skills/          ← 6 workflows (sprint-plan, team-kickoff, team-resume...)
├── hooks/           ← 2 quality gates (tự kiểm tra trước khi dừng)
└── settings.json    ← Cấu hình hooks & biến môi trường
```

## 5. Đề xuất

| Hành động | Lý do |
|---|---|
| **Adopt Claude Code** cho team | Tăng tốc phát triển, hỗ trợ debug, review code |
| **Dùng Agent Teams** cho dự án lớn | Chia nhỏ task, chạy song song, giảm thời gian |
| **Áp dụng framework Persistent Team** | Đảm bảo tính liên tục qua nhiều session |
| Nâng lên **Max $100/tháng** nếu dùng nhiều | Pro $20 bị giới hạn token/ngày, Max không giới hạn |

---

_Báo cáo chi tiết kèm sơ đồ tương tác: xem file `BaoCao_Agent_Teams.html`_

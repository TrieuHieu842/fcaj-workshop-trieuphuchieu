# Tài liệu Mô tả Chi tiết Hệ thống Báo cáo FCAJ (Hugo + Learn Theme)

Tài liệu này mô tả toàn bộ **kiến trúc hệ thống**, **cách tổ chức thư mục**, **cấu hình vận hành** và **quy trình sử dụng** được trích xuất từ mẫu chuẩn `thienluhoan/fcj-workshop-template` và triển khai vào repository `fcaj-workshop-trieuphuchieu`.

Mọi **thiết kế & nội dung cá nhân của tác giả mẫu** (IoT Weather Platform, S3 VPC Endpoints, EKS Pod Identity, GenAI App-DB Modernization, thông tin cá nhân mẫu, mã Google Analytics cũ và hơn 100 ảnh minh họa mẫu) đã được **loại bỏ hoàn toàn** để tránh rủi ro đạo văn (`0 điểm Proposal/Workshop`) và giữ repo sạch cho dự án riêng của bạn.

---

## 1. Tổng quan Kiến trúc Hệ thống

Hệ thống báo cáo sử dụng mô hình **Static Site Generator (SSG)** gồm 4 lớp:

1. **Engine dựng trang:** [Hugo](https://gohugo.io/) (`extended`), biên dịch các file Markdown (`.md`) trong `content/` thành website tĩnh HTML/CSS/JS trong `public/`.
2. **Giao diện (Theme):** `themes/hugo-theme-learn` kết hợp với biến thể màu FCAJ `themeVariant = "workshop"` (`static/css/theme-workshop.css`).
3. **Lớp ghi đè & mở rộng (`layouts/`):** Tùy biến logo AWS, footer, shortcodes (`tabs`, `tab`, `ghcontributors`) và hook xử lý đường dẫn ảnh (`render-image.html`).
4. **Tự động hóa CI/CD (`.github/workflows/hugo.yml`):** Khi `push` lên nhánh `main`, GitHub Actions tự động build site bằng Hugo `0.134.3` và đẩy kết quả `./public` sang nhánh `gh-pages` để xuất bản lên GitHub Pages.

---

## 2. Phân tách: Thành phần Hệ thống vs. Nội dung Cá nhân

### 2.1. Thành phần hệ thống đã triển khai vào Repo

| Đường dẫn | Vai trò hệ thống | Ghi chú kỹ thuật |
| :--- | :--- | :--- |
| `config.toml` | Cấu hình trung tâm Hugo | Đặt `baseURL = "https://trieuhieu842.github.io/fcaj-workshop-trieuphuchieu/"`, bật song ngữ `en`/`vi`, shortcut AWS Study Group, `unsafe = true`. Bạn cần tự điền `author`. |
| `.github/workflows/hugo.yml` | Pipeline CI/CD GitHub Actions | Tự động build (`hugo --minify`) và deploy `./public` lên nhánh `gh-pages` khi push `main`. |
| `.gitignore` | Loại trừ file build tạm | Chặn `public/*`, `.hugo_build.lock`, `.DS_Store` bị commit nhầm. |
| `archetypes/default.md` | Mẫu frontmatter mặc định | Dùng khi tạo trang mới bằng lệnh `hugo new`. |
| `themes/hugo-theme-learn/` | Bộ theme Hugo Learn đầy đủ | Cung cấp layout sidebar, tìm kiếm client-side (`JSON` output), chuyển đổi ngôn ngữ, nút Next/Prev. |
| `layouts/partials/logo.html` | Logo AWS trên đầu sidebar | Đã nâng cấp `href="{{ "/" \| relLangURL }}"` để click logo về đúng trang chủ theo ngôn ngữ trên GitHub Pages subpath. |
| `layouts/partials/menu-footer.html` | Chân trang sidebar | Hiển thị ngày cập nhật tự động (`now.Format`) và liên kết cộng đồng First Cloud AI Journey. |
| `layouts/partials/custom-footer.html` | Hook chân trang tùy chỉnh | Đã gỡ bỏ mã Google Analytics cá nhân cũ (`UA-158079754-2`) của tác giả mẫu. |
| `layouts/shortcodes/tabs.html`, `tab.html` | Shortcode tạo tab code/nội dung | Cho phép hiển thị nhiều tab (ví dụ: Console / AWS CLI / CloudFormation). |
| `layouts/shortcodes/ghcontributors.html` | Shortcode hiển thị contributor GitHub | Đã sửa `getJSON` (bị gỡ từ Hugo 0.141+) sang `resources.GetRemote` + `transform.Unmarshal` để chạy được cả trên Hugo `0.169.0` local và `0.134.3` trên CI. |
| `layouts/_default/_markup/render-image.html` | Hook render ảnh Markdown | Tự động chạy `relURL` cho đường dẫn bắt đầu bằng `/images/...` để ảnh không bị lỗi 404 khi host dưới subpath `/fcaj-workshop-trieuphuchieu/`. |
| `static/AWS_Logo.svg`, `static/css/`, `static/fonts/`, `static/images/favicon*.png` | Tài nguyên giao diện hệ thống | Giữ nguyên CSS/Font/Favicon chuẩn của FCAJ Workshop. |
| `static/images/avatar.png` | Ảnh đại diện giữ chỗ (placeholder) | Tránh vỡ ảnh trang chủ khi chưa tải ảnh thật; cần thay bằng ảnh của bạn. |

### 2.2. Những cải tiến so với Template gốc (`thienluhoan/fcj-workshop-template`)

1. **Tương thích Hugo đa phiên bản:** Sửa `layouts/shortcodes/ghcontributors.html` để build thành công trên Hugo `v0.169.0` cài sẵn trên máy Windows của bạn mà vẫn giữ tương thích với `0.134.3` trên GitHub Actions.
2. **Sửa lỗi thứ tự sidebar Worklog:** Template gốc đặt `weight: 1` cho Tuần 1–9 và `weight: 2` cho Tuần 10–12 (dễ lệch thứ tự nếu thêm trang). Hệ thống hiện tại chuẩn hóa `weight: 1` → `weight: 12` cho `1.1-Week1` → `1.12-Week12`.
3. **Khớp đủ số lượng Event tối thiểu:** Template gốc chỉ có `4.1-Event1` và `4.2-Event2`. Hệ thống đã bổ sung sẵn `4.3-Event3` để khớp quy định **tối thiểu 3 Events** của FCAJ.
4. **Tái cấu trúc `content/5-Workshop/` bám sát Barem chấm điểm:** Thay vì giữ các thư mục riêng của bài lab S3 VPC Endpoint mẫu, mục 5 được chia thành 7 phần chuẩn hóa cho mọi đề tài:
   - `5.1-Workshop-overview` (Tổng quan, Sơ đồ tự vẽ, Data Flow, Well-Architected)
   - `5.2-Prerequisite` (Điều kiện tiên quyết & IAM Least Privilege)
   - `5.3-Implementation` (Hướng dẫn từng bước Reproducible)
   - `5.4-Testing-Monitoring` (CloudWatch Logs, Metrics, Dashboard, Alarms/SNS & Testing Matrix)
   - `5.5-Cost-Optimization` (Pricing Calculator, Cost Explorer & Tối ưu chi phí)
   - `5.6-Demo` (Video Demo End-to-End / Production Link)
   - `5.7-Cleanup` (Dọn dẹp tài nguyên triệt để theo thứ tự ngược phụ thuộc)
5. **Bảo toàn dữ liệu cũ của bạn:** Nội dung Worklog Tuần 1 (Day 1–4) và Tuần 2 (Day 1) từ các file `week1_vi.md`, `week2_vi.md` trước đây đã được chuyển đổi nguyên vẹn sang chuẩn `_index.vi.md` và `_index.md` trong `content/1-Worklog/`.

---

## 3. Cấu trúc Thư mục Hiện tại

```text
fcaj-workshop-trieuphuchieu/
├── .github/workflows/hugo.yml      # GitHub Actions build & deploy gh-pages
├── archetypes/default.md           # Frontmatter mặc định
├── config.toml                     # Cấu hình Hugo & ngôn ngữ EN/VI
├── SYSTEM_GUIDE.md                 # Tài liệu hệ thống này (Hugo bỏ qua khi build)
├── layouts/
│   ├── _default/_markup/render-image.html
│   ├── partials/{custom-footer,logo,menu-footer}.html
│   └── shortcodes/{ghcontributors,tab,tabs}.html
├── themes/hugo-theme-learn/        # Theme nền
├── static/
│   ├── css/{theme-mine,theme-workshop}.css
│   ├── fonts/
│   ├── attachments/                # Nơi đặt file PDF Pricing Calculator, template...
│   ├── videos/                     # Video dự phòng nếu cần
│   └── images/
│       ├── avatar.png              # Thay bằng ảnh chân dung của bạn
│       ├── favicon*.png
│       ├── 2-Proposal/             # Đặt architecture.png của Proposal
│       ├── 3-BlogsPosted/          # Đặt ảnh minh chứng blog-1.png .. blog-3.png
│       ├── 5-Workshop/             # Đặt toàn bộ screenshot & diagram Workshop
│       ├── architecture/           # Lưu file .drawio / diagram gốc nếu muốn
│       ├── aws/                    # Ảnh chụp màn hình AWS bổ sung
│       ├── events/                 # Đặt ảnh check-in rõ mặt event-1.jpg .. event-3.jpg
│       └── worklog/                # Ảnh minh họa Worklog (nếu có)
└── content/
    ├── _index.md / _index.vi.md                    # Trang chủ & Thông tin sinh viên
    ├── 1-Worklog/                                  # 1.1-Week1 .. 1.12-Week12
    ├── 2-Proposal/_index.md / _index.vi.md         # Đề xuất giải pháp & dự toán
    ├── 3-BlogsPosted/                              # 3.1-Blog1 .. 3.3-Blog3
    ├── 4-EventParticipated/                        # 4.1-Event1 .. 4.3-Event3
    ├── 5-Workshop/                                 # 5.1 .. 5.7 (Toàn bộ Workshop kỹ thuật)
    ├── 6-Self-evaluation/_index.md / _index.vi.md  # Tự đánh giá
    └── 7-Feedback/_index.md / _index.vi.md         # Chia sẻ & góp ý
```

---

## 4. Quy ước Bắt buộc của Hugo Learn (Không sửa sai quy tắc)

### 4.1. Quy tắc đặt tên file Song ngữ
Trong mỗi thư mục dưới `content/`, luôn phải tồn tại đúng **cặp 2 file**:
- `_index.md` → Hiển thị khi người xem chọn ngôn ngữ **English**.
- `_index.vi.md` → Hiển thị khi người xem chọn ngôn ngữ **Tiếng Việt**.

> **Lưu ý:** Không đặt tên tự do kiểu `week1_vi.md` hay `proposal.md` bên trong các thư mục chương, vì Hugo Learn dùng `_index.md` và `_index.vi.md` để tạo cây menu sidebar và liên kết nút chuyển đổi ngôn ngữ tương ứng giữa 2 bản.

### 4.2. Cấu trúc YAML Frontmatter đầu mỗi file
Mọi file `_index.md` / `_index.vi.md` đều bắt đầu bằng khối `---`:

```yaml
---
title: "Tiêu đề hiển thị trên menu & tab trình duyệt"
date: 2026-10-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---
```

- **`weight`**: Quyết định thứ tự sắp xếp trong sidebar (số nhỏ đứng trước).
- **`pre`**: Nhãn đánh số hiển thị trước tiêu đề ở menu trái (ví dụ `<b> 5.3. </b>`).
- **`chapter: false`**: Hiển thị trang nội dung bình thường (không bật màn hình bìa chapter giữa trang).

### 4.3. Quy tắc nhúng Ảnh, File đính kèm & Shortcodes
- **Ảnh:** Lưu file ảnh vào `static/images/<thư-mục>/ten-anh.png` và chèn trong Markdown bằng đường dẫn tính từ gốc `static`:
  ```markdown
  ![Mô tả ảnh](/images/5-Workshop/step-01-iam.png)
  ```
  *(Hook `render-image.html` đã xử lý tự động đường dẫn `/images/...` cho cả `localhost` và GitHub Pages).*
- **File đính kèm (PDF/YAML/JSON):** Lưu vào `static/attachments/ten-file.pdf` và trỏ link dạng `/fcaj-workshop-trieuphuchieu/attachments/ten-file.pdf` hoặc link tương đối.
- **Hộp thông báo (Notice):**
  ```markdown
  {{% notice info %}}
  Nội dung lưu ý quan trọng.
  {{% /notice %}}
  ```
  (Các loại hỗ trợ: `note`, `info`, `tip`, `warning`).
- **Tabs chuyển đổi (Console / CLI):**
  ```markdown
  {{< tabs >}}
  {{< tab name="AWS Console" >}}
  Hướng dẫn trên giao diện Console...
  {{< /tab >}}
  {{< tab name="AWS CLI" >}}
  aws sts get-caller-identity
  {{< /tab >}}
  {{< /tabs >}}
  ```

---

## 5. Hướng dẫn Vận hành Local & Deploy GitHub Pages

### 5.1. Xem trước trực tiếp trên máy (Local Preview)
Mở terminal tại thư mục gốc `d:\AWS\fcaj-workshop-trieuphuchieu` và chạy:

```powershell
hugo server -D
```
Sau đó mở trình duyệt tại `http://localhost:1313/fcaj-workshop-trieuphuchieu/`. Mọi thay đổi trong file `.md` sẽ tự động reload ngay lập tức.

Kiểm tra build production không lỗi trước khi push:

```powershell
hugo --minify
```
*(Nếu chạy lệnh này để kiểm tra thủ công, không cần commit thư mục `public/` vì `.gitignore` đã chặn và GitHub Actions sẽ tự build).*

### 5.2. Kích hoạt Tự động Deploy lên GitHub Pages
1. Điền email của bạn vào trường `author = "..."` trong `config.toml`.
2. Commit & push toàn bộ code lên nhánh `main` của GitHub (`origin`: `TrieuHieu842/fcaj-workshop-trieuphuchieu`).
3. Vào GitHub Repository → tab **Actions** → kiểm tra workflow **Deploy Hugo site to GitHub Pages** chạy xanh (`Success`) và tạo nhánh `gh-pages`.
4. Vào **Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `gh-pages` / `/ (root)` → nhấn **Save**.
5. Website báo cáo sẽ chạy tại: `https://trieuhieu842.github.io/fcaj-workshop-trieuphuchieu/`.

---

## 6. Danh mục Các việc cần điền từ `[TODO]` sang Bản hoàn chỉnh

| Mục | File cần điền (Song ngữ EN + VI) | Thư mục chứa ảnh / tài nguyên | Tiêu chí bắt buộc của FCAJ |
| :--- | :--- | :--- | :--- |
| **Trang chủ** | `content/_index.md` & `_index.vi.md` | `static/images/avatar.png` | Đủ 8–9 thông tin sinh viên + thời gian thực tập ≥ 3 tháng |
| **1. Worklog** | `content/1-Worklog/1.1-Week1/` → `1.12-Week12/` | `static/images/worklog/` | Đủ Tuần 1–12, rõ việc/ngày, kết quả, link References |
| **2. Proposal** | `content/2-Proposal/_index.md` & `_index.vi.md` | `static/images/2-Proposal/` | Có Architecture tự vẽ (draw.io), bảng Cost Calculator, rủi ro |
| **3. Blogs** | `content/3-BlogsPosted/3.1` → `3.3` | `static/images/3-BlogsPosted/` | Tối thiểu 3 bài đăng công khai lên AWS Study Group |
| **4. Events** | `content/4-EventParticipated/4.1` → `4.3` | `static/images/events/` | Tối thiểu 3 sự kiện, **ảnh check-in rõ mặt hợp lệ** |
| **5. Workshop** | `content/5-Workshop/5.1` → `5.7` | `static/images/5-Workshop/` | ≥ 3 dịch vụ AWS, Reproducible, CloudWatch, Cost Explorer, Demo, Clean-up |
| **6. Tự đánh giá** | `content/6-Self-evaluation/_index.md` & `_index.vi.md` | — | Tích đủ `✅` vào bảng đánh giá + nhận xét cụ thể |
| **7. Feedback** | `content/7-Feedback/_index.md` & `_index.vi.md` | — | Cảm nhận, mức độ hài lòng, đề xuất cải thiện |

🌿 Hệ thống Cấp phép Nhập khẩu Dược liệu - Bộ Y tế
> Phần mềm quản lý hồ sơ xin cấp phép nhập khẩu dược liệu dành cho doanh nghiệp, mô phỏng theo nghiệp vụ Cổng Dịch vụ công Bộ Y tế Việt Nam.
🔗 Demo Live: duoc-xanh-phe-duyet.lovable.app
---
📖 Giới thiệu
Dự án xây dựng hệ thống số hóa quy trình cấp phép nhập khẩu dược liệu giữa doanh nghiệp dược và Bộ Y tế. Doanh nghiệp có thể nộp hồ sơ online, theo dõi trạng thái duyệt, bổ sung khi được yêu cầu, và rút giấy phép đã cấp — thay thế hoàn toàn quy trình giấy tờ truyền thống.
Phiên bản hiện tại (v1) tập trung vào module Doanh nghiệp, được phát triển dựa trên Tài liệu đặc tả yêu cầu phần mềm (SRS) và Hồ sơ mời thầu (HSMT) thực tế của dự án.
---
✨ Tính năng chính
🔐 Xác thực & Phân quyền
Màn hình đăng nhập / đăng ký doanh nghiệp
Phân biệt vai trò Doanh nghiệp - Cán bộ Bộ Y tế
📋 Quản lý hồ sơ
Danh sách hồ sơ với tìm kiếm đa tiêu chí: Mã hồ sơ, Trạng thái, Ngày nộp, Ngày duyệt
Phân trang linh hoạt (10 / 20 / 50 dòng/trang)
5 trạng thái nghiệp vụ: `Bản nháp` → `Chờ phê duyệt` → `Đã phê duyệt` / `Không phê duyệt` / `Yêu cầu bổ sung`
📝 Tạo & Chỉnh sửa hồ sơ
Form nhập thông tin doanh nghiệp (Tên DN, Địa chỉ, Người đại diện, MST, SĐT, Email...)
Bảng động thêm/xóa danh sách dược liệu (Mã, Tên, Xuất xứ, Số lượng, Đơn vị tính)
Bảng động chọn cửa khẩu nhập khẩu
Upload Giấy phép kinh doanh & Tài liệu liên quan (validate JPG/PDF ≤ 2MB)
Lưu nháp hoặc nộp duyệt trực tiếp
⚙️ Hành động trên hồ sơ
Sửa (chỉ với hồ sơ Nháp / Yêu cầu bổ sung)
Xóa (không cho xóa hồ sơ đã duyệt/từ chối)
Rút giấy phép đã được phê duyệt
Cảnh báo dữ liệu chưa lưu khi rời khỏi form
✅ Validation chuyên nghiệp
Mandatory fields với thông báo lỗi tiếng Việt
Giới hạn ký tự (50 / 100 / 1000) theo từng trường
Validate định dạng SĐT, Email, Số lượng (số học)
Validate file (dung lượng, định dạng)
---
🛠️ Tech Stack
Layer	Công nghệ
Framework	TanStack Start v1 (React 19 + SSR)
Build Tool	Vite 7
Language	TypeScript (strict mode)
Styling	Tailwind CSS v4
UI Components	shadcn/ui + Radix UI
Routing	TanStack Router (file-based, type-safe)
Forms	React Hook Form + Zod
State	`useSyncExternalStore` (lightweight global store)
Icons	Lucide React
Notifications	Sonner
Deployment	Cloudflare Workers (Edge runtime)
---
🎨 Design System
Thiết kế bám sát phong cách Cổng Dịch vụ công Quốc gia:
🎨 Màu chủ đạo: Xanh navy `#1E40AF` (chuẩn Bộ Y tế)
📐 Layout: Header banner + Hotline bar + Footer thông tin liên hệ
🗂️ Bảng dữ liệu: Lưới có viền, header xanh, sọc xen kẽ
🏷️ Section header: Tab xanh đậm với chữ trắng
✨ Semantic tokens: Toàn bộ màu định nghĩa trong `src/styles.css` (HSL/oklch)
---
📂 Cấu trúc dự án
```
src/
├── routes/                    # File-based routing
│   ├── __root.tsx            # Root layout + providers
│   ├── index.tsx             # Trang đăng nhập
│   ├── orders.index.tsx      # Danh sách hồ sơ
│   ├── orders.new.tsx        # Tạo hồ sơ mới
│   └── orders.$orderId.tsx   # Sửa/xem chi tiết
├── components/
│   ├── SiteLayout.tsx        # Layout dùng chung
│   ├── OrderForm.tsx         # Form hồ sơ (tái sử dụng)
│   ├── ConfirmDialog.tsx     # Popup xác nhận
│   └── ui/                   # shadcn components
├── lib/
│   ├── mock-orders.ts        # Master data + mock orders
│   ├── order-schema.ts       # Zod schemas + validators
│   ├── orders-store.ts       # Global state (CRUD)
│   └── utils.ts
└── styles.css                # Design tokens + Tailwind
```
---
🚀 Chạy dự án local
```bash
# Cài dependencies
bun install

# Chạy dev server
bun dev

# Build production
bun run build

# Preview build
bun run preview
```
Mở trình duyệt tại `http://localhost:3000`
---
📸 Screenshots
> 📌 *Chụp các màn hình demo và paste vào đây sau khi clone repo về.*
Màn hình	Mô tả
🔐 Đăng nhập	Trang chào mừng + form đăng nhập DN
📋 Danh sách hồ sơ	Bảng + bộ lọc + phân trang
➕ Tạo hồ sơ mới	Form đa bảng + upload file
✏️ Sửa hồ sơ	Form có sẵn dữ liệu + actions
---
🧠 Điểm nổi bật về kỹ thuật
✅ Type-safe routing end-to-end với TanStack Router
✅ Form validation layered: Zod schema + RHF + UI hints
✅ Business rules trung tâm hóa (`isEditable`, `isDeletable`, `canWithdraw`)
✅ Navigation Blocker cảnh báo dữ liệu chưa lưu (`useBlocker`)
✅ SSR-ready cho SEO & first paint nhanh
✅ Responsive từ mobile (380px) đến desktop
✅ Vietnamese-first UX: ngôn ngữ, định dạng ngày, thông báo lỗi
---
🗺️ Roadmap
[ ] Module Cán bộ Bộ Y tế (duyệt/từ chối/yêu cầu bổ sung)
[ ] Tích hợp Backend thật (PostgreSQL + Auth + File Storage)
[ ] Import danh sách dược liệu/cửa khẩu từ Excel
[ ] Module Báo cáo nhập khẩu định kỳ
[ ] Chữ ký số (USB Token / Smart-CA)
[ ] Lịch sử thay đổi trạng thái hồ sơ
[ ] Notification realtime (Email + In-app)
---
👤 Tác giả
duongvb2003-hub - Business Analyst / Frontend Developer
📧 Email: (điền email của bạn)
💼 LinkedIn: (điền link LinkedIn)
🐱 GitHub: @duongvb2003-hub
---
📄 License
Dự án này được phát triển với mục đích học tập & demo portfolio, dựa trên tài liệu nghiệp vụ công khai của Bộ Y tế Việt Nam. Không sử dụng cho mục đích thương mại.
---
<p align="center">
  Built with ❤️ using <a href="https://lovable.dev">Lovable</a>
</p>

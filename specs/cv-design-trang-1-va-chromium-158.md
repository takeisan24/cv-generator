# [Small change] Sửa trang 1 trống của /cv-design + nâng @sparticuz/chromium lên ^158

Status: Approved (người dùng duyệt 30/11/2026)

## What's changing
MODIFIED: `@sparticuz/chromium` `^149.0.0` → `^158` (khớp `puppeteer-core` 25.19 nhắm Chrome 158). Route `src/app/api/cv/route.ts` dùng nó; không đổi code route.
MODIFIED: CSS in `/cv-design`: khối kinh nghiệm hiện `break-inside: avoid` cả khối nên khối dài bị đẩy sang trang 2, trang 1 trống một nửa. Chỉ giữ không ngắt ở phần tiêu đề + bullet đầu, cho phép ngắt giữa các bullet, mỗi `li` không ngắt. Cần xác minh giả thuyết bằng đo PDF trước khi sửa.

Kết quả xác minh: giả thuyết đúng một phần. Nguyên nhân chính là component `Section` (`cv-design/page.tsx`) có `cv-avoid-break`, nên cả mục "Kinh nghiệm" (và "Dự án", "Kỹ năng") là một khối không ngắt, bị đẩy hẳn sang trang 2. Đo trước khi sửa: trang 1 chỉ đầy 37% chiều cao. Cách sửa: `Section` có prop `splittable` cho mục dài; tiêu đề `break-after: avoid`; header khối kinh nghiệm dính với bullet đầu; mỗi `li` không ngắt.
REMOVED: không có.

## S1: What breaks if this delta regresses
1. Nâng chromium làm `/api/cv` không khởi động được Chromium trên Vercel (không kiểm được trên Windows/preview) → kiểm lại `/api/cv` và `/api/cv?type=design` trên production sau khi merge.
2. Sửa CSS làm `/cv` (bản ATS) đổi số trang hoặc bố cục → đo `/cv` trước/sau, phải vẫn 2 trang.
3. Sửa CSS làm `/cv-design` tăng số trang (mốc production: 3) hoặc cắt chữ giữa dòng, tiêu đề mồ côi cuối trang → đo và xem PDF.
4. Ảnh hưởng ngoài in: class chỉ nằm trong `@media print` nên màn hình không đổi.
5. Repo public: không ghi tên công ty/khách hàng.

## S3: Integration
- `src/app/globals.css` (@media print), `src/app/cv-design/page.tsx`, `src/app/cv/*` (dùng chung `cv-avoid-break`?), route `/api/cv`, build Vercel.

## S6: Kịch bản kiểm
1. `npx tsc --noEmit`, `npm run lint`, `npm run build` sạch.
2. Đo trang bằng puppeteer-core + Chrome máy: trước `/cv`=2, `/cv-design`=3 (mốc production); sau: `/cv`=2, `/cv-design` không quá 3 và trang 1 không còn trống một nửa (xem PDF).
3. Production sau merge: `/api/cv` và `/api/cv?type=design` trả PDF.

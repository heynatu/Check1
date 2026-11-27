# TinHocVui — Website thực hành Tin học Tiểu học

Ứng dụng React 18 + TypeScript + Vite + Tailwind CSS 3 cho học sinh lớp 3, 4 và 5. Chạy hoàn toàn ở trình duyệt, lưu thành tích bằng `localStorage`, không cần cơ sở dữ liệu hoặc tài khoản.

## Điều kiện

- Node.js **24.x** và npm đi kèm.
- Git, tài khoản GitHub và Vercel để xuất bản.
- Chuột và bàn phím vật lý khi thực hành thao tác.

## Chạy trên máy

Giải nén bộ phát hành, mở terminal **ngay trong thư mục chứa `package.json` và `src/`**, rồi chạy:

```bash
node --version
npm ci
npm run check:source
npm test
npm run build
npm run dev
```

Vào `http://localhost:5173`. Chạy `npm run preview` để xem bản production tại `http://localhost:4173` sau khi build.

## Danh mục chức năng

- **Lớp 3:** năm thao tác chuột; luyện gõ QWERTY mười ngón, số, Shift và câu ngắn.
- **Lớp 4:** Telex/VNI với bộ chuyển đổi mô phỏng; mô phỏng tệp/thư mục; tình huống an toàn mạng.
- **Lớp 5:** soạn thảo và định dạng; phím tắt; mê cung 5×5 với khối lệnh; đua tên lửa bằng gõ nhanh.
- **Dùng chung:** bản đồ bài học, hình SVG nội bộ, phản hồi âm thanh Web Audio, sao/huy hiệu và nút xóa tiến độ/đổi học sinh.

## Tạo GitHub repository tên TinHocVui

1. Trên GitHub, tạo repository **TinHocVui** (không khởi tạo thêm README nếu repository trống).
2. Mở terminal ở **thư mục gốc mã nguồn**. Xác nhận cả `package.json`, `src` và `scripts` đều có mặt ngay trong đó.
3. Chạy lệnh sau, thay `GITHUB_USERNAME` bằng tên tài khoản của bạn:

```bash
git init
git branch -M main
git add -A
git status
git commit -m "Initial release: TinHocVui"
git remote add origin https://github.com/GITHUB_USERNAME/TinHocVui.git
git push -u origin main
```

Nếu cập nhật repository có sẵn, sao chép **toàn bộ nội dung bên trong** ZIP vào thư mục clone hiện tại (giữ `.git`), sau đó chạy `git add -A`, `git commit -m "Release TinHocVui"`, `git push origin main`.

**Không** upload riêng `package.json` hoặc những file lẻ. Không đặt toàn bộ ứng dụng vào một thư mục con không được chọn làm Root Directory. Tại GitHub, `src`, `scripts`, `package.json`, `vercel.json` và `.github` phải nằm **cùng cấp** ở root repository.

## Deploy Vercel

1. Chọn **Add New → Project** trên Vercel và import repository `TinHocVui`.
2. **Root Directory:** root repository (`./`).
3. **Framework Preset:** Vite.
4. **Node.js Version:** 24.x.
5. **Install Command:** `npm ci`; **Build Command:** `npm run build`; **Output Directory:** `dist`.
6. Không cần environment variables. Nhấn **Deploy**.

`vercel.json` đã cấu hình rewrite SPA về `index.html` để React Router hoạt động khi tải lại URL con. Khi cập nhật, push commit mới lên `main` để kích hoạt build và deploy tự động.

## Kiểm tra trước khi cho học sinh sử dụng

1. Mở trang chủ và chọn đủ ba lớp.
2. Vào từng module, thử hoàn thành một bài và quan sát sao/huy hiệu.
3. Tải lại trang bài học đang mở; bảo đảm không có 404.
4. Thử chuột phải, nháy đúp, kéo thả bằng chuột thật.
5. Thử Shift đúng tay, Space và gõ tiếng Việt theo kiểu hệ thống thực tế.
6. Thử nút bật/tắt âm thanh và đổi học sinh, sau đó tải lại để kiểm tra tiến độ.

### Lưu ý

- Dữ liệu lưu **theo từng trình duyệt/máy**, không tự đồng bộ sang máy khác.
- Nội dung Telex/VNI là bộ chuyển đổi phục vụ luyện tập, không thay thế đầy đủ bộ gõ của hệ điều hành.
- Ứng dụng có kiểm tra phím học sinh gõ, nhưng giáo viên vẫn cần quan sát việc sử dụng đúng ngón tay.
- GitHub Actions tại `.github/workflows/ci.yml` chạy kiểm tra cấu trúc, bộ test và build trên Node 24.
- Tài liệu kiểm tra và kế hoạch chi tiết nằm trong `docs/`.

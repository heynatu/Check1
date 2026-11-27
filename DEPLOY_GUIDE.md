# Hướng dẫn triển khai TinHocVui

Đọc `README.md` tại root repository. Trước khi push, chạy `npm run check:source && npm test && npm run build` trên Node 24. Push nguyên cây file bằng Git. Trên Vercel chọn Root Directory `./`, framework Vite, Node 24, lệnh cài `npm ci`, lệnh build `npm run build`, output `dist`. Xem trạng thái GitHub Actions để xác nhận commit mới được kiểm thử.

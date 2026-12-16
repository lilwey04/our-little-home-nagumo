# Our Little Home – Nagumo Life Simulator

## Chạy game
1. Cài Node.js 18+.
2. Giải nén project, mở terminal tại thư mục dự án.
3. Chạy `npm install`.
4. Chạy `npm run dev`, mở địa chỉ Vite in ra.

## Build
- `npm run build`
- `npm run preview`

## Nhân vật 3D
Game có nhân vật mẫu tự dựng để chạy ngay khi chưa có model.
Để thay bằng model riêng, đặt:
- `public/models/player.glb`
- `public/models/nagumo.glb`

GLB nên có rig humanoid; animation đầu tiên trong file sẽ được phát tự động.
Tên xương tương thích tốt nhất với Mixamo/VRoid/Blender humanoid.

## Tính năng đã ráp
- Nhà 5 khu vực, camera theo nhân vật, joystick cảm ứng, chạy nhanh và xoay camera.
- Nagumo tự đi theo người chơi, trò chuyện theo khu vực.
- Nấu ăn, tăng tình cảm/tiền, chăm mèo, đổi trang phục, chuyển phòng.
- Lưu tiến trình bằng localStorage.
- PWA manifest và service worker cơ bản.

Lưu ý: đây là bản nền chơi được. Muốn có model anime chi tiết, cần thêm hai file GLB; source không thể tự sinh model nhân vật từ tên file.

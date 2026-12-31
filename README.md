# Web app của Hoàng Boss

**Đây là nơi chính của trang chủ Hoàng Boss và các web app:** https://hoangboss.com/ . Đẩy file lên nhánh main là trang tự đổi theo, khoảng một phút. chat60 và Quản trị thuộc phía Cloudflare (chat60.vn).

| Trang | File | Link |
|---|---|---|
| Trang chủ Hoàng Boss | [index.html](index.html) | https://hoangboss.com/ |
| TCX (bảng vàng) | [tcx.html](tcx.html) | https://hoangboss.com/tcx.html |
| remiX | [remix.html](remix.html) | https://hoangboss.com/remix.html |
| videX | [video.html](video.html) | https://hoangboss.com/video.html |
| cameraX | [camera.html](camera.html) | https://hoangboss.com/camera.html |

Bản sao để cất, không phải nơi chính: chat60.html, quantri.html, và thư mục [WEB APP](WEB%20APP) chép từ TCX_MaNguon/WEB APP trên Mac ngày 31/12/2026.

Các file .png là icon, .webmanifest là file cài đặt khi thêm vào Màn hình chính.

Icon remiX, videX, cameraX trong kho này màu xanh K1 (`#2F8F42`). Web thật trên Cloudflare vẫn dùng icon vàng. Bản vàng cũ nằm ở commit 83f7516.

Trang chủ ở đây chỉ hiện TCX vàng, remiX, videX, cameraX. File chat60, Quản trị vẫn còn.

TCX chỉ còn một trang tcx.html là bảng vàng (Boss 31/12). TCX trắng cũ nằm ở commit 3d74497. Đừng xoá dòng `const CFG={…}` đầu tcx.html: app TCX trên Mac, Android đọc dòng đó để biết sổ khách nằm ở đâu. Link cũ tcx2.html được 404.html chuyển sang tcx.html.

Đường dẫn trong các trang phải là tương đối (tcx.html, ./), không dùng /tcx hay /. Riêng 404.html dùng đường dẫn tuyệt đối.

Trang chủ dùng tông đen trắng theo ảnh đại diện Hoàng Boss (31/12); bản xanh cũ ở commit aee56ed. Icon TCX lấy từ app trên macOS (tcxmac-*.png). remiX, videX, cameraX hiện trắng đen nhờ CSS, file icon vẫn màu xanh. Icon TCX ở trang chủ là tcxden-192.png (trắng đen), trong trang TCX vẫn là icon xanh macOS.

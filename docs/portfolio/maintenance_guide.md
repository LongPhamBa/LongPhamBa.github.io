# Bảo trì Portfolio V2

## Chỉnh hồ sơ

- **data/authors/me.yaml** chứa tên, dòng giới thiệu, bio tiếng Anh và hai kênh liên hệ. CV và trang chủ cùng đọc các liên kết này. Thay ảnh PNG tại assets/media/authors/me.png bằng ảnh đã duyệt, bỏ metadata cá nhân rồi kiểm tra vùng cắt hình tròn.
- **data/background.yaml** lưu thời gian học, nhóm nghiên cứu, thực tập, CPA, giải thưởng và kỹ năng. Sửa một lần cho cả CV và trang chủ. Chỉ CV hiển thị CPA.
- **content/_index.md** sắp thứ tự các block. Giữ design.background.gradient_mesh.enable của profile và màu indigo, teal trong config/_default/params.yaml để duy trì nền Academic CV. Không phủ nền đặc lên intro.
- **content/research.md** chứa nội dung, tiêu đề ngắn và slug dự án của ba hướng. Giữ id khi đổi tên để bảo toàn liên kết từ trang chủ. **content/cv.md** lưu các slug đưa vào CV. Chỉ thêm liên kết tải PDF sau khi có bản dành cho công chúng đã duyệt trong static/uploads.
- **layouts/_partials/hbx/blocks** chứa block riêng. **layouts/_partials/views/portfolio.html** dùng chung cho danh sách nổi bật và gallery. **layouts/projects/single.html** hiển thị chi tiết, **layouts/profile/single.html** hiển thị Research và CV. CSS dùng chung ở assets/portfolio.css. Không sửa Hugo module cache.

## Dự án, hình ảnh và kết quả

1. Tạo thư mục content/projects/ten-ngan, sao chép [mẫu](project_template.md) thành index.md. Giữ draft khi đang viết. Thêm date dạng YYYY-MM-DD cho ngày biên soạn. Thời gian của dự án ghi riêng khi có căn cứ.
2. Dùng đúng category trong content/projects/_index.md, gồm Research & Robotics, Engineering Projects hoặc Resources. area cho biết lĩnh vực và status cho biết tình trạng. weight nhỏ hiển thị trước. featured true đưa bài lên trang chủ. Giữ khoảng bốn bài nổi bật.
3. Với dự án mới chỉ có mô tả, để sources rỗng và bỏ thumbnail. Khi đã có nguồn công khai, thêm từng phần tử có label và url. Ví dụ dưới đây minh họa dự án điều hướng.

```yaml
thumbnail: scene.webp
thumb_alt: Three-wheeled robot in the navigation arena
credit: MuJoCo · Initial state of the navigation arena.
sources:
  - label: Code
    url: https://github.com/LongPhamBa/VLA_Project_01
```

4. Đặt hình 16:9 cùng index.md. Dùng WebP cho cảnh mô phỏng, SVG cho đồ thị. Đặt mô tả và nguồn. Với figure.svg, thêm alt và caption. Để chèn đồ thị thứ hai bên dưới ảnh chính, dùng {{< evidence >}} trong bài. Chỉ thêm Demo khi URL hoạt động và được phép công khai. Nếu lưu video trong bundle, thêm shortcode dùng video controls, playsinline, preload="none", poster và phụ đề khi cần. Không tự phát.
5. Để cập nhật thí nghiệm, xác định đầu vào, điều kiện đo, phiên bản mã nguồn, vai trò cá nhân và giới hạn. Thêm dữ liệu hoặc hình được phép chia sẻ cùng chú thích. Cập nhật status và summary khi có bằng chứng mới. SO101 dùng trace.json với bước 0,05 giây, tọa độ mm và tên pha. Khi đổi cách lấy mẫu, sửa cả layouts/_shortcodes/trace.html và biểu đồ.
6. Bỏ draft khi đã kiểm tra quyền công khai, cập nhật mục lục và build lại. Nếu thêm bài báo sau này, tạo content/publications/slug/index.md với tác giả đúng thứ tự, ngày, loại bài, nơi công bố và DOI hoặc preprint. Dùng collection view citation với folders [publications]. Chỉ thêm menu trong config/_default/menus.yaml khi có bài thực.

## Windows, build và preview

Hugo Extended 0.162.1, Node 22, Go và pnpm 10.14.0 được dùng cho bản này. hugoblox.yaml và .github/workflows/build.yml phải thống nhất. Khi build lại sau đổi tên hoặc bỏ bài, dừng preview rồi chuyển public và static/pagefind cũ ra nơi sao lưu ngoài nguồn. Đó là hai thư mục sinh tự động. Không đưa chúng vào Git.

```powershell
Set-Location -LiteralPath 'D:\LongPhamBa.github.io'
pnpm.cmd install --frozen-lockfile
hugo --minify --baseURL 'https://longphamba.github.io/'
pnpm.cmd run pagefind
New-Item -ItemType Directory -Force static/pagefind
Copy-Item public/pagefind/* static/pagefind -Recurse -Force
hugo server --renderToMemory --disableFastRender --port 1313 --baseURL http://localhost:1313/
```

Mở http://localhost:1313/. Nếu đã có server chạy thì không khởi động thêm. Dùng Ctrl+C trong terminal đã chạy Hugo. Với server chạy ẩn, xác định PID bằng Get-NetTCPConnection -LocalPort 1313 -State Listen, kiểm tra đường dẫn và tham số bằng Get-CimInstance Win32_Process, rồi chỉ dừng đúng tiến trình bằng Stop-Process -Id với PID đó. Sau khi đổi nội dung, làm mới bản sao Pagefind để tìm kiếm phản ánh bản mới.

## GitHub Pages

Kiểm tra git status, git diff và danh sách tệp chưa theo dõi. Chỉ thêm nội dung đã duyệt, kiểm tra git diff --cached trước khi commit. Cấu hình Pages dùng GitHub Actions và host github-pages. Sau khi chủ website duyệt, push lên main sẽ kích hoạt deploy.yml. Theo dõi build.yml và trang Actions, sau đó kiểm tra trang chủ, các dự án và tìm kiếm trên tên miền thật.

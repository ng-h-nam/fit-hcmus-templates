# Bài trình bày Beamer

`main.tex` là entry point độc lập của slide. Thông tin trang bìa được khai báo
tập trung ở đầu tệp; nội dung các phần nằm trong `sections/`. Các mục
`[CẦN BỔ SUNG: ...]` và địa chỉ liên hệ là placeholder cần thay trước khi
trình bày.

## Overleaf

Có thể tải riêng thư mục `slides/` thành ZIP rồi tạo project mới từ ZIP trên
Overleaf. Chọn `main.tex` làm **Main document**, chọn **pdfLaTeX** và biên
dịch. Logo đã được sao chép vào `Resources/HCMUSlogo.jpg`; ảnh minh họa chưa
cần có vì template tự hiện khung giữ chỗ.

## VS Code và LaTeX Workshop

Mở thư mục gốc repository trong VS Code, sau đó mở `slides/main.tex` và chạy
**LaTeX Workshop: Build LaTeX project**. Mở `report/main.tex` để build báo cáo;
cấu hình workspace không khóa root vào riêng một tài liệu. Cả hai recipe dùng
`latexmk` và lưu đầu ra vào thư mục `build/` tương ứng với tệp nguồn.

Có thể biên dịch từ thư mục `slides/` bằng:

```text
latexmk -pdf main.tex
```

Để dùng XeLaTeX hoặc LuaLaTeX, chọn engine tương ứng trong Overleaf hoặc tạo
recipe phù hợp trong LaTeX Workshop. Preamble dùng `fontspec` và `babel` cho
các Unicode engine.

## Tùy chỉnh

- Sửa các macro `\tenmonhoc`, `\mamh`, `\tendetai`, `\tendetaiNgan`,
  `\tenSVngan`, `\ngaythang`, `\danhsachsv` và `\danhsachgv` ở đầu `main.tex`.
- Logo chỉ xuất hiện trên trang bìa. Footer hiển thị tên sinh viên trình bày,
  tên môn học, ngày tháng và số trang.
- Thay nội dung placeholder trong từng tệp `sections/`.
- Thêm ảnh vào `Resources/images/` theo tên dùng trong slide hoặc sửa đường
  dẫn tương ứng; ảnh không có sẵn sẽ hiện khung giữ chỗ.
- Thêm nguồn vào `references.bib`, trích dẫn bằng `\cite{...}` và biên dịch
  qua `latexmk` để cập nhật BibTeX.

Các bảng, sơ đồ và hình mẫu được giới hạn theo chiều rộng/chiều cao vùng nội
dung. Với nội dung dài, hãy rút gọn chữ hoặc chia thành nhiều slide thay vì
thu nhỏ đến mức khó đọc.

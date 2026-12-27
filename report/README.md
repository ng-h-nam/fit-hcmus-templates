# Báo cáo

Tệp gốc duy nhất là `main.tex`. Sửa các macro thông tin ở đầu tệp để cập nhật
trang bìa và header; bổ sung nội dung trong `sections/`. Các mục `[CẦN BỔ SUNG:
...]` là placeholder cần thay hoặc xóa trước khi nộp.

## Biên dịch

- Overleaf: chọn `main.tex` làm Main document và **pdfLaTeX** làm compiler.
- VS Code: mở thư mục gốc repo, mở `report/main.tex`, chạy build của LaTeX
  Workshop. Output được ghi vào `report/build/`.
- Terminal: từ `report/`, chạy `latexmk -pdf main.tex`.

Logo có thể đặt tại `Resources/HCMUSlogo.jpg`. Nếu tệp chưa có, trang bìa tự
hiển thị khung giữ chỗ. Ảnh minh họa mẫu cũng là khung placeholder để build đầu
tiên không phụ thuộc tài nguyên ngoài. Dùng `\nolinkurl{...}` cho đường dẫn hoặc
URL dài cần ngắt dòng.

Mẫu tài liệu tham khảo dùng BibTeX với `IEEEtran`. Khi thêm tài liệu, đặt các
entry trong `references.bib` và trích dẫn bằng `\cite{...}`.

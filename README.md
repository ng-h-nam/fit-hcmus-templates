# Template đồ án HCMUS - Khoa Công nghệ Thông tin

Template báo cáo đồ án tổng quát cho các môn học của Khoa Công nghệ Thông tin,
Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM. Nội dung mẫu bằng tiếng Việt; hãy
thay các chỗ `[CẦN BỔ SUNG: ...]` bằng thông tin và kết quả của nhóm.

## Xem trước

Xem trước [bố cục báo cáo](preview/report-template.pdf) và
[bố cục slide](preview/slides-template.pdf). Cả hai PDF được biên dịch từ
template mẫu và còn các nội dung placeholder.

## Cấu trúc

- `report/`: template báo cáo, biên dịch độc lập từ `report/main.tex`.
- `slides/`: template Beamer tiếng Việt, biên dịch độc lập từ
  `slides/main.tex`.
- `preview/`: PDF minh họa để xem trước bố cục.
- `.vscode/settings.json`: chọn báo cáo làm tệp gốc và cấu hình build bằng
  `latexmk`/pdfLaTeX.

## Dùng trên Overleaf

1. Tải toàn bộ repo thành ZIP rồi tải ZIP lên Overleaf, hoặc tạo project mới và
   tải các thư mục/tệp trong repo lên.
2. Với project toàn repository, trong **Menu → Main document**, chọn
   `report/main.tex`. Để dùng riêng slide, tải thư mục `slides/` thành ZIP, tạo
   project Overleaf từ ZIP và chọn `main.tex` trong project.
3. Chọn compiler **pdfLaTeX** và biên dịch. Không cần thêm ảnh logo hoặc ảnh
   minh họa để có thể biên dịch lần đầu.
4. Cập nhật các macro thông tin ở đầu `report/main.tex`, sau đó thay nội dung
   mẫu trong `report/sections/`.

## Dùng trên VS Code

1. Cài TeX Live hoặc MiKTeX và extension **LaTeX Workshop**.
2. Mở thư mục gốc repo trong VS Code; cài `latexmk` cùng các gói LaTeX cần
   thiết của TeX distribution.
3. Mở `report/main.tex` hoặc `slides/main.tex` rồi chạy
   **LaTeX Workshop: Build LaTeX project**. Root được suy ra từ tài liệu đang
   mở; đầu ra lần lượt lưu ở `report/build/` và `slides/build/`.
4. Có thể sửa nội dung trong `report/sections/` hoặc `slides/sections/`; build
   tự chạy khi lưu.

Template dùng pdfLaTeX mặc định và có nhánh cấu hình cho XeLaTeX/LuaLaTeX nếu
đổi compiler. Để đổi sang Unicode engine, chọn XeLaTeX hoặc LuaLaTeX trong
Overleaf/LaTeX Workshop.

## Thứ tự biên dịch thủ công

Từ thư mục `report/`, chạy `latexmk -pdf main.tex`. Nếu biên dịch bằng các lệnh
riêng, chạy pdfLaTeX hai lần và BibTeX một lần giữa hai lượt để cập nhật mục
lục, tham chiếu và tài liệu tham khảo.

Các tệp phụ trợ LaTeX, thư mục `report/build/` và PDF đầu ra `report/main.pdf`
được Git bỏ qua. Tệp nguồn, tài nguyên trong `report/Resources/` và cấu hình
chung trong `.vscode/` vẫn được giữ để chia sẻ template.

# Template đồ án HCMUS

Template LaTeX bằng tiếng Việt cho báo cáo đồ án và slide trình bày của Khoa
Công nghệ Thông tin, Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM.

- [Xem báo cáo mẫu](preview/report-template.pdf)
- [Xem slide mẫu](preview/slides-template.pdf)

## Chọn cách sử dụng

| Cách sử dụng | Phù hợp | Cần cài đặt |
|---|---|---|
| [Overleaf](#cach-1-dung-truc-tiep-tren-overleaf) | Người mới, máy tính ít dung lượng, làm việc nhóm | Chỉ cần tài khoản Overleaf |
| [VS Code + LaTeX](#cach-2-dung-tren-may-tinh-windows) | Làm việc offline, cần kiểm soát thư mục và lịch sử Git | TeX distribution, VS Code, LaTeX Workshop |

Được khuyến nghị cho người mới:

1. Dùng Overleaf để bắt đầu nhanh.
2. Dùng VS Code nếu đã quen Git hoặc cần làm việc offline.

## Tải template

### Cách 1: Tải ZIP

1. Mở
   [trang repository trên GitHub](https://github.com/ng-h-nam/fit-hcmus-templates).
2. Chọn **Code → Download ZIP**.
3. Giải nén ZIP vào một thư mục không chứa dấu cách hoặc ký tự đặc biệt trong
   đường dẫn, ví dụ `C:\DoAn\fit-hcmus-templates`.

Không sử dụng thư mục ZIP giải nén đang mở trong trình quản lý tệp để làm thư
mục project.

### Cách 2: Clone bằng Git

Mở **Terminal** hoặc **Git Bash**, sau đó chạy:

```bash
git clone https://github.com/ng-h-nam/fit-hcmus-templates.git
cd fit-hcmus-templates
code .
```

Lệnh cuối cùng mở thư mục repository bằng VS Code. Nếu Git hoặc lệnh `code`
chưa có trên máy, xem lại mục cài đặt VS Code bên dưới.

## Cách 1: Dùng trực tiếp trên Overleaf

### Cách tải repository lên Overleaf

1. Tải template theo hướng dẫn [Tải template](#tai-template).
2. Nếu cần báo cáo hoặc slide riêng, nén trực tiếp thư mục `report/` hoặc
   `slides/` thành ZIP.
3. Đăng nhập [Overleaf](https://www.overleaf.com/).
4. Chọn **New Project → Upload Project**.
5. Tải tệp ZIP đã tạo hoặc ZIP của toàn repository.

Nếu tải toàn bộ repository, chọn tệp gốc sau khi project đã tải xong:

- **Báo cáo:** Menu → Main document → `report/main.tex`
- **Slide:** Menu → Main document → `slides/main.tex`

Trong **Menu → Settings**, chọn **pdfLaTeX** làm compiler.

### Biên dịch

Chọn **Recompile**. Template lần đầu không cần thêm logo hoặc ảnh minh họa
bởi các tệp placeholder đã được cấu hình sẵn.

### Cách tùy chỉnh trên Overleaf

**Báo cáo:**

1. Mở `report/main.tex`.
2. Sửa các dòng khai báo trong đầu tệp:
   `\tenmonhoc`, `\mamh`, `\loaiBaocao`, `\tendetai`, `\tengv`,
   `\danhsachsv` và `\ngaythang`.
3. Sửa nội dung chương trong các tệp `report/sections/*.tex`.
4. Thêm tài liệu tham khảo vào `report/references.bib`.

**Slide:**

1. Mở `slides/main.tex`.
2. Sửa các macro `\tenmonhoc`, `\mamh`, `\tendetai`, `\tendetaiNgan`,
   `\tenSVngan`, `\ngaythang`, `\danhsachsv` và `\danhsachgv`.
3. Sửa nội dung slide trong `slides/sections/*.tex`.

## Cách 2: Dùng trên máy tính Windows

### Bước 1: Cài TeX distribution

Chọn một trong hai phần mềm sau:

- **MiKTeX:** gọn, nhẹ, có thể cài thêm package theo nhu cầu.
- **TeX Live:** bộ đầy đủ, ít gặp thiếu package khi biên dịch lần đầu.

Tải và cài đặt tại trang chính:

- [MiKTeX for Windows](https://miktex.org/download)
- [TeX Live](https://www.tug.org/texlive/)

Khi cài MiKTeX, bật tùy chọn cho phép cài package tự động nếu trình cài đặt
được hỏi.

Sau khi cài xong, mở một cửa sổ Terminal mới và kiểm tra:

```powershell
pdflatex --version
latexmk --version
bibtex --version
```

Nếu Terminal báo không tìm thấy lệnh, hãy mở lại Terminal sau khi cài đặt,
khởi động lại VS Code, hoặc kiểm tra rằng thư mục cài TeX đã nằm trong biến
môi trường `PATH`.

### Bước 2: Cài VS Code

1. Tải và cài
   [Visual Studio Code](https://code.visualstudio.com/).
2. Mở VS Code.
3. Chọn biểu tượng **Extensions** ở thanh bên trái.
4. Tìm `LaTeX Workshop` và cài extension của James Yu.

Nếu muốn dùng Git:

1. Tải và cài [Git for Windows](https://git-scm.com/download/win).
2. Khởi động lại VS Code sau khi cài Git.

### Bước 3: Mở repository

1. Tải hoặc clone template vào máy.
2. Trong VS Code, chọn **File → Open Folder**.
3. Chọn thư mục gốc `fit-hcmus-templates`, không chọn riêng thư mục
   `report/` hoặc `slides/`.
4. Mở tệp cần làm:
   - `report/main.tex` để biên dịch báo cáo;
   - `slides/main.tex` để biên dịch slide.

Cấu hình `.vscode/settings.json` đã có:

- PDF đầu ra vào thư mục `build/` cạnh từng tệp `main.tex`.
- Tự build khi lưu tệp LaTeX.
- Recipe mặc định sử dụng `latexmk` và `pdfLaTeX`.

### Bước 4: Biên dịch bằng VS Code

1. Mở `report/main.tex` hoặc `slides/main.tex`.
2. Nhấn `Ctrl+Shift+P`.
3. Chọn **LaTeX Workshop: Build LaTeX project**.

Có thể dùng shortcut mặc định hoặc nút **Build LaTeX project** trên thanh
công cụ LaTeX Workshop.

PDF được tạo tại:

- `report/build/main.pdf`
- `slides/build/main.pdf`

Để xem PDF, nhấp chuột phải tệp PDF rồi chọn ứng dụng xem hoặc dùng tính năng
**View LaTeX PDF** trong LaTeX Workshop.

## Thay đổi nội dung

### Tệp cần sửa

| Mục đích | Tệp |
|---|---|
| Thông tin và cấu trúc báo cáo | `report/main.tex` |
| Giao diện báo cáo | `report/preamble.tex` |
| Trang bìa báo cáo | `report/titlepage.tex` |
| Nội dung từng chương | `report/sections/*.tex` |
| Tài liệu tham khảo báo cáo | `report/references.bib` |
| Thông tin và cấu trúc slide | `slides/main.tex` |
| Giao diện slide | `slides/preamble.tex` |
| Nội dung từng slide | `slides/sections/*.tex` |
| Tài liệu tham khảo slide | `slides/references.bib` |

### Biểu tượng placeholder

Các đoạn `[CẦN BỔ SUNG: ...]` là phần template chưa hoàn thiện.

- Thay bằng nội dung thật trước khi nộp.
- Hoặc dùng `\todo{Nội dung cần bổ sung}` để đánh dấu phần chưa xong.
- Không để lại thông tin mẫu như `Môn ABCD`, `CSC123456`,
  `25122xxx` hoặc địa chỉ email mẫu.

### Thêm hình ảnh

Logo mặc định nằm tại:

- `report/Resources/HCMUSlogo.jpg`
- `slides/Resources/HCMUSlogo.jpg`

Đặt ảnh minh họa mới vào `report/Resources/images/` hoặc
`slides/Resources/images/`, sau đó chèn bằng `\includegraphics`:

```latex
\includegraphics[width=0.7\textwidth]{Resources/images/ten-hinh.png}
```

Nên dùng tên tệp không dấu và không chứa khoảng trắng.

### Thêm tài liệu tham khảo

Mở `references.bib` rồi thêm một entry theo kiểu:

```bibtex
@inproceedings{nguyen2025,
  author    = {Nguyen, Hoang Nam},
  title     = {Tên tài liệu},
  booktitle = {Tên hội nghị},
  year      = {2025}
}
```

Sau đó trích dẫn trong nội dung bằng:

```latex
\cite{nguyen2025}
```

Template dùng BibTeX và `IEEEtran`. Cần chạy `latexmk` hoặc build hai lần để
mục lục, cross-reference và tài liệu tham khảo được cập nhật đầy đủ.

## Biên dịch bằng Terminal

### Báo cáo

```powershell
cd C:\DoAn\fit-hcmus-templates\report
latexmk -pdf -outdir=build main.tex
```

### Slide

```powershell
cd C:\DoAn\fit-hcmus-templates\slides
latexmk -pdf -outdir=build main.tex
```

PDF kết quả nằm trong `report/build/main.pdf` hoặc `slides/build/main.pdf`.

Để dọn các tệp phụ trợ LaTeX:

```powershell
latexmk -c
```

Lệnh này không xóa PDF; lệnh `latexmk -C` xóa cả tệp PDF và phụ trợ, nên chỉ
dùng khi chắc chắn muốn dọn sạch toàn bộ kết quả build.

## Cấu trúc repository

```text
fit-hcmus-templates/
├── report/
│   ├── main.tex
│   ├── preamble.tex
│   ├── titlepage.tex
│   ├── references.bib
│   ├── sections/
│   ├── Resources/
│   └── build/
├── slides/
│   ├── main.tex
│   ├── preamble.tex
│   ├── references.bib
│   ├── sections/
│   ├── Resources/
│   └── build/
├── preview/
└── .vscode/
```

Các thư mục `report/build/` và `slides/build/` chứa các tệp sinh ra khi build.
Chúng không cần commit lên Git. PDF nộp bài được lấy từ thư mục `build/`.

## Khắc phục lỗi thường gặp

### `latexmk` hoặc `pdflatex` không tìm thấy

- Mở lại Terminal sau khi cài MiKTeX/TeX Live.
- Khởi động lại VS Code.
- Kiểm tra `PATH` của hệ điều hành.
- Chạy lại `pdflatex --version`.

### LaTeX Workshop không build

1. Kiểm tra đã cài extension **LaTeX Workshop**.
2. Mở thư mục gốc repository bằng **File → Open Folder**.
3. Mở đúng tệp `report/main.tex` hoặc `slides/main.tex`.
4. Chạy **LaTeX Workshop: Build LaTeX project**.
5. Mở **View → Problems** hoặc tab **LaTeX Workshop** để xem dòng lỗi.

### Thiếu package

- Với MiKTeX: cho phép cài package tự động hoặc cài package bằng MiKTeX Console.
- Với TeX Live: cài bằng TeX Live Manager.
- Có thể build lại sau khi package đã được cài xong.

### Không tìm thấy logo hoặc hình ảnh

- Kiểm tra tên tệp, phần mở rộng và vị trí thư mục.
- Không dùng đường dẫn tuyệt đối của máy tính cá nhân.
- Dùng tên tệp không dấu và không có khoảng trắng.
- Đặt đường dẫn tương đối từ thư mục `report/` hoặc `slides/`.

### Tài liệu tham khảo không cập nhật

- Kiểm tra entry đã được thêm trong `references.bib`.
- Kiểm tra khóa trích dẫn trùng khớp, ví dụ `\cite{nguyen2025}` và
  `@article{nguyen2025,...}`.
- Build lại bằng `latexmk -pdf`.
- Với VS Code, chạy build ít nhất một lần sau khi thay đổi BibTeX.

### Tiếng Việt hiển thị sai hoặc thiếu font

- Template mặc định dùng pdfLaTeX.
- Overleaf nên giữ compiler là **pdfLaTeX**.
- Không sửa preamble sang engine khác nếu chưa cài font tương ứng.
- Khi dùng XeLaTeX hoặc LuaLaTeX, font được cài trên hệ thống hoặc Overleaf
  phải hỗ trợ tiếng Việt.

## Nộp bài

Trước khi nộp:

- Sửa hoặc xóa tất cả `[CẦN BỔ SUNG: ...]`.
- Xóa nội dung, MSSV, email và tên mẫu.
- Kiểm tra mục lục, danh sách hình/bảng và tài liệu tham khảo.
- Kiểm tra trang đầu, footer, hình ảnh, bảng và quá dài dòng.
- Tải và mở PDF nộp bài để xem lại sau khi build.

Thông thường chỉ nộp tệp `report/build/main.pdf` hoặc
`slides/build/main.pdf`, trừ khi giảng viên yêu cầu nộp thêm mã nguồn.

# mcm — Mẫu Beamer Mid-Century Modern (tiếng Việt, tông đỏ, font Arial)

## Dùng trên Overleaf

1. **New Project → Upload Project** → chọn file zip này.
2. Kiểm tra **Menu → Main document = `main.tex`**.
3. Bấm **Recompile**. Đang mở `thongtin.tex` hay `noidung.tex` cũng được —
   Overleaf luôn biên dịch *Main document*.

Không cần đổi Compiler: file `latexmkrc` buộc dùng **LuaLaTeX** (theme cần LuaLaTeX
cho font và tiếng Việt). Đừng xoá `latexmkrc`. Nếu vẫn báo lỗi "Can bien dich bang
LuaLaTeX", chọn **Menu → Compiler → LuaLaTeX**.

Trên máy: `latexmk main.tex` (cần TeX Live có LuaLaTeX và biber).

## Bạn chỉ cần sửa 2 file

| File | Điền gì |
|---|---|
| `thongtin.tex` | **Phần A**: tên bài, tác giả hoặc nhóm + MSSV, giảng viên hướng dẫn, cơ quan, ngày, logo, tài liệu tham khảo, lời kết. **Phần B**: tuỳ chỉnh màu, font, cỡ chữ, chân trang... (xoá `%` đầu dòng để bật) |
| `noidung.tex` | Toàn bộ slide, tự chia bằng `\section{...}` / `\subsection{...}` |

Trang bìa, mục lục, tài liệu tham khảo và slide kết được `main.tex` tự thêm.

## Cấu trúc

```
main.tex          file chính — luôn biên dịch file này
latexmkrc         buộc dùng LuaLaTeX (Overleaf + latexmk)
thongtin.tex      thông tin & tuỳ chỉnh
noidung.tex       nội dung slide
tailieu.bib       tài liệu tham khảo
hinh/             hình ảnh, logo (thay logo.pdf bằng logo của bạn)
theme/            theme (không cần sửa):
  beamerthememcm.sty        tuỳ chọn, tiếng Việt, lệnh tiện ích
  beamercolorthememcm.sty   bảng màu đỏ
  beamerfontthememcm.sty    font Arial, cỡ chữ
  beamerouterthememcm.sty   dải tiêu đề slide, chân trang
  beamerinnerthememcm.sty   trang bìa, trang chương, khối, danh sách, mục lục
  vietnamese.lbx            chuỗi tiếng Việt cho tài liệu tham khảo
```

Máy/Overleaf không có Arial sẽ tự dùng Liberation Sans hoặc TeX Gyre Heros (cùng dáng chữ).

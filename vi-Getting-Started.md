# Bắt đầu với VO4

[English](Getting-Started) · [Español](es-Getting-Started) · [Tiếng Việt](vi-Getting-Started) · [Français](fr-Getting-Started) · [简体中文](zh-hans-Getting-Started) · [日本語](ja-Getting-Started) · [한국어](ko-Getting-Started) · [Русский](ru-Getting-Started) · [Deutsch](de-Getting-Started)

[VO4](https://github.com/ngotrungdao/vo4) · [Khóa học đầy đủ (tiếng Anh)](Tutorial)

## Tạo bộ biên dịch trên Windows

Cài Python 3.8 trở lên. Đặt bản TinyCC dành cho Windows vào thư mục `tiny/` trong kho mã nguồn. Thư mục này cần có `tcc.exe`, `libtcc.dll`, `include/`, `lib/` và `COPYING`. Mở PowerShell tại thư mục gốc và chạy lệnh sau.

```powershell
python .\scripts\build.py
```

Sau khi biên dịch, `vo4c.exe` và bộ biên dịch C nằm trong `dist/`. Hãy giữ chúng cùng nhau. [Nền tảng hỗ trợ (tiếng Anh)](https://github.com/ngotrungdao/vo4/blob/main/docs/implementation/platform-support.md)

## Mượn sách ở thư viện

Lưu chương trình sau vào tệp `hello-vi.vo4` tại thư mục gốc của kho mã nguồn. Trong ví dụ này, một thư viện ở Hà Nội cho mượn ba cuốn sách trong 14 ngày. Hãy lưu tệp dưới dạng UTF-8.

```vo4
void main() {
    string v_thư_viện = "Thư viện Hà Nội";
    int64 v_số_sách = 3;
    int64 v_số_ngày_mượn = 14;
    print(`Thư viện: ${v_thư_viện}`);
    print(`Số sách: ${v_số_sách} · Số ngày: ${v_số_ngày_mượn}`);
}
```

### Biên dịch và chạy

```powershell
& .\dist\vo4c.exe .\hello-vi.vo4
if ($LASTEXITCODE -eq 0) { & .\hello-vi.exe }
```

### Kết quả dự kiến

```text
Thư viện: Thư viện Hà Nội
Số sách: 3 · Số ngày: 14
```

Chương trình bắt đầu tại `void main()`. Tiền tố `v_` đánh dấu biến giá trị. Tên biến có thể chứa chữ tiếng Việt có dấu. Dấu huyền bao quanh chuỗi mẫu, còn `${...}` chèn giá trị vào chuỗi.

### Thực hành

Đổi số sách hoặc số ngày mượn. Biên dịch lại rồi kiểm tra hai dòng kết quả.

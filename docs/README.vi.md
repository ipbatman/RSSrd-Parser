# RSSrd Parser Studio

[English](../README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [فارسی](README.fa.md) · [Français](README.fr.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [Italiano](README.it.md) · [日本語](README.ja.md)  
[한국어](README.ko.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · **Tiếng Việt** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

![Biểu tượng RSSrd Parser Studio](../icons/icon-128.png)

**Trình chỉnh sửa trực quan các mẫu trích xuất bài viết cho [RSSrd](https://github.com/ipbatman/RSSrd).**

Parser Studio giúp cấu hình việc xử lý trang web của từng nguồn mà không cần kiểm tra HTML thủ công. Người dùng chọn vùng chứa bài viết, đánh dấu các khối không cần thiết, kiểm tra kết quả và xuất quy tắc sang JSON. RSSrd sử dụng mẫu này khi tải toàn văn các bài viết từ trang web tương ứng.

Tiện ích mở rộng hoạt động trên Google Chrome và Microsoft Edge dựa trên Manifest V3. Không cần máy chủ riêng.

## Tính năng

- Chọn trực quan phần nội dung bài viết và các phần tử cần loại trừ.
- Di chuyển giữa các phần tử HTML cha và con.
- Tự động tạo bộ chọn CSS có tính đến ngữ cảnh của các phần tử cha.
- Chỉnh sửa bộ chọn thủ công.
- Chẩn đoán số lượng kết quả khớp và xem trước nội dung của các vùng chứa tìm thấy.
- Thu hẹp các bộ chọn quá rộng.
- Phát hiện xung đột giữa các vùng chứa được chọn và các phần tử tổ tiên bị loại trừ.
- Xem trước văn bản theo DOM hiện tại và riêng theo HTML nguồn.
- Lưu cục bộ bản nháp cho từng tên miền.
- Nhập và xuất mẫu ở định dạng JSON v1.

## Cài đặt

**Phiên bản hiện tại: 0.2.0.**

1. Giải nén tệp `RSSrd-Parser-Studio-v0.2.0.zip` vào một thư mục riêng. Tệp nén chỉ chứa tiện ích mở rộng trình duyệt, không chứa ứng dụng Android RSSrd.
2. Mở trang quản lý tiện ích mở rộng:
   - Chrome: `chrome://extensions`;
   - Edge: `edge://extensions`.
3. Bật **Chế độ nhà phát triển**.
4. Nhấp vào **Tải tiện ích đã giải nén**.
5. Chọn thư mục `parser-studio` chứa tệp `manifest.json`.
6. Nếu cần, ghim biểu tượng RSSrd Parser Studio vào thanh công cụ của trình duyệt.

Để cập nhật, thay thế các tệp của tiện ích đã cài đặt bằng phiên bản mới, nhấp vào nút tải lại tiện ích và làm mới trang web đang mở.

Chưa có bản phát hành trên cửa hàng tiện ích mở rộng chính thức.

## Tạo mẫu

### 1. Mở bài viết

Truy cập trang bài viết của nguồn muốn dùng và nhấp vào biểu tượng Parser Studio. Trình chỉnh sửa sẽ xuất hiện phía trên trang đang mở. Nhấp lại biểu tượng hoặc nút đóng sẽ tắt trình chỉnh sửa.

### 2. Thiết lập phạm vi áp dụng

Chỉ định tên mẫu, tên miền và mẫu đường dẫn URL.

| Trường | Ví dụ | Mục đích |
| --- | --- | --- |
| Tên | Smart-Lab | Tên mẫu |
| Tên miền | `smart-lab.ru` | Tên máy chủ chính xác |
| Mẫu địa chỉ | `/blog/news/*` | Phần của trang web mà quy tắc áp dụng |

Mẫu `/*` bao gồm mọi đường dẫn của trang web. Nếu nguồn sử dụng bố cục khác nhau cho tin tức và bài đánh giá, hãy tạo các tệp mẫu riêng cho các phần đó.

### 3. Chọn nội dung bài viết

1. Nhấp vào **+ Nội dung bài viết**.
2. Di con trỏ lên văn bản chính và nhấp vào phần tử mong muốn.
3. Nếu cần, dùng các nút **↑ Cha** và **↓ Con** để xác định rõ ranh giới của khối.
4. Nhấp vào **Thêm**.

Tiện ích sẽ tạo bộ chọn CSS và đưa vào trường “Nội dung bài viết”. Có thể chọn nhiều vùng chứa; các kết quả khớp lồng nhau không được làm trùng lặp văn bản.

### 4. Loại trừ các khối không cần thiết

Nhấp vào **− Loại trừ**, chọn khối quảng cáo, đề xuất, biểu mẫu đăng nhập hoặc phần tử không cần thiết khác, rồi nhấp vào **Thêm**.

Lặp lại thao tác cho các khối còn lại. Bạn cũng có thể nhập bộ chọn CSS thủ công, mỗi dòng một bộ chọn.

| Bộ chọn | Nội dung được chọn |
| --- | --- |
| `.advertisement` | Các phần tử có lớp advertisement |
| `#login-form` | Phần tử có ID login-form |
| `form[action="/login/"]` | Các biểu mẫu có thuộc tính action được chỉ định |
| `div.topic > div.content` | Vùng chứa content trực tiếp bên trong topic |

Các loại trừ có hiệu lực trong phạm vi nội dung đã chọn. Nếu phần tử bị loại trừ là tổ tiên của vùng chứa đã chọn, trình chỉnh sửa sẽ đề nghị thu hẹp lựa chọn để tương thích với RSSrd.

### 5. Kiểm tra các bộ chọn

Trong phần **Kiểm tra bộ chọn**, trình chỉnh sửa hiển thị:

- số lượng kết quả khớp của từng bộ chọn;
- các vùng chứa tìm thấy và đoạn trích văn bản của chúng;
- các vùng chứa được đưa vào và bị loại trừ;
- các loại trừ giao với nội dung bài viết;
- các xung đột tương thích.

Nếu một bộ chọn tìm thấy nhiều khối, hãy dùng nút **Chỉ giữ khối này** cạnh vùng chứa mong muốn. Trình chỉnh sửa sẽ cố gắng tìm bộ chọn chính xác hơn.

Nếu có xung đột loại trừ phần tử tổ tiên, hãy thu hẹp bộ chọn nội dung bài viết hoặc nhấp vào **Loại trừ trực tiếp vùng chứa**. Việc xuất bị chặn khi xung đột chưa được giải quyết.

### 6. Kiểm tra kết quả

Nhấp vào **Xem trước** để xem văn bản trích xuất từ DOM hiện tại của trang.

Sau đó nhấp vào **HTML nguồn**. Tiện ích sẽ thử tải lại trang mà không gửi thông tin xác thực và kiểm tra các bộ chọn trên HTML nhận được mà không thực thi JavaScript.

Điều này đặc biệt quan trọng đối với các trang web có bố cục động: một số phần tử tồn tại trong trình duyệt nhưng không có trong HTML mà RSSrd nhận được.

Kiểm tra mẫu trên một số bài viết của nguồn. Bản nháp được lưu cục bộ cho tên miền hiện tại.

### 7. Xuất JSON

Nhấp vào **Xuất JSON**. Trình duyệt sẽ tải xuống một tệp như `smart-lab.ru.rssrd.json`.

Trình chỉnh sửa chặn việc xuất nếu phát hiện xung đột loại trừ tổ tiên, kết quả trống trên trang hiện tại hoặc thiếu văn bản trong HTML nguồn đã được kiểm tra. Nếu có nhiều vùng chứa kết quả, tiện ích sẽ yêu cầu xác nhận xuất.

Để sửa mẫu đã tạo trước đó, hãy nhấp vào **Nhập JSON** và chọn tệp có một quy tắc ở định dạng v1.

## Áp dụng mẫu trong RSSrd

Trong phiên bản RSSrd hỗ trợ mẫu tùy chỉnh:

1. Chuyển tệp JSON sang thiết bị Android.
2. Mở **Cài đặt → Mẫu phân tích cú pháp**.
3. Chọn **Nhập JSON**.
4. Chỉ định tệp và tải lại toàn văn bài viết nếu chức năng này khả dụng trong phiên bản ứng dụng của bạn.

RSSrd đối chiếu tên miền và đường dẫn của bài viết với các quy tắc mẫu, trích xuất các vùng chứa được chọn và xóa các phần tử bị loại trừ. Nếu không có quy tắc phù hợp hoặc kết quả dùng được, ứng dụng có thể sử dụng trình phân tích cú pháp tự động tích hợp.

> Parser Studio không thay thế RSSrd và không sửa đổi chính các nguồn cấp RSS. Để sử dụng JSON cần có phiên bản RSSrd hỗ trợ định dạng mẫu v1. Tính khả dụng của các chức năng phân tích lại, sao lưu và quản lý mẫu phụ thuộc vào phiên bản ứng dụng Android.

## Định dạng JSON v1

Mẫu ví dụ cho Smart-Lab:

```json
{
  "version": 1,
  "name": "smart-lab.ru",
  "hosts": ["smart-lab.ru"],
  "rules": [
    {
      "path": "/*",
      "body": ["div.topic > div.content"],
      "exclude": [
        "div.lock-card",
        "div.login-popup",
        "#login-form"
      ]
    }
  ]
}
```

| Trường | Kiểu | Mục đích |
| --- | --- | --- |
| `version` | Số | Phiên bản định dạng, hiện tại là 1 |
| `name` | Chuỗi | Tên mẫu |
| `hosts` | Mảng chuỗi | Tên máy chủ được phép |
| `rules` | Mảng đối tượng | Quy tắc cho các phần của trang web |
| `rules[].path` | Chuỗi | Mẫu đường dẫn URL |
| `rules[].body` | Mảng chuỗi | Bộ chọn CSS cho nội dung |
| `rules[].exclude` | Mảng chuỗi | Bộ chọn CSS để loại trừ, có thể rỗng |

Tên miền phải khớp chính xác. Ký tự `*` trong mẫu đường dẫn tương ứng với bất kỳ chuỗi ký tự nào. Các tham số truy vấn và đoạn phân mảnh URL không thuộc mẫu.

Trong trình chỉnh sửa hiện tại có thể nhập và xuất một quy tắc mỗi lần. JSON v1 cho phép nhiều quy tắc, nhưng trình chỉnh sửa không ghi đè tệp có nhiều quy tắc: nó từ chối việc nhập đó mà không làm mất dữ liệu.

Ví dụ:

- [Ví dụ chung](example.rssrd.json)
- [Mẫu Smart-Lab](smart-lab.example.rssrd.json)

## Khắc phục sự cố thường gặp

### Biểu mẫu đăng nhập xuất hiện trong bài viết

Trên Smart-Lab, bộ chọn chung `div.content` khớp với cả nội dung bài viết và khối đăng nhập.

Sử dụng bộ chọn chính xác hơn:

```css
div.topic > div.content
```

Trong phần chẩn đoán, bạn có thể thấy cả hai kết quả khớp và giữ lại vùng chứa mong muốn. Loại trừ bổ sung `#login-form` chỉ hữu ích khi khối tương ứng thực sự giao với nội dung bài viết đã chọn.

### Văn bản có trong trình duyệt nhưng RSSrd không nhận được

Kiểm tra HTML nguồn. Nếu bài viết được tải bằng JavaScript hoặc yêu cầu xác thực, cấu trúc HTML mà RSSrd có thể truy cập có thể khác DOM của trình duyệt. Mẫu không thực thi JavaScript và không cung cấp quyền truy cập nội dung bị hạn chế.

## Xác minh trên VirusTotal

Tính đến ngày 31 tháng 12 năm 2026, không có công cụ quét nào trong số 65 công cụ đánh dấu tệp là độc hại (0/65).

- [VirusTotal – 0/65](https://www.virustotal.com/gui/file/066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a?nocache=1)
- ZIP: `RSSrd-Parser-v0.3.0.zip` · 60.407 byte
- SHA-256: `066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a`
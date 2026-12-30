<p align="center"><img src="images/banner-vi.png" alt="Plugin vCWAF cho Kong Gateway"></p>

# Showcase: Plugin vCWAF cho Kong Gateway

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Kiểm tra yêu cầu ngay trong Kong bằng bộ phát hiện HiTechCloud vCWAF.

Tải về: [PowerPoint](kong-hitechcloud-vcwaf-vi.pptx) · [PDF](kong-hitechcloud-vcwaf-vi.pdf)

## Có WAF mà không thêm proxy

| Trước đây | Với dự án này |
| --- | --- |
| Lưu lượng qua proxy WAF rồi mới tới Kong | Kong tự hỏi bộ phát hiện, không thêm chặng HTTP |
| Bảo vệ kiểu tất cả hoặc không | Bật cho một service, một route hoặc toàn cục |
| Bật lên là chặn nhầm khách ngay | Chế độ monitor kiểm tra mà không chặn |

## Plugin hoạt động ra sao

<img src="images/features-vi.png" alt="Kiểm ở giai đoạn access; Trả lời chặn rõ ràng; Ba chế độ; TCP hoặc Unix socket; Thời gian chờ ngắn; Địa chỉ khách thật">

## Bên trong một yêu cầu Kong

<img src="images/flow-vi.png" alt="Yêu cầu → Bộ phát hiện → Quyết định → Dịch vụ phía sau">

## Trong gói có gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| handler.lua | Xử lý giai đoạn access và câu trả lời khi chặn |
| schema.lua | Các tuỳ chọn của plugin và giá trị mặc định |
| lua-resty-t1k | Thư viện phụ thuộc, nói giao thức T1K với bộ phát hiện |

## Thêm vào Kong

1. Cho bộ phát hiện nghe ở cổng TCP 8000
2. Cài rock và thêm tên plugin vào kong.conf
3. Nạp lại Kong rồi bật plugin cho một service
4. Gửi thử một yêu cầu tấn công và xem có trả 403 không

```bash
luarocks install kong-hitechcloud-vcwaf

# kong.conf
#   plugins = bundled,hitechcloud-vcwaf

curl -X POST http://kong:8001/services/{name}/plugins \
  --data "name=hitechcloud-vcwaf" \
  --data "config.host=your_detector_host" \
  --data "config.port=8000"
```

## Cần biết trước khi chạy thật

- **Mở bộ phát hiện qua TCP.** Mặc định bộ phát hiện nghe ở Unix socket, gateway ở máy khác cần bind_addr và cổng 8000
- **Lỗi thì cho qua.** Không gọi được bộ phát hiện thì Kong ghi lỗi và vẫn cho yêu cầu đi tiếp
- **Chỉ kiểm yêu cầu.** Plugin này không kiểm nội dung phản hồi

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](kong-hitechcloud-vcwaf-vi.pdf)

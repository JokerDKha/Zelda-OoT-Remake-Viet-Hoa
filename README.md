# The Legend of Zelda: Ocarina of Time Remake - Việt hóa + Lồng tiếng

![Màn hình chính bản Việt hóa](images/man-hinh-chinh.jpg)

Bản Việt hóa phi lợi nhuận do **Devil Cat Việt Hóa Team** thực hiện.

- Văn bản do các thành viên trong nhóm dịch
- Lồng tiếng Việt, giọng được clone từ giọng gốc của game
- Font chữ và hình ảnh Việt hóa

Dịch Chính: Pie,HaPham,JokerD

Kỹ Thuật: JokerD

Tester: David

Nhóm có dùng AI ở một vài công đoạn hoàn thiện sản phẩm.

Tải bản mới nhất ở mục [Releases](../../releases).

## Hình ảnh trong game

| Hội thoại | Bộ sưu tập |
| --- | --- |
| ![Hội thoại tiếng Việt](images/hoi-thoai.jpg) | ![Menu Bộ Sưu Tập](images/bo-suu-tap.jpg) |

![Khu chợ với lời thoại tiếng Việt](images/khu-cho.jpg)

## Chọn đúng file

| Phiên bản game | File cần tải |
| --- | --- |
| 1.0.0 | `Zelda_OoTR_VH_1_0_0_Ver0_1.zip` |
| 1.1.1 | `Zelda_OoTR_VH_1_1_1_Ver0_1.zip` |

Không dùng lẫn file giữa hai phiên bản. Bản này chưa hỗ trợ game 1.1.2 và 1.1.3. File tải về không chứa game, bạn cần có sẵn game của mình.

Title ID của game: `0400486024DEC000`

## Cài trên Switch 2 (kaiHEN)

Yêu cầu: máy đã chạy được kaiHEN bản 20261128.1 trở lên (có sẵn LayeredFS).

1. Tắt hẳn game.
2. Giải nén file zip trên máy tính. Với bản 1.1.1, mở thư mục `Vietnamese` để thấy thư mục `romfs`.
3. Trên thẻ SD, tạo thư mục `kaihen/contents/0400486024DEC000/`.
4. Chép thư mục `romfs` vào đó. **Không chép cả thư mục `Vietnamese`**, vì kaiHEN chỉ đọc `romfs` nằm ngay trong thư mục của game.
5. Mở lại game. Không cần khởi động lại kaiHEN.

Đường dẫn đúng:

```
sdmc:/kaihen/contents/0400486024DEC000/romfs/Mals/...
```

Nếu game không hiện tiếng Việt, mở file `sdmc:/kaihen/layeredfs/status.txt`. File này cho biết LayeredFS có đang bật không và game vừa đọc mod từ thư mục nào.

Gỡ cài đặt: xóa thư mục `romfs` ở trên. Nếu bạn dùng chung với mod khác, chỉ xóa các file của bản Việt hóa.

## Cài trên giả lập (Lichii, Fritchii)

1. Tắt game.
2. Trong danh sách game, bấm chuột phải vào Ocarina of Time:
   - **Lichii:** chọn **Open folder → Mods**
   - **Fritchii:** chọn **Open Mod Data Location**
3. Chép bản Việt hóa vào thư mục vừa mở:
   - **Bản 1.1.1:** giải nén rồi chép cả thư mục `Vietnamese`.
   - **Bản 1.0.0:** tạo thư mục `Vietnamese`, rồi giải nén để `romfs` nằm bên trong.
4. Mở mục Add-Ons của game, bật `Vietnamese`, rồi chạy game.

Đường dẫn đúng:

```
<thư mục mod của game>/Vietnamese/romfs/Mals/...
```

Gỡ cài đặt: xóa thư mục `Vietnamese`.

## Chọn ngôn ngữ cho game

- **Văn bản:** đặt ngôn ngữ của máy hoặc giả lập là **English (US)**.
- **Giọng nói:** trong game, bấm **+ → System → Options → Voice Language → German**. Không mở được menu này khi đang có cắt cảnh hoặc hội thoại.

Bản Việt hóa thay thế hai ngôn ngữ trên, nên chọn ngôn ngữ khác sẽ không thấy tiếng Việt.

## Dùng chung với mod khác

Bản Việt hóa có sửa file `ResourceSizeTable`. Mod khác cũng sửa file này có thể gây xung đột. Nếu game bị văng, hãy thử tắt hết các mod khác.

## Báo lỗi

Mở một [Issue](../../issues), ghi rõ phiên bản game, phiên bản Việt hóa, vị trí trong game và kèm ảnh chụp màn hình.

## Điều khoản

- Bản Việt hóa miễn phí. **Không mua bán hoặc dùng để trục lợi dưới mọi hình thức.**
- Nếu thấy sản phẩm bị đem đi bán, hãy báo cho nhóm qua [Facebook](https://www.facebook.com/DevilCat.TranlastionGames/).
- Đây là sản phẩm của người hâm mộ, không liên kết với Nintendo và không được Nintendo bảo trợ. The Legend of Zelda và các nội dung liên quan thuộc về Nintendo.

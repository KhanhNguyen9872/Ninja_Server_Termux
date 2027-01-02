## v1.26.98 (28/12/2026)

- Tối ưu hiệu năng tổng thể: giảm giật lag, giảm khựng khi đánh quái, chuyển map và lưu game.
- Giảm tiêu thụ RAM và hạn chế đọc/ghi bộ nhớ thừa trên máy yếu (Nokia E5/E72).
- Cải thiện độ mượt khi chơi nhiều người (Multiplayer).

## v1.26.100 (02/01/2027)

- **Thất Thú Ải:** Sửa lỗi treo màn hình `"Đang tải..."` khi vào đợt cuối (Mực Ống Đỏ).
- **Thất Thú Ải:** Khôi phục lại đợt 1 **Ong Cánh Trắng**, đủ trọn bộ 7 đợt (Ong Cánh Trắng → Chuột Ú → Thạch Giác → Bọ Cánh Cứng → Ốc Sên Gai → Ma Một Mắt → Mực Ống Đỏ).

## v1.26.99 (29/12/2026)

- **Hang động:** Sửa lỗi thoát hang sớm (0 rương) bị kẹt thông báo nhận thưởng; tự động gỡ kẹt cho save cũ; tránh mất điểm hang khi bấm lệnh bài lúc còn rương chưa nhận.
- **Nhiệm vụ hằng ngày & điểm danh:** Hủy nhiệm vụ hằng ngày không còn làm hụt lượt điểm danh tại NPC Admin.
- **Shinwa:** Sửa phí đăng bán vật phẩm về đúng 5.000 xu.
- **Boss map thường & Đảo Hebi:** Sửa lỗi boss hồi sinh trên map thường bị ẩn khi quay lại map và mở rộng tầm đánh boss bay Xích Phiến Thiên Long trên Đảo Hebi.
- **Phím tắt Nokia E72:** Hỗ trợ thêm phím tắt kỹ năng `Q / W / E` cho Nokia E72 (vẫn giữ `" ( )` cho Nokia E5 và không ảnh hưởng gõ chat).

## v1.26.97 — 25/12/2026 (GMT+7)

- **Bản thường (Normal):** `NinjaSchoolOffline_v1.26.97.jar` · 12,93 MB · SHA-256 `1AF8E0EA983438F3D66F7A275464B3B6A2D887B07893ADC05DBE5E1C63F5C085`
- **Bản nhẹ (Low):** `NinjaSchoolOffline_low_v1.26.97.jar` · 8,20 MB · SHA-256 `DE56E4203C71BE5052C1255EB2F7D134407D89A14BAF939490F2BC57AF1AC783`
- **Sửa lỗi chọn nhầm menu ở các NPC:**
  - Tại **Kenshinto** và **Kagai** (`Tinh luyện -> Nâng cấp vĩ thú / Thăng sao thú cưỡi`) đã mở đúng tính năng nâng cấp thay vì ra bảng xếp hạng đại gia.
  - Tại **Guriin** (`Bảng xếp hạng`) đã hiển thị đúng bảng xếp hạng theo từng môn phái.
  - Tại **Rikudou** (`Chiến trường -> Top -> Top Tháng`) không còn bị tự nhận nhiệm vụ hằng ngày khi chưa nhận nhiệm vụ.
  - Thêm mục **Hướng dẫn BST/CT** tại **Kamakura -> Chức năng khác** để dễ xem cách dùng Bộ sưu tập và Cải trang.
- **Mở rộng phần thưởng các hoạt động:**
  - Nâng cấp và bổ sung phần thưởng cho **Chiến trường** (chia mốc điểm kèm thưởng thêm phe thắng), **Chiến trường kẹo**, **Rương chiến trường**, **Top Chiến trường** (thêm nút nhận thưởng Top Tuần và Top Tháng tại Rikudou), **Ninja Tài Năng** và **Thiên Địa Bảng** (thêm nút nhận thưởng hạng mỗi ngày).
- **Cập nhật NPC Shinwa:**
  - Thêm nút **Bật / Tắt Bot bán hàng** ngay tại NPC Shinwa (dùng được ngay cả khi không bật cheat để cày chay).
  - Mở bán và mua lại các vật phẩm có thời hạn sử dụng trên Shinwa.
- **Thêm bảng Cấu hình Mod / Cheat tại NPC Admin (khi đã bật cheat):**
  - Bật/tắt chế độ tất cả vật phẩm farm quái, boss và phần thưởng đều **không khóa**.
  - Tự chỉnh tỷ giá đổi **Lượng → Xu** và **Lượng → Yên** (khi bật cheat có thể đổi từ 1 lượng trở lên).
  - Tự chỉnh lượng **Yên, Xu, Lượng** rơi ra theo cấp quái khi đánh quái.
  - Bật/tắt rơi thêm phần thưởng (trang bị, Xu, đá cấp 6–7) khi farm Tinh Anh và Thủ Lĩnh.
  - Tự chỉnh **tỉ lệ nâng cấp tối đa** (mở giới hạn từng mốc từ `+1` đến `+16`) và **EXP cần nâng cấp** riêng cho Vũ khí, Trang bị, Trang sức; giao diện nâng cấp hiển thị đúng tỉ lệ sau khi chỉnh.
  - Thêm mục **Xóa điểm hiếu chiến** tại `NPC Admin -> Tùy chỉnh Server`.
- **Cải thiện bàn phím Nokia E5 / E72 và Auto:**
  - Sửa lỗi không gõ được chữ **`w`** khi chat trên **Nokia E5** và lỗi phím tắt kỹ năng **`" ( )`** không hoạt động trên **Nokia E72**.
  - Thêm phím nóng **`?`** để ngắt **Auto** ngay lập tức (kể cả khi nhân vật đang chuyển map liên tục không gõ được lệnh chat).
  - Khắc phục lỗi bật/tắt Auto qua nhiều map bị đánh chậm hoặc không vào sát thương.
- **Sửa lỗi bị đá về làng ở Làng Cổ / Làng Truyền Thuyết / Làng Địa Ngục và kẹt Hang 5x:**
  - Save cũ còn điểm hiếu chiến khi dùng Cổ lệnh, Truyền thuyết lệnh hoặc vào Làng Địa Ngục sẽ hiện thông báo rõ ràng thay vì bị đá về làng và mất lệnh bài.
  - Sửa lỗi kẹt không chuyển map được khi đi **Hang 5x**, đồng thời báo rõ các nhánh hang còn chưa dọn xong quái để mở cửa Ngân lang động.

## v1.26.96 — 21/12/2026 (GMT+7)

- **Bản thường (Normal):** `NinjaSchoolOffline_v1.26.96.jar` · 12,92 MB · SHA-256 `6D98A3CAC2023B606A2BE78BEB0D91BBC01234BF78FF2539547AB54AE2A0F17B`
- **Bản nhẹ (Low):** `NinjaSchoolOffline_low_v1.26.96.jar` · 8,19 MB · SHA-256 `8C7039C84C0D1FA9FE2BB472402D0A59760E8738197038AAE0299AA2F2926730`
- **Sửa lỗi bị đá ra ở Làng Cổ (`138`), Làng Truyền Thuyết (`162`), và Làng Địa Ngục (`177`) (#187):**
  - Đổi `Cổ lệnh (490)` và `Truyền thuyết lệnh (833)` gửi đúng gói `MAP_CLEAR (-16)` thay vì `-22` (`CHAT_PRIVATE`).
  - Đóng gói sẵn đủ 34 map `map/160..193` vào cả 2 JAR Normal & Low và nâng vòng preload `en.<clinit>()` lên `194`, loại bỏ hoàn toàn lỗi race khi tải map async `-28/-109`.
  - Siết bán kính cổng `WP[0]` tại Làng Cổ (`138`) về `24px` để điểm spawn `(109, 408)` không kích nhầm cổng ra khu săn.
- **Mở rộng nâng cấp Trang bị thú cưỡi, Thú cưỡi, Trang bị vĩ thú, Vĩ thú, Yoroi + sửa treo NPC:**
  - Mở thêm mục **`Tinh luyện`** ngay tại **NPC Kenshinto (`6`)** ở mọi làng (song song với **Kagai `32`** ở 3 trường).
  - Hỗ trợ **Tinh luyện vật phẩm (UI 44)** cho **Yoroi (`type 12`)**, **Trang bị thú cưỡi (`type 29..32`)**, và **Trang bị vĩ thú (`type 35..38`)**; tự khởi tạo dòng độ tinh luyện `85 = 0` và chỉ số chuẩn nếu đồ rơi chưa có sẵn dòng `85`.
  - Bổ sung 2 nút nâng cấp trực tiếp **`Thăng sao thú cưỡi`** và **`Nâng cấp Vĩ thú`** ngay trong menu `Tinh luyện` tại Kenshinto/Kagai kèm hướng dẫn chi tiết.
  - Sửa lỗi treo hộp thoại `"Xin chờ"` khi bấm **`Nói chuyện`** vào các NPC không có dòng thoại gốc (Soba `20`, Matsurugi `23`, Deidara `40`, Trưởng Làng Địa Ngục `48`, v.v.).
- **Khôi phục độ mượt Auto tàn sát & Auto nhiệm vụ hằng ngày như `v1.26.93`:**
  - Xóa thao tác ép dịch chuyển `m.a(mob.g, mob.h)` trước `CMD 60`; chỉ giữ đồng bộ nhẹ tọa độ chưa gửi `(m.ao, m.ap)`.
  - Giới hạn logic né TA/TL cục bộ chỉ chạy khi bật bộ lọc quái trong Tàn sát (`ek` với `roleMask >= 0`), giữ nguyên luồng mượt của `v1.26.93` cho Tàn sát All và Auto NVHN, đồng thời chặn xung đột đổi khu qua lại.
- **Bổ sung hướng dẫn chơi Multiplayer trên nhiều máy Nokia E5 / E72.**

## v1.26.95 (17/12/2026)

- **Sửa lỗi không mở được ứng dụng trên Nokia E5 / E72 ở bản v1.26.94.**
- **Sửa phân loại Quần Sixgirl và các bộ Cải trang / Thời trang (Sixgirl, Buffalo, Rube, Sumil, Fairies, Anime...) về đúng ô Trang bị 2**, mặc vào không còn thay thế trang bị +16 ở Trang bị 1.

## v1.26.94 (16/12/2026)

- **Phím cách khi chat & phím tắt kỹ năng trên E72/E5** — Sửa phím Space (`32`) gõ mượt trong khung chat và ô nhập liệu kể cả khi không ở chế độ QWERTY; đổi 3 phím gán kỹ năng từ `Q W E` sang `" ( )` để đồng bộ với di chuyển bàn phím số và không còn xung đột chữ khi chat.
- **Sửa crash & tàng hình khi mặc Khẩu Trang (`921`)** — Định tuyến Khẩu Trang (`921`) sang trang bị 2 (TB2), tự động sửa các file save cũ đã bị kẹt ở ô mặt nạ khi đăng nhập và chặn lỗi chỉ số `part` âm ở bộ vẽ nhân vật.
- **Vào Làng Cổ (`490`) và Làng Truyền Thuyết (`833`) ổn định** — Gửi lệnh làm sạch map trước khi dịch chuyển và sửa lỗi đóng sớm stream `MAP_INFO` khi tải map template `>= 160` (như Làng Truyền Thuyết `162`), hết bị đá văng ngay khi vào map.
- **Nhiệm vụ đào bảo (`233..235`)** — Bấm Sử dụng item bản đồ sẽ tự mở popup hiển thị hình bản đồ kho báu ngay lập tức.
- **Thất thú ải mở đánh tự do** — Gỡ giới hạn lịch cố định/chờ 30 phút và bổ sung chế độ đánh solo khi tắt Bot để hoàn thành ải nhận Rương Thất Thú làm nhiệm vụ.
- **Ninja tài năng (Kanata) & Ninja đệ nhất (Guriin)** — Gán đúng cờ phe PK (`4` vs `5`) cho người chơi và đối thủ trong đấu trường Kanata (tự trả về `0` khi kết thúc) để PK bình thường; nối menu Ninja đệ nhất tại NPC Guriin `[22]` sang Thiên Địa Bảng.
- **Auto tàn sát hết kẹt "Né" & hết lặp đổi khu khi né TA/TL** — Đồng bộ tọa độ trước đòn đánh sau chuyển map để tránh server báo miss `"Né"` vĩnh viễn; khi bật né Tinh Anh/Thủ Lĩnh sẽ ưu tiên tìm quái thường an toàn trong khu hiện tại trước và giữ cooldown đổi khu `1,5s` chống treo máy.
- **Mở khóa KC Nhặt & sửa Item Del / Item Throw trên E5/E72** — Bỏ trần cứng `150px` khi chơi offline để tôn trọng đúng `KC Nhặt` đã cài; lưu cấu hình RMS cho Item Del/Throw, sửa lỗi lệch chỉ số con trỏ danh sách và cho chạy dọn đồ định kỳ ngay cả khi chưa bật Auto train.
- **Sửa lỗi Chuyển hóa trang bị (`270`/`271`) trừ `-2` & không cập nhật UI** — Đọc không dấu vị trí ô hành trang `>= 128` (hành trang 180 ô) ở gói `-88`, đồng bộ hoàn trả vật phẩm qua `StackClient` khi đóng/đổi ô và cho phép gộp lại stack có hạn sử dụng khi hủy/trả về.
- **Mở rộng rương đồ NPC Kamamura lên 120 ô** — Tăng từ `30` lên `120` ô chứa với định dạng lưu đuôi `BOX2` tương thích ngược hoàn toàn với save cũ.

## v1.26.93 (15/12/2026)

- **Danh hiệu hiển thị và cộng đủ chỉ số** — Khôi phục bộ chỉ số mặc định cho toàn bộ danh hiệu; tự bổ sung lại chỉ số cho các danh hiệu cũ (0 dòng) khi xem thông tin (CMD 42), mặc vào hoặc tính chỉ số nhân vật, đồng thời vẫn giữ chặn lớp vẽ mặt bị lỗi.
- **Pet gia tộc có chỉ số riêng theo loại và cấp bậc** — Các pet gia tộc (`583..589`: Hải Mã, Dị Long các bậc và Dị Long chúa) được cấp riêng chỉ số `St lên quái` và `St lên người` thay vì rơi về cùng bộ chỉ số pet mặc định; pet gọi từ kho gia tộc vẫn giữ nguyên chỉ số đã nuôi.
- **Sửa lỗi chồng vô hạn icon buff trên thanh HUD** — Chống thêm trùng hàng buff cùng ID hiệu ứng ở phía client (như `Lửa vô hình` chồng hàng loạt icon không có bộ đếm), đưa gói thêm/sửa/xóa hiệu ứng (`-30/-101,-100,-99`) vào nhóm gói ưu tiên không bị rớt khi hàng đợi chiến đấu đầy, và chỉ gỡ theo dõi xóa hiệu ứng sau khi đã giao gói thành công.

v1.26.93 (bản offline/low cập nhật 15/12/2026)
- **Danh hiệu hiển thị và cộng đủ chỉ số** — Khôi phục bộ chỉ số mặc định cho toàn bộ danh hiệu; tự bổ sung lại chỉ số cho các danh hiệu cũ (0 dòng) khi xem thông tin (CMD 42), mặc vào hoặc tính chỉ số nhân vật, đồng thời vẫn giữ chặn lớp vẽ mặt bị lỗi.
- **Pet gia tộc có chỉ số riêng theo loại và cấp bậc** — Các pet gia tộc (`583..589`: Hải Mã, Dị Long các bậc và Dị Long chúa) được cấp riêng chỉ số `St lên quái` và `St lên người` thay vì rơi về cùng bộ chỉ số pet mặc định; pet gọi từ kho gia tộc vẫn giữ nguyên chỉ số đã nuôi.
- **Sửa lỗi chồng vô hạn icon buff trên thanh HUD** — Chống thêm trùng hàng buff cùng ID hiệu ứng ở phía client (như `Lửa vô hình` chồng hàng loạt icon không có bộ đếm), đưa gói thêm/sửa/xóa hiệu ứng (`-30/-101,-100,-99`) vào nhóm gói ưu tiên không bị rớt khi hàng đợi chiến đấu đầy, và chỉ gỡ theo dõi xóa hiệu ứng sau khi đã giao gói thành công.
- Hai JAR đã được ký RSA-2048, kiểm tra SHA-256 và vượt qua cổng kiểm thử gói Normal/Low cùng bộ test runtime danh hiệu, pet gia tộc và hiệu ứng buff.

v1.26.92 (bản offline/low cập nhật 05/12/2026)
- **Đăng bán Shinwa trên máy phím cứng** — Xác nhận giá đăng đúng món lên Shinwa. Hủy chọn giữ đồ trong túi. Khi đăng thành công, món đồ được chuyển lên danh sách theo giá đã nhập và trừ đúng phí đăng.
- **KC Nhặt và Item Nhặt** — Hút VP dùng khoảng cách đã đặt. Đá cấp 1 hiển thị trong danh sách, lưu được và có thể xóa.
- **Sử dụng trang bị và vật phẩm** — Thao tác chọn đúng món đang tô sáng. Hộp xác nhận tiếp tục theo món đã chọn nếu nó đổi ô trong túi. [Báo lỗi #183](https://github.com/KhanhNguyen9872/Ninja_Server_Termux/issues/183)
- **Khởi động trên giả lập** — Thêm đường đọc bù khi gói khởi động bị chậm. Nếu mất phản hồi chọn nhân vật, vòng chờ đóng và game hiện thông báo thử lại. [Báo lỗi #184](https://github.com/KhanhNguyen9872/Ninja_Server_Termux/issues/184)
- Hai JAR đã được ký và kiểm tra SHA-256. Các thao tác phím cứng được kiểm ở 320×240 trên MicroEmulator. Cả Normal và Low đã vào được map 22 trên bản AngelChip desktop dùng để kiểm.

v1.26.91 (bản offline/low cập nhật 04/12/2026)
- **Xem thuộc tính trang bị trên máy phím cứng** — Cuộn tới được những dòng cuối trên màn hình 320×240 như Nokia E72 và E5. Nút **Xem** trong cửa hàng vẫn hoạt động. [Báo lỗi #182](https://github.com/KhanhNguyen9872/Ninja_Server_Termux/issues/182)
- **Kho gia tộc** — Đồ gửi tới nhân vật ở slot khác vào đúng hành trang. Túi đầy thì kho giữ nguyên. Khi ghi save lỗi, giao dịch có thể khôi phục và chỉ báo thành công sau khi lưu xong.
- **Rikudou và Gia tộc chiến** — Lệnh săn boss giữ mục tiêu, bản đồ, tiến độ và lượt sau khi nạp lại. Bot được mời theo đội vào trận, qua khu kết quả và về vị trí cũ.
- **Nhiệm vụ** — Khoáng thạch, nấm và tinh thể băng hồi theo đợt của từng khu. Lấy nước, đào bảo vật và câu cá có thông báo bắt đầu chờ và tự đóng khi hoàn tất hoặc hủy.
- **Phòng Multiplayer** — Hết trận, người tham gia được trả về đúng map, khu và tọa độ trước trận. Aisubaagu 42 có nội tại hợp lệ có thể trói người chơi ngoài tầm mà không trừ HP hoặc MP. Các thay đổi này cần relay Multiplayer đã cập nhật.
- Hai JAR đã được ký và kiểm tra SHA‑256. Đã kiểm thao tác cuộn trên MicroEmulator ở 320×240.

v1.26.90 (bản offline/low cập nhật 03/12/2026)
- **Xem đồ trong cửa hàng trên máy phím cứng (Nokia E71, E72, E5)** — Hiện nút **Xem** ở giữa thanh phím và thêm mục **Xem** trong menu Mua, giúp xem rõ thông tin vật phẩm trước khi mua.
- **Chiến đấu, thú cưng và phân thân** — Sửa tầm hồi sinh của Quạt, điểm kinh nghiệm của Mưa Băng, hồi chiêu và hiệu ứng trói chân của Aisubaagu. Thú cưng đánh được cả boss đơn (Thập Vĩ, Thất Thú Ải, Thử thách một mình) và hỗ trợ khi đang điều khiển phân thân.
- **Nhiệm vụ và nhặt đồ** — Câu cá, đào bảo vật, lấy nước và nhặt nấm có đủ thời gian chờ và dừng lại nếu bị quái đánh; tự tìm lại đồ nhiệm vụ nếu đổi ô trong hành trang; phạm vi nhặt đồ chính xác hơn.
- **Sự kiện và bản đồ** — Sửa lượng máu bị trừ khi trời lạnh sự kiện Noel và khi ngạt thở trong Lãnh địa gia tộc; sửa quà săn Tà Thú cho đúng sự kiện.
- **Gia tộc và tổ đội** — Hiện đúng ngày lập gia tộc, chia được đồ từ kho gia tộc cho thành viên bot đang online, sửa nhiệm vụ tổ đội Rikudou và sửa lỗi mời/vào Gia tộc chiến trong phòng chơi chung.

v1.26.89 (bản offline/low cập nhật 30/11/2026)
- Hành trang và rương đồng bộ lại toàn bộ ô sau khi sắp xếp. Đã kiểm tra túi 180 ô, chồng 65.535 vật phẩm và số lượng còn lại sau khi dùng hoặc bán một phần.
- Khi Item Del chạy cùng lật hình hoặc mở quà sự kiện, các thao tác tự động chờ khi hàng đợi cập nhật dồn lại. Item Del bỏ qua yêu cầu nếu ô đã đổi. Client điền ô thưởng sau khi đọc đủ dữ liệu, và tự đồng bộ lại hành trang cùng số Yên nếu lỡ gói cập nhật.
- Sơn Hải Vực dừng quét sau một lượt qua các khu khi hết mục tiêu hợp lệ. Auto đánh tiếp khi gặp quái phù hợp. Đã kiểm tra cả tuyến chọn sẵn và chuyển khu thủ công.
- Hang 9x dùng đúng bộ lọc Thường, Tinh Anh, Thủ Lĩnh và quái chỉ định. Auto chờ ở phòng chưa dọn khi bộ lọc loại hết mục tiêu. Boss phù hợp vẫn cộng điểm và tiếp tục tiến trình phòng.
- Giảm lượt vẽ thừa cho chữ và bản đồ, tái sử dụng dữ liệu đọc từ gói tài nguyên và nội dung hiển thị của quái đang chọn.
- JAR Normal và Low đã ký và kiểm tra SHA-256. Cả hai bản mở lại được save RMS từ bản trước trong kiểm thử trên MicroEmulator.

v1.26.88 (bản offline/low cập nhật 27/11/2026)
- Sửa lỗi 1 con quái mỗi map có HP bất thường (lên tới 11,4M ở quái thường hoặc 1,14 tỷ HP ở Thủ Lĩnh): `originalRandomMobHp` đã chia lại hệ số `200x` khi slot Tà Thú được hạ thành quái thường/Tinh Anh/Thủ Lĩnh ở các khu không chia hết cho 5 (Khu 1–4...), đồng thời khôi phục thời gian hồi sinh `20s`/`40s`. Tà Thú thật ở khu chia hết cho 5 (Khu 0, 5, 10...) vẫn giữ nguyên `200x` HP và hồi sinh `300s`.
- Sửa giao diện 352x416 (nút menu 3 gạch đè lên số cấp độ góc trên trái), sửa hiện chữ `"Né"` khi đánh hụt lên quái, và chỉnh phạm vi nhặt tự động (`autoRange`).
- Sửa lỗi phân thân / đánh quái: bỏ cơ chế tự dịch chuyển khi né quá nhiều (`autoAvoid`), Tiêu đánh nhanh không bị kẹt hồi chiêu do lệch nhịp nhẹ, phân thân đi theo chủ khi dùng `CMD 119` để không đứng ngoài tầm đánh hụt, và phân thân Quạt không còn đốt 2.000 MP vô ích vào chiêu 72 hay ghi đè buff 51/52 mạnh hơn của chủ.
- Sửa sự kiện Virus Koro (hiện đúng pet Virus `233`, báo rõ `-80%` sát thương, về Làng/Trường tự giải độc và trả lại pet đang đeo), sửa lỗi Khai Hóa nhánh 4 dòng cộng nhầm chỉ số, và thêm chỉ số mặc định cho bí kíp `397..402` + cache revision `CustomLook`.
- Tối ưu hiệu năng CPU và bộ nhớ: thay thế `Hashtable`/`Integer` boxing bằng bảng hash mở địa chỉ (open-addressing) trên `OfflineOnlineWorld`, `OfflineOnlineRemoteActors`; cache lazy bộ đếm mob/player/drop; cache digest FNV-1a trong `OfflineBots`; `OfflineCharacterSaves` đọc/ghi journal bằng thao tác byte trực tiếp và bỏ qua ghi flash khi payload trùng lặp; `pumpPetPve` gửi gói byte cố định không cấp phát stream; `updateMobs` chỉ kiểm tra target online khi đang ở chế độ online.
- JAR Normal và Low đã re-seal/verify; file lưu cũ vẫn chơi tiếp được. Nên sao lưu file lưu trước khi cập nhật.

v1.26.87 (bản offline/low cập nhật 26/11/2026)
- Bản này đóng toàn bộ P0/P1 từ đợt audit NSO_FINAL ngày 26/11: 114 mục ĐÃ SỬA, 0 bỏ dở, 14 miễn (có xác nhận vận hành). Trang tải dùng file `.87`.
- Lưu game: sửa lỗi store record 3 bị ghi đè sai; phân thân không còn kẹt trạng thái "dirty" sau khi lưu.
- Hộ tống/Pháo hoa: tách đúng portGap hộ tống và pháo hoa, không còn dùng nhầm.
- Mua đồ: hoàn tiền đúng khi túi đầy giữa chừng; seal/manual refund đúng lượt.
- Gia tộc Online: quỹ pet gia tộc đúng; kết nối lại (reconnect resume) không còn báo không có phiên cũ.
- Hiệu ứng: id 0–255 được xử lý đúng; bot không còn dùng nhầm hiệu ứng 19/20; giảm sát thương Noel/Koro đúng thứ tự.
- Admin gift: kiểm tra chỗ trống trước khi trao; boss tổ đội đúng thứ tự đánh; thưởng boss đúng người.
- Halloween: tách đúng trường hung/vinh; hộp ma quỷ không còn mất hộp hoặc mất chìa; hang Nymoz yêu cầu đúng thiệp mời.
- Pet: nhịp PvE và PvP đúng cadence; lọc quái đúng map trước khi đánh.
- Mid-Autumn: bỏ bậc thưởng đã hết, không còn trao nhầm đồ ngoài danh sách.
- Sự kiện cũ: fallback menu đúng; trứng hang 177 được giữ khi rời map; bảng pháo hoa/Tết không còn gộp điểm sai.
- Noel: vật phẩm NOEL_GOLD2/người tuyết vàng dùng đúng bảng quà.
- JAR Normal và Low đã re-seal/verify; file lưu cũ vẫn chơi tiếp được. Nên sao lưu file lưu trước khi cập nhật.

v1.26.86 (bản offline/low cập nhật 25/11/2026)
- Bản này sửa 5 lỗi người chơi báo trong log Discord + ảnh chụp màn hình. Trang tải dùng file `.86`.
- Nokia E72: thêm watchdog authority worker, gỡ deadlock `WORKER_LOCK`/`REQUEST_LOCK`, hạ ưu tiên burst để UI không bị đói, bulk-read nhớ chunk quá cỡ, chỉ đánh dấu loaded sau khi đọc xong, không thoát MIDlet khi release-gate gặp OOM tạm thời. Giữ các frame khởi động `-28`/`-30/-127`/`-30/115`/`31` khi UI lag.
- Buff Admin: `Item.sys` trả đúng `1 = Hỏa`, `2 = Thủy/Băng`, `3 = Phong`; hết cảnh chọn Hỏa ra Phong.
- Danh hiệu: bỏ 5 mapping nhầm sang atlas thân `206..210` (hết xoáy tím che mặt); thêm mục "Danh hiệu: Hiện/Ẩn" trong Tùy chỉnh ngoại hình, tương thích save cũ.
- Nâng cấp: client trả trần `16`, `p003.bin` dùng `MAX_PERCENT[15] = 2`; hết UI `(+16) -> (+17)` và crash `ArrayIndexOutOfBoundsException: 16`.
- Đá nâng bí kíp `834/835/836`: đã đối chiếu, khớp `NSO_FINAL`, không cần sửa.
- JAR Normal và Low đã re-seal/verify; file lưu cũ vẫn chơi tiếp được. Nên sao lưu file lưu trước khi cập nhật.

v1.26.85 (bản offline/low cập nhật 25/11/2026)
- Bản này gộp toàn bộ đợt sửa lỗi lớn tháng 11: 111 mục audit NSO_FINAL và đợt rà lại ngày 25/11. Trang tải đã bỏ file `.84`, dùng file `.85`.
- Túi 180 ô: không còn crash hoặc hiện chỉ số âm khi mở túi/đọc dữ liệu nhân vật.
- Hũ Kem Dầm: trả đúng 10–15 triệu EXP và luôn có vật phẩm thưởng.
- Nâng cấp trang bị, ghép đá, tinh luyện, trả nhiệm vụ ngày, luyện pet, Shinwa, chế tác, Khai Hóa... chỉ được tính khi đã lưu xong; mất điện giữa chừng không còn mất đồ/mất tiền.
- VXMM/CLTX: không còn tràn số khi đặt cược lớn, giữ được cược sau khi thoát game, không hoàn cược sai khi đang Online.
- Chặn dup Đá cấp 9 và Ngọc Rồng; bù ô trống Ngọc 1–6 Sao; lưu điểm phân thân đúng.
- Cải trang/mặt nạ vĩnh viễn dùng được; thú cưỡi 1238/1239 giữ vĩnh viễn; khảm ngọc hỗ trợ đá xếp chồng đúng.
- Hóa Hình không nhận đồ đã hết hạn; danh hiệu và dòng chỉ số sinh đúng như bản gốc; tỷ lệ mặt nạ hổ 1/6; trang bị thú cưỡi giữ đúng trường hợp 0 dòng.
- Fujuka: bình HP trong hang gương không còn crash; gương hồi HP đúng.
- Sự kiện Hè: Diều Giấy/Diều Vải trả đúng bảng thưởng, không còn mất vật phẩm mà nhận 0.
- Chiến đấu: phân thân đánh đúng mục tiêu/sát thương, không đánh quái khi đang ẩn; pet PvP dùng đúng phòng thủ của người bị đánh; đòn Choáng Phong không bị giảm sai.
- Hibikou kiểm tra đủ điều kiện; đòn đánh nhiều mục tiêu đánh đủ số mục tiêu; EXP tổ đội chia đúng; tháo/đeo đồ không còn tràn HP/MP.
- Nymoz: tính đúng kháng hệ, hiệu ứng cháy/băng, Huyết Ấn và đòn đánh của phân thân lên boss.
- Santa Noel: xuất hiện đúng 24/12 22:00 – 25/12 02:00 (GMT+7), đúng 12 map, rải quà và chat theo nhịp; hộp quà được khóa đúng.
- Gia Tộc Chiến: dùng đủ 8 map gốc, trận 30 phút, chờ 2 phút tại map 117, hoàn 95% khi hòa.
- Bảng tổng kết Chiến Trường hiện top 10 gồm cả 12 bot, đúng điểm và phe.
- Hang 65 hết giờ không còn tặng thưởng AFK; Hang 35–75 cộng điểm sushi đúng; Hang 95 không cộng điểm.
- Làng Địa Ngục 177–179 dùng đúng bảng rơi đồ thường và boss.
- Nhiệm vụ ngày, Ngọc Rồng, VĐMQ, Thí luyện... sửa các trường hợp tính sai hoặc không nhận.
- Sự kiện/NPC: Hoa Thiên Điểu/Dạ Yến, Bướm Vàng, VKBOSS, Sea Games, bánh mì Cô Hồn, bánh chưng/bánh tét, Halloween, Trung Thu, Ruy Băng 8/3 và 20/10... sửa lỗi thưởng/điểm/thời gian.
- NPC Hiệu trưởng không còn bị reset sai.
- Lưu game: sửa lỗi "Chơi tiếp" hiện nhầm khi file lưu rỗng; đổi tên tài khoản được lưu đúng; backup thêm 3 store CustomLook.
- Okane ưu tiên biên nhận và xóa dòng đúng; phân thân không còn kẹt trạng thái "dirty" sau khi lưu.
- Lệnh tổ đội Online vào đúng chỗ; chat CMD 24 đọc đúng tiếng Việt.
- Bản máy yếu: không còn tạo luồng audio vô ích; chỉ sửa đúng hai chỗ hằng số bảo trì, không đụng nhầm hằng số khác.
- File lưu cũ vẫn chơi tiếp được. Nên sao lưu file lưu trước khi cập nhật.

v1.26.84 (bản offline/low cập nhật 23/11/2026)
- Bản thường dùng cách nén ưu tiên máy đọc nhanh, nên file lớn hơn .83 khoảng 4,3 MB; bản máy yếu `_low.jar` thì nhỏ hơn và nhẹ hơn.
- Sửa lỗi có thể mất đồ hoặc mất tiền nếu game bị ngắt đúng lúc nâng cấp trang bị, ghép đá, tinh luyện, trả nhiệm vụ ngày hoặc luyện pet. Giờ thao tác chỉ được tính khi đã lưu xong; lỗi giữa chừng thì giữ nguyên như trước.
- Sửa lỗi khi phân thân đi theo: đồ rơi và kinh nghiệm tính theo đúng cấp của nhân vật chính, không lấy cấp phân thân.
- Sửa lỗi phân thân đang được điều khiển cộng nhầm nhiệm vụ ngày, Tà thú và Danh vọng cho nhân vật chính. Đánh bằng phân thân giờ không còn tính công cho nhân vật chính.
- Sửa lỗi hiển thị tên nhân vật khi phân thân đánh nhau, để đòn đánh và phản đòn hiện đúng người.
- Sửa phản đòn của trang bị để hoạt động cả khi đánh thường lẫn đánh hỗn hợp.
- Sửa thứ tự giảm sát thương khi có hiệu ứng Noel/Koro và giảm sát thương của trang bị, để ra đúng số sát thương như bản gốc.
- Thiếu MP giờ vẫn bắt đầu hồi chiêu như bản gốc, thống nhất giữa đánh thường và đánh hỗn hợp.
- Sửa lỗi xóa/tạo nhân vật làm lẫn điểm sự kiện hoặc dữ liệu phân thân giữa các nhân vật.
- Sửa lỗi bán kiếm nhận ở Tajima thành Yên miễn phí; bán lại giờ chỉ nhận đúng giá của món đồ.
- Sửa lỗi gia hạn item lần thứ hai sau khi đã gia hạn 64 món khác.
- Phục sinh phù 1074 dùng đúng: trừ 1 món và hồi sinh tại chỗ ở map 169 như bản gốc.
- Tăng sức chứa hiệu ứng từ 16 lên tới 128, không còn mất hiệu ứng đang có khi thêm hiệu ứng mới. Máy dò oan hồn tính đúng tổng thời gian, không cộng dư.
- Sửa bộ pet/lồng đèn: đeo pet, đăng nhập và triệu hồi phân thân sẽ gỡ Phục sinh phù đúng như bản gốc; Máy dò không còn nuốt Thí luyện; thức ăn không còn hồi dư HP/MP khi đang đeo pet.
- Hiệu ứng Quạt nhận đúng đồng đội ở sát mép tầm và cả đồng đội đang chết, giống bản gốc.
- Giảm số lần lưu khi farm và khi làm nhiều thao tác liên tiếp, đỡ giật và đỡ mất dữ liệu.
- Bản máy yếu `_low.jar` nhỏ hơn khoảng 2,4 MB: bỏ 72 ảnh nền không dùng, bỏ 69 bảng dữ liệu không dùng, ảnh nhỏ dùng 24 màu còn ảnh lớn 32 màu, giảm bộ nhớ đọc file và giảm nhịp xử lý nền. Vẫn giữ 5 bot online và lưu bảng bot mỗi 15 giây.
- File lưu cũ vẫn chơi tiếp được. File lưu tạo bằng .84 có thêm thông tin giá bán/gia hạn của vật phẩm; nếu muốn quay lại bản cũ hơn, hãy sao lưu file lưu trước.

v1.26.83 (bản offline/low cập nhật 19/11/2026)
- Bản thường giữ gameplay, audio và tài nguyên đầy đủ.
- Thêm `NinjaSchoolOffline_v1.26.83_low.jar` cho Nokia E71 và máy ARM11 yếu: bỏ audio, bỏ decode background/atmosphere, chạy một authority worker và giới hạn tối đa 5 bot nền online.
- Bản low quantize PNG trong resource pack xuống 32 màu nhưng giữ nguyên kích thước sprite; các pack nóng được để STORED để giảm tải inflate trên CPU chậm.
- Buff Quạt dùng đủ giá trị option của skill, bỏ phép trừ 3% theo point; bonus option 66 từ trang bị vẫn được cộng.
- Khi tắt Bot, cả bản thường và bản low đều dừng bot.

v1.26.34
- Chẵn lẻ, BlackSaturday, .... tại làng Tone
- Sửa lỗi ảnh cải trang mới
- Sửa lỗi hang động
- Sửa lỗi sắp xếp hành trang, nhặt sushi,...
- Tối ưu game
- Update thiên địa bảng và nhiều thứ khác
- File danh sách vật phẩm đã được cập nhật
- LƯU Ý, SAVE CŨ CÓ THỂ SẼ KHÔNG TƯƠNG THÍCH HOÀN TOÀN VỚI PHIÊN BẢN NÀY, KHUYẾN NGHỊ NÊN RESET DATA VÀ CHƠI LẠI, CÓ THỂ CHƠI TIẾP NHƯNG VẬT PHẨM NÀO BỊ LỖI HÃY BỎ NHỮNG VẬT PHẨM ĐÓ ĐI VÀ NHẬN LẠI CHÚNG

v1.26.37
- Sửa khai hỏa lv9
- Thử sửa deadlock, 0 HP nhưng không kiệt sức
- Sửa thiếu effect 215

v1.26.38
- Sửa lỗi tẩy tiềm năng / kỹ năng tại NPC Hiệu trưởng bắt bật cheat
- Tăng tỉ lệ NLSK
- Tối ưu game

v1.26.39
- Giảm 50% giá bot bán tại shinwa
- Sửa lỗi hồi bình HP tự động
- Tối ưu game, đọc hình ảnh
(NEW) Fix hành trang 180 ô

v1.26.40 (Discord @joyful_hummingbird_45671 & @whatisthatowo)
- Trung Thu/Kamakura và Shinwa
- Cache512 LRU 512 entry.
- Auto target, thiếu MP, skin NPC, Shinwa 12 tab.
- Activity point, đổi trường, drop, market expiry.
- Lỗi skill 50 gây damage cao hơn skill 70/80 và cách sửa.

v1.26.41
- Ra mắt chế độ chơi nhiều người (multiplayer beta).
- Thêm phòng chơi, chat, tổ đội, bang hội, giao dịch và đánh quái cùng nhau.
- Đổi trường được hoàn trả đầy đủ điểm tiềm năng.
- Tẩy tiềm năng không còn mất 5 điểm ban đầu.
- Không còn hiện lặp thông báo nhận/nhặt vật phẩm.
- Tăng nhẹ sát thương skill cấp 50, mạnh hơn skill cấp 30 nhưng vẫn yếu hơn skill 70–80.
- Bỏ giới hạn bản đồ theo nhiệm vụ, có thể di chuyển tự do.

v1.26.42
- Đồng bộ sự kiện, bot, chat và ngoại hình theo Multiplayer.
- Sửa lỗi chuyển khu trên các map.
- Vật phẩm rơi được chia đúng theo bản đồ/khu và bảo vệ người nhặt.
- Sửa Chuyển tinh thạch và NPC Kenshinto.
- Sửa lỗi đứng game khi lên cấp 130.

v1.26.43 (Thanks Discord @joyful_hummingbird_45671)
- Sửa lỗi vấn đề bộ nhớ cache khi treo lâu.
- Quái và boss ở VĐMQ, Làng Cổ, Làng Truyền Thuyết rơi đồ đầy đủ hơn.
- Quái đúng cấp có thể rơi 1–2 Lượng.
- Đi nhóm được chia kinh nghiệm ngay trong lúc đánh.
- Phân Thân Lệnh gộp được số lượng và không bị trừ thêm khi gọi lại phân thân đang hoạt động.
- Điều chỉnh quà Trung Thu, gia hạn Kamakura và sửa lỗi đổi trường, tẩy điểm.
(UPDATE) Sửa lỗi bị đồ sát nhưng chưa lưu Thù địch, Sửa lỗi điểm hiếu chiến, Hổ trợ 1 số vật phẩm lưu 1 ô nhiều số lượng, Sửa lỗi xem thông tin người chơi, Sửa lỗi upgrade item

v1.26.44
- Nâng cấp tối đa lên 200; từ cấp 160 đến 199 nhận gấp đôi kinh nghiệm.
- Có thể cày đến cấp 200 tại sáu khu vực cuối, quái mạnh dần theo từng khu vực. (Sinh Tử Kiều, Nhân Duyên Lộ, Hoang Trấn, Mài Tâm Lộ, Bát Thụ Hoang Lâm và Cửu Mộc Hoang Kiều)
- Sửa phân thân báo thiếu MP, bị quái đánh nhầm và tự kiệt sức. Khi hồi sinh vẫn giữ phân thân cho đến lúc hết hạn hoặc tự chuyển về chủ thân.
- Hoàn thiện Ngọc Rồng 7 sao, tăng cơ hội nhận Phân thân lệnh và Sách võ công 9x tại Vùng Đất Ma Quỷ.
- Sửa Hỏa Kỳ Lân thiêu đốt quá mạnh và bổ sung hướng dẫn nhiệm vụ chính tuyến rõ ràng hơn.
- Sửa lỗi dùng một Nấm linh chi, thức ăn hoặc lệnh dịch chuyển nhưng bị mất cả chồng vật phẩm.
- Giảm Lượng thưởng TOP Trung Thu.

v1.26.45
- Sửa lỗi gộp nhiều vật phẩm khiến hành trang hiển thị nhầm món.
- Sửa lỗi có thể bán nhầm vật phẩm sau khi gộp hoặc sắp xếp hành trang.
- Giảm lượng thông báo kinh nghiệm, Lượng và vật phẩm nhận được khi treo lâu, giúp hạn chế giật và đơ máy.
- Sửa một số save cũ bị treo game sau khi chọn nhân vật.

v1.26.46
- Bình HP và MP giờ hồi đúng cho phân thân đang được điều khiển.
- Sửa lỗi tách/gộp vật phẩm.
- Túi đồ phía game và dữ liệu lưu luôn được sắp xếp giống nhau, tránh còn hai chồng vật phẩm sau khi gộp.
- Sửa lỗi game bị thoát khi mở **Menu → Tổng hợp → Tự động** trên bản `.45`.
(HOTFIX) sửa lỗi level 160 -> 161 bị treo, sửa lỗi hiệu ứng buff không tự xóa sau khi hết thời gian

v1.26.47
- Giảm tỉ lệ rơi sách võ công 9x về mức gốc.
- Sửa lỗi mất nhầm đồ khi sắp xếp hoặc bỏ đồ, nhất là trang bị thú và xe.
- Sửa lỗi dùng 1 món nhưng bị mất 2 món, cùng lỗi đếm sai số bình HP/MP.
- Sửa lỗi dùng nấm, đồ ăn và một số vật phẩm hỗ trợ cho phân thân.
- Sửa Áo tân thời nữ dùng nhầm hình chuyển động của nam.

v1.26.48 (Thanks Discord @joyful_hummingbird_45671)
- Menu Cài đặt có thể cuộn được bằng phím và cảm ứng.
- Sửa tự dùng skill hỗ trợ khi chưa bật tự đánh; cải thiện buff bot quạt.
- Sửa vứt nhầm đồ, giao dịch sai số lượng và icon hồi máu bị lặp.
- Đồ tăng kinh nghiệm sói/xe dùng đúng loại.
- Thêm chỉnh ngoại hình, lưu mẫu; hoàn thiện Akatsuki và hiển thị pet.
- Sửa lỗi chợ Shinwa của bot.
- Dịch chuyển trang bị xong thấy chỉ số mới ngay.

v1.26.49
- Sửa lỗi đăng nhập KStore

v1.26.50
- Sửa lỗi thú cưng chặn kinh nghiệm nhưng nhân vật vẫn nhận thêm kinh nghiệm.
- Sửa thanh máu/năng lượng bị đen hoặc hiển thị sai khi chỉ số quá cao.
- Tàn sát không còn tự bán Cải trang/Trang bị 2. Bạn vẫn có thể tự bán hoặc vứt đồ.
- Đổi map/khu sẽ kết thúc cừu sát, tỷ thí đúng cách.
- Khi mất kết nối lúc chơi cùng bạn bè, bạn có thể chọn nhân vật để vào lại. Không cho mở cùng một nhân vật ở hai nơi.
- Lưu riêng từng nhân vật, tránh mất tiến trình khi đổi nhân vật.

v1.26.51
- Sửa lỗi backup/restore KStore

v1.26.52
- Đưa cách tính sát thương các chiêu về đúng bản gốc, kể cả khi dùng buff Quạt hoặc ăn đan.
- Sửa lỗi chọn điểm trên bản đồ để tự đi vẫn bị nhiệm vụ chặn, dù đã đi được bằng người đưa ngựa.
- Sửa lỗi Bạch diện yêu không hiện trong danh sách chọn quái tàn sát.
- Những nơi yêu cầu nhập chữ 'confirm' để xác nhận nay chỉ cần gõ `ok`.
- Nhân vật cấp cao vẫn nhận được kinh nghiệm khi săn quái ở Làng cổ.
- Tăng Làng cổ lên 30 khu để thuận tiện chọn chỗ săn. Mua Cổ lệnh ở Goosho → Cửa hàng để vào.
- Sửa lỗi quái Làng cổ không cho Lượng khi nhân vật vượt cấp quái; mỗi con hạ được nhận 1–2 Lượng.
- Fix backup KStore

v1.26.53
- Khi nhân vật còn sống, thoát rồi vào lại vẫn giữ lượng máu và năng lượng đã lưu.
- Khi đang kiệt sức, thoát game hoặc thoát nhân vật rồi vào lại sẽ quay về làng và hồi đầy máu/năng lượng.
- Sửa lỗi không vào được nhân vật sau khi tạo hoặc tham gia phòng Multiplayer.
- restorefix: Sửa lỗi khôi phục KStore

v1.26.54
- Sửa lỗi tự tinh luyện và tự luyện tử tinh thạch không chạy khi nhiều viên được gộp vào cùng một ô.
- Chuyển hóa trang bị chỉ dùng 1 Chuyển hóa lệnh, giữ lại các lệnh còn lại trong cùng ô.
- Khi túi đầy và không còn chỗ nhận tử tinh thạch mới, luyện thạch sẽ báo để bạn dọn túi, không làm mất nguyên liệu.
- Fix joystick

v1.26.55
- Sửa lỗi vào Multiplayer làm gia tộc bị reset về cấp 1, mất Xu và mất đồ trong kho.
- Thêm bật/tắt thông báo EXP và nhặt đồ tại NPC Admin, lưu riêng từng nhân vật.
- Rút ngắn thông báo, cho chạy nhanh hơn và bỏ dòng thưởng cũ khi nhận quá nhiều, tránh thông báo bị dồn lúc treo quái.
- Sửa số bình HP/MP cạnh nút dùng bình bị tăng sai khi nhặt thêm hoặc cập nhật lại túi đồ.
- Giảm 75% giá Xu và Lượng để nâng ngưỡng/nâng cấp Khai hóa. 
- Sửa hình một số loại quần ở Shinwa bị hiện như xe hoặc thú.

(UPDATE .55 - Thanks @joyful_hummingbird_45671)
- Port lệnh `as10`, `as20` để auto nhiệm vụ ban đầu.
- KStore save 6 -> 10 slot, thêm hổ trợ nhập tên save
- Hóa hình tại NPC Vua Hùng

v1.26.56
- Sửa lỗi lệnh `as10`, `as20` 
- Thêm tỉ lệ rớt lượng cho quái (ngoài làng cổ)
- Bỏ phần thưởng bình HP, MP và phúc nan nhẫn giả khi vừa tạo nhân vật mới

v1.26.57
- Sửa hiển thị hiệu ứng, cộng kinh nghiệm và tự chuyển lại phân thân khi hết giờ tự luyện.
- Nấm kết hợp nhân sâm cho đúng x4 trong 2 giờ.
- Khắc phục một số trường hợp phân thân không nhận nguyên liệu sự kiện và sách võ công.
- Sửa Ứng Long nâng mãi không đạt cấp tối đa.
- Phụ kiện sói/xe +3 tăng đúng chỉ số.
- Sửa một số lỗi bỏ/bán đồ bị kẹt “Xin chờ”.
- Hộp vũ khí 100 mở được đủ 6 loại.
- Giảm sức mạnh Hỏa Kỳ Lân; 
- Trang bị vĩ thú mới có chỉ số tăng theo cấp.
- Thêm cơ hội nhận mảnh trang bị 100 từ boss hang 95.

v1.26.58
- SYSTEM ERROR

v1.26.59
- Sửa lỗi crash khi tàn sát tại làng truyền thuyết,...
- Mở Làng Địa Ngục cho mọi cấp, với 12 khu săn quái cấp 160–250, càng vào sâu càng mạnh.
- Có đồ rơi tương tự Vùng Đất Ma Quỷ và Làng Truyền Thuyết nhưng ít hơn; thêm Chuyển tinh thạch và đá dùng để khai hóa.
- Tối ưu hiệu suất đánh quái.
- Sửa lỗi lag khi tàn sát skill 12x

v1.26.60
- Thêm 30 khu cho mỗi map tại làng địa ngục
- Sửa lỗi rớt đồ (nhân vật có lv thấp hơn quái chênh 12 lv sẽ rơi vp, còn nhân vật có lv cao hơn thì sẽ không)
- Giảm nâng ngọc chỉ còn 10% exp
- Tối ưu hiệu suất chọn đồ rơi

v1.26.61
- Sửa tự tinh luyện bị ngừng sau khi bán hoặc bỏ món đã chọn.
- Sửa lại map của làng Địa Ngục
- Chiến trường có thưởng khi đủ điều kiện.
- Kinh nghiệm luyện ngọc bằng 75% mức gốc.
- Tối ưu xử lý khi chiến đấu, nhặt đồ và lưu tiến trình.

v1.26.62
- Tối ưu vào nhân vật, lưu dữ liệu và tải map nhiều quái.
- Giảm xử lý thừa khi chiến đấu, nhặt đồ và bot săn boss.
- Giảm tải khi có nhiều người chơi, hạn chế dùng bộ nhớ không cần thiết.
- Khôi phục nhiều danh hiệu bị mất, sửa tên vật phẩm hiện “Noname”.
- Sửa tự làm nhiệm vụ chọn sai đồ để cường hóa và đổi khu liên tục khi nhặt nguyên liệu.
- Sửa tự lật bài bị kẹt “Xin chờ”, mở nhầm menu tổ đội và lỗi khi bấm xem thông tin.
- Bỏ thông báo “Hành trang đã thay đổi”, vẫn giữ kiểm tra để tránh bán hoặc vứt nhầm đồ.
- Đánh quái thấp hơn nhân vật quá 12 cấp không nhận lượng; vật phẩm vẫn rơi bình thường.

v1.26.63
- Tối ưu "Mở all" giúp mượt hơn
- Sửa lỗi "Noname" chưa áp dụng cho save cũ.
- Thêm "Auto danh vọng" trong MenuAuto. 
- Sửa lỗi cửa lãnh địa bị khóa làm treo ở màn hình “Đang tải”. 
- Tối ưu bot offline
- Người chơi ở map khác không còn bị kéo về map của chủ phòng.
- Đồng bộ nhân vật, quái, đồ rơi, chat, tổ đội, giao dịch và tỷ thí ổn định hơn.
- Sửa dữ liệu cũ còn hiện sau khi rời gia tộc, rời phòng hoặc vào lại phòng.
- Sửa lệch ID 806

v1.26.64
- No changelog

v1.26.65
- Sửa lỗi nhân sâm vẫn sử dụng được dù đã đạt cấp tối đa (lv200).
- Túi đầy sẽ chặn mua đồ cửa hàng, mở Trứng Vĩ Thú, nhận thưởng nhiệm vụ và nâng bí kíp; không còn bị mất tiền, mất nguyên liệu hoặc mất vật phẩm oan.
- Quà và phần thưởng tự động gộp vào các vật phẩm cùng loại đã có sẵn trong túi, kể cả khi túi đã hết ô trống.
- Mở Hộp vũ khí thần bí: rơi trang bị nâng cấp +12 đến +16 (hạn dùng 1-3 ngày), ngẫu nhiên dòng Tinh Luyện và Khai Hóa từ cấp 1 đến 9; sửa lỗi khiến hộp không rơi đồ khi ra chỉ số Tinh Luyện cao.
- Sửa lỗi gọt ngọc tự động khóa trang bị chưa khóa; đóng bảng nâng cấp sẽ hoàn trả đồ về đúng vị trí cũ trong túi.
- Sửa lỗi tính sai tỉ lệ khảm ngọc khi dùng nhiều đá cấp cao, tránh mất đá và tiền do lỗi tính toán.
- Nhận diện và kích hoạt đúng dòng thuộc tính Khai Hóa hệ Sức Mạnh trên trang bị.
- Khẩu trang có hạn sử dụng chuẩn 7 ngày khi nhận, không còn là đồ vĩnh viễn.
- Mặt nạ Santa có thêm lựa chọn "Tách" nhận lại 10.000 Hoa Tuyết ngoài lựa chọn "Trang bị".
- Khôi phục giới hạn sử dụng Bách Biến Lệnh trên toàn thế giới theo chuẩn server gốc.
- Chặn mua, bán, vứt đồ, nhặt đồ, nâng cấp và chuyển hóa khi đang giao dịch, tránh làm thay đổi vật phẩm đã chọn.
- Hủy giao dịch phải chờ máy chủ xác nhận mới mở khóa tài sản, tránh treo hành trang khi mạng chậm.
- Sửa lỗi giao dịch khi kết nối lại và chặn các thông báo hủy cũ đóng nhầm giao dịch mới.
- Mở rộng sức chứa gian hàng Shinwa lên 20 món (save version 43), trừ đúng 10% phí sàn khi bot mua hàng.
- Sửa lỗi đếm hàng bày bán Shinwa và lưu trữ trạng thái mua bán khi mạng chập chờn; không còn bị mất món hoặc kẹt tiền khi túi đầy.
- Thú cưỡi và phụ kiện mới tạo ra có đúng nhóm chỉ số công, thủ và thời hạn dùng.
- Khi thú cưỡi chính hết hạn sử dụng: nếu túi còn đủ chỗ trống, toàn bộ trang bị thú cưỡi đang mặc sẽ tự động tháo và cất an toàn vào túi đồ (ở trạng thái khóa), không bị mất đồ oan.
- Giá bán trang bị thú cưỡi tại cửa hàng chỉnh về 0 Yên theo đúng chuẩn gốc, tránh trục lợi tiền Yên.
- Ngoại trang thú cưỡi "Đệ nhất vinh danh" kích hoạt và hiển thị đúng hiệu ứng hào quang vinh dự riêng biệt theo từng môn phái.
- Trứng Vĩ Thú mở đủ 18 dòng thuộc tính mỗi bậc; tự động phát thông báo chúc mừng toàn server khi người chơi nhặt được Trứng Vĩ Thú.
- Dùng Tiến Hóa Đan cho thần thú chưa đạt cấp 100 sẽ hiện thông báo chặn: "Thần thú phải đạt cấp 100 mới có thể tiến hóa", tránh lãng phí đan.
- Sửa lỗi kẹt màn hình "Đang tải" khi bước vào cửa hang động chưa mở; hủy vào hang khi gặp lỗi lưu dữ liệu giúp giữ nguyên lượt đi.
- Không nhận quà hang động khi điểm tích lũy bằng 0, tránh mất lượt vô ích.
- Chỉ người đã vào đúng hang và còn ở trong hang lúc hoàn thành mới được nhận thưởng; người ngoài nhóm không còn nhận quà ké.
- Sửa thưởng Yên từ boss hang động; boss hang 95 có thể rơi mảnh trang bị cấp 100; kết nối lại không bị cộng trùng quà hoặc số lần hoàn thành.
- Sửa lỗi Lâm Thảo Dược trong Lãnh địa: thảo dược đợt sau xuất hiện đúng chỗ, duy trì hiệu lực 5 phút để đánh Bạo Quân.
- Đệ tử máy và phân thân gây đúng sát thương trong Lãnh địa, không bị giảm trừ sai.
- Người đã vào Lãnh địa có thể quay lại sau khi rời ra (người chưa vào không thể vào muộn); mở lại Lãnh địa đang chạy sẽ giữ nguyên thời gian còn lại.
- Đã rời hang động hoặc Lãnh địa sẽ không bị kéo ngược lại khi hết giờ hay chuyển đợt.
- Lượt vào Lãnh địa và lượt dùng Lệnh bài gia tộc được cấp lại đúng mỗi ngày.
- Bổ sung Điểm cống hiến tuần của gia tộc (tự động làm mới vào 00:00 thứ Hai hằng tuần) và thông báo khi nhận điểm cống hiến.
- Đổi Ấn tộc cấp 1 tại NPC Kanata: yêu cầu tối thiểu 1.000 điểm cống hiến tuần và 1 ô trống túi đồ (trừ đúng 1.000 điểm tuần khi đổi); cập nhật bài hướng dẫn Ấn tộc chi tiết tại NPC.
- Chặn đóng góp Xu khi quỹ gia tộc vượt 2 tỷ (tránh âm quỹ); đóng góp Xu có bước xác nhận, không trừ trùng tiền khi nhiều người cùng nộp.
- Mua đồ gia tộc vượt sức chứa của kho sẽ tự hủy và không trừ tiền quỹ.
- Bảng xếp hạng gia tộc hiển thị thêm số lượng thành viên thực tế trên giới hạn tối đa (vd: thành viên X/Y).
- Trang bị gia tộc khi phát cho thành viên có chỉ số ngẫu nhiên đúng khoảng, không còn luôn ra mức tối đa; giữ nguyên hạn dùng khi đồng bộ.
- Phát đồ gia tộc cho chính mình được máy chủ xác nhận, tránh đồ đã nhận lại xuất hiện trong kho.
- Chỉ tộc trưởng được nhận thưởng Thứ 7 đen tối; thưởng được cộng thẳng vào quỹ gia tộc khi chơi chung.
- Hoàn thành hang động, Lãnh địa và Thánh địa Fujuka được cộng đủ điểm cống hiến và kinh nghiệm gia tộc; nhân vật chưa có gia tộc không bị cộng điểm nhầm.
- Nhật ký hoạt động gia tộc hiển thị ngày giờ rõ ràng theo định dạng yyyy/MM/dd HH:mm:ss.
- Bổ sung đếm số mạng hạ gục / bị hạ (K/D) của bản thân và bot trên bảng điểm Chiến trường Hắc Bạch.
- Cơ chế giảm dần điểm Chiến trường khi hạ gục liên tục một mục tiêu bị hạ nhiều lần (tối thiểu còn 1 điểm thay vì 5 điểm), tránh cày điểm ảo.
- Hiển thị đúng danh hiệu Chiến trường theo mốc điểm: Học Giả (<200), Hạ Nhẫn (>=200), Trung Nhẫn (>=600), Thượng Nhẫn (>=1.500), Nhẫn Giả (>=4.000).
- Bảng xếp hạng Top Chiến trường Rikudou mở rộng 4 phân khúc cấp độ (50–70, 71–89, 90–110, 111–200), có đủ bảng Top Tuần và Top Tháng cho từng phân khúc.
- Áp dụng quy tắc hồi sinh quái 300 giây cho Chiến trường.
- Chặn dùng Lượng để hồi sinh tại chỗ trong các khu vực Lôi đài và Đấu trường, đảm bảo thi đấu công bằng.
- Lôi đài Kanata nâng mức cược tối đa lên 1.000.000 Xu; chặn tự thách đấu bản thân và thông báo rõ khi đối thủ không có mặt tại khu vực.
- Đánh và tỷ thí kiểm tra đúng vũ khí, MP, hồi chiêu, trạng thái và tầm kỹ năng; sát thương không còn bị tính vọt quá cao.
- Người chơi và nhân vật bot vừa hồi sinh có đủ 5 giây bảo vệ bất tử, không còn bị đánh trúng ngay khi sống lại.
- Sửa phản sát thương khi đấu với bot; sửa xác suất phản đóng băng của Kunai không vượt mức quy định.
- Đòn chí mạng của bot hiển thị đúng hiệu ứng trong tất cả các trận đấu.
- Sửa kỹ năng trói chân Hibikou khi PvP: trói đúng thời gian, không gây sát thương nhầm và không ngăn đối thủ dùng kỹ năng.
- Tiêu diệt người chơi khác bị trừ kinh nghiệm (EXP) theo đúng quy tắc phạt điểm hiếu chiến (PK).
- Quái thường chỉ rơi Yên, trang bị và nguyên liệu sự kiện khi chênh lệch cấp độ giữa nhân vật và quái không quá 7 cấp (Làng Địa Ngục giữ cơ chế farm riêng, không thêm giới hạn chênh lệch cấp).
- Quặng đá rơi từ quái thường giới hạn tối đa đến Đá cấp 5.
- Điều chỉnh tỉ lệ rơi nguyên liệu sự kiện cơ bản về mức chuẩn 20% (dùng Thiên/Khai nhãn phù hoặc đánh tại Làng Cổ, Vùng Đất Ma Quỷ vẫn được tăng thêm).
- Quái đặc thù tại Làng Cổ, Làng Truyền Thuyết, Chiến Trường và Lãnh địa gia tộc không rơi vật phẩm thường, tránh tình trạng lợi dụng cày đồ tràn lan.
- Bù nhìn và các loại quái luyện tập (54, 98, 99, 113) không rơi đồ/Yên và không bao giờ tự động tấn công người chơi.
- Nhặt đủ Yên từ các cọc Yên lớn khi chơi chung, không còn bị hụt tiền.
- Đồng bộ lại máu quái tức thì khi chơi nhiều người, hạn chế hiện tượng quái ảo còn đầy máu.
- Quái tiếp tục phản công người chơi đã đánh chúng khi còn trong tầm, không bỏ mục tiêu quá sớm; quái chuyển sang đánh thành viên khác khi chủ phòng bị hạ.
- Người chơi đang tàng hình không còn bị quái đánh nhầm; đồng bộ không kéo dài sai thời gian tàng hình.
- Boss dã ngoại chỉ tính sát thương tăng theo map 1 lần, hết tình trạng boss mạnh gấp 3 lần bình thường.
- Mỹ Hầu Tướng xuất hiện đúng 12:00 và 20:00 hằng ngày tại 3 map cố định.
- Bổ sung Tướng Giác tại Quỷ Ngục (map 178) xuất hiện cố định mỗi giờ từ 06:00 đến 23:00 hằng ngày.
- Tự động phát thông báo nhắc nhở toàn server mỗi 5 phút (từ phút 05 đến phút 40 trước 21:00) nhắc mua Vĩ Thú Lệnh tại Tabemono để kịp báo danh vào hang Karasumori.
- Sự kiện Noel: Người Tuyết phát thông báo theo đúng lịch đang có của server gốc; ban đêm kích hoạt hiệu ứng lạnh giá (giảm 50% sức đánh và hồi phục), hướng dẫn tìm NPC Gosho mua Lãnh dược.
- Lật hình (Thẻ may mắn): tỉ lệ mở ra trang bị chỉ số cực đại (Max option) là 6/1.000, giới hạn trang bị mở ra tối đa cấp 60; thông báo toàn server khi lật trúng Huyết Sắc Hung Lang vĩnh viễn.
- Mở vật phẩm sự kiện có cơ hội nhận quà vĩnh viễn siêu hiếm (Lân Sư Vũ, Bạch Hổ, Phượng Hoàng Băng, Hỏa Kỳ Lân, Gậy Mặt Trăng/Trái Tim, trang phục sự kiện, v.v.) và thông báo chúc mừng trên kênh máy chủ.
- Hộp Tre trăm đốt không còn mở ra bánh hoặc mặt nạ thỏ khi sự kiện Trung Thu đã kết thúc.
- Sửa quà sự kiện Tết, Mùa Hè, Halloween và Cô Hồn theo đúng mốc thời gian và lượng kinh nghiệm chuẩn.
- Thử Thách Vượt Ải, Thánh Địa Fujuka và Thiên Địa cấp lại lượt lúc 00:00 giờ Việt Nam (thay vì 07:00).
- Bổ sung hệ thống quà nạp đầu, quà online và quà tích giờ.
- Bổ sung mã quà tặng tân thủ `tanthu` (nhận 1.000 Lượng, 100.000 Yên, 100.000 Xu); hệ thống chỉ áp dụng duy nhất mã quà này và chặn các mã quà không hợp lệ.
- Phân thân không thể dùng tiền hoặc hành trang nhân vật chính để mua bán, tinh luyện, luyện đá, tách/dịch chuyển/chuyển hóa đồ, gửi/rút Xu hay mở túi vải.
- Phân thân không thể đóng góp Xu, dùng thẻ kinh nghiệm, nâng cấp gia tộc, đổi chức vụ, đuổi thành viên, dùng kho gia tộc, mời khách vào Lãnh địa hay nhận thưởng Thứ 7 đen tối.
- Phân thân phái Quạt tự dùng chiêu hỗ trợ sẽ buff đúng cho cả đồng đội chơi chung đủ điều kiện.
- Cộng điểm kỹ năng hoặc tiềm năng cho phân thân không làm nhảy bước nhiệm vụ của nhân vật chính.
- Thuốc và thức ăn đang dùng trên phân thân tiếp tục hồi phục khi phân thân đi theo nhân vật chính.
- Đồng bộ bảng dữ liệu kỹ năng trực tiếp từ server gốc NSO_FINAL, đảm bảo thời gian hồi chiêu, tiêu hao MP và các cấp kỹ năng 120 hoàn toàn chuẩn xác.
- Kỹ năng Độn Thổ (chiêu buff cấp 22): yêu cầu mặt đất phía trước phải bằng phẳng mới có thể thi triển chiêu, tránh lỗi kích hoạt khi đứng trước vực hoặc trên nước.
- Tẩy điểm tiềm năng tại NPC Trường học theo đúng công thức gốc, bỏ khoản cộng thêm 5 điểm.
- Nhận kiếm gỗ tại NPC Tajima không giới hạn số lần, kiếm tạo ra chưa khóa và có chỉ số tấn công cơ bản.
- Thông báo lỗi rõ ràng khi nhặt vật phẩm nhiệm vụ sai bước ("Không thể hái nấm / nhặt khoáng thạch...") hoặc câu cá bờ sông làng Tone sai vị trí.
- Bảng theo dõi nhiệm vụ 41, 42 hiển thị đúng các mốc số lượng thực tế cần làm (100, 50, 20).
- Loại trừ bản đồ Vùng Đất Ma Quỷ (139-148) khỏi nhiệm vụ hằng ngày và săn Tà Thú; lọc bỏ các NPC và quái sự kiện tạm thời khi xuất dữ liệu thế giới.
- Rà soát các bản đồ cấm dịch chuyển và cấm chuyển khu; trục xuất nhân vật mang điểm PK tại Làng Cổ, Làng Truyền Thuyết, Làng Địa Ngục về điểm lưu tọa độ.
- Sát thương trúng độc/môi trường rút máu có thể gây tử vong khi HP chạm 0 thay vì giữ tối thiểu 1 HP.
- Cố định nhịp xử lý game 30ms để đổi cài đặt tốc độ không làm game chạy nhanh hoặc chậm hơn.
- Bảng xếp hạng trình độ (Level) hiển thị chi tiết ngày giờ thăng cấp đến từng giây (`yyyy/MM/dd HH:mm:ss AM/PM`).
- Tự động đổi tên khi save offline trùng tên bot hoặc nhân vật khác (chơi chung chỉ đổi tên tạm trong phòng), tránh xung đột ID và nhầm lẫn chỉ số.
- Tối ưu lưu trữ hiệu ứng nhân vật: tự dọn dẹp các hiệu ứng tạm thời khi đăng xuất, tránh xung đột hiệu ứng khi đăng nhập lại; chuyển đổi mượt mà giữa hiệu ứng lồng đèn và thú cưỡi.
- Chủ phòng mất kết nối được giữ 45 giây rồi chuyển quyền cho khách vào sớm nhất; rời phòng chủ ý vẫn đóng phòng ngay.
- Thêm bạn chỉ tăng tiến độ nhiệm vụ khi kết bạn thành công với bot đang online; lời mời lặp, tên không tồn tại, bot offline, phân thân và khu vực cấm không còn tăng nhiệm vụ.
- Chat thế giới khi chơi offline thu 5 Lượng, có thời gian chờ 10 giây giữa các tin và lọc từ theo bảng gốc.
- Đăng nhập hồi đầy HP/MP như nguồn; chọn nhân vật lặp khi đang chơi không tự hồi máu.
- Buff tạm của nhân vật chính và phân thân không bị lưu qua lần thoát game; các hiệu ứng được phép lưu vẫn được giữ.
- Hoàn thiện menu Đua TOP và đổi lồng đèn 8/3; hồ sơ nhân vật đã xóa không còn làm hỏng bảng TOP.
- Chẵn/Lẻ cho phép nạp thêm vào cùng cửa; tiền thưởng được tính theo đúng cách làm tròn của nguồn và lưu an toàn qua thoát vào lại.
- Okane có bảng nhận thưởng Top VXMM và Top Săn Boss thật; mỗi phần thưởng chỉ nhận một lần mỗi tuần và được lưu an toàn để tránh mất hoặc nhận trùng.
- Khi cửa hang, Fujuka hoặc Thất thú từ chối lượt vào, nhân vật không còn kẹt ở màn hình “Đang tải”; các trường hợp thiếu bản đồ hay đường nối hợp lệ cũng trở về vị trí trước.
- Không thể đổi cấp hang khi lượt khám phá hiện tại chưa kết thúc; thông báo và vị trí nhân vật được xử lý đúng.
- Bản đồ Quỷ Ngục (177/178) không còn được chọn cho nhiệm vụ ngày; nhiệm vụ cũ đã lưu vào các bản đồ này được gỡ và hoàn lại lượt để nhận nhiệm vụ hợp lệ.
- Nếu xóa nhân vật gặp lỗi lưu, nhân vật vẫn còn trong danh sách chọn và trò chơi báo thử lại, tránh tưởng đã xóa nhưng dữ liệu vẫn còn.
- Khi chơi chung, đội trưởng được kiểm tra trước khi nhận nhiệm vụ boss; thành viên đủ điều kiện cùng nhận nhiệm vụ và hạ boss đúng mục tiêu sẽ tính tiến độ cho các thành viên còn sống trong cùng khu vực.
- Bot luyện cấp giữ mục tiêu đã chọn, tránh nhiều bot dồn vào cùng một quái, đi theo địa hình và tự đổi mục tiêu nếu bị kẹt.
- Bot di chuyển giữa các bản đồ theo đường nối thực tế thay vì dịch chuyển; bot du hành đi nhiều chuyến hơn, còn bot canh gác giữ quanh khu vực được giao.
- Bot thường sau khi bị hạ sẽ hồi sinh ở làng gần nhất rồi tìm đường quay lại; câu trả lời trong chat phản ánh trạng thái hiện tại của bot.
- Bot dùng vật phẩm hồi máu và hồi MP theo nhịp tối đa một lần mỗi 5 giây.
- Quái bay ở Thất thú được đưa về đúng vị trí và bot tiếp sức đánh đúng tọa độ; điểm chiến trường của thú chiến áp dụng đúng cấp boss nguồn, không cộng điểm cho boss cấp 3/4.
- Sửa lỗi tên nhân vật bị thừa chuỗi "cc" ở cuối trong danh sách các nhân vật ở trong cùng 1 khu vực.

v1.26.66
- Fix 1 số lỗi
- Thêm thưởng khi đạt cấp 60 tại NPC Okane
- Thêm nâng cấp Sakura
- Sửa lỗi rương
- Khôi phục Khai hoá

v1.26.67
- Sửa Item Del, Item Throw và tự dùng item bị mất danh sách khi thêm quá 120 mục.
- Thêm `Nhận EXP: Bật/Tắt` tại NPC Admin, không cần cheat.
- Sửa EXP phân thân trong cùng một cấp bị mất khi tải lại hồ sơ.
- Sửa số vé lật hình bị cộng dồn khi mở lại NPC; hiển thị tổng vé trong hành trang hiện tại.
- Gói thông tin ngọc cập nhật đúng viên đang chọn trong Gọt Ngọc để xem/kéo thông tin mà không phải trả ngọc về túi.
- Thiên nhãn phù và Khai nhãn phù còn hạn cho phép rơi item, Yên thường, nguyên liệu sự kiện và Lượng trong ±10 cấp.
- Sửa lỗi bị crash game khi không có nhân vật nào trong save.
- Sửa lỗi tạo nhân vật mới bị treo game
- Thêm thông báo "Không có nhân vật nào" khi không có nhân vật mà vào tuỳ chọn Xoá nhân vật
- Sửa lỗi catch ban đầu lúc vừa mở game do thiếu cache.
- Fix lỗi mất 5 điểm khi reset tiềm năng.

v1.26.68
- Mở chi tiết đồ: không còn lẫn chỉ số/giá của món khác.
- Xoá ô đang mở chi tiết: panel tự đóng, không hiện lại món đã xoá.
- Ngọc khảm: bán/vứt được, không bị kẹt; giá vẫn 5 yên.
- Item Del: bán được cả đồ đã nâng cấp.
- Item Throw: vẫn chặn đồ khoá, riêng ngọc tháo khảm vứt được.
- Cố gắng sửa lỗi né 100% khi Chính xác bị âm.
- Boss chênh cấp >20: không còn bị ép né 100%.
- Sửa lỗi nút Đóng trong rương đồ bị mất.
- Pet 851: có chỉ số cơ bản, hiển thị như pet thường.
- Auto NV hằng ngày / Tà Thú: hết MP thì về làng hoặc hồi sinh đúng, auto chạy tiếp.
- Cache: DATA/MAP/SKILL/ITEM = 11/88/7/16.

v1.26.69
- Cố gắng sửa thêm lỗi. maybe work.....

v1.26.70
- Bán được mọi vật phẩm trong hành trang: khóa hoặc không khóa, đã nâng cấp, đồ hiếm.
- Vứt/bỏ ra đất sửa về lại ban đầu: món khóa báo `Vật phẩm đã bị khóa`

v1.26.71
- Sửa lỗi auto-TS chết ở map farm địa ngục
- Sửa lỗi bí kíp nhận mặc định bị thiếu option cấp `85`, khiến `cap` luôn 0, tỉ lệ 100% và nâng vô hạn. 

v1.26.72
- Sửa lệch sát thương phân thân: phân thân đi theo hiển thị đúng phần trăm sát thương mà nó gây ra; khi điều khiển Thứ thân, chỉ số và đòn đánh dùng damage đầy đủ.
- Bổ sung Dây Nenshi (`946`) và Vĩ Thú Lệnh (`983`) vào Tabemono → Thức ăn (Xu), lần lượt 10.000 và 50.000 Xu.
- Sửa dựng lại chỉ số kháng của skill Quạt bằng effect đang hoạt động, tránh giữ giá trị kháng cũ.
- Bù nhìn và Lãnh địa gia tộc có giới hạn damage riêng theo map/quái; quái thường không bị chia damage theo tỉ lệ đó.
- Sửa lỗi bị kẹt buff của boss KoroKing

v1.26.73
- Sửa Pet Ứng Long không còn tạo thêm một Vĩ Thú rỗng/ảo khi chưa trang bị Vĩ Thú. 
- Các mảnh trang phục sự kiện (`1192`, `1193`, `1195`, `1196`, `1198`, `1199`, `1201`, `1202`, `1204`, `1205`) báo rõ không thể nâng cấp, thay vì hiện thông báo đã đạt cấp tối đa gây hiểu nhầm.
- Sửa vật phẩm sự kiện Koro (`916`): kiểm tra bảng phần thưởng trước khi trừ vật phẩm. Nếu dữ liệu phần thưởng thiếu hoặc hỏng, vật phẩm được hoàn lại và client nhận thông báo thay vì bị đơ.

v1.26.75
- Sửa nút Sử dụng trong hành trang khi túi bị dồn ô hoặc gộp stack lúc bảng thông tin đang mở.
- Tăng tương thích khởi động S60v3
- Nén tối đa để giảm dung lượng JAR, nhưng tăng tải CPU load ban đầu

v1.26.77
- Sửa tỷ thí/cừu sát khi đòn đánh có cả mục tiêu quái và người. 
- Giữ sát thương quái, chỉ trừ MP và bắt đầu hồi chiêu một lần cho cả đòn.
- Sửa handler kết thúc tỷ thí khi đối thủ đã rời màn hình.
- Hiển thị tên gia tộc của người khác, giữ đúng byte chức vụ trong gói tạo
  nhân vật; cập nhật nhãn khi gia tộc đổi và giữ dữ liệu khi nhân vật hiện lại.
- Sửa gộp chồng vật phẩm khi sắp xếp hành trang và rương

v1.26.78
- Sửa PvP duel/cừu sát với vũ khí dùng hiệu ứng hoặc skin.
- Đồng bộ đầy đủ hơn appearance người chơi trong MP.
- Sửa ghost mob/item thế giới trong MP.
- Sửa treo selector sau thông báo “Nhân vật chưa lưu xong dữ liệu”.
- Khi vào map mới, client gửi lại state ban đầu để server không giữ HP/toạ độ cũ.
- Trong thời gian Koro King đang active, shop `TypeShop 14` của Goshoo có thêm:
+ Item `769` — Nước diệt khuẩn — 5.000 xu, không khóa.
+ Item `770` — Viên thuốc thần kỳ — 5 lượng, không khóa.
- Sửa từ chối mặc trang bị Vĩ Thú loại 35–38 khi hệ/cấp nâng trong save
  khác dữ liệu client nhận.
- Sửa item 540/539 không dùng được khi save giữ hệ/nâng cấp dư ở đồ tiêu hao.

v1.26.79
- Sửa trang bị phải xem thông tin/bấm lại mới mặc được.
- Lệnh đánh còn hồi chiêu/thiếu MP không phát né giả; đồng bộ MP thật sau
  echo, kể cả khi đánh ngoài tầm. 
- Tự sát hết MP hoạt động ở map thường lẫn Hell, không bị item
  di chuyển 35/37 chuyển sang hành động khác.
  
 v1.26.80
 - No changelog
 
v1.26.81
- Sửa Fujuka hoạt động đúng hơn khi dùng kỹ năng, tấn công PvP hoặc đánh quái; kiểm tra đúng vũ khí, MP, thời gian hồi chiêu, khoảng cách và trạng thái nhân vật.
- Sửa hiệu ứng Taiyoutama khi giá trị hiệu ứng lớn, không còn bị giới hạn sai ở mốc 32.767.
- Sửa hiệu ứng tại map 167: tính thời gian riêng cho từng nhân vật, kể cả đệ tử đi theo hoặc phân thân đang được điều khiển.
- Sửa Hỏa Kích khi game xử lý chậm hoặc bị trễ nhịp; vẫn đủ số lần gây sát thương và tự dừng khi quái chết hoặc đổi bản đồ.
- Sửa Mưa Băng 155 khi có cả quái và người chơi; kiểm tra đúng khoảng cách, điều kiện PK và lượt đánh, không tự tạo thêm vật phẩm 155.
- Shop 16 hiển thị đúng đầy đủ chỉ số của item 1164 cấp +16; thông tin trong cửa hàng và vật phẩm sau khi mua dùng cùng một dữ liệu.
- Sửa trả nhiệm vụ Danh vọng mùa Koro: nhận đúng Huy hiệu 415, không nhận lặp phần thưởng sau khi nhiệm vụ đã hoàn thành.
- Sửa nâng cấp trang bị khi dùng nhiều nguyên liệu hoặc nguyên liệu cùng một stack; giới hạn tối đa là 18 đơn vị, bao gồm cả đá bảo hiểm.
- Kamakura cho phép mua theo giới hạn xu cao hơn, tối đa 3 tỷ xu; số dư vượt mốc 2 tỷ vẫn được lưu đúng.
- Sửa chức năng xóa bạn bè/kẻ thù: có bước xác nhận riêng và không còn xóa nhầm danh sách của nhân vật chính khi đang điều khiển phân thân.
- Sửa lưu bảng xếp hạng Chiến trường theo từng nhân vật, loại đấu và tuần; bảng tháng cộng đúng kết quả các tuần.
- Sửa mount định kỳ của đệ tử đi theo: dùng đúng trang bị, vị trí và trạng thái của đệ tử, không dùng nhầm dữ liệu của nhân vật chính.
- Sửa HP và MP khi buff hết hạn; chỉ số được tính lại trước khi đồng bộ, không còn giữ HP/MP vượt giới hạn cũ.
- Phân thân sống sót hết Thí luyện Vĩ thú sẽ đi đúng nhánh về Làng Tone 22 như nguồn.
- Phân thân đang điều khiển không tự bắt đầu nhặt đồ và không tự nhận phần MP của nhân vật chính; phần MP đã được duyệt vẫn được nhận đúng khi trở lại nhân vật chính.
- Sửa vứt đồ khi đang điều khiển phân thân: dùng đúng vị trí của phân thân nhưng vẫn giữ hành trang của chủ nhân.
- Vứt trứng 993 sẽ hủy đúng quả trứng, không tạo thêm drop ảo; nhặt trứng rơi hỗ trợ cả vật phẩm nằm ở map có ID 0.
- Phân thân không còn tự tiêu vật phẩm 268, 705, 280 hoặc lượt sử dụng trong ngày của nhân vật chính.
- Sửa reset điểm sự kiện Tết theo từng nhân vật; việc đăng nhập lại hoặc ghi dữ liệu lỗi không còn làm mất điểm mới của hồ sơ khác.
- Sửa AI Fujuka khi dùng buff; đòn đánh thường của bot không bị trừ MP sai, còn kỹ năng buff vẫn kiểm tra MP và thời gian hồi chiêu đúng.
- Danh sách phím tắt kỹ năng chỉ hiển thị kỹ năng nhân vật đã học; dữ liệu kỹ năng cũ không hợp lệ được tự bỏ qua khi tải lại save.
- Sửa quyền đánh tại các map đặc biệt và khu vực có guardian; kiểm tra quyền trước khi trừ MP hoặc áp trạng thái, đệ tử đi theo dùng cùng quy tắc.
- Sửa option ngọc của đệ tử và phân thân: lấy đúng từ kho ngọc của chủ nhân, không còn hiển thị hoặc tiêu nhầm ngọc của nhân vật khác.
- Sửa khảm ngọc và luyện thạch; vật liệu, phí, ngọc và khóa trang bị được ghi cùng một lần, hạn chế mất vật liệu nếu lưu dữ liệu bị gián đoạn.
- Sửa boss riêng: phân thân, nhân vật chính và đệ tử không còn đánh nhầm boss của nhau; đổi nhân vật hoặc nhân vật chính chết sẽ hủy đúng phần thưởng boss riêng.
- Sửa điểm hang khi thoát game hoặc hết thời gian; điểm chưa hoàn tất được giữ để nhận một lần, không cộng lặp phần thưởng.
- Sửa đổi PK thủ công; phân thân và các map bị cấm không còn gửi yêu cầu đổi PK sai định dạng.
- Không cho tách, gộp hoặc sắp xếp hành trang trong lúc giao dịch đang hoạt động, tránh làm hỏng stack hoặc mất vật phẩm.
- Sửa boss Lunar và Snowman: dùng đúng chỉ số, clan và người gây sát thương; điểm thưởng không còn cộng nhầm cho người chơi khác.
- Phân thân không còn xóa bạn bè hoặc kẻ thù của nhân vật chính; tạo và tham gia nhóm bị chặn đúng tại các map nguồn cấm.
- Sửa lời mời, nhận lời mời và đổi trưởng nhóm; kiểm tra đúng nhân vật, trạng thái sống/chết và bản đồ trước khi thay đổi nhóm.
- Sửa tỷ thí và giao dịch khi đang dùng phân thân, đang ở map cấm hoặc khi nhân vật đã chết; thao tác hợp lệ của nhân vật chính vẫn được giữ nguyên.
- Màn hình Khai Hoa hiển thị đúng trang bị của nhân vật hoặc phân thân đang điều khiển; túi nguyên liệu và kho ngọc dùng chung vẫn giữ đúng chủ sở hữu.
- Phân thân không còn làm tăng tiến độ nhiệm vụ, tạo drop nhiệm vụ hoặc trừ Oan Hồn của nhân vật chính khi nhân vật chính vẫn còn sống.
- Sửa Cừu Sát: kiểm tra đúng nhân vật và bản đồ trước khi mở giao chiến, nhưng vẫn giữ thao tác hủy và các map được phép.
- Các cửa sổ nhập liệu trong lúc dùng phân thân hoặc giao dịch không còn tự gọi nhầm thao tác clan, cược, sự kiện hoặc dịch chuyển.
- Tối ưu xử lý hồi sinh quái, hang động, ô hành trang trống, xóa vật phẩm rơi và đọc dữ liệu sự kiện mùa; không thay đổi kết quả ngẫu nhiên, phần thưởng hoặc cân bằng game.

v1.26.82
- Sửa Auto báo "Né" liên tục khi treo lâu: nếu Tinh Anh/Thủ Lĩnh ngẫu nhiên cứ chặn Auto quá 6 giây thì con đó trở lại thành quái thường (không EXP, không rơi đồ). Boss cố định và quái ở xa không bị đổi; muốn săn Tinh Anh/Thủ Lĩnh thì vẫn bật trong cài đặt Auto như cũ.
- Sửa Auto nhiệm vụ hằng ngày bị kẹt sau khi xong nhiệm vụ: về thẳng Trường theo phái (Hirosaki/Ookaza/Haruna), đầy HP/MP, không tự sát; đang lạc ở làng hoặc map khác cũng tự về Trường rồi đi làm tiếp. Không áp dụng trong hang động, lãnh địa, chiến trường, Làng Địa Ngục, khi điều khiển phân thân hoặc đang giao dịch.
- Giảm giật khi treo/farm trên máy yếu: tiến trình giết quái, đồ sự kiện vào túi, nhặt đồ và di chuyển dùng chung một lần lưu tối đa mỗi 15 giây thay vì lưu sau từng món (mô phỏng 2.393 lần giết: từ 1.256 lần ghi xuống 6). Mua bán, nâng cấp, đổi map, tạm dừng/thoát game vẫn lưu ngay; tắt máy đột ngột có thể mất tối đa khoảng 15 giây farm cuối.
- Sửa bot vẫn chạy theo sau khi thoát game vào lại dù nhóm đã mất: thoát game giải tán nhóm như nguồn, bot không còn tự đi theo.
- Giảm đọc dữ liệu lúc khởi động: bước kiểm tra hồ sơ bot không còn giải nén lại pack cho từng lần tra bảng (mô phỏng: 136 MB xuống 17,7 MB).
- Sửa thêm 1 số lỗi.

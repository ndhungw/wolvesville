# PRODUCT SPECIFICATION: WOLVESVILLE

## I. LUẬT CHƠI CHI TIẾT (GAME RULES)

### 1. Phe phái và Nhân vật
* **Phe Dân Làng (Chiến thắng khi tất cả Ma Sói chết):**
    * **Dân thường:** Không có kỹ năng đặc biệt, dùng lập luận ban ngày để tìm Sói.
    * **Tiên Tri:** Mỗi đêm được chọn 1 người để kiểm tra xem người đó là "Người" hay "Sói".
    * **Bảo Vệ:** Mỗi đêm chọn bảo vệ 1 người (bất tử trước cú cắn của Sói). Không được bảo vệ 1 người trong 2 đêm liên tiếp. Được bảo vệ chính mình.
    * **Pháp Sư:** Có 2 bình phép dùng cho cả trận: **Bình Cứu** (cứu người bị Sói cắn) và **Bình Giết** (chỉ định 1 người phải chết). Mỗi đêm chỉ được chọn dùng hoặc không dùng, mỗi bình dùng tối đa 1 lần.
* **Phe Ma Sói (Chiến thắng khi số Sói >= số Người còn sống):**
    * **Ma Sói:** Ban đêm cùng thức dậy, thống nhất cắn chết 1 người. Có thể tự cắn đồng bọn (tạo hiện trường giả).

### 2. Trình tự vận hành
* **Ban Đêm:** Hệ thống bắt đầu đếm ngược thời gian Ban Đêm. 
    * Các chức năng (Sói, Tiên Tri, Bảo Vệ) thực hiện kỹ năng cùng một lúc để giấu hành vi gõ điện thoại.
    * Sau khi kết thúc lượt đêm chung, hệ thống có một khoảng thời gian ngắn dành riêng cho **Pháp Sư** để đưa ra quyết định Cứu/Giết sau khi biết nạn nhân của Sói.
* **Ban Ngày:** Hệ thống công bố người chết. Những người còn sống có thời gian thảo luận tự do, sau đó tiến hành bỏ phiếu kín để treo cổ người nghi là Sói. Người nhiều phiếu nhất sẽ bị loại.

---

## II. USER STORIES & ACCEPTANCE CRITERIA (AC)

### FEATURE 1: Quản Lý Phòng Chờ (Lobby Management)
> **User Story:** Là một người chơi, tôi muốn tạo phòng hoặc tham gia vào một phòng chơi bằng mã phòng để tập hợp đủ bạn bè trước khi bắt đầu game.

* **User Story nhỏ 1 (Tạo phòng):** Là người chủ trì (Host), tôi muốn tạo một phòng chơi mới để lấy mã phòng gửi cho bạn bè.
    * **AC 1:** Hệ thống có nút "Tạo phòng". Khi bấm, hệ thống tạo ra một mã phòng ngẫu nhiên (gồm 4-6 ký tự viết hoa).
    * **AC 2:** Người tạo phòng mặc định trở thành "Chủ phòng" (Host) và là người duy nhất có quyền bấm "Bắt đầu".
* **User Story nhỏ 2 (Vào phòng):** Là người chơi, tôi muốn nhập tên và mã phòng để tham gia vào game.
    * **AC 1:** Giao diện cho phép nhập "Tên hiển thị" và "Mã phòng". Nhập đúng mã phòng thì được chuyển vào danh sách chờ của phòng đó.
    * **AC 2:** Nếu tên bị trùng trong phòng, hệ thống yêu cầu đổi tên khác.
    * **AC 3:** Màn hình phòng chờ hiển thị thời gian thực (Real-time) danh sách tên những người đã vào phòng.

---

### FEATURE 2: Chia Bài Tự Động & Bắt Đầu Game
> **User Story:** Là một người chơi, tôi muốn hệ thống tự động cấp phát vai trò (Role) bí mật cho tôi khi game bắt đầu để đảm bảo tính ngẫu nhiên và công bằng.

* **AC 1:** Nút "Bắt đầu" của Chủ phòng chỉ bấm được khi phòng có từ 6 người chơi trở lên.
* **AC 2:** Khi bấm "Bắt đầu", hệ thống tự động trộn và phân phát ngẫu nhiên các vai trò: Ma Sói, Tiên Tri, Bảo Vệ, Pháp Sư, Dân Thường dựa trên số lượng người chơi.
* **AC 3:** Màn hình mỗi người chơi hiển thị vai trò bí mật của riêng họ. Nếu là Ma Sói, màn hình phải hiển thị thêm danh sách tên của các Ma Sói khác cùng phe.

---

### FEATURE 3: Vận Hành Pha Đêm Đồng Bộ (Anti-Cheat Night Phase)
> **User Story:** Là một người chơi, tôi muốn tất cả mọi người cùng phải tương tác với điện thoại vào ban đêm để không ai bị lộ vai trò dựa trên hành vi bấm máy.

* **AC 1 (Dân làng giả lập):** Khi Pha Đêm bắt đầu (ví dụ: đếm ngược 60 giây), màn hình Dân Thường hiển thị trạng thái "Đang ngủ" nhưng kèm một tính năng bấm phụ (như chọn dự đoán ai chết hoặc vuốt màn hình) để giả vờ đang làm nhiệm vụ.
* **AC 2 (Ma Sói thống nhất cắn):** Màn hình Ma Sói hiển thị danh sách người chơi. Khi các Sói bấm chọn nạn nhân, các Sói khác sẽ nhìn thấy số phiếu vote thời gian thực trên màn hình của mình. Người bị nhiều Sói chọn nhất khi hết giờ sẽ là mục tiêu bị cắn.
* **AC 3 (Tiên Tri soi bài):** Tiên Tri chọn 1 người chơi -> Màn hình lập tức hiện kết quả: *"Người này thuộc phe [NGƯỜI]"* hoặc *"Người này thuộc phe [SÓI]"*. Sau đó, Tiên Tri tiếp tục giữ màn hình chờ cho đến khi hết giờ đêm chung.
* **AC 4 (Bảo Vệ chọn mục tiêu):** Bảo Vệ chọn 1 người để bảo vệ. Hệ thống chặn không cho Bảo Vệ chọn lại người của đêm hôm trước.
* **AC 5 (Lượt Pháp Sư độc lập):** Sau khi hết giờ đêm chung, hệ thống chạy riêng một khoảng thời gian (ví dụ: 20 giây) dành cho Pháp Sư. 
    * Màn hình Pháp Sư hiển thị: *"Đêm nay [Tên Nạn Nhân] bị Sói cắn"*. 
    * Nếu chưa dùng Bình Cứu, Pháp Sư có nút chọn [Cứu].
    * Nếu chưa dùng Bình Giết, Pháp Sư có danh sách để chọn [Giết] 1 người hoặc chọn [Không dùng].
    * Màn hình các vai trò khác lúc này vẫn giữ nguyên trạng thái "Đang ngủ" để che giấu lượt của Pháp Sư.

---

### FEATURE 4: Xử Lý Logic Sống Chết & Pha Thảo Luận Ban Ngày
> **User Story:** Là một người chơi, tôi muốn hệ thống tự động tính toán chính xác ai chết sau một đêm và điều hành thời gian thảo luận ban ngày.

* **AC 1 (Tính toán sống chết):** Hệ thống đối chiếu các lựa chọn trong đêm:
    * Nếu người bị Sói cắn được Bảo Vệ chọn **HOẶC** được Pháp Sư dùng Bình Cứu -> Đêm không ai chết.
    * Nếu người bị Sói cắn không được cứu/bảo vệ -> Người đó chết.
    * Nếu Pháp Sư dùng Bình Giết lên ai -> Người đó chết (Bảo vệ không thể ngăn cản Bình Giết).
* **AC 2 (Công bố kết quả):** Khi trời sáng, hệ thống hiển thị danh sách những người đã chết. Nếu không ai chết, hiển thị thông báo: *"Đêm qua yên bình, không ai chết cả"*.
* **AC 3 (Cơ chế người chết - Spectator):** Người đã chết bị khóa toàn bộ quyền bấm nút ban ngày, không được tham gia bỏ phiếu. Tuy nhiên, màn hình của họ sẽ hiển thị toàn bộ vai trò của tất cả người chơi trong phòng (lật bài) để họ theo dõi tiếp trận đấu.
* **AC 4 (Đồng hồ thảo luận):** Hệ thống kích hoạt đồng hồ đếm ngược thời gian thảo luận ban ngày (ví dụ: 3 phút) cho tất cả mọi người còn sống.

---

### FEATURE 5: Bỏ Phiếu Treo Cổ (Voting Phase)
> **User Story:** Là một người chơi còn sống, tôi muốn bỏ phiếu biểu quyết để loại bỏ người mà tôi nghi ngờ là Ma Sói.

* **AC 1 (Bỏ phiếu kín):** Khi đến pha Vote (đếm ngược 45 giây), màn hình hiển thị danh sách những người còn sống. Người chơi bấm chọn 1 người (hoặc chọn Bỏ phiếu trống). Lượt bấm này là bí mật, không hiển thị tên người vote lên màn hình của người khác trong lúc thời gian đang chạy.
* **AC 2 (Công khai kết quả):** Ngay khi hết giờ vote, hệ thống hiển thị rõ ràng danh sách: *"Ai đã vote cho ai"* lên màn hình của tất cả mọi người.
* **AC 3 (Xử lý kết quả xử tử):** 
    * Người nhận được nhiều phiếu vote nhất sẽ bị treo cổ và chuyển sang trạng thái "Đã chết".
    * Nếu số phiếu cao nhất bị bằng nhau (Hòa vote) -> Hệ thống thông báo không ai bị treo cổ trong ngày hôm nay.

---

### FEATURE 6: Xác Định Kết Thúc Game (Win/Lose Condition)
> **User Story:** Là một người chơi, tôi muốn hệ thống tự động nhận biết khi nào cuộc chơi kết thúc để công bố phe chiến thắng mà không cần tranh cãi.

* **AC 1:** Ngay sau Pha Đêm và Pha Vote Ngày, hệ thống tự động quét số lượng người còn sống.
* **AC 2 (Phe Dân thắng):** Nếu số lượng Ma Sói còn sống bằng 0 -> Game dừng lại, màn hình tất cả mọi người hiện thông báo: **"PHE DÂN LÀNG CHIẾN THẮNG!"**.
* **AC 3 (Phe Sói thắng):** Nếu số lượng Ma Sói còn sống >= số lượng người thuộc phe Dân Làng còn sống -> Game dừng lại, màn hình hiển thị: **"PHE MA SÓI CHIẾN THẮNG!"**.
* **AC 4:** Khi game kết thúc, màn hình của tất cả người chơi đều hiển thị bảng tổng kết toàn bộ vai trò thực sự của từng người trong trận đấu đó.

---

### III. CÁC YÊU CẦU TRẢI NGHIỆM ĐẶC THÙ (UX REQUIREMENTS)

1. **Chống khóa màn hình:** Hệ thống phải giữ cho màn hình điện thoại của người chơi luôn sáng trong suốt trận đấu, tránh việc bị sleep giữa chừng làm gián đoạn game hoặc lộ âm thanh khóa máy.
2. **Tuyệt đối không có hiệu ứng Rung/Âm thanh khi thao tác đêm:** Mọi nút bấm trong Pha Đêm không được phản hồi bằng tính năng rung hệ thống (Haptic feedback) hoặc âm thanh "click" để tránh bị người ngồi cạnh phát hiện hành vi.
3. **Đồng bộ trạng thái khi reload:** Nếu người chơi vô tình tải lại trang (F5), hệ thống phải nhận diện lại đúng người chơi đó và giữ nguyên trạng thái màn hình hiện tại của game mà không bắt họ phải vào lại phòng từ đầu.


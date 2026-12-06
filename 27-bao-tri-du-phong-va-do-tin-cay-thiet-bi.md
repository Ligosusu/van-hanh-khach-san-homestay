# 27 — Bảo trì dự phòng và độ tin cậy thiết bị

## Mục đích và phạm vi
Tạo chương trình bảo trì dựa trên mức độ ảnh hưởng, tình trạng thực tế và hướng dẫn nhà sản xuất, thay vì chỉ sửa khi hỏng. Tài liệu tập trung vào lập danh mục, lịch kiểm tra, phiếu việc, ngưỡng khóa khu vực và theo dõi tái diễn; không hướng dẫn thao tác kỹ thuật nguy hiểm hoặc thay thế nhà cung cấp đủ chuyên môn.

Chương trả lời câu hỏi vận hành: **Thiết bị nào có thể làm gián đoạn lưu trú hoặc gây nguy cơ, cần kiểm tra bởi ai, theo lịch nào, và khi bất thường thì khu vực được bảo vệ ra sao?**. Mọi con số trong tình huống và bảng là giả định minh họa để thực hành, không phải dữ liệu thị trường, mức chuẩn bắt buộc hay cam kết kết quả. Cơ sở cần thay bằng dữ liệu đã kiểm tra, điều kiện thực tế và vai trò được phân công.

## Khung tư duy và thuật ngữ

| Khái niệm | Cách hiểu và cách dùng |
|---|---|
| **Tài sản và mức độ trọng yếu** | Tài sản được xếp theo tác động nếu ngừng hoạt động: an toàn, nước/nhiệt, điện, khóa cửa, mạng, tiện nghi và tính liên tục dịch vụ. Một thiết bị giá thấp có thể trọng yếu nếu hỏng gây nguy hiểm hoặc ảnh hưởng nhiều phòng. |
| **Bảo trì dự phòng và theo tình trạng** | Dự phòng theo chu kỳ được xác định từ hướng dẫn và lịch sử; theo tình trạng dựa trên dấu hiệu quan sát/đo bởi người đủ năng lực. Không tự kéo dài chu kỳ vì thiết bị còn chạy hoặc tự đặt chu kỳ thay hướng dẫn nhà sản xuất. |
| **Công việc kiểm tra và công việc sửa** | Kiểm tra trực quan nhân viên được đào tạo thực hiện khác với sửa điện, áp lực, gas hoặc hệ thống đặc thù. Phiếu cần nói rõ giới hạn: quan sát, ghi nhận, cô lập khu vực nếu được hướng dẫn, sau đó chuyển chuyên môn. |
| **MTTR/MTBF có điều kiện** | Thời gian sửa trung bình và thời gian giữa hỏng hữu ích để nhìn xu hướng khi định nghĩa nhất quán. Dữ liệu ít, thiết bị thay đổi hoặc thời gian đóng phiếu không chuẩn sẽ làm chỉ số sai; luôn đọc cùng mức độ nghiêm trọng và tác động. |
| **Khóa/đưa lại vào sử dụng** | Đưa thiết bị hoặc phòng ra khỏi khai thác khi có nguy cơ, theo thẩm quyền. Chỉ mở lại sau kiểm tra chức năng và xác nhận an toàn theo quy trình; việc “đã sửa xong” của nhà cung cấp cần được nghiệm thu phù hợp. |
| **Phụ tùng và nhà thầu** | Dự trữ phụ tùng dựa trên mức trọng yếu, thời gian cung ứng và hạn dùng; không tích trữ hóa chất hoặc linh kiện vượt yêu cầu. Nhà thầu cần được kiểm tra phạm vi, năng lực, quyền vào khu vực và hồ sơ bàn giao. |

Dùng các khái niệm trên như một chuỗi quyết định: xác định dữ kiện, hiểu giới hạn, chọn người có thẩm quyền, hành động, rồi xác nhận kết quả. Tách sự kiện quan sát được khỏi giả thuyết và quyết định; ghi nguồn cùng thời điểm. Khi thiếu dữ liệu, báo rõ độ không chắc chắn thay vì làm tròn đến một câu trả lời có vẻ chắc chắn.

## Tình huống thực tế giả định và bảng làm việc
Ví dụ minh họa giả định tại Huế, Thừa Thiên Huế (địa điểm và số liệu chỉ để thực hành, không phải dữ liệu thị trường): homestay 14 phòng phát hiện ba lần trong tháng máy bơm nước tự ngắt vào buổi tối. Mỗi lần nhân viên khởi động lại nhưng không ghi thời điểm hoặc mã bơm; nguyên nhân chưa được xác minh. Cơ sở lập phiếu điều tra, tạm bố trí giám sát và thông báo quản lý theo đánh giá rủi ro; không cho nhân viên không chuyên tự mở tủ điện. Bảng dưới chỉ là ví dụ phân loại ưu tiên, không phải danh mục kiểm định hay lịch bắt buộc. Chu kỳ bảo dưỡng cuối cùng phải đối chiếu hướng dẫn nhà sản xuất, điều kiện sử dụng, quy định địa phương và tư vấn chuyên môn.

| Tài sản | Mức trọng yếu | Nguồn/chu kỳ | Phương án khi lỗi |
| --- | --- | --- | --- |
| Hệ thống báo cháy/thoát hiểm | Rất cao | Theo hướng dẫn/đơn vị đủ năng lực | Nguy cơ an toàn: dừng, kích hoạt quy trình khẩn |
| Bơm nước/nước nóng | Cao | Lịch nhà sản xuất và lịch sử lỗi | Đánh giá phạm vi ảnh hưởng, phương án dịch vụ |
| Khóa cửa/phần cứng | Cao | Kiểm tra vận hành theo quy trình | Bảo vệ an ninh, cấp phương án thay thế |
| Điều hòa/tiện nghi | Trung bình-cao | Theo mùa và tình trạng | Ưu tiên phòng có khách; không bỏ cảnh báo |
| Thiết bị phụ trợ ít dùng | Theo ảnh hưởng | Kiểm tra trước mùa/đợt sử dụng | Không đưa vào dùng nếu chưa đạt |

Bảng dùng để hướng dẫn cách ghi và kiểm tra, không thay sổ kế toán hoặc hồ sơ chính thức. Người lập cần ghi kỳ, phạm vi, định nghĩa, nguồn dữ liệu, giả định và giới hạn; nếu thông tin thay đổi giữa thời điểm lập với lúc thực hiện, cập nhật phiên bản và báo người nhận hành động. Không dùng bảng tổng hợp để chia sẻ dữ liệu cá nhân hoặc thông tin nhạy cảm vượt nhu cầu công việc.

## Quy trình thực hiện từng bước

### Bước 1. Lập sổ tài sản tối thiểu

Ghi mã tài sản, vị trí, nhà sản xuất/model nếu cần, ngày đưa vào dùng nếu biết, hướng dẫn đang lưu, người phụ trách, tầm quan trọng, bảo hành/nhà cung cấp và lịch sử sự cố. Không cần ghi dữ liệu không phục vụ bảo trì. Với tài sản không rõ nguồn, đánh dấu thiếu thông tin và xác minh; đừng tự đoán thông số kỹ thuật.

### Bước 2. Phân hạng rủi ro và năng lực

Xem xét hậu quả hỏng, khả năng phát hiện sớm, số phòng bị ảnh hưởng và phương án dự phòng. Phân loại ai có thể kiểm tra trực quan, ai được thao tác, việc nào bắt buộc nhà thầu chuyên môn. Dùng đánh giá để xếp thứ tự chứ không thay đánh giá an toàn hoặc yêu cầu bắt buộc tại địa phương.

### Bước 3. Xây lịch từ nguồn có thẩm quyền

Lấy hướng dẫn nhà sản xuất, điều kiện bảo hành, hồ sơ đơn vị lắp đặt và yêu cầu áp dụng đã được xác minh. Tạo lịch kiểm tra/bảo dưỡng với người chịu trách nhiệm, thời gian dự kiến, điều kiện tiếp cận và thời hạn cảnh báo. Đặt nhắc trước hạn để điều phối phòng trống/khách; không thực hiện ồn ào hoặc xâm phạm riêng tư ngoài quy trình.

### Bước 4. Tạo và ưu tiên phiếu việc

Phiếu gồm mã tài sản, dấu hiệu, thời điểm, tác động, ảnh nếu chính sách cho phép, cách ly đã thực hiện và người báo. Quản lý phân mức ưu tiên theo rủi ro, khách bị ảnh hưởng, phạm vi và thời gian cần phản hồi. Không để mô tả mơ hồ như “hỏng”; ghi quan sát, không kết luận nguyên nhân khi chưa kiểm chứng.

### Bước 5. Thực hiện, nghiệm thu và cập nhật

Người đúng năng lực thực hiện công việc trong phạm vi được giao; ghi vật tư, thao tác, phát hiện và khuyến nghị. Kiểm tra kết quả chức năng theo quy trình và chuyên môn phù hợp, cập nhật trạng thái tài sản/phòng và thông báo cho bộ phận cần biết. Nếu chưa đạt, giữ trạng thái khóa và nêu điều kiện an toàn tạm thời đã được duyệt.

### Bước 6. Phân tích lặp lại và kế hoạch năm

Hàng tháng xem lỗi lặp, thời gian ngừng, chi phí theo hạng mục nội bộ và tình trạng quá hạn. Tìm nguyên nhân hệ thống: môi trường, lắp đặt, cách dùng, thiếu bảo dưỡng, phụ tùng hoặc sai cấu hình. Lập kế hoạch thay thế theo vòng đời và ngân sách được duyệt; số liệu vận hành không thay thế báo cáo kế toán, thẩm định kỹ thuật hoặc quyết định đầu tư.

## Chỉ số theo dõi và cách diễn giải

Chọn một tập nhỏ chỉ số đủ trả lời câu hỏi vận hành, ghi công thức, mẫu số, kỳ, nguồn, người sở hữu và thời điểm cập nhật. Với mỗi chỉ số kết quả, chọn ít nhất một chỉ số cân bằng để phát hiện đánh đổi không mong muốn. Xem xu hướng qua nhiều kỳ tương đồng, ghi số lượng quan sát; nếu ít dữ liệu, mô tả như tín hiệu cần theo dõi chứ không khẳng định quan hệ nhân quả. Tách lỗi dữ liệu khỏi kết quả thực tế, và không thay đổi định nghĩa giữa các kỳ để làm đẹp so sánh.

| Chỉ số | Công thức và ví dụ giả định | Cách dùng / giới hạn |
|---|---|---|
| Hoàn thành bảo trì đúng hạn | `Tác vụ đến hạn hoàn tất và nghiệm thu / tác vụ đến hạn`; 17/20 = 85% | Không tính là hoàn tất chỉ vì nhà thầu rời đi; phân tầng theo trọng yếu. |
| Sự cố lặp trên tài sản trọng yếu | Số phiếu cùng mã tài sản và dấu hiệu trong kỳ; ví dụ bơm nước có 3 lần ngắt/30 ngày | Dùng để mở điều tra nguyên nhân; chưa chứng minh cùng một nguyên nhân kỹ thuật. |
| Thời gian ngừng dịch vụ | Tổng thời gian từ lúc ngừng đến khi người có thẩm quyền cho dùng lại; báo riêng từng sự cố | Nêu rõ thời điểm bắt đầu/kết thúc và phạm vi phòng bị ảnh hưởng. |
| Tỷ lệ nghiệm thu đạt lần đầu | `Tác vụ đạt tiêu chí nghiệm thu lần đầu / tác vụ đã nghiệm thu` | Đọc cùng mức độ công việc và nhà thầu; không khuyến khích bỏ bước kiểm tra. |
| Tuổi việc ưu tiên cao nhất | Thời gian việc ưu tiên cao còn mở; ví dụ 6 giờ, chờ phụ tùng | Cần người nhận, biện pháp bảo vệ tạm thời và mốc cập nhật; không đặt SLA chung cho nguy cơ. |

Không nên dùng một KPI làm căn cứ duy nhất cho thưởng/phạt hay quyết định nhạy cảm. Chỉ số có thể bị làm sai lệch nếu gắn thưởng không phù hợp; rà các hành vi như đóng việc trước khi xác nhận, bỏ qua phòng khó, trì hoãn báo lỗi hoặc loại dữ liệu bất lợi. Quản lý nên xem mẫu hồ sơ, lắng nghe nhân viên và kiểm tra chất lượng đầu ra.

## Bài tập thực hành

Bài tập: một máy nước nóng báo ngắt hai lần trong 48 giờ và nhân viên nhận thấy mùi khét nhẹ gần khu vực kỹ thuật. Hãy xếp ưu tiên, mô tả hành động ngay của người trực, thông tin cần ghi, điều gì không được tự làm và điều kiện mở lại.

### Lời giải chi tiết gợi ý

Lời giải: coi đây là dấu hiệu có thể liên quan nguy cơ, không phải phiếu bảo trì thông thường. Người trực bảo vệ khách và người lao động, tránh khu vực nếu cần; không chạm vào thiết bị, không tự khởi động lại, mở nắp hay thao tác điện. Báo quản lý ca và đầu mối khẩn cấp/đơn vị chuyên môn theo quy trình địa phương; nếu có nguy cơ tức thời, ưu tiên sơ tán và gọi dịch vụ khẩn cấp thích hợp, không chờ quản lý. Ghi thời gian, vị trí, mã thiết bị nếu biết, dấu hiệu quan sát, số lần, ai đã được báo và biện pháp bảo vệ; không suy đoán nguyên nhân. Khóa thiết bị/phòng trong phạm vi thẩm quyền, cung cấp phương án dịch vụ/đổi phòng cho khách. Chỉ đưa lại vào sử dụng sau khi người đủ năng lực xử lý, kiểm tra theo yêu cầu và người có thẩm quyền xác nhận; ghi báo cáo nghiệm thu, cập nhật lịch và điều tra nguyên nhân tái diễn.

## Lỗi thường gặp và cách khắc phục

| Lỗi | Hệ quả | Cách khắc phục |
|---|---|---|
| **Chạy lại thiết bị sau mỗi lần ngắt** | Dấu hiệu nguy hiểm hoặc lỗi lặp bị che khuất, gây hỏng nặng hơn và rủi ro cho người. | Có thể che dấu hiệu nguy hiểm. Tuân thủ ngưỡng dừng và chuyển người đủ năng lực. |
| **Lịch bảo trì sao chép từ cơ sở khác** | Chu kỳ không phù hợp thiết bị/điều kiện và có thể làm mất bảo hành hoặc bỏ kiểm soát cần thiết. | Điều kiện và thiết bị không giống nhau. Dựa hướng dẫn nhà sản xuất và yêu cầu đã xác minh. |
| **Phiếu việc đóng khi nhà thầu rời đi** | Không xác nhận chức năng hoặc điều kiện mở lại; lỗi có thể tái diễn ngay. | Cần nghiệm thu kết quả, ghi khuyến nghị và xác định điều kiện vận hành. |
| **Không ghi mã tài sản/lịch sử** | Không ghép được sự cố cùng thiết bị, khiến lỗi lặp bị coi như việc rời rạc. | Không thấy lỗi lặp. Dùng mã ổn định và kết nối các phiếu cùng thiết bị. |
| **Tập trung vào chi phí sửa tức thời** | Bỏ qua thời gian ngừng, tác động tới khách, an toàn và chi phí vòng đời. | Bỏ qua gián đoạn, an toàn và tuổi thọ. Đánh giá toàn vòng đời bởi người có thẩm quyền. |
| **Bỏ qua thiết bị dự phòng** | Thiết bị dự phòng có thể không hoạt động khi dịch vụ chính hỏng. | Thiết bị dự phòng không kiểm tra có thể hỏng lúc cần. Theo dõi tình trạng và điều kiện bảo quản. |

Khi phát hiện lỗi lặp, xử lý việc đang ảnh hưởng khách trước, rồi tìm nguyên nhân trong quy trình, dụng cụ, giao tiếp, tải và quyền hạn. Ghi lại việc khắc phục tạm thời, giải pháp lâu dài, người phụ trách và ngày kiểm tra lại. Nếu biện pháp không hiệu quả hoặc tạo rủi ro mới, dừng và đưa về trạng thái an toàn đã biết; không che lỗi bằng cách xóa lịch sử hoặc thay định nghĩa.

## Checklist dùng ngay

- [ ] Danh mục tài sản có mã và vị trí rõ ràng.
- [ ] Tài sản trọng yếu được phân loại theo tác động.
- [ ] Nguồn hướng dẫn nhà sản xuất/nhà thầu có thể truy cập.
- [ ] Chu kỳ được xác minh, không tự đặt thay yêu cầu bắt buộc.
- [ ] Người được giao việc đúng năng lực và giới hạn thao tác.
- [ ] Có quy tắc dừng/khóa khu vực và gọi hỗ trợ.
- [ ] Phiếu ghi dấu hiệu quan sát và mức ảnh hưởng.
- [ ] Lịch có nhắc trước hạn và điều phối phòng/khách.
- [ ] Nghiệm thu được ghi trước khi mở lại tài sản/phòng.
- [ ] Phụ tùng có điều kiện bảo quản và người kiểm kê.
- [ ] Lỗi lặp được xem theo xu hướng và nguyên nhân.
- [ ] Quy định địa phương và an toàn được xác minh với chuyên gia phù hợp.

## Biểu mẫu áp dụng tại cơ sở

Mẫu phiếu: Mã tài sản | Vị trí | Thời điểm/dấu hiệu | Ảnh hưởng | Mức ưu tiên | Biện pháp bảo vệ | Người báo | Người nhận | Năng lực/nhà thầu | Kết quả | Vật tư | Kiểm tra nghiệm thu | Trạng thái khóa/mở | Lịch tiếp theo | Nguyên nhân đã xác minh/chưa xác minh.

| Trường kiểm soát | Điền tại cơ sở |
|---|---|
| Người chịu trách nhiệm / người thay thế | ______________________________ |
| Nguồn dữ liệu / biểu mẫu chính thức | ______________________________ |
| Mức ưu tiên và kênh báo việc | ______________________________ |
| Phiên bản / ngày hiệu lực | ______________________________ |
| Người duyệt / ngày rà soát kế tiếp | ______________________________ |

## An toàn, bảo mật và giới hạn áp dụng

Tùy biến chương này theo mặt bằng, quy mô, dịch vụ, năng lực nhân sự, phần mềm và quy định áp dụng tại nơi hoạt động. Xác minh yêu cầu pháp lý, lao động, thuế, an toàn, bảo vệ dữ liệu, điều khoản nền tảng và chuyên môn kỹ thuật với cơ quan/chuyên gia phù hợp trước khi triển khai; nội dung không phải tư vấn cá nhân hóa và không thay thế hồ sơ chính thức. Không đưa tên, số giấy tờ, thông tin liên hệ, dữ liệu thanh toán hay chi tiết sức khỏe khách vào biểu mẫu mở nếu không cần. Phân quyền, lưu trữ và xóa dữ liệu theo chính sách đã được xác minh.

## Nguyên tắc triển khai và kiểm soát

**Một nguồn dữ liệu được thống nhất.** Trước khi dùng biểu mẫu, cơ sở xác định đâu là lịch phòng, sổ việc, danh bạ và báo cáo chuẩn. Nếu đang có nhiều bảng, chọn một nguồn chính, chỉ định người cập nhật và quy trình đối chiếu. Khi phải ghi giấy vì mất mạng, ghi rõ ai giữ bản, nơi cất, thời điểm nhập bù và cách hủy bản sao không còn cần. Không lưu mật khẩu, dữ liệu thẻ thanh toán, mã OTP hay hồ sơ nhận diện khách trong tài liệu đào tạo hoặc bảng theo dõi thông thường.

**Thẩm quyền đi cùng trách nhiệm.** Chỉ giao việc mà người nhận được đào tạo, có công cụ và quyền phù hợp. Từng vai trò cần biết giới hạn: việc nào tự xử lý, việc nào cần quản lý, việc nào dừng thao tác và gọi chuyên môn. Người chịu trách nhiệm cuối cùng không nhất thiết tự làm mọi bước nhưng phải xác nhận đầu ra. Khi ca vắng quản lý, chỉ định người thay thế trước chứ không để nhân viên tự đoán quyền.

**Thử nhỏ, đo đủ, mở rộng có điều kiện.** Chạy thử quy trình trong phạm vi hẹp, có thời hạn và điều kiện dừng. Đo cả kết quả chính lẫn tác động phụ: thời gian, lỗi, phản hồi, chất lượng, an toàn và tải nhân viên. So sánh các kỳ có bối cảnh tương đồng; ghi số mẫu và nguồn. Nếu kết quả xấu hoặc dữ liệu chưa đáng tin, dừng thử, bảo vệ khách và rà lại giả định. Không xem một ví dụ minh họa là chuẩn thị trường.

**Rà soát sau thay đổi.** Khi đổi mặt bằng, nhân sự, tiện ích, phần mềm, nhà cung cấp hoặc quy trình, kiểm tra các chương liên quan cùng lúc. Gắn người duyệt, phiên bản, ngày hiệu lực, người được hướng dẫn và lịch rà soát. Sau sự cố nghiêm trọng, rà soát sớm hơn lịch định kỳ. Thu hồi bản cũ ở nơi làm việc để nhân viên không dùng nhầm; nếu giữ bản lưu, đánh dấu rõ không còn hiệu lực.

**Bảo vệ trải nghiệm mà không bỏ qua giới hạn.** Thông tin cho khách cần trung thực, đúng lúc và có đầu mối tiếp theo. Không hứa thời gian sửa chữa, mức hoàn, kết quả tài chính hoặc an toàn khi chưa có thẩm quyền/căn cứ. Khi có nguy cơ tức thời, theo quy trình khẩn cấp đã xác minh tại địa phương; các mục tiêu thời gian nội bộ không được làm chậm bảo vệ người. Nội dung này là khung vận hành, không phải tư vấn cá nhân hóa về pháp lý, tài chính, kế toán, y tế, an toàn kỹ thuật hay lao động.

## Hướng dẫn hiệu chỉnh tại cơ sở

Trước khi áp dụng, điền tên vai trò thay vì chỉ tên người để quy trình sống sót qua thay ca; tuy nhiên danh sách liên lạc thực tế cần cập nhật tại nơi có quyền truy cập phù hợp. Xác định ngôn ngữ dễ hiểu, tên trạng thái đang dùng, phần mềm hiện có và mẫu giấy dự phòng. Kiểm tra các bước tại hiện trường: thời gian đi lại, vị trí dụng cụ, tín hiệu mạng, ánh sáng và khả năng hỗ trợ người cần trợ giúp. Nếu một bước không thể thực hiện trong môi trường thật, điều chỉnh quy trình thay vì yêu cầu nhân viên ký xác nhận hình thức.

Tổ chức diễn tập ngắn bằng một tình huống bình thường, một trường hợp quá tải và một ngoại lệ. Người quan sát ghi thời gian, điểm bàn giao, câu hỏi phát sinh và việc người tham gia không biết phải làm gì. Hỏi nhân viên mới diễn đạt lại quy trình bằng lời của họ; nếu họ hiểu khác nhau, sửa tài liệu trước khi đào tạo tiếp. Ghi lại phiên bản và người đã nhận hướng dẫn, nhưng chỉ thu thập thông tin cần cho chứng minh đào tạo. Kết thúc mỗi lần thử bằng quyết định rõ: áp dụng, sửa rồi thử lại, hoặc dừng; kèm người phụ trách và hạn hoàn thành.

## Bài tập rà soát chéo và đáp án gợi ý

Tại cuộc họp vận hành, chọn một chỉ số hoặc quy trình trong chương này và hỏi: nguồn nào tạo dữ kiện, ai kiểm tra, ai có quyền quyết định, trường hợp nào cần dừng, khách được cập nhật lúc nào và làm sao biết việc thực sự hoàn tất? Sau đó yêu cầu một người ở bộ phận khác đóng vai người nhận bàn giao. Nếu họ phải hỏi lại dữ kiện cốt lõi hoặc không biết bước tiếp theo, luồng chưa đủ rõ. Viết lại thành một bản thử tối đa một trang, gắn tên vai trò, mốc cập nhật, tiêu chí hoàn tất và đường leo thang; kiểm tra trong ca kế tiếp.

Đáp án gợi ý không phải một câu cố định. Một phương án đạt yêu cầu nêu được nguồn dữ liệu có thể kiểm tra, người chịu trách nhiệm cuối cùng, dấu hiệu kích hoạt hành động, một cách bảo vệ khách/nhân viên, một đầu ra có thể xác nhận và giới hạn của kết luận. Nếu chưa biết quy định hay thông số chuyên môn, đáp án đúng là đánh dấu cần xác minh và hỏi nguồn có thẩm quyền thay vì tự đặt chuẩn. Nếu phát hiện nguy cơ tức thời, xử lý bảo vệ người trước rồi mới hoàn thiện hồ sơ. Sau khi thử, kiểm tra kết quả và lưu bằng chứng ở nơi phân quyền; không coi việc hoàn thành bài tập là phê duyệt áp dụng.

# 31 — Quản lý sự cố, phân loại mức độ và liên lạc

## Mục đích và phạm vi
Thiết lập cách nhận diện, bảo vệ người, điều phối, ghi nhận và khôi phục sau sự cố vận hành. Chương này là khung quản trị nội bộ, không thay hướng dẫn của cơ quan khẩn cấp, chuyên gia y tế, PCCC, an ninh hoặc yêu cầu pháp lý địa phương. Khi có nguy cơ tức thời, ưu tiên an toàn, sơ tán và gọi dịch vụ khẩn cấp phù hợp; không chờ phê duyệt hành chính.

Chương trả lời câu hỏi vận hành: **Ai đang gặp nguy cơ, khu vực nào cần bảo vệ, hỗ trợ nào cần gọi, thông tin gì đáng tin và ai là người phát ngôn?**. Mọi con số trong tình huống và bảng là giả định minh họa để thực hành, không phải dữ liệu thị trường, mức chuẩn bắt buộc hay cam kết kết quả. Cơ sở cần thay bằng dữ liệu đã kiểm tra, điều kiện thực tế và vai trò được phân công.

## Khung tư duy và thuật ngữ

| Khái niệm | Cách hiểu và cách dùng |
|---|---|
| **Sự cố và near-miss** | Sự cố là sự kiện đã gây ảnh hưởng; near-miss là tình huống suýt gây hại. Ghi cả hai để học, không nhằm đổ lỗi. Mức độ dựa trên hậu quả tiềm năng, không chỉ thiệt hại đã thấy. |
| **Phân cấp ưu tiên** | Mức khẩn cấp tức thời, ảnh hưởng đáng kể nhưng kiểm soát được, và sự cố nhỏ cần theo dõi cần được định nghĩa bằng ví dụ tại cơ sở. Tín hiệu nguy hiểm luôn vượt mọi SLA nội bộ. |
| **Chỉ huy một đầu mối** | Trong sự cố, chỉ định người điều phối hiện trường/đầu mối thông tin theo quy mô. Người này phân việc và ghi nhận; không thay vai trò cơ quan chức năng hoặc chuyên gia. |
| **Thông tin đã xác minh** | Thông báo phân biệt điều đã biết, chưa biết, hành động hiện tại và cập nhật tiếp theo. Không phỏng đoán nguyên nhân, danh tính hoặc trách nhiệm. |
| **Liên lạc theo nhu cầu** | Khách, nhân viên, chủ cơ sở, nhà cung cấp và cơ quan bên ngoài nhận thông tin khác nhau. Chia sẻ tối thiểu cần thiết và giữ một bản cập nhật thống nhất. |
| **Khôi phục và học tập** | Chỉ mở lại khu vực khi điều kiện được người có thẩm quyền xác nhận. Sau sự cố, lưu dấu thời gian, tác động, quyết định, nguồn lực, hỗ trợ khách và hành động phòng ngừa. |

Dùng các khái niệm trên như một chuỗi quyết định: xác định dữ kiện, hiểu giới hạn, chọn người có thẩm quyền, hành động, rồi xác nhận kết quả. Tách sự kiện quan sát được khỏi giả thuyết và quyết định; ghi nguồn cùng thời điểm. Khi thiếu dữ liệu, báo rõ độ không chắc chắn thay vì làm tròn đến một câu trả lời có vẻ chắc chắn.

## Tình huống thực tế giả định và bảng làm việc
Tình huống minh họa giả định tại Hội An, Quảng Nam (địa điểm và số liệu chỉ để thực hành, không phải dữ liệu thị trường): cơ sở có 12 phòng phát hiện nước rò từ trần hành lang, gần khu vực có thiết bị điện. Nhân viên nhìn thấy nước nhưng chưa biết nguồn. Việc đầu tiên là tránh khu vực nguy hiểm và bảo vệ khách, không tự leo trần hoặc chạm thiết bị; báo đầu mối ca, gọi hỗ trợ chuyên môn, cắt/ cô lập nguồn chỉ khi quy trình và người đủ năng lực cho phép. Quản lý bố trí lối đi thay thế, kiểm tra phòng ảnh hưởng, cập nhật khách bằng thông tin đã xác minh và ghi mốc thời gian. Số điện thoại/cơ quan khẩn cấp phải được cơ sở tự xác minh và cập nhật tại địa phương; không điền số chưa kiểm chứng vào mẫu.

| Tình huống | Mức | Hành động khởi đầu | Lưu ý |
| --- | --- | --- | --- |
| Nguy cơ tức thời đến người | Cấp khẩn | Bảo vệ/sơ tán, gọi dịch vụ khẩn cấp | Không chờ người quản lý trả lời |
| Mất dịch vụ ảnh hưởng nhiều phòng | Cao | Cô lập phạm vi, điều phối nhà thầu/khách | Cập nhật theo mốc |
| Khiếu nại cá nhân không có nguy cơ | Thông thường/nhạy cảm | Người tiếp nhận và quản lý ca | Bảo mật, ghi dữ kiện cần thiết |
| Near-miss thiết bị | Theo tiềm năng rủi ro | Bảo vệ khu vực, báo bảo trì | Không bỏ qua vì chưa có thiệt hại |

Bảng dùng để hướng dẫn cách ghi và kiểm tra, không thay sổ kế toán hoặc hồ sơ chính thức. Người lập cần ghi kỳ, phạm vi, định nghĩa, nguồn dữ liệu, giả định và giới hạn; nếu thông tin thay đổi giữa thời điểm lập với lúc thực hiện, cập nhật phiên bản và báo người nhận hành động. Không dùng bảng tổng hợp để chia sẻ dữ liệu cá nhân hoặc thông tin nhạy cảm vượt nhu cầu công việc.

## Quy trình thực hiện từng bước

### Bước 1. Nhận diện và phân loại nhanh

Người đầu tiên phát hiện mô tả điều quan sát: vị trí, dấu hiệu, số người/khu vực có thể bị ảnh hưởng. Xác định có nguy cơ tức thời hay không theo hướng dẫn được cơ sở huấn luyện. Không chẩn đoán y tế, kết luận nguyên nhân kỹ thuật hoặc hỏi khách những câu không cần thiết khi cần đưa họ ra an toàn.

### Bước 2. Bảo vệ người và khu vực

Ưu tiên cảnh báo, sơ tán hoặc giữ khoảng cách theo tình huống và hướng dẫn chuyên môn. Không tự xử lý vượt năng lực. Duy trì lối tiếp cận cho lực lượng hỗ trợ, dùng biển/barricade an toàn theo quy trình, kiểm tra người cần hỗ trợ đặc biệt một cách tôn trọng. Ghi ai đã được báo và ai đang điều phối.

### Bước 3. Kích hoạt liên lạc và chỉ huy

Gọi người phụ trách ca/đầu mối khẩn cấp và dịch vụ phù hợp với mức độ. Nếu không liên lạc được, dùng danh sách dự phòng đã xác minh. Chỉ định một đầu mối cập nhật, một người ghi thời gian và một người phụ trách khách nếu nhân lực cho phép. Không để nhân viên phát ngôn công khai khi chưa được giao.

### Bước 4. Cập nhật dữ kiện và quyết định

Tạo nhật ký theo thời gian: điều đã biết, nguồn, điều chưa rõ, hành động, người quyết định và kết quả. Mỗi bản cập nhật có thời điểm kế tiếp. Tránh ghi phỏng đoán, đánh giá cảm tính hay thông tin cá nhân ngoài nhu cầu; giữ hồ sơ theo quy trình bảo mật và lưu trữ.

### Bước 5. Hỗ trợ khách và duy trì dịch vụ

Thông báo ngắn gọn, đúng sự thật, chỉ rõ khu vực tránh, lựa chọn thay thế và khi nào cập nhật. Không cam kết thời gian khôi phục chưa được chuyên môn xác nhận. Bố trí phòng thay thế, nước uống hoặc hỗ trợ khác chỉ trong khả năng và thẩm quyền; ghi sự đồng ý/trao đổi cần thiết mà không lưu quá mức.

### Bước 6. Khôi phục, báo cáo và rà soát

Khu vực tiếp tục đóng đến khi điều kiện được người đủ năng lực xác nhận. Cập nhật trạng thái phòng, tồn bán, lịch bảo trì và thông báo nội bộ. Sau khi ổn định, tổ chức rà soát tập trung vào hệ thống: điều gì hoạt động, chậm ở đâu, thông tin nào thiếu và hành động khắc phục. Giao chủ sở hữu/hạn, kiểm tra hoàn thành và cập nhật diễn tập.

## Chỉ số theo dõi và cách diễn giải

Chọn một tập nhỏ chỉ số đủ trả lời câu hỏi vận hành, ghi công thức, mẫu số, kỳ, nguồn, người sở hữu và thời điểm cập nhật. Với mỗi chỉ số kết quả, chọn ít nhất một chỉ số cân bằng để phát hiện đánh đổi không mong muốn. Xem xu hướng qua nhiều kỳ tương đồng, ghi số lượng quan sát; nếu ít dữ liệu, mô tả như tín hiệu cần theo dõi chứ không khẳng định quan hệ nhân quả. Tách lỗi dữ liệu khỏi kết quả thực tế, và không thay đổi định nghĩa giữa các kỳ để làm đẹp so sánh.

| Chỉ số | Công thức và ví dụ giả định | Cách dùng / giới hạn |
|---|---|---|
| Thời gian đến hành động bảo vệ đầu tiên | Từ lúc phát hiện đến cảnh báo/cách ly/sơ tán phù hợp; báo theo từng sự cố | Không đặt mục tiêu làm chậm bảo vệ; thời gian ngắn không thay cho hành động đúng. |
| Tính đầy đủ nhật ký | `Sự cố có mốc giờ, nguồn, quyết định, người nhận và trạng thái / sự cố được rà`; 9/10 = 90% | Hồ sơ đầy đủ không đồng nghĩa xử lý an toàn; bảo vệ người trước ghi chép. |
| Near-miss được giao hành động | `Near-miss có chủ sở hữu và hạn / near-miss đã rà`; ví dụ 4/5 = 80% | Xem cả nguy cơ tiềm năng; không trừng phạt việc báo cáo trung thực. |
| Hành động khắc phục được xác nhận | `Hành động đã kiểm tra hiệu lực / hành động đến hạn`; ghi theo mức rủi ro | Đóng khi có bằng chứng hiệu lực; nếu thất bại, mở lại và tăng biện pháp kiểm soát. |
| Lần diễn tập có bài học đóng | Ghi số bài học đã có chủ, hạn và xác nhận sau diễn tập | Mẫu nhỏ/diễn tập không thay yêu cầu hoặc kiểm tra của cơ quan chuyên môn. |

Không nên dùng một KPI làm căn cứ duy nhất cho thưởng/phạt hay quyết định nhạy cảm. Chỉ số có thể bị làm sai lệch nếu gắn thưởng không phù hợp; rà các hành vi như đóng việc trước khi xác nhận, bỏ qua phòng khó, trì hoãn báo lỗi hoặc loại dữ liệu bất lợi. Quản lý nên xem mẫu hồ sơ, lắng nghe nhân viên và kiểm tra chất lượng đầu ra.

## Bài tập thực hành

Bài tập: lúc 23:30 khách báo ngửi thấy mùi khét ở hành lang; nhân viên ca đêm không thấy khói, hệ thống cảnh báo chưa báo động. Nêu 5 hành động đầu tiên, thông tin nào cần xác minh, khi nào phải gọi lực lượng khẩn cấp và điều gì tuyệt đối không được giả định.

### Lời giải chi tiết gợi ý

Lời giải mẫu: (1) tiếp cận thận trọng, không đi vào vùng nguy hiểm; hỏi vị trí và số người ở gần một cách ngắn gọn. (2) Bảo vệ khách/nhân viên, hướng dẫn rời khu vực hoặc làm theo kế hoạch ứng phó tại cơ sở. (3) Báo đầu mối ca và kích hoạt quy trình; nếu có dấu hiệu nguy cơ tức thời, khói/lửa, triệu chứng hoặc tình huống vượt khả năng đánh giá, gọi dịch vụ khẩn cấp tại địa phương theo kế hoạch đã xác minh, không chờ cảnh báo tự động. (4) Không chạm thiết bị, không mở cửa/khu vực có thể làm tăng nguy cơ, không tự cắt điện nếu chưa được đào tạo/quy trình cho phép. (5) Ghi thời gian, vị trí, quan sát, người được báo và hành động; cập nhật khách bằng thông tin thật. Xác minh tình trạng bằng người có năng lực và cơ quan phù hợp. Không giả định không có nguy hiểm chỉ vì chưa có khói/còi, không suy đoán nguyên nhân và không cam kết an toàn cho đến khi người có thẩm quyền xác nhận. Nhật ký sự cố không thay báo cáo bắt buộc; cơ sở cần xác minh yêu cầu địa phương.

## Lỗi thường gặp và cách khắc phục

| Lỗi | Hệ quả | Cách khắc phục |
|---|---|---|
| **Chờ quản lý trước khi bảo vệ khách** | Có thể trì hoãn sơ tán/cảnh báo hoặc gọi trợ giúp khi nguy cơ tức thời. | Có thể làm chậm phản ứng. Nguy cơ tức thời ưu tiên quy trình khẩn cấp. |
| **Đưa ra nguyên nhân khi chưa kiểm chứng** | Thông tin sai có thể khiến khách/nhân viên chọn hành động không an toàn. | Làm sai thông tin và ảnh hưởng quyết định. Nói rõ điều đã biết/chưa biết. |
| **Nhiều người phát ngôn khác nhau** | Thông tin mâu thuẫn làm khách và lực lượng hỗ trợ không biết bản nào mới nhất. | Gây nhầm lẫn. Chỉ định đầu mối và nhịp cập nhật. |
| **Mở khu vực ngay khi dấu hiệu biến mất** | Nguyên nhân và điều kiện an toàn có thể chưa được xác nhận. | Nguy cơ chưa được xác nhận. Chờ đánh giá chuyên môn theo quy trình. |
| **Ghi hồ sơ quá nhiều chi tiết cá nhân** | Tăng nguy cơ truy cập sai mục đích và lộ dữ liệu nhạy cảm. | Tăng rủi ro riêng tư. Thu thập tối thiểu, phân quyền và lưu đúng thời hạn. |
| **Rà soát để tìm người đáng trách** | Nhân viên có thể ngừng báo near-miss, làm mất tín hiệu phòng ngừa. | Nhân viên ngại báo near-miss. Phân tích nguyên nhân hệ thống, vẫn giữ trách nhiệm phù hợp. |

Khi phát hiện lỗi lặp, xử lý việc đang ảnh hưởng khách trước, rồi tìm nguyên nhân trong quy trình, dụng cụ, giao tiếp, tải và quyền hạn. Ghi lại việc khắc phục tạm thời, giải pháp lâu dài, người phụ trách và ngày kiểm tra lại. Nếu biện pháp không hiệu quả hoặc tạo rủi ro mới, dừng và đưa về trạng thái an toàn đã biết; không che lỗi bằng cách xóa lịch sử hoặc thay định nghĩa.

## Checklist dùng ngay

- [ ] Danh bạ khẩn cấp đã xác minh theo địa bàn và có ngày rà soát.
- [ ] Nhân viên biết dấu hiệu kích hoạt và đường thoát theo huấn luyện.
- [ ] Nguy cơ tức thời không bị chặn bởi SLA/duyệt quản lý.
- [ ] Có đầu mối chỉ huy và người thay thế theo ca.
- [ ] Có mẫu nhật ký thời gian, nguồn và quyết định.
- [ ] Thông tin chưa xác minh được gắn nhãn rõ.
- [ ] Khách được bảo vệ và cập nhật bằng thông tin cần thiết.
- [ ] Không thực hiện thao tác vượt năng lực.
- [ ] Khu vực/thiết bị chỉ mở lại sau xác nhận phù hợp.
- [ ] Báo cáo tuân thủ địa phương được kiểm tra với chuyên gia.
- [ ] Có phương án phục hồi dịch vụ và tồn phòng.
- [ ] Near-miss và bài học có người nhận, hạn và kiểm tra lại.

## Biểu mẫu áp dụng tại cơ sở

Mẫu nhật ký: Mã sự cố | Ngày/giờ | Vị trí | Người phát hiện | Dấu hiệu quan sát | Mức ưu tiên | Ai bị ảnh hưởng | Hành động bảo vệ | Dịch vụ/đầu mối được gọi | Người điều phối | Thông tin đã xác minh/chưa xác minh | Mốc cập nhật | Điều kiện mở lại | Bài học | Người duyệt.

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

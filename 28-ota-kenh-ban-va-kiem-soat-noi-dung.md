# 28 — OTA, kênh bán và kiểm soát tồn phòng

## Mục đích và phạm vi
Quản trị kênh phân phối trực tuyến như một hệ thống vận hành: nội dung, giá, tồn, điều kiện bán, xác nhận đặt, thay đổi và đối soát. Chương không khuyến nghị nền tảng cụ thể hay cam kết hiệu quả; phí, quy tắc xếp hạng, điều kiện hợp đồng và nghĩa vụ pháp lý phải được kiểm tra trực tiếp theo tài khoản và địa phương.

Chương trả lời câu hỏi vận hành: **Làm sao giữ thông tin nhất quán giữa các kênh, bán đúng số phòng có thể phục vụ và hiểu doanh thu ròng sau chi phí phân phối?**. Mọi con số trong tình huống và bảng là giả định minh họa để thực hành, không phải dữ liệu thị trường, mức chuẩn bắt buộc hay cam kết kết quả. Cơ sở cần thay bằng dữ liệu đã kiểm tra, điều kiện thực tế và vai trò được phân công.

## Khung tư duy và thuật ngữ

| Khái niệm | Cách hiểu và cách dùng |
|---|---|
| **Kênh và nguồn sự thật** | OTA, website trực tiếp, điện thoại và đại lý đều có thể tạo đặt. Phải chọn hệ thống/quy trình chuẩn làm nguồn tồn phòng; không để nhiều bảng không đồng bộ cùng được coi là đúng. |
| **Tồn phòng và đồng bộ** | Tồn bán thay đổi khi đặt, hủy, khóa bảo trì hoặc giữ phòng. Độ trễ đồng bộ có thể gây bán vượt tồn; đặt quy trình kiểm tra và phương án tạm dừng kênh theo thẩm quyền. |
| **Giá hiển thị và giá ròng** | Giá khách nhìn thấy có thể gồm hoặc không gồm thuế, phí, ưu đãi và điều kiện khác. So sánh trên cùng cơ sở; tính hoa hồng/chi phí kênh theo hợp đồng để đánh giá đóng góp, không chỉ nhìn doanh thu gộp. |
| **Nội dung đúng với dịch vụ** | Ảnh, mô tả tiện ích, sức chứa, giờ, vị trí, khả năng tiếp cận và quy định phải phản ánh thực tế. Thông tin cũ tạo kỳ vọng sai, khiếu nại và rủi ro an toàn. |
| **Parity và chính sách** | Điều kiện giá, hủy, thanh toán, đặt cọc, hoàn tiền và quy định giá giữa kênh có thể chịu hợp đồng/nền tảng/luật. Kiểm tra văn bản hiện hành trước khi điều chỉnh; không suy luận từ hướng dẫn cũ. |
| **Đối soát theo mã đặt** | Mã kênh và mã nội bộ cần liên kết để tìm hủy, sửa giá, no-show, hoa hồng và thanh toán. Không lưu dữ liệu thanh toán nhạy cảm trong bảng theo dõi phổ thông. |

Dùng các khái niệm trên như một chuỗi quyết định: xác định dữ kiện, hiểu giới hạn, chọn người có thẩm quyền, hành động, rồi xác nhận kết quả. Tách sự kiện quan sát được khỏi giả thuyết và quyết định; ghi nguồn cùng thời điểm. Khi thiếu dữ liệu, báo rõ độ không chắc chắn thay vì làm tròn đến một câu trả lời có vẻ chắc chắn.

## Tình huống thực tế giả định và bảng làm việc
Ví dụ minh họa giả định tại Phú Quốc, Kiên Giang (địa điểm và số liệu chỉ để thực hành, không phải dữ liệu thị trường): homestay 10 phòng phân phối trên hai OTA và kênh trực tiếp. Một phòng bị khóa vì máy lạnh chưa sửa nhưng tồn trên OTA B vẫn 10 trong 40 phút do đồng bộ trễ; kênh A đã bán 9 phòng cuối tuần. Quản lý phát hiện và tạm khóa bán theo quy trình, rà các booking mới, xác nhận tồn ở nguồn chuẩn và liên hệ hỗ trợ nền tảng khi cần. Bảng minh họa dùng phí giả định 15% và giá 1,000,000 đồng; không đại diện mức phí thực tế hoặc điều khoản hợp đồng. Mục tiêu là nhìn sự khác nhau giữa doanh thu gộp và đóng góp trước chi phí vận hành.

| Kênh | Đêm phòng | Giá/đêm giả định | Phí giả định | Đóng góp minh họa |
| --- | --- | --- | --- | --- |
| OTA A | 5 | 1,000,000 | 15% giả định | 4,250,000 trước chi phí khác |
| OTA B | 3 | 1,000,000 | 15% giả định | 2,550,000 trước chi phí khác |
| Trực tiếp | 2 | 950,000 | 0% phí nền tảng giả định | 1,900,000 trước chi phí khác |
| Tổng | 10 | — | — | 8,700,000 theo giả định |

Bảng dùng để hướng dẫn cách ghi và kiểm tra, không thay sổ kế toán hoặc hồ sơ chính thức. Người lập cần ghi kỳ, phạm vi, định nghĩa, nguồn dữ liệu, giả định và giới hạn; nếu thông tin thay đổi giữa thời điểm lập với lúc thực hiện, cập nhật phiên bản và báo người nhận hành động. Không dùng bảng tổng hợp để chia sẻ dữ liệu cá nhân hoặc thông tin nhạy cảm vượt nhu cầu công việc.

## Quy trình thực hiện từng bước

### Bước 1. Kiểm tra danh mục kênh và quyền

Lập danh sách kênh hoạt động, tài khoản, người có quyền sửa giá/tồn/chính sách, đầu mối hỗ trợ và hợp đồng đang hiệu lực. Thu hồi quyền người không còn phụ trách theo quy trình an ninh. Bật xác thực và quản lý thông tin đăng nhập qua phương thức được cơ sở phê duyệt; không gửi mật khẩu/OTP trong nhóm chat.

### Bước 2. Chuẩn hóa nội dung và điều kiện

So từng kênh với chuẩn dịch vụ được duyệt: tên phòng, số khách tối đa, diện tích nếu công bố, tiện ích thực có, ảnh mới, giờ, điều kiện thanh toán/hủy và phụ phí. Ghi nơi cần xác minh thay vì tự thêm. Sắp lịch rà soát khi có thay đổi tiện ích, công trình, mùa vụ hoặc quy định; lưu ngày kiểm tra và người duyệt.

### Bước 3. Thiết lập nguồn tồn và quy tắc khóa

Chọn nguồn tồn trung tâm và xác định ai cập nhật khi có đặt ngoại tuyến, bảo trì, chủ nhà sử dụng hoặc đóng phòng. Đặt thời gian kiểm tra đồng bộ phù hợp công cụ; chạy thử thay đổi nhỏ trước khi mở bán. Quy định ai có quyền đóng kênh nếu phát hiện sai tồn, cách khôi phục và cách kiểm tra các đặt mới trong thời gian gián đoạn.

### Bước 4. Rà giá và khả năng phục vụ

Đối chiếu giá/điều kiện theo cùng kỳ lưu trú, loại phòng, số khách và bao gồm thuế/phí hay chưa. Tính đóng góp dự kiến sau chi phí kênh, khuyến mại, hủy và chi phí biến đổi; không áp công thức giống nhau cho mọi hợp đồng. Nếu dữ liệu không rõ, giữ quyết định trong thẩm quyền và hỏi bộ phận kế toán/đơn vị có chuyên môn.

### Bước 5. Xử lý đặt, sửa đổi và hủy

Khi nhận đặt, kiểm tra mã kênh, trạng thái, ngày, số lượng, loại phòng, yêu cầu cần chuyển giao và thời điểm cập nhật tồn. Khi sửa/hủy, cập nhật hệ thống chuẩn rồi kiểm tra các kênh khác. Quy trình không được suy đoán việc khách đã thanh toán hay được hoàn; tra chính sách áp dụng và ghi người xử lý.

### Bước 6. Đối soát và xử lý sai lệch

Theo kỳ, so số đêm phòng, giá, ưu đãi, hủy, hoa hồng/khấu trừ, tiền chuyển và mã đặt. Tạo danh sách lệch: thiếu đặt, trùng, sai giá, hoàn chưa khớp, tồn lỗi. Giao một người điều tra và hạn xử lý; lưu bằng chứng phù hợp, không đưa dữ liệu thanh toán nhạy cảm vào báo cáo mở. Xem đóng góp theo kênh cùng chất lượng và mức độ rủi ro.

## Chỉ số theo dõi và cách diễn giải

Chọn một tập nhỏ chỉ số đủ trả lời câu hỏi vận hành, ghi công thức, mẫu số, kỳ, nguồn, người sở hữu và thời điểm cập nhật. Với mỗi chỉ số kết quả, chọn ít nhất một chỉ số cân bằng để phát hiện đánh đổi không mong muốn. Xem xu hướng qua nhiều kỳ tương đồng, ghi số lượng quan sát; nếu ít dữ liệu, mô tả như tín hiệu cần theo dõi chứ không khẳng định quan hệ nhân quả. Tách lỗi dữ liệu khỏi kết quả thực tế, và không thay đổi định nghĩa giữa các kỳ để làm đẹp so sánh.

| Chỉ số | Công thức và ví dụ giả định | Cách dùng / giới hạn |
|---|---|---|
| Đóng góp sau phí kênh | `Giá bán − phí/khuyến mại theo hợp đồng`; OTA: 1,000,000 × (1−15%) = 850,000 đồng/đêm trước chi phí khác; trực tiếp 950,000 đồng | Tỷ lệ 15% và giá là giả định minh họa, phải thay theo hợp đồng; chưa tính thuế, chi phí biến đổi hay hoàn. |
| Sai lệch tồn chưa xử lý | Số loại phòng/ngày mà kênh hiển thị khác nguồn tồn; ví dụ 1 loại phòng trong 2 kênh | Khi có sai lệch trọng yếu, áp dụng quy tắc hạn chế/dừng bán; không đợi báo cáo cuối ngày. |
| Đặt vượt tồn | Số đêm phòng xác nhận vượt số phòng bán được sau khi đối chiếu; mục tiêu kiểm soát là không có sự kiện chưa xử lý | Báo sự cố ngay, xử lý khách bị ảnh hưởng và tìm nguyên nhân đồng bộ. |
| Tỷ lệ hủy theo kênh | `Đặt bị hủy / đặt xác nhận ban đầu` trong một nhóm chính sách và mốc đặt tương đồng | Ghi kỳ, số mẫu và chính sách; không áp một tỷ lệ cho mọi kênh. |
| Lỗi nội dung xác minh | Số trường nội dung sai/đã kiểm tra; ví dụ 2/30 trường = 6.7% | Tách sai tiện ích/sức chứa có rủi ro khỏi lỗi chính tả; sửa nội dung trọng yếu trước. |

Không nên dùng một KPI làm căn cứ duy nhất cho thưởng/phạt hay quyết định nhạy cảm. Chỉ số có thể bị làm sai lệch nếu gắn thưởng không phù hợp; rà các hành vi như đóng việc trước khi xác nhận, bỏ qua phòng khó, trì hoãn báo lỗi hoặc loại dữ liệu bất lợi. Quản lý nên xem mẫu hồ sơ, lắng nghe nhân viên và kiểm tra chất lượng đầu ra.

## Bài tập thực hành

Bài tập: tồn trung tâm có 6 phòng còn bán. OTA A cho thấy 4 phòng đặt; OTA B hiển thị 5 đặt do đồng bộ chậm; hệ thống trực tiếp có 1 đặt mới chưa cập nhật kênh. Một phòng cần khóa bảo trì. Nêu thứ tự hành động để giảm nguy cơ bán vượt tồn và thông tin nào cần lưu trước khi mở bán lại.

### Lời giải chi tiết gợi ý

Lời giải: không cộng cơ học các con số hiển thị vì có thể là cùng đặt trùng hoặc khác thời điểm. Đóng/giới hạn bán theo quyền đã giao trong khi đối chiếu mã đặt ở nguồn chuẩn; khóa phòng bảo trì ngay trong nguồn chuẩn và các kênh theo quy trình. Kiểm tra đặt trực tiếp 1 phòng và đối chiếu xác nhận; kiểm tra mã kênh A/B, thời điểm cập nhật, trạng thái hủy/sửa và kết quả đồng bộ. Liên hệ hỗ trợ nền tảng nếu tồn không cập nhật, ghi mã sự việc và thời gian. Chỉ mở lại khi số tồn chuẩn đã được xác minh, phòng bảo trì vẫn khóa và từng kênh phản ánh con số đúng; người phụ trách thứ hai kiểm tra nếu quy trình yêu cầu. Lưu ảnh/chứng từ cần thiết theo chính sách, không lộ dữ liệu khách, đồng thời ghi nguyên nhân và cách tránh tái diễn. Khách có đặt bị ảnh hưởng cần được xử lý theo hợp đồng/chính sách và người có thẩm quyền; không tự hứa bồi hoàn hay hủy thay đổi điều khoản.

## Lỗi thường gặp và cách khắc phục

| Lỗi | Hệ quả | Cách khắc phục |
|---|---|---|
| **Coi mọi kênh cập nhật đồng thời** | Độ trễ có thể tạo bán vượt tồn hoặc xác nhận sai điều kiện. | Độ trễ hoặc lỗi tích hợp xảy ra. Đặt kiểm soát đồng bộ và ngưỡng dừng bán. |
| **Chỉ tối ưu lượt xem/đặt** | Lượt đặt cao có thể đi kèm phí, hủy và chi phí phục vụ làm giảm đóng góp. | Đặt không đảm bảo lợi nhuận hay phù hợp vận hành. Theo dõi doanh thu ròng, hủy, chi phí và phản hồi. |
| **Ảnh/mô tả không được kiểm tra** | Khách có thể mua dựa trên tiện ích/sức chứa không còn đúng, dẫn đến khiếu nại hoặc rủi ro. | Tiện ích sai tạo kỳ vọng sai. Rà với thực địa và duyệt phiên bản. |
| **Thay điều kiện mà không kiểm tra hợp đồng** | Điều kiện bán có thể sai hợp đồng, quy định hoặc chính sách đang hiệu lực. | Có thể vi phạm điều khoản hoặc quy định. Kiểm tra tài liệu hiện hành, hỏi chuyên môn. |
| **Dùng tài khoản chung không truy vết** | Không biết ai đổi giá/tồn, khó thu hồi quyền và xử lý sự cố bảo mật. | Khó thu hồi quyền và điều tra sửa đổi. Dùng quyền theo vai trò, ghi người thay đổi. |
| **Đối soát mỗi tổng tiền** | Sai booking, ngày ở, hủy hoặc khấu trừ có thể bị triệt tiêu trong tổng số. | Tổng giống nhau vẫn có thể sai booking cụ thể. So theo mã, ngày ở, giá, hủy và phí. |

Khi phát hiện lỗi lặp, xử lý việc đang ảnh hưởng khách trước, rồi tìm nguyên nhân trong quy trình, dụng cụ, giao tiếp, tải và quyền hạn. Ghi lại việc khắc phục tạm thời, giải pháp lâu dài, người phụ trách và ngày kiểm tra lại. Nếu biện pháp không hiệu quả hoặc tạo rủi ro mới, dừng và đưa về trạng thái an toàn đã biết; không che lỗi bằng cách xóa lịch sử hoặc thay định nghĩa.

## Checklist dùng ngay

- [ ] Danh sách kênh, hợp đồng và chủ sở hữu được cập nhật.
- [ ] Quyền tài khoản phù hợp vai trò và có người dự phòng.
- [ ] Nguồn tồn phòng duy nhất được quy định.
- [ ] Phòng khóa bảo trì đồng bộ sang kênh.
- [ ] Nội dung tiện ích, sức chứa và ảnh phản ánh hiện tại.
- [ ] Giá so sánh trên cùng cơ sở thuế/phí/điều kiện.
- [ ] Không tự suy luận về chính sách hủy/hoàn hoặc điều khoản.
- [ ] Có quy trình xử lý đồng bộ chậm và dừng bán.
- [ ] Booking ngoại tuyến cập nhật nguồn chuẩn.
- [ ] Hủy/sửa được kiểm tra trên các kênh liên quan.
- [ ] Đối soát theo mã đặt và khoản khấu trừ.
- [ ] Báo cáo không lộ dữ liệu thanh toán hoặc thông tin khách không cần thiết.

## Biểu mẫu áp dụng tại cơ sở

Mẫu kiểm soát kênh: Kênh | Loại phòng | Ngày ở | Giá/điều kiện | Tồn trung tâm | Tồn hiển thị | Thời điểm đồng bộ | Mã đặt đối chiếu | Phí/ưu đãi theo hợp đồng | Tiền dự kiến/thực nhận | Sai lệch | Người xử lý | Ngày đóng việc. Ghi phiên bản nội dung và lịch kiểm tra.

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

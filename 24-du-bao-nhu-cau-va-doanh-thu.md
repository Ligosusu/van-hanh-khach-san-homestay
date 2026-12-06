# 24 — Dự báo nhu cầu và doanh thu theo ngày lưu trú

## Mục đích và phạm vi
Chuyển dữ liệu đặt phòng thành dự báo có thể hành động, thay vì chỉ ngoại suy doanh thu tháng trước. Trọng tâm là dự báo theo ngày lưu trú, phân khúc, kênh, hạng phòng và trạng thái đặt; từ đó điều chỉnh giá, lịch nhân lực, vật tư và kế hoạch dòng tiền mà vẫn giữ các giới hạn chất lượng, an toàn.

Chương trả lời câu hỏi vận hành: **Trong từng ngày sắp tới, có bao nhiêu đêm phòng thực sự có khả năng bán, doanh thu nào có thể ghi nhận và quyết định nào cần được cập nhật khi dữ kiện đổi?**. Mọi con số trong tình huống và bảng là giả định minh họa để thực hành, không phải dữ liệu thị trường, mức chuẩn bắt buộc hay cam kết kết quả. Cơ sở cần thay bằng dữ liệu đã kiểm tra, điều kiện thực tế và vai trò được phân công.

## Khung tư duy và thuật ngữ

| Khái niệm | Cách hiểu và cách dùng |
|---|---|
| **Ngày lưu trú và ngày tạo đặt** | Phân tích theo ngày khách ở để nhìn tải vận hành; ngày tạo đặt cho biết nhịp bán và thời gian đặt trước. Trộn hai trục khiến một tuần có vẻ tốt dù doanh thu tập trung vào ngày khác. |
| **Tồn phòng bán được** | Là số đêm phòng cơ sở chủ động cho bán sau khi trừ khóa phòng hợp lệ theo quy ước. Ghi rõ phòng sửa chữa, phòng chủ nhà giữ và phòng đang kiểm tra; không đổi mẫu số âm thầm để làm đẹp công suất. |
| **Nhu cầu đã biết và nhu cầu còn lại** | Đặt xác nhận là phần đã biết nhưng có thể hủy/no-show. Nhu cầu tương lai còn lại phải được ước lượng từ lịch sử và tín hiệu hiện tại; không coi mọi ngày chưa bán là nhu cầu bằng không. |
| **Dự báo điểm và khoảng** | Một con số trung tâm tiện lập kế hoạch, nhưng khoảng thấp-cơ sở-cao thể hiện bất định. Khoảng rộng hơn ở ngày xa, sự kiện mới hoặc lịch sử ít; dùng ngưỡng quyết định thay vì giả vờ chính xác tuyệt đối. |
| **Doanh thu gộp, ròng và thu tiền** | Doanh thu phòng theo định nghĩa nội bộ khác tiền đặt cọc nhận hôm nay và số tiền nền tảng chuyển về. Theo dõi riêng giá bán, giảm giá, hoàn/hủy và khoản khấu trừ; đối chiếu sổ kế toán theo quy trình của cơ sở. |
| **Sai số và thiên lệch** | Sai số tuyệt đối cho biết lệch bao nhiêu; thiên lệch cho biết dự báo thường lạc quan hay bi quan. So sánh dự báo đã lưu tại thời điểm chốt với kết quả thực tế cùng ngày lưu trú, không sửa lại lịch sử dự báo. |

Dùng các khái niệm trên như một chuỗi quyết định: xác định dữ kiện, hiểu giới hạn, chọn người có thẩm quyền, hành động, rồi xác nhận kết quả. Tách sự kiện quan sát được khỏi giả thuyết và quyết định; ghi nguồn cùng thời điểm. Khi thiếu dữ liệu, báo rõ độ không chắc chắn thay vì làm tròn đến một câu trả lời có vẻ chắc chắn.

## Tình huống thực tế giả định và bảng làm việc
Ví dụ minh họa giả định tại Hội An, Quảng Nam (địa điểm và số liệu chỉ để thực hành, không phải dữ liệu thị trường): homestay có 12 phòng, dự báo cho một tuần thường giả định đầu tháng 8. Cơ sở để bán 12 phòng mỗi đêm, chưa có phòng bảo trì; dữ liệu ba năm không đủ đồng nhất nên nhóm chỉ dùng 8 tuần gần nhất làm nền. Tại ngày chốt T-14, thứ Sáu có 7 phòng xác nhận, thứ Bảy có 9, Chủ nhật có 4. Tỷ lệ hủy lịch sử giả định theo ngày trong tuần lần lượt là 8%, 10%, 9%; booking pace và sự kiện địa phương đã xác minh bổ sung điều chỉnh dự báo, không được tính như dữ kiện chắc chắn. Giá phòng bình quân dự kiến khác nhau theo ngày; số bên dưới là giả định minh họa, chưa bao gồm thuế, phí hay doanh thu phụ trợ.

| Ngày ở | Phòng khả dụng | Đêm đã đặt | Đêm dự báo | Giá bình quân giả định | Doanh thu dự báo | Ghi chú |
| --- | --- | --- | --- | --- | --- | --- |
| Thứ Sáu | 12 | 7 | 6.4 | 1,050,000 | 6,720,000 | Giả định hủy 8%; kiểm tra pace |
| Thứ Bảy | 12 | 9 | 8.1 | 1,250,000 | 10,125,000 | Giả định hủy 10%; nhu cầu cuối tuần |
| Chủ Nhật | 12 | 4 | 3.6 | 900,000 | 3,240,000 | Giả định hủy 9%; không giảm giá tự động |
| Cả 3 đêm | 36 | 20 | 18.1 | — | 20,085,000 | Ước tính đêm phòng đã điều chỉnh |

Bảng dùng để hướng dẫn cách ghi và kiểm tra, không thay sổ kế toán hoặc hồ sơ chính thức. Người lập cần ghi kỳ, phạm vi, định nghĩa, nguồn dữ liệu, giả định và giới hạn; nếu thông tin thay đổi giữa thời điểm lập với lúc thực hiện, cập nhật phiên bản và báo người nhận hành động. Không dùng bảng tổng hợp để chia sẻ dữ liệu cá nhân hoặc thông tin nhạy cảm vượt nhu cầu công việc.

## Quy trình thực hiện từng bước

### Bước 1. Chốt dữ liệu đầu vào

Chọn thời điểm chốt dự báo, ví dụ 10 giờ sáng thứ Hai, và giữ ảnh chụp dữ liệu chỉ đọc. Lấy lịch đặt từ nguồn đã thống nhất, kiểm tra trùng mã, ngày ở, số phòng, hạng phòng, số khách, giá, trạng thái và kênh. Tách phòng xác nhận, yêu cầu chưa xác nhận, hủy, no-show và phòng khóa. Ghi rõ dữ liệu thiếu, ngày lệch múi giờ hoặc đồng bộ trễ; không tự suy diễn để làm đủ bảng.

### Bước 2. Lập nền theo ngày ở

Tạo dòng cho từng ngày lưu trú trong khoảng dự báo, kèm số phòng khả dụng. So sánh cùng thứ trong tuần và mùa tương đương nếu có; đánh dấu sự kiện, thời tiết hoặc nhóm khách chỉ khi có nguồn kiểm chứng. Với lịch sử mỏng, dùng trung bình có trọng số hoặc quy tắc thận trọng đã duyệt, ghi công thức và số mẫu. Không dùng tổng tháng chia đều nếu cuối tuần và ngày thường khác nhau.

### Bước 3. Điều chỉnh hủy và đặt mới

Ước lượng tỷ lệ hủy/no-show từ nhóm tương đồng, thời gian đặt trước và kênh; tránh gộp chính sách khác nhau thành một tỷ lệ. Dự báo phần đặt mới bằng booking pace: số đêm phòng tích lũy ở T-28, T-14, T-7, T-3 so với các kỳ tương đương. Nếu mẫu nhỏ, ghi khoảng rộng và không giả định lịch sử lặp lại. Chỉ cập nhật khi có bằng chứng mới.

### Bước 4. Tạo kịch bản doanh thu

Tính kịch bản thấp, cơ sở và cao bằng số phòng dự báo nhân giá bình quân giả định, trừ giảm giá/hoàn dự kiến theo quy ước. Lập bảng riêng cho doanh thu đặt, doanh thu theo ngày ở và tiền dự kiến chuyển về; không cộng tiền đặt cọc hai lần. Thử cú sốc có thể xảy ra như hủy nhóm, đóng phòng hoặc giá bán giảm, nhưng không đưa khoản thu chưa chắc vào cam kết chi.

### Bước 5. Chuyển thành quyết định vận hành

Đối chiếu dự báo với ngưỡng kích hoạt nội bộ: cần thêm ca dọn, chuẩn bị đồ vải, kiểm tra thiết bị, đặt vật tư hay mở/đóng một số phòng. Mỗi hành động cần chủ sở hữu, hạn và điều kiện dừng. Giá không được thay đổi chỉ vì một chỉ số đơn lẻ; xem xét chi phí kênh, giá vốn biến đổi, điều kiện bán và năng lực phục vụ. Báo quản lý nếu thiếu dữ kiện hoặc rủi ro vượt thẩm quyền.

### Bước 6. Cập nhật, đối chiếu và học

Cập nhật theo nhịp đã định, chẳng hạn mỗi ngày khi còn dưới bảy ngày đến nhận phòng và mỗi tuần cho tầm xa. Lưu phiên bản cũ, lý do thay đổi, người sửa và tác động. Sau ngày ở, so dự báo đã chốt với kết quả; phân loại sai số do hủy, giá, đóng phòng, sự kiện hoặc lỗi dữ liệu. Chỉ thay quy tắc sau khi xem nhiều kỳ; ghi quyết định và ngày đánh giá lại.

## Chỉ số theo dõi và cách diễn giải

Chọn một tập nhỏ chỉ số đủ trả lời câu hỏi vận hành, ghi công thức, mẫu số, kỳ, nguồn, người sở hữu và thời điểm cập nhật. Với mỗi chỉ số kết quả, chọn ít nhất một chỉ số cân bằng để phát hiện đánh đổi không mong muốn. Xem xu hướng qua nhiều kỳ tương đồng, ghi số lượng quan sát; nếu ít dữ liệu, mô tả như tín hiệu cần theo dõi chứ không khẳng định quan hệ nhân quả. Tách lỗi dữ liệu khỏi kết quả thực tế, và không thay đổi định nghĩa giữa các kỳ để làm đẹp so sánh.

| Chỉ số | Công thức và ví dụ giả định | Cách dùng / giới hạn |
|---|---|---|
| Sai số tuyệt đối (MAE) | Trung bình của `|dự báo − thực tế|`; ví dụ 3 ngày lệch 0.6, 0.9 và 0.4 đêm phòng thì MAE = (0.6+0.9+0.4)/3 ≈ 0.63 đêm | Cho biết độ lệch điển hình; chỉ so các dự báo chốt cùng mốc và cùng định nghĩa. |
| Thiên lệch (bias) | Trung bình `dự báo − thực tế`; dương là thường dự báo cao. Với cùng ví dụ, nếu dấu lệch là +0.6, −0.9, +0.4 thì bias ≈ +0.03 đêm | Tín hiệu hướng lệch; một tuần ít ngày chưa đủ kết luận. |
| Công suất dự báo | `Đêm phòng dự báo / đêm phòng khả dụng × 100%`; 8.7/10 = 87% | Kiểm tra nguồn phòng khả dụng và trạng thái khóa trước khi bố trí. |
| Doanh thu phòng dự báo | `Đêm phòng dự báo × giá bình quân theo ngày`; ví dụ 8.7 × 1,200,000 = 10,440,000 đồng | Không đồng nhất với tiền mặt/tiền OTA chuyển về; tách phí, thuế, hoàn và ngày ở. |
| Độ lệch pace | `Đêm đã đặt tại mốc T / cùng mốc ở kỳ đối chiếu`; ghi số mẫu và ngày so sánh | Dùng như tín hiệu cập nhật, không tự động tăng/giảm giá. |

Không nên dùng một KPI làm căn cứ duy nhất cho thưởng/phạt hay quyết định nhạy cảm. Chỉ số có thể bị làm sai lệch nếu gắn thưởng không phù hợp; rà các hành vi như đóng việc trước khi xác nhận, bỏ qua phòng khó, trì hoãn báo lỗi hoặc loại dữ liệu bất lợi. Quản lý nên xem mẫu hồ sơ, lắng nghe nhân viên và kiểm tra chất lượng đầu ra.

## Bài tập thực hành

Bài tập: cơ sở giả định có 10 phòng bán được mỗi đêm, ngày thứ Bảy còn 8 đặt xác nhận tại T-7. Lịch sử tương đồng cho thấy hủy 10%; ước lượng đặt mới từ T-7 đến ngày ở là 1.5 phòng; giá bình quân dự kiến 1,200,000 đồng. Hãy tính dự báo đêm phòng, công suất và doanh thu phòng dự báo; nêu ít nhất ba giới hạn cần ghi trước khi dùng con số để bố trí ca.

### Lời giải chi tiết gợi ý

Lời giải minh họa: đêm phòng hiện hữu sau điều chỉnh hủy = 8 × (1 − 0.10) = 7.2. Cộng 1.5 đêm phòng dự kiến đặt mới, dự báo cơ sở là 8.7; công suất cơ sở = 8.7 / 10 × 100 = 87%. Doanh thu dự báo đơn giản = 8.7 × 1,200,000 = 10,440,000 đồng. Đây không phải doanh thu chắc chắn hay số tiền sẽ nhận. Cần ghi rõ số đặt mới là ước lượng; tỷ lệ hủy có mẫu nhỏ và giả định cùng nhóm; giá đã gồm hay chưa gồm thuế/phí, ưu đãi, phí nền tảng và hoàn tiền; phòng khả dụng có thể thay đổi; dự báo không áp dụng cho từng ngày nếu cơ cấu giá khác. Lập kịch bản thấp (không có đặt mới và hủy cao hơn), cơ sở, cao (pace tốt nhưng không vượt năng lực); giữ người trực đủ để đảm bảo an toàn và chất lượng tối thiểu, không xếp ca chỉ theo điểm dự báo.

## Lỗi thường gặp và cách khắc phục

| Lỗi | Hệ quả | Cách khắc phục |
|---|---|---|
| **Cộng mọi booking thành doanh thu chắc chắn** | Hủy/no-show hoặc tiền chưa chuyển làm dự báo và kế hoạch tiền mặt sai. | Đặt phòng có thể hủy, thay ngày hoặc chưa thanh toán. Tách trạng thái và dùng tỷ lệ lịch sử phù hợp; ghi riêng khoản tiền đã thu và doanh thu theo ngày ở. |
| **Dùng một tỷ lệ cho mọi ngày và kênh** | Khác biệt chính sách và nhịp đặt bị che khuất, khiến dự báo lệch có hệ thống. | Mùa vụ, điều kiện hủy và thời gian đặt trước khác nhau. Phân nhóm khi có đủ mẫu; nếu không, dùng giả định thận trọng và mở rộng khoảng bất định. |
| **Sửa số cũ để khớp kết quả** | Không còn đo được sai số thật; nhóm mất khả năng cải thiện quy tắc. | Việc này phá khả năng học sai số. Lưu bản chốt, bản cập nhật, mốc thời gian và lý do điều chỉnh; phân biệt lỗi nhập dữ liệu với sai số dự báo. |
| **Giảm giá dựa trên công suất hiện tại** | Có thể bán rẻ ngày nhu cầu mạnh hoặc nhận tải vượt khả năng phục vụ. | Giá thấp có thể làm doanh thu ròng xấu hơn hoặc tạo tải quá khả năng. Tính kênh, chi phí biến đổi, điều kiện bán và ngưỡng dừng trước khi thử. |
| **Quên nguồn cung thực tế** | Dự báo vượt số phòng thực sự có thể giao, gây nhận đặt không thể phục vụ. | Phòng đang bảo trì, thiếu nhân lực hoặc giới hạn tiện ích có thể khiến số phòng bán được khác số phòng vật lý. Đồng bộ trạng thái phòng với quản lý vận hành trước khi ra quyết định. |
| **Dự báo chỉ có một con số** | Người xếp ca và vật tư không nhìn thấy mức bất định, dễ phản ứng quá mức hoặc thiếu chuẩn bị. | Một điểm duy nhất che lấp rủi ro. Thêm kịch bản và ngưỡng hành động; chỉ tăng mức chắc chắn khi dữ liệu hỗ trợ. |

Khi phát hiện lỗi lặp, xử lý việc đang ảnh hưởng khách trước, rồi tìm nguyên nhân trong quy trình, dụng cụ, giao tiếp, tải và quyền hạn. Ghi lại việc khắc phục tạm thời, giải pháp lâu dài, người phụ trách và ngày kiểm tra lại. Nếu biện pháp không hiệu quả hoặc tạo rủi ro mới, dừng và đưa về trạng thái an toàn đã biết; không che lỗi bằng cách xóa lịch sử hoặc thay định nghĩa.

## Checklist dùng ngay

- [ ] Đã ghi ngày giờ chốt dự báo, phạm vi ngày ở và người lập.
- [ ] Định nghĩa phòng khả dụng nhất quán với báo cáo công suất.
- [ ] Đã tách đặt xác nhận, chờ xử lý, hủy, no-show và phòng khóa.
- [ ] Nguồn đặt phòng được kiểm tra trùng lặp và đồng bộ trễ.
- [ ] Giả định hủy/đặt mới có nhóm dữ liệu tham chiếu và số mẫu.
- [ ] Có kịch bản thấp, cơ sở, cao và ghi rõ bất định.
- [ ] Giá dự báo tách doanh thu gộp, giảm giá, phí kênh và tiền thu.
- [ ] Các sự kiện/biến động địa phương có nguồn và thời điểm xác minh.
- [ ] Hành động nhân lực, vật tư, bảo trì có người nhận và hạn.
- [ ] Không dùng dự báo để hạ chuẩn vệ sinh, an toàn hoặc phản hồi khách.
- [ ] Phiên bản dự báo cũ được lưu và có lý do thay đổi.
- [ ] Sau kỳ ở có đối chiếu sai số, nguyên nhân và bài học được giao.

## Biểu mẫu áp dụng tại cơ sở

Mẫu lưu: Mốc chốt | Ngày lưu trú | Phòng khả dụng | Phòng xác nhận | Hủy/no-show giả định | Đặt mới giả định | Kịch bản thấp/cơ sở/cao | Giá bình quân | Doanh thu gộp/ròng | Nguồn dữ liệu | Độ tin cậy | Hành động | Người phụ trách | Hạn | Kết quả thực tế | Lý do sai lệch. Không đưa tên hoặc thông tin nhận diện khách vào bảng dự báo dùng chung; liên kết mã đặt phòng chỉ khi cần và phân quyền phù hợp.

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

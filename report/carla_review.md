# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đường thẳng nhiều làn, nhà gạch bên trái; trời xám tối, đèn đường chiếu đều, có quầng sương nhẹ. Mặt đường chỉ hơi ẩm, không vũng nước, không thấy hạt mưa, nên mưa 42 gần như không thể hiện. Xe buýt nằm vuông góc giữa đường, gần hơn yêu cầu: box cao 242 px tương ứng khoảng 5 m, không phải 10–12 m. Người đi bộ (đồng phục kaki) băng ngang trước nửa phải xe, thấy rõ toàn thân. Không thấy xe con nào. Đúng ý tưởng S-01 (người trước xe buýt) nhưng thiếu mưa và mật độ.
- Nhận xét nhãn: Box xe buýt sát thân, kéo dài khoảng 30 px sang phải để bao gương chiếu hậu (nhất quán ở cả lô, chấp nhận được). Mask người sát, vis 1.0. 11 car và 3 person có bbox `null` (khuất hoàn toàn sau xe buýt) nên bỏ khỏi tập train. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Đặt xe buýt cách 10–12 m đúng kịch bản. Tăng `precipitation_deposits` lên khoảng 60 và `wetness` lên khoảng 80 để mặt đường có vũng và phản chiếu. Đặt ít nhất 1–2 xe con trong tầm nhìn, không nằm sau xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Tường đá ốp lục giác bên phải, đèn đường phía sau. **Lỗi spawn:** một cây thông mọc xuyên qua thân xe buýt (gốc cây nằm dưới gầm, tán cây trùm lên cửa sổ), và nửa trái xe đè lên dải phân cách. Mặt đường ướt, có phản chiếu đèn đường, nên mưa thể hiện tốt hơn ảnh 01. Người mặc đồ kaki đứng trước bánh trước. Xe buýt cách khoảng 4,6 m. 29 xe và 10 người trong nhãn đều khuất sau xe buýt nên ảnh vẫn vắng.
- Nhận xét nhãn: Mask xe buýt đã trừ phần tán lá che (vis 0.94), đúng về hình học. Box người sát. Tuy vậy, vì xe xuyên qua cây nên ảnh không thực tế; nên loại khỏi tập train hoặc gắn cờ lỗi spawn.
- Cần cải thiện kịch bản: Kiểm tra va chạm khi spawn xe buýt (box của xe không được giao với mesh tĩnh như cây, cột, tường). Chỉ spawn trên lane có `lane_type == Driving`, không đè vỉa hè hay dải phân cách.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng, có đèn tín hiệu và cột đèn, nhà trắng phía xa. Mặt đường gần như khô, chỉ hơi bóng; không thấy mưa. Xe buýt vuông góc giữa ngã tư (khoảng 5 m), người mặc đồ kaki đi trước nửa trái thân xe, đúng bố cục S-01. Không có xe nào thấy được (5 car đều khuất), ngã tư trống trơn, không giống đường phố đêm mưa.
- Nhận xét nhãn: Box và mask của xe buýt và người đều sát. Hai đối tượng thấy được đều có nhãn; không thiếu nhãn.
- Cần cải thiện kịch bản: Ngã tư là bối cảnh tốt, nên giữ. Thêm xe đang chờ đèn ở làn đối diện (lộ ra trong khung hình), tăng `wetness` để có phản chiếu đèn tín hiệu.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Thân cây lớn trên vỉa hè trái che đuôi xe buýt; xe sedan đỏ đỗ phía xa bên phải, sau là tường đá và tòa nhà. Người đi bộ lần này là nữ mặc đồ nâu (khác asset kaki thường gặp), nhưng đứng trên mép vỉa hè cạnh bánh sau chứ **không băng qua lòng đường**, nên lệch kịch bản. Đuôi xe buýt chồm lên vỉa hè. Đường ướt, có vệt sáng đèn xe đỏ. Bối cảnh gần như trùng ảnh 14 (cùng tường đá, xe đỏ cùng chỗ).
- Nhận xét nhãn: Xe buýt có vis 0.93: mask trừ đúng phần bị thân cây che. Car #16 box sát, vis 1.0, giữ. Nhãn chữ của người bị đè lên box xe buýt trong overlay (chỉ ảnh hưởng hiển thị). Không thiếu nhãn.
- Cần cải thiện kịch bản: Ràng buộc người chính phải ở trên lòng đường, cách mép xe buýt 1–2 m. Lọc các frame trùng vị trí (ảnh này và ảnh 14) bằng cách kiểm tra vị trí spawn hoặc hash ảnh.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Phố có quảng trường lát gạch đỏ và chậu hoa bên phải, chung cư phía xa. Xe buýt rất gần: chiếm 74% bề ngang, khoảng 4 m. Đầu xe đè lên quảng trường. Người mặc đồ kaki đứng trước giữa thân xe. Mặt đường ẩm nhẹ. Sau đầu xe buýt (x khoảng 700–730) có một đạo cụ tĩnh màu đỏ ló ra, không phải xe.
- Nhận xét nhãn: Car #4: box 77×5 px, vis 0.012 (chỉ 55 px lộ ra qua gầm xe buýt), nên **lọc**. Box xe buýt và người sát. Vật màu đỏ sau đầu xe là đạo cụ tĩnh, không thuộc lớp nào nên không cần gán nhãn; không thiếu nhãn.
- Cần cải thiện kịch bản: Lùi xe buýt ra 10–12 m. Thêm luật lọc tự động: bỏ box có vis < 0.25 hoặc cạnh ngắn < 20 px.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khu dân cư, nhà trắng mái đỏ bên phải, tường bê tông bên trái, ngã ba. Mặt đường ẩm, có vũng nhỏ bên trái phản chiếu đèn. Xe buýt vuông góc, đầu xe chồm lên vỉa hè trước nhà. Người mặc đồ kaki đi trước bánh trước, bóng đổ khá rõ, như có nguồn sáng mạnh, không hợp chập tối có mây 66. Không thấy xe khác (8 car khuất).
- Nhận xét nhãn: Box sát. Mask xe buýt gồm cả vùng cửa kính (thấy nội thất), nhất quán với các ảnh khác. Không thiếu nhãn.
- Cần cải thiện kịch bản: Người đi bộ luôn cùng một dáng đi ngang, nhìn nghiêng. Nên ngẫu nhiên hóa hướng đi, tốc độ (đi chậm, chạy, dừng lại) và góc so với camera.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Tòa nhà gạch đỏ bên phải, cây và đèn tín hiệu bên trái. Tesla xanh đen chạy ở làn trái sau dải phân cách, là xe khác hiếm hoi thấy rõ trong lô. Có vệt phản chiếu đèn đỏ trên mặt đường ướt, nên mưa thể hiện tốt. Người mặc đồ kaki đi trước giữa xe buýt.
- Nhận xét nhãn: Car #12 box sát, vis 0.94, giữ. Car #7 box 82×18 px, vis 0.18, chỉ là viền bánh xe dưới gầm xe buýt, nên **lọc** (cao < 20 px). Không thiếu nhãn.
- Cần cải thiện kịch bản: Về mật độ, đây là ảnh gần S-01 nhất, nên giữ. Kịch bản yêu cầu một xe con phía trước nhưng xe này (instance 2) luôn nằm sau xe buýt; nên đặt nó giữa xe ego và xe buýt, cách 5–8 m.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh là **hầm hoặc bãi đỗ ngầm** (cột bê tông, tường gạch men, đèn trần): ở trong nhà thì không có mưa, nhưng sàn vẫn có vũng nước loang, mâu thuẫn với "đêm mưa" của S-01. Đèn trần làm ảnh sáng như ban ngày. Đuôi xe buýt cắm vào cột bê tông (lỗi va chạm). Người là nữ buộc tóc (khác asset kaki), đứng trước bánh sau cạnh cột.
- Nhận xét nhãn: Car #2 box 38×9 px, vis 0.03, nên **lọc**. Box và mask của xe buýt, người sát. Vì xe buýt xuyên cột, nên loại cả ảnh này.
- Cần cải thiện kịch bản: Loại các spawn point trong hầm hoặc dưới mái che (Town03 có hầm) khỏi kịch bản mưa, hoặc tách thành kịch bản riêng "hầm, ánh sáng nhân tạo".

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Dãy nhà trắng có máy lạnh treo tường bên phải, bãi trống bên trái. Đầu xe buýt sát tường nhà, bánh trước lên vỉa hè. Đường ẩm, có vệt sáng nhẹ. Người mặc đồ kaki đi trước đầu xe. Không có xe khác thấy được.
- Nhận xét nhãn: Box sát, không thiếu nhãn. Cả 4 person còn lại trong nhãn đều có vis 0 (khuất hoàn toàn).
- Cần cải thiện kịch bản: Kịch bản có "người khuất sau xe buýt" nhưng toàn lô không có người nào khuất *một phần*. Nên đặt người thứ hai ló ra ở mép đầu hoặc đuôi xe buýt (vis khoảng 0.2–0.6).

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khúc cua ở khu ngoại ô: bãi cỏ, nhà gỗ, cây tối màu. Xe buýt chắn ngang khúc cua, bánh trước nằm trên lề cỏ. Người mặc áo khoác nâu đi trước bánh sau, chân chồng lên bánh xe. Đường ẩm nhẹ, không thấy mưa. Xe buýt nằm vuông góc ở khu ngoại ô vắng là bố cục kém thật.
- Nhận xét nhãn: Box người sát dù chồng lên bánh xe; box xe buýt sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Không đặt xe buýt vuông góc 90° ở mọi nơi. Thêm góc lệch ngẫu nhiên khoảng ±45° so với trục đường, hoặc cho xe buýt đang rẽ hay tấp vào trạm.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng rộng, cây lá vàng, tường gạch thấp và cột đèn bên phải; phía xa có sương mờ (sương 12 thể hiện được). Mặt đường bóng nhẹ, không thấy mưa. Người mặc đồ kaki đi trước nửa phải xe. File nhãn chỉ có 3 đối tượng (1 xe khuất), mật độ rất xa yêu cầu 40 xe và 20 người.
- Nhận xét nhãn: Box sát, không thiếu nhãn.
- Cần cải thiện kịch bản: Kiểm tra Traffic Manager và việc spawn người đi bộ. Chỉ lưu frame khi có ít nhất 2 xe và 2 người (ngoài người chính) với vis > 0.3 trong khung hình.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố trung tâm, cao ốc nhiều ban công, cửa cuốn garage bên phải. Xe buýt rất gần: chiếm 71% bề ngang, khoảng 4 m. Người mặc đồ kaki đứng trước và chồng lên bánh sau. Mặt đường ẩm, có quầng sáng đèn. Nhãn có 21 xe và 13 người nhưng tất cả bị xe buýt che, nên ảnh trông vắng.
- Nhận xét nhãn: Box xe buýt và người sát. Có 34 object với bbox `null`, cần bỏ khi xuất nhãn train.
- Cần cải thiện kịch bản: Lùi xe buýt ra xa và cho người đi bộ phụ đứng trên vỉa hè hai bên (không bị xe buýt che), để mật độ thể hiện được trên ảnh.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường khu dân cư, tường đá có đèn hắt bên phải; đầu xe buýt gần chạm tường. Mặt đường ướt, phản chiếu tốt. Người mặc áo vàng (khác asset kaki) đi trước đầu xe. Một xe tối màu ló ra sau đuôi xe buýt (car #17).
- Nhận xét nhãn: Car #17 box 23×29 px, vis 0.27, sát ngưỡng: giữ và bật `occluded`, hoặc lọc nếu chọn ngưỡng 0.3. Car #2 box 80×6 px, vis 0.03, nên **lọc**. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tường đá có đèn hắt lặp lại ở các ảnh 02, 13, 15, 30, tức cùng một khu vực của Town03. Nên spawn trải đều ít nhất 10 khu vực khác nhau.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Gần như cùng vị trí với ảnh 04: tường đá ốp, nhà trên cao, xe thể thao đỏ đỗ bên phải. Người (áo nâu, quần nâu sẫm) đi trước nửa trái xe buýt. Cột đèn bên trái. Đường ướt nhẹ, có vệt đèn xe đỏ.
- Nhận xét nhãn: Car #14 bị cắt ở mép phải ảnh (x + w = 960) nhưng box sát, vis 0.97, giữ và gắn cờ `truncated`. Box xe buýt và người sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Gộp hoặc loại bớt một trong hai ảnh 04 và 14. Đổi seed và vị trí spawn giữa các lần chụp để tránh trùng cảnh.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đầu xe buýt sát tường đá cao bên phải, đuôi xe đè lên dải phân cách bên trái. Mặt đường có nhiều vệt phản chiếu, ướt tốt. Người mặc đồ kaki đứng sát bánh trước, gần như chạm xe. 30 xe trong nhãn đều khuất.
- Nhận xét nhãn: Box người sát dù chồng lên bánh xe; xe buýt có vis 0.98. Không thiếu nhãn.
- Cần cải thiện kịch bản: Người đứng sát thân xe buýt ở nhiều ảnh (12, 15, 28), nên giữ một khoảng cách tối thiểu (khoảng 0,5–1 m) để ca "người băng qua trước xe" rõ ràng, hoặc dùng làm ca riêng.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Phố có công viên nhỏ (ghế đá, thùng rác, bụi cây) bên phải, nhà đá bên trái. Ngoài người mặc đồ kaki trước bánh trước còn có một người nữ mặc áo ba lỗ xanh đứng trên vỉa hè: đồ mùa hè, không ô, không ướt, không hợp đêm mưa. Đường ướt, có phản chiếu đèn.
- Nhận xét nhãn: Person #7 box sát, vis 1.0, giữ. Box xe buýt và người chính sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Lọc các blueprint người đi bộ mặc đồ hè khi chạy kịch bản mưa. Ưu tiên áo khoác, áo mưa; nếu CARLA không có asset ô thì ghi nhận là giới hạn.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng nhiều làn, hàng rào gạch và mái nhà xám bên phải, cầu thép phía xa bên trái. Xe buýt rất gần (khoảng 4 m, 68% bề ngang). Người mặc đồ kaki đứng sát đuôi xe, trước bánh sau. Đường ướt, có vệt phản chiếu bên trái. File nhãn chỉ có 3 đối tượng.
- Nhận xét nhãn: Box sát, không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mật độ thật sự trong khung hình (xem ảnh 11). Lùi xe buýt ra 10–12 m.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường có mũi tên rẽ, hàng rào gỗ và bụi hoa bên phải, vỉa hè lát gạch bên trái. Xe buýt chiếm 76% bề ngang (khoảng 4 m), gần nhất lô. Người mặc đồ kaki ở chính giữa, rõ nét. Có phản chiếu đèn đường trên mặt đường ướt. 14 xe và 12 người trong nhãn đều khuất.
- Nhận xét nhãn: Box xe buýt và người sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Xe buýt che gần hết khung hình nên mô hình chỉ học được "một khối trắng". Cần đa dạng khoảng cách (8–15 m) và góc nhìn (chéo, đầu xe, đuôi xe).

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn đỏ, nhà gạch đỏ hai bên. Xe buýt dừng ngay trên vạch dừng giữa ngã tư. Người mặc đồ kaki đứng yên trước giữa xe. Mặt đường có vũng và phản chiếu đèn, nên mưa thể hiện khá tốt. Đèn đang đỏ nhưng không có xe nào chờ.
- Nhận xét nhãn: Box người hẹp (27 px) nhưng vẫn ôm sát vì người đứng nghiêng; box xe buýt sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ở ngã tư có đèn đỏ, thêm 2–3 xe chờ ở các hướng và người đi trên vạch qua đường.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm cầu cạn bê tông, nhà phố bên phải; đầu xe buýt chạm trụ cầu. Mặt đường dưới gầm cầu vẫn ướt bóng và phản chiếu, vô lý vì có mái che. Người mặc đồ kaki đi trước bánh trước.
- Nhận xét nhãn: Box sát; trụ cầu nằm sau xe buýt nên không che. Không thiếu nhãn.
- Cần cải thiện kịch bản: Loại spawn dưới gầm cầu, hoặc kiểm tra bằng raycast lên trên để biết có mái che không. Nếu giữ thì giảm `wetness` cho vùng có mái.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư rộng, cầu cạn phía xa, cột đèn tín hiệu bên phải. Một Tesla tối màu bật đèn pha ló ra sau đuôi xe buýt, tạo quầng sáng trên mặt đường ướt có vũng, nên mưa thể hiện tốt. Người mặc đồ kaki đi trước bánh sau. Đây là cấu hình nguy hiểm đúng tinh thần S-01: xe lao ra từ sau xe buýt.
- Nhận xét nhãn: Car #4 vis 0.58, box sát: giữ và bật `occluded`. Car #2 box 6×2 px, vis 0.001, là nhiễu, nên **lọc**. Không thiếu nhãn.
- Cần cải thiện kịch bản: Nên sinh nhiều frame theo cấu hình này: xe hoặc người lộ một phần sau đầu hay đuôi xe buýt, có đèn pha gây chói.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: **Trong hầm** (tường gạch men, đèn huỳnh quang trên trần). Vách bê tông bên trái che và cắm vào đuôi xe buýt (lỗi va chạm). Trong hầm không có mưa, phần trái ảnh tối. Người mặc đồ kaki đi trước bánh trước.
- Nhận xét nhãn: Xe buýt có vis 0.86: mask trừ đúng phần bị vách che. Box người sát. Nên loại ảnh vì xe xuyên vách.
- Cần cải thiện kịch bản: Như ảnh 08: loại spawn trong hầm khỏi kịch bản đêm mưa và thêm kiểm tra va chạm khi đặt xe buýt.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Quảng trường có ghế đá, bụi cây và khung thép phía trên; cửa kính tòa nhà bên phải. Đầu xe buýt chồm lên vỉa hè sát cửa kính. Mặt đường bóng như gương, ướt tốt. Người mặc đồ kaki đi trước giữa xe. File nhãn chỉ có 3 đối tượng.
- Nhận xét nhãn: Box sát. Mask xe buýt gồm cả vùng kính, thấy nội thất. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ vì mức ướt mặt đường tốt. Kéo xe buýt về lòng đường và tăng mật độ.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi đỗ xe ngầm nhiều cột. **Một cột bê tông xuyên qua giữa thân xe buýt**, lỗi va chạm rõ nhất lô. Người đứng trong bóng tối trước cột, gần như không nhìn thấy bằng mắt. Ở trong nhà nên không có mưa.
- Nhận xét nhãn: Xe buýt có vis 0.66 do cột che, mask đúng về hình học. Người có vis 1.0 vì visibility chỉ tính che khuất hình học, không tính độ sáng; box đúng nhưng nên gắn cờ `low_light`. Nên loại ảnh vì xe xuyên cột.
- Cần cải thiện kịch bản: Kiểm tra va chạm khi spawn. Ca "người mặc tối trong bóng tối" rất đáng giá, nên tái tạo ngoài trời (đoạn đường thiếu đèn) thay vì trong hầm.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh tối và giống "đêm mưa" nhất lô: trời đen, mặt đường sẫm và ướt, có vạch qua đường. Xe đỏ bật đèn pha ló ra sau đầu xe buýt. Người mặc đồ tối, chỉ còn là bóng đen trước bánh trước, là một ca khó có giá trị. Xe buýt dừng ngay sau vạch qua đường, hợp lý.
- Nhận xét nhãn: Car #6 box 57×36 px, vis 0.46: giữ và bật `occluded`. Car #2 box 3×3 px, vis 0.002, nên **lọc**. Box người sát dù tối. Không thiếu nhãn.
- Cần cải thiện kịch bản: Dùng mức sáng của ảnh này làm chuẩn cho cả lô: hạ mặt trời xuống khoảng −15° hoặc giảm cường độ đèn đường, vì phần lớn ảnh khác sáng hơn nhiều.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới đường ray trên cao (khung thép vàng), nhà phố bên phải; đầu xe buýt chồm lên vỉa hè. Mặt đường ướt bóng. Người mặc đồ kaki đi trước giữa xe. Phía xa dưới gầm ray có một xe rất nhỏ.
- Nhận xét nhãn: Car #4 box 9×4 px (vis 1.0 nhưng ở rất xa), dưới ngưỡng 20×20, nên **lọc**. Box xe buýt và người sát.
- Cần cải thiện kịch bản: Đây là ảnh thứ ba có mái che phía trên (cùng 20 và 23). Nên ưu tiên đường không có mái che cho kịch bản mưa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tối nhất lô: bức tường đen chiếm 1/3 trái ảnh, đuôi xe buýt cắm vào tường (lỗi va chạm). Người đứng sát bánh sau cạnh tường, chỉ là bóng đen. Mặt đường ướt, phản chiếu đèn. Đầu xe sát tường đá có đèn hắt.
- Nhận xét nhãn: Xe buýt có vis 0.80: mask cắt đúng phần bị tường che. Box và mask người sát dù gần như không thấy bằng mắt; nên gắn `low_light`.
- Cần cải thiện kịch bản: Giữ làm ca thiếu sáng nhưng sửa vị trí xe buýt để không xuyên tường. Thêm kiểm tra va chạm.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố trung tâm, cao ốc góc bo tròn, cửa garage. Người mặc đồ kaki đứng sát đầu xe buýt, gần như chạm. Người thứ hai (áo caro, quần jean) đứng trên vỉa hè bên phải. Đường ướt nhẹ. 22 xe trong nhãn đều khuất.
- Nhận xét nhãn: Person #29 box 40×92 px, vis 1.0, ôm sát, giữ. Box xe buýt và người chính sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Người đi bộ phụ trên vỉa hè giúp ảnh đa dạng hơn, nên xuất hiện thường xuyên hơn. Thêm xe con ở làn đối diện.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư, cột đèn tín hiệu sát đầu xe buýt, cây lớn và đèn vàng bên trái. Đường hơi ẩm, phản chiếu yếu. Người mặc đồ kaki đi trước bánh sau, bóng đổ dài.
- Nhận xét nhãn: Box xe buýt kéo tới gương (x khoảng 825), sát. Box người sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng `wetness` và `precipitation_deposits`. Ở ngã tư nên có thêm xe và người chờ đèn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Gần như lặp lại ảnh 13: tường đá có đèn hắt bên phải, đầu xe sát tường, cây thông và hàng rào gạch bên trái. Người mặc đồ kaki đi trước bánh trước. Đường ẩm.
- Nhận xét nhãn: Car #2 box 81×11 px, vis 0.09, dưới gầm xe buýt, nên **lọc**. Box xe buýt và người sát.
- Cần cải thiện kịch bản: Bỏ bớt một trong hai ảnh 13 và 30. Đổi vị trí spawn để không lặp bối cảnh.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) **Thời tiết và ánh sáng không đạt S-01:** không ảnh nào thấy hạt mưa. Độ ướt mặt đường không đều: ảnh 01, 03, 11 gần như khô, trong khi 07, 19, 21, 25 tốt. Có 5 ảnh ở trong hầm hoặc dưới mái che (08, 20, 22, 24, 26), mâu thuẫn với đêm mưa. Ánh sáng phẳng và sáng hơn mức mặt trời −8°; chỉ 25 và 27 trông thật sự là đêm. (2) **Bố cục đơn điệu và sai thông số:** xe buýt luôn nằm vuông góc, nhìn nghiêng, đầu hướng sang phải, cách khoảng 4–6 m (box cao 216–316 px với fx = 480 px, xe cao khoảng 2,6 m) thay vì 10–12 m. Người chính gần như luôn là cùng một asset đồng phục kaki, luôn đứng trước xe với vis ≈ 1.0. Xe buýt hay va chạm vật tĩnh (02 cây; 08, 22, 24 cột hoặc vách; 27 tường) hoặc đè lên vỉa hè. Bối cảnh lặp (04 ≈ 14, 13 ≈ 30, tường đá có đèn hắt ở 02/13/15/30). (3) **Mật độ chỉ có trong file nhãn:** 533 object trong nhãn nhưng chỉ 76 có box (trung bình 2,5 vật thấy được mỗi ảnh; 457 object `null` vì khuất hoàn toàn sau xe buýt). Chỉ 14 xe con thấy được trong 30 ảnh. Xe con phía trước (instance 2) luôn nằm sau xe buýt. Có 8 box vụn (vis < 0.25 hoặc cạnh < 20 px) cần lọc: 05#4, 07#7, 08#2, 13#2, 21#2, 25#2, 26#4, 30#2.
- Tình huống còn thiếu: Người khuất một phần hoặc vừa ló ra từ đầu hay đuôi xe buýt (vis 0.2–0.7): 0 trên 32 người thấy được. Trẻ em, nhóm người, người chạy, người cầm ô hoặc mặc áo mưa. Xe con thật sự nằm giữa xe ego và xe buýt. Xe buýt ở xa (10–15 m), nhìn chéo, nhìn từ đầu hoặc đuôi. Xe ngược chiều bật pha gây chói. Mưa nặng có hạt mưa hoặc giọt nước trên kính. Xe hai bánh (bối cảnh Việt Nam, người lái là `person`).
- Đề xuất kịch bản cho lần chạy sau: **Thời tiết:** `precipitation` 60–80, `precipitation_deposits` 50–70, `wetness` 80, `fog_density` 10–20, `sun_altitude_angle` khoảng −15°; thêm augment giọt nước trên kính. **Xe buýt:** khoảng cách ngẫu nhiên 8–15 m, góc lệch 60–120° so với trục đường; chỉ spawn trên lane `Driving`; kiểm tra va chạm với mesh tĩnh; loại vị trí có mái che (hầm, gầm cầu, gầm ray) bằng raycast lên trên. **Người đi bộ:** ngẫu nhiên blueprint (có trẻ em, bỏ đồ hè), hướng và tốc độ. Phân bố khoảng 30% thấy rõ, 40% khuất một phần sau mép xe buýt, 30% đang bước ra. **Giao thông:** chỉ lưu frame khi trong khung hình có ít nhất 2 xe và 2 người phụ với vis > 0.3; đặt xe con phía trước cách xe ego 5–8 m. **Đa dạng:** ít nhất 10 khu vực khác nhau của Town03, lọc trùng theo vị trí. **Nhãn:** bỏ object `null`, lọc vis < 0.25 hoặc cạnh < 20 px, gắn cờ `occluded`, `truncated`, `low_light`.

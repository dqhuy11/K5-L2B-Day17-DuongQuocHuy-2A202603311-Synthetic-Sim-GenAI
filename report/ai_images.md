# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion XL base 1.0 (`stabilityai/stable-diffusion-xl-base-1.0`, giấy phép CreativeML Open RAIL++-M), dùng thư viện `diffusers` và VAE `madebyollin/sdxl-vae-fp16-fix`, chạy trên Kaggle (2×T4, mỗi GPU một pipeline).
  - Scheduler DPM++ 2M Karras, 28 bước, guidance 6.5.
  - Sinh ở 1344×768, lưu xuống 1008×576.
  - Seed cố định: đợt 1 là `17000 + nhóm×100 + i`, đợt 2 (G1) là `27000 + i`.
  - Prompt, negative prompt, seed và tham số của từng ảnh có trong [ai_gen_log.json](ai_gen_log.json), trong đó `kept` cho biết ảnh có được giữ hay không.

- Prompt (ghi các prompt đã dùng):

  Mọi prompt đều dựa trên prompt gợi ý trong SCENARIO.md, viết lại chi tiết hơn: thêm vị trí vật, ánh sáng và dấu hiệu Việt Nam. Mỗi nhóm có 4 biến thể, mỗi biến thể sinh 2 seed.

  **Đợt 1** (G1–G5): mỗi prompt bắt đầu bằng `dashcam photo from inside a car, eye-level road view,` và kết thúc bằng `, photorealistic, natural proportions, sharp focus`. Phần giữa là:

  | Nhóm | Phần giữa của prompt |
  |---|---|
  | G1 | `Vietnamese residential street, a city bus parked at the right curb, a small child in school uniform stepping out from behind the front of the bus, child half hidden by the bus, overcast day` |
  | | `narrow Vietnamese neighborhood street, a parked bus on the left, a boy with a backpack running out from behind the rear of the bus, half of his body visible, afternoon sun` |
  | | `street in front of a Vietnamese primary school, a parked school bus, two children crossing in front of the bus, parents waiting on motorbikes, morning` |
  | | `Vietnamese residential street at dusk, street lights on, a parked bus at the curb, a little girl peeking out from behind the bus, a car parked behind the bus` |
  | G2 | `Hanoi street at night in heavy rain, a pedestrian in a colorful plastic raincoat crossing in front of the car, a city bus stopped ahead, wet road reflections, raindrops on windshield` |
  | | `Hanoi street at night, heavy rain, a person with an umbrella walking across a zebra crossing, glare from oncoming headlights, puddles reflecting street lights` |
  | | `rainy night in a Vietnamese city, a bus stopped at a bus stop, a pedestrian stepping out from in front of the bus, partially hidden, motorbike riders in rain ponchos` |
  | | `night, heavy rain, Hanoi avenue, a car ahead with red tail lights, two pedestrians in raincoats crossing between cars, rain streaks, low visibility` |
  | G3 | `narrow alley in Ho Chi Minh City, daytime, parked cars along one side, people walking, a street vendor cart, motorbikes parked by the doors` |
  | | `narrow Vietnamese alley, a white van parked half on the sidewalk, an elderly woman walking, children playing near the van, bright daytime` |
  | | `small alley in Hanoi old quarter, a parked taxi and a parked sedan, pedestrians walking in the middle of the alley, street food stall, daytime` |
  | | `narrow residential alley in Vietnam, a car driving slowly ahead, a man carrying goods walking beside it, parked cars, sunny noon, hard shadows` |
  | G4 | `Vietnamese rural road in dense fog, early morning, a bus and cars ahead with headlights on, a person walking on the roadside, low visibility` |
  | | `Vietnamese highway in thick mist, a truck and a passenger bus ahead, a farmer with a conical hat standing on the road shoulder, headlights glowing in fog` |
  | | `Vietnamese city street at sunset, strong backlight, sun low in front of the camera, lens flare, silhouettes of pedestrians crossing, a bus ahead, cars` |
  | | `morning sun glare on a Vietnamese road, backlit scene, a person crossing in front of a parked bus, high contrast, cars in shadow` |
  | G5 | `crowded street in Ho Chi Minh City at evening rush hour, city buses, cars and many motorbikes in a traffic jam, pedestrians on the sidewalk` |
  | | `busy intersection in Hanoi at rush hour, a city bus at a bus stop with passengers boarding, cars and taxis waiting at a red light, people crossing` |
  | | `Vietnamese city at rush hour in light rain, buses and cars ahead, motorbike riders in colorful raincoats, pedestrians waiting at the curb` |
  | | `rush hour traffic in a Vietnamese city, two rows of cars, a bus changing lanes ahead, pedestrians walking between vehicles, golden hour` |

  Negative prompt đợt 1: `cartoon, illustration, painting, 3d render, cgi, anime, deformed people, extra limbs, distorted face, melted vehicle, warped wheels, duplicated objects, text, watermark, blurry, lowres, aerial view, top-down view`

  **Đợt 2** (chỉ sinh lại G1, vì 7 trong 8 ảnh đợt 1 sai kịch bản): rút gọn prompt, đổi phần đầu thành `dashcam footage, road-level view from the driving lane,` và bỏ chữ "from inside a car" để model không vẽ taplô. Có 4 biến thể, mỗi biến thể 3 seed:
  - `a bus parked on the right side of a Vietnamese street, a young child walking out into the road from in front of the bus, close distance, daytime`
  - `Vietnamese street, a school bus stopped at the roadside, a schoolboy with a backpack crossing the road just in front of the bus`
  - `a child running across a Vietnamese street out from between a parked bus and a parked car, daytime`
  - `Vietnamese neighborhood street, a parked minibus, a little girl at the front corner of the bus about to step into the road, afternoon`

  Negative prompt đợt 2 thêm `dashboard, steering wheel, hands, car interior, rearview mirror, side mirror, windshield frame` vào đầu danh sách của đợt 1.

- Số ảnh sinh ra: 52 (đợt 1: 40, 8 ảnh mỗi nhóm; đợt 2: 12 ảnh G1)            Số ảnh giữ lại: 24 (loại 28)

  | Nhóm | Sinh | Giữ | Ảnh giữ | Lý do loại |
  |---|---:|---:|---|---|
  | G1 | 20 | 4 | 06, 13, 17, 18 | Không có trẻ em hoặc chỉ có xe buýt (đợt 2 có 4 ảnh như vậy). Góc nhìn từ taplô hoặc từ ghi đông xe máy. Người lớn ở xa thay cho trẻ em. Mất xe buýt. Có vật lạ ở mép ảnh. |
  | G2 | 8 | 5 | 01, 02, 03, 05, 07 | Không có người đi bộ (3 ảnh) |
  | G3 | 8 | 5 | 01, 03, 04, 07, 08 | Góc nhìn qua gương chiếu hậu bên (2 ảnh), trùng bố cục |
  | G4 | 8 | 5 | 01, 03, 04, 06, 08 | Chỉ thấy taplô, không có vật thể, thừa so với nhu cầu |
  | G5 | 8 | 5 | 03, 05, 06, 07, 08 | Góc nhìn trên cao như camera giám sát, vật quá dày và quá nhỏ không gán được |

  Box gán trên cả 24 ảnh, lưu ở `ai_images/boxes.xml`: tổng 229 box, gồm 101 `person`, 100 `car` và 28 `bus`.

- Lỗi thường gặp ở ảnh AI:
  - **Không theo được quan hệ che khuất trong prompt.** Đây là lỗi nặng nhất. Với G1, sau 20 lần sinh vẫn không có ảnh nào thật sự cho thấy trẻ em ló ra *từ sau* xe buýt đang đỗ. Model chỉ đặt trẻ đứng cạnh hoặc trước xe buýt, hoặc vẽ xe buýt mà không có trẻ. Cụm "half hidden", "partially hidden" gần như bị bỏ qua.
  - **Góc camera bị trôi.** Chữ "dashcam" làm model hay vẽ taplô, vô lăng, tay tài xế, gương chiếu hậu (g2_07, g4_03 vẫn còn), ghi đông xe máy, hoặc đổi sang góc nhìn trên cao.
  - **Chữ và biển số vô nghĩa.** Biển hiệu, bảng tuyến xe buýt và biển số xe toàn ký tự giả (g1_17, g2_01, g3_03, g5_08).
  - **Vật ở xa bị nhòe hoặc méo.** Người và xe nhỏ ở hậu cảnh thường bị dính vào nhau, thiếu chân, hoặc không rõ là người hay vật (g5_05 có người lái xe bị nhòe chuyển động, g4_01 chỉ có một cụm đèn trong sương). Đây là phần khó gán nhãn nhất.
  - **Phương tiện không đúng bối cảnh Việt Nam.** Có xe buýt trường học vàng kiểu Mỹ (g1_18) và taxi kiểu cổ (g3_07). Bối cảnh hay lặp lại các khuôn mẫu như dây điện chằng chịt, đèn lồng đỏ, nhà ống cũ.
  - **Nội dung theo thời tiết bị nghèo.** Ảnh sương mù chỉ có 1–2 vật (g4_06 chỉ có một xe tải). Ảnh ngược sáng có vật nhỏ và tối, khó phân lớp.
  - **Phân bố lệch.** Xe máy rất nhiều nhưng không thuộc lớp cần gán. Xe buýt ít hơn hẳn so với ô tô và người (28/229 box).

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **AI hơn:**
    - Trông thật hơn hẳn: chất liệu, ánh sáng, phản chiếu trên đường ướt.
    - G2 có vệt mưa rõ, trong khi cả 30 ảnh CARLA không có vệt mưa nào.
    - Người và xe đa dạng về dáng, quần áo, áo mưa, nón lá. CARLA lặp lại một người mặc đồ kaki ở gần như mọi ảnh.
    - Có bối cảnh Việt Nam: ngõ hẹp, xe máy, vỉa hè buôn bán.
    - Dễ tạo cảnh đông đúc (G5 có tới 29 box/ảnh) và cảnh sương mù hoặc ngược sáng.
    - Mỗi ảnh chỉ mất vài giây, không cần dựng map.
  - **AI kém:**
    - Không có nhãn đi kèm. Toàn bộ 229 box phải gán bằng tay, không có mask, visibility hay số pixel nhìn thấy như `labels_carla/objects.json`.
    - Không điều khiển được hình học. Không đặt được xe buýt ở 10–12 m, không đặt được người đúng chỗ, không tạo được đúng mức che khuất. Vì vậy kịch bản G1, tương đương S-01, gần như không làm được, còn CARLA dựng được đúng tình huống chỉ cần sửa tham số.
    - Không có chuỗi frame liên tiếp, không có độ sâu, không có thông số camera.
    - Có lỗi vật lý như chữ giả và vật méo, nên ảnh nào cũng phải lọc tay.
    - Tỉ lệ dùng được chỉ 24/52 (46%), riêng G1 là 4/20.
  - **Kết luận:** dùng ảnh AI để tăng độ đa dạng về ngoại hình và thời tiết, cùng các cảnh đông khó dựng. Dùng CARLA cho các ca cần hình học và che khuất chính xác như S-01, vì CARLA có nhãn tự động đúng tuyệt đối.

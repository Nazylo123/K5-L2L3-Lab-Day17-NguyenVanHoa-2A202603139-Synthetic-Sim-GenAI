# Ảnh sinh bằng AI

Bộ ảnh hiện tại gồm 20 ảnh: 17 ảnh ChatGPT Images (`g1_02.png` và toàn bộ G2–G5) và 3 ảnh Stable Diffusion v1.5 bổ sung cho G1. Ba ảnh bổ sung là `g1_01.png` (từ `g1_19.png`), `g1_03.png` (từ `g1_23.png`) và `g1_04.png` (từ `g1_25.png`). Chưa có nhãn cuối cho bộ ảnh hiện tại.

## Prompt và nhận xét cho bộ ảnh hiện tại

ChatGPT Images: các prompt yêu cầu một ảnh dashcam ngang 16:9 cho mỗi lượt, bối cảnh Việt Nam, không vẽ box hay chèn chữ. Nội dung dưới đây tóm tắt các biến thể đã chuẩn bị, không phải bản chép nguyên văn lịch sử ChatGPT.

| Nhóm | Nội dung prompt |
|---|---|
| G1 | Xe gắn camera đã dừng; xe buýt đỗ sát lề; trẻ vừa ló ra từ sau đuôi xe và còn bị che một phần. |
| G2 | Người qua đường ban đêm khi trời mưa; thay đổi áo mưa, ô, xe chờ nhường và vị trí qua đường. |
| G3 | Ngõ hẹp ban ngày có người đi bộ và xe đỗ; đổi bối cảnh giữa tiệm tạp hóa, khúc cua có tường gạch và dãy nhà có chậu cây. |
| G4 | Đường có sương vào buổi sáng hoặc ngược sáng lúc bình minh; người và xe ở gần vẫn phải nhìn rõ. |
| G5 | Phố đông xe giờ tan tầm; biến thể ngã tư đèn đỏ, trạm xe buýt và phố thương mại có hai làn xe nối hàng. |

- **Số ảnh sinh và giữ:** Stable Diffusion sinh 92 ảnh thử, giữ 3 ảnh cho bộ hiện tại. ChatGPT Images giữ 17 ảnh; chưa có tổng số ảnh đã sinh từ lịch sử ChatGPT. Tổng giữ **20 ảnh, 4 ảnh mỗi nhóm**.
- **Lỗi thường gặp:** Một số ảnh thử thiếu người dù đã có cảnh đường ướt, hoặc dùng góc nhìn từ trên cao thay vì dashcam. Một số ảnh G1 thấy trẻ ở cạnh xe buýt nhưng không thể hiện rõ cảnh vừa ló ra từ sau xe.
- **So với CARLA:** Bộ ảnh AI có nhiều kiểu phố, ngõ và ánh sáng hơn lô CARLA S-01, nhưng khó kiểm soát vị trí tương đối của trẻ và xe buýt. Ảnh AI không có box hoặc mask xuất trực tiếp từ cảnh 3D.
- **Hỗ trợ gán nhãn:** YOLO26n tạo 119 box nháp trên bộ 20 ảnh hiện tại. Các box chưa được xác nhận về độ sát, vật thể bị sót và thuộc tính che khuất.

## Lượt thử Stable Diffusion ban đầu (tham chiếu)

- Model / công cụ: Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`), chạy local bằng Diffusers; CreativeML OpenRAIL-M. Ảnh 768 × 432; sinh từ văn bản và chỉnh vùng cục bộ ở nhóm G1.
- Prompt (ghi các prompt đã dùng):

| Nhóm | Lượt | Prompt |
|---|---|---|
| G1 | 1 | Photorealistic wide angle dashcam frame, forward facing windshield point of view from a moving car, road-level perspective, quiet Vietnamese residential street in daylight, a parked city bus to the right, a child stepping into view from behind the bus, the child partly hidden by the bus |
| G2 | 1 | Photorealistic wide angle dashcam frame, forward facing windshield point of view from a moving car, road-level perspective, Hanoi street at night in heavy rain, one pedestrian walking across the road ahead, wet asphalt reflecting headlights and street lamps, a car waiting nearby |
| G3 | 1 | Photorealistic wide angle dashcam frame, forward facing windshield point of view from a moving car, road-level perspective, narrow Vietnamese neighborhood alley in daylight, pedestrians walking between two parked cars, narrow concrete road, shop houses and utility wires |
| G4 | 1 | Photorealistic wide angle dashcam frame, forward facing windshield point of view from a moving car, road-level perspective, Vietnamese road in thick early morning fog, a bus and a car ahead in the same lane, a pedestrian on the roadside, distant buildings softened by fog |
| G5 | 1 | Photorealistic wide angle dashcam frame, forward facing windshield point of view from a moving car, road-level perspective, busy Vietnamese city street in late afternoon rush hour, a city bus amid several cars, pedestrians crossing at an intersection, dense traffic, ordinary shop houses |
| G1 | 2 | (full body photo of a young pedestrian in a yellow shirt crossing the road:1.4), child beside the rear left corner of a parked full-size city bus, parked bus on right and human on left, close foreground, Vietnamese neighborhood, daylight, wide angle dashcam photograph, through a windshield, realistic ordinary colors |
| G2 | 2 | (full body pedestrian in the middle of a zebra crossing:1.4), man crossing directly in front of dashcam car, at night in heavy rain, car headlights, wet asphalt, Hanoi shopfronts, wide angle dashcam photograph, through a windshield, realistic ordinary colors |
| G3 | 2 | (pedestrians walking in the foreground beside parked cars:1.3), narrow alley, several adults and a parked silver sedan, bright daytime, Vietnam townhouses, wide angle dashcam photograph, through a windshield, realistic ordinary colors |
| G4 | 2 | (rear view of a silver car and a city bus driving ahead:1.4), clearly visible close foreground vehicles, road seen from following car, dense gray morning fog around distant trees, wide angle dashcam photograph, through a windshield, realistic ordinary colors |
| G5 | 2 | (queue of cars and a city bus directly ahead:1.3), cars filling all lanes in traffic jam, street level seen from inside a following car, busy Vietnamese city, people crossing at intersection, wide angle dashcam photograph, through a windshield, realistic ordinary colors |
| G1 | 3 | Front windshield dashcam photo at driver eye level in Vietnam. Young child partially hidden by a parked bus, stepping out from behind the back corner of the bus into the road. Rear view of the bus parked on the right curb, child beside the rear left wheel, daylight, realistic. |
| G2 | 3 | Car dashboard visible at bottom, dashcam view of a pedestrian crossing a wet city road at night, person holding an umbrella in the middle of the road, headlights shining in rain, Vietnamese shops. |
| G3 | 3 | Driving down a narrow Hanoi alley in daylight, front dashcam view. Two people walking past a parked sedan in the foreground, pedestrians and parked cars visible together, traditional storefronts. |
| G4 | 3 | Rear view of nearby cars ahead seen from inside the windshield of a following car, thick morning fog in a Vietnamese town, dashboard at the bottom. |
| G5 | 3 | Car dashboard along bottom edge, eye level view through windshield directly behind several nearby cars in slow traffic on Hanoi main road, back ends of nearby cars and a bus, congestion, road-level view, daylight. |

  - Negative prompt khi sinh ảnh: `illustration, painting, CGI render, game screenshot, anime, collage, split view, watermark, subtitles, overlay, fisheye, broken vehicle, distorted people`.
  - Prompt chỉnh vùng G1: `A candid full body photo of a young Vietnamese child in a blue t-shirt and shorts, walking sideways onto the road, both legs visible, realistic daylight, photographed from a car windshield`. Negative prompt: `deformed person, extra limbs, duplicate, CGI, illustration, watermark`.
- Số ảnh sinh ra: **92** (80 ảnh sinh từ văn bản và 12 biến thể chỉnh vùng). Số ảnh giữ lại để gán nhãn: **20** (4 ảnh mỗi nhóm); 72 ảnh không chọn. Danh sách sơ tuyển:
  - G1: `g1_19.png`, `g1_23.png`, `g1_25.png`, `g1_28.png`.
  - G2: `g2_10.png`, `g2_11.png`, `g2_12.png`, `g2_16.png`.
  - G3: `g3_12.png`, `g3_13.png`, `g3_14.png`, `g3_16.png`.
  - G4: `g4_09.png`, `g4_11.png`, `g4_12.png`, `g4_14.png`.
  - G5: `g5_03.png`, `g5_05.png`, `g5_13.png`, `g5_16.png`.
- Lỗi thường gặp ở ảnh AI: Có ảnh đúng bối cảnh nhưng thiếu vật thể chính, chẳng hạn cảnh đêm đường ướt mà không có người qua đường. Một số ảnh giờ tan tầm giống góc nhìn từ cầu vượt hơn dashcam. Ở G1, có ảnh trẻ xuất hiện cạnh xe buýt nhưng không thể hiện rõ khoảnh khắc bước ra từ sau xe; cần xác nhận các ảnh G1 trước khi nộp.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì: Đợt sinh này cho nhiều kiểu phố, ánh sáng và mật độ xe hơn lô S-01 đã xem. Đổi lại, khó điều khiển cùng lúc vị trí trẻ, mép xe buýt và góc camera. Ảnh AI cũng không có box/mask từ cảnh như CARLA. YOLO26n tạo 101 box nháp cho 20 ảnh; chưa xác nhận độ sát, nhãn sót hay thuộc tính che khuất.

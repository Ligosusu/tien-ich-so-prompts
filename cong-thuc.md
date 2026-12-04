# Công thức vàng & Negative prompt

Nguồn: https://tienichso.id.vn/prompt

## Công thức 6 yếu tố viral (cho Veo / Flow)

Khung prompt ngắn mà đủ: góc máy, chủ thể, hành động, bối cảnh, ánh sáng, lời thoại, âm thanh và phong cách.

```
[Camera] shot of [subject] [action] in [environment]. [Lighting]. [Subject] says: "[dialogue]". [Ambient sound]. [Style] aesthetic.
```

Ví dụ điền sẵn — bình minh làng chài:

```
Close-up shot of a Vietnamese fisherman pulling his net in a round basket boat at dawn. Soft golden hour light. He says: "Biển hôm nay hiền lắm, cá đầy khoang rồi!". Gentle waves and distant seagulls. Realistic documentary aesthetic.
```

## Mẫu JSON quảng cáo sản phẩm (Veo 3)

Định dạng đang được chia sẻ nhiều cho video sản phẩm: chia prompt thành từng ô mô tả, góc máy, ánh sáng, bối cảnh, âm thanh, phong cách.

```json
{
  "description": "A glowing soda can forming from swirling luminous liquid, droplets floating in slow motion",
  "camera": "slow dolly in, macro details, smooth orbit",
  "lighting": "studio softbox, bright reflections on wet metal",
  "environment": "dark premium studio, black reflective surface",
  "audio": "fizzing soda, soft electronic hum, no dialogue",
  "style": "photorealistic CGI commercial, ultra detailed, vertical 9:16, 8 seconds"
}
```

## Negative prompt mẫu

Dán vào cuối prompt (hoặc ô Negative Prompt của công cụ) để loại các lỗi thường gặp như tay dị dạng, mặt méo, chữ linh tinh.

```
no deformed hands, no extra fingers, no distorted face, no blurry, no low quality, no watermark, no text, no logo, no cartoon, no CGI look (for realistic videos)
```

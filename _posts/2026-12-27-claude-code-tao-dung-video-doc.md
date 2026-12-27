---
layout: post
categories: ["Trí tuệ nhân tạo & Dữ liệu"]
title: "Dùng Claude Code tạo và dựng video dọc 9:16 dưới 3 phút"
subtitle: "Phần 1 so sánh 6 nhóm cách làm, phần 2 hướng dẫn từng bước với HyperFrames, Remotion, FFmpeg và Whisper trên Windows"
date: 2026-12-27 13:00:00 +0700
toc_h3: true
tags:
- AI
- Claude
- Claude Code
- Video
- FFmpeg
- Whisper
- Remotion
- HyperFrames
---

> Claude Code không tự quay phim, nhưng viết được code để tạo video và chạy được các công cụ cắt ghép. Bài gồm hai phần: **phần 1** liệt kê 6 nhóm cách làm video dọc (TikTok, Reels, YouTube Shorts), **phần 2** hướng dẫn chi tiết cách 1 (viết code thành video) và cách 2 (cắt ghép video có sẵn). Thông tin tra cứu ngày 27/12/2026. Các lệnh dựng và cắt ghép đã chạy thử trên Linux bằng video mẫu; chưa chạy trên Windows, và Whisper chưa thử với giọng nói thật.

## Phần 1: 6 nhóm cách làm

Cả 6 nhóm đều có thể cho ra video 1080×1920 dưới 3 phút. Danh sách công cụ là những cái phổ biến, không phải toàn bộ thị trường.

| Cách | Công cụ | Hợp với | Lưu ý |
|---|---|---|---|
| **1. Viết code thành video** | HyperFrames, Remotion, html-video, Manim, Motion Canvas | Video giải thích, chữ động, số liệu, giới thiệu sản phẩm | Dễ sửa, dễ làm hàng loạt; không tạo được cảnh quay như thật |
| **2. Cắt ghép video có sẵn** | FFmpeg, Whisper | Cắt, ghép, đổi sang khung dọc, phụ đề, lồng nhạc | Miễn phí, chạy trên máy của bạn |
| **3. Điều khiển phần mềm dựng** | DaVinci Resolve, Descript, Kapwing, OpusClip | Muốn tự chỉnh tay tiếp, hoặc cắt video dài thành clip ngắn | DaVinci cần bản Studio trả phí; OpusClip cần gói trả phí để xuất video |
| **4. Tạo cảnh bằng AI** | Runway, Kling, Higgsfield, fal.ai, Replicate, ComfyUI | Cảnh như thật, quảng cáo, kể chuyện | Mỗi lần ra một clip ngắn (Runway tối đa 30 giây), phải ghép nhiều cảnh; phần lớn tính phí theo lượng dùng |
| **5. Người dẫn ảo** | HeyGen | Đào tạo, tin tức, bán hàng | Chủ yếu là một người nói trước máy |
| **6. Trọn gói từ một câu lệnh** | Pexo, AITuber, AutoAE | Cần nhanh, ít chỉnh | Ít kiểm soát chi tiết |

Cách 3, 4 và 5 phần lớn kết nối với Claude Code qua **MCP** (giao thức để AI gọi công cụ bên ngoài), một số có thêm công cụ dòng lệnh.

### Nên chọn cách nào

| Tình huống | Gợi ý |
|---|---|
| Có nội dung, chưa có cảnh quay | **Cách 1** |
| Đã quay sẵn bằng điện thoại hoặc máy ảnh | **Cách 2** |
| Có cảnh quay, muốn thêm mở đầu, chữ động, số liệu | **Cách 1 + 2** |
| Có podcast hoặc buổi livestream dài | **Cách 3** |
| Cần cảnh không thể tự quay | **Cách 4**, rồi ghép bằng cách 2 |
| Cần người nói nhưng không muốn lên hình | **Cách 5** |

Nên bắt đầu bằng **cách 1 kết hợp cách 2**: chạy trên máy mình, không tốn phí theo từng video, và mọi thứ đều sửa lại được.

### Mức độ tin cậy

Đã đối chiếu với tài liệu của hãng: HyperFrames, Remotion, Whisper, Descript, Kapwing, OpusClip, Runway, Higgsfield và HeyGen. Thông tin DaVinci cần bản Studio lấy từ CineD. Nhóm 6, html-video, fal.ai, Replicate và ComfyUI mới dựa trên các bài tổng hợp, có bài do chính hãng bán công cụ viết, nên hãy xem lại giá và tính năng trước khi mua.

## Phần 2: Hướng dẫn chi tiết

### Chuẩn bị trên Windows

Claude Code cần tài khoản Pro, Max, Ultra, Team, Enterprise hoặc Console; gói Free không dùng được. Mở **PowerShell** và chạy:

```powershell
# Claude Code
irm https://claude.ai/install.ps1 | iex

# Node.js (HyperFrames cần bản 22.19 trở lên) và FFmpeg
winget install OpenJS.NodeJS.LTS
winget install ffmpeg

# Python 3.11, chỉ cần khi dùng Whisper
winget install Python.Python.3.11
```

Đóng PowerShell, mở lại rồi kiểm tra:

```powershell
claude --version
node --version
ffmpeg -version
```

Nếu PowerShell báo không cho chạy script khi gõ `npx` hoặc `npm`, hãy gõ `npx.cmd` hoặc `npm.cmd` thay thế.

### Vùng an toàn của khung dọc

Ứng dụng che một phần video bằng nút bấm, tên tài khoản và mô tả. HyperFrames đề xuất giữ chữ trong vùng mà cả TikTok, Reels và Shorts đều không che, tính trên khung 1080×1920:

| Cạnh | Vùng an toàn |
|---|---|
| Trên, dưới | Từ 288 đến 1248 px |
| Trái, phải | Từ 120 đến 888 px |
| Từ mốc 840 px trở xuống | Mép phải chỉ còn đến 780 px, vì cột nút của TikTok rộng hơn |

Các ví dụ bên dưới dùng khung chữ từ 120 đến 780 px để an toàn ở mọi độ cao.

## Phần 2, cách 1: Viết code thành video

### HyperFrames hay Remotion

| | HyperFrames | Remotion |
|---|---|---|
| **Viết bằng** | HTML, CSS, JavaScript | React, TypeScript |
| **Giấy phép** | Apache 2.0, miễn phí | Miễn phí cho cá nhân và công ty tối đa 3 người; lớn hơn thì từ 25 USD/người/tháng, hoặc gói tự động hóa tối thiểu 100 USD/tháng |
| **Khung dọc** | Có sẵn tùy chọn `portrait` | Tự đặt `width`, `height` |
| **Kiểm tra vùng an toàn** | Có, bằng lệnh `check` | Phải tự xem |
| **Nên chọn khi** | Mới bắt đầu, chỉ biết HTML | Đã quen React, muốn dùng lại component |

Chưa quen công cụ nào thì chọn **HyperFrames**.

### Quy trình chung

```mermaid
flowchart LR
    A[Kịch bản] --> B[Bạn duyệt]
    B --> C[Giọng đọc]
    C --> D[Claude viết code]
    D --> E[Xem trước]
    E -->|Cần sửa| D
    E -->|Đạt| F[Xuất MP4]
```

Nên làm **giọng đọc trước, hình sau**, vì độ dài giọng đọc quyết định độ dài từng cảnh.

### Bước 1: Viết kịch bản

Mở Claude Code trong một thư mục trống và gửi:

```text
Viết kịch bản video dọc 9:16 dài 60 giây, chủ đề: 3 mẹo dùng Git mỗi ngày.
Người xem: lập trình viên mới đi làm.
- Câu đầu tiên phải nêu được lợi ích, không chào hỏi.
- Chia thành các cảnh 3 đến 6 giây.
- Trả về bảng: số cảnh, thời lượng, lời đọc, chữ trên màn hình (tối đa 7 từ), hình minh họa.
Chỉ viết kịch bản, chưa viết code. Chờ tôi duyệt.
```

Đọc to kịch bản và bấm giờ. Video 3 phút phải giữ lời đọc dưới 180 giây, nên chừa lại vài giây.

### Bước 2: Tạo giọng đọc

Có ba lựa chọn:

- **Tự thu âm** bằng điện thoại: miễn phí và tự nhiên nhất.
- **ElevenLabs:** đọc được tiếng Việt với Eleven v3, v4 và Flash v2.5. Model Multilingual v2 **không** hỗ trợ tiếng Việt.
- **Lệnh `tts` của HyperFrames:** chạy trên máy, nhưng danh sách ngôn ngữ **không có tiếng Việt**.

Lưu file thành `giong-doc.mp3`, rồi xem độ dài:

```powershell
ffprobe -v error -show_entries format=duration -of default=nw=1:nk=1 giong-doc.mp3
```

### Bước 3A: Dựng bằng HyperFrames

Tạo dự án khung dọc và cài skill cho Claude Code:

```powershell
npx hyperframes init video-git --resolution portrait
cd video-git
npx hyperframes skills update
claude
```

Chép `giong-doc.mp3` vào thư mục `video-git`, rồi gửi cho Claude:

```text
Dùng /hyperframes dựng video dọc 1080x1920 theo kịch bản đã duyệt dưới đây.
- Dùng giong-doc.mp3 làm lời đọc, chia thời lượng cảnh khớp với lời đọc.
- Chữ nằm trong vùng an toàn, tiêu đề có sẵn ngay ở khung hình đầu tiên.
- Nền tối, chữ trắng, một màu nhấn vàng. Không dùng ảnh trên mạng.
- Xong thì chạy lệnh check và sửa hết lỗi trước khi báo tôi.
[dán kịch bản]
```

Claude sẽ sửa file `index.html`. Đây là bản tối giản hai cảnh để bạn hiểu cấu trúc:

```html
<!doctype html>
<html lang="vi" data-resolution="portrait">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=1080, height=1920" />
    <script src="https://cdn.jsdelivr.net/npm/gsap@3.15.0/dist/gsap.min.js"></script>
    <style>
      * { margin: 0; padding: 0; box-sizing: border-box; }
      html, body { width: 1080px; height: 1920px; overflow: hidden; background: #0f172a; }
      #root { position: relative; width: 1080px; height: 1920px; font-family: Arial, sans-serif; }
      .title, .sub { position: absolute; left: 120px; width: 660px; }
      .title { top: 560px; font-size: 96px; line-height: 1.15; color: #fff; }
      .sub { top: 920px; font-size: 52px; line-height: 1.4; color: #fbbf24; }
    </style>
  </head>
  <body>
    <div id="root" data-composition-id="main" data-start="0" data-duration="6" data-width="1080" data-height="1920">
      <!-- Cảnh 1: giây 0 đến 3 -->
      <h1 id="t1" class="clip title" data-start="0" data-duration="3" data-track-index="0">3 mẹo dùng Git mỗi ngày</h1>
      <p id="p1" class="clip sub" data-start="0" data-duration="3" data-track-index="1">Xem hết trong 30 giây</p>
      <!-- Cảnh 2: giây 3 đến 6 -->
      <h1 id="t2" class="clip title" data-start="3" data-duration="3" data-track-index="0">1. Commit nhỏ</h1>
      <p id="p2" class="clip sub" data-start="3" data-duration="3" data-track-index="1">Mỗi commit chỉ làm một việc</p>
      <audio id="voice" src="giong-doc.mp3" data-start="0" data-duration="6" data-track-index="2" data-volume="1"></audio>
    </div>
    <script>
      const tl = gsap.timeline({ paused: true });
      tl.fromTo("#t1", { y: 40 }, { y: 0, duration: 0.5 }, 0);
      tl.fromTo("#p1", { opacity: 0 }, { opacity: 1, duration: 0.4 }, 0.6);
      tl.fromTo("#t2", { opacity: 0, y: 60 }, { opacity: 1, y: 0, duration: 0.5 }, 3);
      tl.fromTo("#p2", { opacity: 0 }, { opacity: 1, duration: 0.4 }, 3.6);
      window.__timelines["main"] = tl;
      tl.seek(0);
    </script>
  </body>
</html>
```

Bốn điểm cần nhớ:

- `data-start` và `data-duration` tính bằng **giây**, quyết định lúc phần tử hiện và biến mất.
- `data-duration` ở `#root` là độ dài cả video, tối đa `180` nếu muốn dưới 3 phút.
- Hai phần tử hiện cùng lúc phải nằm ở hai `data-track-index` khác nhau.
- Chuyển động đặt trong một timeline GSAP ở trạng thái `paused`, để công cụ tua đến từng khung hình khi xuất.

Xem trước, kiểm tra và xuất video:

```powershell
npx hyperframes preview
npx hyperframes check
npx hyperframes render --quality delivery --output video.mp4
```

Lệnh `check` báo cả chữ lọt ra ngoài vùng an toàn, chữ khó đọc và khung hình đầu bị trống. Khi chạy thử cho bài này, bản nháp đầu tiên bị báo hai cảnh báo: chữ lệch khỏi vùng an toàn và khung đầu chỉ có nền.

### Bước 3B: Dựng bằng Remotion

```powershell
npx create-video@latest --yes --blank video-git
cd video-git
npx remotion skills add
npx remotion add @remotion/media
npm run dev
```

Lệnh cuối mở Remotion Studio để xem trước. Để nó chạy, mở cửa sổ PowerShell thứ hai trong cùng thư mục và gõ `claude`. Prompt giống bước 3A, chỉ thay `/hyperframes` bằng `/remotion-best-practices`.

File giọng đọc đặt trong thư mục `public`. Nội dung tương đương của `src/Composition.tsx`:

{% raw %}
```tsx
import { Audio } from "@remotion/media";
import {
  AbsoluteFill,
  Composition,
  Sequence,
  interpolate,
  staticFile,
  useCurrentFrame,
} from "remotion";

const FPS = 30;

const scenes = [
  { title: "3 mẹo dùng Git mỗi ngày", text: "Xem hết trong 30 giây", seconds: 3 },
  { title: "1. Commit nhỏ", text: "Mỗi commit chỉ làm một việc", seconds: 3 },
];

const totalSeconds = scenes.reduce((sum, s) => sum + s.seconds, 0);

const Scene: React.FC<{ title: string; text: string }> = ({ title, text }) => {
  const frame = useCurrentFrame();
  const opacity = interpolate(frame, [0, 15], [0, 1], {
    extrapolateRight: "clamp",
  });
  const y = interpolate(frame, [0, 15], [60, 0], {
    extrapolateRight: "clamp",
  });

  return (
    <AbsoluteFill
      style={{
        backgroundColor: "#0f172a",
        color: "white",
        fontFamily: "Arial, sans-serif",
        justifyContent: "center",
        padding: "288px 300px 672px 120px",
      }}
    >
      <div style={{ opacity, transform: `translateY(${y}px)` }}>
        <div style={{ fontSize: 96, fontWeight: 700, lineHeight: 1.15 }}>
          {title}
        </div>
        <div style={{ fontSize: 52, marginTop: 40, color: "#fbbf24" }}>
          {text}
        </div>
      </div>
    </AbsoluteFill>
  );
};

export const MyComponent: React.FC = () => {
  let from = 0;
  return (
    <AbsoluteFill>
      <Audio src={staticFile("giong-doc.mp3")} />
      {scenes.map((s) => {
        const start = from;
        from += s.seconds * FPS;
        return (
          <Sequence key={s.title} from={start} durationInFrames={s.seconds * FPS}>
            <Scene title={s.title} text={s.text} />
          </Sequence>
        );
      })}
    </AbsoluteFill>
  );
};

export const MyComposition = () => {
  return (
    <Composition
      id="MyComp"
      component={MyComponent}
      durationInFrames={totalSeconds * FPS}
      fps={FPS}
      width={1080}
      height={1920}
    />
  );
};
```
{% endraw %}

Khác với HyperFrames, Remotion tính thời gian bằng **khung hình**: 30 khung hình là 1 giây ở 30 fps, nên video 3 phút dài tối đa 5400 khung hình. Muốn thêm cảnh, chỉ cần thêm một dòng vào mảng `scenes`.

Xuất video:

```powershell
npx remotion render MyComp out/video.mp4
```

### Bước 4: Sửa theo từng điểm

Yêu cầu càng cụ thể về thời điểm và phần tử thì Claude sửa càng đúng:

```text
- Giây 12 đến 15: chữ hiện chậm hơn lời đọc, cho hiện sớm hơn 0,3 giây.
- Cảnh 4: tiêu đề dài quá, rút còn 5 từ.
- Giữ nguyên các cảnh khác.
```

## Phần 2, cách 2: Cắt ghép video có sẵn

**FFmpeg** xử lý hình và tiếng, **Whisper** chuyển lời nói thành phụ đề. Bạn có thể để Claude chạy hết, nhưng nên hiểu từng bước để kiểm tra kết quả.

### Giao việc cho Claude Code

Tạo thư mục dự án, đặt video gốc vào, mở `claude` rồi gửi:

```text
Trong thư mục này có quay-goc.mp4 (quay ngang) và nhac.mp3.
Dùng FFmpeg và Whisper dựng thành video dọc 1080x1920, 30 fps, dưới 3 phút.
1. Dùng ffprobe xem thông số, dùng Whisper lấy lời thoại tiếng Việt.
2. Đề xuất các đoạn nên giữ kèm mốc thời gian. Chờ tôi duyệt.
3. Cắt, chuyển khung dọc, ghép, thêm phụ đề và nhạc nền nhỏ hơn giọng nói.
4. Trích vài khung hình để tự kiểm tra phụ đề có bị che hay tràn không.
Không sửa, không xóa file gốc. File trung gian để trong thư mục nhap.
```

Claude đọc được lời thoại và ảnh trích ra từ video, nhưng không xem video liên tục như người. Vì vậy bước 2 và lần xem cuối vẫn cần bạn.

Các mục dưới đây là những lệnh tương ứng để tự chạy. Trong PowerShell, dấu `` ` `` cuối dòng nghĩa là lệnh còn tiếp ở dòng sau.

### Bước 1: Xem thông số và cắt đoạn

```powershell
mkdir nhap
ffprobe -v error -show_entries stream=codec_type,width,height,r_frame_rate:format=duration -of default=nw=1 quay-goc.mp4

ffmpeg -ss 00:00:02 -to 00:00:06 -i quay-goc.mp4 -c:v libx264 -crf 18 -c:a aac nhap/canh-1.mp4
ffmpeg -ss 00:00:08 -to 00:00:12 -i quay-goc.mp4 -c:v libx264 -crf 18 -c:a aac nhap/canh-2.mp4
```

`-ss` là điểm đầu, `-to` là điểm cuối. Lệnh này nén lại video nên cắt đúng thời điểm. Dùng `-c copy` thì nhanh hơn nhưng điểm cắt có thể lệch, vì chỉ cắt gọn được ở khung hình chính (keyframe).

### Bước 2: Chuyển sang khung dọc

**Kiểu A, cắt lấy phần giữa.** Hợp khi chủ thể đứng giữa khung:

```powershell
ffmpeg -i nhap/canh-1.mp4 `
  -vf "crop=ih*9/16:ih,scale=1080:1920,setsar=1,fps=30" `
  -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac -ar 48000 -ac 2 nhap/doc-1.mp4
```

Chủ thể lệch sang một bên thì thêm vị trí cắt theo chiều ngang, ví dụ `crop=ih*9/16:ih:300:0` để cắt từ điểm cách mép trái 300 px.

**Kiểu B, giữ nguyên khung, nền mờ.** Hợp với màn hình máy tính, bảng biểu, cảnh nhiều người:

```powershell
ffmpeg -i nhap/canh-2.mp4 `
  -filter_complex "[0:v]split[a][b];[a]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=20:2[bg];[b]scale=1080:-2[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2,setsar=1,fps=30[v]" `
  -map "[v]" -map 0:a `
  -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac -ar 48000 -ac 2 nhap/doc-2.mp4
```

Kiểu A làm mất khoảng hai phần ba chiều ngang của video 16:9. Kiểu B giữ đủ hình nhưng chủ thể nhỏ đi.

### Bước 3: Ghép các đoạn

Tạo file `nhap/danh-sach.txt`, lưu dạng UTF-8:

```text
file 'doc-1.mp4'
file 'doc-2.mp4'
```

```powershell
ffmpeg -f concat -safe 0 -i nhap/danh-sach.txt -c copy nhap/ghep.mp4
```

Cách này không nén lại nên rất nhanh, với điều kiện mọi đoạn **cùng độ phân giải, tốc độ khung hình và định dạng tiếng**. Bước 2 đã đưa tất cả về cùng một chuẩn. Đoạn nào không có tiếng thì phải thêm một đường tiếng im lặng trước khi ghép.

### Bước 4: Tạo phụ đề bằng Whisper

Cài một lần:

```powershell
py -3.11 -m pip install -U openai-whisper
```

Tạo phụ đề:

```powershell
$env:PYTHONUTF8 = "1"
py -3.11 -m whisper nhap/ghep.mp4 --language vi --model turbo `
  --word_timestamps True --max_words_per_line 6 `
  --output_format srt --output_dir nhap
```

Kết quả là `nhap/ghep.srt`, mỗi dòng tối đa 6 tiếng, vừa với khung dọc. Lần đầu chạy, Whisper sẽ tải model về máy.

| Model | Bộ nhớ GPU cần | Khi nào dùng |
|---|---|---|
| `small` | Khoảng 2 GB | Máy yếu, chấp nhận sửa tay nhiều hơn |
| `turbo` | Khoảng 6 GB | Mặc định, nhanh |
| `large` | Khoảng 10 GB | Cần chính xác hơn, chấp nhận chậm |

Không có GPU vẫn chạy được bằng CPU, chỉ chậm hơn. Whisper hay sai tên riêng và thuật ngữ, nên nhờ Claude rà lại:

```text
Đọc nhap/ghep.srt, sửa lỗi chính tả, tên riêng và thuật ngữ công nghệ.
Giữ nguyên số thứ tự và mốc thời gian. Liệt kê những chỗ đã sửa, chỗ nào không chắc thì hỏi tôi.
```

### Bước 5: Gắn phụ đề vào hình

```powershell
ffmpeg -i nhap/ghep.mp4 `
  -vf "subtitles=nhap/ghep.srt:force_style='FontName=Arial,FontSize=10,Bold=1,Outline=1,Shadow=0,Alignment=2,MarginL=43,MarginR=107,MarginV=101'" `
  -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a copy nhap/phu-de.mp4
```

- Cỡ chữ và lề ở đây **không tính bằng pixel** của video. Với file `.srt`, FFmpeg dùng khung quy ước 384×288, nên `FontSize=10` tương đương khoảng 67 px, và ba giá trị lề ứng với vùng an toàn ở trên.
- Dùng đường dẫn tương đối như `nhap/ghep.srt`. Đường dẫn có ổ đĩa như `C:\...` dễ gây lỗi, vì dấu `:` và `\` có nghĩa riêng trong bộ lọc.

### Bước 6: Thêm nhạc nền và xuất bản cuối

```powershell
ffmpeg -i nhap/phu-de.mp4 -stream_loop -1 -i nhac.mp3 `
  -filter_complex "[0:a]asplit=2[giong][khoa];[1:a]volume=0.25[nhac];[nhac][khoa]sidechaincompress=threshold=0.03:ratio=8:attack=20:release=400[nen];[giong][nen]amix=inputs=2:duration=first:normalize=0,loudnorm=I=-14:TP=-1.5:LRA=11[a]" `
  -map 0:v -map "[a]" -c:v copy -c:a aac -b:a 192k -ar 48000 `
  -movflags +faststart -shortest thanh-pham.mp4
```

Lệnh này lặp nhạc cho đủ độ dài, tự giảm nhạc khi có người nói (`sidechaincompress`) và đưa âm lượng chung về khoảng -14 LUFS (`loudnorm`). Nhạc vẫn to thì giảm `volume=0.25` xuống `0.15`.

## Kết hợp hai cách

Cách 1 làm phần mở đầu, chữ động và số liệu; cách 2 xử lý cảnh quay thật:

1. Dựng đoạn mở đầu 3 đến 5 giây bằng HyperFrames hoặc Remotion, có đường tiếng.
2. Đưa đoạn đó qua lệnh kiểu A ở bước 2 của cách 2 để cùng thông số với các đoạn khác.
3. Thêm tên file vào đầu `danh-sach.txt`, rồi ghép, làm phụ đề và lồng nhạc như bình thường.

## Kiểm tra trước khi đăng

```powershell
ffprobe -v error -show_entries stream=codec_name,width,height:format=duration -of default=nw=1 thanh-pham.mp4
```

- [ ] `width=1080`, `height=1920`, `duration` nhỏ hơn 180.
- [ ] Khung hình đầu tiên có tiêu đề hoặc hình chính, không phải nền trống.
- [ ] Tắt tiếng vẫn hiểu được nội dung.
- [ ] Phụ đề đúng dấu tiếng Việt, không bị nút bấm che.
- [ ] Nhạc, ảnh và font có quyền sử dụng. Trên YouTube, Shorts **dài hơn 1 phút** có khiếu nại bản quyền đang hiệu lực sẽ bị chặn toàn cầu.
- [ ] Đã xem hết một lượt trên điện thoại.

## Lỗi thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| Không nhận lệnh `ffmpeg` hoặc `claude` sau khi cài | Đóng hẳn PowerShell rồi mở lại |
| `No such filter: 'subtitles'` | Bản FFmpeg thiếu libass; cài bản của gyan.dev bằng `winget install ffmpeg` |
| Ghép xong bị lệch tiếng hoặc đứng hình | Các đoạn khác thông số; chạy lại bước 2 cho từng đoạn |
| `Stream map '0:a' matches no streams` | Đoạn đó không có tiếng; thêm đường tiếng im lặng |
| Lệnh `transcribe` của HyperFrames nhận sai tiếng Việt | Model mặc định chỉ dành cho tiếng Anh; thêm `--model medium --language vi` |

## Nguồn tham khảo

**Cài đặt và cách 1:**

- [Advanced setup – Claude Code Docs](https://code.claude.com/docs/en/setup)
- [HyperFrames – GitHub](https://github.com/heygen-com/hyperframes) và [Quickstart – HyperFrames](https://hyperframes.heygen.com/quickstart); vùng an toàn lấy từ skill đi kèm bản 0.10.76
- [Claude Code – Remotion Docs](https://remotion.dev/docs/ai/claude-code), [Agent Skills – Remotion Docs](https://www.remotion.dev/docs/agents/skills) và [Pricing – Remotion](https://www.remotion.dev/docs/license/pricing)
- [Models – ElevenLabs Docs](https://elevenlabs.io/docs/models)

**Cách 2 và đăng video:**

- [Whisper – GitHub](https://github.com/openai/whisper)
- [FFmpeg Builds – gyan.dev](https://gyan.dev/ffmpeg/builds)
- [Understand three-minute YouTube Shorts – YouTube Help](https://support.google.com/youtube/answer/15424877?hl=en)

**Các cách còn lại:**

- [DaVinci Resolve 21.1 – Blackmagic Design](https://www.blackmagicdesign.com/media/partial/release/20260908-03) và [bài của CineD](https://www.cined.com/davinci-resolve-21-1-released-ai-assistant-integration-via-mcp-individual-hdr-trims-and-python-scripting-moves-to-studio/)
- [Descript MCP](https://help.descript.com/api-and-mcp/mcp), [Kapwing MCP](https://www.kapwing.com/help/about-the-kapwing-mcp/), [OpusClip MCP](https://www.opus.pro/blog/opusclip-mcp-tools-reference)
- [Runway MCP](https://runway.com/mcp.md), [Higgsfield MCP](https://higgsfield.ai/mcp), [HeyGen cho Claude Code](https://developers.heygen.com/mcp/claude-code)
- Bài tổng hợp: [How coding agents make videos – AutoAE](https://autoae.online/blog/how-coding-agents-make-videos-2026), [Best MCP servers for AI video – AITuber](https://aituber.app/blog/best-mcp-servers-ai-video-generation/), [Claude Code video skills – DEV Community](https://dev.to/hiy_dev/claude-code-video-skills-a-developers-practical-guide-to-all-6-options-2026-4f40)

<div align="center">

# FumiStudio-Translate 1.0

<sub>Phát triển bởi **Tragos Spathi**</sub>

**Công cụ Dịch, Xóa chữ (Redraw) & Chèn chữ (Typeset) Truyện tranh AI tất-cả-trong-một — Siêu nhẹ, 100% Portable trên Windows**

[![Studio](https://img.shields.io/badge/Studio-Tragos%20Spathi-b91c1c)](#)
[![Version](https://img.shields.io/badge/Version-1.0-blueviolet)](#)
[![Platform](https://img.shields.io/badge/Platform-Windows%2064--bit-blue)](#)
[![Built With](https://img.shields.io/badge/Built%20with-Rust%20%2B%20egui%20%2B%20ONNX-orange)](#)
[![Languages](https://img.shields.io/badge/Manga-JA%20%7C%20ZH%20%7C%20KO%20%7C%20EN%20%E2%86%92%20VI-purple)](#)
[![GPU](https://img.shields.io/badge/Acceleration-DirectML%20GPU%20%2F%20CPU-green)](#)

**Tiếng Việt** | [English](README_EN.md) | [简体中文](README_ZH.md) | [日本語](README_JA.md) | [한국어](README_KO.md)

*Lấy cảm hứng từ **BallonTranslator** & **TyperTools** — phát triển hoàn toàn bằng **Rust** để chạy gọn nhẹ ngay cả trên laptop văn phòng 8 GB RAM không card rời, không cần cài Python, PyTorch hay CUDA.*

</div>

---

## Mục lục
- [Điểm nổi bật](#điểm-nổi-bật)
- [Quy trình AI tự động (4 bước)](#quy-trình-ai-tự-động-4-bước)
- [Bộ công cụ Redraw & Chỉnh sửa ảnh kiểu Photoshop](#bộ-công-cụ-redraw--chỉnh-sửa-ảnh-kiểu-photoshop)
- [Typesetting & FX chữ chuẩn Photoshop](#typesetting--fx-chữ-chuẩn-photoshop)
- [Tối ưu riêng cho máy cấu hình yếu](#tối-ưu-riêng-cho-máy-cấu-hình-yếu)
- [Phím tắt thường dùng](#phím-tắt-thường-dùng)
- [Cấu trúc thư mục & Yêu cầu hệ thống](#cấu-trúc-thư-mục--yêu-cầu-hệ-thống)
- [Hướng dẫn sử dụng chi tiết](#hướng-dẫn-sử-dụng-chi-tiết)
- [Build từ mã nguồn](#build-từ-mã-nguồn)
- [Ghi nhận & Công nghệ sử dụng](#ghi-nhận--công-nghệ-sử-dụng)

---

## Điểm nổi bật

- **Cắm là chạy (100% Portable):** Chỉ cần mở `FumiStudio-Translate 1.0.exe` (~8.3 MB) — không cần cài Python, Conda, PyTorch hay NVIDIA CUDA. Tự động tăng tốc GPU bằng **DirectML** (NVIDIA / AMD / Intel) và tự động chạy **CPU** mượt mà trên máy không có card rời.
- **Tự động hóa trọn gói hoặc chỉnh tay chuyên sâu:** Hỗ trợ cả chế độ chạy 1-click (`▶ Chạy trang` / `▶▶ Chạy chap`) lẫn bộ công cụ vẽ, tẩy, vá hạt, chọn vùng, căn bóng thoại & chèn chữ chi tiết kiểu Photoshop.
- **Hỗ trợ Manga, Manhua (Trung), Manhwa & Webtoon dài:** Hỗ trợ `PNG`, `JPEG`, `WebP`, `BMP`; tự động cắt lát thông minh cho trang Webtoon dọc siêu dài (10.000–25.000 px) kèm chế độ cuộn **Webtoon** liền mạch.
- **Mở & Xuất linh hoạt:** Mở thư mục ảnh, ảnh lẻ, hoặc kéo-thả thẳng file nén **`.ZIP` / `.CBZ`** vào cửa sổ app; hỗ trợ xuất ảnh đã dịch / ảnh sạch (`WebP`, `PNG`, `JPG`, nén `.ZIP`/`.CBZ`), nhập/xuất file `.txt`, và **`Tìm & Thay`** toàn chap.
- **3 giao diện hiện đại:** Chuyển nhanh giữa **Tối Hiện Đại (`Slate Pro`)**, **Sáng Dịu Mắt (`Clean Light`)**, và **Tím Studio (`Midnight`)**.

---

## Quy trình AI tự động (4 bước)

Bạn có thể bật/tắt linh hoạt từng bước ngay trong menu **`Bước AI (4/4)`**:

### 1. Phát hiện chữ & Phân đoạn bóng thoại (Text & Bubble Detection)
- **Comic Text Detector (CTD — Hợp nhất cả 3 đầu ra `blk` + `det DBNet` + `seg`):**
  - Bắt chính xác cả thoại trong bóng, chữ thư pháp/viết tay tiếng Trung, chữ số và SFX nổi mà hộp YOLO đơn lẻ hay bỏ sót.
  - **Giãn mask an toàn viền bóng (`Border-Safe Dilation`):** Tự chặn vùng giãn mask trước viền đen bóng thoại để không ăn lẹm nét vẽ khung bóng.
- **Tách & phân đoạn bóng thoại AI (`bubble-seg.onnx` — `YOLO11n-seg`, 11 MB):**
  - Tinh chỉnh riêng để **tách 2 bóng thoại dính nhau** (bóng số 8, ô vuông/chữ nhật ghép) trước bước OCR để không bị trộn chữ giữa hai bóng.
  - Tự nhận diện dáng bóng (`Bóng tròn/Oval`, `Hình thoi`, `Bóng gai / Hét`, `Khung chữ nhật`), cắt bỏ đuôi bóng thoại, trích xuất biên bóng 24 tầng để căn giữa văn bản theo đúng đường cong của bóng.
  - Tự cứu nét mực chữ còn sót bên trong lòng bóng thoại trắng trước khi OCR & xóa thoại.
  - Nút **`Canh bóng`** độc lập 1-click căn lại toàn bộ khung trên trang mà không đụng ảnh sạch hay bản dịch.

### 2. Nhận diện chữ đa ngôn ngữ Offline (OCR)
Tích hợp sẵn **2 engine OCR offline** ngay trên thanh công cụ:

| Engine | Chuyên dùng cho | Đặc điểm |
| :--- | :--- | :--- |
| **★ Manga-OCR (Nhật)** | Manga tiếng Nhật | Bản ONNX INT8 (~111 MB, chạy CPU 0 VRAM). Đọc rất chuẩn chữ dọc, furigana nhỏ và font manga Nhật. |
| **⚡ MIT48px (Đa ngữ)** | Trung / Anh / Hàn / Nhật | Nhanh, đa ngôn ngữ. Khi chọn ngôn ngữ nguồn `中文 (Trung)` / `English` / `한국어 (Hàn)`, app **tự động chuyển sang MIT48px** để đọc chuẩn nhất. |

### 3. Dịch thuật (Translation)
- **None (Chỉ OCR & Xóa thoại) + Gemini Web Clipboard Auto-Watch:** Copy danh sách thoại đánh số sang Gemini Web rồi copy bản dịch trả về — app tự nhận diện từ clipboard và điền thẳng vào từng bóng thoại.
- **Google Translate:** Dịch nhanh miễn phí, không cần API key.
- **Gemini API & OpenAI / DeepSeek / Ollama:** Dịch ngữ cảnh nhớ nhiều trang trước (`history_pages`), hỗ trợ **Từ điển tên riêng (Glossary)** định dạng `từ_gốc->từ_dịch` và **Custom Prompt**.

### 4. Xóa chữ & Vẽ lại nền tranh (Smart Inpainting / Redraw)
Hỗ trợ **3 engine xóa thoại** đổi nhanh trên thanh công cụ:
- **★ LaMa Manga (FP32):** Chạy độ phân giải gốc 1:1 (tối đa `768px`) trên CPU (`0 VRAM`), tái tạo nét vẽ manga, tóc, quần áo và SFX sắc nét.
- **AOT (GPU DirectML):** Siêu tốc trên card rời cho các chap dài.
- **PatchMatch (Content-Aware Fill thuần Rust):** Không cần model AI, vá mảng nền/họa tiết nhanh kiểu Photoshop.

**Các cơ chế thông minh tích hợp sẵn:**
- **Nhận diện nền đồng màu 2 vòng BFS:** Làm sạch bóng thoại trắng/đen/gradient trong `< 1 ms`, đồng thời **chặn tô trắng nhầm** trên chữ SFX viền trắng, nét mực đen trắng hoặc screentone (đưa thẳng sang AI redraw).
- **Tự hút viền trắng quanh chữ SFX nổi:** Tự động gom viền trắng quanh chữ nổi trên nền tranh xám/màu/tóc đen vào mask để AI vẽ lại nền tranh thật thay vì đổ cục trắng (có 2 lớp khóa bảo vệ bóng thoại trắng nhỏ).
- **Tái tạo họa tiết lặp 2D:** Tự phát hiện và dựng lại chính xác nền bóng có họa tiết lặp (chấm bi, sọc chéo, trái tim…) ngay cả trên nền chuyển sắc gradient.
- **Khớp sáng & tông màu không mối nối (`Poisson Seamless` + làm mềm biên `4px`):** Triệt tiêu hoàn toàn vết khung hình chữ nhật khi redraw trên nền xám mịn hoặc giấy tông ấm/sepia, kèm cơ chế chống lộ bóng chữ ở mép.

---

## Bộ công cụ Redraw & Chỉnh sửa ảnh kiểu Photoshop

Toàn bộ công cụ nằm gọn trên thanh công cụ bên trái với 4 chế độ xem tức thì (**`1-Gốc`** · **`2-Sạch`** · **`3-Dịch`** · **`4-Mask`**) và giữ **`Space`** để soi ảnh gốc bất cứ lúc nào:

| Công cụ | Phím tắt | Chức năng chính |
| :--- | :---: | :--- |
| **Di chuyển (Pan)** | — | Kéo xem trang, cuộn phóng to/thu nhỏ; double-click khung thoại để nhập bản dịch. |
| **Chỉnh chữ & Khung** | `T` | Kéo chuyển vị trí, đổi kích thước, xoay khung (giữ `Shift` xoay bước `15°`), `Ctrl+Click` hoặc bật `☑ Chọn nhiều ô` để đổi font/kiểu hàng loạt. |
| **Vẽ khung mới** | — | Kéo tạo khung thoại thủ công mới và bấm `Dịch khung` lẻ. |
| **Cọ xóa thông minh** | `J` | 3 chế độ: **Spot Healing** (vá tức thì + tùy chọn `Giữ hạt gốc` theo tần số WebP/JPEG), **Source Healing** (`Alt+Click` chọn vùng nguồn, ghép vân & cân sáng Poisson), và **Redraw AI**. Chuột phải kéo để khôi phục ảnh gốc. |
| **Khung xóa AI** | — | Kéo hình chữ nhật vùng cần AI redraw trực tiếp (chuột phải kéo để hoàn ảnh gốc vùng đó). |
| **Khoanh vùng Lasso** | `L` | Khoanh tự do → `✦ Redraw AI`, kéo mảng bên trong để **Copy & Dán mượt viền**, `Đổ màu`, `Đổ Pattern`. |
| **Đũa thần (Magic Wand)** | `W` | Chọn nhanh lòng bóng thoại (`Shift+Click` chọn thêm bóng), chỉnh trực quan **`Tolerance (0–180)`** và **`Sát viền (-15..+15px)`**, `Gồm chữ trong bóng`, `◻ Xóa trắng (Del)`, `Tô màu nền`, `✦ Redraw AI`, và **`⊞ Align thoại`** kiểu TyperTools. |
| **Tẩy trắng / Cọ màu** | `E` / `B` | Tẩy nhanh bóng thoại hoặc tô màu tùy chỉnh (chỉnh độ mờ & độ cứng cọ). |
| **Clone Stamp** | `S` | Nhân bản vùng tranh/họa tiết thủ công giống Photoshop. |
| **Đổ Pattern / Screentone** | — | Đổ nền lưới hạt/sọc/chấm bi có hỗ trợ lấy mẫu trực tiếp từ tranh & chuyển sắc gradient. |
| **Cọ làm mờ (Blur)** | — | Làm mịn cục bộ các vùng chuyển sắc trên tranh. |
| **Vẽ đường thẳng / Cong** | — | Vẽ lại khung tranh, đường nét đen hoặc đường cong Bezier (có vuốt nhọn đầu nét). |
| **Hút màu (Eyedropper)** | `I` | Hút màu trực tiếp trên trang để dùng cho cọ, màu chữ, màu viền hoặc Outer Glow. |

---

## Typesetting & FX chữ chuẩn Photoshop

Tất cả điều khiển nằm tại tab **`Font & Kiểu`**:

- **Quản lý Font & Preset tiện lợi:**
  - Tự động quét font Windows + thư mục `fonts/` theo đúng tên hiển thị thật của font TTF/OTF/TTC.
  - Hỗ trợ `+ Thêm Font`, tìm nhanh font, **ghim font yêu thích 1-click**, và hệ thống **Preset nhanh** (`Thoại`, `Suy Nghĩ`, `Rên la`, `Hét lớn`, `SFX`, `Kể Chuyện` + lưu thêm Preset riêng).
  - Tách bạch phạm vi áp dụng: **`Chỉ trang này (#N)`** (mặc định, không làm dính các trang khác), **`Cả chap`**, hoặc chỉ áp dụng lên 1 / nhiều khung đang chọn.
- **Bố cục chữ thông minh (Contour-Aware DP & TyperTools Align):**
  - Tự chia dòng ôm đúng đường cong của bóng tròn, oval, hình thoi, bóng gai; chống rơi 1 từ đơn lẻ ở dòng cuối.
  - `Auto-fit` chỉ co chữ vừa bóng mà không tự phồng to chạm viền; hỗ trợ nút **`⊞ Align (Wand)`** (`Ctrl+Shift+A`) tự cắt đuôi bóng & căn giữa như TyperTools.
  - Tự động hỗ trợ ký hiệu đặc biệt (`♥`, `♡`, `♪`, `★`) bằng font dự phòng — không bị ô vuông `☐`.
- **Kiểu chữ & Xoay siêu nét:**
  - Hỗ trợ **`B` (In đậm — Faux Bold)**, **`I` (In nghiêng 14° — Faux Italic)**, **`TT` (VIẾT HOA)**, **Chữ dọc (Nhật/Trung)**, và xoay chữ mượt sắc nét bằng **`2× SSAA`** (không mờ, không ám viền tối).
  - Khi phóng to **`≥ 200%`**, canvas tự chuyển lọc điểm ảnh `Nearest` giúp soi chữ sắc nét giống Photoshop.
- **Bộ 3 FX chữ chuẩn Photoshop (chỉ nở ra ngoài, không bao giờ bóp nhỏ chữ):**
  1. **Viền ngoài (`Stroke`, `0–20px`):** Subpixel Exact 2D EDT siêu nét, bo tròn mượt ở mọi độ dày.
  2. **Phát sáng / Nền chữ (`Outer Glow`):** Màu nền + **`Kích thước (0–30px)`** + **`Độ lan cứng (Spread 0–100%)`**.
  3. **Đổ bóng (`Drop Shadow`):** Màu bóng + **`Độ mờ (Blur 0–20px)`** + **`Lệch X / Y (-20..20px)`**.

---

## Tối ưu riêng cho máy cấu hình yếu

FumiStudio-Translate 1.0 được thiết kế để chạy ổn định trên máy phổ thông (RAM 8 GB, chỉ có CPU, không cần card rời):
- **Tự động xả RAM AI:** Khi không dùng AI sau `N` phút (mặc định 1 phút), app tự giải phóng model khỏi RAM/VRAM và tự nạp lại khi cần (tùy chọn từng model trong Cài đặt).
- **Chống đơ Windows:** Các model chạy CPU (LaMa Manga, Manga-OCR) tự giới hạn số luồng hợp lý để giữ máy mượt.
- **Gọn nhẹ & an toàn dữ liệu:** File chạy chỉ ~`8.3 MB`, toàn bộ bộ model ~`630 MB`; hỗ trợ **Auto-save** kèm sao lưu chống hỏng dự án (Atomic Save `.bak`), khôi phục phiên làm việc sau sự cố và công cụ hỗ trợ thêm ngoại lệ Windows Defender.

---

## Phím tắt thường dùng

| Phím tắt | Tác dụng |
| :--- | :--- |
| `T` / `J` / `L` / `W` / `E` / `B` / `S` / `I` | Chuyển nhanh công cụ (Chữ / Cọ xóa / Lasso / Đũa thần / Tẩy / Cọ màu / Clone / Hút màu) |
| `Space` (giữ) | Soi nhanh ảnh gốc |
| `A` / `D` hoặc `←` / `→` | Chuyển trang trước / trang sau |
| `Ctrl + Z` | Hoàn tác (Undo) |
| `Ctrl + S` | Lưu dự án (`project.fumi.json` + ảnh sạch `.fumi_clean`) |
| `Ctrl + Shift + A` | Căn giữa & ôm dáng bóng thoại bằng Đũa thần (`Align`) |
| `Ctrl + Click` (vào khung thoại) | Chọn thêm / bỏ chọn nhiều khung thoại cùng lúc |
| `Double-click` (vào khung thoại) | Nhảy thẳng vào ô nhập `Bản dịch` của khung đó |
| `Del` | Xóa khung thoại đang chọn, hoặc xóa trắng vùng chọn Đũa thần |
| `Esc` | Bỏ chọn vùng Lasso / Đũa thần |
| `F11` | Bật / tắt chế độ toàn màn hình |

---

## Cấu trúc thư mục & Yêu cầu hệ thống

**Yêu cầu tối thiểu:**
- Hệ điều hành: Windows 10 / 11 (64-bit)
- RAM: 8 GB trở lên (khuyên dùng 16 GB nếu mở chap dài độ phân giải cao)
- GPU: Không bắt buộc (có card rời hỗ trợ DirectX 12 / DirectML sẽ chạy nhanh hơn)

**Cấu trúc thư mục Portable:**
```text
FumiStudio/
├── FumiStudio-Translate 1.0.exe              # File chạy chính (Rust + egui)
├── onnxruntime.dll             # Thư viện chạy AI ONNX Runtime (DirectML + CPU)
├── config.json                 # Cấu hình người dùng, font ghim, preset kiểu chữ
├── fonts/                      # Thư mục lưu font chữ riêng (tự nạp & ghim ★)
└── models/
    ├── comictextdetector.onnx  # Quét vùng chữ & mask văn bản (CTD 3-head)
    ├── bubble-seg.onnx         # Phân đoạn & tách bóng thoại (YOLO11n-seg)
    ├── mit48pxctc_ocr.onnx     # OCR đa ngôn ngữ (EN / ZH / JA / KO)
    ├── alphabet-all-v5.txt     # Bộ ký tự cho MIT48px OCR
    ├── manga-ocr/              # OCR chuyên Manga Nhật (INT8 ONNX offline)
    │   ├── encoder.onnx
    │   ├── decoder.onnx
    │   └── vocab.txt
    ├── lama-manga.onnx         # AI Redraw nét vẽ manga chất lượng cao (FP32)
    └── aot.onnx                # AI Redraw tốc độ cao trên GPU DirectML
```

---

## Hướng dẫn sử dụng chi tiết

### 1. Mở truyện & chạy tự động 1-click
1. Mở **`FumiStudio-Translate 1.0.exe`**.
2. Nạp truyện bằng 1 trong 3 cách: bấm **`Mở thư mục`**, **`Mở ảnh`**, **`Mở ZIP/CBZ`** hoặc **kéo-thả thẳng** thư mục / file `.zip` / `.cbz` vào cửa sổ app.
3. Chọn cấu hình trên thanh công cụ trên cùng:
   - **Ngôn ngữ nguồn → Đích:**
     - Truyện Nhật: chọn **`日本語 (Nhật)`** → app tự chuyển OCR sang **`★ Manga-OCR (Nhật)`**.
     - Truyện Trung / Hàn / Anh: chọn **`中文 (Trung)`** / **`한국어 (Hàn)`** / **`English`** → app tự chuyển OCR sang **`⚡ MIT48px (Đa ngữ)`**.
   - **Engine Redraw:**
     - **`★ LaMa Manga (FP32)`** *(khuyên dùng)*: tái tạo nét vẽ manga, tóc, SFX đẹp nhất (chạy CPU, 0 VRAM).
     - **`AOT (GPU)`**: chạy rất nhanh bằng DirectML GPU cho chap dài.
     - **`PatchMatch`**: siêu nhẹ cho máy yếu không cần chạy neural AI.
   - **Bật/tắt bước chạy:** mở **`Bước AI (4/4)`** nếu bạn chỉ muốn quét khung & xóa thoại (tắt Dịch) hoặc chỉ muốn OCR lại.
4. Bấm **`▶ Chạy trang`** (chạy trang đang mở) hoặc **`▶▶ Chạy chap`** (chạy tự động cả chap / khoảng trang).

### 2. Dịch thuật (API tự động hoặc Gemini Web miễn phí)
- **Cách A — Dùng Gemini Web miễn phí (Clipboard Auto-Watch):**
  1. Chọn engine dịch = **`None (Chỉ OCR & Xóa thoại)`** rồi chạy quét trang/chap.
  2. Vào tab **`Thoại & Dịch`** (bên phải), copy danh sách thoại đã đánh số (có kèm nút mở nhanh Gemini Web trong Cài đặt).
  3. Dán sang **Gemini Web** yêu cầu dịch giữ nguyên số thứ tự, sau đó **Copy** câu trả lời.
  4. Quay lại FumiStudio — app tự bắt clipboard và **điền thẳng bản dịch vào đúng từng bóng thoại**.
- **Cách B — Dịch tự động qua API:**
  1. Chọn **`Google Translate`** (miễn phí, không cần key), hoặc **`Gemini API`** / **`OpenAI / DeepSeek / Ollama`**.
  2. Vào **`⚙ Cài đặt → Dịch thuật`** để nhập API Key, bật nhớ ngữ cảnh các trang trước, thêm **Từ điển tên riêng (Glossary)** theo dạng `từ_gốc->từ_dịch` và tùy chỉnh Prompt văn phong.

### 3. Redraw / Dọn chữ thủ công cho các vùng khó
Giữ phím **`Space`** bất kỳ lúc nào để soi ảnh gốc; bấm **`Ctrl+Z`** để hoàn tác; kéo **Chuột phải** bằng `Cọ J` hoặc `Khung xóa AI` để khôi phục ảnh gốc đúng vùng lỡ xóa nhầm:
- **Xóa nhanh bóng thoại trắng/màu:** Chọn **Đũa thần (`W`)** → click vào nền bóng thoại (`Shift+Click` chọn thêm nhiều bóng) → kéo thanh **`Tolerance`** và **`Sát viền (-15..+15px)`** cho ôm gọn viền đen → bấm **`Del`** (`◻ Xóa trắng`) hoặc **`✦ Redraw AI`**.
- **Xóa chữ/vết lem trên nền xám, da, nền chuyển sắc:** Chọn **Cọ xóa thông minh (`J`)**:
  - **`Spot Healing`**: tô trực tiếp lên chữ (bật **`Giữ hạt gốc`** để tự cấy lại hạt nén WebP/JPEG không bị bệt mịn).
  - **`Source Healing`**: giữ **`Alt+Click`** vào vùng nền sạch gần đó để lấy vân rồi tô đè lên chữ (tự cân sáng & màu theo vùng đích).
  - **`Redraw AI`**: tô vùng mask tự do rồi để AI LaMa/AOT vẽ lại.
- **Xóa SFX khó đè lên nét vẽ:** Chọn **`Khung xóa AI`** (kéo hình chữ nhật) hoặc **`Lasso (L)`** (khoanh tự do) → bấm **`✦ Redraw AI`**. Với `Lasso`, bạn còn có thể **kéo trực tiếp bên trong vùng khoanh** để Copy & Dán mảng tranh sạch sang vị trí khác.
- **Vá nền có họa tiết / vẽ lại nét:** Dùng **`Đổ Pattern / Screentone`**, **`Clone Stamp (S)`**, hoặc **`Vẽ đường thẳng / Cong Bezier`** để nối lại khung tranh & nét mực.

### 4. Sửa bản dịch, Căn bóng & Chèn chữ (Typeset)
1. **Sửa nhanh lời thoại:** **Double-click** vào bất kỳ khung thoại nào trên trang để nhảy thẳng vào ô nhập **`Bản dịch`** bên phải.
2. **Căn giữa ôm dáng bóng thoại (kiểu TyperTools):**
   - Chọn 1 khung → bấm **`Ctrl+Shift+A`** (hoặc nút **`⊞ Align (Wand)`** trong tab `Font & Kiểu`) để tự bỏ đuôi bóng thoại và căn chính giữa theo đúng biên bóng.
   - Hoặc bấm **`Canh bóng`** trên thanh trên cùng để AI căn lại toàn bộ khung trên trang.
3. **Đổi Font, cỡ chữ & chọn nhiều khung:**
   - Vào tab **`Font & Kiểu`**: mặc định phạm vi áp dụng là **`Chỉ trang này (#N)`** nên **không làm thay đổi các trang khác** (chỉ chuyển sang `Cả chap` khi bạn muốn đổi đồng bộ toàn tập).
   - Muốn đổi nhanh nhiều ô cùng lúc: giữ **`Ctrl+Click`** chọn nhiều khung trên tranh (hoặc bật **`☑ Chọn nhiều ô`**) → bấm chọn **Preset nhanh** hoặc **Font đã ghim** 1-click → bấm **`× Bỏ chọn tất cả`** khi xong.
4. **Chỉnh kiểu chữ & FX chuẩn Photoshop:**
   - Bật nhanh **`B`** (In đậm), **`I`** (In nghiêng), **`TT`** (VIẾT HOA), **`Chữ dọc`**, hoặc kéo tay cầm xoay phía trên khung (giữ **`Shift`** xoay bước `15°`).
   - Để chữ nổi sắc nét trên nền tranh: kéo **`Viền ngoài (Stroke: 0–20px)`**, bật thêm **`Phát sáng / Nền chữ (Outer Glow)`** *(gợi ý `Size: 6–12px`, `Spread: 40–60%`)* hoặc **`Đổ bóng (Drop Shadow)`** — chữ giữ nguyên kích thước, không bao giờ bị bóp nhỏ.

### 5. Lưu dự án, Tìm & Thay thế, Xuất thành phẩm
- **Lưu dự án:** Bấm **`Ctrl+S`** (hoặc dùng `Auto-save` tự động mỗi 60 giây). Dự án lưu thành `project.fumi.json` + ảnh sạch trong `.fumi_clean` — lần sau mở lại thư mục là làm tiếp ngay.
- **Sửa tên nhân vật / xưng hô hàng loạt:** Bấm **`Tìm & Thay`** trên thanh trên để thay nhanh trên bản gốc, bản dịch hoặc cả hai xuyên suốt cả chap.
- **Xuất ảnh:** Vào tab **`Xuất file`** → chọn định dạng (**`WebP`**, **`PNG`**, **`JPG`** hoặc đóng gói **`.ZIP`/`.CBZ`**), chọn xuất **Ảnh đã dịch** hoặc **Ảnh sạch**, chọn phạm vi (trang hiện tại / đã dịch / cả chap) rồi bấm xuất.

### 6. Xử lý nhanh vài tình huống thường gặp
- **Chữ Trung bị OCR ra tiếng Nhật:** Kiểm tra thanh trên đã chọn nguồn **`中文 (Trung)`** (hoặc OCR = **`⚡ MIT48px (Đa ngữ)`**) chưa; `Manga-OCR` chỉ đọc tiếng Nhật.
- **Click Đũa thần (`W`) bị tràn ra ngoài nền:** Viền bóng thoại bị hở nét — hãy giảm **`Tolerance`** hoặc chuyển sang khoanh bằng **`Lasso (L)`**.
- **Máy yếu 8 GB RAM mở chap dài:** Vào **`⚙ Cài đặt → Bộ nhớ`** bật **Tự xả RAM AI sau 1 phút**, và chuyển engine Redraw sang **`PatchMatch`** hoặc **`AOT`** nếu muốn chạy nhanh hơn.

---

## Build từ mã nguồn

Yêu cầu toolchain Rust (`x86_64-pc-windows-msvc` hoặc `x86_64-pc-windows-gnullvm`):

```powershell
# Chạy kiểm thử nhanh (unit tests)
cargo test --release

# Build bản phát hành (release)
cargo build --release
```

Đặt file thực thi `FumiStudio-Translate 1.0.exe` cùng `onnxruntime.dll` và thư mục `models/` ở cùng thư mục gốc để chạy portable.

---

## Ghi nhận & Công nghệ sử dụng

FumiStudio-Translate 1.0 được viết bằng **Rust** (`eframe`/`egui 0.31`, `ort 2.0`, `image 0.25`, `ab_glyph`, `zip`) và sử dụng các mô hình AI mã nguồn mở từ cộng đồng dịch truyện tranh:
- **Comic Text Detector** (`dmMaze/comic-text-detector`)
- **Manga Image Translator — MIT48px OCR, AOT & LaMa Manga** (`zyddnys/manga-image-translator`)
- **Manga-OCR** (`kha-white/manga-ocr`, bản ONNX INT8)
- **YOLO11-seg Speech Bubble Segmentation** (tinh chỉnh từ bộ dữ liệu Manga109 & bóng thoại ghép)
- Lấy cảm hứng từ **BallonTranslator** và **TyperTools**

---

<div align="center">

**© 2026 Tragos Spathi** — Developed by **Tragos Spathi**

</div>

# Hướng dẫn đóng góp tư liệu

Tài liệu này dành cho speaker vừa trình bày xong một buổi tech-sharing và cần đưa tư liệu (slide, notebook, link) lên repo. Nếu bạn chưa dùng git bao giờ thì không sao: mục [Làm toàn bộ trên web GitHub](#6-làm-toàn-bộ-trên-web-github) hướng dẫn từng bước, chỉ cần trình duyệt.

**Tóm tắt nhanh:** trong vòng **3 ngày** sau buổi chia sẻ, tạo branch → thêm thư mục buổi (README + slides.pdf) → thêm 1 dòng vào mục lục → mở Pull Request (PR) → chờ trưởng mảng duyệt.

## Mục lục

1. [Quy ước tên thư mục](#1-quy-ước-tên-thư-mục)
2. [Thư mục buổi gồm những gì](#2-thư-mục-buổi-gồm-những-gì)
3. [Quy trình đóng góp](#3-quy-trình-đóng-góp)
4. [Quy ước commit message](#4-quy-ước-commit-message)
5. [Sửa nội dung đã merge](#5-sửa-nội-dung-đã-merge)
6. [Làm toàn bộ trên web GitHub](#6-làm-toàn-bộ-trên-web-github)
7. [Luật dung lượng](#7-luật-dung-lượng)
8. [Bảo mật và thông tin cá nhân](#8-bảo-mật-và-thông-tin-cá-nhân)

---

## 1. Quy ước tên thư mục

Mỗi buổi có một thư mục riêng trong `sessions/`, đặt tên theo dạng:

```
sessions/YYYY-MM-DD_slug
```

- `YYYY-MM-DD` là **ngày diễn ra buổi** theo chuẩn ISO (năm-tháng-ngày, có số 0 ở đầu). Ngày đứng đầu để các thư mục tự sắp xếp theo thời gian. **Không** đánh số buổi (buổi 1, buổi 2...).
- Giữa ngày và slug là dấu gạch dưới `_`.
- `slug` là tên ngắn của chủ đề:
  - viết thường, **không dấu**;
  - các từ nối với nhau bằng dấu gạch ngang `-`;
  - dài 2–5 từ.

| Đúng ✅ | Sai ❌ | Lý do sai |
|---|---|---|
| `sessions/2026-12-08_sklearn-pipeline` | `sessions/08-12-2026_sklearn-pipeline` | Ngày không theo dạng `YYYY-MM-DD` |
| `sessions/2026-12-15_intro-to-rag` | `sessions/2026-12-15_Intro To RAG` | Có chữ hoa và khoảng trắng |
| `sessions/2027-01-05_xu-ly-anh-co-ban` | `sessions/2027-01-05_xử-lý-ảnh` | Có tiếng Việt có dấu |
| `sessions/2027-01-12_llm-fine-tuning` | `sessions/buoi-5_llm` | Đánh số buổi, thiếu ngày |

> ⚠️ Quy tắc **không dấu, không khoảng trắng** áp dụng cho **mọi tên file và thư mục** trong repo (ví dụ `slides.pdf`, `notebooks/eda.ipynb`), không chỉ tên thư mục buổi. Nội dung bên trong file thì viết tiếng Việt có dấu bình thường.

## 2. Thư mục buổi gồm những gì

```
sessions/2026-12-08_sklearn-pipeline/
├── README.md        # BẮT BUỘC: copy từ templates/session/README.md rồi điền
├── slides.pdf       # BẮT BUỘC: slide bản PDF, đặt đúng tên này
├── notebooks/       # tuỳ chọn: notebook, code demo
│   └── demo.ipynb
└── assets/          # tuỳ chọn: ảnh nhỏ dùng trong README
    └── pipeline.png
```

- **`README.md`** (bắt buộc): copy nội dung từ [`templates/session/README.md`](templates/session/README.md) rồi thay các chỗ `<...>` bằng thông tin của buổi.
- **`slides.pdf`** (bắt buộc): xuất slide ra PDF và đặt tên đúng là `slides.pdf`. Link bản gốc (Google Slides/Canva) ghi trong README của buổi.
- **`notebooks/`** (tuỳ chọn): notebook hoặc code demo. Xem [luật dung lượng](#7-luật-dung-lượng) trước khi thêm.
- **`assets/`** (tuỳ chọn): ảnh nhỏ (sơ đồ, ảnh chụp màn hình) để chèn vào README.

## 3. Quy trình đóng góp

Làm trong vòng **3 ngày** sau buổi chia sẻ.

1. **Tạo branch** tên `session/YYYY-MM-DD-slug`, ví dụ `session/2026-12-08-sklearn-pipeline`.
   (Lưu ý: tên branch dùng dấu `/` sau `session` và dấu `-` giữa ngày và slug, khác tên thư mục dùng `_`.)
2. **Tạo thư mục buổi** trong `sessions/`, điền `README.md` và thêm `slides.pdf`.
3. **Thêm 1 dòng vào bảng mục lục** ở [README.md](README.md) gốc của repo, ở cuối bảng. Ví dụ:

   ```markdown
   | 2026-12-08 | Xây dựng pipeline với scikit-learn | Nguyễn Văn A | [xem](sessions/2026-12-08_sklearn-pipeline) |
   ```

   Cột **Tư liệu** là link tương đối tới thư mục buổi (bắt đầu bằng `sessions/`, không phải link đầy đủ `https://...`).
4. **Mở Pull Request** vào branch `main`. Trước khi bấm tạo, tự rà từng mục trong checklist của PR (checklist tự hiện ra trong ô mô tả) và đánh dấu `[x]`. Trưởng mảng sẽ **tự động** được gán review, bạn không cần tag ai.
5. **Nếu được yêu cầu sửa:** sửa tiếp trên **chính branch đó**. PR sẽ tự cập nhật. **Không** mở PR mới.
6. **Trưởng mảng approve và merge.** Sau khi PR được merge, bạn mở [Google Sheet lịch tech-sharing](https://docs.google.com/spreadsheets/d/1cupoNGoKXo532H5ahhQMm2707hlcfkiiYKKATnFzyUw/edit?usp=sharing) và dán link thư mục buổi vào cột **"Link tư liệu"**. Link có dạng:

   ```
   https://github.com/HUST-GDSC/tech-sharing-data-ai/tree/main/sessions/2026-12-08_sklearn-pipeline
   ```

## 4. Quy ước commit message

Mỗi commit message viết theo dạng:

```
YYYY-MM-DD: <việc đã làm>
```

Trong đó `YYYY-MM-DD` là **ngày của buổi chia sẻ** mà commit này thuộc về. Ví dụ:

```
2026-12-08: Thêm README và slide buổi sklearn pipeline
2026-12-08: Thêm dòng mục lục
2026-12-08: Xoá file video quá dung lượng
```

Tiêu đề PR cũng nên theo dạng này, ví dụ `2026-12-08: Thêm tư liệu buổi sklearn pipeline`. Repo dùng squash merge nên khi merge, toàn bộ PR sẽ gộp thành 1 commit trên `main`, và tiêu đề PR thường được dùng làm commit message của commit đó.

## 5. Sửa nội dung đã merge

Muốn sửa gì sau khi đã merge (sai chính tả, thêm link ghi hình, cập nhật slide...) thì **cũng mở PR** theo đúng quy trình ở mục 3: tạo branch mới, sửa, mở PR, chờ duyệt. Không có ngoại lệ, kể cả sửa 1 chữ. Branch `main` được bảo vệ nên không ai đẩy thẳng lên đó được.

## 6. Làm toàn bộ trên web GitHub

Phần này dành cho bạn chưa quen git CLI. Mọi thao tác đều làm trên trình duyệt tại <https://github.com/HUST-GDSC/tech-sharing-data-ai>. Ví dụ dưới dùng buổi ngày `2026-12-08`, slug `sklearn-pipeline`; bạn thay bằng ngày và slug của mình.

### Bước 0: Chuẩn bị trên máy

- Xuất slide ra PDF, **đổi tên file thành `slides.pdf`**.
- Nếu có notebook: mở notebook, chọn **Edit → Clear all outputs** (Colab) hoặc **Edit → Clear Outputs of All Cells** (Jupyter), lưu lại, rồi kiểm tra file dưới 5 MB. Đặt notebook trong một thư mục tên `notebooks` trên máy.
- Nếu có ảnh cho README: đặt vào một thư mục tên `assets` trên máy.

### Bước 1: Tạo branch

1. Vào trang chính của repo.
2. Bấm nút chọn branch ở góc trên bên trái danh sách file (đang ghi `main`).
3. Gõ tên branch mới: `session/2026-12-08-sklearn-pipeline`.
4. Bấm **Create branch: session/2026-12-08-sklearn-pipeline from main**.

Sau bước này, nút chọn branch phải hiển thị tên branch của bạn. **Từ giờ mọi thao tác đều làm trên branch này**, luôn kiểm tra nút chọn branch trước khi sửa gì.

### Bước 2: Tạo README của buổi

1. Mở file [`templates/session/README.md`](templates/session/README.md), bấm biểu tượng **Copy raw file** (hai ô vuông chồng nhau, góc trên bên phải nội dung file) để copy nội dung.
2. Quay lại trang chính của repo (vẫn đang ở branch của bạn), bấm **Add file → Create new file**.
3. Ở ô tên file, gõ: `sessions/2026-12-08_sklearn-pipeline/README.md`.
   Mỗi khi gõ dấu `/`, GitHub tự biến phần phía trước thành thư mục, nên thư mục buổi được tạo luôn.
4. Dán nội dung template vào ô soạn thảo, thay các chỗ `<...>` bằng thông tin buổi của bạn. Có thể bấm tab **Preview** để xem trước.
5. Bấm **Commit changes...**. Trong hộp thoại:
   - Commit message: `2026-12-08: Thêm README buổi sklearn pipeline`
   - Chọn **Commit directly to the `session/2026-12-08-sklearn-pipeline` branch**.
   - Bấm **Commit changes**.

### Bước 3: Upload slide (và notebook, ảnh nếu có)

1. Mở thư mục `sessions/2026-12-08_sklearn-pipeline/` vừa tạo (vẫn trên branch của bạn).
2. Bấm **Add file → Upload files**.
3. Kéo thả `slides.pdf` vào. Nếu có notebook hay ảnh, kéo thả **cả thư mục** `notebooks` và `assets` từ máy vào cùng lúc, GitHub sẽ giữ nguyên cấu trúc thư mục.
4. Commit message: `2026-12-08: Thêm slide buổi sklearn pipeline`, chọn **Commit directly to the ... branch**, bấm **Commit changes**.

> Trình duyệt chỉ cho upload file tối đa 25 MiB, nhưng luật của repo chặt hơn: **mỗi file tối đa 20 MB**. Xem [mục 7](#7-luật-dung-lượng).

### Bước 4: Thêm dòng vào mục lục

1. Quay về trang chính repo (vẫn trên branch của bạn), mở file `README.md` ở thư mục gốc.
2. Bấm biểu tượng **bút chì** (Edit this file).
3. Thêm 1 dòng vào cuối bảng **Mục lục các buổi**, ví dụ:

   ```markdown
   | 2026-12-08 | Xây dựng pipeline với scikit-learn | Nguyễn Văn A | [xem](sessions/2026-12-08_sklearn-pipeline) |
   ```

4. Bấm **Commit changes...**, message `2026-12-08: Thêm dòng mục lục`, chọn **Commit directly to the ... branch**, bấm **Commit changes**.

### Bước 5: Mở Pull Request

1. Vào tab **Pull requests** của repo. Thường sẽ có một dải màu vàng báo branch của bạn vừa có thay đổi, kèm nút **Compare & pull request**: bấm vào đó.
   Nếu không thấy, bấm **New pull request**, chọn `base: main` và `compare: session/2026-12-08-sklearn-pipeline`.
2. Đặt tiêu đề, ví dụ `2026-12-08: Thêm tư liệu buổi sklearn pipeline`.
3. Ô mô tả đã có sẵn checklist. Điền thông tin buổi, tự rà từng mục, đánh dấu bằng cách đổi `[ ]` thành `[x]`.
4. Bấm **Create pull request**.

Trưởng mảng sẽ được tự động gán review. Bạn sẽ nhận thông báo qua email/GitHub khi có nhận xét.

Sau khi mở PR, một bước kiểm tra tự động tên **Kiểm tra dung lượng file** sẽ chạy. Nếu nó báo đỏ ❌, bấm vào **Details** để xem file nào quá 20 MB, rồi xử lý theo [mục 7](#7-luật-dung-lượng).

### Bước 6: Sửa theo nhận xét

- **Sửa file có sẵn:** chuyển sang branch của bạn, mở file, bấm bút chì, sửa, commit thẳng vào branch đó.
- **Xoá file:** mở file trên branch của bạn, bấm nút **...** ở góc trên bên phải → **Delete file**, commit thẳng vào branch đó.
- **Thêm file:** dùng **Add file → Upload files** như bước 3.

Mọi commit mới trên branch sẽ tự xuất hiện trong PR đang mở. **Không mở PR mới.** Sửa xong, để lại một comment trong PR báo đã sửa.

### Bước 7: Sau khi merge

Dán link thư mục buổi vào cột **"Link tư liệu"** trên [Google Sheet](https://docs.google.com/spreadsheets/d/1cupoNGoKXo532H5ahhQMm2707hlcfkiiYKKATnFzyUw/edit?usp=sharing) (xem [mục 3](#3-quy-trình-đóng-góp), bước 6). Branch của bạn sẽ được tự động xoá sau khi merge, đó là bình thường.

## 7. Luật dung lượng

Repo **không** chặn file bằng `.gitignore`. Thay vào đó, PR có file không hợp lệ sẽ được yêu cầu sửa trước khi merge.

- **Mỗi file tối đa 20 MB.** Mốc này thấp hơn giới hạn 25 MiB khi upload qua trình duyệt. Git cảnh báo file trên 50 MiB và chặn hẳn file trên 100 MiB.
- **Slide chỉ commit bản PDF** (`slides.pdf`). Bản gốc thì để link trong README, **không** commit `.pptx` hay `.key`.
- **Notebook:** xoá output nặng (ảnh, bảng lớn, log dài) trước khi commit. Mỗi notebook phải **dưới 5 MB**.
- **Không commit video, dataset, model checkpoint.** Upload lên [Drive của mảng](https://drive.google.com/drive/folders/1AANe99E8UFDDh19ardhEB_Vt4hlqd_E7) hoặc YouTube (chế độ unlisted), rồi để link trong README của buổi.
- **Không dùng Git LFS.**
- **Lỡ push file nặng?** Không cần hoảng. Chỉ cần xoá file đó bằng một commit tiếp theo trên **cùng branch** (xem [bước 6](#bước-6-sửa-theo-nhận-xét)). Repo dùng squash merge, nên `main` chỉ nhận trạng thái cuối cùng của PR, file đã xoá sẽ không vào lịch sử của `main` và repo không bị phình.

## 8. Bảo mật và thông tin cá nhân

**Không** commit:

- API key, token, mật khẩu (kể cả nằm trong code hay trong output của notebook);
- file `.env` hoặc file cấu hình chứa thông tin bí mật;
- thông tin cá nhân: số điện thoại, email cá nhân, MSSV, CCCD... của bạn hay của người khác, kể cả khi nằm trong dataset mẫu hay ảnh chụp màn hình.

Trong notebook, đọc key từ biến môi trường hoặc dùng **Secrets** của Colab, đừng gõ thẳng key vào code. Nếu lỡ commit key, hãy **thu hồi (revoke) key đó ngay** ở trang của nhà cung cấp rồi báo trưởng mảng. Chỉ xoá file thôi là chưa đủ, vì key đã lộ ra ngoài.

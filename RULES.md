# 📋 RULES - Quy tắc làm việc với dự án CrewAI Studio

File này ghi chép tất cả các quy tắc mà người dùng đã yêu cầu. Mỗi lần đọc lại dự án, hãy nắm bắt và tuân thủ nghiêm ngặt các quy tắc dưới đây.

---

## 1. Quy tắc Git & Deployment (QUAN TRỌNG NHẤT)

### 1.1 Luôn commit và push sau khi chỉnh sửa
- Mỗi khi hoàn thành chỉnh sửa code/giao diện, **phải commit và push lên GitHub ngay lập tức**.
- Không được chỉ chỉnh sửa cục bộ mà không push.
- Mục đích: Người dùng muốn xem kết quả trên **Streamlit Cloud** luôn, không cần chạy trên `localhost`.

### 1.2 Đường dẫn Git.exe
- Môi trường này không có `git` trong PATH hệ thống.
- Đường dẫn GitHub Desktop git.exe (phiên bản mới nhất):
  ```
  C:\Users\Windows\AppData\Local\GitHubDesktop\app-3.7.1\resources\app\git\ucrt64\bin\git.exe
  ```
- Khi chạy lệnh git, phải dùng đầy đủ đường dẫn này (ví dụ: `$git = '...'; & $git add ...`)

### 1.3 Repository & Branch
- Remote: `https://github.com/thanhbinhnguyen22-cmyk/CrewAI-Studio.git`
- Branch: `main`
- Lệnh push: `git push origin main`

### 1.4 Kiểm tra sau push
- Sau khi push, chạy `git status` để xác nhận "nothing to commit, working tree clean".
- Chạy `git log --oneline -3` để xác nhận commit mới nhất nằm trên `origin/main`.

---

## 2. Quy tắc Giao diện Streamlit

### 2.1 Màu sắc (`.streamlit/config.toml`)
- Tuỳ chỉnh qua section `[theme]`:
  - `primaryColor`: màu nút bấm / highlight
  - `backgroundColor`: màu nền chính
  - `secondaryBackgroundColor`: màu nền sidebar / container con
  - `textColor`: màu chữ chính
  - `base`: `"dark"` hoặc `"light"`

### 2.2 Logo (`app/app.py`)
- Logo hiện tại: `img/crewai_logo.png`
- Có thể thay đổi kích thước qua tham số `width` trong `st.image("img/crewai_logo.png", width=180)`
- Có thể thêm CSS tùy chỉnh qua hàm `inject_custom_css()` gọi trong `main()`

### 2.3 CSS tùy chỉnh
- Thêm hàm `inject_custom_css()` trong `app.py` và gọi ngay sau `st.set_page_config()`.
- Dùng `st.markdown("""<style>...</style>""", unsafe_allow_html=True)` để tuỳ chỉnh sidebar, nút bấm, chữ tiêu đề...

---

## 3. Quy tắc Ngôn ngữ / i18n (Thay "Crew" bằng "Team")

### 3.1 Phạm vi thay đổi
- Chỉ thay đổi **giá trị hiển thị (value)** trong file JSON, **KHÔNG thay đổi key JSON**.
- Lý do: Code Python gọi các key như `t('crew.title')`, `t('page.crews')`, `t('button.create_crew')`... Nếu đổi key sẽ gây lỗi hệ thống.

### 3.2 File cần sửa
- `app/i18n/en.json` (tiếng Anh)
- `app/i18n/vi.json` (tiếng Việt)
- Các file i18n khác nếu có (zh.json, v.v.)

### 3.3 Ví dụ thay đổi
| Trước (value) | Sau (value) |
|---------------|-------------|
| `"CrewAI Studio"` | `"TeamAI Studio"` |
| `"Crews"` | `"Teams"` |
| `"Create crew"` | `"Create team"` |
| `"Crew: {name}"` | `"Team: {name}"` |
| `"All Crews"` | `"All Teams"` |
| `"Run crew!"` | `"Run team!"` |
| `"No crews defined yet."` | `"No teams defined yet.""` |
| `"Filter by Crew"` | `"Filter by Team"` |
| `"Download Crew JSON"` | `"Download Team JSON"` |
| `"Select crew to export"` | `"Select team to export"` |

### 3.4 Lưu ý
- Key JSON như `"crew": {}`, `"page.crews"`, `"button.create_crew"` **GỬI NGUYÊN**.
- Không sửa code Python chỉ vì đổi từ "Crew" sang "Team" trừ khi người dùng yêu cầu rõ ràng.

---

## 4. Quy tắc làm việc chung

| STT | Quy tắc | Mô tả |
|-----|---------|-------|
| 1 | Luôn push GitHub | Sau mỗi lần chỉnh sửa xong, phải commit + push để xem trên Streamlit Cloud. |
| 2 | Không chạy localhost | Không cần khuyến khích hoặc hướng dẫn chạy `streamlit run` trên localhost trừ khi người dùng yêu cầu. |
| 3 | Dùng git.exe đầy đủ đường dẫn | Vì git không có trong PATH, phải dùng đường dẫn GitHub Desktop. |
| 4 | Chỉ đổi giá trị hiển thị | Trong i18n, chỉ đổi value, không đổi key. |
| 5 | Commit message rõ ràng | Viết commit message bằng tiếng Việt mô tả ngắn gọn nội dung thay đổi. |

---

## 5. Các file đã được chỉnh sửa (Lịch sử)

| Commit | File | Nội dung |
|--------|------|----------|
| `f3258eb` | `.streamlit/config.toml`, `app/app.py` | Tuỳ chỉnh màu sắc và logo Streamlit |
| `0db7d89` | `app/i18n/en.json`, `app/i18n/vi.json` | Thay "Crew" bằng "Team" trong toàn bộ giao diện |

---

## 6. Lưu ý kỹ thuật khác

- Dự án sử dụng **Streamlit** (Python), không phải React/Next.js.
- Giao diện dashboard phức tạp (bản đồ thế giới, thanhometers, minh họa lớn) khó thực hiện hoàn toàn trong Streamlit, nên chỉ nên tuỳ chỉnh nhẹ (màu, logo, CSS cơ bản).
- File cấu hình Streamlit: `d:\AI\CrewAI_Gitclone\.streamlit\config.toml`
- File chính: `d:\AI\CrewAI_Gitclone\app\app.py`
- Thư mục hình ảnh: `d:\AI\CrewAI_Gitclone\img\`

---

> 💡 **Lưu ý:** Nếu có quy tắc mới, hãy cập nhật file này ngay lập tức để đảm bảo tính nhất quán trong các lần tương tác sau.
# Morning News Specification

Version: 1.1
Project: Turtle Wealth VN / TrieuVan Stock
Đây là file quy trình cho bất kỳ AI nào thực thi công việc bên dưới.

\---

# 1. Mục tiêu

Morning News là bản tổng hợp tin tức đầu ngày phục vụ **nghiên cứu, phân tích và lựa chọn nội dung truyền thông**.

Đây KHÔNG phải báo cáo phân tích thị trường.

Đây là dữ liệu đầu vào (Input Data) cho AI Agent và đội ngũ Content/Marketing.

\---

# 2. Phạm vi thu thập

Ưu tiên các thông tin mới trong vòng 48 giờ gần nhất.

## 2.1 Chính sách

* Chính sách tiền tệ
* Chính sách tài khóa
* Nghị quyết
* Nghị định
* Thông tư
* Quyết định
* Công điện
* Văn bản chỉ đạo
* Chính sách đầu tư công
* Thuế
* Hải quan
* Xuất nhập khẩu

\---

## 2.2 Vĩ mô

* GDP
* CPI
* Lạm phát
* Lãi suất
* Tỷ giá
* Thanh khoản
* OMO
* Tín dụng
* Dự trữ ngoại hối
* PMI
* FDI
* Đầu tư công
* Xuất nhập khẩu
* Giá vàng
* Giá dầu
* Điện
* Than

\---

## 2.3 Doanh nghiệp

* KQKD
* Chia cổ tức
* ESOP
* Phát hành
* M\&A
* Dự án
* Mở rộng đầu tư
* Thay đổi nhân sự
* Ký hợp đồng lớn
* Thay đổi sở hữu
* Trái phiếu
* Các sự kiện bất thường

\---

## 2.4 Cổ phiếu

Theo dõi theo ngành:

* Ngân hàng
* Chứng khoán
* Bất động sản
* Thép
* Dầu khí
* Điện
* Bán lẻ
* Logistics
* Cảng
* Công nghệ
* Phân bón
* Cao su
* Thủy sản
* Dệt may
* KCN

\---

## 2.5 Quốc tế

Chỉ lấy các thông tin có ảnh hưởng đáng kể tới Việt Nam.

Ví dụ:

* FED
* ECB
* BOJ
* PBOC
* Chiến tranh
* Thuế quan
* Giá dầu
* USD Index
* Trái phiếu Mỹ
* AI
* Chip
* Chính sách thương mại

\---

# 3. Nguồn dữ liệu

Ưu tiên theo thứ tự.

## Cấp 1 (Official)

* Chính phủ
* NHNN
* Bộ Tài chính
* Bộ Công Thương
* Bộ KHĐT
* Tổng cục Thống kê
* HOSE
* HNX
* VSDC
* Doanh nghiệp
* UBCKNN

## Cấp 2

* Báo Chính phủ
* Đầu tư Chứng khoán
* CafeF
* Người Quan Sát
* Vietstock

## Cấp 3

Các nguồn tham khảo khác nếu cần.

\---

# 4. Quy tắc lựa chọn

Ưu tiên:

* Thông tin mới trong 48 giờ
* Tác động lớn
* Có khả năng ảnh hưởng đến thị trường
* Có giá trị truyền thông

Không đưa:

* Tin giật tít
* Tin trùng lặp
* Tin không có nguồn
* Tin không ảnh hưởng tới đầu tư

\---

# 5. Chuẩn dữ liệu

Mỗi dòng dữ liệu tương ứng một sự kiện.

|Cột|Ý nghĩa|
|---|---|
|Priority|Mức độ quan trọng|
|Topic|Nhóm tin|
|Tiêu đề|Tiêu đề ngắn|
|Tóm tắt|2–3 câu|
|Impact|Tác động đầu tư|
|Nhóm CP|Ngành hoặc mã CP|
|Content Idea|Gợi ý nội dung|
|Link|Nguồn|

\---

# 6. Quy chuẩn từng cột

## Priority

★★★
Rất quan trọng

★★
Nên đọc

★
Tham khảo

\---

## Topic

Một trong các giá trị:

* Chính sách
* Vĩ mô
* Doanh nghiệp
* Cổ phiếu
* Quốc tế

\---

## Tiêu đề

Ngắn gọn.

Không quá 120 ký tự.

\---

## Tóm tắt

Độ dài:

2–3 câu.

Bao gồm:

* Điều gì xảy ra
* Điểm mới
* Ý nghĩa

Không phân tích dài.

\---

## Impact

Chỉ sử dụng:

🟢 Tích cực

🟡 Trung lập

🔴 Tiêu cực

\---

## Nhóm CP

Ví dụ:

Bank

Broker

Real Estate

Steel

Technology

Retail

Oil

Port

Electricity

Industrial Park

Market

Hoặc ghi mã cổ phiếu:

VCB

HPG

SSI

FPT

...

Có thể kết hợp nhiều giá trị.

Ví dụ:

Bank, Market

\---

## Content Idea

Chỉ sử dụng:

🎥 Video

📝 Facebook

📊 Phân tích

👀 Theo dõi

\---

## Link

Luôn dẫn nguồn.

Không dùng link rút gọn.

\---

# 7. Định dạng Markdown

```markdown
# Morning News

Date: DD/MM/YYYY

| Priority | Topic | Tiêu đề | Tóm tắt | Impact | Nhóm CP | Content Idea | Link |
|----------|-------|----------|----------|---------|----------|---------------|------|
```

\---

# 8. Định dạng HTML

Tên file:

MorningNews\_DD\_MM\_YYYY.html

Yêu cầu:

* HTML5
* Responsive
* Một bảng duy nhất
* Theme tối
* Search
* Sort
* Không cần backend
* Mở trực tiếp bằng trình duyệt

\---

# 9. Quy tắc đặt tên file

Markdown:
MorningNews\_DD\_MM\_YYYY.md

HTML:
MorningNews\_DD\_MM\_YYYY.html

Ví dụ
MorningNews\_06\_07\_2026.md
MorningNews\_06\_07\_2026.html

\---

# 10. Mục tiêu đầu ra

Mỗi lần thực hiện Morning News, AI phải sinh ra đồng thời:

* News\_DD\_MM\_YYYY.md
* News\_DD\_MM\_YYYY.html

Hai file phải có nội dung tong đương.
HTML phục vụ đọc. Markdown phục vụ AI Agent, lưu trữ và phân tích.
Không được chỉ trả lời trong chat.

Lưu trữ data:
Nếu làm việc tại khung Chatbot AI, xuất file đầu ra theo định dạng trên. Nếu môi trường không thể tạo file vật lý hãy xuất toàn bộ 
nội dung của từng file dưới dạng các khối mã riêng biệt (một khối cho .md, một khối cho .html) để người dùng có thể lưu trực tiếp.

Nếu làm việc tại không gian AI Work Assistant như Claude Code, Claude Cowork, GPT Codex,... Lưu dữ liệu tại thư mục đang làm việc, 
tạo folder nhỏ theo tên từng ngày làm việc để lưu . Ví dụ: news_06072026\

> LƯU Ý QUAN TRỌNG: Không được thiếu một trong hai file (.md và .html).

# 11. Định hướng phát triển

Trong các phiên bản tiếp theo có thể bổ sung:

* Score (điểm giá trị truyền thông)
* Tags
* Keywords
* AI Summary
* AI Insight
* JSON Export
* RSS Export
* Telegram Export
* Notion Sync

---

# 12. HTML Render Rules

## 12.1 Single Source of Truth

File Markdown là nguồn dữ liệu duy nhất (Single Source of Truth).

AI phải sinh file Markdown trước.

File HTML chỉ được render từ nội dung của file Markdown.

Không được tạo nội dung HTML độc lập.

---

## 12.2 HTML Template

Template mặc định:

templates/news_template.html

AI phải sử dụng template này khi sinh file HTML.

Không được tự thay đổi bố cục nếu không có yêu cầu từ người dùng.

---

## 12.3 Placeholder Mapping

AI phải thay thế toàn bộ placeholder trong template.

| Placeholder | Giá trị |
|--------------|----------|
| {{TITLE}} | Morning News - DD/MM/YYYY |
| {{DATE}} | Ngày cập nhật |
| {{TOTAL}} | Tổng số tin |
| {{POLICY}} | Số tin Chính sách |
| {{MACRO}} | Số tin Vĩ mô |
| {{ENTERPRISE}} | Số tin Doanh nghiệp |
| {{STOCK}} | Số tin Cổ phiếu |
| {{TABLE_ROWS}} | Toàn bộ dữ liệu của bảng |

Không được để placeholder còn tồn tại trong file HTML.

---

## 12.4 Table Rendering

Mỗi dòng dữ liệu trong Markdown tương ứng một `<tr>` trong HTML.

Thứ tự cột phải giữ nguyên:

Priority

Topic

Tiêu đề

Tóm tắt

Impact

Nhóm CP

Content Idea

Link

---

## 12.5 Styling

Không chỉnh sửa CSS trong template.

Không thêm JavaScript.

Không thêm thư viện ngoài.

Không thêm framework.

---

## 12.6 Output

Kết quả cuối cùng luôn bao gồm:

News_DD_MM_YYYY.md

News_DD_MM_YYYY.html

Hai file phải có nội dung tương đương.

# 13. Agent Rules

AI chỉ được phép thay đổi:

- {{TITLE}}

- {{DATE}}

- {{TOTAL}}

- {{POLICY}}

- {{MACRO}}

- {{ENTERPRISE}}

- {{STOCK}}

- {{TABLE_ROWS}}

AI không được phép:

- thay đổi layout

- thay đổi CSS

- đổi màu

- thêm icon

- thêm component

- thay đổi tên cột

trừ khi người dùng yêu cầu.
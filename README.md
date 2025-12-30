# 🌟 RPG Maker AI Translator Pro v4.0

Công cụ dịch thuật chuyên nghiệp cho RPG Maker với Live Preview, AI thông minh và giao diện responsive hiện đại.

## ✨ Tính năng chính

### 🚀 Công nghệ tiên tiến
- **Live Preview**: Xem tiến trình dịch real-time
- **Smart AI Filtering**: Tự động loại bỏ plugin tags, file paths
- **Context-Aware Translation**: Dịch thuật thông minh theo ngữ cảnh
- **Quality Assurance**: Kiểm tra chất lượng tự động

### 📱 Responsive Design
- **Mobile-First**: Tối ưu cho điện thoại
- **Touch-Friendly**: Giao diện thân thiện với cảm ứng
- **Cross-Platform**: Hoạt động mượt mà trên mọi thiết bị
- **PWA Support**: Cài đặt như ứng dụng native

### 🛡️ Bảo mật & Hiệu suất
- **Local Storage**: API key được mã hóa cục bộ
- **Offline Capable**: Hoạt động offline với Service Worker
- **Performance Optimized**: Tối ưu hiệu suất cao
- **Error Handling**: Xử lý lỗi thông minh

## 🎮 Hỗ trợ RPG Maker

### Định dạng file
- **RPG Maker MV**: Tự động phát hiện
- **RPG Maker MZ**: Tự động phát hiện
- **Map Files**: Map001.json, Map002.json...
- **Database Files**: Actors.json, Items.json, Skills.json...
- **Common Events**: CommonEvents.json

### Loại nội dung dịch
- ✅ Dialogue (Hội thoại)
- ✅ Character Names (Tên nhân vật)
- ✅ Item/Skill Descriptions (Mô tả vật phẩm/kỹ năng)
- ✅ System Messages (Tin nhắn hệ thống)
- ⚠️ Plugin Notes (Có bảo vệ thông minh)

## 🌍 Ngôn ngữ hỗ trợ

### Nguồn → Đích
- 🇯🇵 Tiếng Nhật → 🇻🇳 Tiếng Việt
- 🇺🇸 Tiếng Anh → 🇻🇳 Tiếng Việt
- 🇨🇳 Tiếng Trung → 🇻🇳 Tiếng Việt
- 🇰🇷 Tiếng Hàn → 🇻🇳 Tiếng Việt
- Và nhiều tổ hợp khác...

## 🚀 Hướng dẫn sử dụng

### Bước 1: Chuẩn bị API Key
1. Truy cập [DeepSeek Platform](https://platform.deepseek.com)
2. Đăng ký tài khoản miễn phí
3. Tạo API key mới
4. Copy API key

### Bước 2: Cấu hình
1. Mở ứng dụng
2. Nhập API key vào ô "DeepSeek API Key"
3. Click "Test kết nối" để kiểm tra
4. Chọn ngôn ngữ nguồn và đích
5. Chọn loại game (MV/MZ hoặc tự động)

### Bước 3: Upload file
1. Kéo thả file JSON vào vùng upload
2. Hoặc click "Chọn file" để browse
3. Hoặc click "Chọn thư mục" để upload cả folder
4. Xem danh sách file đã chọn

### Bước 4: Bắt đầu dịch
1. Click "Bắt đầu dịch"
2. Theo dõi tiến trình qua Live Preview
3. Chờ hoàn thành
4. Download file đã dịch

## ⚙️ Cài đặt nâng cao

### Smart Filtering
- **Plugin Protection**: Bảo vệ plugin tags khỏi bị dịch
- **File Path Detection**: Nhận diện và bỏ qua đường dẫn file
- **Variable Names**: Bảo vệ tên biến và hằng số
- **Technical Terms**: Giữ nguyên thuật ngữ kỹ thuật

### Performance Settings
- **Batch Size**: Số lượng text dịch cùng lúc (mặc định: 10)
- **Context Aware**: Dịch theo ngữ cảnh (khuyến nghị: bật)
- **Quality Check**: Kiểm tra chất lượng (khuyến nghị: bật)
- **Auto Download**: Tự động tải xuống khi hoàn thành

## 🔧 Khắc phục sự cố

### Lỗi API
- **Invalid API Key**: Kiểm tra lại API key
- **Rate Limit**: Chờ một lúc rồi thử lại
- **Network Error**: Kiểm tra kết nối internet

### Lỗi File
- **Invalid JSON**: Đảm bảo file JSON hợp lệ
- **File Too Large**: Chia nhỏ file hoặc giảm batch size
- **Permission Denied**: Kiểm tra quyền truy cập file

### Lỗi Dịch thuật
- **Empty Result**: Kiểm tra nội dung file có text cần dịch
- **Partial Translation**: Một số text có thể bị bỏ qua do Smart Filtering
- **Quality Issues**: Thử điều chỉnh cài đặt Context Aware

## 📱 Mobile Usage

### Tối ưu cho Mobile
- Giao diện responsive tự động điều chỉnh
- Touch-friendly buttons (tối thiểu 44px)
- Swipe gestures hỗ trợ
- Keyboard tự động không zoom (iOS)

### PWA Features
- Cài đặt như app native
- Hoạt động offline
- Push notifications (tương lai)
- Background sync

## 🛡️ Bảo mật

### Dữ liệu cá nhân
- API key được mã hóa Base64 trong localStorage
- Không gửi dữ liệu lên server ngoài DeepSeek API
- File được xử lý hoàn toàn local

### Network Security
- HTTPS only
- CORS protection
- XSS prevention
- CSP headers

## 🔄 Cập nhật

### Version 4.0.0 (Current)
- ✅ Xóa bỏ hoàn toàn tính năng VIP
- ✅ Cải thiện responsive design
- ✅ Tối ưu hiệu suất
- ✅ Sửa lỗi JavaScript
- ✅ Enhanced mobile experience
- ✅ Better error handling

### Roadmap
- 🔄 Multi-language UI
- 🔄 Batch file processing
- 🔄 Translation memory
- 🔄 Custom dictionaries
- 🔄 Plugin API

## 🤝 Đóng góp

### Bug Reports
- Mở issue trên GitHub
- Mô tả chi tiết lỗi
- Attach file log nếu có

### Feature Requests
- Thảo luận trong Discussions
- Mô tả use case cụ thể
- Vote cho features mong muốn

## 📄 License

MIT License - Sử dụng tự do cho mục đích cá nhân và thương mại.

## 🙏 Credits

- **DeepSeek AI**: API dịch thuật
- **Font Awesome**: Icons
- **RPG Maker Community**: Feedback và testing
- **Contributors**: Tất cả những người đóng góp

---

**Made with ❤️ for RPG Maker Community**

🌟 **Star this repo if you find it useful!**
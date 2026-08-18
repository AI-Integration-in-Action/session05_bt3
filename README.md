BÀI 3: Đọc hiểu & Dò lỗi - Lập trình phòng thủ chống ảo tưởng tham số (Mức độ Giỏi)

Khung làm bài của sinh viên

1. Phân tích các lỗi logic và điểm yếu

Đoạn mã nguồn ban đầu của lập trình viên tập sự mắc phải những lỗi nghiêm trọng sau theo quan điểm Kỹ thuật phần mềm và Lập trình phòng thủ (Defensive Programming):

a. Nguy cơ nổ lỗi NullPointerException (NPE) do thiếu kiểm tra Null:
- Trong cơ chế Function Calling của Spring AI, nếu người dùng hỏi thiếu thông tin (ví dụ: "Tôi muốn tìm phòng Deluxe"), mô hình LLM sẽ tự động điền giá trị null cho các tham số checkIn hoặc checkOut.
- Phương thức thực thi trực tiếp các thao tác LocalDate.parse(checkIn) hoặc roomType.equalsIgnoreCase(...) mà không kiểm tra null trước. Khi checkIn hoặc roomType là null, ứng dụng sẽ ngay lập tức bị nổ lỗi NullPointerException.

b. Thất bại khi Parse ngày tháng gây lỗi DateTimeParseException:
- Việc nhận tham số kiểu String thô (String checkIn) hoàn toàn không có cơ chế ràng buộc hay định dạng trước khi parse.
- Nếu LLM ảo tưởng hoặc tự ý truyền chuỗi ngày sai định dạng (như "15-07-2026", "2026/07/15", "ngày mai"), câu lệnh LocalDate.parse(checkIn) sẽ ném ra ngoại lệ DateTimeParseException mà không có khối try-catch bọc lại.

c. Ném Exception trực tiếp phá vỡ luồng hội thoại của AI Agent (Break Function Calling Pipeline):
- Việc ném trực tiếp IllegalArgumentException khi ngày nhận phòng lớn hơn ngày trả phòng (start.isAfter(end)) là một thiết kế sai lầm trong môi trường AI Agent.
- Trong Spring AI, khi một Tool ném Exception ra ngoài, toàn bộ pipeline thực thi của ChatClient sẽ bị ngắt kết nối lập tức và trả về lỗi HTTP 500 cho client. Mô hình LLM không thể nhận được phản hồi lỗi để giải thích cho người dùng hoặc chủ động yêu cầu người dùng đính chính thông tin.

d. Thiết kế API thô sơ, thiếu cấu trúc và kém thông tin:
- Sử dụng các tham số đơn lẻ kiểu String thô khiến Spring AI không thể tạo ra JSON Schema phong phú cho LLM.
- Trả về kết quả kiểu String thô ("Còn phòng trống" / "Hết phòng") làm mất đi tính cấu trúc dữ liệu (như đơn giá mỗi đêm, trạng thái thành công, thông điệp lỗi), khiến LLM khó tổng hợp thông tin để trả lời người dùng hoặc tính toán tiếp ở các bước sau.

---

2. Giải trình giải pháp validate dữ liệu phòng thủ

Để giải quyết triệt để các vấn đề trên, bản vá áp dụng các nguyên tắc lập trình phòng thủ doanh nghiệp bao gồm:

a. Đóng gói dữ liệu đầu vào và đầu ra bằng Java Record:
- Sử dụng RoomCheckRequest để đóng gói 3 tham số checkInDate, checkOutDate, roomType. Việc này giúp Spring AI tự động sinh JSON Schema đúng chuẩn OpenAPI với cấu trúc rõ ràng.
- Sử dụng RoomCheckResponse đóng gói kết quả gồm isSuccess, isAvailable, pricePerNight, message. Điều này cung cấp đầy đủ ngữ cảnh nghiệp vụ cho AI Agent.

b. Kiểm chứng dữ liệu đa tầng (Multi-tier Validation) không ném Exception:
- Tầng 1 (Null Check): Kiểm tra null toàn bộ các trường checkInDate, checkOutDate, roomType. Nếu phát hiện null, trả về ngay RoomCheckResponse với isSuccess = false và thông báo cụ thể trường bị thiếu.
- Tầng 2 (Format & Regex Check): Sử dụng biểu thức chính quy Regex ^\d{4}-\d{2}-\d{2}$ để kiểm tra định dạng trước khi gọi LocalDate.parse(). Nếu không khớp định dạng yyyy-MM-dd, trả về phản hồi báo lỗi định dạng thay vì để ứng dụng crash.
- Tầng 3 (Business Logic Check): Bọc thao tác parse trong khối try-catch an toàn. Sau khi parse thành công, kiểm tra logic nghiệp vụ: ngày nhận phòng (start) phải xảy ra trước hoặc bằng ngày trả phòng (end). Nếu start.isAfter(end), trả về lỗi nghiệp vụ rõ ràng trong thuộc tính message.

c. Duy trì cờ trạng thái isSuccess và cơ chế tự sửa lỗi của AI Agent (Self-Correction Loop):
- Thay vì ném Exception làm crash ứng dụng, phương thức Tool luôn trả về đối tượng RoomCheckResponse an toàn trong mọi tình huống.
- Khi validation thất bại, cờ isSuccess = false đi kèm message mô tả chi tiết lỗi được gửi lại cho LLM. Mô hình AI sẽ đọc được phản hồi này, hiểu rằng cuộc gọi Tool chưa thành công do dữ liệu người dùng cung cấp bị sai, và từ đó tự động phản hồi lại người dùng để đề nghị đính chính thông tin (ví dụ: "Ngày nhận phòng của bạn không thể sau ngày trả phòng, vui lòng chọn lại ngày!").

---

3. Mã nguồn Java sau khi refactor thành công

package com.rhotels.booking.service;

import org.springframework.ai.tool.annotation.Tool;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.time.format.DateTimeParseException;
import java.util.regex.Pattern;

// Record đóng gói dữ liệu yêu cầu kiểm tra phòng trống
public record RoomCheckRequest(
    String checkInDate,
    String checkOutDate,
    String roomType
) {}

// Record đóng gói dữ liệu phản hồi an toàn từ Tool
public record RoomCheckResponse(
    boolean isSuccess,
    boolean isAvailable,
    double pricePerNight,
    String message
) {}

@Service
public class BookingService {

    // Pattern Regex kiểm tra định dạng ngày chuẩn yyyy-MM-dd
    private static final Pattern DATE_PATTERN = Pattern.compile("^\\d{4}-\\d{2}-\\d{2}$");

    @Tool(description = "Kiểm tra tính trạng còn phòng trống của khách sạn dựa trên ngày nhận phòng (checkInDate, định dạng yyyy-MM-dd), ngày trả phòng (checkOutDate, định dạng yyyy-MM-dd) và loại phòng (roomType, ví dụ: Deluxe, Standard). Trả về trạng thái và đơn giá mỗi đêm.")
    public RoomCheckResponse getRoomAvailability(RoomCheckRequest request) {
        // 1. Kiểm tra Null Pointer phòng thủ cho Request và các tham số
        if (request == null) {
            return new RoomCheckResponse(false, false, 0.0, "Dữ liệu yêu cầu (request) không được để trống.");
        }

        if (request.checkInDate() == null || request.checkInDate().isBlank()) {
            return new RoomCheckResponse(false, false, 0.0, "Vui lòng cung cấp ngày nhận phòng (checkInDate).");
        }

        if (request.checkOutDate() == null || request.checkOutDate().isBlank()) {
            return new RoomCheckResponse(false, false, 0.0, "Vui lòng cung cấp ngày trả phòng (checkOutDate).");
        }

        if (request.roomType() == null || request.roomType().isBlank()) {
            return new RoomCheckResponse(false, false, 0.0, "Vui lòng cung cấp loại phòng cần kiểm tra (roomType).");
        }

        String checkInStr = request.checkInDate().trim();
        String checkOutStr = request.checkOutDate().trim();
        String roomTypeStr = request.roomType().trim();

        // 2. Kiểm tra định dạng ngày bằng Regex trước khi Parse
        if (!DATE_PATTERN.matcher(checkInStr).matches()) {
            return new RoomCheckResponse(false, false, 0.0, "Ngày nhận phòng " + checkInStr + " không đúng định dạng yyyy-MM-dd.");
        }

        if (!DATE_PATTERN.matcher(checkOutStr).matches()) {
            return new RoomCheckResponse(false, false, 0.0, "Ngày trả phòng " + checkOutStr + " không đúng định dạng yyyy-MM-dd.");
        }

        // 3. Parse ngày an toàn và kiểm tra Logic nghiệp vụ
        LocalDate start;
        LocalDate end;
        try {
            start = LocalDate.parse(checkInStr);
            end = LocalDate.parse(checkOutStr);
        } catch (DateTimeParseException e) {
            return new RoomCheckResponse(false, false, 0.0, "Không thể chuyển đổi ngày tháng. Vui lòng sử dụng định dạng yyyy-MM-dd.");
        }

        if (start.isAfter(end)) {
            return new RoomCheckResponse(false, false, 0.0, "Ngày nhận phòng (" + checkInStr + ") không thể sau ngày trả phòng (" + checkOutStr + ").");
        }

        // 4. Mô phỏng truy vấn cơ sở dữ liệu và trả về kết quả an toàn
        boolean isDeluxe = "Deluxe".equalsIgnoreCase(roomTypeStr);
        boolean isStandard = "Standard".equalsIgnoreCase(roomTypeStr);

        if (!isDeluxe && !isStandard) {
            return new RoomCheckResponse(false, false, 0.0, "Loại phòng " + roomTypeStr + " không tồn tại. Khách sạn hiện chỉ có loại phòng Deluxe và Standard.");
        }

        if (isDeluxe) {
            return new RoomCheckResponse(true, true, 1500000.0, "Phòng Deluxe còn trống từ ngày " + checkInStr + " đến " + checkOutStr + " với giá 1.500.000 VNĐ/đêm.");
        } else {
            return new RoomCheckResponse(true, false, 800000.0, "Phòng Standard đã hết phòng trong khoảng thời gian từ " + checkInStr + " đến " + checkOutStr + ".");
        }
    }
}

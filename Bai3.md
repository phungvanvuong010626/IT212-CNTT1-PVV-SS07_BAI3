BÀI 3: ĐỌC HIỂU & DÒ LỖI QUA PROMPT (TÁI CẤU TRÚC/TỐI ƯU MÃ NGUỒN CŨ - CLEAN CODE)

1. Phân tích các lỗi vi phạm Clean Code
   Tên biến và phương thức khó hiểu (gen, f, out, r, l, t, p, amt).
   Vi phạm SRP (Single Responsibility Principle): một phương thức vừa đọc file, xử lý dữ liệu và ghi file.
   Không kiểm tra dữ liệu đầu vào null hoặc rỗng.
   Sử dụng throws Exception quá chung chung.
   Không xử lý IOException và NumberFormatException.
   Một dòng dữ liệu lỗi có thể làm chương trình dừng hoàn toàn.
   Sử dụng System.out.println() thay vì logging.
   Khó bảo trì và mở rộng.
2. Prompt vòng 1 (Robustness)
   Hãy đóng vai trò Senior Java Developer.

Refactor lớp ReportGenerator theo hướng tăng độ ổn định.

Yêu cầu:

1. Kiểm tra inputFilePath và outputFilePath không được null hoặc rỗng.
2. Xử lý IOException an toàn.
3. Xử lý NumberFormatException khi parse amount.
4. Nếu một dòng dữ liệu lỗi thì bỏ qua dòng đó, không làm dừng toàn bộ chương trình.
5. Không sử dụng throws Exception chung chung.
6. Trả về mã nguồn Java hoàn chỉnh.
7. Prompt vòng 2 (Clean Code & SRP)
   Tiếp tục cải tiến mã nguồn ở vòng trước.

Yêu cầu:

1. Áp dụng nguyên tắc Single Responsibility Principle (SRP).
2. Tách riêng chức năng:
   - Đọc file
   - Xử lý dữ liệu đơn hàng
   - Ghi báo cáo
3. Đổi tên biến và phương thức theo chuẩn CamelCase.
4. Tăng khả năng đọc hiểu và bảo trì.
5. Trả về mã nguồn Java hoàn chỉnh sau khi refactor.
6. Prompt vòng 3 (Logging & Context Tuning)
   Tiếp tục cải tiến mã nguồn ở vòng trước.

Yêu cầu:

1. Tích hợp Lombok và @Slf4j.
2. Thay thế toàn bộ System.out.println().
3. Ghi log INFO khi bắt đầu và kết thúc xử lý.
4. Ghi log WARN khi gặp dòng dữ liệu lỗi.
5. Ghi log ERROR khi phát sinh IOException.
6. Không hardcode tham số, nhận qua tham số hoặc cấu hình.
7. Trả về mã nguồn Java hoàn chỉnh theo chuẩn Production-ready.
8. Mã nguồn Java sau tối ưu
   import lombok.extern.slf4j.Slf4j;

import java.io.\*;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class ReportGenerator {

    public void generateReport(String inputFilePath,
                               String outputFilePath) {

        if (inputFilePath == null || inputFilePath.isBlank()
                || outputFilePath == null || outputFilePath.isBlank()) {
            throw new IllegalArgumentException(
                    "File path must not be null or empty");
        }

        log.info("Start processing file {}", inputFilePath);

        double totalAmount = 0;
        List<String> completedOrderIds = new ArrayList<>();

        try {
            List<String> lines = readFile(inputFilePath);

            for (String line : lines) {
                try {
                    String[] parts = line.split(",");

                    if (parts.length < 3) {
                        log.warn("Invalid line: {}", line);
                        continue;
                    }

                    String orderId = parts[0];
                    double amount = Double.parseDouble(parts[1]);
                    String status = parts[2];

                    if ("COMPLETED".equals(status)
                            && amount > 100) {
                        totalAmount += amount;
                        completedOrderIds.add(orderId);
                    }

                } catch (NumberFormatException e) {
                    log.warn("Invalid amount data: {}", line);
                }
            }

            writeReport(
                    outputFilePath,
                    totalAmount,
                    completedOrderIds
            );

            log.info("Report generated successfully");

        } catch (IOException e) {
            log.error("Error processing file", e);
        }
    }

    private List<String> readFile(String inputFilePath)
            throws IOException {

        List<String> lines = new ArrayList<>();

        try (BufferedReader reader =
                     new BufferedReader(
                             new FileReader(inputFilePath))) {

            String line;

            while ((line = reader.readLine()) != null) {
                lines.add(line);
            }
        }

        return lines;
    }

    private void writeReport(String outputFilePath,
                             double totalAmount,
                             List<String> orderIds)
            throws IOException {

        try (PrintWriter writer =
                     new PrintWriter(
                             new FileWriter(outputFilePath))) {

            writer.println("Total: " + totalAmount);

            for (String orderId : orderIds) {
                writer.println("Order ID: " + orderId);
            }
        }
    }

}

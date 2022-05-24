# Development
Hãy lấy một ví dụ hoàn toàn mới về một Ứng dụng, để bắt đầu với việc chúng ta không có gì được tạo ra, có thể với tư cách là nhà phát triển, bạn phải thảo luận với khách hàng hoặc người dùng cuối của mình về các yêu cầu và đưa ra một số loại kế hoạch hoặc yêu cầu cho Ứng dụng của bạn. Sau đó, chúng ta cần tạo từ các yêu cầu ứng dụng hoàn toàn mới của chúng tôi.

Liên quan đến công cụ ở giai đoạn này, không có yêu cầu thực sự nào ở đây ngoài việc chọn IDE của bạn và ngôn ngữ lập trình bạn muốn sử dụng để viết ứng dụng của mình.

Là một kỹ sư DevOps, hãy nhớ rằng bạn không cần thiết phải là người tạo ra kế hoạch này hoặc viết application code cho người dùng cuối, đây nên là công việc của một developer có kỹ năng.

Nhưng sẽ càng tốt hơn khi bạn có thể đọc một số đoạn code để có thể đưa ra các quyết định về cơ sở hạ tầng tốt nhất trong tương lai cho ứng dụng của mình.

Trước đây chúng tôi đã đề cập rằng ứng dụng này có thể được viết bằng bất kỳ ngôn ngữ nào. Điều quan trọng là điều này nên được duy trì bằng cách sử dụng hệ thống kiểm soát phiên bản, đây là điều mà chúng tôi sẽ đề cập chi tiết sau này và cụ thể là chúng tôi sẽ đi sâu vào Git.

Cũng có khả năng là sẽ không có một developer nào làm việc trong dự án này mặc dù điều này có thể xảy ra nhưng ngay cả như vậy các phương pháp hay nhất cũng sẽ yêu cầu một code repository để lưu trữ và cộng tác để sửa code, điều này có thể là riêng tư hoặc công khai và có thể được lưu trữ hoặc được triển khai riêng. Sau này, bạn sẽ nghe thấy nhiều những thứ như GitHub hoặc GitLab được sử dụng làm code repository.

# Testing
Ở giai đoạn này, chúng ta có các yêu cầu và các ứng dụng cũng đang được phát triển. Nhưng chúng ta cần đảm bảo rằng chúng ta đang kiểm tra code của mình trong tất cả các môi trường khác nhau.

Giai đoạn này cho phép QA kiểm tra lỗi, chúng tôi thường thấy các container được sử dụng để mô phỏng môi trường thử nghiệm mà về tổng thể có thể cải thiện về chi phí chung của cơ sở hạ tầng vật lý hoặc đám mây.

Giai đoạn này cũng có thể sẽ được tự động hóa như một phần của lĩnh vực tiếp theo là Continuous Integration.

Việc tự động hóa giai đoạn testing có thể làm nhanh hơn 10, 100 hoặc thậm chí 1000 giây so sánh với việc các kỹ sư QA phải thực hiện việc này theo cách thủ công. Với việc tự động hóa, những kỹ sư này có thể tập trung vào một thứ khác trong ngăn xếp để đảm bảo bạn đang di chuyển nhanh hơn và phát triển nhiều chức năng hơn.

# Integration
Integration là 1 giai đoạn rất quan trọng ở giữa vòng đời DevOps. Các developer sẽ phải thực hiện commit changes ở source code thường xuyên. Việc này có thể diễn ra hàng ngày hoặc hàng tuần.

Với mỗi commit, ứng dụng của bạn có thể trải qua các giai đoạn kiểm thử tự động và điều này cho phép phát hiện sớm các vấn đề hoặc lỗi trước giai đoạn tiếp theo.

Ở giai đoạn này, bạn có thể băn khoăn là "nhưng chúng tôi không tạo ứng dụng, chúng tôi mua nó từ một software vendor". Rất nhiều công ty đang làm điều này và sẽ tiếp tục làm điều này và các software vendor sẽ phải tập trung vào 3 giai đoạn trên nhưng bạn có thể vẫn muốn áp dụng giai đoạn cuối cùng vì điều này sẽ cho phép triển khai nhanh hơn và hiệu quả hơn.

# Deployment
OK, bây giờ chúng ta đã xây dựng và thử nghiệm ứng dụng của mình theo yêu cầu của client và bây giờ chúng ta cần tiếp tục triển khai ứng dụng này vào Production để client sử dụng.

Đây là giai đoạn mà code được deploy đến các Production server, bây giờ đây là nơi mọi thứ trở nên cực kỳ thú vị và đó là nơi mà loạt bài còn lại của chúng ta nghiên cứu sâu hơn về các lĩnh vực này. Bởi vì các ứng dụng khác nhau yêu cầu phần cứng hoặc cấu hình có thể khác nhau. Đây là nơi mà Application Configuration Management và Infrastructure as Code có thể đóng một vai trò quan trọng trong vòng đời DevOps của bạn. Nó có thể là ứng dụng của bạn được Containerized nhưng cũng có thể chạy trên máy ảo. Sau đó, điều này cũng dẫn chúng ta đến các nền tảng như Kubernetes sẽ điều phối các Container đó và đảm bảo rằng bạn có trạng thái mong muốn có sẵn cho Client.

Tất cả các chủ đề này, chúng ta sẽ đi vào chi tiết hơn trong vài tuần tới để có kiến ​​thức nền tảng tốt hơn về chúng là gì và khi nào sử dụng chúng.

# Monitoring
Mọi thứ đang tiến triển nhanh chóng và chúng ta có Ứng dụng và phải liên tục cập nhật với các tính năng và chức năng mới và chúng ta cũng phải kiểm thử để đảm bảo không tìm thấy issue nào khi chạy ứng dụng. Chúng ta có ứng dụng đang chạy trong môi trường của chúng ta có thể liên tục giữ cấu hình và hiệu suất cần thiết.

Nhưng bây giờ chúng ta cần đảm bảo rằng client đang nhận được trải nghiệm mà họ yêu cầu. Ở đây, chúng ta cần đảm bảo rằng Hiệu suất ứng dụng phải liên tục được theo dõi, giai đoạn này sẽ cho phép các developer đưa ra quyết định tốt hơn về các cải tiến cho ứng dụng trong các bản phát hành trong tương lai để phục vụ client tốt hơn.

Giai đoạn này cũng là nơi chúng ta sẽ nắm bắt các phản hồi về các tính năng đã được triển khai và cách client muốn cải thiện những tính năng này tốt hơn cho họ.

Độ tin cậy cũng là một yếu tố quan trọng ở đây, vào cuối ngày, chúng ta muốn Ứng dụng luôn available mọi lúc được yêu cầu. Sau đó, điều này cho phép các lĩnh vực quản lý dữ liệu, bảo mật và khả năng quan sát khác phải được giám sát liên tục và feedback là cần thiết để cải tiến ứng dụng tốt hơn, cập nhật và phát hành ứng dụng liên tục.
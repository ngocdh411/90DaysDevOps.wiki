Ở bài này chúng ta sẽ tập trung vào các bước riêng lẻ từ đầu đến cuối và chu trình liên tục của một Ứng dụng trong thế giới DevOps.

![](https://github.com/ngocdh411/90DaysDevOps/blob/main/Day5_DevOps8.png)

# Plan
Tất cả đều bắt đầu từ quá trình lập kế hoạch, đây là nơi các developer họp lại với nhau và tìm ra các loại tính năng và bản sửa lỗi mà họ sẽ tung ra trong sprint tiếp theo. Đây là cơ hội với tư cách là Kỹ sư DevOps để bạn tham gia vào công việc đó và tìm hiểu những thứ sắp xảy ra mà bạn cần phải tham gia vào và những thứ ảnh hưởng đến quyết định của developer, giúp họ làm việc với infrastructure mà bạn đã xây dựng hoặc hướng họ đến một thứ gì đó sẽ hoạt động tốt hơn trong trường hợp họ không đi theo con đường đó và vì vậy một điều quan trọng cần chỉ ra ở đây là các developer hoặc nhóm kỹ thuật phần mềm là khách hàng của bạn với tư cách là một DevOps.

# Code
Phần lập kế hoạch kết thúc, developer sẽ bắt đầu viết code, bạn có thể hoặc có thể không liên quan nhiều đến phần này, và một trong những việc bạn có thể tham gia, đó là bất cứ khi nào họ viết code, bạn có thể giúp họ hiểu rõ hơn về infrastructure để họ có thể biết những dịch vụ nào có sẵn và cách nói chuyện tốt nhất với những dịch vụ đó và sau đó khi hoàn thành, họ sẽ merge code vào repository.

# Build
Đây là phần mà chúng ta sẽ bắt đầu quy trình tự động hóa đầu tiên của mình bởi vì chúng ta sẽ lấy code của developer và sẽ build nó tùy thuộc vào ngôn ngữ mà developer đang sử dụng. Chúng ta có thể transpile, compile hoặc tạo 1 docker image từ code, bất kể cách nào chúng ta sẽ đi qua process đó sử dụng CI/CD pipeline.

# Testing
Khi build xong, chúng ta sẽ chạy một số thử nghiệm trên đó, bây giờ development team thường viết thử nghiệm mà bạn có thể có một số thông tin đầu vào về những gì sẽ được test. Thử nghiệm là một cách để chúng ta giảm thiểu xuất hiện issue trên Production. Một là không xuất hiện các lỗi mới và hai là không phá vỡ những thứ đã từng hoạt động.

# Release
Sau khi thực hiện test xong, chúng ta sẽ đến release process. Code có thể chỉ tồn tại trong GitHub Repo hoặc Git repo hoặc bất cứ nơi nào nó tồn tại. Nó là quá trình lấy mã đã biên dịch của bạn hoặc docker image mà bạn đã xây dựng và đưa nó vào Registry hoặc Repository mà Production server của bạn có thể truy cập được cho quá trình triển khai.

# Deploy
Là quá trình deploy code lên Production.

# Operate
Sau khi code được triển khai trên Production, chúng ta sẽ vận hành nó và khi vận hành, bạn có thể nhận được cuộc gọi từ khách hàng của bạn rằng tất cả họ đều khó chịu vì trang web chạy chậm hoặc ứng dụng của họ chạy chậm. Vì vậy, bạn cần tìm hiểu lý do tại sao lại như vậy và sau đó có thể xây dựng quy mô tự động mà bạn biết để xử lý, tăng số lượng máy chủ có sẵn trong thời gian cao điểm và giảm số lượng máy chủ trong thời gian thấp điểm. Trong quá trình vận hành, chúng ta phải đưa ra phản hồi từ Production trở lại team Operations về các sự kiện quan trọng đã xảy ra trên Production.

# Monitor
Bước cuối cùng là giám sát. Một vài thứ bạn có thể xây dựng cho việc giám sát có thể kể đến như memory utilization, CPU utilization, disk space, API endpoint, response time, endpoint đó phản hồi nhanh như thế nào và thứ quan trọng nhất ở đây là logs. Developer có thể xem những gì đang xảy ra từ logs mà không cần phải truy cập vào hệ thống Production.

# Rince & Repeat
Khi mọi thứ hoàn thành, chúng ta lại quay lại với bước lập kế hoạch và các bước tiếp theo đó, again.

# Continuous
Nhiều công cụ giúp chúng ta đạt được quy trình liên tục ở trên, thường được mô tả là Continuous Integration/Continuous Delivery/Continous Deployment hoặc viết tắt là “CI / CD”.

# Continuous Delivery
Continuous Delivery = Plan > Code > Build > Test

# Continuous Integration
Continuous Integration = Plan > Code > Build > Test > Release

# Continuous Deployment
CI Release is Success = Continuous Deployment = Deploy > Operate > Monitor
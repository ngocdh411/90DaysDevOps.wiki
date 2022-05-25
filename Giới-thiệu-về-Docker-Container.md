Các team ngày nay phải nhanh chóng phát hành ứng dụng để thu hút và duy trì hoạt động kinh doanh. Yêu cầu này buộc các team hỗ trợ và phát triển phần mềm phải luôn xem xét các giải pháp tiết kiệm thời gian và giảm chi phí. Một giải pháp lý tưởng sẽ giảm thời gian dành cho việc tạo và cấu hình môi trường triển khai, đồng thời đơn giản hóa quá trình triển khai phần mềm.

Ý tưởng sử dụng công nghệ container hóa phần mềm như một giải pháp tiết kiệm thời gian và giảm chi phí đang phổ biến. Một trong những điểm mạnh của container hóa là bạn không phải định cấu hình phần cứng và dành thời gian cài đặt hệ điều hành và phần mềm để lưu trữ triển khai. Các container được cách ly với nhau và nhiều container có thể chạy trên cùng một phần cứng. Cấu hình này giúp chúng ta sử dụng phần cứng hiệu quả hơn và có thể giúp cải thiện bảo mật cho ứng dụng.

Giả sử bạn làm việc cho một nhà bán lẻ quần áo trực tuyến đang lên kế hoạch phát triển một số ứng dụng nội bộ. Team của bạn phát triển và kiểm tra tất cả các ứng dụng on-premises, sau đó triển khai chúng trên Azure để kiểm tra trước khi đưa lên Production. Bạn đang tìm kiếm khả năng tương thích tối đa trong từng môi trường với rất ít hoặc không cần phải thay đổi cấu hình. Sử dụng Docker như một giải pháp containerization có vẻ là một lựa chọn lý tưởng.

Tại đây, bạn sẽ tìm hiểu cách Docker được sử dụng để tạo container của riêng bạn. Bạn cũng sẽ tìm hiểu một chút về cách cơ sở hạ tầng Docker hoạt động đằng sau hậu trường. Mục đích là giúp bạn quyết định xem các Docker container có phải là lựa chọn phù hợp cho doanh nghiệp của bạn hay không.

# Docker là gì?
Trước khi bắt đầu một cái nhìn tổng thể về Docker container, chúng ta hãy xem cách 1 team phát triển và triển khai các ứng dụng. Ở đây cũng sẽ mô tả ngắn gọn một số thách thức mà team phải đối mặt.

Quá trình phát triển và quản lý các ứng dụng trong công ty của bạn thường bao gồm một hoặc nhiều team. Có một team phát triển tạo ra phần mềm và một team vận hành chịu trách nhiệm triển khai các ứng dụng này. Team vận hành cũng chịu trách nhiệm quản lý cơ sở hạ tầng lưu trữ ứng dụng.

Ví dụ: giả sử chúng ta đang phát triển một portal theo dõi đơn hàng mà các đại lý khác nhau của công ty chúng ta sẽ sử dụng. Một số môi trường lưu trữ các ứng dụng của chúng tôi trong quá trình phát triển và xuất bản ứng dụng. Đầu tiên, team Dev phát triển và kiểm tra phần mềm trong môi trường Dev. Từ đây, phần mềm sau đó được triển khai tới môi trường QA/Test, tiếp theo là Pre-Production và cuối cùng là môi trường Production.

Có một số thách thức mà chúng ta cần xem xét trong tình huống trên:
* **Quản lý các môi trường lưu trữ (hosting)**:
Các môi trường khác nhau đều yêu cầu quản lý cả phần mềm và phần cứng. Chúng ta phải đảm bảo rằng cả phần mềm đã cài đặt và phần cứng được cấu hình trong mỗi môi trường đều giống nhau. Chúng ta cũng cần phải cấu hình các khía cạnh khác như truy cập mạng, lưu trữ dữ liệu và bảo mật trên mỗi môi trường một cách nhất quán và dễ tái tạo.
* **Tính liên tục trong việc cung cấp phần mềm**:
Việc triển khai các ứng dụng cho môi trường của chúng ta phải diễn ra nhất quán. Mỗi gói triển khai phải bao gồm tất cả các system packages, binaries, libraries, configuration files, và các mục khác sẽ đảm bảo ứng dụng có đầy đủ chức năng. Chúng tôi cũng cần đảm bảo rằng tất cả các dependencies này phù hợp với các phiên bản và kiến trúc phần mềm.
* **Sử dụng hiệu quả phần cứng**:
Mỗi ứng dụng được triển khai phải thực thi theo cách mà nó bị cô lập với các ứng dụng khác đang chạy trên cùng một phần cứng. Mục tiêu của chúng ta là chạy nhiều hơn một ứng dụng trên mỗi máy chủ để sử dụng tài nguyên tốt nhất mà không ảnh hưởng lẫn nhau.
* **Tính di động của ứng dụng**:
Có một số lý do tại sao tính di động của ứng dụng là cần thiết. Môi trường lưu trữ có thể bị lỗi hoặc chúng tôi cần mở rộng ứng dụng của mình. Trong cả hai trường hợp đều sẽ dẫn đến kết quả là triển khai lại phần mềm sang một môi trường mới. Chúng ta muốn di chuyển phần mềm từ máy chủ này sang máy chủ khác ngay cả khi cơ sở hạ tầng bên dưới là khác nhau. Việc di chuyển như vậy cần diễn ra càng nhanh càng tốt để giảm downtime cho khách hàng.

## Container là gì?
Container là một môi trường biệt lập cho phép chúng ta xây dựng và chạy các gói phần mềm. Các gói phần mềm này bao gồm code và tất cả các phần phụ thuộc để chạy các ứng dụng một cách nhanh chóng và đáng tin cậy trên bất kỳ môi trường máy tính nào. Chúng tôi gọi những gói này là container image.

Container image trở thành đơn vị chúng ta sử dụng để phân phối các ứng dụng của mình.

## Software containerization là gì?
Software containerization là một phương pháp ảo hóa hệ điều hành được sử dụng để triển khai và chạy container mà không cần sử dụng máy ảo (VM). Container có thể chạy trên phần cứng vật lý, trên Cloud, máy ảo và trên nhiều hệ điều hành.

## Docker là gì?
Docker là một nền tảng containerization được sử dụng để phát triển, vận chuyển và chạy các container. Docker không sử dụng hypervisor và bạn có thể chạy Docker trên máy tính để bàn hoặc máy tính xách tay của mình nếu bạn đang phát triển và thử nghiệm các ứng dụng. Phiên bản dành cho máy tính để bàn của Docker hỗ trợ Linux, Windows và macOS. Đối với hệ thống sản xuất, Docker có sẵn cho môi trường máy chủ, bao gồm nhiều biến thể của Linux và Microsoft Windows Server 2016 trở lên. Nhiều dịch vụ Cloud, bao gồm cả Azure, hỗ trợ Docker.

## Kiến trúc Docker
Docker platform bao gồm một số component mà chúng ta sử dụng để xây dựng, chạy và quản lý các containerized application.

### Docker Engine
Docker Engine bao gồm một số thành phần được cấu hình như client-server implementation trong đó client và server chạy đồng thời trên cùng một host. Client giao tiếp với server bằng Rest API, mà cũng có thể cho phép client giao tiếp với remote server.

![](https://github.com/ngocdh411/90DaysDevOps/blob/main/Screenshot%202022-05-25%20151746.png)

**Docker Client**
Docker Client là một ứng dụng dòng lệnh có tên là docker cung cấp cho chúng ta giao diện dòng lệnh (CLI) để tương tác với Docker Server. Lệnh docker sử dụng Docker Rest API để gửi hướng dẫn đến local server hoặc remote server và hoạt động như giao diện chính mà chúng ta sử dụng để quản lý container của mình.

**Docker Server**
Docker server là một daemon có tên là dockerd. Daemon dockerd phản hồi các yêu cầu từ client thông qua Docker REST API và có thể tương tác với các daemon khác. Docker server cũng chịu trách nhiệm theo dõi vòng đời của các container.

**Docker object**
Có một số đối tượng mà bạn sẽ tạo và cấu hình để hỗ trợ triển khai container. Chúng bao gồm network, dung lượng lưu trữ, plugin và các đối tượng dịch vụ khác. Chúng ta sẽ không đề cập đến tất cả các đối tượng này ở đây, nhưng bạn nên nhớ rằng các đối tượng này là những mục mà chúng tôi có thể tạo và triển khai khi cần.

### Docker Hub
Docker Hub là một (SaaS) Docker container registry. Docker registry là kho lưu trữ (repository) mà chúng ta sử dụng để lưu trữ và phân phối các container image mà chúng ta tạo ra. Docker Hub là public registry Docker mặc định sử dụng cho việc quản lý image.

Nhớ rằng bạn có thể tạo và sử dụng một private Docker registry hoặc sử dụng một trong nhiều tùy chọn Cloud provider có sẵn. Ví dụ: bạn có thể sử dụng Azure Container Registry để lưu trữ container image để sử dụng trong một số Azure container-enabled service.
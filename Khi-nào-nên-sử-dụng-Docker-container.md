Như chúng ta đã thấy, Docker có một số tính năng để chúng ta sử dụng. Ở bài viết này, chúng ta sẽ xem xét những lợi ích mà Docker cung cấp cho các team Dev và Operations. Chúng ta cũng sẽ xem xét một số trường hợp mà Docker có thể không phải là lựa chọn tốt nhất.

Những khía cạnh này sẽ giúp bạn quyết định xem Docker có phù hợp với chiến lược containerization của bạn hay không.

Nhớ lại bài trước, có một số thách thức mà team của chúng ta phải đối mặt khi họ phát triển và publish portal theo dõi đơn hàng. Họ đang tìm kiếm một giải pháp để:
* Quản lý hosting environments một cách dễ dàng.
* Đảm bảo tính liên tục trong việc cung cấp phần mềm.
* Đảm bảo việc sử dụng hiệu quả phần cứng của server.
* Cho phép tính di động của các ứng dụng.

Docker là một giải pháp cho những yêu cầu này. Hãy xem xét tất cả những lợi ích mà chúng ta sẽ đề cập sau đây.

# Lợi ích của Docker
## Sử dụng hiệu quả phần cứng
Các container chạy mà không cần sử dụng máy ảo (VM). Như chúng ta đã thấy, vùng chứa dựa vào host kernel cho các chức năng như file system, quản lý mạng, process scheduling và quản lý bộ nhớ.

![image](https://user-images.githubusercontent.com/106132726/170416662-88b5a947-48b0-4b59-9cb7-151dc0bb4534.png)

So với máy ảo, chúng ta thấy rằng máy ảo yêu cầu cài đặt hệ điều hành để cung cấp các chức năng kernel cho các ứng dụng đang chạy bên trong máy ảo. Hãy nhớ rằng hệ điều hành của VM cũng yêu cầu không gian đĩa, bộ nhớ và thời gian CPU. Bằng cách loại bỏ VM và yêu cầu hệ điều hành bổ sung, chúng ta có thể giải phóng tài nguyên trên máy chủ và sử dụng nó để chạy các container khác.

## Cô lâp container
Docker container cung cấp các tính năng bảo mật để chạy nhiều container đồng thời trên cùng một host mà không ảnh hưởng đến nhau. Như đã thấy, chúng ta có thể cấu hình cả lưu trữ dữ liệu và cấu hình mạng để cô lập các container hoặc chia sẻ dữ liệu và kết nối giữa các container cụ thể. Hãy so sánh tính năng này với việc sử dụng máy ảo.

![image](https://user-images.githubusercontent.com/106132726/170417107-15585e61-b8f4-43f2-9d4a-3e8781a1a231.png)

Giả sử chúng ta có một máy chủ vật lý chạy hai máy ảo. Chúng tôi có ba ứng dụng mà chúng tôi muốn chạy cách ly với nhau. Chúng tôi quyết định triển khai ứng dụng đầu tiên trên VM 1 và ứng dụng thứ hai trên VM2 để tách hai ứng dụng khỏi nhau. Nếu bây giờ chúng tôi chọn cài đặt ứng dụng thứ ba, chúng tôi sẽ cần cài đặt một máy ảo khác để tiếp tục mô hình này.

## Tính di động của ứng dụng
Vùng chứa chạy hầu như ở mọi nơi, máy tính để bàn, máy chủ vật lý, máy ảo và trên đám mây. Khả năng tương thích thời gian chạy này giúp dễ dàng di chuyển các containerized app trong các môi trường khác nhau.

Vì các container có trọng lượng nhẹ nên chúng không bị chậm khi khởi động hoặc tắt máy như máy ảo. Khía cạnh này giúp cho việc triển khai lại và các kịch bản triển khai khác như tăng hoặc giảm quy mô diễn ra suôn sẻ và nhanh chóng.

## Cung cấp ứng dụng
Với Docker, container trở thành đơn vị được sử dụng để phân phối các ứng dụng. Khái niệm này đảm bảo rằng chúng ta có một định dạng container chuẩn hóa được sử dụng bởi cả developer và team vận hành. Các developer có thể tập trung vào việc phát triển phần mềm và team vận hành triển khai và quản lý phần mềm.

Chúng ta có thể sử dụng container trong mọi bước của hệ thống triển khai sau khi team Dev publish một phiên bản dựng ứng dụng. Các container là ứng cử viên lý tưởng để tích hợp liên tục và tăng tốc thời gian từ Dev lên Production.

## Quản lý môi trường hosting
Chúng ta cấu hình môi trường ứng dụng trong nội bộ vùng chứa. Việc này cung cấp sự linh hoạt cho team vận hành để quản lý môi trường của ứng dụng chặt chẽ hơn. Chúng ta có thể theo dõi các bản cập nhật hệ điều hành và áp dụng các bản vá bảo mật một lần và triển khai updated container nếu cần.

Chúng ta cũng có thể quản lý các ứng dụng cần cài đặt, cập nhật và xóa mà không ảnh hưởng đến các container khác. Mỗi container được tách biệt và có các giới hạn tài nguyên được chỉ định riêng biệt với các container khác.

## Cloud deployments
Docker container là kiến trúc container mặc định được sử dụng trong các dịch vụ container của Azure và được hỗ trợ trên nhiều nền tảng đám mây khác.

Ví dụ, bạn có thể triển khai Docker containers cho các Azure Container Instances, Azure App Service, và Azure Kubernetes Services. Mỗi tùy chọn này cung cấp cho bạn các tính năng và khả năng khác nhau. Azure container instances cho phép bạn tập trung vào việc thiết kế và xây dựng các ứng dụng của mình mà không cần quản lý cơ sở hạ tầng. Và khi bạn có nhiều containers để sắp xếp, Azure Kubernetes Service giúp bạn dễ dàng triển khai và quản lý việc triển khai container có quy mô lớn.

# Khi nào không nên sử dụng Docker container
Docker container cung cấp cho chúng ta nhiều lợi ích như đã trình bày ở trên. Tuy nhiên, các container có thể không phù hợp với tất cả các yêu cầu của bạn. Có một số khía cạnh cần lưu ý.

## Bảo mật và ảo hóa
Các container cung cấp một mức độ biệt lập. Tuy nhiên, các container cùng chia sẻ một OS kernel duy nhất, mà có thể trở thành một điểm tấn công duy nhất vào các container.

Chúng ta cũng cần tính đến các khía cạnh cấu hình như storage và network để đảm bảo rằng chúng ta xem xét tất cả các khía cạnh bảo mật. Ví dụ, tất cả các container sẽ sử dụng bridge network theo mặc định và có thể truy cập lẫn nhau thông qua địa chỉ IP.

Không phải tất cả các ứng dụng sẽ được hưởng lợi từ quá trình container hóa. Trong những trường hợp như vậy, việc sử dụng máy ảo có thể có ý nghĩa hơn.

## Giám sát dịch vụ
Việc quản lý các ứng dụng và container phức tạp hơn so với triển khai VM truyền thống. Các tính năng ghi nhật ký tồn tại cho chúng ta biết về trạng thái của các container đang chạy. Tuy nhiên, thông tin chi tiết hơn về các service bên trong container khó theo dõi hơn.

Ví dụ: Docker cung cấp cho chúng ta lệnh docker stats. Lệnh này trả về thông tin cho container như phần trăm sử dụng CPU, phần trăm sử dụng bộ nhớ, I / O được ghi vào đĩa, gửi và nhận dữ liệu mạng và process ID được assigned. Thông tin này hữu ích như một luồng dữ liệu tức thì, tuy nhiên không có sự tổng hợp nào được thực hiện vì dữ liệu không được lưu trữ. Chúng ta sẽ phải cài đặt phần mềm của bên thứ ba để thu thập dữ liệu có ý nghĩa trong một khoảng thời gian.

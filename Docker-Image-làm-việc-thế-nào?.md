Chúng ta đã từng nói rằng container image trở thành đơn vị chúng ta sử dụng để phân phối các ứng dụng. Chúng ta cũng đã đề cập rằng container ở định dạng tiêu chuẩn được cả developer và team vận hành sử dụng.

Ở đây chúng ta sẽ xem xét sự khác biệt giữa software, package và image được sử dụng trong Docker. Phân biệt được các khái niệm này sẽ giúp chúng ta hiểu rõ hơn về cách hoạt động của Docker image.

Chúng ta cũng sẽ thảo luận ngắn gọn về vai trò của OS chạy trên host và OS chạy trong container.

# Phần mềm được đóng gói trong 1 container
Phần mềm được đóng gói trong một container không giới hạn đối với các ứng dụng mà các developer xây dựng. Khi chúng ta nói về phần mềm, chúng ta đề cập đến application code, system packages, binaries, libraries, configuration files, và hệ điều hành đang chạy trong container.

Ví dụ: giả sử chúng ta đang phát triển một portal theo dõi đơn hàng mà các đại lý khác nhau của công ty sẽ sử dụng. Chúng ta cần xem xét toàn bộ phần mềm sẽ chạy ứng dụng web. Ứng dụng đang được xây dựng là ứng dụng .NET Core MVC và chúng ta dự định triển khai ứng dụng này bằng cách sử dụng Nginx làm reverse proxy server trên Ubuntu Linux. Tất cả các thành phần này là một phần của container image.

# Container image là gì?
Container image là một portable package có chứa phần mềm. Image này khi chạy sẽ trở thành container của chúng ta. Một đặc tính của container image là immutable, có nghĩa là, một khi image đã được build xong thì nó không thể thay đổi. Cách duy nhất để thay đổi 1 image là tạo ra 1 image mới. Tính năng này để đảm bảo rằng image được sử dụng trên Production chính là image mà chúng ta sử dụng ở các môi trường QA và Dev.

# Host OS là gì?
Host OS là hệ điều hành mà Docker engine chạy ở trên đó. Docker container chạy trên Linux chia sẻ host OS kernel và không yêu cầu 1 container OS miễn là binary có thể trực tiếp truy cập được vào OS kernel. 
![](https://github.com/ngocdh411/90DaysDevOps/blob/main/Screenshot%202022-05-25%20155626.png)

Tuy nhiên, Windows container cần 1 container OS. Container phụ thuộc vào OS kernel để quản lý các dịch vụ như file system, network management, process scheduling, và memory management.

# Container OS là gì?
Container OS là một OS mà OS đó là một phần của image được đóng gói. Chúng ta có thể đóng gói các phiên bản hệ điều hành Linux hoặc Windows khác nhau trong một container. Tính linh hoạt này cho phép chúng ta truy cập các tính năng cụ thể của hệ điều hành hoặc cài đặt phần mềm bổ sung mà các ứng dụng có thể sử dụng.
![](https://github.com/ngocdh411/90DaysDevOps/blob/main/Screenshot%202022-05-25%20160255.png)

Container OS được cách ly với host OS và là môi trường mà chúng ta triển khai và chạy ứng dụng của mình. Kết hợp với tính bất biến (immutable) của image, sự cô lập này có nghĩa là môi trường cho ứng dụng của chúng ta đang chạy trong quá develop cũng giống như trên Production. Nhìn hình ảnh trên, chúng ta đang sử dụng Ubuntu Linux làm container OS và hệ điều hành này không thay đổi từ quá trình development hoặc Production. Image mà chúng ta sử dụng luôn giống nhau.

# Stackable Unification File System (Unionfs) là gì?
Unionfs được sử dụng để tạo Docker image. Unionfs là một file system cho phép bạn xếp chồng một số thư mục, được gọi là các branch, theo cách mà nó xuất hiện như thể nội dung được hợp nhất. Tuy nhiên, nội dung được giữ riêng biệt. Unionfs cho phép bạn thêm và xóa các branch khi bạn xây dựng file system của mình.

![](https://github.com/ngocdh411/90DaysDevOps/blob/main/Screenshot%202022-05-25%20161025.png)

Ví dụ: giả sử chúng ta đang xây dựng một image cho ứng dụng web của mình. Chúng ta sẽ xếp lớp bản phân phối Ubuntu làm base image ở trên boot file system. Tiếp theo, chúng ta sẽ cài đặt Nginx và ứng dụng web. Chúng ta đang xếp lớp một cách hiệu quả Nginx và ứng dụng web lên trên image Ubuntu gốc. Lớp writable cuối cùng được tạo ra sau khi container được chạy từ image. Tuy nhiên, lớp này sẽ không còn tồn tại nếu container bị destroy.

# Base image là gì?
Base image là 1 image sử dụng Docker scratch image. Scratch image là 1 container image rỗng mà không tạo ra bất kì một lớp file system nào. Image này giả định ứng dụng mà chúng ta đang chạy có thể sử dụng trực tiếp host OS kernel.

# Parent image là gì?
Một parent image là 1 container image mà từ đó bạn tạo ra image của mình. Ví dụ, thay vì tạo ra 1 image từ đầu và từ đó cài đặt Ubuntu, chúng ta sẽ sử dụng 1 image based Ubuntu, thậm chí có thể sử dụng 1 image đã được cài đặt Nginx. Một parent image thường chứa 1 container OS.

# Sự khác nhau giữa base image và parent image
Cả hai loại image đều cho phép chúng ta tạo ra 1 image có thể tái sử dụng. Tuy nhiên, base image cho phép chúng ta kiểm soát nhiều hơn nội dung của final image. Một đặc tính của image là immutable, thế nên chúng ta chỉ có thể add thêm image mà không thể sửa xóa.

# Dockerfile là gì?
Dockerfile là 1 text file chứa instructions mà chúng ta sử dụng để build và run 1 Docker image. Các khía cạnh sau của image được xác định:
* Sử dụng base image hay parent image để tạo image mới.
* Các dòng lệnh để update base OS và cài đặt additional software.
* Build artifact để đưa vào 1 ứng dụng đã được phát triển.
* Các service như storage và network configuration.
* Các dòng lệnh để chạy khi container được khởi chạy.

Giả sử chúng ta đang tạo một Docker image cho trang web ASP.NET Core của mình. Dockerfile có thể giống như ví dụ sau:
![image](https://user-images.githubusercontent.com/106132726/170231462-17cfd216-778f-4151-a445-7f7ff23847cc.png)

Chúng ta sẽ không đề cập đến đặc tả tệp Dockerfile ở đây hoặc chi tiết của từng lệnh trong ví dụ trên. Tuy nhiên, lưu ý rằng có một số lệnh trong tệp này cho phép chúng ta thao tác với cấu trúc của image.

Chúng ta đã đề cập trước đó rằng Docker image sử dụng unionfs. Mỗi bước này sẽ tạo ra một container image được lưu trong bộ nhớ cache khi chúng ta tạo final container image. Những image tạm thời này được xếp lớp trên image trước đó và được trình bày dưới dạng image duy nhất sau khi tất cả các bước hoàn thành.

# Quản lý Docker image thế nào?
Docker image là những file lớn ban đầu được lưu trữ trên PC của bạn và chúng ta cần các công cụ để quản lý các file này.

Docker CLI cho phép chúng ta quản lý image bằng cách xây dựng, liệt kê, xóa và chạy chúng. Chúng ta quản lý Docker image bằng cách sử dụng docker client. Client không thực hiện các lệnh trực tiếp và gửi tất cả các truy vấn đến dockerd daemon.

# Build 1 image thế nào
Chúng ta sử dụng docker build command để build 1 Docker image. Giả định rằng chúng ta sử dụng Dockerfile trước đó để build 1 image.
> docker build -t temp-ubuntu .

Dưới đây là output được tạo ra từ build command.
![image](https://user-images.githubusercontent.com/106132726/170235134-4ea38706-f37c-49d4-8f7d-32d9bd162132.png)

Đừng lo lắng nếu bạn không hiểu output ở trên. Tuy nhiên, hãy lưu ý các bước được liệt kê trong output. Khi mỗi bước thực hiện, một layer mới sẽ được thêm vào image mà chúng ta đang xây dựng. Ngoài ra, hãy lưu ý rằng chúng ta thực hiện một số lệnh để cài đặt phần mềm và quản lý cấu hình. Ví dụ, trong bước 2, chúng ta chạy lệnh apt -y update và apt install -y để cập nhật hệ điều hành. Các lệnh này thực thi trong một container đang chạy được tạo cho bước đó. Khi lệnh đã chạy, container trung gian sẽ bị xóa. Image được lưu trong bộ nhớ cache bên dưới được lưu giữ trên build host và không bị xóa tự động. Sự tối ưu hóa này đảm bảo rằng các bản build sau này sẽ sử dụng lại những image này để tăng tốc thời gian build.

# Image tag là gì?
Image tag là 1 chuỗi văn bản được sử dụng để tạo phiên bản cho image.

Trong bản build ví dụ trước, hãy để ý thông báo của bản build cuối cùng có nội dung "Successfully tagged temp-ubuntu: latest". Khi build 1 image, chúng ta đặt tên và tùy chọn gắn thẻ hình ảnh bằng cách sử dụng command flag -t. Ở ví dụ trên, chúng ta đặt tên image sử dụng -t temp-ubuntu, và kết quả image được gắn thẻ temp-ubuntu. Image được gắn nhãn với thẻ mới nhất nếu bạn không chỉ định thẻ.

Một image có thể có nhiều thẻ được gán cho nó. Theo quy ước, phiên bản mới nhất của image được gán thẻ mới nhất và thẻ mô tả số phiên bản của image. Khi bạn phát hành phiên bản mới của image, bạn có thể gán lại thẻ mới nhất để tham chiếu đến image mới.

Đây là một ví dụ khác. Giả sử bạn muốn sử dụng .NET Core samples Docker images. Ở đây chúng tôi có bốn phiên bản nền tảng mà chúng tôi có thể lựa chọn:
* mcr.microsoft.com/dotnet/core/samples:dotnetapp
* mcr.microsoft.com/dotnet/core/samples:aspnetapp
* mcr.microsoft.com/dotnet/core/samples:wcfservice
* mcr.microsoft.com/dotnet/core/samples:wcfclient

# List image như thế nào?
Docker software tự động cấu hình một local image registry trên thiết bị của bạn. Bạn có thể xem các image trong registry này với câu lệnh docker images.
> docker images

Output sẽ trông như dưới đây:
![image](https://user-images.githubusercontent.com/106132726/170238972-5cc4cfbc-4666-451b-8ea5-1c16b1cd3443.png)

Lưu ý cách image được liệt kê với Name, Tag và Image ID. Nhớ lại rằng chúng ta có thể áp dụng nhiều label cho một image. Đây là một ví dụ như vậy. Mặc dù tên image khác nhau nhưng chúng ta có thể thấy các ID đều giống nhau.

Image ID là một cách hữu ích để xác định và quản lý image trong đó tên hoặc thẻ của image có thể không rõ ràng.

# Cách để xóa một image
Bạn có thể xóa image khỏi local docker registry bằng lệnh docker rmi. Xác định tên hoặc ID của image cần xóa. Ví dụ này xóa image cho ứng dụng web mẫu bằng cách sử dụng tên image:
> docker rmi temp-ubuntu:version-1.0

Bạn không thể xóa image nếu image đó vẫn được container sử dụng. Lệnh docker rmi trả về một thông báo lỗi, trong đó liệt kê container dựa trên image.

 
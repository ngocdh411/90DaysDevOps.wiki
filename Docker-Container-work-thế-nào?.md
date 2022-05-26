Nhắc lại một chút, chúng ta đã biết container trở thành đơn vị mà mình sử dụng để phân phối ứng dụng. Chúng ta cũng đã biết rằng container ở định dạng chuẩn hóa được cả developer và team vận hành cùng sử dụng.

Trong ví dụ ở loạt bài trước, bạn đang phát triển một portal theo dõi đơn hàng mà các đại lý khác nhau của công ty bạn sẽ sử dụng. Với Docker image được xây dựng, team vận hành của bạn hiện chịu trách nhiệm triển khai, phát hành các bản cập nhật và quản lý portal theo dõi đơn đặt hàng.

Trong bài trước, bạn đã xem cách Docker image được build. Ở bài này, bạn sẽ xem xét một chút về vòng đời của Docker container và cách quản lý các container. Bạn cũng sẽ xem xét cách cấu hình lưu trữ dữ liệu và các tùy chọn mạng cho container của mình.

# Quản lý Docker container
Docker container có lifecycle mà qua đó chúng ta có thể quản lý và theo dõi trạng thái của container.

![image](https://user-images.githubusercontent.com/106132726/170404054-6cdb7f0e-b485-4e59-a7af-df2a0c035c58.png)

Chúng ta sử dụng run command để container ở trạng thái run. Bạn có thể khởi động lại 1 container đang ở trạng thái running. Khi khởi động lại container, thì container sẽ nhận được một tín hiệu termination để cho phép mọi tiến trình đang chạy có thể tắt trước khi kernel của container được terminated.

Một container được coi là ở trong trạng thái running cho đến khi nó bị pause, stop hoặc kill. Tuy nhiên, 1 container cũng có thể tự thoát ra khỏi trạng thái run. Một container có thể tự thoát khi quá trình running hoàn thành, hoặc nếu tiến trình chuyển sang trạng thái lỗi.

Để pause 1 running container, chúng ta sử dụng pause command. Lệnh này sẽ pause tất cả các process trong container.

Để stop 1 running container, chúng ta sử dụng stop command. Lệnh stop sẽ gửi 1 tín hiệu termination đến cho tất cả các process đang chạy, và sau khi tất cả các process được stop hết, thì kernel của container sẽ được terminate.

Để gửi 1 kill signal nếu bạn cần terminate container, chúng ta sử dụng kill command. Các process đang running sẽ không capture được tín hiệu kill này, chỉ có kernel của container capture được. Sau đó, lệnh kill sẽ buộc kết thúc các process đang làm việc ở trong container.

Cuối cùng, để xóa 1 container đang ở trạng thái Stopped, hãy sử dụng remove command. Sau khi xóa 1 container, tất cả các data được lưu trữ trong container cũng sẽ bị xóa theo.

# View available containers
Để liệt kê ra các running container, chúng ta sử dụng docker ps command. Để check được tất cả container ở tất cả các trạng thái, chúng ta thêm -a vào sau docker ps. Ví dụ:
> docker ps -a

Output:

![image](https://user-images.githubusercontent.com/106132726/170405759-e5db4ee7-2a87-48a1-a6c8-916d98e2c992.png)

Có 3 mục chúng ta cần xem qua ở output:
* Image name được liệt kê trong cột IMAGE, ở ví dụ trên là tmp-ubuntu: latest. Lưu ý là bạn được phép tạo nhiều container từ cùng một image. Tính năng này là một tính năng quản lý mạnh mẽ mà bạn sử dụng để cho phép mở rộng quy mô trong các giải pháp của mình.
* Trạng thái của container được liệt kê trong cột STATUS. Trong ví dụ này, bạn có một container đang running và một container đã exitted. Trạng thái của container thường là chỉ báo đầu tiên của bạn về tình trạng của container.
* Tên của container được liệt kê trong cột NAMES. Ngoài CONTAINER ID trong cột đầu tiên, các container cũng sẽ nhận được một cái tên. Trong ví dụ này, bạn đã không cung cấp tên cho từng container và kết quả là Docker đã đặt tên ngẫu nhiên cho container. Để đặt tên rõ ràng cho container, chúng ta sử dụng flag --name, và sử dụng lệnh run.

# Tại sao container cần phải có tên?
Tính năng này cho phép bạn chạy nhiều phiên bản container của cùng một image. Tên container là duy nhất, có nghĩa là nếu bạn chỉ định tên, tên đó không thể được sử dụng lại để tạo container mới. Cách duy nhất để sử dụng lại một tên cụ thể là xóa container trước đó.

# Run 1 container
Để start 1 container, chúng ta chạy lệnh docker run. Bạn chỉ cần chỉ định image sẽ chạy với tên hoặc ID của nó để khởi chạy container từ image. Ví dụ, để chạy container với trang web của chúng tôi ở background, chúng ta thêm flag -d sau lệnh docker run.
> docker run -d tmp-ubuntu

Trong trường hợp này, lệnh chỉ trả về ID của container mới. Sau khi image được chỉ định để chạy, Docker tìm image, tải container từ image và thực hiện lệnh được chỉ định làm entry point.

# Pause 1 container
Để pause 1 container, chúng ta chạy lệnh docker pause. Ví dụ:
> docker pause happy_wilbur

Pause 1 container sẽ tạm dừng tất cả các process ở trong container. Lệnh này cho phép container tiếp tục các quá trình ở giai đoạn sau. Lệnh docker unpause sẽ bỏ tạm dừng tất cả các process ở trong container.

# Restart 1 container
Để restart container, chúng ta chạy lệnh docker restart. Ví dụ:
> docker restart happy_wilbur

Container nhận 1 stop command, theo sau đó là 1 start command. Nếu container không phản hồi lệnh stop command, thì 1 kill signal sẽ được gửi đi.

# Stop 1 container
Để stop 1 running container, chúng ta chạy lệnh docker stop. Ví dụ:
> docker stop happy_wilbur

Stop command sẽ gửi 1 tín hiệu termination đến container và process đang running trong container.

# Remove 1 container
Để xóa 1 container, chúng ta chạy lệnh docker rm. Ví dụ:
> docker rm happy_wilbur

Sau khi bạn xóa container, tất cả data ở trong container sẽ được hủy. Chúng ta chỉ nên coi container là nơi lưu trữ dữ liệu tạm thời khi nghĩ đến việc lưu trữ dữ liệu.

# Cấu hình storage cho Docker container
Giả sử portal theo dõi của bạn tạo log file trong thư mục con ở thư mục gốc của ứng dụng; nghĩa là trực tiếp đến file system của container. Khi ứng dụng của bạn ghi dữ liệu vào log file, hệ thống sẽ ghi dữ liệu vào writable container layer.

Mặc dù cách tiếp cận này hiệu quả, nhưng thật không may, nó có một số nhược điểm.
* Container storage chỉ là tạm thời: Log file sẽ không tồn tại giữa các container instances. Ví dụ, giả định rằng bạn stop và remove 1 container. Khi bạn khởi chạy 1 container instance mới, thì instance mới đó sẽ dựa trên image được chỉ định, và tất cả những data trước đó sẽ bị thiếu. Hãy nhớ rằng, tất cả data trong một container sẽ bị hủy cùng với container khi bạn remove 1 container.
* Container storage gắn liền với host machine ở bên dưới: Truy cập hoặc di chuyển log file từ 1 container là rất khó bởi vì container được gắn liên với host machine. Bạn sẽ phải kết nối tới container instance để truy cập file.
* Container storage drives kém hiệu suất hơn: Container triển khai một storage driver để cho phép ứng dụng ghi dữ liệu. Driver này giới thiệu một tính năng bổ sung trừu tượng để giao tiếp với OS kernel và hiệu suất kém hơn so với việc ghi trực tiếp vào hệ thống host filesystem.

Container có thể sử dụng hai tùy chọn để duy trì dữ liệu. Tùy chọn đầu tiên là sử dụng volume và tùy chọn thứ hai là bind mount.

## Volume
Volume được lưu trữ trên host filesystem tại một vị trí thư mục cụ thể. Chọn một thư mục mà bạn biết rằng dữ liệu sẽ không bị sửa đổi bởi các non-Docker processes.

Docker tạo và quản lý volume mới bằng cách chạy lệnh docker volume create. Lệnh này có thể tạo thành một phần Dockerfile, có nghĩa là bạn có thể tạo volume như một phần của quá trình tạo container. Docker sẽ tạo volume nếu nó không tồn tại khi bạn cố gắng mount volume vào một container lần đầu tiên.

Volume được lưu trữ trong các thư mục trên host filesystem. Docker sẽ mount và quản lý các volume trong container. Sau khi mount, các volume này được cách ly khỏi host machine.

Nhiều container có thể đồng thời sử dụng cùng các volume. Các volume cũng không tự động bị xóa khi một container ngừng sử dụng volume.

## Bind mount
Bind mount về mặt khái niệm thì cũng giống như volume, tuy nhiên, thay vì sử dụng một thư mục cụ thể, bạn có thể mount bất kỳ tệp hoặc thư mục nào trên host machine.

Bind mount có chức năng hạn chế so với volume, và mặc dù chúng hoạt động hiệu quả hơn, chúng phụ thuộc vào host có cấu trúc thư mục cụ thể. Content của file có thể sẽ được host thay đổi và được sử dụng bởi cả container và host. Ví dụ, bind mount storage option sẽ là lựa chọn tốt nhất cho phép host và container chia sẻ tệp để quản lý độ phân giải của máy chủ định danh, ví dụ: file resolve.conf trên Linux.

Volume được coi là chiến lược lưu trữ dữ liệu được ưu tiên sử dụng với container.

# Docker container network configuration
Cấu hình mạng Docker mặc định cho phép cô lập các vùng chứa trên Docker host. Tính năng này cho phép bạn xây dựng và cấu hình các ứng dụng có thể giao tiếp an toàn với nhau.

Docker cung cấp ba cấu hình mạng được định cấu hình trước:
* Bridge
* Host
* none

Bạn chọn cấu hình mạng nào trong số các cấu hình mạng này để áp dụng cho container của mình tùy thuộc vào yêu cầu mạng của container đó.

## Bridge network
Bridge network là cấu hình mặc định được áp dụng cho các container khi khởi chạy mà không chỉ định bất kỳ cấu hình mạng bổ sung nào. Mạng này là mạng nội bộ, riêng tư được container sử dụng và cách ly container network khỏi Docker host network.

Mỗi container trong bridge network được gán một địa chỉ IP và subnet mask với hostname mặc định là tên của container. Các container được kết nối với bridge network mặc định được phép truy cập các container khác kết nối với bridge network bằng địa chỉ IP. Bridge network không cho phép giao tiếp giữa các container bằng cách sử dụng hostnames.

Mặc định, Docker không publish bất kì container port nào. Để bật port mapping giữa các container ports và các Docker host ports, hãy sử dụng Docker port--publish flag. Publish flag cấu hình hiệu quả 1 firewall rule để map các ports.

Trong ví dụ này, portal theo dõi của bạn có thể truy cập được đối với khách hàng đang duyệt đến port 80. Bạn sẽ phải map port 80 từ container đến một port có sẵn trên host. Bạn có port 8080 đang mở trên host, cho phép set flag như dưới:
> --publish 8080:80

Bất kì khách hàng nào truy cập đến Docker host IP và port 8080 có thể truy cập tracking portal.

## Host network
Host network cho phép bạn chạy trực tiếp container trên host network. Cấu hình này loại bỏ hiệu quả sự cô lập giữa host và container ở cấp độ network. Ở ví dụ trên, giả sử bạn quyết định thay đổi cấu hình mạng thành host network option. Portal tracking của bạn vẫn có thể truy cập được bằng cách sử dụng host IP. Bây giờ bạn có thể sử dụng port 80 thay vì một mapped port khác. Hãy nhớ rằng container chỉ có thể sử dụng các port chưa được host sử dụng.

## None network
Để tắt kết nối mạng cho container, hãy sử dụng None network option.

## Các cân nhắc về hệ điều hành
Hãy nhớ rằng có sự khác biệt giữa các hệ điều hành máy tính để bàn đối với các tùy chọn cấu hình mạng Docker. Ví dụ: Docker0 network interface không khả dụng trên macOS khi sử bridge network và việc sử dụng cấu hình host network không được hỗ trợ cho cả máy tính để bàn Windows và macOS.

Những khác biệt này có thể ảnh hưởng đến cách các developer cấu hình quy trình làm việc của họ để quản lý việc phát triển container.

# Trách nhiệm của 1 DevOps engineer
Nó đã được đề cập ngắn gọn trong bài viết đầu tiên nhưng bây giờ chúng ta phải đi sâu hơn vào khái niệm này và hiểu rằng có hai phần chính khi tạo một ứng dụng. Chúng ta có phần Phát triển, nơi các nhà phát triển phần mềm lập trình ứng dụng và thử nghiệm nó. Sau đó, chúng ta có phần Vận hành nơi ứng dụng được triển khai và duy trì trên máy chủ.

# DevOps là sự liên kết giữa phát triển và vận hành
Để hiểu rõ hơn về DevOps hoặc các nhiệm vụ mà kỹ sư DevOps sẽ thực hiện, chúng ta cần hiểu các công cụ hoặc quy trình và tổng quan về chúng và cách chúng kết hợp với nhau.

Mọi thứ bắt đầu với ứng dụng! Bạn sẽ thấy rất nhiều điều xuyên suốt rằng đó là tất cả về ứng dụng khi nói đến DevOps.

Các nhà phát triển sẽ tạo một ứng dụng, điều này có thể được thực hiện với nhiều công nghệ khác nhau và chúng ta đi sâu vào vấn đề này sau. Điều này cũng có thể liên quan đến nhiều ngôn ngữ lập trình khác nhau, build tools, code repository, v.v.

Là một kỹ sư DevOps, bạn sẽ không phải lập trình ứng dụng nhưng hiểu rõ về các khái niệm về cách hoạt động của một nhà phát triển cũng như các hệ thống, công cụ và quy trình mà họ đang sử dụng là chìa khóa thành công.

Ở cấp độ rất cao, bạn sẽ cần biết cách ứng dụng được cấu hình để nói chuyện với tất cả các dịch vụ hoặc dịch vụ dữ liệu được yêu cầu của nó và sau đó cũng đưa ra yêu cầu về cách thức này có thể hoặc nên được test như thế nào.

Ứng dụng sẽ cần được triển khai ở một nơi nào đó, hãy để nó thật đơn giản trong phạm vi bài viết này và biến nó thành một server. Sau đó, khách hàng hoặc người dùng cuối truy cập vào ứng dụng đã được tạo.

Máy chủ này cần chạy ở đâu đó, on-premises, public cloud, serverless (chúng ta sẽ không đề cập đến serverless ở đây nhưng nó là một tùy chọn và ngày càng nhiều doanh nghiệp đang hướng tới cách này). Ai đó cần tạo và cấu hình các máy chủ này và chuẩn bị sẵn sàng cho ứng dụng chạy. Bạn với tư cách là một kỹ sư DevOps sẽ phải triển khai và cấu hình cho các máy chủ này.

Các máy chủ này chạy một hệ điều hành và nói chung đây sẽ là Linux và chúng ta đề cập đến một số kiến ​​thức nền tảng mà bạn nên đạt được trong loạt bài này.

Cũng có thể là chúng ta cần giao tiếp với các dịch vụ khác trong mạng hoặc môi trường của mình, vì vậy chúng ta cũng cần phải có kiến ​​thức về mạng và cấu hình ở 1 mức độ nào đó. Một lần nữa, tôi sẽ trình bày chi tiết hơn về vấn đề này trong một phần dành riêng nói về tất cả những thứ về DNS, DHCP, Cân bằng tải, v.v.

# Jack of all trades, Master of none
Bạn không cần phải là một chuyên gia về Mạng hoặc Cơ sở hạ tầng, nhưng bạn cần có kiến thức nền tảng về cách bắt đầu và vận hành mọi thứ và nói chuyện với nhau, giống như có thể có kiến thức nền tảng về ngôn ngữ lập trình nhưng bạn không cần phải là developer. Tuy nhiên, bạn có thể bước vào lĩnh vực này với tư cách là một chuyên gia trong một lĩnh vực và đó là một bước chân tuyệt vời để thích nghi với các lĩnh vực khác.

Bạn cũng có thể sẽ không phải tiếp quản việc quản lý các server hoặc app hàng ngày.

Chúng ta đã nói về server nhưng có khả năng là ứng dụng của bạn sẽ được phát triển để chạy dưới dạng container. Phần lớn ứng dụng này vẫn chạy trên server nhưng bạn cũng sẽ cần hiểu không chỉ về ảo hóa, IaaS, mà còn cả containerization. Trọng tâm trong 90 ngày này sẽ hướng đến các container nhiều hơn.

# High Level Overview
Một bên là chúng tôi yêu cầu các developer của mình tạo ra các tính năng và chức năng mới (cũng như các bản sửa lỗi) cho ứng dụng.

Ở phía bên kia, chúng tôi có một số loại môi trường, cơ sở hạ tầng hoặc máy chủ được cấu hình và quản lý để chạy ứng dụng này và giao tiếp với tất cả các dịch vụ cần thiết của nó.

Một câu hỏi lớn là làm cách nào để chúng tôi đưa những tính năng và bản sửa lỗi đó vào Production của mình và cung cấp cho người dùng cuối?

Làm cách nào để chúng tôi phát hành phiên bản ứng dụng mới? Đây là một trong những nhiệm vụ chính của kỹ sư DevOps và điều quan trọng ở đây là không chỉ tìm ra cách thực hiện việc này một lần mà chúng ta cần thực hiện việc này liên tục và theo cách tự động, hiệu quả và cũng cần phải bao gồm cả thử nghiệm!

Bài hôm nay đến đây thôi, hy vọng điều này hữu ích. Trong vài ngày tới, chúng ta sẽ đi sâu hơn một chút vào một số lĩnh vực khác của DevOps và sau đó chúng ta sẽ đi sâu về công cụ và quy trình cũng như lợi ích của các tool và process này.

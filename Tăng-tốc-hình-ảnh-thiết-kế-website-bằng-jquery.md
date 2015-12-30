Tăng tốc hình ảnh thiết kế website bằng jquery

Thiết kế web rất chú trọng đến thời gian tải của hình ảnh, một website có tốc độ sẽ giữ chân được độc giả. Đây là vấn đề mà các công ty thiết kế web thương rất băn khoản và muốn tìm ra giải pháp tối ưu nhất . Bài viết này, sẽ giới thiệu đến bạn đọc một cách đơn giản mà hiệu quả để tối ưu hóa tốc độ tải hình ảnh của thiết kế web.
>> [thiết kế website nhà hàng ](http://onme.vn/thiet-ke-website-nha-hang-tk264.html)
Xu hướng thiết kế web có giao diện toàn màn hình với hình ảnh lớn chất lượng nhằm đáp ứng các màn hình có độ phân giải cao rất phổ biến. Chính vì thế, nhu cầu tải trang web nhanh với khối lượng hình ảnh lớn này rất nan giải. Để đáp ứng nhu cầu này, chúng tôi đã tìm ra giải pháp giúp cải thiện tốc độ tải hình ảnh, tăng tốc độ tải trang web.
>> [thiết kế website khách sạn](http://onme.vn/thiet-ke-website-khach-san-tk269.html)
Tốc độ tải trang ảnh hưởng rất nhiều đến người dùng và là yếu tố xếp hạng quan trọng mà google đánh giá cao.

Theo truyền thống muôn thuở chúng ta có cách load ảnh như thế này:

<ul>
<li><img id=”” alt=”” src=””></li>
<li><img id=”” alt=”” src=””></li>
</ul>

Để tối ưu hiệu quả, bạn cần phải “khác người” một chút và sửa lại như thế này:

<ul>
<li>< id=”” ></li>
<li>< id=”” ></li>
</ul>

Vấn đề là cần phải thêm chút jQuery cho đoạn trên 

$(‘img’).lazyload();
$("img").lazyload({ threshold : 200 });
$("img").lazyload({ placeholder : "img/grey.gif" });

Xem thêm : [thiết kế website du lịch](http://onme.vn/thiet-ke-website-du-lich-c3.html)

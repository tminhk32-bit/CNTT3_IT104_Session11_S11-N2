\## Chiều cao phần đầu trang:



\- \*\*390 px:\*\* \~168 px 

\- \*\*768 px:\*\* \~113.6 px 

\- \*\*1024 px:\*\* \~72 px 

\- \*\*1280 px:\*\* \~72 px 



\## Bề rộng nhỏ nhất để ba khối nằm gọn một hàng và lý do khác 768 px:



\- \*\*Bề rộng nhỏ nhất:\*\* Cần kiểm tra trực tiếp trên trình duyệt bằng chế độ thiết bị vì môi trường hiện tại không chạy DevTools/layout thực tế để chốt chính xác từng pixel.



\- \*\*Vì sao khác 768 px:\*\* Ở mốc `768 px`, `.site-header` chuyển sang `flex-direction: row` và có `flex-wrap: wrap`. Tổng bề rộng nội dung tối thiểu của ba khối \*\*Lông Vũ\*\*, \*\*ô tìm sân\*\* và \*\*4 liên kết điều hướng\*\*, cộng với `padding` ngang và `gap` giữa các khối, vượt quá `768 px`. Do đó khối `.site-nav` bị đẩy xuống hàng thứ hai cho đến khi khung nhìn đủ rộng để cả ba khối cùng nằm trên một hàng.


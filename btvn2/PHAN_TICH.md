# Phân tích lỗi: báo cáo bảng giá

## 1\. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

\-còn lệnh thay đổi niêm yết là: (prices.sort(reverse=True)) làm thay đổi trực tiếp thứ tự niêm yết của list prices gốc.

\-cách viết lại: {

&#x20;   def top\_prices(prices, k):

&#x20;   	prices.sort(prices, reverse=True)

&#x20;   	return prices\[:k]}

\-ý 3 e chx biết làm ạ :((

## 2\. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)

\-nó sẽ báo lỗi (TypeError: 'NoneType' object is not subscriptable)

## 3\. Bản sao trong average\_price

với gian hàng 100000 copy = prices\[:] tạo ra thêm 1 list gồm 100000 phần tử



## 4\. ZeroDivisionError và cách sửa

vì nơi phát xin ra lỗi **ZeroDivisionError** là khi prices là 1 list rỗng = 0, dẫn tới phép chia total/0 thì sẽ phát sinh ra lỗi

còn cách sửa chần validate 

&#x09;if not prices:

&#x20;  	   return None

## 5\. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết

không vì hai biến đầu cùng trỏ đến một 1 list trong bộ nhớ 

câu lệnh discounted\[i] = discounted\[i] \* (100 - percent) // 100



## 6\. Cách viết cheapest\_after\_discount với bộ nhớ phụ O(1)

**def cheapest\_after\_discount(prices, percent):**

&#x20;   **if not prices:**

&#x20;       **return None**

&#x20;   **best = None**

&#x20;   **for p in prices:**

&#x20;       **discounted\_price = p \* (100 - percent) // 100**

&#x20;       **if best is None or discounted\_price < best:**

&#x20;           **best = discounted\_price**

&#x20;   **return best**

## 7\. Bảng độ phức tạp sau khi sửa

|Hàm|Thời gian|Bộ nhớ phụ|
|-|-|-|
|`top\_prices`|0(n log n)|0(n)|
|`average\_price`|0(n)|0(1)|
|`cheapest\_after\_discount`|0(n)|0(1)|




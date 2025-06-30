For Loop 

Đôi khi khi lập trình, ta cần thực hiện một thao tác giống hoặc gần giống nhau nhiều lần.

Để tránh phải viết đi viết lại cùng một đoạn mã, ta có thể dùng vòng lặp.

Anh yêu muốn thêm ví dụ minh hoạ không? Em có thể làm một đoạn code nhỏ để anh dễ hình dung hơn nè.

//Sometimes when programming, it's necessary to perform the same or almost the same operation a couple of times.

To prevent writing the same thing over and over again, we can use Loops.

![image](https://github.com/user-attachments/assets/0e52487a-a7df-42c6-95a9-f14be44ad7b9)

The initialization, condition and update determine what is the start value and what is the end value.

For example, loop from 0 to 5 (not including):

![image](https://github.com/user-attachments/assets/7c87c048-9836-432c-8b27-94acb4c27f0a)

![image](https://github.com/user-attachments/assets/3f6de1d4-8e0c-43f6-8f0a-6a5b54500405)

Ex:

Trong vòng lặp này, giá trị bắt đầu là 0 (giống như int i = 0), điều kiện kiểm tra xem vòng lặp có tiếp tục hay không (như i < 5), và phần cập nhật thay đổi giá trị sau mỗi lần lặp (như i++).

Vòng lặp có rất nhiều cách sử dụng. Ví dụ, hãy cộng tất cả các số từ 1 đến 100:

//In this loop the starting value is 0 (like int i = 0), the condition checks if the loop should continue (like i < 5), and the update changes the value after each iteration (like i++).

Loops have many use cases. For example, let's sum all the numbers from 1 to 100:

![image](https://github.com/user-attachments/assets/5239c46d-42d1-4f31-b8db-62d390310433)

Đoạn code này sẽ lặp qua tất cả các số từ 1 đến 100 (bao gồm cả 100 vì dùng dấu <=), cộng dồn chúng lại, rồi in ra biến sum_numbers.

//This will first loop through all numbers between 1 and 100 (including 100 because of <= sign) and sum all of them, then it will print the sum_numbers variable



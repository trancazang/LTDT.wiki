Dự tiệc

Trong một buổi tiệc có n người tham dự trong đó có một số cặp đã bắt tay với nhau.

Hỏi mỗi người đã bắt tay bao nhiêu lần. Dĩ nhiên, một người không thể tự bắt tay với chính mình và ta được biết rằng hai người chỉ bắt tay với nhau nhiều nhất 1 lần.

Đầu vào

Dữ liệu đầu vào được đọc từ bàn phím (stdin) với định dạng sau:

Dòng đầu tiên gồm hai số nguyên n và m cách nhau một khoảng trắng với n là số người và m là tổng số lần bắt tay quan sát được.
m dòng kế tiếp, mỗi dòng chứa 2 số nguyên a b cách nhau một khoảng trắng ý nói rằng người a và người b đã bắt tay với nhau.
Đầu ra

In ra màn hình (stdout) số lần bắt tay của từng người theo thứ tự từ 1 đến n, mỗi người 1 dòng.
Xem chi tiết trong phần ví dụ.
```ruby
#include <stdio.h>
#define MAX_N 100
int main(){
    int n;
    scanf("%d", &n);
    int A[100][100];
    for (int i = 1; i <= n; i++){
        for (int j = 1; j <= n; j++)
        scanf("%d",&A[i][j]);
    }

    for (int i = 1; i <= n; i++){
        for (int j = 1; j <= n; j++){
            if(A[i][j] !=0)
            printf("%d has sent %d email(s) to %d.\n", i, A[i][j],j);
        }

    }

}
```
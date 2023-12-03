Lớp học phần LTDT có n sinh viên (giả sử được đánh số từ 1 đến n). Hai sinh viên trong lớp có thể quen biết nhau, nếu a quen biết b thì b cũng quen biết a và ngược lại; không có sinh viên nào quen biết với chính bản thân họ. Một sinh viên trong lớp có thể không quen biết sinh viên nào hoặc quen biết một sinh viên hoặc quen biết nhiều sinh viên trong lớp.

Hãy viết chương trình in ra màn hình số lượng người quen của một sinh viên nào đó (x), giả sử có 5 sinh viên, mối quan hệ quen biết giữa các sinh viên được thể hiện như bảng sau:

Trong ví dụ trên: sinh viên 1 quen biết với sinh viên 2, 3, 4, 5; sinh viên 2 quen biết với sinh viên 1, 3;



Đầu vào (Input):

 Dữ liệu đầu vào được đọc từ bàn phím (stdin) với định dạng sau:

 Dòng đầu tiên là 1 số nguyên n tương ứng với số sinh viên trong lớp.

 n dòng kế tiếp, mỗi dòng chứa n số (mỗi số có giá trị là 0 hoặc 1), cách nhau một khoảng trắng.

 Dòng cuối cùng là 1 số nguyên x tương ứng với sinh viên thứ x.

Ví dụ:

3
0 1 0
1 0 1
0 1 0

2

 Dòng đầu tiên: n = 3, lớp có 3 sinh viên.

 n dòng tiếp theo:

  0 1 0: Sinh viên thứ 1 quen biết sinh viên thứ 2.

  1 0 1: Sinh viên thứ 2 quen biết sinh viên thứ 1 và quen biết sinh viên thứ 3.

  0 1 0: Sinh viên thứ 3 quen biết sinh viên thứ 2.

 Dòng cuối cùng: x=2, sinh viên thứ x, tìm số người quen của x.
```ruby
#include <stdio.h>
#define MAX_N 100
int main(){
    int n, x;
    scanf("%d", &n);
    int A[100][100];
    for (int i = 1; i <= n; i++){
        for (int j = 1; j <= n; j++)
        scanf("%d",&A[i][j]);
    }
    
    scanf("%d",&x);
    
    int count = 0;
    for (int i = 1; i <= n; i++){
        if(A[x][i] == 1) count++;
    }
    
    printf("%d:%d",x,count);
}
```
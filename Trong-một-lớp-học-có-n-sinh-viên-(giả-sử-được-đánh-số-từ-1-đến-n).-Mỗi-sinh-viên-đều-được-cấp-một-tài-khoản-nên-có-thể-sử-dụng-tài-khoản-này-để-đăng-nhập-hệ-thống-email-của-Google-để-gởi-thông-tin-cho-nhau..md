Trong một lớp học có n sinh viên (giả sử được đánh số từ 1 đến n). Mỗi sinh viên đều được cấp một tài khoản nên có thể sử dụng tài khoản này để đăng nhập hệ thống email của Google để gởi thông tin cho nhau.

Giả sử không có ai tự gởi email cho chính mình cả và sinh viên A có thể gởi cho sinh viên B nhiều email khác nhau.

Hãy tìm xem sinh viên X nào đó đã gởi email cho những sinh viên nào.

Đầu vào

Dữ liệu đầu vào được đọc từ bàn phím (stdin) với định dạng sau:

Dòng đầu tiên gồm hai số nguyên n và m cách nhau một khoảng trắng với n là số người và m là tổng số lần gởi email đi.
m dòng kế tiếp, mỗi dòng chứa 2 số nguyên a b cách nhau một khoảng trắng ý nói rằng sinh viên a đã gởi 1 email cho sinh viên b.
Dòng cuối cùng chứa số nguyên X - sinh viên đã gởi email. 
Đầu ra

In ra màn hình (stdout) những sinh viên đã từng nhận email của X, theo thứ tự tăng dần, mỗi người cách nhau 1 khoảng trắng.
Xem chi tiết trong phần ví dụ. Trong ví dụ đầu, X = 2, sinh viên 2 đã từng gởi email cho sinh viên 1 và 3. Vì thế, in ra 1 3.

```ruby
#include <stdio.h>
#define Max_E 100
typedef struct {
	int A[Max_E][Max_E];
	int n,m;
}Graph;

void init_graph(Graph *G, int n){
	int i,j;
	G->n = n;
	for(i=1; i<= G->n; i++)
	for(j=1; j <= G->n; j++)
		G->A[i][j] = 0;
}

void add_edges(Graph *G, int x, int y){
	G->A[x][y] = 1;

}

int main(){
	int n,m,a,b,x;
	int i;
	Graph G;
	//freopen("dothi.txt","r",stdin);
	scanf("%d%d", &n,&m);
	init_graph(&G, n);
	//doc do thi
	for( i = 0; i < m; i++){
	    scanf("%d%d",&a,&b);
		add_edges(&G,a,b);
	}
	scanf("%d",&x);
	for(i = 1; i<= n; i++){
        if(G.A[x][i] == 1)
        printf("%d ",i);
	}
	
}
```
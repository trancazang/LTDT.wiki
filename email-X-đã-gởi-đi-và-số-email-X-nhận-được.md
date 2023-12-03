Gởi email

Trong một lớp học có n sinh viên (giả sử được đánh số từ 1 đến n). Mỗi sinh viên đều được cấp một tài khoản nên có thể sử dụng tài khoản này để đăng nhập hệ thống email của Google để gởi thông tin cho nhau.

Giả sử không có ai tự gởi email cho chính mình cả và người A có thể gởi cho người B nhiều email khác nhau.

Hãy tính xem một người X nào đó đã gởi đi bao nhiêu email và nhận được bao nhiêu email.

Đầu vào

Dữ liệu đầu vào được đọc từ bàn phím (stdin) với định dạng sau:

Dòng đầu tiên gồm hai số nguyên n và m cách nhau một khoảng trắng với n là số người và m là tổng số lần gởi email đi.
m dòng kế tiếp, mỗi dòng chứa 2 số nguyên a b cách nhau một khoảng trắng ý nói rằng người a đã gởi 1 email cho người b.
Dòng cuối cùng chứa số nguyên X - người cần tính số email gởi đi và số email nhận được. 
Đầu ra

In ra màn hình (stdout) email X đã gởi đi và số email X nhận được, hai số trên cùng 1 dòng và cách nhau 1 khoảng trắng.
Xem chi tiết trong phần ví dụ.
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
	G->A[x][y] += 1;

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
	int sent = 0;
	int received = 0;
	for(i = 1; i<= n; i++){
	sent += G.A[x][i];
	received +=  G.A[i][x];
	}
	printf("%d %d", sent, received);
}
	
```
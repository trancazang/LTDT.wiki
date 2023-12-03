Trong một lớp học có n sinh viên (giả sử được đánh số từ 1 đến n). Mỗi sinh viên đều được cấp một tài khoản nên có thể sử dụng tài khoản này để đăng nhập hệ thống email của Google để gởi email cho nhau.

Giả sử không có ai tự gởi email cho chính mình cả và người A có thể gởi cho người B nhiều email khác nhau.

Hãy tìm người đã nhận nhiều email nhất.

Đầu vào

Dữ liệu đầu vào được đọc từ bàn phím (stdin) với định dạng sau:

Dòng đầu tiên gồm hai số nguyên n và m cách nhau một khoảng trắng với n là số người và m là tổng số lần gởi email đi.
m dòng kế tiếp, mỗi dòng chứa 2 số nguyên a b cách nhau một khoảng trắng nói rằng người a đã gởi 1 email cho người b.
Đầu ra

In ra màn hình (stdout) người đã nhân nhiều email nhất và số email người đó đã nhận được theo định dạng sau:
x has received y email(s).

Với x là người đã nhận nhiều email nhất và y là số email mà x đã nhận. Nếu có nhiều người có số email nhận được bằng nhau thì chọn người có số thứ tự nhỏ nhất.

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
	int n,m,a,b;
	Graph G;
	//freopen("dothi.txt","r",stdin);
	scanf("%d%d", &n,&m);
	init_graph(&G, n);
	//doc do thi
	int i, j;
	for( i = 0; i < m; i++){
	    scanf("%d%d",&a,&b);
		add_edges(&G,a,b);
	}

	int count[n+1];
    for(i = 1; i <= n; i++){
    	count[i] = 0;
        for( j = 1; j <= n; j++){
    	    count[i] += G.A[j][i];
        }
	}
	
	int max = count[1];
	int mark = 1;
	for(i = 1; i <= n; i++){ 
	if(count[i] > max){
		max = count[i];
		mark = i;
	}
	}
	printf("%d has received %d email(s).", mark, max);

}

```
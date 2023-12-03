Trong một buổi tiệc có n người tham dự và người ta quan sát được m cái bắt tay.

Dĩ nhiên, một người không thể tự bắt tay với chính mình và ta được biết rằng hai người chỉ bắt tay với nhau nhiều nhất 1 lần.

Để đơn giản, ta đánh số n những người tham dự buổi tiệc là 1, 2, ..., n.

Hãy tìm xem người X đã bắt tay với những ai.

Đầu vào

Dữ liệu đầu vào được đọc từ bàn phím (stdin) với định dạng sau:

Dòng đầu tiên gồm hai số nguyên n và m cách nhau một khoảng trắng với n là số người và m là tổng số lần bắt tay quan sát được.
m dòng kế tiếp, mỗi dòng chứa 2 số nguyên a b cách nhau một khoảng trắng ý nói rằng người a và người b đã bắt tay với nhau.
Dòng cuối cùng chứa số nguyên X (1 <= X <= n).
Đầu ra

In ra màn hình (stdout) những người mà X đã bắt tay theo thứ tự tăng dần, mỗi người cách nhau 1 khoảng trắng.
Xem chi tiết trong phần ví dụ. Trong ví dụ đầu tiên X = 3. Người 3 đã bắt tay với người 1 và người 2. Vì thế ta in ra 1 2.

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
	Graph G;
	//freopen("dothi.txt","r",stdin);
	scanf("%d%d", &n,&m);
	init_graph(&G, n);
	//doc do thi

	for(int i = 0; i < m; i++){
	    scanf("%d%d",&a,&b);
		add_edges(&G,a,b);
	}
	
	scanf("%d", &x);
	for(int i = 1; i <= n; i++){
	    if(G.A[x][i] > 0 || G.A[i][x] > 0){
	        printf("%d ", i);
	    }
	}
	
}
```
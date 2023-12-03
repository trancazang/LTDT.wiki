Dự tiệc

Trong một buổi tiệc có n người tham dự trong đó có một số cặp đã bắt tay với nhau.

Dĩ nhiên, một người không thể tự bắt tay với chính mình và ta được biết rằng đôi khi do quên hai người có thể bắt tay với nhau nhiều lần.

Hỏi X và Y đã bắt tay với nhau mấy lần rồi.

Đầu vào

Dữ liệu đầu vào được đọc từ bàn phím (stdin) với định dạng sau:

Dòng đầu tiên gồm hai số nguyên n và m cách nhau một khoảng trắng với n là số người và m là tổng số lần bắt tay quan sát được.
m dòng kế tiếp, mỗi dòng chứa 2 số nguyên a b cách nhau một khoảng trắng ý nói rằng người a và người b đã bắt tay với nhau.
Dòng cuối cùng chứa 2 số nguyên X và Y, cách nhau một khoảng trắng.
Đầu ra

In ra màn hình (stdout) số lần bắt tay của X và Y. Nếu X và Y chưa bắt tay lần nào in ra câu HAY CHAO NHAU DI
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
	int n,m,a,b,x,y;
	Graph G;
	//freopen("dothi.txt","r",stdin);
	scanf("%d%d", &n,&m);
	init_graph(&G, n);
	//doc do thi

	for(int i = 0; i < m; i++){
	    scanf("%d%d",&a,&b);
		add_edges(&G,a,b);
	}
	
	scanf("%d%d", &x,&y);
	int count = 0;

	    if(G.A[x][y] > 0 || G.A[y][x] > 0){
	    count += G.A[x][y] + G.A[y][x];
	    }

	if(count == 0) printf("HAY CHAO NHAU DI");
	else 
    printf("%d", count);
	
}


```
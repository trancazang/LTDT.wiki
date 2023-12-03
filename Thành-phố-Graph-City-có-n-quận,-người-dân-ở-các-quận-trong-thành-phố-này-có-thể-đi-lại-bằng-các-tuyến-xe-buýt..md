Thành phố Graph City có n quận, người dân ở các quận trong thành phố này có thể đi lại bằng các tuyến xe buýt. Có tất cả m tuyến xe buýt nối từ quận này đến quận kia. Mỗi tuyến như vậy sẽ có giá vé (VNĐ) tương ứng. (Ví dụ: tuyến xe buýt từ quận 1 đến quận 2 có giá vé là 15.000 VNĐ và ngược lại từ Quận 2 đến Quận 1 cũng có giá vé 15.000 VNĐ)..... 

Thời gian những ngày sắp tới, anh John phải đi triển khai hai hệ thống phần mềm cho công ty. Xe cá nhân của anh ta hiện tại đang gởi đến trung tâm bảo dưỡng xe và trung tâm thành phố đang cấm xe cá nhân vào trung tâm thành phố để hạn chế khí thải ra môi trường. Vì vậy anh John không thể sử dụng xe cá nhân trong chuyến công tác sắp tới của mình và anh ta phải đi công tác bằng cách sử dụng phương tiện công cộng (xe buýt). 

Biết rằng hôm nay anh John bỏ quên bóp tiền ở nhà, trong túi chỉ còn lại z VND tiền lẻ. Hãy viết chương trình giúp anh John trả lời: anh ta có thể đi từ quận x đến quận y với số tiền z VND hay không?

Đầu vào (Input):

Dữ liệu đầu vào được nhập từ bàn phím với định dạng:

- Dòng đầu tiên chứa 2 số nguyên n và m, tương ứng là số quận trong thành phố Graph City và số con đường nối giữa hai Quận trong thành phố.

- m dòng tiếp theo mỗi dòng chứa 3 số nguyên u v w nói rằng: đường đi từ quận u đến quận v với số tiền vé xe phải trả là w

- Dòng cuối cùng chứa 3 số nguyên x y z có nghĩa là anh John có thể đi từ quân x đến quận y với số tiền z VND trong túi hay không?

Đầu ra (Output):

- In ra màn hình: 

KHONG DI DUOC: Nếu anh John không đủ tiền đi. Ngược lại thì in số tiền còn lại của John sau khi đi từ quận x đến quận y.


```ruby
#include <stdio.h>
#define INFINITY 9999
#define MAXN 100
#define NO_EDGE -1
typedef struct {
	int n; 
	int m;
	int L[MAXN][MAXN];
} Graph;
void init_graph(Graph* G, int n) {
	G->n = n;
	int i, j;
	for (i = 1; i <= G->n; i++) {
		for (j = 1; j <= G->n; j++) {
			G->L[i][j] = NO_EDGE;
		}
	}
}
void add_edge (Graph *G, int u, int v, int w){
	G->L[u][v] = G->L[v][u] = w;
}
void in(Graph G) {
	int i, j;
	for (i=1;i<=G.n;i++){
		for (j=1;j<=G.n;j++) {
			printf("%d", G.L[i][j]);
		}
		printf("\n");
	}
}

int mark[MAXN];
int pi[MAXN];
int p[MAXN];
void Dijkstra (Graph *G, int s) {
	int i, j, t;
	for (i=1;i<=G->n;i++) {
		pi[i] = INFINITY;
		mark[i] = 0;
	}
	pi[s] = 0;
	p[s] = -1;
	for (t=1;t<=G->n;t++) {
		int min_pi = INFINITY;
		for (j=1;j<=G->n;j++){
			if(mark[j]==0 && pi[j]<min_pi) {
				min_pi = pi[j];
				i = j;
			}
		}
	mark[i] = 1;
		for (j=1;j<=G->n;j++) {
			if(G->L[i][j] != NO_EDGE && mark[j] == 0) {
				if (pi[i] + G->L[i][j] < pi[j]) {
					pi[j] = pi[i] + G->L[i][j];
					p[j] = i;
				}
			}
		}
	}
	
}
int main() {
	Graph G;
	int i, n, m, u, v, w, x,y,z;
	scanf ("%d%d",&n,&m);
	init_graph(&G, n);
	for (i=1;i<=m;i++) {
		scanf("%d%d%d",&u,&v,&w);
		add_edge(&G,u,v,w);
	}
	scanf("%d %d %d",&x,&y,&z);
	Dijkstra(&G, x);
	if(pi[y] <= z) printf("%d", z-pi[y]);
	else printf("KHONG DI DUOC");
	return 0;
}
```
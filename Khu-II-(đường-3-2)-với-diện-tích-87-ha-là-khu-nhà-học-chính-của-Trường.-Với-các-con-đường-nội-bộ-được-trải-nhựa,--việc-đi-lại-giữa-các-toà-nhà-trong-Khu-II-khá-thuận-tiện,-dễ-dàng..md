Khu II (đường 3/2) với diện tích 87 ha là khu nhà học chính của Trường. Với các con đường nội bộ được trải nhựa,  việc đi lại giữa các toà nhà trong Khu II khá thuận tiện, dễ dàng.

Để đơn giản hoá vấn đề, ta đánh số các toà nhà là 1, 2, 3, ..., n. Mỗi con đường cục bộ nối hai toà nhà lại với nhau. Tất cả các con đường này đều là đường hai chiều.

Trong một đợt tuyển sinh, hội đồng trung tâm được đặt tại nhà điều hành (toà nhà A) và các điểm thi được bố trí tại n - 1 toà nhà còn lại. Trước mỗi buổi thi, chủ tịch hội đồng cần sinh hoạt với n - 1 vị trưởng điểm thi và sau đó các vị trưởng điểm thi sẽ đi về điểm thi của mình. Chủ tịch hội đồng muốn dự trù thời gian để kết thúc cuộc họp đúng thời gian.

Giả sử các trưởng điểm thi luôn chọn con đường nhanh nhất để đi về điểm thi của mình phụ trách. Hãy giúp chủ tịch hội đồng tính toán thời gian ít nhất để tất cả các trưởng điểm thi về đến địa điểm thi của mình. Ngoài ra, chủ tịch còn muốn biết thêm toà nhà nào đi lâu tới nhất.



Đầu vào (Input):

Dữ liệu đầu vào được nhập từ bàn phím (stdin) với định dạng:

- Dòng đầu tiên chứa 2 số nguyên n và m tương ứng là số toà nhà và số con đường.

- m dòng tiếp theo mỗi dòng chứa 3 số nguyên u, v, t nói rằng thời gian đi từ toà nhà u đến toà nhà v là t phút.

- dòng cuối cùng chứa số nguyên A là số thứ tự của nhà điều hành.

Đầu ra (Output):

In ra màn hình (stdout) 2 số nguyên s và v, cách nhau 1 khoảng trắng với:

s: thời gian ít nhất để tất cả các trưởng điểm thi đi đến nơi phụ trách của mình.
v: toà nhà đi lâu tới nhất.
Bạn có thể yên tâm rằng bài toán luôn có lời giải.
Xem thêm ví dụ bên dưới. Trong ví dụ đầu tiên, có 3 toà nhà. Toà nhà điều hành có số thứ tự là 1.

Thời gian nhanh nhất để đi từ 1 đến 3 là 6 phút.
Thời gian nhanh nhất để đi từ 1 đến 2 là 9 phút.
Vậy thời gian ít nhất để cả 2 trưởng điểm thi về đến điểm thi của mình là 9 phút và toà nhà đi lâu tới nhất là toà nhà số 2 (cần 9 phút mới đi đến nó).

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
	int i, n, m, u, v, w, t;
	scanf ("%d%d",&n,&m);
	init_graph(&G, n);
	for (i=1;i<=m;i++) {
		scanf("%d%d%d",&u,&v,&w);
		add_edge(&G,u,v,w);
	}
	scanf("%d",&t);
	Dijkstra(&G, t);
	int max=0, index;
	for (i=1;i<=n;i++){
		if(max < pi[i]) {
			max = pi[i];
			index = i;
		}
	}
	printf("%d %d", max, index);
	return 0;
}
```
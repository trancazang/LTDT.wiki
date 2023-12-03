New Jersey là tiểu bang nằm ở Đại Tây Dương thuộc Đông Bắc Hoa Kỳ. New Jersey là một trong 4 tiểu bang nhỏ nhất của Hoa Kỳ, phía bắc giáp New York, nam giáp Delaware, và phía tây là Pennsylvania. Tiểu bang này có các thành phố sau đây: Trenton, Camden, Asbury Park, Woodbridge, Cape May, Alantic City, Newark. 

John là chàng trai lập trình viên sống ở thành phố Camden. Trong chuyến công tác sắp tới, anh ta cần đến gặp hai khách hàng thu thập yêu cầu cho hai hệ thống phần mềm. Ngày công tác đầu tiên anh ta đi từ thành phố Camden (nhà của John) đến thành phố Newark để gặp khác hàng đầu tiên. Ngày thứ 2, anh ta đi từ thành phố Newark (Khách hàng 1) đến thành phố CapeMay để gặp khách hàng thứ 2. Sau đó anh ta lái xe từ thành phố Cape May về nhà (Camden).

Chuyến công tác của anh John có thể tóm tắt như sau:

Ngày 1: Camden (nhà của John) đến Newark (khách hàng 1).

Ngày 2: Newark (khách hàng 1) đến Cape May (khách hàng 2)

Ngày 3: Cape May (khách hàng 2) đến Camden (nhà của John).

Biết rằng hệ thống giao thông ở bang New Jersey, mỗi con đường người lái xe đi qua thì họ phải đóng tiền thuế đường. Ví dụ: Từ thành phố Trenton (1) đến thành phố Camden(2), thì người lái xe qua con đường này phải đóng tiền thuế là 7 $ đôla.....

Trong chuyến công tác này thì anh John được [hỗ trợ](https://else.ctu.edu.vn/mod/url/view.php?id=7841) thanh toán 100% tiền ăn uống và xăng dầu. Tuy nhiên tiền thuế đường phải chi trả khá thấp nên rất khó để làm hồ sơ thanh toán. Anh John phải tự móc tiền túi của mình để chi trả. Hãy viết chương trình giúp John tìm đường đi cho mỗi ngày công tác thu thập yêu cầu phần mềm sắp tới sao cho tiền thuế đường mà anh ta chi trả cho mỗi ngày công tác là ít nhất. 

Để đơn giản trong cài đặt, ta đánh số lại các thành phố ở bang New Jersey như sau:
Đầu vào (Input):

Dữ liệu đầu vào được nhập từ bàn phím với định dạng:

- Dòng đầu tiên chứa 2 số nguyên n và m, tương ứng là số thành phố của bang New Jersey và số đường nối giữa hai thành phố trong bang này.

- m dòng tiếp theo mỗi dòng chứa 3 số nguyên u v w nói rằng: đường đi từ thành phố u đến thành phố v với số tiền thuế phải đóng là w

- Dòng cuối cùng chứa 2 số nguyên x y là hai thành phố mà anh John muốn tìm đường đi với số tiền thuế thấp nhất cho một ngày công tác

Đầu ra (Output):

- In ra màn hình số tiền thuế thấp nhất mà anh John phải chi trả cho chuyến đi công tác từ thành phố x đến thành phố y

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
	int i, n, m, u, v, w, x,y;
	scanf ("%d%d",&n,&m);
	init_graph(&G, n);
	for (i=1;i<=m;i++) {
		scanf("%d%d%d",&u,&v,&w);
		add_edge(&G,u,v,w);
	}
	scanf("%d%d",&x,&y);
	Dijkstra(&G, x);
    printf("$%d",pi[y]);

	return 0;
}
```
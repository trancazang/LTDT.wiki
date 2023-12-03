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
#define INF 999999
#define MAXN 100
#define NO_EDGE -1

typedef struct {
	int A[MAXN][MAXN];
	int n;
}Graph;

void initGraph(Graph *pG, int n) {
	int i, j;
	pG->n = n;
	for (i = 0; i <= n; i++) {
		for (j = 0; j <= n; j++) {
			pG->A[i][j] = NO_EDGE;
		}
	}
}
void addEdge(Graph *pG, int u, int v, int w) {
	pG->A[u][v] = w;
	pG->A[v][u] = w;
}

int mark[MAXN]; // ghi chu lai duyet qua roi
int pi[MAXN]; // chi phi
int p[MAXN]; // dinh truoc do cua no
void Dijkstra(Graph G, int s, int t) {
	int pi[G.n + 1], mark[G.n + 1], u, v, i, k, min_pi;
	for (i = 1; i <= G.n; i++) {
	    pi[i] = INF;
	    mark[i] = 0;
	}
	pi[s] = 0;
	for (k = 1; k <= G.n - 1; k++) {
	    min_pi = INF;
	    for (v = 1; v <= G.n; v++) {
	        if (!mark[v] && pi[v] < min_pi) {
	            min_pi = pi[v];
	            u = v;
	        }
	    }
	    mark[u] = 1;
	    for (v = 1; v <= G.n; v++) {
	        if (!mark[v] && G.A[u][v] != NO_EDGE && min_pi + G.A[u][v] < pi[v]) {
	            pi[v] = min_pi + G.A[u][v];
	        }
	    }
	}
	printf("$%d\n", pi[t]);
}
int main() {
	// do thi co huong
	int n, m, u, v, w, s, t;
	scanf ("%d %d", &n, &m);
	Graph G;
	initGraph(&G, n);
	int i;
	for (i = 0; i < m; i++) {
		scanf("%d %d %d", &u, &v, &w);
		addEdge(&G, u, v, w);	
	}
	scanf("%d%d", &s, &t);
	Dijkstra(G, s, t);
}
```
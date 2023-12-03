"Mai An Tiêm là một nhân vật truyền thuyết thời Hùng Vương. Theo truyền thuyết, Mai An Tiêm vốn là con nuôi của Hùng Vương thứ XVII, được vua quý mến gả công chúa cho. Sau vì làm phật ý vua, An Tiêm bị đày ra đảo hoang, tương truyền nay là vùng Nga Sơn, Thanh Hóa. Tại đây, An Tiêm cùng vợ chăm chỉ làm ăn, gây được giống dưa hấu quý, nhiều người tìm đến trao đổi, tiếng đồn khắp xa gần. Vua xuống chiếu gọi về cho phục chức cũ. An Tiêm được coi là ông tổ của nghề trồng dưa hấu ở Việt Nam."

Sau một thời gian ở đảo hoang, Mai An Tiêm phát hiện ra rằng xung quanh hòn đảo mình ở còn có rất nhiều hòn đảo khác và anh ta quyết định khám phá các hòn đảo này. Để đơn giản, ta đánh số các hòn đảo từ 1 đến n. Hòn đảo Mai An Tiêm đang ở là hòn đảo số 1.

Mai An Tiêm đóng một chiếc thuyền đủ lớn để chở các vật dụng cần thiết cho chuyến đi này. Tuy nhiên, một vấn đề Mai An Tiêm quan tâm nhiều nhất là nước ngọt. Thuyền của Mai An Tiêm có thể chứa được một lượng nước ngọt có thể dùng tối đa  trong L ngày.

May mắn thay, mặc dù ở giữa biển khơi nhưng trên các hòn đảo đều có nước ngọt. Mỗi lần cập bến vào một hòn đảo, Mai An Tiêm có thể lấy thêm nước ngọt để đủ dùng trong L ngày. Vì thế, Mai An Tiêm có thể đi từ hòn đảo u đến hòn đảo v nếu thời gian đi từ hòn đảo u đến hòn đảo v không quá L ngày (nếu không anh ta sẽ chết vì thiếu nước ngọt). Đến hòn đảo v, anh ta lại lấy tiếp nước ngọt.

Từ nhà của mình (hòn đảo 1), Mai An Tiêm muốn khám phá hòn đảo X trong khoảng thời gian ít nhất có thể.

Bạn hãy lập trình giúp Mai An Tiêm tính thử xem có thể đi đến được hòn đảo X hay không và nếu được thì trong thời gian bao lâu.

Đầu vào (Input):

Dữ liệu đầu vào được nhập từ bàn phím (stdin) với định dạng:

Dòng đầu tiên chứa 3 số nguyên n m L với
n: là số hòn đảo
m: số cặp hòn đảo có thể đi được từ hòn đảo này đến hòn đảo kia và ngược lại.
L: số ngày tối đa .
m dòng tiếp theo mỗi dòng chứa 3 số nguyên u v d nói rằng có thể đi từ hòn đảo u đến hòn đảo v (hoặc từ v đến u) trong d ngày.
Dòng cuối cùng chứa số nguyên X - hòn đảo mà Mai An Tiêm muốn đi đến.

```ruby
#include<stdio.h>
#define MAXN 100
#define INFINITY 99999999
#define NO_EDGE -1

typedef struct {
    int n,m;
    int L[MAXN][MAXN];
}Graph;

void init_graph(Graph *G, int n) {
    G->n = n;
    int i, j;
    for (i = 1; i <= G->n; i++) {
        for (j = 1; j <= G->n; j++) {
            G->L[i][j] = NO_EDGE;
        }
    }
}
void add_edge(Graph *G, int u, int v, int w) {
    G->L[u][v] = G->L[v][u] = w;
}
int mark[MAXN];
int pi[MAXN];
int p[MAXN];

void Dijkstra(Graph *G, int s, int l) {
    int i, j, t;
    for (i = 1; i <= G->n; i++) {
        pi[i] = INFINITY;
        mark[i] = 0;
    }
    p[s] = -1;
    pi[s] = 0;
    for (t = 1; t <= G->n; t++) {
        int min_pi = INFINITY;
        for (j = 1; j <= G->n; j++) {
            if (mark[j] == 0 && min_pi > pi[j]) {
                min_pi = pi[j];
                i = j;
            }
        }
        mark[i] = 1;
        for (j = 1; j <= G->n; j++) {
            if (G->L[i][j] != NO_EDGE && G->L[i][j] <= l && mark[j] == 0) {
                if(pi[i] + G->L[i][j] < pi[j]) {
                    pi[j] = pi[i] + G->L[i][j];
                    p[j] = i;
                }
            }
        }
    }
}
int main() {
    Graph G;
    int i, n, m, u, v, w, l, x;
    scanf("%d%d%d", &n, &m, &l);
    init_graph(&G, n);
    for (i = 1; i <= m; i++) {
        scanf("%d%d%d", &u, &v, &w);
        add_edge(&G, u, v, w);
    }
    scanf("%d", &x);
    Dijkstra(&G, 1, l);
    if (pi[x] == 99999999)
        printf("KHONG DI DUOC");
    else
        printf("%d", pi[x]);
}
```
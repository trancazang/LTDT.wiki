Nam vừa mới được chú Long tặng cho n con cá cảnh và 2 hồ cá. Tuy do bản tính tự nhiên, một số con cá "không thích" ở chung với nhau. Nếu thả chúng vào chung 1 hồ chúng sẽ cắn nhau và Nam không muốn điều đó xảy ra chút nào.

Để đơn giản, ta đánh số các con cá lần lượt là 1, 2, ..., n và gọi hai hồ cá lần lượt là A và B.

Bạn hãy lập trình giúp Nam tìm xem có thể phân chia các con cá vào 2 hai hồ cá hay không. Nếu được, đếm xem mỗi hồ có bao nhiêu con.

Đầu vào (Input):
Dữ liệu đầu vào được nhập từ bàn phím với định dạng:

Dòng đầu tiên chứa 2 số nguyên n và m, tương ứng là số con cá và số cặp cá "không thích" nhau.
m dòng tiếp theo, mỗi dòng chứa 2 số nguyên a b nói rằng 2 con cá a và b sẽ cắn nhau nếu thả chúng vào chung một hồ.
Đầu ra (Output):

Nếu phân chia được, in ra x y với:
x: số con cá trong hồ A (giả sử con cá số 1 luôn được thả trong hồ A)
y: số con cá trong hồ B.
Nếu không thể phân chia, in ra -1 -1
```ruby
#include<stdio.h>
#define MAX_N 100
typedef struct {
    int A[MAX_N][MAX_N];
    int n, m;
}Graph;

void init_graph(Graph *G, int n) {
    G->n = n;
    G->m = 0;
    int u, v;
    for (u = 1; u <= n; u++)
        for (v = 1; v <= n; v++)
            G->A[u][v] = 0;
}
void add_edge(Graph *G, int u, int v) {
    G->A[u][v] = 1;
    G->A[v][u] = 1;
    G->m++;
}
#define NO_COLOR 0
#define RED 1
#define BLUE 2

int color[MAX_N], conflict;

void colorize(Graph *G, int u, int c) {
 color[u] = c;
 for (int v = 1; v <= G->n; v++) 
    if (G->A[u][v] > 0) {
        if (color[v] == NO_COLOR)
            colorize(G, v, 3-c);
        else
            if (color[u] == color[v])
                conflict = 1;
    }
}
int main() {
    Graph G;
    int n,m,u,v,e;
    scanf("%d%d", &n, &m);
    init_graph(&G, n);
    for (e = 0; e < m; e++) {
        scanf("%d%d", &u, &v);
        add_edge(&G, u, v);
    }
    
    for (u = 1; u <= G.n; u++)
        color[u] = NO_COLOR;
    conflict = 0;
    
    for (u = 1; u <= G.n; u++) {
        if (color[u] == NO_COLOR)
            colorize(&G, u, RED);
    }
    if (conflict == 1)
        printf("-1 -1");
    else {
        int k = 0;
        for (u = 1; u <= G.n; u++)
            if (color[u] == RED)
                k++;
        printf("%d %d", k, G.n-k);
    }
}
```
Quần đảo Graph Islands của quốc gia Graphland gồm n hòn đảo. Tổng thống quốc gia Graphland muốn xây dựng quần đảo thành một khu du lịch thiên nhiên. Vì thế, ngài quyết định xây dựng một hệ thống cáp treo gồm một số tuyến cáp treo để phục vụ cho việc tham quan của khách du lịch. Mỗi tuyến cáp treo có hai đầu ở hai hòn đảo khác nhau. Chi phí cho một tuyến cáp treo phụ thuộc vào khoảng cách giữa hai hòn đảo và loại cáp treo. 

Tổng thống cần thiết kế hệ thống cáp treo sao cho từ một đảo bất kỳ khách tham quan có thể đi đến bất kỳ hòn đảo nào khác và tổng chi phí để xây dựng hệ thống cáp treo là thấp nhất.

Hãy lập trình để giúp tổng thống !

Đầu vào:

Dữ liệu đầu vào được nhập từ bàn phím (stdin) với định dạng:

Dòng đầu tiên chứa 2 số nguyên n và m, tương ứng là số hòn đảo và số cặp đảo có thể xây dựng tuyến cáp treo.
m dòng tiếp theo mỗi dòng chứa 4 số nguyên u, v, s, d nói rằng khoảng cách giữa hai hòn đảo u và v là s (mét) và xây dựng tuyến cáp treo giữa hai hòn đảo này có chi phí mỗi mét là d (đơn vị tiền).
Đầu ra:

In ra màn hình (stdout) tổng số tiền ít nhất để xây dựng hệ thống cáp treo này.

Xem thêm ví dụ bên dưới. Trong ví dụ thứ nhất, xây dựng tuyến cáp nối 1 với 2, 2 với 3 và 3 với 4. Tổng giá thành là: 3*5 + 6*5 + 1*15 = 60.

```ruby
#include<stdio.h>
#define MAX_N 100
typedef struct {
	int u, v, w;
}Edge;
typedef struct {
	Edge edges[MAX_N];
	int n, m;
}Graph;
void init_graph(Graph *G, int n) {
	G->n = n;
	G->m = 0;
}
void add_edge(Graph *G, int u, int v, int w) {
	G->edges[G->m].u = u;
	G->edges[G->m].v = v;
	G->edges[G->m].w = w;
	G->m++;
}
int parent[MAX_N];
int findRoot(int u) {
	if (parent[u] == u)
		return u;
	else
		return findRoot(parent[u]);
}
void reorder(Graph *G) {
    int i, j;
    for (i = 0; i < G->m-1; i++)
        for (j = i+1; j < G->m; j++)
            if (G->edges[i].w > G->edges[j].w) {
                Edge temp = G->edges[i];
                G->edges[i] = G->edges[j];
                G->edges[j] = temp;
            }
}
int index = 0;
int kruscal(Graph *G, Graph *T) {
    reorder(G);
    init_graph(T, G->n);
    int i;
    int sum = 0;
    for (i = 1; i <= G->n; i++)
        parent[i] = i;
    for (i = 0; i < G->m; i++) {
        int u = G->edges[i].u;
        int v = G->edges[i].v;
        int w = G->edges[i].w;
        int root_u = findRoot(u);
        int root_v = findRoot(v);
        if (root_u != root_v) {
            add_edge(T, u, v, w);
            parent[root_v] = root_u;
            index++;
            sum+=w;
        }
    }
    return sum;
}

int main() {
    int n, m,u,v,w,x,y;
    scanf("%d%d", &n, &m);
    Graph G, T;
    init_graph(&G, n);
    int i;
    for (i = 0; i < m; i++) {
        scanf("%d%d%d%d", &u, &v, &w, &y);
        add_edge(&G, u, v, w*y);
    }
    scanf("%d", &x);
    int sum = kruscal(&G, &T);
    printf("%d", sum);
}
```
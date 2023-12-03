Harry Potter và các bạn của mình đang trên đường truy tìm các mảnh linh hồn của chúa tể hắc ám Voldemort. Để có thể tiêu diệt chúa tể hắc ám vĩnh viễn thì cần phải diệt trừ các mảnh linh hồn theo một thứ tự nhất định. Đề đơn giản hơn thì Harry đánh số các mảnh linh hồn của chúa tể hắc ám từ 1 đến n (1 ≤ n ≤ 999)

Harry có nhận được một bức thư trước lúc chết của giáo sư Dumbledore có chứa manh mối về thứ tự cần phải diệt trừ của các mảnh linh hồn có dạng như ví dụ sau:

2 à 5

1 à 3

4 à 2

…

Harry hiểu rằng mỗi dòng a àb mang ý nghĩa rằng phải diệt trừ mảnh linh hồn a trước khi diệt trừ mảnh linh hồn b. Nếu không làm đúng theo thứ tự thì sẽ không thể tiêu diệt chúa tể hắc ám.

Hãy giúp Harry tìm ra thứ tự các mảnh linh hồn cần phải tiêu diệt.

```ruby
#include<stdio.h>
#define length 100
typedef struct {
	int data[length];
	int size;
}List;


void makenull_List(List *L) {
	L->size = 0;
}
void push_back(List *L, int x) {
	if (L->size+1 == length)
		return;
	L->data[L->size] = x;
	L->size++;
}
int element_at(List *L, int i) {
	return L->data[i-1];
}
int empty_List(List *L) {
	return L->size == 0;
}
void copy_List(List *L1, List *L2) {
	makenull_List(L1);
	if(empty_List(L2))
		return;
	int i;
	for (i = 1; i <= L2->size; i++)
		push_back(L1, element_at(L2, i));
}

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
	G->m++;
}
void read_graph(Graph *G) {
    int n, m, i;
    scanf("%d %d", &n, &m);
    init_graph(G, n);
    for (i = 0; i < m; i++) {
        int u, v;
        scanf("%d %d", &u, &v);
        add_edge(G, u, v);
    }
}
int deg_in(Graph *G, int v) {
    int deg = 0;
    int u;
    for (u = 1; u <= G->n; u++) {
        if (G->A[u][v] && u != v)
            deg++;
    }
    return deg;
}
int r[MAX_N];
void rank(Graph *G) {
	int u, v, d[MAX_N];
	for (u = 1; u <= G->n; u++) {
		d[u] = deg_in(G, u);
	}
	
	List L1, L2;
	makenull_List(&L1);
	for (u = 1; u <= G->n; u++)
		if (d[u] == 0)
			push_back(&L1, u);
	int k = 0, i;
	while (!empty_List(&L1)) {
		makenull_List(&L2);
		for (i = 1; i <= L1.size; i++) {
			u = element_at(&L1, i);
			r[u] = k;
			
			for (v = 1; v <= G->n; v++)
				if (G->A[u][v] > 0) {
					d[v]--;
					if (d[v] == 0)
						push_back(&L2, v);
				}
		}
		copy_List(&L1, &L2);
		k++;
	}
}

int main() {
    Graph G;
    int i;
    read_graph(&G);
    for (i = 1; i <= G.n; i++) {
        rank(&G);
    }
    int a[G.n+1];
    for (i = 1; i <= G.n; i++)
        a[i] = r[i];
    int min, imin, j;
    for (i = 1; i <= G.n; i++) {
        min = 99;
        imin = 99;
        for (j = 1; j <= G.n; j++) {
            if (min > a[j]) {
                min = a[j];
                imin = j;
            }
        }
        printf("%d ", imin);
        a[imin] = 99;
    }
}
```
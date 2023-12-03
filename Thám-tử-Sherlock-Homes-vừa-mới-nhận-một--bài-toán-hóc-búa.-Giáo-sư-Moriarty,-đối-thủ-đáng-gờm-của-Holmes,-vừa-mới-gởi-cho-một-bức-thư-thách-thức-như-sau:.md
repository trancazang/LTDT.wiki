Thám tử Sherlock Homes vừa mới nhận một  bài toán hóc búa. Giáo sư Moriarty, đối thủ đáng gờm của Holmes, vừa mới gởi cho một bức thư thách thức như sau:

2 -> 4
1 -> 2
1 -> 3
...
Sau một hồi suy đoán, Holmes phát hiện ra rằng các con số là các mục tiêu mà thuộc hạ của Moriarty sẽ gây án. Dấu mũi tên giữa 2 con số a -> b muốn nói rằng mục tiêu a sẽ bị tấn công trước mục tiêu b.

Hãy giúp Holmes tìm thứ tự các mục tiêu mà Moriarty muốn gây án.

Đầu vào (Input):

Dữ liệu đầu vào được nhập từ bàn phím với định dạng:

Dòng đầu tiên chứa 2 số nguyên n và m, tương ứng là số mục tiêu và số cặp có trong thư.
m dòng tiếp theo mỗi dòng chứa 2 số nguyên a b nói rằng mục tiêu a phải được tấn công trước mục tiêu b.
Đầu ra (Output):

In ra màn hình các mục tiêu theo thứ tự bị tấn công. In các số trên cùng một dòng, mỗi số cách nhau một khoảng trắng.

Bạn có thể yên tâm là dữ liệu đầu vào đã được kiểm tra và chỉ có một kết quả quả duy nhất.

Xem thêm ví dụ bên dưới. Trong ví dụ đầu tiên ta có: mục tiêu 1 bị tấn công trước, kế đến là mục tiêu 3 và sau cùng là mục tiêu 2.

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
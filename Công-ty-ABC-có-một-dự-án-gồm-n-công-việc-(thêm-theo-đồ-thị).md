Công ty ABC có một dự án gồm n công việc (giả sử được đánh số từ 1 đến n). Một công việc thứ j có thể phụ thuộc vào công việc khác, công việc thứ i. Khi đó, công việc thứ i hoàn thành thì mới thực hiện được công việc thứ j. Giả sử dự án có 5 công việc, mối quan hệ giữa các công việc được biểu diễn như sau:

Trong bảng trên, thể hiện rằng công việc 2, 3, 4 phụ thuộc vào công việc 1 (do đó để thực hiện công việc 2, 3, 4 thì phải hoàn thành công việc 1); công việc 3, 4 phụ thuộc vào công việc 2; công việc 5 phụ thuộc vào công việc 3, 4.

Hãy viết chương trình in ra màn hình số lượng công việc phụ thuộc của một công việc nào đó (x).

Đầu vào (Input):

  Dữ liệu đầu vào được đọc từ bàn phím (stdin) với định dạng sau:

     Dòng đầu tiên là 1 số nguyên n tương ứng với số công việc của dự án.

     n dòng kế tiếp, mỗi dòng chứa n số (mỗi số có giá trị là 0 hoặc 1; giá trị 1 ở dòng i, cột j thể hiện công việc thứ j phụ thuộc công việc i), mỗi số cách nhau một khoảng trắng.

     Dòng cuối cùng là 1 số nguyên x tương ứng với công việc thứ x.

Ví dụ:
     3
     0 1 1
     0 0 1
     0 0 0

    1

Dòng đầu tiên: n =3, dự án có 3 công việc (lớn).

n dòng tiếp theo:

  0 1 1: Công việc 2, 3 phụ thuộc công việc 1.

  0 0 1: Công việc 3 phụ thuộc công việc 2.

  (0 0 0: Công việc 1, 2, 3 không phụ thuộc công việc 3).

Dòng cuối cùng: x=1, công việc x, (tìm số lượng công việc phụ thuộc của một công việc x).

Đầu ra (Output):
In ra màn hình (stdout) x phụ thuộc bao nhiêu công việc theo định dạng:

x:y

với x là xông việc x; y là số lượng công việc phụ thuộc của một công việc x.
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
int empty_List(List *L) {
	return L->size == 0;
}
int element_at(List *L, int i) {
	return L->data[i-1];
}
void push_back(List *L, int x) {
	if (L->size+1 == length)
		return;
	L->data[L->size] = x;
	L->size++;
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

int r[MAX_N];

void rank(Graph *G) {
	int u, v, d[MAX_N];
	for (u = 1; u <= G->n; u++) {
		d[u] = 0;
		for (v = 1; v <= G->n; v++)
			if (G->A[v][u] > 0)
				d[u]++;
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
    int n, e, u, v;
    Graph G;
    scanf("%d", &n);
    init_graph(&G, n);
    for (u = 1; u <= n; u++) {
        while(1) {
            scanf("%d", &v);
            if (v == 0) 
                break;
            add_edge(&G, v, u);
        }
    }
    rank(&G);
    for (e = 1; e <= n; e++)
        printf("HP%d: HK%d\n", e, r[e]+2);
}
```
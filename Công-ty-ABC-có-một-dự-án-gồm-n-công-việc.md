Công ty ABC có một dự án gồm n công việc (giả sử được đánh số từ 1 đến n). Một công việc thứ j có thể phụ thuộc vào công việc khác, công việc thứ i. Khi đó, công việc thứ i hoàn thành thì mới thực hiện được công việc thứ j.

Hãy viết chương trình in ra màn hình số lượng công việc phụ thuộc của một công việc x nào đó.

Đầu vào (Input):

Dữ liệu đầu vào được nhập từ bàn phím với định dạng:

- Dòng đầu tiên chứa 2 số nguyên n và m, tương ứng là số lượng công việc Không và số lượng mối quan hệ giữa các công việc (m).

- m dòng tiếp theo, mỗi dòng chứa 2 số nguyên u v nói rằng: công việc v phụ thuộc công việc u.

- Dòng cuối cùng chứa 1 số nguyên là công việc x cần tìm số lượng công việc phụ thuộc

Đầu ra (Output):

- In ra màn hình số lượng công việc phụ thuộc của công việc thứ x

- Xem thêm ví dụ bên dưới.

- Có thể sử dụng đoạn chương trình đọc dữ liệu mẫu sau đây:

Graph G;
int n, m, u, v, x, e;
freopen("data.txt", "r", stdin);//Khi nộp bài nhớ xóa dòng này
scanf("%d%d", &n, &m);
init_graph(&G, n, m);
for(e=1; e<=m; e++){
    scanf("%d%d", &u, &v);
    add_edge(&G, u, v);
}
scanf("%d", &x);

```ruby
#include <stdio.h>
#define MAX_N 100
typedef struct {
    int A[MAX_N][MAX_N];
    int n, m;
}Graph;

void init_graph(Graph *G, int n) {
    G->n=n;
    G->m=0;
    int u, v;
    for (u=1;u<=n;u++)
        for (v=1;v<=n;v++)
            G->A[u][v]=0;
}

void add_edge(Graph *G, int u, int v) {
    G->A[u][v]=1;
    
}

int main() {
    Graph G;
	int n, m, u, v, e;
	scanf("%d%d", &n, &m);
	init_graph(&G, n);
	
	for (e = 0; e < m; e++) {
		scanf("%d%d", &u, &v);
		add_edge(&G, u, v);
	}
	
	int x;
	scanf("%d",&x);
	int count = 0;
	for (u=1;u<=G.n;u++)
	    if (G.A[u][x] > 0)
	        count++;
	printf("%d:%d", x, count);
	return 0;
}
```
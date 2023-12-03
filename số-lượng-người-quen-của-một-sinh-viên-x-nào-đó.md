ớp học phần LTDT có n sinh viên (giả sử được đánh số từ 1 đến n). Hai sinh viên trong lớp có thể quen biết nhau, nếu a quen biết b thì b cũng quen biết a và ngược lại; không tính tới việc một sinh viên quen biết với chính mình. Một sinh viên trong lớp có thể quen biết với một hoặc nhiều sinh viên; hoặc không quen biết sinh viên nào trong lớp.

Hãy viết chương trình in ra màn hình số lượng người quen của một sinh viên x nào đó

 Đầu vào (Input):

Dữ liệu đầu vào được nhập từ bàn phím với định dạng:

- Dòng đầu tiên chứa 2 số nguyên n và m, tương ứng là số lượng sinh viên Không và số lượng mối quan hệ quen biết (m).

- m dòng tiếp theo mỗi dòng chứa 2 số nguyên u v nói rằng: sinh viên u quen biết với sinh viên v.

- Dòng cuối cùng chứa số nguyên x (sinh viên x cần tìm số lượng người quen trong lớp).

Đầu ra (Output):

- In ra màn hình số lượng người quen của x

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
#define Max_E 100
typedef struct {
	int A[Max_E][Max_E];
	int n,m;
}Graph;

void init_graph(Graph *G, int n){
	int i,j;
	G->n = n;
	for(i=1; i<= G->n; i++)
	for(j=1; j <= G->n; j++)
		G->A[i][j] = 0;
}

void add_edges(Graph *G, int x, int y){
	G->A[x][y] = 1;
	G->A[y][x] = 1;
}


int main (){
	Graph G;
	int x, y, e;
	int u, v;
	//freopen("dothi.txt", "r", stdin);
	scanf("%d%d", &x,&y);
	init_graph(&G, x);
	for (e = 1; e <= y; e++){
		scanf("%d%d", &u, &v);
		add_edges(&G,u,v);
	}

	int a, count = 0; 
	scanf("%d", &a);
	for (e = 1; e <= x; e++){
	if(G.A[a][e] == 1) count++;
	}
	printf("%d:%d",a,count);
}
```
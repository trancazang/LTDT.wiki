Cô giáo Trang chuẩn bị kẹo để phát cho các bé mà cô đang giữ. Dĩ nhiên mỗi bé đều có một tên gọi rất dễ thương ví dụ: Mạnh Phát, Diễm Quỳnh, Đăng Khoa, ... Tuy nhiên, để đơn giản vấn đề ta có thể giả sử các bé được đánh số từ 1 đến n.

Cô giáo muốn rằng tất cả các em đều phải có kẹo. Cô lại biết thêm rằng có một số bé có ý muốn hơn bạn mình một chút vì thế các em ấy muốn kẹo của mình nhiều hơn của bạn.

Hãy viết chương trình giúp cô tính xem tổng số kẹo ít nhất mà cô phải chuẩn bị là bao nhiêu và trong trường hợp đó, em bé có nhiều kẹo nhất có bao nhiêu viên kẹo.

Đầu vào (Input):

Dữ liệu đầu vào được nhập từ bàn phím với định dạng:

Dòng đầu tiên chứa 2 số nguyên n và m, tương ứng là số bé và số cặp bé mà trong đó có 1 bé muốn có kẹo hơn bạn mình..
m dòng tiếp theo mỗi dòng chứa 2 số nguyên a b nói rằng bé a muốn có kẹo nhiều hơn bé b.
Đầu ra (Output):

In ra màn hình hai số nguyên S K, cách nhau 1 khoảng trắng với:

S: tổng số kẹo ít nhất mà cô giáo cần phải chuẩn bị
K: số kẹo của em bé có nhiều kẹo nhất

```ruby
#include<stdio.h>

#define MAX_Vertices 100
#define  MAX_Queue 100
#define MAX_List 100

int indegree[MAX_Vertices];

typedef struct{
	int A[MAX_Vertices][MAX_Vertices];
	int n,m;
}Graph;

void initGraph(Graph *G, int n){
    G->n = n;
    int i,j;
    for(i = 1; i <= G->n ; i++)
        for(j = 1 ; j <= G->n ; j++)
            G->A[i][j] = 0;
}
void add_edge(Graph *G, int x,int y){
	if(G->A[x][y] != 0){
		return ;
	}
	G->A[x][y] = 1;
	G->m++;
	indegree[y]++;
}

int adjacent(Graph *G, int x, int y){
    return G->A[x][y] == 1;
}
typedef struct 
{
    int Element[MAX_Queue];
    int size;
}List;

void makenullList(List *L){
    L->size = 0;
}

int emptyList(List *L){
    return L->size == 0;
}

void push_back(List *L, int x){
    L->Element[L->size++] = x;
}

int elements(List *L, int i){
    return L->Element[i-1];
}

void copy_list(List *L1, List *L2){
	makenullList(L1);
	if(emptyList(L2)){
		return;
	}
	int i;
	for(i = 1; i <= L2->size; i++){
		push_back(L1, elements(L2,i));
	}
}


int r[MAX_Vertices];

void ranking(Graph *G){
	int u,d[MAX_List],x;
	for(u = 1; u <= G->n; u++){
		d[u] = 0;
	}
	for(x = 1; x <= G->n; x++){
		for(u = 1; u <= G->n; u++){
			if(G->A[x][u] > 0){
				d[u]++;
			}
		}
	}
	List L1, L2;
	makenullList(&L1);
	for(u = 1; u <= G->n; u++){
		if(d[u] == 0){
			push_back(&L1, u);
		}
	}
	int i, k=0;
	
	while(!emptyList(&L1)){
		makenullList(&L2);
		for(i = 1; i <= L1.size; i++){
			int u = elements(&L1, i);
			r[u] = k;
			int v;
			for(v = 1; v <= G->n; v++){
				if(G->A[u][v] > 0){
					d[v]--;
					if(d[v] == 0){
						push_back(&L2, v);
					}
				}				
			}
		}
		copy_list(&L1, &L2);
		k++;
	}
}

int main(){
	Graph G;
	int n,m,u,v,e;
	//freopen("cotrangchiakeo.txt","r",stdin);
	scanf("%d%d",&n,&m);
	initGraph(&G, n);
	for(e = 0; e < m; e++){
		scanf("%d%d",&u,&v);
		add_edge(&G, v, u);
	}
	ranking(&G);
	int max = 0;
	int sum = 0;
	for(u = 1; u <= G.n; u++){
		sum += r[u]+1;
		if(r[u]+1 > max){
			max = r[u]+1;				
		}		
	}
	printf("%d %d",sum, max);
	return 0;
}
```
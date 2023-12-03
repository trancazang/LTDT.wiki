
***
Trong hệ sinh thái rừng gồm có các loài động vật sau đây: gấu trúc, diều hâu, chim cú, sóc, quạ, thú có túi, chuột chù, chuột, chim gõ kiến. Những nhà nghiên cứu về hệ sinh thái này nhận thấy có sự tương tác của các loài vật này về nguồn thức ăn. Ví dụ: gấu trúc và cú cạnh tranh với nhau vì chúng có cùng nguồn thức ăn. Sự cạnh tranh được các nhà nghiên cứu tổng hợp lại như sau: 

- (Gấu trúc và Chim cú)

- (Gấu trúc và Diều hâu)

- (Diều hâu và Chim cú)

- (Gấu trúc và Sóc)

- (Sóc và Quạ)

- (Diều hâu và Quạ)

- (Chim cú và Quạ)

- (Thú có túi và Sóc)

- (Thú có túi và Chuột chù)

- (Thú có túi và Chim gõ kiến)

- (Sóc và Chim gõ kiến)

- (Chim gõ kiến và Chuột chù)

- (Chuột chù và Chuột).

Các nhà nghiên cứu cần biết giữa hai loài x và y thì chúng có chung những đối thủ cạnh tranh nào? Hãy viết chương trình để giúp các nhà nghiên cứu tìm ra đối thủ cạnh tranh chung của hai loài x và y.
     
> 
***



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

int main(){
	int n,w,a,b;
	Graph G;
	//freopen("dothi.txt","r",stdin);
	scanf("%d", &n);
	init_graph(&G, n);
	//doc do thi

	for(int i = 1; i <= n; i++){
	    for(int j = 1; j <= n; j++){
		scanf("%d",&w);
		if(w==1)
		add_edges(&G,i,j);
	    }
	}
	
	scanf("%d%d", &a,&b);
	int count = 0;
	for(int i = 1; i <= n; i++){
	    if((G.A[a][i] == 1) && (G.A[b][i] == 1)){
	    printf("%d ",i);
	    count = 1;
	    }
	}#include <stdio.h>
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

int main(){
	int n,w,a,b;
	Graph G;
	//freopen("dothi.txt","r",stdin);
	scanf("%d", &n);
	init_graph(&G, n);
	//doc do thi

	for(int i = 1; i <= n; i++){
	    for(int j = 1; j <= n; j++){
		scanf("%d",&w);
		if(w==1)
		add_edges(&G,i,j);
	    }
	}
	
	scanf("%d%d", &a,&b);
	int count = 0;
	for(int i = 1; i <= n; i++){
	    if((G.A[a][i] == 1) && (G.A[b][i] == 1)){
	    printf("%d ",i);
	    count = 1;
	    }
	}
    if(count==0) printf("KHONG CHUNG DOI THU");
	
}
    if(count==0) printf("KHONG CHUNG DOI THU");
	
}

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
	}
    if(count==0) printf("KHONG CHUNG DOI THU");
	
}



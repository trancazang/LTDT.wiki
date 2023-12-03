Đất nước Graph Land bao gồm n thành phố ( 1, 2, 3, ..., n). Các thành phố được nối với nhau bằng các con đường hai chiều. Sau một trận lụt dữ dội, tất cả các con đường đều bị hư hỏng. Chính phủ quyết định phục hồi một số con đường để giao thông không bị ngưng trệ. Sau một trận lũ lụt thì chính phủ cần phải chi cho rất nhiều thứ như lương thực, [hỗ trợ](https://else.ctu.edu.vn/mod/url/view.php?id=7841) xây nhà, sửa chữa trường học, bệnh viện..... Vì vậy chính phủ không thể đầu tư vào sửa chữa hết tất cả các con đường trên hệ thống giao thông đất nước này. Chính phủ chỉ chọn một số con đường để sửa chữa. Biết rằng con đường từ thành phố u đến thành phố v thì chi phí sửa chữa là w tỉ đồng.

Nhiệm vụ của chính phủ là tìm xem cần phải sửa chữa những con đường nào để có thể đi lại từ một thành phố bất kỳ đến một thành phố khác. Và dĩ nhiên, tổng kinh phí để sửa chữa các con đường phải thấp nhất.

Hãy viết chương trình cho chính phủ biết tổng chi phí sửa chữa thấp nhất là bao nhiêu?

Đầu vào (Input):

Dữ liệu đầu vào được nhập từ bàn phím với định dạng:

- Dòng đầu tiên chứa 2 số nguyên n và m, tương ứng là số thành phố và số con đường nối giữa hai thành phố cần phải sửa chữa.

- m dòng tiếp theo mỗi dòng chứa 3 số nguyên u v w nói rằng: con đường giữa thành phố u và thành phố v sửa chữa với chi phí là w tỉ đồng

Đầu ra (Output):

- In ra màn hình tổng chi phí sửa chữa.

```ruby
#include <stdio.h>
#define MAXN 100
typedef struct{
	int u,v,w;
}Edge;

typedef struct{
	Edge edges[MAXN];
	int n,m;
}Graph;

void init_graph(Graph *G, int n) {
	G->n=n;
	G->m=0;
}

void add_edge(Graph *G, int u, int v, int w){
	G->edges[G->m].u = u;
	G->edges[G->m].v = v;
	G->edges[G->m].w = w;
	G->m++;
}
int parent[MAXN];

int findRoot(int u) {
	if (parent[u] == u)
		return u;
	else return findRoot(parent[u]);
}

int Kruskal(Graph *G, Graph *T){
	int u,v,w,e;
	for (u = 0; u<G->m;u++)
		for(v=u+1;v<G->m;v++)
			if(G->edges[u].w > G->edges[v].w){
				Edge t = G->edges[u];
				G->edges[u] = G->edges[v];
				G->edges[v] = t;
			}
	init_graph(T,G->n);
	for(u=1;u<=G->n;u++)
		parent[u] = u;
	int sum_w = 0;
	
	for(e=0;e<G->m;e++){
		u = G->edges[e].u;
		v = G->edges[e].v;
		w = G->edges[e].w;
		
		int root_u = findRoot(u), root_v = findRoot(v);
		
		if (root_u != root_v) {
			add_edge(T,u,v,w);
			parent[root_v] = root_u;
			sum_w += w;
		}
	}
	return sum_w;
}

int main() {
	Graph G,T;
	int n,m,u,v,w,e;
//freopen("Kruscal_dt_130.txt","r",stdin);
	scanf("%d%d",&n,&m);
	init_graph(&G,n);
	
	for (e = 1; e<=m ;e++){
		scanf("%d%d%d",&u,&v,&w);
		add_edge(&G,u,v,w);
	}
	int sum = Kruskal(&G,&T);
	printf("%d",sum);

}
```
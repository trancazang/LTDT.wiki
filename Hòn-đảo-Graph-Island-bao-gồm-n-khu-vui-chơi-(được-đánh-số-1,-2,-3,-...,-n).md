Hòn đảo Graph Island bao gồm n khu vui chơi (được đánh số 1, 2, 3, ..., n) được công ty du lịch Graph Tourist đầu tư phát triển. Hiện tại thì công ty du lịch đang đầu tư trải nhựa cho hệ thống đường đi giữa các khu vui chơi trên hòn đảo này. Hiện tại thì hệ thống giao thông này có thể quy hoạch được m con đường. Biết rằng đầu tư cho một con đường từ khu vui chơi u sang khu vui chơi v, chủ đầu tư cần phải chi trả gồm có hai khoản tiền:

Khoản tiền 1: Chi phí để quy hoạch được đất đầu tư xây dựng đường (tỷ đồng).

Khoản tiền 2: Chi phí để trải nhựa cho đoạn đường này (tỷ đồng).

Chủ đầu tư hiện tại đang cần chọn một số con đường để tiến hành quy hoạch và trải nhựa sao cho từ một khu vui chơi bất kỳ, khách du lịch có thể đi đến bất kỳ một khu vui chơi khác bằng cách sử dụng các con đường nhựa này. Và dĩ nhiên, tổng kinh phi để quy hoạch và đầu tư trải nhựa các con đường phải ít nhất.

Hãy viết chương trình giúp chủ đầu tư biết tổng kinh phí thấp nhất để quy hoạch và trải nhựa cho hệ thống đường nhựa là bao nhiêu.

Đầu vào (Input):

Dữ liệu đầu vào được nhập từ bàn phím với định dạng:

- Dòng đầu tiên chứa 2 số nguyên n và m, tương ứng là số khu vui chơi và số con đường nối giữa hai khu vui chơi có thể quy hoạch để trải nhựa.

- m dòng tiếp theo, mỗi dòng chứa 4 số nguyên u v x y nói rằng: con đường giữa khu vui chơi u và khu vui chơi v đầu tư với khoảng tiền (x: quy hoạch đất đầu tư, y: kinh phí trải nhựa)

Đầu ra (Output):

In ra màn hình:

- Tổng kinh phí thấp nhất đầu tư cho hệ thống đường nhựa này.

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
	int n,m,u,v,w,e,s;
	//freopen("Kruscal_dt_130.txt","r",stdin);
	scanf("%d%d",&n,&m);
	init_graph(&G,n);
	
	for (e = 1; e<=m ;e++){
		scanf("%d%d%d%d",&u,&v,&w,&s);
		add_edge(&G,u,v,w+s);
	}
	int sum = Kruskal(&G,&T);
	printf("%d",sum);

	return 0;
}
```
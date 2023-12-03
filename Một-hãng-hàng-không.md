Một hãng hàng không, khoảng thời gian gần đây, có hai tiếp viên hàng không dùng những lời lẽ thiếu tôn trọng và đuổi hành khách rời khỏi máy bay trên chuyến bay từ thành phố X đến thành phố Y. Hành vi không đúng này của hai tiếp viên hàng không này bị những hành khách khác trên chuyến bay quay clip lại và post lên mạng Xã hội. Sau khi clip được post lên mạng xã hội thì hàng loạt những hành khách thường xuyên sử dụng dịch vụ của hãng hàng không này quyết định tẩy chay và không sử dụng dịch vụ của hãng hàng không này nữa. Kết quả là số lượng hành khách của các chuyến bay của hãng này bị giảm đáng kể và dẫn đến tất cả các chuyến bay của hãng này đều bị lỗ. Mỗi ngày, nếu tiếp tục các chuyến bay từ thành phố u đến thành phố v và ngược lại, hãng hàng không bị thua lỗ w triệu đồng. Một hành động thiếu tôn trọng khách hàng của hai tiếp viên hàng không này đã đưa hãng hàng không này rơi vào tình trạng khủng hoảng về kinh tế nghiêm trọng. Để vượt qua giai đoạn khó khăn nay, Ban giám đốc quyết định cắt giảm một số tuyến bay và giữ lại một số tuyến bay sao cho:

Người dân ở hai thành phố bất kỳ có thể di chuyển qua lại bằng cách sử dụng các tuyến bay mà ban giám đốc giữ lại.
Tổng chi phí thua lỗ mỗi ngày của hệ thống bay mới này là thấp nhất.
Biết rằng hãng hàng không hiện tại còn S triệu đồng để bù lỗ. Hãy viết chương trình giúp Ban giám đốc biết rằng với S triệu đồng thì hãng hàng không có thể bù lỗ được tối đa bao nhiêu ngày nữa? (Gợi ý: Lấy S chia cho tổng chi phí thua lỗ mỗi ngày và lấy phần nguyên) 


Đầu vào (Input):

Dữ liệu đầu vào được nhập từ bàn phím với định dạng:

- Dòng đầu tiên chứa 2 số nguyên n và m, tương ứng là số thành phố và số tuyến bay.

- m dòng tiếp theo mỗi dòng chứa 3 số nguyên u v w nói rằng: nếu duy trì tuyến bay giữa thành phố u và thành phố v thì mỗi ngày hãng hàng không bị thua lỗ w triệu

- Dòng cuối cùng là số tiền S mà hãng hàng không có để bù lỗ.

Đầu ra (Output):

- Số ngày tối đa mà hãng hàng không có thể bù lỗ.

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
	int n,m,u,v,w,e,S;
	//freopen("Kruscal_dt_130.txt","r",stdin);
	scanf("%d%d",&n,&m);
	init_graph(&G,n);
	
	for (e = 1; e<=m ;e++){
		scanf("%d%d%d",&u,&v,&w);
		add_edge(&G,u,v,w);
	}
	scanf("%d",&S);
	int sum = Kruskal(&G,&T);
	
	printf("%d",S/sum);
	
	return 0;
}
```
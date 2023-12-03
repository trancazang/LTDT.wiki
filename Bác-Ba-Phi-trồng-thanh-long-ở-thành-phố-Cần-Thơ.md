Bác Ba Phi trồng thanh long ở thành phố Cần Thơ, Bác cần lắp đèn điện để chiếu sáng vườn ban đêm. Bác Ba đã cắm n cọc để lắp đèn chiếu sáng (các cọc này được đánh số từ 1 đến n) và bác đã kéo dây điện từ nhà của bác đến cọc số 1. Trên mỗi cọc này, bác sẽ có một bóng đèn và bác cần nối dây cấp điện để cấp điện cho tất cả các bóng đèn ở những cọc còn lại. Nếu một cọc được cấp điện thì tất cả các cọc khác nối với nó cũng được cấp điện, các điểm nối phải nằm trên cọc nào đó (không nằm ở lưng chừng giữa hai cọc). Bác đã khảo sát và thấy có m cặp cọc có thể được nối với nhau và đã ghi lại chiều dài đoạn dây điện cần thiết để nối cặp cọc này. Bên cạnh đó, mỗi đoạn dây nối giữa hai cặp cọc có giá tiền khác nhau. Khổ thân cho bác Ba Phi khi xưa mãi mê lo kể chuyện tiếu lâm nên không lo học hành và bây giờ bác không thể biết cách tính chính xác tổng số tiền Bác cần phải mua dây điện để có thể cấp điện cho mảnh vườn thanh long của mình. Do điều kiện của bác cũng khó khăn nên bác muốn tổng số tiền mà bác cần phải mua dây điện là ít nhất. Hãy viết chương trình máy tính để giúp bác Ba Phi tính tổng số tiền tối thiểu cần để mua dây điện thắp sáng mảnh vườn thanh long của bác.

Đầu vào (Input):

Dữ liệu đầu vào được nhập từ bàn phím với định dạng:

- Dòng đầu tiên chứa 2 số nguyên n và m tương ứng là số cọc để lắp đèn chiếu sáng và số cặp cọc có thể nối với nhau bằng dây điện để nối điện chiếu sáng

- m dòng tiếp theo, mỗi dòng chứa 4 số nguyên u v x y nói rằng: để nối cọc u và cọc v, cần mua x mét dây và mỗi mét dây loại có đơn giá là y nghìn VNĐ/mét.

Đầu ra (Output):

In ra màn hình:

- Tổng số tiền thấp nhất mà Bác Ba Phi cần mua dây để cung cấp điện thắp điền chiếu sáng cho khu vườn thanh long của mình (tính bằng nghìn VNĐ); trong trường hợp không thể tìm được đáp số thì in ra xâu ký tự "KHONG CO LOI GIAI" (không có dấu ngoặc kép và không xuống dòng)

Chú ý:

- Xem thêm ví dụ bên dưới.

- Có thể sử dụng đoạn chương trình đọc dữ liệu mẫu sau đây:

```ruby
#include<stdio.h>

#define MAX_N 100
#define No_Edge -1
#define oo 999999

typedef struct{
	int A[MAX_N][MAX_N];
	int n,m;
}Graph;

void init_graph(Graph *G, int n){
	G->n = n;
	G->m = 0;
	int i,j;
	for(i = 1; i <= G->n; i++){
		for(j = 1; j <= G->n; j++){
			G->A[i][j] = No_Edge;
		}
	}
}

void add_edge(Graph *G, int u, int v, int w){
	G->A[u][v] = w;
	G->A[v][u] = w;
	G->m++;
}
int pi[MAX_N];
int p[MAX_N];
int mark[MAX_N];
int check = 0;
int Prim(Graph *G, Graph *T, int x){
	int u,v,i;
	for(u = 1; u <= G->n; u++){
		mark[u] = 0;
		pi[u] = oo;
		p[u] = -1;
	}
	pi[x] = 0;
	for(i = 1; i < G->n; i++){
		int min_pi = oo;
		for(v = 1; v <= G->n; v++){
			if(mark[v] == 0 && pi[v] < min_pi){
				min_pi = pi[v];
				u = v;
			}
		}
		mark[u] = 1;
		for(v = 1; v <= G->n; v++){
			if(G->A[u][v] != No_Edge && mark[v] == 0){
				if(G->A[u][v] < pi[v]){
					pi[v] = G->A[u][v];
					p[v] = u;
				}
			}
		}
	}
	
	init_graph(T, G->n);
	int sum_w = 0;
	for(u = 1;  u <= G->n; u++){
		if(p[u] != -1){
			add_edge(T, p[u], u, G->A[p[u]][u]);
			sum_w += G->A[p[u]][u];
			check++;
		}
	}
	return sum_w;
}

int main(){
	Graph T, G;
	int n,m,u,v,x,y,e;
// 	freopen("BacBaPhi.txt","r",stdin);
	scanf("%d%d",&n,&m);
	init_graph(&G, n);
	
	for(e = 1; e <= m; e++){
		scanf("%d%d%d%d",&u,&v,&x,&y);
		add_edge(&G, u, v, x*y);
	}	
	int sum = Prim(&G, &T,1);
	if(check == G.n-1){
		printf("%d\n",sum);
	}else{
		printf("KHONG CO LOI GIAI\n");
	}
	return 0;
}
```
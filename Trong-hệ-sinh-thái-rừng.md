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

Các nhà nghiên cứu cần biết giữa hai loài x và y thì chúng có chung bao nhiêu đối thủ cạnh tranh nào? Hãy viết chương trình để giúp các nhà nghiên cứu tìm ra số đối thủ cạnh tranh chung của hai loài x và y.


Để đơn giản trong cài đặt, ta đánh số lại mỗi loại động vật tương ứng với một con số như sau:

Dữ liệu đầu vào được nhập từ bàn phím với định dạng:

Đầu vào (Input):

- Dòng đầu tiên chứa số nguyên n tương ứng là số loài động vật trong hệ sinh thái rừng

- n dòng kế tiếp, mỗi dòng chứa n số nguyên w cách nhau một khoảng trắng. 

w=0: nói rằng động vật (dòng) thứ i  và động (cột) thứ j không là đối thủ cạnh tranh.
w=1: nói rằng động vật (dòng) thứ i  và động (cột) thứ j là đối thủ cạnh tranh.
- Dòng cuối cùng chứ 2 số nguyên x y là hai loài mà các nhà nghiên cứu cần tìm những đối thủ cạnh tranh chung của chúng.


Đầu ra (Output):

- In ra màn số đối thủ cạnh tranh chung của hai loài.

- Xem thêm ví dụ bên dưới.

- Có thể sử dụng đoạn chương trình đọc dữ liệu mẫu sau đây:

	Graph G;
	int n, m, u, v, e, x, y;
	freopen("HeSinhThaiRung.txt", "r", stdin);//Khi nộp bài nhớ xóa dòng này
	scanf("%d%d", &n, &m);
	init_graph(&G, n);
	for(e=1; e<=m; e++){
		scanf("%d%d", &u, &v);
		add_edge(&G, u, v);
	}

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
	    count++;
	    }
	}
    printf("%d", count);
	
}


```



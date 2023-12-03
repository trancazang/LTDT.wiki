John là lập trình viên sống tại thành phố San Francisco. Hiện tại trong nhóm phát triển phần mềm của anh có ký kết hợp đồng phát triển phần mềm với hai công ty. Công ty A thì đặt hàng một phần mềm mô phỏng cho thiết kế kiến trúc nhà như [hỗ trợ](https://else.ctu.edu.vn/mod/url/view.php?id=7841) phối màu và bố trí nội thất trang trí nhà. Công ty B thì đặt hàng phần mềm quản lý nhân sự trong công ty như: [hỗ trợ](https://else.ctu.edu.vn/mod/url/view.php?id=7841) tính lương và điểm danh nhân sự trong công ty của họ. Những người đại diện của công ty A và công ty B trực tiếp làm việc với John thì không nắm rõ về các yêu cầu phát triển hệ thống nên họ thường xuyên thay đổi yêu cầu của mình. Nên hàng tháng anh John phải đến công ty gặp trực tiếp những người đại diện của công ty A và công ty B để triển khai hệ thống đang phát triển và thu thập thêm về yêu cầu phần mềm để tiếp tục phát triển hệ thống.

Biết rằng anh John sống tại thành phố San Francisco có thể đi đến công ty A và công ty B thông qua hệ thống các chuyến bay được cho trong bảng sau đây.

Thông thường thì chuyến công tác của anh John đến gặp khách hàng của công ty A và công B diễn ra 3 ngày:
Ngày 1: Anh John đi từ nhà (tại thành phố San Francisco) đến công ty A (Denver)

Ngày 2: Anh John đi từ công ty A (Denver) đến công ty B (New York)

Ngày 3: Từ công ty B (New York) về nhà (San Francisco)

Hãy giúp John chọn những chuyến bay như thế nào để anh ta đi từ thành phố này đến thành phố kia trong mỗi ngày công tác của mình với chi phí vé máy bay mà anh ta phải trả là thấp nhất.

Đầu vào (Input):

Dữ liệu đầu vào được nhập từ bàn phím với định dạng:

- Dòng đầu tiên chứa 2 số nguyên n và m, tương ứng là số thành phố và số chuyến bay giữa hai thành phố.

- m dòng tiếp theo mỗi dòng chứa 3 số nguyên u v w nói rằng: chuyến bay từ thành phố u đến thành phố v với giá vé là w

- Dòng cuối cùng chứ 2 số nguyên x y là hai thành phố mà anh John muốn tìm đường đi của một ngày công tác với số tiền vé máy bay là thấp nhất.

Đầu ra (Output):

In ra màn hình:

- Dòng đầu tiên: Tổng số tiền vé mà anh John phải chi trả cho chuyến đi công tác từ thành phố x đến thành phố y.

- Mỗi dòng tiếp theo là lịch trình mà anh John đi từ thành phố x sang thành phố y.

- Xem thêm ví dụ bên dưới.

- Có thể sử dụng đoạn chương trình đọc dữ liệu mẫu sau đây:

```ruby
#include<stdio.h>
#define NO_EDGE 0
#define INFINITY 9999999
typedef struct{
	int A[100][100];
	int n;
}Graph;
int mark[100];
int pi[100];
int p[100];
typedef struct{
	int data[100];
	int size;
}List;
List neighbor(Graph G, int x)
{
	int i;
	List L;
	L.size = 0;
	for(i = 1;i<= G.n;i++)
	{
		if(G.A[x][i] && x!=i)
			L.data[L.size++] = i;
		
	}
	
	return L;
}
void duyet(Graph* G, int s)
{
	int i,j,ti;
	for(ti=1;ti<=G->n;ti++)
	{
		pi[ti] = INFINITY;
		p[ti] = -1;
		mark[ti] = 0;
	}
	pi[s] = 0;
	for(ti = 0; ti< G->n; ti++)
	{
		int pi_min = INFINITY;
		for(j = 1; j <= G->n;j++)
		{
			if(pi[j] < pi_min && mark[j] == 0)
			{
				pi_min = pi[j];
				i = j;	
			}
		}
		mark[i] = 1;
		List nei = neighbor(*G,i);
		for(j=0;j<nei.size;j++)
		{
			int e = nei.data[j];
			if(mark[e] == 0)
			{
				if(pi[i] +G->A[i][e]  <pi[e] )
				{
					pi[e] = pi[i] + G->A[i][e];
					p[e] = i;
				}
			}
		}
	}
	
	
}
int main()
{
	int n,m,u,v,w,i,k;
	Graph G;
	scanf("%d%d",&n,&m);
	G.n = n;
	for(i=1;i<=n;i++)
	{
		for(k=1;k<=n;k++)
		{
			G.A[i][k] = NO_EDGE;
		}
	}
	for(i=1;i<=m;i++)
	{
		scanf("%d%d%d",&u,&v,&w);
		G.A[u][v] = w;
		G.A[v][u] = w;
	}
	int start,end;
	scanf("%d%d",&start,&end);
	
	duyet(&G,start);
	if(pi[end] == INFINITY)	
		printf("-1");
	else	
		printf("%d",pi[end]);
	printf("\n");
	printf("%d ",start);
	if (start != p[end])
		printf("%d ",p[end]);
	printf("%d ",end);
	return 0;
}


```
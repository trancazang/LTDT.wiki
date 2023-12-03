John là lập trình viên sống tại thành phố San Francisco. Hiện tại trong nhóm phát triển phần mềm của anh có ký kết hợp đồng phát triển phần mềm với hai công ty. Công ty A thì đặt hàng một phần mềm mô phỏng cho thiết kế kiến trúc nhà như [hỗ trợ](https://else.ctu.edu.vn/mod/url/view.php?id=7841) phối màu và bố trí nội thất trang trí nhà. Công ty B thì đặt hàng phần mềm quản lý nhân sự trong công ty như: [hỗ trợ](https://else.ctu.edu.vn/mod/url/view.php?id=7841) tính lương và điểm danh nhân sự trong công ty của họ. Những người đại diện của công ty A và công ty B trực tiếp làm việc với John thì không nắm rõ về các yêu cầu phát triển hệ thống nên họ thường xuyên thay đổi yêu cầu của mình. Nên hàng tháng anh John phải đến công ty gặp trực tiếp những người đại diện của công ty A và công ty B để triển khai hệ thống đang phát triển và thu thập thêm về yêu cầu phần mềm để tiếp tục phát triển hệ thống.

Biết rằng anh John sống tại thành phố San Francisco có thể đi đến công ty A và công ty B thông qua hệ thống các chuyến bay được cho trong bảng sau đây.
<html>
<body>
<!--StartFragment-->
Chuyến bay | Giá vé
-- | --
San Francisco <=> Detroit | $329
San Francisco <=> New York | $359
San Francisco <=> Denver | $279
San Francisco <=> Los Angeles | $69
Denver             <=> Los Angeles | $209
Denver             <=> Detroit | $129
Denver             <=> New York | $279
Los Angeles     <=> New York | $379
Los Angeles     <=> Detroit | $349
Detroit              <=> New York | $89

<!--EndFragment-->
</body>
</html>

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

	Graph G;
	int n, m, u, v, w, x, y, e;
	freopen("GiaVeMayBay.txt", "r", stdin);
	scanf("%d%d", &n, &m);
	init_graph(&G, n);
	for(e=1; e<=m; e++){
		scanf("%d%d%d", &u, &v, &w);
		add_edge(&G, u, v, w);
	}
	scanf("%d%d", &x, &y);

```ruby
#include <stdio.h>
#include <limits.h>

#define MAX_CITIES 100
#define INF INT_MAX

int n, m;
int graph[MAX_CITIES][MAX_CITIES];
int cost[MAX_CITIES];
int parent[MAX_CITIES];

void init() {
    for (int i = 1; i <= n; i++) {
        cost[i] = INF;
        parent[i] = -1;
    }
}

void dijkstra(int source) {
    int visited[MAX_CITIES] = {0};
    cost[source] = 0;

    for (int i = 1; i <= n; i++) {
        int u = -1;
        for (int j = 1; j <= n; j++) {
            if (!visited[j] && (u == -1 || cost[j] < cost[u])) {
                u = j;
            }
        }
        visited[u] = 1;

        for (int v = 1; v <= n; v++) {
            if (graph[u][v] < INF) {
                if (cost[u] + graph[u][v] < cost[v]) {
                    cost[v] = cost[u] + graph[u][v];
                    parent[v] = u;
                }
            }
        }
    }
}

void printPath(int x, int y) {
    if (x == y) {
        printf("%d ", x);
    } else if (parent[y] == -1) {
        printf("Không có đường đi từ %d đến %d\n", x, y);
    } else {
        printPath(x, parent[y]);
        printf("%d ", y);
    }
}

int main() {
    int x, y;
    scanf("%d %d", &n, &m);
    
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            graph[i][j] = INF;
        }
    }

    for (int i = 0; i < m; i++) {
        int u, v, w;
        scanf("%d %d %d", &u, &v, &w);
        graph[u][v] = graph[v][u] = w;
    }

    scanf("%d %d", &x, &y);

    init();
    dijkstra(x);

    printf("%d\n", cost[y]);
    printPath(x, y);

    return 0;
}
```
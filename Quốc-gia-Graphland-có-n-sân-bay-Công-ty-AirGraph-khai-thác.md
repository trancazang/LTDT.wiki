Quốc gia Graphland có n sân bay. Công ty AirGraph khai thác các sân bay này và thiết lập m đường bay. Mỗi đường bay nối hai sân bay u và v lại với nhau. Tất cả các đường bay đều hai chiều.

Hãy viết chương trình kiểm tra xem từ sân bay X ta có thể đi đến sân bay Y hay không bằng cách sử dụng các đường bay của công ty AirGraph.

Đầu vào (Input):

Dữ liệu đầu vào được nhập từ bàn phím với định dạng:

Dòng đầu tiên chứa 2 số nguyên n và m, tương ứng là sân bay và số đường bay.
m dòng tiếp theo mỗi dòng chứa 2 số nguyên u v nói rằng có 1 đường bay giữa hai sân bay u và v.
Dòng cuối cùng chứa 2 số nguyên X và Y, cách nhau một khoảng trắng (X ≠ Y). 
Đầu ra (Output):

Nếu có thể đi được từ X đến Y in ra màn hình DUOC, ngược lại in ra KHONG.

```ruby
#include <stdio.h>
#include <stdlib.h>

#define MAX_N 1000
#define MAX_M 1000

int graph[MAX_N][MAX_N];
int visited[MAX_N];

void dfs(int node, int end, int n) {
    visited[node] = 1;
    if (node == end) {
        return;
    }

    for (int i = 1; i <= n; i++) {
        if (graph[node][i] && !visited[i]) {
            dfs(i, end, n);
        }
    }
}

int kiemtra(int n, int m, int edges[MAX_M][2], int start, int end) {
    for (int i = 0; i < m; i++) {
        int u = edges[i][0];
        int v = edges[i][1];
        graph[u][v] = 1;
        graph[v][u] = 1;  // Đường bay là hai chiều, nối cả hai hướng
    }

    dfs(start, end, n);

    return visited[end];
}

int main() {
    int n, m;
    scanf("%d %d", &n, &m);

    int edges[MAX_M][2];
    for (int i = 0; i < m; i++) {
        scanf("%d %d", &edges[i][0], &edges[i][1]);
    }

    int start, end;
    scanf("%d %d", &start, &end);

    int ketqua = kiemtra(n, m, edges, start, end);

    if (ketqua) {
        printf("DUOC\n");
    } else {
        printf("KHONG\n");
    }

    return 0;
}
```
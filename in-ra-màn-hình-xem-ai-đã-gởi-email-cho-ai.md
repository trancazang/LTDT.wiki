Trong một lớp học có n sinh viên (giả sử được đánh số từ 1 đến n). Mỗi sinh viên đều được cấp một tài khoản nên có thể sử dụng tài khoản này để đăng nhập hệ thống email của Google để gởi email cho nhau.

Giả sử không có ai tự gởi email cho chính mình cả và người A có thể gởi cho người B nhiều email khác nhau.

Hãy in ra màn hình xem ai đã gởi email cho ai.

Đầu vào

Dữ liệu đầu vào được đọc từ bàn phím (stdin) với định dạng sau:

Dòng đầu tiên là số nguyên n tương ứng với số sinh viên trong lớp.
n dòng kế tiếp, mỗi dòng chứa n số nguyên w cách nhau một khoảng trắng nói rằng sinh viên (dòng) thứ i  đã gởi cho sinh viên (cột) thứ j: w emails.
Ví dụ:
3
0 1 0
1 0 1
1 2 0
Dòng đầu tiên: n = 3, lớp có 3 sinh viên.

n dòng tiếp theo.


0 1 0: Sinh viên 1 gởi cho SV 1: 0 email; gởi cho SV 2: 1 email; gởi cho SV 3: 0 email.
1 0 1: Sinh viên 2 gởi cho SV 1: 1 email; gởi cho SV 2: 0 email; gởi cho SV 3: 1 email.

1 2 0: Sinh viên 3 gởi cho SV 1: 1 email; gởi cho SV 2: 2 email; gởi cho SV 3: 0 email.


Đầu ra

In ra màn hình (stdout) xem ai đã gởi email cho ai theo định dạng:
x has sent w email(s) to y.

với x là người gởi, y la người nhận và w là số emails mà x đã gởi cho y.

Hãy liệt kê theo thứ tự tăng dần theo x và y.

Xem chi tiết trong phần ví dụ.

```ruby
#include <stdio.h>
#include <stdbool.h>

#define MAX 1000

// Khai báo cấu trúc đồ thị
struct Graph {
    int vertices;
    bool matrix[MAX][MAX];
};

// Khởi tạo đồ thị
void initGraph(struct Graph *g, int n) {
    g->vertices = n;
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            g->matrix[i][j] = false;
        }
    }
}

// Thêm cạnh vào đồ thị
void addEdge(struct Graph *g, int u, int v) {
    g->matrix[u][v] = true;
}

// Kiểm tra có thể đi từ A đến B
bool isReachable(struct Graph *g, int start, int end) {
    bool visited[MAX] = { false };
    int queue[MAX], front = -1, rear = -1;

    visited[start] = true;
    queue[++rear] = start;

    while (front != rear) {
        int current = queue[++front];

        if (current == end) {
            return true;
        }

        for (int i = 0; i <= g->vertices; i++) {
            if (g->matrix[current][i] && !visited[i]) {
                visited[i] = true;
                queue[++rear] = i;
            }
        }
    }

    return false;
}

int main() {
    struct Graph g;
    int n, m, u, v, A, B;

    scanf("%d", &n);
    scanf("%d", &m);

    initGraph(&g, n);

    for (int i = 0; i < m; i++) {
        scanf("%d %d", &u, &v);
        addEdge(&g, u, v);
    }

    scanf("%d %d", &A, &B);

    if (isReachable(&g, A, B)) {
        printf("DUOC\n");
    } else {
        printf("KHONG\n");
    }

    return 0;
}

```
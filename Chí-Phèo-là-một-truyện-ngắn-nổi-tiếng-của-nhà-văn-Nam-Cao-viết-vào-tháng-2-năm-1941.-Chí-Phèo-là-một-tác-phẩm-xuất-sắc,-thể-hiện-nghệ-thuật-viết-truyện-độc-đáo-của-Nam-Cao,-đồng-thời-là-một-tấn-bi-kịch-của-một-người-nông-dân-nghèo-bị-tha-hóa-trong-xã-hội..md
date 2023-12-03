Chí Phèo là một truyện ngắn nổi tiếng của nhà văn Nam Cao viết vào tháng 2 năm 1941. Chí Phèo là một tác phẩm xuất sắc, thể hiện nghệ thuật viết truyện độc đáo của Nam Cao, đồng thời là một tấn bi kịch của một người nông dân nghèo bị tha hóa trong xã hội.

Chí Phèo là một người nông dân bình thường ở làng Vũ Đại, sau đó Chí Phèo bị giam giữ do Bá Kiến ghen tuông, đẩy hắn vào tù. Đi tù bảy, tám năm sau Chí Phèo trở lại làng, mặt mày trông khác hẳn, trông gớm chết trông như một thằng săng đá! Về hôm trước thì hôm sau hắn đã ngồi ở chợ uống rượu với ăn thịt chó từ trưa đến xế chiều, rồi xách vỏ chai đến thẳng nhà Bá Kiến gây sự. Xô xát với Lý Cường, hắn đập vỏ chai, rạch mặt kêu trời ăn vạ. Sau trận gây sự ở nhà Bá Kiến, hắn trở thành tên đầy tớ chân tay mới của Bá Kiến, chuyên đâm thuê chém mướn, rạch mặt ăn vạ. Hắn đập đầu, rạch mặt, chửi bới, dọa nạt trong lúc say, uống rượu trong lúc say, để rồi say mãi, say vô tận.

Giả sử mỗi cái vỏ chai mà Chí đập vỡ thành n mảnh chai (1, 2, ..., n). Người ta nhận thấy rằng các mảnh chai của Chí đập có thể ghép (dán) lại với nhau thành cái chai nguyên vẹn. Ví dụ mảnh chai số 3, có thể ghép với mảnh chai số 4. Mảnh chai số 1 có thể ghép với mảnh số 2.

Hãy viết chương trình kiểm tra xem các mảnh chai mà Chí đạp ra có thể ghép lại thành một có chai nguyên hay không? Biết rằng thông qua một danh sách các mảnh chai có thể ghép lại với nhau, nếu người ta ghép mảnh chai lại thành một bộ phận thì có thể ghép được thành cái chai, ngược lại không ghép thành được cái chai.

Đầu vào (Input):

Dữ liệu đầu vào được nhập từ bàn phím với định dạng:

- Dòng đầu tiên chứa 2 số nguyên n và m, tương ứng là số mảnh vỏ chai và số cặp mảnh vỏ chai có thể ghép lại với nhau.

- m dòng tiếp theo, mỗi dòng chứa 2 số nguyên u v nói rằng: mảnh chay u có thể ghép với mảnh chay v.

Đầu ra (Output):

In ra màn hình:

- OK (Ghép được thành cái chai)

- NOT OK (Không ghép được thành cái chai)

- Xem thêm ví dụ bên dưới.

- Có thể sử dụng đoạn chương trình đọc dữ liệu mẫu sau đây:

```ruby
#include <stdio.h>
#define EMPTY 0

typedef struct {
    int A[100][100];
    int n;
}Graph;

void init_graph(Graph *G, int n) {
    G->n = n;
    int i, j;
    for (i = 0; i <= n; i++) {
        for (j = 0; j <= n; j++) {
            G->A[i][j] = EMPTY;
        }
    }
}

void add_edge(Graph *G, int u, int v) {
    G->A[u][v] = 1;
    G->A[v][u] = 1;
}

void neighbours(Graph G, int u, int adj_arr[]) {
    int v, k = 0;
    for (v = 1; v <= G.n; v++) {
        if (G.A[u][v] != EMPTY) {
            adj_arr[k] = v;
            k++;
        }
    }
    adj_arr[k] = EMPTY;
}
void dfs(Graph G, int u, int mark[]) {
    if (mark[u]) return;
    mark[u] = 1;
    int adj_arr[G.n + 1], v, i;
    neighbours(G, u, adj_arr);
    for (i = 0; (v = adj_arr[i]) != EMPTY; i++) {
        dfs(G, v, mark);
    }
}
int main() {
    Graph G;
    int n, m, u, v, i;
    scanf("%d%d", &n, &m);
    init_graph(&G, n);
    for (i = 1; i <= m; i++) {
        scanf("%d%d", &u, &v);
        add_edge(&G, u, v);
    }
    
    int mark[G.n + 1], cnt = 0;
    for (u = 0; u <= n; u++) {
        mark[u] = 0;
    }
    for (u = 1; u <= n; u++) {
        if (!mark[u]) {
            dfs(G, u, mark);
            cnt++;
        }
    }
    if (cnt == 1)   printf("OK");
    else    printf("NOT OK");
}
```
Trong chương trình đào tạo các ngành thuộc khoa Công nghệ Thông tin và Truyền thông, hầu hết sinh viên phải học các học phần sau trong khối kiến thức cở sở ngành:

Đăng ký học phần

Trong các học phần này, có những học phần có học phần tiên quyết. Ví dụ: CT103 có học phần tiên quyết là CT101, nghĩa là sinh viên phải học học phần Lập trình căn bản rồi mới học học phần Cấu trúc dữ liệu. Có một nhóm sinh viên rất giỏi đang lên kế hoạch học càng nhanh tốt nghiệp càng tốt cho nên mỗi học phần các em lên kế hoạch học sớm nhất có thể.

Hãy viết chương trình giúp các em trong nhóm sinh viên này lặp kế hoạch học tập các học phần trên vào học kỳ 2, học kỳ 3, học kỳ 4, ...(vì học kỳ 1 là trường xếp thời khóa biểu cho sinh viên rồi) sao cho thỏa mãn điều kiện học phần tiên quyết và mỗi học phần các em có thể học sớm nhất nhất có thể.

Để đơn giản trong cài đặt, ta đánh số lại các học phần theo thứ tự 1, 2, 3 ..., 9, 10 thay vì CT172, CT101..., CT178, CT112.

Đầu vào:

10
0
0
2 0
3 0
3 0
2 0
0
0
8 0
9 0
Dòng đầu tiên là số nguyên n: số học phần
n dòng tiếp theo, mỗi dòng thứ v mô tả danh sách các tiên quyết của học phần v. Danh sách được kết thúc bằng số 0. Ví dụ: Học phần 1 không có học phần tiên quyết. Học phần 3 có học phần tiên quyết là học phần 2. Học phần 10 có học phần tiên quyết là học phần 9.
Đầu ra:

Danh sách các học phần và học kỳ học.
Xem thêm ví dụ bên dưới.
Có thể tham khảo đoạn code sau đây để đọc dữ liệu.
	Graph G;
	int n, m, hp,u, v, i, j;
	freopen("ChuongTrinhDaoTao.txt", "r", stdin);
	scanf("%d", &n);
	init_graph(&G, n);
	for (hp = 1; hp <= n; hp++) {		
		do {
			scanf("%d", &v);
			if (v > 0)
				add_edge(&G, v, hp);
		} while(v > 0);
	}

```ruby

#include<stdio.h>
#define length 100
typedef struct {
	int data[length];
	int size;
}List;
void makenull_List(List *L) {
	L->size = 0;
}
int empty_List(List *L) {
	return L->size == 0;
}
int element_at(List *L, int i) {
	return L->data[i-1];
}
void push_back(List *L, int x) {
	if (L->size+1 == length)
		return;
	L->data[L->size] = x;
	L->size++;
}
void copy_List(List *L1, List *L2) {
	makenull_List(L1);
	if(empty_List(L2))
		return;
	int i;
	for (i = 1; i <= L2->size; i++)
		push_back(L1, element_at(L2, i));
}
#define MAX_N 100
typedef struct {
	int A[MAX_N][MAX_N];
	int n, m;
}Graph;

void init_graph(Graph *G, int n) {
	G->n = n;
	G->m = 0;
	int u, v;
	for (u = 1; u <= n; u++)
		for (v = 1; v <= n; v++)
			G->A[u][v] = 0;
}

void add_edge(Graph *G, int u, int v) {
	G->A[u][v] = 1;
	G->m++;
}

int r[MAX_N];

void rank(Graph *G) {
	int u, v, d[MAX_N];
	for (u = 1; u <= G->n; u++) {
		d[u] = 0;
		for (v = 1; v <= G->n; v++)
			if (G->A[v][u] > 0)
				d[u]++;
	}
	
	List L1, L2;
	makenull_List(&L1);
	for (u = 1; u <= G->n; u++)
		if (d[u] == 0)
			push_back(&L1, u);
	int k = 0, i;
	while (!empty_List(&L1)) {
		makenull_List(&L2);
		for (i = 1; i <= L1.size; i++) {
			u = element_at(&L1, i);
			r[u] = k;
			
			for (v = 1; v <= G->n; v++)
				if (G->A[u][v] > 0) {
					d[v]--;
					if (d[v] == 0)
						push_back(&L2, v);
				}
		}
		copy_List(&L1, &L2);
		k++;
	}
}
int main() {
    int n, e, u, v;
    Graph G;
    scanf("%d", &n);
    init_graph(&G, n);
    for (u = 1; u <= n; u++) {
        while(1) {
            scanf("%d", &v);
            if (v == 0) 
                break;
            add_edge(&G, v, u);
        }
    }
    rank(&G);
    for (e = 1; e <= n; e++)
        printf("HP%d: HK%d\n", e, r[e]+2);
}
```
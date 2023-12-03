Bàn cờ vua có 64 ô chia thành 8 dòng và 8 cột, các dòng và cột đều được đánh số từ 1 đến 8. Trên bàn cờ hiện đang có quân mã đứng ở ô (d,c) (dòng d cột c), một số ô khác còn trống và các ô còn lại đã bị chiếm. Biết rằng mỗi bước đi, quân mã có thể đi đến ô nằm cách ô đang đứng 1 dòng 2 cột hoặc 2 dòng 1 cột theo bất cứ hướng nào nếu ô đó còn trống. Ví dụ, từ ô (3,3), nó có thể đi tới một trong các ô (1,2), (2,1), (4,5), (4,1)… Hãy viết chương trình xác định xem quân mã có thể di chuyển đến tất cả các ô còn trống trên bàn cờ hay không.

Dữ liệu nhập vào từ bàn phím:

Trên mỗi dòng thứ i (1 ≤ i ≤ 8) chứa 8 số nguyên, số nguyên thứ j (1 ≤ j ≤ 8) thể hiện trạng thái của ô (i,j) theo quy tắc: 9 có nghĩa là quân mã đang đứng tại ô đó, 0 có nghĩa là ô đó không còn trống, 1 có nghĩa là ô đó còn trống. 2 số cạnh nhau trên cùng dòng cách nhau bởi 1 dấu trắng.

Dữ liệu xuất ra màn hình:

Nếu quân mã từ vị trí đã cho có thể di chuyển đến tất cả các ô còn trống thì in ra dòng "CO THE”, ngược lại, in ra dòng “KHONG THE” (không bao gồm dấu ngoặc kép và không xuống dòng).

```ruby
#include <stdio.h>
int a[10][10];
int b[10][10];
void danhdau( int a[][10], int  b[][10], int x, int y){
	if(x>=1 && x<=8 && y>=1 && y<=8 && b[x][y] == 0 
	&& a[x][y] != 0) {
		b[x][y] = 1;
		danhdau(a,b,x+2,y+1);
		danhdau(a,b,x-2,y+1);
		danhdau(a,b,x+2,y-1);
		danhdau(a,b,x-2,y-1);
		danhdau(a,b,x+1,y+2);
		danhdau(a,b,x-1,y+2);
		danhdau(a,b,x+1,y-2);
		danhdau(a,b,x-1,y-2);
	}
}
void kiemtra(int a[][10], int b[][10]) {
	int i, j;
	for (i=1;i<=8;i++){
		for (j=1;j<=8;j++){
			if(a[i][j] != 0 && b[i][j] == 0) {
				printf("KHONG THE");
				return;
			}
		}
	}
	printf("CO THE");
	
}
int main(int argc, char const *argv[]) {
	int x, y, i, j;
	for (i=1;i<=8;i++){
		for (j=1;j<=8;j++){
			scanf("%d", &a[i][j]);
			b[i][j] = 0;
			if(a[i][j] == 9) {
				x = i;
				y = j;
			}
		}
	}
	danhdau(a,b,x,y);
	kiemtra(a,b);
	return 0;
}
```
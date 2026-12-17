
# Mảng hai chiều MxN – Nhập và xuất các phần tử bằng vòng lặp For

## Thông tin bài tập
- **Trường:** UIT – Đại học Công nghệ Thông tin.
- **Học kỳ:** HK1.
- **Môn học:** Nhập môn lập trình.
- **Ngày thực hành:** 09/12/2026.
- **Ngôn ngữ:** C.

## Yêu cầu bài toán
- Nhập số dòng m và số cột n.
- Nhập giá trị các phần tử trong mảng hai chiều MxN.
- Xuất toàn bộ các phần tử dưới dạng ma trận.
- Sử dụng vòng lặp `for` để nhập và xuất mảng.

## Kiến thức áp dụng
- Mảng hai chiều (Two-dimensional Array).
- Vòng lặp `for` lồng nhau (Nested Loop).
- Hàm nhập dữ liệu `scanf()`.
- Hàm xuất dữ liệu `printf()`.
- Truy cập phần tử thông qua chỉ số `a[i][j]`.
- Định dạng xuất dữ liệu bằng `%5d`.

## Thuật toán
1. Nhập số dòng m và số cột n.
2. Sử dụng hai vòng lặp `for` lồng nhau để nhập mảng.
3. Sử dụng hai vòng lặp `for` lồng nhau để xuất mảng.
4. Xuống dòng sau khi xuất hết các phần tử trên mỗi dòng.
5. Kết thúc chương trình.

## Độ phức tạp thuật toán
- Thời gian nhập mảng: O(m × n).
- Thời gian xuất mảng: O(m × n).
- Tổng độ phức tạp thời gian: O(m × n).

## Lưu ý và cải tiến

Sử dụng `%5d` để căn chỉnh các phần tử trong ma trận
đều nhau và dễ quan sát hơn.

```c
for (i = 0; i < m; i++)
{
    for (j = 0; j < n; j++)
    {
        printf("%5d", a[i][j]);
    }

    printf("\n");
}
```

Do mảng được khai báo với kích thước `a[10][20]`,
cần đảm bảo số dòng m và số cột n nằm trong giới hạn:

- 1 <= m <= 10.
- 1 <= n <= 20.

Nên bổ sung kiểm tra kích thước mảng để tránh truy cập
vượt quá phạm vi bộ nhớ.

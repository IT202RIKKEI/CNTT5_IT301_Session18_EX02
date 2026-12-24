# Phân tích lỗi: xếp giá vé bằng Merge sort

## 1. Cây chia của mã hiện tại

List kịch bản:
`[290, 250, 310, 250, 275, 330, 265]`

```text
A [290,250,310,250,275,330,265], mid=3
├── trái A[:3] = [290,250,310]
│   ├── mid=1
│   │   ├── trái [290]
│   │   └── phải [310]       # mất 250 tại vị trí 1
│   └── trộn [290] và [310] => [290,310]
└── phải A[4:] = [275,330,265]
    ├── mid=1
    │   ├── trái [275]
    │   └── phải [265]       # mất 330
    └── trộn [275] và [265] => [265,275]
```

Trộn ở nút gốc `[290,310]` với `[265,275]` cho
`[265,275,290,310]`.

Cây trên cho thấy các phần tử mất ở từng lần chia:

- Nút gốc: mất `250` ở vị trí 3, vì `A[4:]` bắt đầu sau phần tử đó.
- Nút `[290,250,310]`: mất `250` ở vị trí 1, vì `a[2:]` bỏ phần tử ở vị trí 1.
- Nút `[275,330,265]`: mất `330`, vì `a[2:]` bỏ phần tử ở vị trí 1.

Các phần tử `250` ở vị trí 1 và vị trí 3 cùng bị mất; `330` bị mất ở nhánh phải.

## 2. Lỗi làm mất phần tử

Dòng làm mất phần tử là:

```python
right = merge_sort(a[mid + 1:])
```

Dòng này trái với B3 của đặc tả: nửa phải phải là `a[mid:]`, chứ không phải `a[mid + 1:]`. Bổ sung `+1` bỏ đúng phần tử `a[mid]` khỏi cả hai nửa.

Trường hợp một phần tử không bị ảnh hưởng vì với `len(a) == 1`, nửa nào không đi qua `mid + 1`:

- Hàm cơ sở kiểm tra trước phép chia.
- `a[:]` trả lại chính phần tử đó.

## 3. Lỗi với tuyến chưa mở bán

| Lần gọi | len(a) | mid | Nửa trái | Nửa phải |
|---|---|---|---|---|
| Gọi 1: `merge_sort([])` | 0 | 0 | `a[:0] = []` | `a[1:] = []` |
| Gọi 2: nhánh trái hoặc phải của gọi 1 | 0 | 0 | `[]` | `[]` |
| Gọi 3: một nhánh tiếp theo | 0 | 0 | `[]` | `[]` |

Ba câu hỏi kiểm tra đệ quy:

1. **Cơ sở đúng? Không.** Mã chỉ dừng ở `len(a) == 1`, không dừng ở `len(a) <= 1` nên list rỗng không phải trường hợp cơ sở.
2. **Ghép đúng?** Có thể ghép hai nửa với `merge`, nhưng chưa xử lý được dữ liệu rỗng do đệ quy không dừng.
3. **Mỗi lời gọi tiến về cơ sở? Không.** Với `[]`, `mid=0` và cả hai nửa vẫn là `[]`, nên kích thước không giảm.

## 4. Đầu vào khác gọi đệ quy mãi

Với list hai phần tử, mã cũ có `mid = 1`, nửa trái `a[:1]` nhưng nửa phải `a[2:]` là `[]`. Lời gọi nửa phải `merge_sort([])` sau đó không dừng và gọi chính nó mãi. Vì vậy ngoài list rỗng, **mọi list hai phần tử** cũng gây vòng đệ quy. Các nửa hai phần tử xuất hiện trong list đủ lớn cũng có thể làm các nhánh gặp cùng tình huống.

## 5. Cây chia và các lần trộn sau khi sửa

Sau khi sửa, nửa phải dùng `a[mid:]`.

```text
[290,250,310,250,275,330,265]
mid=3
├── [290,250,310]
│   mid=1
│   ├── [290]
│   └── [250,310]
│       mid=1
│       ├── [250]
│       └── [310]
└── [250,275,330,265]
    mid=2
    ├── [250,275]
    │   mid=1
    │   ├── [250]
    │   └── [275]
    └── [330,265]
        mid=1
        ├── [330]
        └── [265]
```

Các lần trộn và số phép so sánh trong `merge`:

| Lần trộn | Hai nửa | Kết quả | Số phép so sánh |
|---|---|---|---|
| 1 | `[250]` và `[310]` | `[250,310]` | 1 |
| 2 | `[290]` và `[250,310]` | `[250,290,310]` | 2 |
| 3 | `[250]` và `[275]` | `[250,275]` | 1 |
| 4 | `[330]` và `[265]` | `[265,330]` | 1 |
| 5 | `[250,275]` và `[265,330]` | `[250,265,275,330]` | 3 |
| 6 | `[250,290,310]` và `[250,265,275,330]` | `[250,250,265,275,290,310,330]` | 6 |

**Tổng: 14 phép so sánh**.

## 6. Vì sao trả a[:]

`a[:]` tạo một bản sao nông của list, trong khi `a` chỉ trả lại chính đối tượng. Nếu trả `a`, caller có thể giữ hoặc chỉnh `a` và vô tình làm thay đổi list gốc. Với list một phần tử:

```python
goc = [300]
ket_qua = merge_sort(goc)
ket_qua.append(1)

print(goc)      # [300]
print(ket_qua)  # [300, 1]
```

`a[:]` giữ tính chất “trả list mới” và không chia sẻ list với `a`.

## 7. Độ sâu đệ quy

Tính theo số invocation function trên cùng một nhánh, kể cả lời gọi gốc:

- Với `n = 7`: nhiều nhất **4 invocation** (đường `7 -> 3/4 -> 1/2 -> 1`).
- Với `n = 4.000`: nhiều nhất **13 invocation** (vì `ceil(log2(4000)) + 1 = 12 + 1 = 13`). Nếu chỉ đếm lời gọi con ở dưới lời gọi gốc thì là 12.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` | `[]` | `[]` |
| `[300]` | `[300]` | `[300]` |
| `[300, 250]` | `[250, 300]` | `[250, 300]` |
| `[290, 250, 310, 250, 275, 330, 265]` | `[250, 250, 265, 275, 290, 310, 330]` | `[250, 250, 265, 275, 290, 310, 330]` |

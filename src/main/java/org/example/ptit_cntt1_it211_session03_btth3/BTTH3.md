
# Bài tập 3: Thực hành với Postman dùng API mẫu

## Mục tiêu
Làm quen với Postman thông qua API giả lập của JSONPlaceholder.
API sử dụng:
`https://jsonplaceholder.typicode.com`

# Bước 1: Mở Postman và tạo Collection
1. Mở ứng dụng Postman.
2. Chọn **New → Collection**.
3. Đặt tên collection là `BaiTap_WebService`.
4. Nhấn **Create** để tạo collection.
---

# Bước 2: Tạo request GET tất cả bài viết
## Thực hiện
1. Nhấn **New → HTTP Request**.
2. Chọn method `GET`.
3. Nhập URL:
```text
https://jsonplaceholder.typicode.com/posts
```
4. Nhấn **Send**.
## Kết quả
* Status trả về: `200 OK`
* Body trả về là mảng JSON gồm 100 bài viết.
* Trong tab Headers có:
  `Content-Type: application/json`
5. Nhấn **Save** và lưu request vào collection `BaiTap_WebService`.
Tên request: `GET_All_Posts`
---
# Bước 3: Tạo request GET một bài viết cụ thể
## Thực hiện

1. Tạo request mới.
2. Chọn method `GET`.
3. Nhập URL:
```text
https://jsonplaceholder.typicode.com/posts/1
```
4. Nhấn **Send**.
## Kết quả
* Status: `200 OK`
* Response trả về object của bài viết có id = 1.
5. Lưu request với tên `GET_Post_By_Id`.

---
# Bước 4: Tạo request POST tạo bài viết mới
## Thực hiện
1. Tạo request mới.
2. Chọn method `POST`.
3. Nhập URL:

```text
https://jsonplaceholder.typicode.com/posts
```
4. Chọn tab **Body → raw → JSON**.
5. Nhập dữ liệu:

```json
{
  "title": "Bai tap Postman",
  "body": "Noi dung bai viet",
  "userId": 1
}
```
6. Nhấn **Send**.

## Kết quả
* Status: `201 Created`
* Response trả về object mới kèm id mới, ví dụ:

```json
{
  "title": "Bai tap Postman",
  "body": "Noi dung bai viet",
  "userId": 1,
  "id": 101
}
```

7. Lưu request với tên `POST_Create_Post`.
---
# Bước 5: Tạo request DELETE bài viết
## Thực hiện
1. Tạo request mới.
2. Chọn method `DELETE`.
3. Nhập URL:

```text
https://jsonplaceholder.typicode.com/posts/1
```

4. Nhấn **Send**.
## Kết quả
* Status: `200 OK`
* API giả lập không xóa dữ liệu thật nhưng vẫn trả kết quả thành công.

5. Lưu request với tên `DELETE_Post`.
---

# Bước 6: Export Collection
## Thực hiện
1. Chuột phải vào collection `BaiTap_WebService`.
2. Chọn `Export`.
3. Chọn `Collection v2.1`.
4. Lưu file `.json`.
---

# Kết quả đạt được
Sau khi hoàn thành, collection gồm 4 request:

```text
BaiTap_WebService
├── GET_All_Posts
├── GET_Post_By_Id
├── POST_Create_Post
└── DELETE_Post
```
Người thực hiện đã làm quen với:

* HTTP Method (GET, POST, DELETE)
* URL API
* JSON Request/Response
* Status Code
* Sử dụng Postman để kiểm thử Web Service.

# Cài đặt và chạy được MongoDB từ thư mục bin chứa mongo các tệp tin exe thực thi

### 1. Chạy mongo truy cập thư mục bin nơi chứa mongo.exe

mongo => chạy mongo 

### 2. chạy lệnh show hiển thị các db hiện tại 

show dbs 

### 3. Chọn một database hoặc thay đổi database

use db_name

4. tạo database mới 

#### bước 1 tạo mới database : 

use db_name

#### bước 2. Tạo ra collection : một tập dữ liệu giống như một bảng

db.createCollection("collection_name")

#### bước 3. Hiển thị danh sách database

show dbs

#### b4. Chọn một database 

 use db_name

#### b5. Hiển thị các collection == bảng trong sql

show collections


#### b6. Hiển thị database  hiện tại

db

#### b7. Xóa database hiện tại

db.DropDatabase()

#### b8. Thêm một dữ liệu mới được gọi là thêm document có cấu trúc giống dạng cây và là đối tượng json.

db.users.insert({key:value} )

ví dụ : Thiết kế db lưu dạng json :

{} ==> Object 

{
   key:value, // key được coi là thuộc tinh
   key1:value1,  // value được coi là giá trị
   key2:["value1","value2","value3"],      // cũng có thể là một giá trị kiểu mảng
   key3:{} ,   // hoặc là một đối tượng docment tài liệu khác
   key4: [ {},{}] // hoặc là một mảng các đối tượng

}

#### Thêm mới một document bằng lệnh Insert 

db.users.insert({user_name: "Khoa Pham"})

hoặc 

db.users.insert({user_name: " Khoa Pham",password:"qwe",email:"email@gmail.com",status : "active"})


#### b9. Hiển thị document của 1 collection == hiển thị một tài liệu của một bộ sưu tập.

Cú pháp : db.name_collection.find()

lệnh ví dụ users là một collection đã được tạo. 

db.users.find();

hoặc hiển thị có cấu trúc

db.users.find().pretty()

####. Ví dụ Insert 1 đối tượng có key giá trị là một mảng skill value

{
	user_name: "Hoang Hiep",
	password : "131312ht",
	email    : "hoanghiep1x9@gmail.com",
	skill     : ["html","css","php","laravel","anglar"],
	status   : "active"

}

ví dụ lệnh để insert nó :

db.users.insert(

{
	user_name: "Hoang Hiep",
	password : "131312ht",
	email    : "hoanghiep1x9@gmail.com",
	skill     : ["html","css","php","laravel","anglar"],
	status   : "active"

}
)


###  Xóa một collection => bộ sưu tập

db.users.drop()


###  Xuất dữ liệu ra 

#### Xuất ra file dạng json

+ exit => thoát db hiện tại
+ show dbs => xem các db hiện có
+ mongoexport -d name_database -c name_collection -o "path đường dẫn lưu file.json"

Ví dụ :

mongoexport -d Shopping -c users -o "C:\Users\HoangHiep\Desktop\users.json"


#### xuất định dạng csv và các cột chứa

mongoexport -d Shopping -c users --type=csv -o "C:\Users\HoangHiep\Desktop\users.csv" -f id,users_name,password,email,skill,status

### Xóa collection hiện tại và import collection mới

#### import từ file json 
+ exit => thoát db hiện tại từ thư mục bin chạy lệnh import
+ mongoimport -d db_name -c name_collection --file "path đường dẫn và tên file"

từ thư mục mogon ví dụ : C:\MongoDB\Server\3.4\bin> chạy lệnh :
 
mongoimport -d Shopping -c users --file "C:\Users\HoangHiep\Desktop\data\users.json"


#### import từ file csv

C:\Users\HoangHiep\Desktop\users.csv

mongoimport -d Shopping -c users --file "C:\Users\HoangHiep\Desktop\users.csv" --type=csv --headerline



### Xuất tất cả các collection có trong db 

#### sử dụng module mongodump

^C ==> thoát mongo.exe đang chạy

Chạy lệnh từ thư mục chứa bin\mongo.exe

mongodump -d name_database -o "path chứa các file collection"  

ví dụ :

mongodump -d Shopping -o "C:\Users\HoangHiep\Desktop\data\export"


#### Xuất database ra dạng file zip 

mongodump -d name_database -o "path chứa các file collection ví dụ C:\Users\HoangHiep\Desktop\data\export\shopping"  --gzip


#### xuất Export vào 1 tập tin zip 

mongodump -d name_database --gzip --archive=name_file.gz

sau đó gõ : 

dir => để hiển thị các tập tin và thư mục 

#### Export database và import databse

+ mongo  => chạy mongo từ thư mục bin
+ use name_db  => chọn db
+ db.dropDatabase() => xóa db
+ show dbs => hiển thị các db
+ exit => thoát db hiện tại
+ mongorestore -d name_database_create "path thư mục chứa các file collection mà có chứa các file đuôi .bson"

ví dụ : 

mongorestore -d shopping "C:\Users\HoangHiep\Desktop\data\export\Shopping"

+ show dbs => hiển thị các databse hiện có
+ user shopping => chọn databse 
+ db.dropDatabase() => xóa databse để tiếp tục import 
+ exit => thoát mongo.exe


### Khôi phục databse 

#### Làm việc với các thư mục có file --gzip

chạy lại các bước chỉ đổi bước backup thư mục :

mongorestore -d shopping "C:\Users\HoangHiep\Desktop\data\export2\Shopping" --gzip

#### Với 1 file backup databse duy nhất

chạy lại các bước chỉ đổi bước backup thư mục chuyển file vào thư mục bin :

mongorestore -d shopping  --gzip --archive=name_file.gz



## Tài liệu tham khảo trong mongo db.

https://docs.mongodb.com/manual/reference/

I. Tài liệu khai thác các truy vấn query tìm kiếm - thêm - sửa - xóa - biểu thức tính toán

	Operators : => https://docs.mongodb.com/manual/reference/operator/
 
 	+  Projection Operators =>  ý nghĩa các cú pháp tham chiếu trong query tìm kiếm va lấy ra của mongo   => https://docs.mongodb.com/manual/reference/operator/query/#projection-operators

	+ Query Selectors => Các query so sánh ví dụ lớn hơn nhỏ hơn bằng.. trong tìm kiếm từ collection của mongo. => https://docs.mongodb.com/manual/reference/operator/query-comparison/
	
	+ Query Logic  => Các query điều kiện so sánh logic với các value field element  ví dụ Or hoặc And  trong query mongo => https://docs.mongodb.com/manual/reference/operator/query-logical/

	+ Element Query => Các query điều kiện với element có trong document tìm kiếm của mongo ví dụ : Phần tử có tồn tại ko hoặc phần tử loại gì.. 

	+ Evaluation Query => Các query điều kiện với value của các element có trong document của collection => https://docs.mongodb.com/manual/reference/operator/query-evaluation/

	+  Query  Array Value => Truy vấn trong Array value của 1 trường trong document. => https://docs.mongodb.com/manual/reference/operator/query-array/
      
      	+ Query Projection => Truy vấn tham chiếu  operator  là một tập hợp con của một element trong document => Dấu $ là một toán tử tìm kiếm trong mảng và trả về yếu tố đầu tiên thỏa mãn điều kiện của mảng phần tử hoặc mảng document.

	=> Đối số thứ 2 chỉ có thể là 1 bởi nó tương đướng findOne(); => Xem thêm https://docs.mongodb.com/manual/reference/operator/projection/

	


	
	 
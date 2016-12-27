``
***
# Các lệnh làm việc trực tiếp với database mongo 

Để chạy một command sử dụng 

`db.runCommand( { <command> } )`

## User Commands => Các lệnh thực hiện bởi người sử dụng
## Database Operations => Các lệnh tùy chọn làm việc với database
## Internal Commands => Các lệnh làm việc với 
## Auditing Commands



### 1. User Commands - Lệnh thực hiện bởi người sử dụng 

1. Nhóm Aggregation Commands => Các lệnh làm việc với tập dữ liệu collection như thống kê bản ghi hay lọc riêng biệt hoặc nhóm 

+ Tên lệnh : [aggregate](https://docs.mongodb.com/manual/reference/command/aggregate/#dbcmd.aggregate) => 

ý nghĩa tập hợp dữ liệu có trong collection theo từng nhóm để tính toán trả về dữ liệu cú pháp 

PipeLine ==> Thuật ngữ thổi còi tập hợp. Pipe có các giai đoạn chuyển đổi dòng dữ liệu đầu vào và trả về dữ liệu cuối cùng.

// một đoạn lệnh ví dụ tập hợp collection articles để tính toán dữ liệu : 

                db.runCommand( {
                    aggregate: "articles",
                    pipeline: [
                        { $project: { tags: 1 } },
                        { $unwind: "$tags" },
                        { $group: { _id: "$tags", count: { $sum : 1 } } }
                    ],
                    cursor: { }
                } )
+ Tên lệnh : [Count](https://docs.mongodb.com/manual/reference/command/count/#examples) => đếm số document có trong collection 
 
            db.runCommand( { count: 'orders' } )

+ Tên lệnh [distinct](https://docs.mongodb.com/manual/reference/command/distinct/#return-distinct-values-for-a-field) 

=> trả về những dữ liệu có giá trị duy nhất của một collection dựa theo field 

            db.runCommand ( { distinct: "inventory", key: "dept" } )

+ Tên lệnh [group](https://docs.mongodb.com/manual/reference/command/group/#group-by-two-fields)
=> Nhóm dữ liệu của collection dựa vào field là value của key 

                db.runCommand(
                    {
                        group: {
                            ns: 'orders',
                            key: {ord_dt: 1, 'item.sku': 1},
                            cond: {ord_dt: {$gt: new Date('01/01/2012')}},
                            $reduce: function (curr, result) {
                            },
                            initial: {}
                        }
                    }
                )

+ Tên lệnh [mapReduce](https://docs.mongodb.com/manual/reference/command/mapReduce/#dbcmd.mapReduce)
=> Lập bản đồ cho các tập hợp dữ liệu lớn. Map-Reduce là một hệ xử lý dữ liệu để cô đọng một khối lượng lớn dữ liệu thành các kết quả tổng thể có ích. 

ví dụ : 


           db.runCommand( {
                 mapReduce: <input-collection>,
                 map:  function() {emit(key,value);},
                 reduce: function(key,values) {return reduceFunction},
                 out: { merge: <output-collection> },
                 query: <query>
               })


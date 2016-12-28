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

##### 1. Nhóm Aggregation Commands => Các lệnh làm việc với tập dữ liệu collection như thống kê bản ghi hay lọc riêng biệt hoặc nhóm 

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

##### 2. Geospatial Commands 

+ Tên lệnh [geoNear](https://docs.mongodb.com/manual/reference/command/geoNear/#examples)

=> Thực hiện tìm kiếm dựa vào dữ liệu liên quan đến địa lý như tọa độ của một document.
                db.runCommand(
                    {
                        geoNear: "places",
                        near: { type: "Point", coordinates: [ -73.9667, 40.78 ] },
                        spherical: true,
                        query: { category: "public" },
                        readConcern: { level: "majority" }
                    }
                )

+ Tên lệnh [geoSearch](https://docs.mongodb.com/manual/reference/command/geoSearch/#examples)
=> Các geoSearch tăng cường tìm kiếm bằng cách tạo ra nơi chứa của object "buckets" kết quả tiêu chuẩn.

                db.runCommand(
                    {
                        geoSearch: "places",
                        near: [ -73.9667, 40.78 ],
                        search : { type : "restaurant" },
                        readConcern: { level: "majority" }
                    }
                )


##### 3. Query and Write Operation Commands 

+ Lệnh : [find](https://docs.mongodb.com/manual/reference/command/find/#examples)
=> Lấy ra các document có trong collection

                    db.runCommand(
                        {
                            find: "restaurants",
                            filter: { rating: { $gte: 9 }, cuisine: "italian" },
                            projection: { name: 1, rating: 1, address: 1 },
                            sort: { name: 1 },
                            limit: 5
                        }
                    )

=> find == tìm kiếm trong collection lọc các rating lớn hơn hoặc bằng 9 và có cuisien bằng italian => sau đó lấy ra cột name: và rating: address sắp xếp theo name và lấy ra 5 bản ghi.

+ Lệnh : [insert](https://docs.mongodb.com/manual/reference/command/insert/#examples)

=> Thêm mới một document vào collection 

                db.runCommand(
                    {
                        insert: "users",
                        documents: [
                            { _id: 2, user: "ijk123", status: "A" },
                            { _id: 3, user: "xyz123", status: "P" },
                            { _id: 4, user: "mop123", status: "P" }
                        ],
                        ordered: false,
                        writeConcern: { w: "majority", wtimeout: 5000 }
                    }
                )

+ Lệnh [update](https://docs.mongodb.com/manual/reference/command/update/#examples)

=> Lệnh cho phép cập nhập những bản ghi có document phù hợp.

                db.runCommand(
                    {
                        update: "users",
                        updates: [
                            {
                                q: { user: "abc123" }, u: { $set: { status: "A" }, $inc: { points: 1 } }
                            }
                        ],
                        ordered: false,
                        writeConcern: { w: "majority", wtimeout: 5000 }
                    }
                )

+ Lệnh [Delete](https://docs.mongodb.com/manual/reference/command/delete/#examples)
=> lệnh xóa một bản ghi document phù hợp trong collection

                db.runCommand(
                    {
                        delete: "orders",
                        deletes: [ { q: { status: "D" }, limit: 1 } ]
                    }
                )

+ Lệnh [findAndModify](https://docs.mongodb.com/manual/reference/command/findAndModify/#examples)
=> Trả về và sửa đổi một document duy nhất

                db.runCommand(
                    {
                        findAndModify: "people",
                        query: { name: "Tom", state: "active", rating: { $gt: 10 } },
                        sort: { rating: 1 },
                        update: { $inc: { score: 1 } }
                    }
                )


### Database Operations¶ => Lệnh thực hiện với database

#####1. Authentication Commands => Thực hiện việc xác thực với databse từ Command

+ Lệnh : [logout](https://docs.mongodb.com/manual/reference/command/logout/#dbcmd.logout)
=> Kết thúc việc kết nối giao diện database hiện thời 

              db.runCommand({logout:1})

+ Lệnh : [authenticate](https://docs.mongodb.com/manual/reference/command/authenticate/#dbcmd.authenticate)
=> Bắt đầu bằng 1 phiên xác thực 

             db.auth( "username", "password" )

+ Lệnh : [copydb](https://docs.mongodb.com/manual/reference/command/copydb/)
=> Sao chép một databse từ serve khác tới serve này 👍 
           
                use admin
                db.runCommand({
                    copydb: 1,
                    fromdb: "test",
                    todb: "records",
                    fromhost: "example.net",
                    username: "reportingAdmin",
                    nonce: "<nonce>",
                    key: "<passwordhash>"
                })

+ Lệnh : [copydbgetnonce]
=> 	Đây là một lệnh nội bộ trong command để tạo ra một mật khẩu một lần để sử dụng với các copydb lệnh
                     use admin
            db.runCommand({
                copydb: 1,
                fromdb: "test",
                todb: "records",
                copydbgetnonce:1,
                fromhost: "example.net",
                username: "reportingAdmin",
                nonce: "<nonce>",
                key: "<passwordhash>"
            })

+ Lệnh : [getnonce](https://docs.mongodb.com/manual/reference/command/getnonce/#dbcmd.getnonce)
=> Đây là một lệnh nội bộ  trong command tạo ra một mật khẩu cho một lần xác thực 

xem ví dụ trong này : cái này hơi khó hiểu 👍  [ví dụ ](https://github.com/mongodb/specifications/blob/master/source/auth/auth.rst)

+ Lệnh : [authSchemaUpgrade](https://docs.mongodb.com/manual/reference/command/)
=> hỗ trợ nâng cấp hệ thống 

##### 2. User Management Commands => Quản lý người sử dụng từ commands 



+ Lệnh : [createUser](https://docs.mongodb.com/manual/reference/command/createUser/#external-credentials)
=> Tạo một người dùng mới 

ví dụ 👍 


                db.getSiblingDB("products").runCommand( { createUser: "accountAdmin01",
                    pwd: "cleartext password",
                    customData: { employeeId: 12345 },
                    roles: [
                        { role: "clusterAdmin", db: "admin" },
                        { role: "readAnyDatabase", db: "admin" },
                        "readWrite"
                    ],
                    writeConcern: { w: "majority" , wtimeout: 5000 }
                } )



+ Lệnh : [updateUser](https://docs.mongodb.com/manual/reference/command/updateUser/#example)

=> Cập nhập dữ liệu người dùng databse mongo

                use products
                db.runCommand( { updateUser : "appClient01",
                    customData : { employeeId : "0x3039" },
                    roles : [
                        { role : "read", db : "assets"  }
                    ]
                } )

+ Lệnh : [dropUser](https://docs.mongodb.com/manual/reference/command/dropUser/#example)

=> Xóa một người dùng 

                use products
                db.runCommand( {
                    dropUser: "reportUser1",
                    writeConcern: { w: "majority", wtimeout: 5000 }
                } )

+ Lệnh : [dropAllUsersFromDatabase](https://docs.mongodb.com/manual/reference/command/dropAllUsersFromDatabase/#example) 

=> Xóa tất cả người sử dụng trong database

                use products
                db.runCommand( { dropAllUsersFromDatabase: 1, writeConcern: { w: "majority" } } )


+ Lệnh : [grantRolesToUser](https://docs.mongodb.com/manual/reference/command/grantRolesToUser/#example)

=> Gán vai trò cho một người sử dụng 

                use products
                db.runCommand( { grantRolesToUser: "accountUser01",
                    roles: [
                        { role: "read", db: "stock"},
                        "readWrite"
                    ],
                    writeConcern: { w: "majority" , wtimeout: 2000 }
                } )

+ Lệnh : [revokeRolesFromUser](https://docs.mongodb.com/manual/reference/command/revokeRolesFromUser/#example)

=> Lệnh xóa bỏ một vai trò của người sử dụng 

                use products
                db.runCommand( { revokeRolesFromUser: "accountUser01",
                    roles: [
                        { role: "read", db: "stock" },
                        "readWrite"
                    ],
                    writeConcern: { w: "majority" }
                } )

+ Lệnh :  [usersInfo](https://docs.mongodb.com/manual/reference/command/usersInfo/#examples)

=> Lệnh thông tin về một người dùng được xác định 

                db.runCommand(
                    {
                        usersInfo:  { user: "Kari", db: "home" },
                        showPrivileges: true
                    }
                )


#### Role Management Commands => Quản lý vai trò người sử dụng

+ Lệnh : [createRole](https://docs.mongodb.com/manual/reference/command/createRole/#example)

=> Tạo mới một vai tên vai trò 

                use admin
                db.runCommand({ createRole: "myClusterwideAdmin",
                    privileges: [
                        { resource: { cluster: true }, actions: [ "addShard" ] },
                        { resource: { db: "config", collection: "" }, actions: [ "find", "update", "insert", "remove" ] },
                        { resource: { db: "users", collection: "usersCollection" }, actions: [ "update", "insert", "remove" ] },
                        { resource: { db: "", collection: "" }, actions: [ "find" ] }
                    ],
                    roles: [
                        { role: "read", db: "admin" }
                    ],
                    writeConcern: { w: "majority" , wtimeout: 5000 }
                })

+ Lệnh : [updateRole](https://docs.mongodb.com/manual/reference/command/updateRole/#example)

=> Cập nhập vai trò người dùng được định nghĩa

                use admin
                db.runCommand(
                    {
                        updateRole: "myClusterwideAdmin",
                        privileges:
                            [
                                {
                                    resource: { db: "", collection: "" },
                                    actions: [ "find" , "update", "insert", "remove" ]
                                }
                            ],
                        roles:
                            [
                                { role: "dbAdminAnyDatabase", db: "admin" }
                            ],
                        writeConcern: { w: "majority" }
                    }
                )

+ Lệnh : [dropRole](https://docs.mongodb.com/manual/reference/command/dropRole/#example)

=> Lệnh xóa một vai trò người dùng

                use products
                db.runCommand(
                    {
                        dropRole: "readPrices",
                        writeConcern: { w: "majority" }
                    }
                )

+ Lệnh : [dropAllRolesFromDatabase]()

=> XÓa tất cả vai trò của người dùng được định nghĩa từ 1 db

                use products
                db.runCommand(
                    {
                        dropAllRolesFromDatabase: 1,
                        writeConcern: { w: "majority" }
                    }
                )

+ Lệnh : [grantPrivilegesToRole](https://docs.mongodb.com/manual/reference/command/grantPrivilegesToRole/#example)

=> Gán quyền cho một vai trò được định nghĩa 

                use products
                db.runCommand(
                    {
                        grantPrivilegesToRole: "service",
                        privileges: [
                            {
                                resource: { db: "products", collection: "" }, actions: [ "find" ]
                            },
                            {
                                resource: { db: "products", collection: "system.js" }, actions: [ "find" ]
                            }
                        ],
                        writeConcern: { w: "majority" , wtimeout: 5000 }
                    }
                )


+ Lệnh : [revokePrivilegesFromRole ](https://docs.mongodb.com/manual/reference/command/revokePrivilegesFromRole/#example)

=> Xóa một quyền của một vai trò người dùng được định nghĩa 

                use products
                db.runCommand(
                    {
                        revokePrivilegesFromRole: "associate",
                        privileges:
                            [
                                {
                                    resource: { db: "products", collection: "" },
                                    actions: [ "createCollection", "createIndex", "find" ]
                                },
                                {
                                    resource: { db: "products", collection: "orders" },
                                    actions: [ "insert" ]
                                }
                            ],
                        writeConcern: { w: "majority" }
                    }
                )


+ Lệnh : [grantRolesToRole](https://docs.mongodb.com/manual/reference/command/grantRolesToRole/#example)

=> Gán nhiều vai trò tới 1 vai trò người dùng

                use products
                db.runCommand(
                    { grantRolesToRole: "productsReaderWriter",
                        roles: [
                            "productsReader"
                        ],
                        writeConcern: { w: "majority" , wtimeout: 5000 }
                    }
                )
                

+ Lệnh : [revokeRolesFromRole]()

=> Lệnh xóa bỏ nhiều vai trò từ một vai trò 


                use emea
                db.runCommand( { revokeRolesFromRole: "purchaseAgents",
                    roles: [
                        "writeOrdersCollection",
                        "readOrdersCollection"
                    ],
                    writeConcern: { w: "majority" , wtimeout: 5000 }
                } )


+ Lệnh : [rolesInfo](https://docs.mongodb.com/manual/reference/command/rolesInfo/#examples)

=> Lệnh trả về thông tin của một vai trò hoặc nhiều vai trò

                db.runCommand(
                    {
                        rolesInfo: [
                            { role: "associate", db: "products" },
                            { role: "manager", db: "resources" }
                        ]
                    }
                )   

+ Lệnh : [invalidateUserCache](https://docs.mongodb.com/manual/reference/command/invalidateUserCache/#definition)

=> Xóa bỏ bộ nhớ cache của người dùng và vai trò người dùng 

              db.runCommand( { invalidateUserCache: 1 } )


#### Replication Commands

=> Nhân bản cơ sở dữ liệu để lưu trữ ở nơi khác đề phòng trường hợp bất trắc

+ Lệnh : [replSetFreeze]()

=> Ngăn cản một bản sao tìm kiếm 








http://api.mongodb.com/internal/current/commands.html

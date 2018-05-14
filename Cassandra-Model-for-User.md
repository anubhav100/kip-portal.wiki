### There are their methods in User table:-
 ` def createUser(userInfo: UserInfo): Future[ResultSet]`

  `def getUserByEmail(email: String): Future[UserInfo]`

  `def updateCategoryByEmail(email: String, category: Category.Value): Future[ResultSet]`

### ORM for the table is as follow:-

  `object email extends StringColumn(this) with PartitionKey`

  `object category extends Col[Category.Value](this) with Index`

  `object passWord extends StringColumn(this)`

Here, Category is of type `Enum` so that we can limit the category type from the side of store too.

### **Category** is as follow:-
`object Category extends Enumeration {`

  `type Category = Value`
  `val Root, Admin, Trainer, Trainee = Value`
`}`
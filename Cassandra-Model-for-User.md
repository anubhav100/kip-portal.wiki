### There are their methods in User table:-
 ` def createUser(userInfo: UserInfo): Future[ResultSet]`

  `def getUserByEmail(email: String): Future[UserInfo]`

  `def updateCategoryByEmail(email: String, category: Category.Value): Future[ResultSet]`

   `def updatePasswordByEmail(email: String, password: String): Future[ResultSet]`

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

**Table is as follow** 
CREATE TABLE portal.user (
    email text PRIMARY KEY,

    category text,

    password text

    ) WITH bloom_filter_fp_chance = 0.01

    AND caching = {'keys': 'ALL', 'rows_per_partition': 'NONE'}

    AND comment = ''

    AND compaction = {'class': 'org.apache.cassandra.db.compaction.SizeTieredCompactionStrategy', 'max_threshold': 
'32', 'min_threshold': '4'}

    AND compression = {'chunk_length_in_kb': '64', 'class': 'org.apache.cassandra.io.compress.LZ4Compressor'}

    AND crc_check_chance = 1.0

    AND dclocal_read_repair_chance = 0.1

    AND default_time_to_live = 0

    AND gc_grace_seconds = 864000

    AND max_index_interval = 2048

    AND memtable_flush_period_in_ms = 0

    AND min_index_interval = 128

    AND read_repair_chance = 0.0

    AND speculative_retry = '99PERCENTILE';

    CREATE INDEX user_category_idx ON portal.user (category);
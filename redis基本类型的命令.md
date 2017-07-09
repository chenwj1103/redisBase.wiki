# String 
- SET key value [EX seconds] [PX milliseconds] [NX|XX]
    `如果key存在的话，则覆盖该key的value 且超时时间失效`
- SETEX key seconds value `设置超时时间`   
- PSETEX key milliseconds value
- INCR key  /INCRBY key increment /INCRBYFLOAT key increment
     `如果key对应的value是整数类型的字符串，则对key的值加1 （原子操作） 否则返回错误,如果key不存在时，则在将key的value置为0 然后操作`
- DECR key 
- MGET key [key ...] `批量获取  所有的key必须集群的一个节点上`
- MSET key value [key value ...] `都重新赋值`
- MSETNX key value [key value ...] `原子操作`
- APPEND key value `在字符串后加字符 返回字符串的长度`
- GETSET key value  `返回原先的字符串`
- SETRANGE key offset value  `这个命令的作用是覆盖key对应的string的一部分，从指定的offset处开始，覆盖value的长度`
- STRLEN key `返回key的string类型value的长度`


#  List 
   `基于linkList实现的  增 删除比较快 查询比较慢` 
- LPUSH key value [value ...] `从左侧放一个元素到key里`
- RPUSH key value [value ...]
- LPUSHX key value `当key存在时插入 ，不存在则不进行任何操作`
- LPOP key `移除并返回第一个元素`
- RPOP key
- LLEN key `返回list的长度`
- BLPOP key [key ...] timeout   `因为当给定列表内没有任何元素可供弹出的时候， 连接将被 BLPOP 命令阻塞 ????`
- BRPOPLPUSH source destination timeout   
   `原子性地返回并移除存储在 source 的列表的最后一个元素（列表尾部元素）， 并把该元素放入存储在 destination 的列表的第一个元素位置（列表头部）`
- LINDEX key index `返回列表里的下标为lindex的元素`
- LINSERT key BEFORE|AFTER pivot value `在某个值前/后 插入元素`
- LREM key count value   `移除count个value值 count>0从左 <0从右 =0所有的`
- LSET key index value   `设置index位置的值为value`
- LTRIM key start stop   `修剪元素为start到stop的元素组成的集合`

#   Hash 
   `键值对的个数没有限制`
- HDEL key field [field ...]  `删除该key的field字段的值`
- HEXISTS key field  `该hash里是否存在field的字段`
- HGET key field 
- HGETALL key 
- HINCRBY key field increment
   `增加 key 指定的哈希集中指定字段的数值。如果 key 不存在，会创建一个新的哈希集并与 key 关联。如果字段不存在，则字段的值在该操作执行前被设置为 0`
- HKEYS key `返回该hash所有字段的名字。`
- HLEN key `返回该hash包含字段的的数量`
- HMGET key field [field ...]
- HMSET key field value [field value ...]
- HSET key field value `设置 key 指定的哈希集中指定字段的值。`
- HSCAN key cursor [MATCH pattern] [COUNT count]
- HSETNX key field value
- HSTRLEN key field `查看指定字段的长度`
-  HVALS key `返回 key 指定的哈希集中所有字段的值。`

#  Set集合
- SADD key member [member ...]   `返回添加成功到key集合中的数量`
- SCARD key      `返回集合元素的数量`
- SDIFF key [key ...]  `返回一个集合与给定集合的差集的元素.（差集）`
- SDIFFSTORE destination key [key ...]   `不同之处在于该命令不返回结果集，而是将结果存放在destination集合中.`
- SINTER key [key ...]`（交集）`
- SISMEMBER key member   `返回成员 member 是否是存储的集合 key的成员.`
- SMEMBERS key  
- SMOVE source destination member 
     `将member从source集合移动到destination集合中. 对于其他的客户端,在特定的时间元素将会作为source或者destination集合的成员出现.`
- SPOP key [count] `移除并返回集合中的count个随机元素。`
- SRANDMEMBER key [count] `（随机返回不删除）`
- SREM key member [member ...]`（移除指定元素）`
- SSCAN key cursor [MATCH pattern] [COUNT count]
- SUNION key [key ...] `并集`

   
#   Sorted sets (有序集合)

- ZADD key [NX|XX] [CH] [INCR] score member [score member ...]  `score是double类型的
	   CH: 修改返回值为发生变化的成员总数，原始是返回新添加成员的总数 (CH 是 changed 的意思)。更改的元素是新添加的成员，已经存在的成员更新分数。 所以在命令中指定的成员有相同的分数将不被计算在内。注：在通常情况下，ZADD返回值只计算新添加成员的数量。
	   INCR: 当ZADD指定这个选项时，成员的操作就等同ZINCRBY命令，对成员的分数进行递增操作。`
- ZCARD key `返回key的有序集元素个数。`
- ZCOUNT key min max 
- ZINCRBY key increment member 
- ZINTERSTORE destination numkeys key [key ...] [WEIGHTS weight] [SUM|MIN|MAX] 
     `默认情况下，结果中一个元素的分数是有序集合中该元素分数之和，前提是该元素在这些有序集合中都存在。因为交集要求其成员必须是给定的每个有序集合中的成员，结果集中的每个元素的分数和输入的有序集合个数相等。 weight 加权`
- ZUNIONSTORE destination numkeys key [key ...] [WEIGHTS weight] [SUM|MIN|MAX]
- ZLEXCOUNT key min max    `min 在有序集合中分数排名较小的成员   
     成员名称前需要加 [ 符号作为开头, [ 符号与成员之间不能有空格 - 可以使用 - 和 + 表示得分最小值和最大值 - min 和 max 不能反`
- ZRANGE key start stop [WITHSCORES]
- ZRANGEBYLEX key min max [LIMIT offset count] 
     `返回指定成员区间内的成员，按成员字典正序排序, 分数必须相同。 在某些业务场景中,需要对一个字符串数组按名称的字典顺序进行排序时,可以使用Redis中SortSet这种数据结构来处理。`
- ZRANGEBYSCORE key min max [WITHSCORES] [LIMIT offset count]
- ZRANK key member `返回有序集key中成员member的排名。`
- ZREM key member [member ...] `移除某个元素`
- ZREMRANGEBYLEX key min max  `分数必须相同。` 
- ZREMRANGEBYRANK key start stop
- ZREMRANGEBYSCORE key min max
- ZREVRANK key member 
- ZSCAN key cursor [MATCH pattern] [COUNT count]
- ZSCORE key member 

# BitMap 
   `存储布尔性质的值，节约内存，快速实现业务 二进制的value`
- SETBIT key offset value   `2的32次方`
- GETBIT key offset 
- BITCOUNT key [start end] `对整个字符串进行计数，start end参数 值为1的个数`
- BITFIELD key [GET type offset] [SET type offset value] [INCRBY type offset increment] [OVERFLOW WRAP|SAT|FAIL]  ？？？
- BITOP operation destkey key [key ...]   `BITOP 支持四种表达式运算: AND（交集）, OR（并集）, XOR（异或） 和NOT（取非）`

 # HyperLogLog 
`（如果我们要实现记录网站每天访问的独立IP数量这样的一个功能）`
   `在 Redis 里面，每个 HyperLogLog 键只需要花费 12 KB 内存`  
- PFADD key element [element ...]  `将元素添加至 HyperLogLog  如果 HyperLogLog 的基数估算值在命令执行之后出现了变化， 那么命令返回 1 ， 否则返回 0 。`
- PFCOUNT key [key ...]  `返回给定 HyperLogLog 的基数估算值`
- PFMERGE destkey sourcekey [sourcekey ...]   `合并多个 HyperLogLog `
#  geospatial indexes
-  GEOADD key longitude latitude member [longitude latitude member ...]  `将指定的地理空间位置（纬度、经度、名称）添加到指定的key中。这些数据将会存储到sorted set`
- GEODIST key member1 member2 [unit] 
    `返回两个给定位置之间的距离。
    指定单位的参数 unit   m/km/mi/ft`
- GEOHASH key member [member ...]  `返回一个或多个位置元素的 Geohash 表示`
- GEOPOS key member [member ...]  `从key里返回所有给定位置元素的位置（经度和纬度）。`


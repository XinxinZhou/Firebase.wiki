push可以支持一个list的message.
set支持一条message
val()可以读取message.
myDataRef.on('child_added', function(snapshot), The child_added event is typically used when retrieving a list of items in Firebase.  返回一级以及其子节点.

myDataRef.on('value', function(snapshot), 返回一级节点

use child_changed to read updated data on blog posts when they are edited:

myDataRef.**once**('child_added', function(snapshot) ， once 只返回最近一次添加的记录


* blistering-heat-3955
* -20150201
* content:
* title: 

snapshot.key = 20150129.

When we fetch data for a node in Firebase, we also retrieve all of its child nodes.

有的时候，冗余是必要的，比如user 与 group, 是多对多的关系。 可以在大的范围,比如group,存放对小的元素的索引。

index-example:

 {
"users": {
"mchen": {
"name": "Mary Chen",
// index Mary's groups in her profile
"groups": {
// the value here doesn't matter, just that the key exists
"alpha": true,
"charlie": true
}
},
...
},
"groups": { 
  "alpha": {
    "member: { "mchen"
     }
   }
 }
}

var ref = new Firebase("https://docs-examples.firebaseio.com/web/org/users/mchen/groups/alpha")
可以通过url，访问到具体哪一个level的数据.


ref.once('value', function(snap) {

snap.forEach(function(ss) {   //可见snap就是一个数组，可以使用foreach来访问每一个节点.
 
}

});


先做好用户验证，设计好数据库以及安全规则，再开发
firebase有内置的email & password 认证，以及第三方  Facebook, Twitter, GitHub, and Google 的账户认证。

If you have existing server-side authentication or single sign-on, you can also easily integrate it with Firebase. Download one of our helper libraries to generate authentication tokens on your own servers. (啥来的)

https://www.firebase.com/docs/web/guide/user-auth.html：
Custom， 订制服务端验证方式。给管理员账户用。
email&password, 给客户端用.
Anonymous,给匿名用户用。


***

{
    "rules": {
      "users": {
        "$uid": {
         ".read": "auth.uid != null && auth.uid == $uid",
         ".write": "auth.uid != null && auth.uid == $uid"
        }
      }
    }
}

权限设置，用户只能访问所属权限内的信息？
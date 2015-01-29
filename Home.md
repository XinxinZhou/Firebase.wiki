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
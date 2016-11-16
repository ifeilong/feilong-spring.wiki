## 1.背景

某商城的代码

![](http://i.imgur.com/N9GKdI0.png)

## 2.问题

1.	代码不优雅
1.	可不可以直接在方法里面写memberId参数呢?

## 3.简单配置

![](http://i.imgur.com/Ylvy58b.png)

### 3.1 参数说明

属性名称 | 描述 | 类型
:---- 	| :---------| :---------
sessionKey  | 在session中保存的标识用户session对象的key | String
sessionMemberClass  | session 里面存放的 用户对象类型 | Class
sessionMemberIdName  | 对象的主键名称 | String


## 4.使用

现在你可以这么写

![](http://i.imgur.com/VhmQHTJ.png)

## 5.内部原理

1. 如果session中的 `sessionKey` 是 null,那么直接返回null; 
1. 如果标识的是session对象本身 `sessionMemberClass`,那么直接获取返回; 
1. 如果标识的是session对象中的某个字段 `sessionMemberIdName`,那么提取该字段返回; 
1. 如果没有配置 `sessionMemberIdName`,那么返回null. 


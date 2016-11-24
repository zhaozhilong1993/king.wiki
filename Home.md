设计初衷
===========
King是一个开源的云计费软件。主要是为了解决大型云系统计费问题。他不但可以按时间维度对一些系统资源进行计费，还可以对接监控平台对平台的流量进行实时计费。King的设计初衷是给云平台提供一个低耦合，高精确的计费模块。

系统架构
===========
King下面包含了3个主要的进程：
#### King-api
King-api 是专门处理API请求的进程
#### King-server
King-server 是生成订单的循环扣费任务的进程
#### King-account
King-account 是专门对账户的资金进行控制的一个进程

处理逻辑
============
```python
                     |(price_create, price_update)           |
client -> king-api ->|(account_create, account_recharge)     | -> database
                     |(oreder_create, order_update)          |
                     
----------------------------------------------------------------------------

king-server <-> database
    |
检测订单状态 [根据资源状态修改order的状态]
	|	
根据订单生成计费任务 [order与cron表比对] -> if order not in cron: innsert -> create cron task from cron:
	|
cron inition -> read cron table and order_action_record table -> rpc king-account to pay bill
	|
cron扣费 
    |
rpc 
    |
king-account
```




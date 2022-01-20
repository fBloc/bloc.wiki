> 备注：下面很多说path的时候，省略了前缀/api/v1/{{resource}}
> 
> 备注：下面存在的接口说明，一定在postman中有对应的例子

# 用户
## 登录
POST /api/v1/user

body:
{
	"name": "xxx",
	"password": "xxx"
}

resp举例:
```
{
	"status_code": 200,
	"status_msg": "",
	"data": {
		"name": "bloc",
		"password": "",
		"token": "68c792b6-521b-45d5-b6a1-97402c535670",
		"create_time": "2021-11-02 01:01:59",
		"super": true
	}
}
```

token作为用户标记放req header中的token字段

## 用户列表
> 普通权限用户也可以获取

GET /api/v1/user

可选get参数：name__contains

resp举例:
```
{
	"status_code": 200,
	"status_msg": "",
	"data": [
		{
			"name": "bloc",
			"id": "68c792b6-521b-45d5-b6a1-97402c535670",
			"create_time": "2021-11-02 01:01:59",
			"super": true
		},
		{
		"name": "tony",
			"id": "b9f958d1-0057-4622-bf67-66565c2bd2e9",
			"create_time": "2021-11-02 22:11:01",
			"super": false
		}
	]
}
```
**id字段，比如为此用户添加特定flow的特定权限的时候会用到**。如[[#flow权限]]body中的user_id

## 添加用户
>1. 只有superuser能够添加
>2. 不能添加同名的user（同名的话返回会提示）

POST  /api/v1/user

body:
{
	"name": "xxx",
	"password": "xxx"
}

resp:
{
	"status_code": 200,
	"status_msg": "",
	"data": "ok"
}

## 删除用户
>只有superuser能够删除

Delete  /api/v1/user/delete_by_id/:user_id

resp:
{
	"status_code": 200,
	"status_msg": "",
	"data": "ok"
}

# function - 函数节点
## function - 用户开发的函数节点
### 获取全部的节点
GET /api/v1/function
postman路径：function - 户开发的函数节点/获取全部函数节点

## function_run_record - 函数节点运行记录
### 通过id精确获取
使用此接口的契机：`flow_run_record`中的`flowFunctionID_map_functionRunRecordID`字段的值，表示的是在flow此次运行中的此节点的运行记录id，通过此id调用当前接口获取详情

GET /api/v1/function_run_record/get_by_id/:id

### 获取某个输入/输出参数的完整值
此记录会详细的记录此function节点运行时候的具体`ipt`（输入参数）和 `opt`(输出参数)的**真实值**。

出于前端显示美观的考虑 & 此值有可能很大的两方面考虑，对值进行了截断。可见例子：
![[Pasted image 20211111225035.png]]

上图中的brief字段就是截断后用于前端展示用的，而`object_storage_key`的值就就是调用此接口可以获取到全部值！

GET /api/v1/object_storage/get_string_value_by_key/:object_storage_key

Postman例子的路径是：/function_run_record.../获取某个输入/输出参数的全部内容...

### 获取此function_run_record的运行日志

GET /api/v1/function_run_record/pull_log_by_id/:function_run_record_id

可选参数：start - 应用的场景是：如果此function正在运行，那么拿到的日志是会更新的，为了获取“实时日志”，就需要从上一次获取到的日志的最后一条的时间作为start继续获取更新的日志

postman路径：function_run_record - 函数节点运行记录/log

返回例子：
```json
{
    "status_code": 200,
    "status_msg": "",
    "data": [
        {
            "data": "start",
            "function_run_record_id": "75d787b1-fe32-490c-8837-cb5eccb7b735",
            "log_level": "info",
            "time": "2022-01-20T04:10:48.636322779Z"
        },
        {
            "data": "输出数量208个",
            "function_run_record_id": "75d787b1-fe32-490c-8837-cb5eccb7b735",
            "log_level": "info",
            "time": "2022-01-20T04:10:48.642710902Z"
        },
        {
            "data": "finished",
            "function_run_record_id": "75d787b1-fe32-490c-8837-cb5eccb7b735",
            "log_level": "info",
            "time": "2022-01-20T04:10:48.642718079Z"
        },
        {
            "data": "function run suc",
            "function_run_record_id": "75d787b1-fe32-490c-8837-cb5eccb7b735",
            "log_level": "info",
            "time": "2022-01-20T04:10:48.642725171Z"
        }
    ]
}
```
其中每项的说明：
data: 日志的具体内容
log_level: info/warning/error
time: UTC的精确到ns的时间（start参数的时候取这个用）
**其他**：处于串联日志的需求，会有一些额外的字段，包括但不限于function_run_record_id

## function_permission - 用户对特定函数节点的权限
下面body中都会用到的permission_type取值说明【 int值 - 值的含义 】：
1 - Read
2 - Execute
3 - AssignPermission

**注意区别flow_permission中的permission_type的取值，两者不一样**

### 为某用户添加权限
POST /api/v1/flow_permission/add_permission

body:
{
	"permission_type": 1,
	"function_id": "b70b2224-a698-4f99-bb72-0c762c39c2cf",
	"user_id": "b9f958d1-0057-4622-bf67-66565c2bd2e9"
}

resp:
{
	"status_code": 200,
	"status_msg": "",
	"data": "ok"
}

### 为某用户删除权限
DELETE /api/v1/flow_permission/remove_permission

body:
{
	"permission_type": 1,
	"function_id": "b70b2224-a698-4f99-bb72-0c762c39c2cf",
	"user_id": "b9f958d1-0057-4622-bf67-66565c2bd2e9"
}

resp:
{
	"status_code": 200,
	"status_msg": "",
	"data": "ok"
}

# flow - 函数编排
## draft_flow - 函数编排草稿
### 创建草稿
POST /api/v1/draft_flow
#### 改动点
1. post body里**不再传**`create_user_id`字段，因为就是当前已登录的用户
2. post body里的`blocs`字段**改为**`flowFunctionID_map_flowFunction`字段
3. `flowFunctionID_map_flowFunction`里
	1. 对于起始节点，其中的`function_id`字段的值写死是`4c0e909e-4176-4ce2-a3f6-f30dab71c936`
	2. 以下字段需变更：
		1. `upstream_bloc_ids` ->`upstream_flowfunction_ids`
		2. `downstream_bloc_ids` ->`downstream_flowfunction_ids`
		3. `bloc_id`-> `function_id`
		4. `param_ipts`下的每个输入，如果是连接的时候，表示上游节点的需要修改: `flow_bloc_id` -> `flow_function_id`
具体例子可见postman，路径：draft_flow - 函数编排草稿/...

### 通过origin_id获取单个草稿
path原本是`/api/v1/flow_draft/:origin_id`
改为`/api/v1/draft_flow/get_by_origin_id/:origin_id`

### 获取草稿列表
GET /api/v1/draft_flow
创建中的字段改变，请求返回也是改变后的字段
- 可选get param参数：
	- name__contains
	- limit
	- offset

### 修改草稿
创建中的字段改变，修改时也需要改变
别的没什么变化

### 提交草稿上线
path原本是`/api/v1/flow_draft/commit/:id`、修改为`/api/v1/draft_flow/commit_by_id/:id`

### 删除草稿
path原本是`/api/v1/flow_draft/:id`修改为`/api/v1/draft_flow/delete_by_origin_id/:id`

## flow
### 通过origin_id查询在线的最新的flow
GET /api/v1/flow/get_latestonline_by_origin_id/:origin_id

此接口不会返回其最近一次的运行状态（因为有此操作的上一个操作[[#获取列表]]已经拿到并显示了）

此接口会**额外返回**此flow下的全部function节点在其最近一次运行任务下的状态(如果有运行记录的话)，方便你渲染需要。字段key是`flowFunctionID_map_status`，字段值如其名字，是一个map，map的key是flow下的flowFunctionID，值是status[^1]

### 通过id查询flow
GET /api/v1/flow/get_by_id/:id
可能此id对应的是老版本哦!

此接口不会返回其最近一次的运行状态（因为有此操作的上一个操作[[#获取列表]]已经拿到并显示了）

此接口会**额外返回**此flow下的全部function节点在其最近一次运行任务下的状态(如果有运行记录的话)，方便你渲染需要。字段key是`flowFunctionID_map_status`，字段值如其名字，是一个map，map的key是flow下的flowFunctionID，值是status[^1]

### 获取列表
GET /api/v1/flow
- 可选get参数是name__contains
- 列表的每一项会带上其**最近一次的运行状态**（如果运行过的话），字段key是`latest_run`, 字段值是个结构体，包含以下字段：start_time、end_time、status[^1]、error_msg

### 设置/更新运行控制参数
PATCH /api/v1/flow/set_execute_control_attributes
提交的body示例：
```json
{
    "id": "83acc482-f1be-426b-9eff-09e0de3a219c",
    "crontab": "* 1 * * *",
    "trigger_key": "kkk",
    "timeout_in_seconds": 6000,
    "retry_amount": 1,
    "retry_interval_in_second": 10,
    "allow_parallel_run": true
}
```

### 通过origin_id进行删除
DELETE /api/v1/flow/delete_by_origin_id/:origin_id
- 注意：逻辑上，需要此flow没有在任何的arrangement下才能够删除


## 运行
### 用户前端触发运行
GET /api/v1/flow/run/by_origin_id/:origin_id

### 用户前端取消运行
GET /api/v1/flow/cancel_run/by_origin_id/:origin_id

## 运行记录
### 获取列表
GET /api/v1/flow_run_record
可选的get参数：
- flow_id: str，获得特定flow版本的运行记录（此flow_id对应的可能是一个老版本的flow）
- flow_origin_id：str，获得flow的运行历史（由于是通过flow_origin_id的，故可能返回老版本的）
- status[^1]
- canceled: bool，被用户前端取消的运行
- timeout_canceled: bool，超时被取消的运行

## flow权限
下面body中都会用到的permission_type取值说明【 int值 - 值的含义 】：
1 - Read
2 - Write
3 - Execute
4 - Delete
5 - AssignPermission
### 为某用户添加权限
POST /api/v1/flow_permission/add_permission

body:
{
	"permission_type": 1,
	"flow_id": "b70b2224-a698-4f99-bb72-0c762c39c2cf",
	"user_id": "b9f958d1-0057-4622-bf67-66565c2bd2e9"
}

resp:
{
	"status_code": 200,
	"status_msg": "",
	"data": "ok"
}

### 为某用户删除权限
DELETE /api/v1/flow_permission/remove_permission

body:
{
	"permission_type": 1,
	"flow_id": "b70b2224-a698-4f99-bb72-0c762c39c2cf",
	"user_id": "b9f958d1-0057-4622-bf67-66565c2bd2e9"
}

resp:
{
	"status_code": 200,
	"status_msg": "",
	"data": "ok"
}

# log - 日志
## http_api_log - http接口调用日志
记录了调用http api的一些日志
POST /api/v1/log

body example:
```
{
	"log_type": 1,
	"start_time": "2021-11-28T15:30:00+08:00",
	"end_time": "2021-11-28T16:30:00+08:00"
}
```
字段说明：
1. log_type：1表示是http_api_log。必填
2. start_time：想要看的日志的开始时间。必填
3. end_time：想要看的日志的结束时间。非必填（若不填自动设置为提交时间）

resp example:
```
{
	"status_code": 200,
	"status_msg": "",
	"data": [
		{
			"data": "user bloc updated draft flow 7acb53e9-c02e-462a-968c-df41aa2300f9",
			"level": "info",
			"time": "2021-11-28T15:30:55.490727563+08:00"
		},
		{
			"data": "user bloc updated draft flow 7acb53e9-c02e-462a-968c-df41aa2300f9",
			"level": "info",
			"time": "2021-11-28T15:31:04.33492136+08:00"
		},
		{
			"data": "user bloc updated draft flow 7acb53e9-c02e-462a-968c-df41aa2300f9",
			"level": "info",
			"time": "2021-11-28T15:31:06.383771153+08:00"
		}
	]
}
```

所以前端上应该有个时间区间选择器

对应的postman地址：`log-日志`

## consumer_scheduling_log - 消费者调度日志
记录了各个flow什么时候被触发了运行之类的任务运行调度信息

与上面的`http_api_log - http接口调用日志`一样（除了log_type的值是2）

# arrangement - 运行编排
#todo


[^1]：值是int类型，分别有如下取值：1 - 已创建；2 - 排队中；3 - 运行中；4 - 用户已取消运行；5 - 超时被取消；6 - 成功；7 - 失败；8 - 被其中某个function拦截运行了（也是成功里的种类）；9 - 由于不被允许并行运行而取消
# Token API


### 功能描述： 
- 以帐号密码方式新建admin_token

### 请求URL： 
- ` http://xx.com/back_end/api/v1/token/`

### 请求方式：
- POST 

### 参数： 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|admin_name|是  |String |用户名   |
|admin_password|是  |String | 密码    |


 ### 返回示例

``` 
  {
    "admin_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJyb290Iiwic3ViIjoiand0IiwiZXhwIjoxNDkxODgyODk5fQ.Y2IyNjQzOGY1OTBmMjc4N2MxNzFlNTkyODc2ZGRlYTQ2YzIyNjQwODkzODJjYTgwMTE3NjRmZmYxMDdmOWZlYg"
  }
```

 ### 返回参数说明 

|参数名|类型|说明|
|:-----  |:-----|-----|
|admin_token|String|用户认证密钥|


 ### 错误状态码 

|参数名|说明|
| :------ | :------ |
|40036|用戶名或密碼缺失|
|40035|用戶名或密碼不合法|
|46004|用户名错误或无此用户|
|46005|密码错误|


***

### 功能描述： 
- admin_token过期更换

### 请求URL： 
- ` http://xx.com/back_end/api/v1/token/`

### 请求方式：
- PUT

### 参数： 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |


 ### 返回示例

``` 
  {
    "admin_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJyb290Iiwic3ViIjoiand0IiwiZXhwIjoxNDkxODgyODk5fQ.Y2IyNjQzOGY1OTBmMjc4N2MxNzFlNTkyODc2ZGRlYTQ2YzIyNjQwODkzODJjYTgwMTE3NjRmZmYxMDdmOWZlYg"
  }
```

 ### 返回参数说明 

|参数名|类型|说明|
|:-----  |:-----|-----|
|admin_token|String|新的用户认证密钥|


 ### 错误状态码 

|参数名|类型|说明|
|:-----  |:-----|-----|
|41001|Number|缺少token参数|
|40014|Number|无效的token|
#RESTful API protocol
-
1. 用户注册：/client/register

	```bash
	{
		name: String,				// 用户为自己设置nickname，用queryProfile|setProfile接口获取|修改。
		emailType: String,			// 0：IMAP 1:oauth 2:gmail native 3:exchange
		emailProvider: String,
		emailHost: String,
		emailSSL: boolean,
		emailPort: int,
		emailAddress: String,
		emailPassword: String,		// Password or refresh token
		platform: String,			// 设备操作系统Adroid, iOS, PC
		deviceModel: String,		// 设备型号，比如iPhone 7，Galaxy Note等等
		pushToken: String,
		deviceId: String,
		autoLogin: boolean,			// 如果用户存在，则自动登录
		otherAcounts: [				// 告诉服务器当前设备上还有哪些其他账号，
			{userId:}				// 服务器根据这个进行同步账号列表，防止有垃圾账号存在
			...						// 如果不提供这个数组，服务器端不进行sync
		],
	}
	```
	服务器返回

	```bash
	{ 
		resultCode: int,
		resultMsg: String,
		data:{
			name: String,				// 用户为自己设置的nickname，可以用queryProfile|setProfile接口获取|修改。
			userId: String,				// 注册的id
			accessToken: String,
			expiresln: String,
			email: String,				// 注册的email
			password: String,			// 新注册的IM账号的密码
			isNewRegistered: boolean,	// 如果是已经存在的账户，则返回false
			badgeSetting: boolean,
			}
	}
	```



2. 用户登录：/client/login

	```bash
	{
		platform: String,			// 设备的操作系统Android，iOS，PC
		deviceModel: String,		// 设备型号，比如iPhone 7，Galaxy Note等等
		pushToken: String,
		deviceId: String,
		password: String,			// IM Password
		emailAddress: String,
		otherAccounts:[				// 告诉服务器当前设备上还有哪些其他账号
			{userId:}				// 服务器根据这个进行同步账号列表，防止有垃圾账号存在
			...						// 如果不提供这个数组，服务器端不进行sync
		],
	}
	```
	服务器返回

	```bash
	{
		resultCode: int,
		resultMsg: String,
		data:{
			accessToken: String,
			expiresln: String,
			badgeSetting: boolean,
		}
	}
	```
- 检查token是否有效：/client/checkToken

	```bash
	{
		accessToken: String,
		platform: String,		// 设备的操作系统Android, iOS，PC
		deviceModel: String 	// 设备型号，比如iPhone 7， Galaxy Note等等
		pushToken: String,
		deviceId: String,
	}
	```
	服务器返回
 
 	```bash
	 {
		resultCode: int,
		resultMsg: String,
	}
	```
- 用户登出：/client/logout

	```bash
	{
		accessToken: String,
		platform: String,			// 设备的操作系统Android，iOS，PC
		deviceModel: String,		// 设备型号，比如iPhone 7，Galaxy Note等等
		pushToken: String,
		deviceId: String,
	}
	```
服务器返回

	```bash
	{
		resultCode: int,
		resultMsg: String,
	}
	```
- 更新设备的push token：/client/updateToken

	```bash
	{
		platform: String,		// 设备的操作系统Android, iOS，PC
		deviceModel: String 	// 设备型号，比如iPhone 7， Galaxy Note等等
		pushToken: String,
		deviceId:string
		accounts:[
			{
				accessToken:
				userId:
				enablePush:
			}…
		],
	}
```

	服务器返回

	```bash
	{
		resultCode: int,
		resultMsg: String,
	}
	```
- 上传联系人：/client/uploadContacts

	```bash
	{
		accessToken: String,
		contacts:[
			{
				email: String,
				displayName: String,
				direction: both/from/to,
				fromCount: int,
				toCount: int,
				lastContactTime: (timeIntervalSince1970),
			}
		],
	}
	```

	服务器返回

	```bash
	{
		resultCode: int,
		resultMsg: String,
		connected:[
			{
				userId: String,
				email: String,
				displayName: String,
			}
		],	
	}
```
- 获取头像

	```bash
	GET 	/public/getavatar?email=someone@edison.tech
	```
	
	response in JSONObject:  
	有头像直接跳转到头像url  
	用户未注册或上传头像则返回404
- 检查是否有local chat message 

	```bash
	{GET /client/getLocalChatMessagesCount?email=someone@edison.tech}
	```
	response in JSONObject:  
	- 有local chat messages，返回一共收到多少条 local chat messages
	
		```bash
		{"email":“someone@gmail.com”,“count” : 6}
		```
		
	- 没有收到过，返回0
	
		```bash
		{"email":“someone@gmail.com”,“count” : 0}
		```
	- 如果用户已经注册过im账号，则返回userId
	
		```bash
		{"status":“registered”,“userId”:“userId”,“avatar”:"xxx"}
		```
- 获取/设置 badge 开关：/client/badgeSetting
	
	获取badge开关  
	request
	
	```bash
	{"accessToken":“xxxxxxxxxx”,“deviceId”:“xxxxxxxxx”, “type”:"get"}
	```
	response
	
	```bash
	{"status":"enable"} or {"status":"disable"}
	```
	设置badge开关  
	request
	
	```bash
	{"accessToken":“xxxxxxxxxx”,“deviceId”:“xxxxxxxxx”, “type”:“set”, “status”:"enable"} or
{"accessToken":“xxxxxxxxxx”,“deviceId”:“xxxxxxxxx”, “type”:“set”, “status”:"disable"}
	```
	response
	
	```bash
	{"status":"enable"} or {"status":"disable"}
	```  
- query profile：/client/queryProfile
	1. 单条查询
		request by email 
		 
		```bash
		{"accessToken":"xxxxxxxxxx",email:"adye2000@163.com"}
		```
		request by userId
		
		```bash
		{"accessToken":"xxxxxxxxxx",userId:"600708"}
		```
		response  
		有头像

		```bash
		{
  		 	"data": {
    			  "userId": "600708",
    			  "email": "adye2000@163.com",
    			  "name": "Tom",
    			  "avatar":"1000/3332"
 			  },
  		 	"resultCode": 1,
  			"resultMsg": "success"
		}
		```
		无头像
		
		```bash
		{
   			"data": {
      			"userId": "600708",
      			"email": "adye2000@163.com",
      			"name": "Tom"
   			},
   			"resultCode": 1,
   			"resultMsg": "success"
		}
		```
		用户不存在
		
		```bash
		{
			"resultCode": 0,
  			"resultMsg": "user not found"
		}
		```  
	- 多条查询  
	request by email list
	
		```bash
		{
			"accessToken":"xxxxxxxxxx",
			"emails":["email1", "email2", "email3"]
		}
		```
	
		response
	
		```bash
		{
  	 		resultCode: int,  
  	 		resultMsg:string,  
  			data:{ 
   		        users:[ 
           			{"email":"email1","found":true,"userId":"1000","name":"Tom","avatar":"1000/3332"},  
	             	{"email":"email2","found":true,"userId":"1000","name":"Jerry"},  
            	 	{"email":"email3","found":false},
         		 ]  
   			}  
}  
	```
	
		request by userId list
	
		```bash
		{
			"accessToken":"xxxxxxxxxx",
			"userIds":["1000", "1001", "2001"]
		}
		```
	
		response
	
		```bash
		{
  			resultCode: int,  
   			resultMsg:string,  
   			data:{ 
    	       	users:[ 
    	        	{"userId":"1000", "found":true, "email":"email1","name":"Tom","avatar":"1000/3332"},  
     	        	{"userId":"1001", "found":true, "email":"email2","name":"Jerry"},  
     	       	{"userId":"2001", "found":false},
     	      ]  
   			}  
	} 
	```  
- set profile：/client/setProfile

	set both name and avatar
	
	```bash
	{"accessToken":"xxxxxxxxxx",name:"tom",avatar:"1000/3332"}
	```
	

	服务器返回
	
	```bash
	{
		resultCode: int,
		resultMsg: String,
	}
	```

错误代码表
--
int Failure = 0;  
int Success = 1;  
int AuthFail = 1001;  
int InternalException = 1002;  
int ParamsError = 1003;


---
---
ep9暴露的RESTful API（http://ep9.stag.easilydo.cc:1056）
GET /voippush
参数
from=
to = 
displayname = #可以为空
token=5f0ea3f46b374889aa68ee0de0dffbae #这是固定的



	



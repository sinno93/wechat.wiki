<!DOCTYPE html>
<html>
	<head>
		<meta charset="utf-8" />
		<link rel="stylesheet" type="text/css" href="css/my.css" />
		<script src="http://apps.bdimg.com/libs/angular.js/1.4.6/angular.min.js"></script>
		
		<title></title>
	</head>
	<body>
		<div div="main" ng-app="chatApp" ng-controller="hello">
			<input type="text" ng-model="name">
			<ul>
				<li ng-repeat="item in users">{{item.name}}</li>
			</ul>
			<div class="login">
				<div class="content">
					<input type="text"  placeholder="用户名"/>
					<input type="button" value="xxx"/>
				</div>
				
			</div>
		</div>
		<script>
		var app = angular.module("chatApp",[]);
		app.controller('hello',function($scope){
			$scope.users=[{name:"郑庆登"},{name:"嘿s嘿嘿"}]
		})
	</script>
	</body>
	
</html>

.login{
	width:100vw;
	height:100vh;
	background:rgba(0,0,0,0.4);
	position:absolute;
	top:0;
	left:0;
}
.login .content{
	position: absolute;
	height:200px;
	width:400px;
	margin-top:-100px;
	margin-left:-200px;
	top:50%;
	left:50%;
	background-color:royalblue;
}
.login input[type='text']{
	height:30px;
	width:270px;
	text-indent:20px;
	border:none;
}

.login input[type='button']{
	height:30px;
	width:40px;
	-webkit-appearance: button;
	background:cadetblue;
	border:none;
}


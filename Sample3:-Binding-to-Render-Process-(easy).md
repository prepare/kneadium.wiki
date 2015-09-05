     <html>
	<head>
	</head>
	
	<body onload="test()">
	Hello!
	<div id="msg1"></div>
	</body>
	
	
	<script>
	function test(){
		//console.log("123");     
		var data ={a:20,b:30}; 
		//window.cefQuery({ 'request' :JSON.stringify(data) });
		document.getElementById("msg1").innerText =  window.test001(); 
	}
	</script>
	</html>
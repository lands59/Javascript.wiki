Welcome to the Javascript wiki!

//오브젝트 출력
	function showObj(obj){
		var str = ""
		for(key in obj) {
			str +=key+" = "+obj[key]+"\n";
		}
		
		alert(str);
		return;
	}


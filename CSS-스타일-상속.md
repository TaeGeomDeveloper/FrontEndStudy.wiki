스타일 상속
a.animal{
	color: red;
}

<div	class = "animal">동물
	<div class ="tiger">
	<div class ="lion">
</div>


강제 상속

.parents{
  width: 200px;
  height: 200px;
  background-color: yellow;
}

.child{
  width: 100px;
  height: inherit;			// 상속
  background-color: red;
}
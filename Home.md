Css


body {
  margin: 0;
}

a {
  text-decoration: none;
}

.top-wrapper {
  padding: 120px 0 40px 0;
  background-image: url(../);
  background-size: cover;
  color: white;
  text-align: center;
}

.container {
  width: 1170px;
  padding: 0 15px;
  margin: 0 auto;
}

.top-wrapper h1 {
  opacity: 0.7;
  font-size: 35px;
  letter-spacing: 4px;
}

.top-wrapper p {
  opacity: 0.7;
  font-size: 14px;
}



header {
  height: 65px;
  width: 100%;
  background-color: #0086AB;

  position:fixed;
  top:0;

  z-index:10;

}


.header-left {
  float: left;
}

/*ページタイトル*/
.header-left logo {
width: 124px;
margin-top: 25px;
color: #DA6272;
font-size: 80px;
text-decoration: none;
}

.header-right {
  float: right;
  background-color: #42AAC7 0.3;
  transition: all 0.5s;
}

.header-right:hover {
  background-color: #DA6272 0.5;
}

/*右上のメニューについてあとで治す*/
.header-right a {
  line-height: 65px;
  padding: 0 25px;
  color: white;
  display: inline-block;
}



.category-wrapper {
  height: 500px;
  padding-bottom: 80px;
  background-color: #f7f7f7;
  text-align: center;
}

.heading {
  padding-top: 40px;
  padding-bottom: 30px;
  color: #5f5d60;
}

.heading h2 {
  font-weight: normal;
}

/*カテゴリについて*/
.category {
  float: left;
  width: 25%;
}

.button {
	display: inline-block;
	width: 200px;
	height: 54px;
	text-align: center;
	text-decoration: none;
	line-height: 54px;
	outline: none;
  background-color: #42AAC7;
	border: 2px solid #42AAC7;
	color: #fff;
	line-height: 50px;
}

.button:hover {
	background-color: #fff;
	border-color: #DA6272;
	color: #DA6272;
}

.button::before,
.button::after {
	position: absolute;
	z-index: -1;
	display: block;
	content: '';
}

.button,
.button::before,
.button::after {
	-webkit-box-sizing: border-box;
	-moz-box-sizing: border-box;
	box-sizing: border-box;
	-webkit-transition: all .3s;
	transition: all .3s;
}

.txt-contents {
  width: 80%;
  display: inline-block;
  margin-top: 20px;
  font-size: 12px;
  color: #b3aeb5;
}

.heading h3 {
  font-weight: normal;
}

footer p {
  color: #b3aeb5;
  font-size: 12px;
}

footer {
  padding-top: 30px;
}

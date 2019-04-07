To modify site style there is only 1 file controlling as per the multiple files that existed before.  
This file can be found on the root of the directory called `style.css`  

Any changes done to this file will affect all HTML and galleries 


All carousel classes begin with `#myCarosuel` or `.carousel`

```
  #myCarousel {
height: auto;
width: auto;
left: 95px;
}


.carousel-indicators {
position: absolute;
top: -45px;
height: 100px;
z-index: 9999999;
width: 60%;

list-style: none;
text-align: center;
}
.carousel-indicators li {
top: -50%;
 display: inline-block;
 width: 30px;
 height: 30px;
 margin: 2px;
 text-indent: 0;
 padding-top: 3px;
 text-align: center;
 color: #fff;
 cursor: pointer;
 background-color: rgba(93,93,93,93);
 border: 1px solid #5d5d5d;
 border-radius: 10px;
}

.carousel-indicators .active {
margin: 0;
width: 30px;
height: 30px;
background-color: #757373;
}

.carousel-control {
 position: absolute;
 top: 0;
 bottom: 0;
 left: 0;
 width: 15%;
 font-size: 20px;
 color: #5d5d5d;
 text-align: center;
 text-shadow: 0 1px 2px rgba(0,0,0,.6);
 background-color: rgba(0,0,0,0);
 filter: alpha(opacity=50);
 opacity: .5;
}
.carousel-inner>.item{
  height: 550px !important;
  width: auto !important;
}
.carousel-control:focus, .carousel-control:hover {
  color: #5d5d5d; }
.carousel-control.left {

 background-image: -webkit-linear-gradient(left,rgba(255,0,0,0) 0,rgba(255,0,0,0) 100%);
 background-image: -o-linear-gradient(left,rgb(255,0,0) 0,rgba(255,0,0,0)(255,0,0,0) 100%);
 background-image: -webkit-gradient(linear,left top,right top,from(rgba(255,0,0,0)),to(rgba(255,0,0,0))); 
 background-image: linear-gradient(to right,rgba(255,0,0,0) 0,rgba(255,0,0,0) 100%);
 filter: progid:DXImageTransform.Microsoft.gradient(startColorstr='#80000000', endColorstr='#00000000', GradientType=1);
 background-repeat: repeat-x; 
}
.carousel-control.right {
 right: auto;
 left: 750px;
 background-image: -webkit-linear-gradient(left,rgba(255,0,0,0) 0,rgba(255,0,0,0) 100%);
 background-image: -o-linear-gradient(left,rgba(255,0,0,0) 0,rgba(255,0,0,0) 100%);
 background-image: -webkit-gradient(linear,left top,right top,from(rgba(255,0,0,0)),to(rgba(255,0,0,0))); 
 background-image: linear-gradient(to right,rgba(255,0,0,0) 0,rgba(255,0,0,0) 100%); 
 filter: progid:DXImageTransform.Microsoft.gradient(startColorstr='#00000000', endColorstr='#80000000', GradientType=1);
 background-repeat: repeat-x;
}
.carousel-control.prev {
 top:500px;
 max-height:100px;
 right:850px;
 left:auto;
 background-image: -webkit-linear-gradient(left,rgba(255,0,0,0) 0,rgba(255,0,0,0) 100%);
 background-image: -o-linear-gradient(left,rgb(255,0,0) 0,rgba(255,0,0,0)(255,0,0,0) 100%);
 background-image: -webkit-gradient(linear,left top,right top,from(rgba(255,0,0,0)),to(rgba(255,0,0,0))); 
}
.carousel-control.next {
 top:500px;
 max-height:100px;
 right: auto;
 left: 500px;
 background-image: -webkit-linear-gradient(left,rgba(255,0,0,0) 0,rgba(255,0,0,0) 100%);
 background-image: -o-linear-gradient(left,rgba(255,0,0,0) 0,rgba(255,0,0,0) 100%);
 background-image: -webkit-gradient(linear,left top,right top,from(rgba(255,0,0,0)),to(rgba(255,0,0,0))); 
} 
```
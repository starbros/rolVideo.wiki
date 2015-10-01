/****************************
About rolVideo jquery plugin
Video control by scrolling - Copyleft by Dongsoo Lee - 
download plugin: http://tmk1.co.kr/js/rolVideo.js

this is sample!!!
*****************************/
<!DOCTYPE html>
<html>
    <head>
        <meta charset=utf-8 />
        <title>Plugin: Video control by scrolling - Copyleft by Dongsoo Lee -</title>
		<script src='http://code.jquery.com/jquery-1.9.1.min.js'></script>
    	<script src='http://tmk1.co.kr/js/rolVideo.min.js'></script>
		<style>
            #video1{position:absolute;top:600px;left:100px;}
			#video2{position:absolute;top:1400px;left:200px;} 
		</style>
    </head>
    <body style="height:4000px;">
        <video id="video1">
            <source src="http://clips.vorwaerts-gmbh.de/VfE_html5.mp4"/>
        </video>
		<video id="video2">
            <source src="http://download.openbricks.org/sample/H264/h264_Linkin_Park-Leave_Out_All_The_Rest.mp4"/>
        </video>
		<script>
			$('#video1').rolVideo(1);    
			$('#video2').rolVideo(2,"http://tmk1.co.kr/img/playbt2.png");    
        </script>
    </body>
</html>

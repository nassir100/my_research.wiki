Welcome to the my_research wiki!
<?php

include_once 'header.bus.php';
?>
<div id="container_two2">
	<section id="section_one">

  
  <img class="mySlides" src="bus2.jpg">
  <img class="mySlides" src="bus3.jpg">
  

<marquee behaviour="scroll">

  <h1>sokoto state transport authority wishes you a safe journey</h1>
	</marquee>
		
</section>


			<aside id="side_news">
				
				<p>
				Welcome To The Sokoto State Transport Authority </p>
				
				<p>
					SOKOTO STATE TRANSPORT AUTHORITY <br><br>
				
					<p>
Sokoto state  transport authority is one of the parastatals under the ministry of works and transport established by the state edict of 14/10/1988, saddled with the responsibility of providing cheap and efficient means of transportation to the general public for the overall economic and social development of the state. The  company was registered with cooperate affairs commission (CAC) in 2002 in line with the state government policy trust of empowerment of its citizen, sokoto state transport company management continue to  provide affordable, effective, and subsidized (40%) transport service to the general public travelling to various destinations from and to the state.
</p>
					
								</aside>


		</div>
		
<footer id="the_footer">Copyright 2018</footer>
	
</div>
  <script type="text/javascript">
  	var myIndex = 0;
carousel();

function carousel() {
    var i;
    var x = document.getElementsByClassName("mySlides");
    for (i = 0; i < x.length; i++) {
       x[i].style.display = "none";  
    }
    myIndex++;
    if (myIndex > x.length) {myIndex = 1}    
    x[myIndex-1].style.display = "block";  
    setTimeout(carousel, 10000); // Change image every 2 seconds
}
  </script>
</body>
</html>

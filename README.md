# Sample
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Professional Resume Portal</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">

<style>
/* Reset */
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  scroll-behavior:smooth;
  font-family:'Poppins',sans-serif;
  color:white; /* default text color white */
}

/* Body */
body{
  background: linear-gradient(135deg, #1c1c1c, #2c3e50);
  line-height:1.6;
}

/* NAVBAR */
nav{
  display:flex;
  justify-content:center;
  gap:40px;
  padding:18px 10px;
  background: rgba(0,31,63,0.9);
  position:sticky;
  top:0;
  z-index:100;
  box-shadow: 0 4px 8px rgba(0,0,0,0.4);
}
nav a{
  color:white;
  text-decoration:none;
  font-size:17px;
  font-weight:600;
  transition:0.3s;
}
nav a:hover{
  color:white;
  transform:scale(1.05);
}

/* HOME */
.home{
  height:90vh;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  text-align:center;
  padding:40px;
}
.home h1{
  font-size:60px;
  margin-bottom:20px;
  color:white;
  text-shadow: 2px 2px 6px rgba(0,0,0,0.7);
}
.home p{
  max-width:700px;
  font-size:18px;
  margin-top:12px;
  color:white;
}
.home button{
  margin-top:25px;
  padding:14px 25px;
  font-size:18px;
  font-weight:600;
  color:white;
  background: rgba(255,255,255,0.1);
  border:none;
  border-radius:12px;
  cursor:pointer;
  transition:0.3s;
}
.home button:hover{
  background: rgba(255,255,255,0.2);
  transform:scale(1.05);
}

/* SECTIONS */
.section{
  padding:80px 20px;
  display:flex;
  justify-content:center;
}
.container{
  width:60%;
  background: rgba(255,255,255,0.05);
  backdrop-filter: blur(15px);
  padding:40px;
  border-radius:20px;
  box-shadow: 0 8px 20px rgba(0,0,0,0.4);
}
.container h2{
  font-size:28px;
  margin-bottom:20px;
  color:white;
  border-bottom:2px solid white;
  padding-bottom:5px;
}

/* FORM ELEMENTS */
label{
  display:block;
  margin-top:15px;
  font-weight:500;
  color:white;
}
input, textarea, select {
  width:100%;
  padding:14px;
  margin-top:6px;
  border:none;
  border-radius:10px;
  background: #001f3f;  /* dark background */
  color:white;          /* text white */
  font-size:16px;
  transition:0.3s;
}
input::placeholder, textarea::placeholder {
  color: #ccc;
}
input:focus, textarea:focus, select:focus{
  outline:none;
  background: #003366;
  box-shadow: 0 0 8px #ffffff;
}

/* BUTTON */
button{
  margin-top:20px;
  width:100%;
  padding:16px;
  border:none;
  border-radius:12px;
  background: #001f3f;
  color:white;
  font-size:16px;
  cursor:pointer;
  transition:0.3s;
}
button:hover{
  background: #003366;
  transform:scale(1.03);
}

/* RESUME PAGE */
.resumePage{
  display:none;
  height:100vh;
  justify-content:center;
  align-items:center;
  flex-direction:column;
  padding:20px;
}
.resumeBox{
  background: rgba(255,255,255,0.05);
  padding:40px;
  border-radius:20px;
  width:60%;
  box-shadow: 0 10px 30px rgba(0,0,0,0.5);
}
.resumeBox h1{
  text-align:center;
  margin-bottom:25px;
  color:white;
  font-size:36px;
}
.resumeBox h2{
  margin-top:20px;
  border-bottom:2px solid white;
  padding-bottom:5px;
  color:white;
}
.resumeBox p{
  margin:8px 0;
  font-size:16px;
  color:white;
}
.resumeSection{
  margin-top:20px;
  padding:20px;
  background: rgba(0,0,0,0.25);
  border-radius:12px;
}

/* SUCCESS PAGE */
.successPage{
  display:none;
  height:100vh;
  justify-content:center;
  align-items:center;
  flex-direction:column;
  padding:20px;
}
.successBox{
  background: rgba(255,255,255,0.05);
  padding:50px;
  border-radius:20px;
  width:60%;
  text-align:center;
  box-shadow: 0 10px 30px rgba(0,0,0,0.5);
}
.successBox h1{
  font-size:32px;
  color:white;
  margin-bottom:20px;
}
.successBox p{
  color:white;
}

/* FOOTER */
footer{
  text-align:center;
  padding:20px;
  color:white;
  margin-top:40px;
  background:#001f3f;
  box-shadow: 0 -4px 8px rgba(0,0,0,0.4);
}

/* RESPONSIVE */
@media (max-width:768px){
  .container, .resumeBox, .successBox{
    width:90%;
  }
  .home h1{
    font-size:40px;
  }
}
</style>

<script>
function showResume(){
  document.getElementById("mainPage").style.display="none";
  document.getElementById("resumePage").style.display="flex";

  document.getElementById("rname").innerText=document.getElementById("name").value;
  document.getElementById("remail").innerText=document.getElementById("email").value;
  document.getElementById("rphone").innerText=document.getElementById("phone").value;
  document.getElementById("raddress").innerText=document.getElementById("address").value;

  document.getElementById("rqualification").innerText=document.getElementById("qualification").value;
  document.getElementById("rbranch").innerText=document.getElementById("branch").value;
  document.getElementById("rcollege").innerText=document.getElementById("college").value;
  document.getElementById("ryear").innerText=document.getElementById("year").value;
  document.getElementById("rpercentage").innerText=document.getElementById("percentage").value;

  document.getElementById("rskills").innerText=document.getElementById("skillsInput").value;
  document.getElementById("rexperience").innerText=document.getElementById("experienceInput").value;
}

function submitForm(){
  document.getElementById("resumePage").style.display="none";
  document.getElementById("successPage").style.display="flex";
}
</script>
</head>
<body>
<div id="mainPage">

<nav>
<a href="#home">Home</a>
<a href="#info">Personal Info</a>
<a href="#education">Education</a>
<a href="#skills">Skills</a>
<a href="#experience">Experience</a>
<a href="#contact">Submit</a>
</nav>

<!-- HOME -->
<section id="home" class="home">
<h1>Professional Resume Portal</h1>
<p>Welcome to the professional online resume portal. 
This platform allows candidates to create and submit their professional profile including education, skills, and work experience. 
Companies can easily review applicant information and identify talented individuals. 
Build your digital profile and showcase your abilities in a modern and organized format.
</p>
<button onclick="document.getElementById('info').scrollIntoView({behavior:'smooth'})">Create Your Resume</button>
</section>

<!-- PERSONAL INFO -->
<section id="info" class="section">
<div class="container">
<h2>Personal Information</h2>
<label>Full Name</label>
<input type="text" id="name" placeholder="Enter your full name">
<label>Email</label>
<input type="email" id="email" placeholder="Enter your email">
<label>Phone Number</label>
<input type="text" id="phone" placeholder="Enter your phone number">
<label>Address</label>
<textarea rows="3" id="address" placeholder="Enter your address"></textarea>
</div>
</section>

<!-- EDUCATION -->
<section id="education" class="section">
<div class="container">
<h2>Education Details</h2>
<label>Highest Qualification</label>
<select id="qualification">
<option>10th</option>
<option>12th</option>
<option>Diploma</option>
<option>Bachelor Degree</option>
<option>Master Degree</option>
</select>
<label>Branch / Stream</label>
<input type="text" id="branch" placeholder="Enter your branch or stream">
<label>College Name / School Name</label>
<input type="text" id="college" placeholder="Enter your college name or school name">
<label>Year of Passing</label>
<input type="text" id="year" placeholder="Enter your passing year">
<label>Percentage</label>
<input type="text" id="percentage" placeholder="Enter your percentage">
</div>
</section>

<!-- SKILLS -->
<section id="skills" class="section">
<div class="container">
<h2>Technical Skills</h2>
<textarea rows="5" id="skillsInput" placeholder="Enter your skills"></textarea>
</div>
</section>

<!-- EXPERIENCE -->
<section id="experience" class="section">
<div class="container">
<h2>Work Experience / Projects</h2>
<textarea rows="5" id="experienceInput" placeholder="Enter your experience or projects"></textarea>
</div>
</section>

<!-- SUBMIT -->
<section id="contact" class="section">
<div class="container">
<h2>Resume Action</h2>
<button onclick="showResume()">Show Resume</button>
</div>
</section>

<footer>
© 2026 Professional Resume Portal
</footer>
</div>

<!-- RESUME PAGE -->
<div id="resumePage" class="resumePage">
<div class="resumeBox">
<h1>My Professional Resume</h1>

<div class="resumeSection">
<h2>Personal Details</h2>
<p><b>Name:</b> <span id="rname"></span></p>
<p><b>Email:</b> <span id="remail"></span></p>
<p><b>Phone:</b> <span id="rphone"></span></p>
<p><b>Address:</b> <span id="raddress"></span></p>
</div>

<div class="resumeSection">
<h2>Education</h2>
<p><b>Qualification:</b> <span id="rqualification"></span></p>
<p><b>Branch:</b> <span id="rbranch"></span></p>
<p><b>College:</b> <span id="rcollege"></span></p>
<p><b>Year:</b> <span id="ryear"></span></p>
<p><b>Percentage:</b> <span id="rpercentage"></span></p>
</div>

<div class="resumeSection">
<h2>Technical Skills</h2>
<p id="rskills"></p>
</div>

<div class="resumeSection">
<h2>Experience / Projects</h2>
<p id="rexperience"></p>
</div>

<button onclick="submitForm()">Submit Resume</button>
</div>
</div>

<!-- SUCCESS PAGE -->
<div id="successPage" class="successPage">
<div class="successBox">
<h1>Form Submitted Successfully!</h1>
<p>Thank you for submitting your resume profile. Our recruitment team will review your details and contact you soon.</p>
</div>
</div>

</body>
</html>

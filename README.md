
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>DIAMOND CONNECT</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;
 min-height:100vh;
 display:flex;
 align-items:center;
 justify-content:center;
 padding:20px;
 font-family:Arial,sans-serif;
 color:white;
 background:
 linear-gradient(135deg,#031747,#087bea);
 background-image:
 linear-gradient(45deg,transparent 48%,#ffffff15 49%,#ffffff15 51%,transparent 52%),
 linear-gradient(-45deg,transparent 48%,#ffffff15 49%,#ffffff15 51%,transparent 52%),
 linear-gradient(135deg,#031747,#087bea);
 background-size:55px 55px,55px 55px,cover;
}
.card{
 width:100%;
 max-width:390px;
 padding:30px 24px;
 text-align:center;
 border-radius:25px;
 background:#ffffff18;
 border:1px solid #ffffff70;
 box-shadow:0 15px 45px #001b4d80;
 backdrop-filter:blur(15px);
}
.logo{font-size:60px}
h1{font-size:25px;letter-spacing:2px}
p{color:#e5efff}
input{
 width:100%;
 padding:15px;
 border:1px solid #ffffff80;
 border-radius:12px;
 margin:9px 0;
 font-size:15px;
}
button{
 width:100%;
 padding:15px;
 margin-top:12px;
 border:0;
 border-radius:12px;
 background:white;
 color:#0755bb;
 font-size:16px;
 font-weight:bold;
 cursor:pointer;
}
.hidden{display:none}
#msg{font-size:13px}
</style>
</head>

<body>
<div class="card">

<div class="logo">💎</div>
<h1>DIAMOND CONNECT</h1>
<p>Welcome to our platform</p>

<div id="login">
<input id="email" type="email"
placeholder="Enter Gmail">

<input id="phone" type="tel"
placeholder="Mobile Number">

<input id="password" type="password"
placeholder="Create Password">

<button onclick="register()">CREATE ACCOUNT</button>

<button onclick="login()">LOGIN</button>
</div>

<div id="dashboard" class="hidden">
<h2>WELCOME 💎</h2>
<p>Login Successful!</p>
<button onclick="chat()">CONNECT TO WHATSAPP</button>
<button onclick="logout()">LOGOUT</button>
</div>

<p id="msg"></p>
</div>

<script type="module">
import {initializeApp}
from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";

import {
 getAuth,
 createUserWithEmailAndPassword,
 signInWithEmailAndPassword,
 signOut,
 onAuthStateChanged
}
from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";

// Firebase Web App Configuration
const firebaseConfig={
 apiKey:"YOUR_API_KEY",
 authDomain:"YOUR_PROJECT.firebaseapp.com",
 projectId:"YOUR_PROJECT_ID",
 appId:"YOUR_APP_ID"
};

const app=initializeApp(firebaseConfig);
const auth=getAuth(app);

const msg=document.getElementById("msg");

function getDetails(){
 const email=document.getElementById("email").value.trim();
 const phone=document.getElementById("phone").value.trim();
 const password=document.getElementById("password").value;

 if(!email || !email.includes("@")){
  throw Error("Enter valid Gmail address");
 }
 if(!/^[0-9+\-\s]{8,16}$/.test(phone)){
  throw Error("Enter valid mobile number");
 }
 if(password.length<8){
  throw Error("Password must be at least 8 characters");
 }
 return {email,phone,password};
}

window.register=async function(){
 try{
  const {email,password}=getDetails();
  await createUserWithEmailAndPassword(auth,email,password);
  msg.innerText="Account created successfully!";
 }catch(e){
  msg.innerText=e.message;
 }
};

window.login=async function(){
 try{
  const {email,password}=getDetails();
  await signInWithEmailAndPassword(auth,email,password);
  msg.innerText="Login successful!";
 }catch(e){
  msg.innerText=e.message;
 }
};

onAuthStateChanged(auth,user=>{
 document.getElementById("login").classList.toggle("hidden",!!user);
 document.getElementById("dashboard").classList.toggle("hidden",!user);
});

window.logout=async function(){
 await signOut(auth);
 msg.innerText="Logged out";
};

window.chat=function(){
 window.open("https://wa.me/19737504491","_blank");
};
</script>
</body>
</html>

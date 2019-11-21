<Html>
<Head>
<title> How to use git hub </title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
body {
  font-family: 'Lato', sans-serif;
}

.overlay {
  height: 100%;
  width: 0;
  position: fixed;
  z-index: 1;
  top: 0;
  left: 0;
  background-color: rgb(0,0,0);
  background-color: rgba(0,0,0, 0.9);
  overflow-x: hidden;
  transition: 0.5s;
}

.overlay-content {
  position: relative;
  top: 25%;
  width: 100%;
  text-align: center;
  margin-top: 30px;
}

.overlay a {
  padding: 8px;
  text-decoration: none;
  font-size: 36px;
  color: #818181;
  display: block;
  transition: 0.3s;
}

.overlay a:hover, .overlay a:focus {
  color: #f1f1f1;
}

.overlay .closebtn {
  position: absolute;
  top: 20px;
  right: 45px;
  font-size: 60px;
}

@media screen and (max-height: 450px) {
  .overlay a {font-size: 20px}
  .overlay .closebtn {
  font-size: 40px;
  top: 15px;
  right: 35px;
  }
}
</style>
</Head>
<Body>
<div id="gitinstruct" class="overlay">
  <a href="javascript:void(0)" class="closebtn" onclick="closeNav()">&times;</a>
  <div class="overlay-content">
    <a href="https://github.com/alex-anhvuong/ford-proj-1/wiki/How-to-merge-branches">How to merge branch</a>
    <a href="https://github.com/alex-anhvuong/ford-proj-1/wiki/How-to-Revert-the-Commit">How to revert commit</a>
    <a href="https://github.com/alex-anhvuong/ford-proj-1/wiki/Instructions-for-Task-1">Basic git commands</a>
    <a href="https://github.com/alex-anhvuong/ford-proj-1/wiki/The-guide-to-using-git-and-GitHub">Git and GitHub</a>
  </div>
</div>
<span style="font-size:30px;cursor:pointer" onclick="openNav()">&#9776; Git instructions</span>
<script>
function openNav() {
  document.getElementById("gitinstruct").style.width = "100%";
}

function closeNav() {
  document.getElementById("gitinstruct").style.width = "0%";
}
</script>
</Body>
</Html>
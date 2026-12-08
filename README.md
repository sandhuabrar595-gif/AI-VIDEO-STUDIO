# AI-VIDEO-STUDIO

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI Video Studio</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{
 background:#090b12;color:#fff;
 font-family:Arial,sans-serif;
 min-height:100vh;
}
header{
 padding:20px 16px;
 border-bottom:1px solid #252a3a;
 display:flex;align-items:center;justify-content:space-between;
}
.logo{font-size:20px;font-weight:800;color:#9b8cff}
.logo span{color:#fff}
.menu{color:#aaa;font-size:13px}
main{padding:22px 16px;max-width:900px;margin:auto}
.hero{
 padding:25px 20px;border-radius:18px;
 background:linear-gradient(135deg,#27204e,#111a35);
 border:1px solid #51438c;margin-bottom:25px;
}
.hero h1{font-size:27px;margin-bottom:10px}
.hero p{color:#c5c3d8;line-height:1.5;font-size:14px}
.tag{
 display:inline-block;background:#392f69;color:#c9baff;
 padding:6px 10px;border-radius:20px;
 font-size:11px;margin-bottom:15px
}
.section-title{font-size:19px;margin:24px 0 14px}
.grid{
 display:grid;grid-template-columns:repeat(2,1fr);gap:12px
}
.card{
 background:#141824;border:1px solid #292f40;
 padding:18px 14px;border-radius:15px;
 cursor:pointer;transition:.2s
}
.card:active{transform:scale(.97)}
.card .emoji{font-size:27px;margin-bottom:12px}
.card h3{font-size:15px;margin-bottom:7px}
.card p{font-size:12px;color:#9da5b8;line-height:1.4}
.panel{
 background:#141824;border:1px solid #292f40;
 border-radius:15px;padding:18px;margin-top:15px
}
label{display:block;color:#cbd0df;font-size:13px;margin:14px 0 7px}
input,select,textarea{
 width:100%;padding:13px;border-radius:9px;
 border:1px solid #343b50;background:#0b0f19;
 color:#fff;font-size:14px;outline:none
}
textarea{min-height:90px;resize:vertical}
button{
 border:0;border-radius:10px;padding:13px 16px;
 background:linear-gradient(90deg,#7258ee,#a15bf2);
 color:white;font-weight:bold;font-size:14px;
 cursor:pointer
}
.primary{width:100%;margin-top:17px}
.note{font-size:12px;color:#929bb0;margin-top:12px;line-height:1.5}
#message{margin-top:15px;color:#b9aaff;font-size:13px;line-height:1.5}
footer{text-align:center;color:#717b90;font-size:12px;padding:30px}
@media(min-width:650px){.grid{grid-template-columns:repeat(3,1fr)}}
</style>
</head>
<body>
<header>
 <div class="logo">AI <span>VIDEO STUDIO</span></div>
 <div class="menu">PERSONAL STUDIO</div>
</header>
<main>
 <section class="hero">
  <div class="tag">YOUR CREATIVE AI WORKSPACE</div>
  <h1>Create Videos Without Limits</h1>
  <p>Plan stories, design scenes, create voiceovers and build cinematic videos in one workspace.</p>
 </section>

 <h2 class="section-title">Create New Project</h2>
 <div class="grid">
  <div class="card" onclick="choose('Auto Story Generator')">
   <div class="emoji">✍️</div>
   <h3>Auto Story</h3>
   <p>Turn an idea into a complete story and script.</p>
  </div>
  <div class="card" onclick="choose('Pro Video Editor')">
   <div class="emoji">🎬</div>
   <h3>Pro Mode</h3>
   <p>Control scenes, characters and camera prompts.</p>
  </div>
  <div class="card" onclick="choose('AI Voice Over')">
   <div class="emoji">🎙️</div>
   <h3>Voice Over</h3>
   <p>Prepare narration and character dialogues.</p>
  </div>
  <div class="card" onclick="choose('Image Generator')">
   <div class="emoji">🖼️</div>
   <h3>Image Studio</h3>
   <p>Plan visuals for every scene.</p>
  </div>
  <div class="card" onclick="choose('Video Generator')">
   <div class="emoji">🎥</div>
   <h3>Video Generator</h3>
   <p>Prepare video clips from scene prompts.</p>
  </div>
  <div class="card" onclick="choose('My Projects')">
   <div class="emoji">📁</div>
   <h3>My Projects</h3>
   <p>Organize your video projects.</p>
  </div>
 </div>

 <h2 class="section-title">Start Your Video</h2>
 <section class="panel">
  <label>Project Name</label>
  <input id="project" placeholder="My New Movie">
  <label>Video Category</label>
  <select id="category">
   <option>Action</option><option>History</option>
   <option>Documentary</option><option>Horror & Mystery</option>
   <option>News</option><option>Cartoon & Animation</option>
   <option>Wildlife & Nature</option><option>Science & Technology</option>
   <option>Travel & Lifestyle</option><option>Custom Prompt</option>
  </select>
  <label>Video Idea / Prompt</label>
  <textarea id="idea" placeholder="Describe the video you want to create..."></textarea>
  <label>Video Duration</label>
  <select id="duration">
   <option value="1">1 minute</option>
   <option value="5">5 minutes</option>
   <option value="10">10 minutes</option>
   <option value="15">15 minutes</option>
   <option value="20">20 minutes</option>
   <option value="30">30 minutes</option>
  </select>
  <label>Video Format</label>
  <select id="format">
   <option>16:9 YouTube</option>
   <option>9:16 Shorts / Reels</option>
   <option>1:1 Square</option>
  </select>
  <button class="primary" onclick="createProject()">Create Project</button>
  <div id="message"></div>
  <p class="note">First version: project setup and dashboard only. AI generation will be connected in later development steps.</p>
 </section>
</main>
<footer>AI VIDEO STUDIO • YOUR PERSONAL CREATIVE WORKSPACE</footer>
<script>
function choose(name){
 document.getElementById('message').textContent=
 name+" selected. Advanced tools will be connected in the next development stages.";
}
function createProject(){
 const name=document.getElementById('project').value.trim();
 const idea=document.getElementById('idea').value.trim();
 if(!name||!idea){
  document.getElementById('message').textContent=
  "Please enter a project name and video idea.";
  return;
 }
 const project={
  name:name,
  idea:idea,
  category:document.getElementById('category').value,
  duration:document.getElementById('duration').value,
  format:document.getElementById('format').value
 };
 document.getElementById('message').textContent=
 "Project details prepared: "+project.name+
 ". AI generation will be added in the next stage.";
}
</script>
</body>
</html>

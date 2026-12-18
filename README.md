<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Frame & Form — Photography Studio</title>
<style>
:root{--ink:#29231f;--muted:#82776f;--cream:#f7f2eb;--sand:#eee3d6;--orange:#c94f20;--line:#e7ddd2;--white:#fffdfa}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--cream);color:var(--ink);font-family:Arial,Helvetica,sans-serif}button,input,textarea{font:inherit}button{cursor:pointer}
header{height:66px;padding:0 6%;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--line);background:#fbf8f3;position:sticky;top:0;z-index:5}
.logo{font-family:Georgia,serif;font-size:21px;letter-spacing:.04em}.logo span{color:var(--orange)}
nav{display:flex;gap:28px}nav a{color:var(--ink);text-decoration:none;font-size:13px}nav a:hover{color:var(--orange)}
.btn{border:0;border-radius:30px;padding:13px 21px;background:var(--orange);color:white;font-weight:700;font-size:12px;letter-spacing:.02em}.btn:hover{background:#a93f17}.btn.outline{background:transparent;color:var(--orange);border:1px solid #d8a38c}
main{max-width:1180px;margin:auto;padding:0 34px}.eyebrow{font-size:10px;letter-spacing:.22em;color:var(--orange);font-weight:700;text-transform:uppercase}
.hero{padding:78px 0 48px;display:grid;grid-template-columns:1.08fr .92fr;gap:44px;align-items:center}.hero h1{font:clamp(44px,6vw,76px)/.99 Georgia,serif;letter-spacing:-.045em;margin:15px 0 20px;max-width:590px}.hero p{color:var(--muted);line-height:1.7;max-width:420px;font-size:14px}.hero-actions{display:flex;gap:12px;margin-top:26px;flex-wrap:wrap}
.hero-photo{height:390px;border-radius:5px;overflow:hidden;background:#dfc9b4}.hero-photo img{width:100%;height:100%;object-fit:cover}
.gallery{display:grid;grid-template-columns:1fr 1fr 1fr;gap:15px;margin:15px 0 85px}.gallery img{width:100%;height:210px;object-fit:cover;border-radius:4px}
.section{padding:55px 0 70px;border-top:1px solid var(--line)}.section-heading{text-align:center;margin-bottom:32px}.section-heading h2{font:42px Georgia,serif;margin:10px 0}.section-heading p{color:var(--muted);font-size:13px}
.packages{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}.package{background:var(--white);padding:26px;border:1px solid var(--line);border-radius:5px;min-height:205px;display:flex;flex-direction:column}.package.selected{border:2px solid var(--orange);padding:25px;box-shadow:0 8px 24px #6d3a2018;transform:translateY(-3px)}.package h3{font:24px Georgia,serif;margin:0 0 8px}.price{font:32px Georgia,serif;color:var(--orange)}.package p{color:var(--muted);font-size:12px;line-height:1.6}.package button{margin-top:auto;align-self:flex-start;transition:background .2s,border-color .2s,transform .2s}.package button:active{transform:scale(.97)}.package.selected button{background:var(--orange);color:white;border-color:var(--orange)}.package.selected button::after{content:' ✓';}
.booking{background:var(--sand);padding:42px;border-radius:5px}.booking-top{display:flex;justify-content:space-between;align-items:center;gap:20px}.booking h2{font:38px Georgia,serif;margin:0 0 8px}.booking-top p{font-size:12px;color:var(--muted)}
.calendar-wrap{max-width:760px;margin:30px auto 0;background:var(--white);padding:22px;border-radius:5px}.cal-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:20px}.cal-head strong{font:22px Georgia,serif}.arrow{border:1px solid var(--line);background:white;border-radius:50%;width:34px;height:34px}.calendar{display:grid;grid-template-columns:repeat(7,1fr);gap:8px}.dayname{text-align:center;font-size:10px;color:var(--muted);padding:8px 0}.date{border:1px solid var(--line);background:#fffdfa;border-radius:4px;min-height:54px;color:var(--ink);font-size:12px}.date:disabled{opacity:.35;cursor:not-allowed}.date.active{background:var(--orange);color:white;border-color:var(--orange)}.date:not(:disabled):hover{border-color:var(--orange)}
.times{display:flex;gap:9px;flex-wrap:wrap;margin:24px 0}.time{border:1px solid var(--line);background:white;padding:11px 19px;border-radius:24px;font-size:12px}.time.active{background:var(--orange);border-color:var(--orange);color:white}
.fields{display:grid;grid-template-columns:1fr 1fr;gap:12px}.fields input,.review-form input,.review-form textarea{border:1px solid var(--line);background:#fffdfa;padding:14px;border-radius:4px;min-width:0}.fields input:focus,.review-form input:focus,.review-form textarea:focus{outline:1px solid var(--orange)}.booking-submit{width:100%;margin-top:14px}.status{font-size:12px;color:var(--muted);margin-top:12px;min-height:16px}
.reviews{display:grid;grid-template-columns:1fr 1fr;gap:15px}.review{background:var(--white);border:1px solid var(--line);padding:23px;border-radius:4px}.stars{color:var(--orange);letter-spacing:3px}.review p{font:17px/1.5 Georgia,serif}.review small{color:var(--muted)}
.review-form{background:var(--sand);padding:24px;border-radius:4px;margin-top:20px}.review-form input,.review-form textarea{width:100%;margin:6px 0 10px}.review-form textarea{min-height:85px;resize:vertical}.rating{display:flex;gap:5px;margin:8px 0 14px}.rating button{background:none;border:0;font-size:25px;color:#c8b8a8;padding:0}.rating button.on{color:var(--orange)}
footer{padding:30px 6%;border-top:1px solid var(--line);display:flex;justify-content:space-between;color:var(--muted);font-size:11px}
.modal{position:fixed;inset:0;background:#201a16a8;display:none;align-items:center;justify-content:center;padding:20px;z-index:10}.modal.show{display:flex}.modal-card{background:var(--white);padding:35px;max-width:390px;width:100%;text-align:center;border-radius:6px}.modal-card h2{font:32px Georgia,serif;margin:10px}.modal-card p{font-size:13px;color:var(--muted);line-height:1.6}
@media(max-width:760px){header{padding:0 18px}nav{gap:12px}nav a{font-size:11px}nav a:nth-child(2){display:none}header .btn{padding:10px 13px}.hero{grid-template-columns:1fr;padding-top:48px;gap:25px}.hero-photo{height:270px}.gallery{gap:8px;margin-bottom:55px}.gallery img{height:125px}.packages{grid-template-columns:1fr}.package{min-height:170px}.booking{padding:22px 14px}.booking-top{align-items:flex-start;flex-direction:column}.booking h2{font-size:32px}.calendar-wrap{padding:12px 8px}.calendar{gap:4px}.date{min-height:42px}.fields{grid-template-columns:1fr}.reviews{grid-template-columns:1fr}footer{gap:12px;flex-direction:column}}
</style>
</head>
<body>
<header>
  <div class="logo">FRAME <span>&</span> FORM</div>
  <nav><a href="#work">Our work</a><a href="#packages">Packages</a><a href="#booking">Book a session</a><a href="#reviews">Reviews</a></nav>
  <a href="#booking"><button class="btn">BOOK NOW</button></a>
</header>
<main>
<section class="hero" id="work">
 <div><div class="eyebrow">PHOTOGRAPHY STUDIO · OSLO</div>
  <h1>Photos that make people walk in.</h1>
  <p>Beautiful, thoughtful photography for spaces, products and people. Tell your story with images that feel as good as they look.</p>
  <div class="hero-actions"><a href="#booking"><button class="btn">Book a session</button></a><a href="#packages"><button class="btn outline">View packages</button></a></div>
 </div>
 <div class="hero-photo"><img src="https://images.unsplash.com/photo-1492691527719-9d1e07e534b4?auto=format&fit=crop&w=1100&q=85" alt="Photographer working with a camera"></div>
</section>
<div class="gallery">
 <img src="https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?auto=format&fit=crop&w=700&q=85" alt="Warm interior photography">
 <img src="https://images.unsplash.com/photo-1511818966892-d7d671e672a2?auto=format&fit=crop&w=700&q=85" alt="Architecture photography">
 <img src="https://images.unsplash.com/photo-1490645935967-10de6ba17061?auto=format&fit=crop&w=700&q=85" alt="Food photography">
</div>
<section class="section" id="packages">
 <div class="section-heading"><div class="eyebrow">SIMPLE & TRANSPARENT</div><h2>Choose your package</h2><p>Find the session that fits what you have in mind.</p></div>
 <div class="packages">
  <article class="package"><h3>Starter</h3><div class="price">$15</div><p>A simple session for a small collection of images. Great for getting started.</p><button class="btn outline" onclick="choosePackage('Starter')">Choose Starter</button></article>
  <article class="package selected"><h3>Standard</h3><div class="price">$25</div><p>More time and a wider selection of edited images for your project.</p><button class="btn" onclick="choosePackage('Standard')">Choose Standard</button></article>
  <article class="package"><h3>Premium</h3><div class="price">$30</div><p>A fuller creative session with extra time for all the details.</p><button class="btn outline" onclick="choosePackage('Premium')">Choose Premium</button></article>
 </div>
</section>
<section class="section" id="booking">
 <div class="booking">
  <div class="booking-top"><div><div class="eyebrow">LET'S MAKE SOMETHING</div><h2>Pick a day & time</h2><p id="packageLabel">Package selected — Standard · $25</p></div><span class="eyebrow">BOOK YOUR SESSION</span></div>
  <div class="calendar-wrap">
   <div class="cal-head"><button class="arrow" id="prev" aria-label="Previous month">‹</button><strong id="monthTitle"></strong><button class="arrow" id="next" aria-label="Next month">›</button></div>
   <div class="calendar" id="calendar"></div>
   <div class="eyebrow" style="margin-top:24px">AVAILABLE TIMES</div>
   <div class="times" id="times"></div>
   <div class="fields"><input id="customerName" placeholder="Your name" autocomplete="name"><input id="customerEmail" type="email" placeholder="Email address" autocomplete="email"></div>
   <button class="btn booking-submit" id="book">Confirm booking</button>
   <div class="status" id="bookingStatus" aria-live="polite">Choose a date and time to continue.</div>
  </div>
 </div>
</section>
<section class="section" id="reviews">
 <div class="section-heading"><div class="eyebrow">KIND WORDS</div><h2>Reviews</h2><p>Experiences from people we've worked with.</p></div>
 <div class="reviews" id="reviewList">
  <article class="review"><div class="stars">★★★★★</div><p>“Beautiful photos and such a thoughtful experience from start to finish.”</p><small>— Sofia</small></article>
  <article class="review"><div class="stars">★★★★★</div><p>“The images captured exactly the feeling we wanted for our space.”</p><small>— Alex</small></article>
 </div>
 <div class="review-form"><div class="eyebrow">SHARE YOUR EXPERIENCE</div><h3 style="font:25px Georgia,serif;margin:8px 0">Add a review</h3>
  <input id="reviewName" placeholder="Your name">
  <div class="rating" id="rating" aria-label="Choose a star rating"><button type="button" data-rating="1">★</button><button type="button" data-rating="2">★</button><button type="button" data-rating="3">★</button><button type="button" data-rating="4">★</button><button type="button" data-rating="5" class="on">★</button></div>
  <textarea id="reviewText" placeholder="Tell us about your experience"></textarea>
  <button class="btn" id="postReview">Post review</button><div class="status" id="reviewStatus"></div>
 </div>
</section>
</main>
<footer><span>© 2026 FRAME & FORM STUDIO</span><span>Thoughtful photography · Oslo</span></footer>
<div class="modal" id="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle"><div class="modal-card"><div class="eyebrow">ALL SET</div><h2 id="modalTitle">Thank you!</h2><p id="modalText">Your demo booking has been noted.</p><button class="btn" onclick="closeModal()">Done</button></div></div>
<script>
let chosenPackage='Standard',chosenDate=null,chosenTime=null,rating=5;
let shown=new Date(); shown.setDate(1);
const times=['09:00','10:00','11:00','13:00','14:00','15:00'];
function choosePackage(name){
 chosenPackage=name;
 const prices={Starter:15,Standard:25,Premium:30};
 document.getElementById('packageLabel').textContent='Package selected — '+name+' · $'+prices[name];
 document.querySelectorAll('.package').forEach(card=>{
   const title=card.querySelector('h3').textContent.trim();
   card.classList.toggle('selected',title===name);
   const button=card.querySelector('button');
   button.textContent=title===name?'Selected':'Choose '+title;
   button.setAttribute('aria-pressed',title===name?'true':'false');
 });
 document.getElementById('bookingStatus').textContent=name+' package selected. Choose a date and time below.';
}
function renderCalendar(){
 const year=shown.getFullYear(),month=shown.getMonth();
 document.getElementById('monthTitle').textContent=shown.toLocaleDateString('en-US',{month:'long',year:'numeric'});
 const cal=document.getElementById('calendar');cal.innerHTML='';
 ['SUN','MON','TUE','WED','THU','FRI','SAT'].forEach(x=>{let e=document.createElement('div');e.className='dayname';e.textContent=x;cal.append(e)});
 const offset=new Date(year,month,1).getDay(),count=new Date(year,month+1,0).getDate();
 for(let i=0;i<offset;i++){let blank=document.createElement('div');cal.append(blank)}
 for(let d=1;d<=count;d++){let date=new Date(year,month,d),b=document.createElement('button');b.className='date';b.textContent=d;
 let today=new Date();today.setHours(0,0,0,0);b.disabled=date<today||date.getDay()===0;
 if(chosenDate&&date.toDateString()===chosenDate.toDateString())b.classList.add('active');
 b.addEventListener('click',()=>{chosenDate=date;chosenTime=null;renderCalendar();renderTimes()});cal.append(b)}
}
function renderTimes(){const el=document.getElementById('times');el.innerHTML='';times.forEach(t=>{let b=document.createElement('button');b.className='time'+(chosenTime===t?' active':'');b.textContent=t;b.onclick=()=>{chosenTime=t;renderTimes()};el.append(b)})}
document.getElementById('prev').onclick=()=>{shown.setMonth(shown.getMonth()-1);renderCalendar()};
document.getElementById('next').onclick=()=>{shown.setMonth(shown.getMonth()+1);renderCalendar()};
document.getElementById('book').onclick=()=>{
 const name=document.getElementById('customerName').value.trim(),email=document.getElementById('customerEmail').value.trim(),status=document.getElementById('bookingStatus');
 if(!chosenDate||!chosenTime){status.textContent='Please choose a date and time.';return}
 if(!name||!email||!document.getElementById('customerEmail').checkValidity()){status.textContent='Please enter your name and a valid email address.';return}
 document.getElementById('modalText').textContent=`Thanks, ${name}! Your demo booking request for ${chosenPackage} on ${chosenDate.toLocaleDateString()} at ${chosenTime} is ready. This sample site does not send or store bookings.`;
 document.getElementById('modal').classList.add('show');status.textContent='';
};
function closeModal(){document.getElementById('modal').classList.remove('show')}
document.getElementById('modal').addEventListener('click',e=>{if(e.target.id==='modal')closeModal()});
document.querySelectorAll('#rating button').forEach(b=>b.onclick=()=>{rating=Number(b.dataset.rating);document.querySelectorAll('#rating button').forEach(x=>x.classList.toggle('on',Number(x.dataset.rating)<=rating))});
document.getElementById('postReview').onclick=()=>{
 const name=document.getElementById('reviewName').value.trim(),body=document.getElementById('reviewText').value.trim(),status=document.getElementById('reviewStatus');
 if(!name||!body){status.textContent='Please add your name and review.';return}
 const card=document.createElement('article');card.className='review';
 const stars=document.createElement('div');stars.className='stars';stars.textContent='★'.repeat(rating);
 const p=document.createElement('p');p.textContent='“'+body+'”';
 const small=document.createElement('small');small.textContent='— '+name;
 card.append(stars,p,small);document.getElementById('reviewList').prepend(card);
 document.getElementById('reviewName').value='';document.getElementById('reviewText').value='';status.textContent='Your review has been added to this page.';
};
renderCalendar();renderTimes();
</script>
</body>
</html>
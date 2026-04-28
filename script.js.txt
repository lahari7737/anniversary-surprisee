let images = ["photo1.jpg","photo2.jpg","photo3.jpg","photo4.jpg"];
let i = 0;

setInterval(()=>{
    i = (i+1)%images.length;
    document.getElementById("slide").src = images[i];
},3000);

function reveal(){
    document.getElementById("msg").style.display = "block";
    petals();
}

function petals(){
    for(let i=0;i<30;i++){
        let p = document.createElement("div");
        p.innerHTML = "🌹";
        p.className = "petal";
        p.style.left = Math.random()*100+"vw";
        p.style.animationDuration = (3+Math.random()*3)+"s";
        document.body.appendChild(p);

        setTimeout(()=>p.remove(),5000);
    }
}
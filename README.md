# devjobsinternational
A little project brewing… open if you dare 😉💌
[Uploading New Text Document.html…]()
!DOCTYPE html
html lang=en
head
meta charset=UTF-8
meta name=viewport content=width=device-width, initial-scale=1.0
titleBe My Valentinetitle
style
    body {
        background linear-gradient(135deg, #ffccd5, #ff9aa2);
        font-family 'Segoe UI', sans-serif;
        text-align center;
        color #fff;
        display flex;
        flex-direction column;
        justify-content center;
        align-items center;
        height 100vh;
        margin 0;
        overflow hidden;
        position relative;
    }
    h1 {
        font-size 3em;
        margin-bottom 50px;
        z-index 10;
    }
    button {
        background #fff;
        color #ff5e78;
        border none;
        padding 15px 30px;
        font-size 1.2em;
        border-radius 8px;
        cursor pointer;
        transition all 0.3s ease;
        position absolute;
        z-index 10;
    }
    #yesBtn {
        left 40%;
        bottom 30%;
    }
    #noBtn {
        left 60%;
        bottom 30%;
    }
    buttonhover {
        transform scale(1.1);
        background #ffe0e6;
    }
    .heart {
        position absolute;
        font-size 24px;
        color red;
        pointer-events none;
        animation floatUp 1.5s ease-out forwards;
    }
    @keyframes floatUp {
        0% { transform translateY(0) scale(1); opacity 1; }
        100% { transform translateY(-150px) scale(1.5); opacity 0; }
    }
style
head
body
h1💌 Will you be my Valentine 💌h1
button id=yesBtnYes!button
button id=noBtnNo…button

script
const noBtn = document.getElementById('noBtn');

noBtn.addEventListener('mouseenter', () = {
    const x = Math.random()  (window.innerWidth - noBtn.offsetWidth);
    const y = Math.random()  (window.innerHeight - noBtn.offsetHeight - 100);
    noBtn.style.left = x + 'px';
    noBtn.style.top = y + 'px';
});

document.getElementById('yesBtn').onclick = function(e) {
    alert(Yay! ❤️ You just made me the happiest person alive!);
    createHearts(e.pageX, e.pageY);
};

function createHearts(x, y) {
    for(let i = 0; i  15; i++) {
        const heart = document.createElement('div');
        heart.classList.add('heart');
        heart.style.left = (x + (Math.random()60 - 30)) + 'px';
        heart.style.top = (y + (Math.random()60 - 30)) + 'px';
        heart.style.fontSize = (12 + Math.random()18) + 'px';
        document.body.appendChild(heart);
        setTimeout(() = heart.remove(), 1500);
    }
}
script
body
html

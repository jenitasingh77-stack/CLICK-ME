<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Dae!</title>

https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.3/dist/confetti.browser.min.js

<style>
body{
    margin:0;
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#ff9a9e,#fad0c4);
    font-family:Arial,sans-serif;
    text-align:center;
    overflow:hidden;
}
h1{
    color:white;
    font-size:3rem;
    text-shadow:2px 2px 8px rgba(0,0,0,.3);
    padding:20px;
}
</style>
</head>
<body>

<h1>🎉 Happy 20th Birthday Dae,<br>I love you<br>— Jen ❤️</h1>

<script>
function launchConfetti() {
    var duration = 5000;
    var end = Date.now() + duration;

    (function frame() {
        confetti({
            particleCount: 8,
            angle: 60,
            spread: 55,
            origin: { x: 0 }
        });
        confetti({
            particleCount: 8,
            angle: 120,
            spread: 55,
            origin: { x: 1 }
        });

        if (Date.now() < end) {
            requestAnimationFrame(frame);
        }
    })();
}

launchConfetti();
</script>

</body>
</html>

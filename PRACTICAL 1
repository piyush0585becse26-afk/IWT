<!DOCTYPE html>
<html>
<head>
<title>Traffic Light</title>
<style>

  body {
    background: #10141c;
    height: 100vh;
    margin: 0;
    display: flex;
    justify-content: center;
    align-items: center;
  }

  .box {
    background: #222;
    padding: 25px;
    border-radius: 40px;
  }

  .light {
    width: 90px;
    height: 90px;
    border-radius: 50%;
    margin: 20px 0;
    opacity: 0.25;
    transition: transform 0.3s;
    animation: blink 6s infinite;
  }

  .red    { background: red;    --c: red;    animation-delay: 0s; }
  .yellow { background: yellow; --c: yellow; animation-delay: 2s; }
  .green  { background: lime;   --c: lime;   animation-delay: 4s; }

  @keyframes blink {
    0%   { opacity: 0.25; box-shadow: none; }
    5%   { opacity: 1; box-shadow: 0 0 30px 10px var(--c); }
    10%  { opacity: 0.25; box-shadow: none; }
    15%  { opacity: 1; box-shadow: 0 0 30px 10px var(--c); }
    30%  { opacity: 1; box-shadow: 0 0 30px 10px var(--c); }
    33%  { opacity: 0.25; box-shadow: none; }
    100% { opacity: 0.25; box-shadow: none; }
  }

  .light:hover {
    transform: scale(1.3);
    opacity: 1;
    box-shadow: 0 0 50px 20px var(--c);
    animation: none;
    cursor: pointer;
  }

</style>
</head>

<body>
  <div class="box">
    <div class="light red"></div>
    <div class="light yellow"></div>
    <div class="light green"></div>
  </div>
</body>
</html>

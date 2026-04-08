<!doctype html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>แจกเพชรฟีฟายฟรี โดย Garena Thailand</title>

  <style>
    body {
      margin: 0;
      background-color: black;
      color: white;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      overflow: hidden;
      font-family: sans-serif;
      flex-direction: column;
    }

    .crying-face {
      font-size: 11rem;
      opacity: 0;
      transform: scale(0.3);
      transition: all 0.7s ease;
    }

    .crying-face.show {
      opacity: 1;
      transform: scale(1.2) rotate(10deg);
      animation: bounce 0.6s infinite alternate;
    }

    @keyframes bounce {
      from {
        transform: scale(1.2) translateY(0);
      }
      to {
        transform: scale(1.3) translateY(-20px);
      }
    }

    .caption {
      margin-top: 20px;
      opacity: 0;
      font-size: 1.5rem;
      transition: opacity 1s ease;
    }

    .caption.show {
      opacity: 1;
    }
  </style>
</head>
<body>
  <div id="face" class="crying-face">😭</div>
  <div id="caption" class="caption">ตอแหลไม่พอยังโง่อีกนะมึง</div>

  <script>
    setTimeout(() => {
      document.getElementById('face').classList.add('show');
      document.getElementById('caption').classList.add('show');
    }, 500);
  </script>
</body>
</html>

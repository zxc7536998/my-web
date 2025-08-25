<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>我的GitHub Pages測試</title>
  <style>
    body {
      font-family: "Microsoft JhengHei", sans-serif;
      text-align: center;
      background: #f0f0f0;
      padding: 20px;
    }
    h1 {
      color: #333;
    }
    button {
      padding: 12px 24px;
      margin: 15px;
      font-size: 18px;
      border: none;
      border-radius: 8px;
      background: #4CAF50;
      color: white;
      cursor: pointer;
    }
    button:hover {
      background: #45a049;
    }
    #output {
      margin-top: 20px;
      font-size: 20px;
      color: #555;
    }
  </style>
</head>
<body>
  <h1>👋 哈囉，這是我的 GitHub Pages</h1>
  <p>你可以在手機上點按按鈕，看看效果！</p>

  <button onclick="sayHello()">打招呼</button>
  <button onclick="showTime()">顯示時間</button>

  <div id="output"></div>

  <script>
    function sayHello() {
      document.getElementById("output").innerText = "你好！很高興見到你 😃";
    }

    function showTime() {
      const now = new Date();
      document.getElementById("output").innerText = "現在時間：" + now.toLocaleString();
    }
  </script>
</body>
</html>

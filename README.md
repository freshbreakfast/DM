<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>DM 自動輪播展示</title>

<style>
html, body {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
  background: #000;
  overflow: hidden;
  touch-action: manipulation;
}

body {
  display: flex;
  justify-content: center;
  align-items: center;
}

img {
  width: 100%;
  height: 100%;
  object-fit: contain;
  display: block;
}

.hint {
  position: absolute;
  bottom: 15px;
  color: white;
  font-size: 1rem;
  opacity: 0.7;
  animation: blink 1.5s infinite;
  pointer-events: none;
}

@keyframes blink {
  0%, 50%, 100% { opacity: 0.7; }
  25%, 75% { opacity: 0.3; }
}
</style>
</head>

<body>

<img id="dm" src="DM 牛 官網.png" alt="DM展示">

<div class="hint" id="hint">
  點一下畫面進入全螢幕
</div>

<script>

// 原本兩張 DM 圖片
const images = [
  "DM 牛 官網.png",
  "DM 豬腳丁醬 (印) a4.png"
];

let current = 0;

// 每 1 秒自動切換
setInterval(() => {
  current = (current + 1) % images.length;
  document.getElementById("dm").src = images[current];
}, 1000);

// 點擊進入全螢幕
document.body.addEventListener("click", () => {
  const el = document.documentElement;

  if (el.requestFullscreen) {
    el.requestFullscreen();
  }

  document.getElementById("hint").style.display = "none";
});

// 離開全螢幕恢復提示
document.addEventListener("fullscreenchange", () => {
  if (!document.fullscreenElement) {
    document.getElementById("hint").style.display = "block";
  }
});

</script>

</body>
</html>

<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>لعبة حروف العربية</title>
<style>
  body { margin: 0; background: #222; direction: rtl; }
  canvas { background: #66b3ff; display: block; margin: 20px auto; border: 4px solid #0b66a0; }
  #info { text-align: center; color: white; font-family: "Segoe UI", Tahoma, Arial, sans-serif; margin-top: 4px; }
  #overlay {
    position: fixed; inset: 0; display: flex; align-items: center; justify-content: center;
    background: rgba(0,0,0,0.7); color: white; font-family: sans-serif; z-index: 10; visibility: hidden;
  }
  #overlay .box { background: #0b66a0; padding: 20px; border-radius: 8px; text-align: center; min-width: 260px;}
  #overlay button { margin-top: 12px; padding: 8px 12px; border: none; border-radius: 6px; cursor: pointer; background: #ffc107; }
</style>
</head>
<body>
<canvas id="game" width="800" height="400"></canvas>
<div id="info">اضغط ↑ للقفز — اجمع الحروف العربية — اهزم كلمة English!</div>

<div id="overlay">
  <div class="box">
    <div id="overlayText">نص النتيجة</div>
    <button id="restartBtn">إعادة اللعب</button>
  </div>
</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

// --- اللعبة (حالة العالم بالـ world coordinates) ---
let player = { x: 50, y: 300, w: 40, h: 40, vy: 0, onGround: false };
const gravity = 0.7;
const jumpPower = -12;

// الحروف (مراحل) — كل حرف له موقع world x مختلف
const letters = ["ا", "ب", "ت", "ث", "ج"];
let letterPositions = [800, 1300, 1800, 2300, 2800];
let currentLevel = 0;

// كاميرا بسيطة: نستخدم cameraX كـ world x لزحف الكاميرا
let cameraX = 0;

// العدو (boss)
let boss = { active: false, x: 0, y: 180, w: 180, h: 60, hp: 6 };
let bossBullets = [];

// حالة اللعبة
let keys = {};
let gameOver = false;
let score = 0;

// عناصر الواجهة
const overlay = document.getElementById("overlay");
const overlayText = document.getElementById("overlayText");
const restartBtn = document.getElementById("restartBtn");

// تحكمات لوحة المفاتيح واللمس
document.addEventListener("keydown", e => { keys[e.key] = true; });
document.addEventListener("keyup", e => { keys[e.key] = false; });
// لمس للقفز (جهاز محمول)
canvas.addEventListener("touchstart", e => { e.preventDefault(); tryJump(); });

// وظيفة القفز
function tryJump(){
  if (player.onGround && !gameOver) {
    player.vy = jumpPower;
    player.onGround = false;
  }
}

// تعديل اليمين/يسار إن أردت لاحقاً (حالياً اللاعب يتحرك تلقائياً للأمام)
canvas.addEventListener("click", e => {
  // لمسات بالماوس تقوم بالقفز أيضاً
  tryJump();
});

// --- تحديث اللاعب والفيزياء ---
function updatePlayer(){
  if (keys["ArrowUp"]) tryJump();

  player.vy += gravity;
  player.y += player.vy;

  // أرض ثابتة عند y=340
  if (player.y + player.h >= 340){
    player.y = 340 - player.h;
    player.vy = 0;
    player.onGround = true;
  }

  // حركة تلقائية للأمام
  player.x += 4;

  // نحدّ الدنيا للعالم (لا حاجة الآن)
  if (player.x < 0) player.x = 0;

  // حد أقصى لسرعة رأسية عشوائية
  if (player.vy > 25) player.vy = 25;
}

// --- رسم اللاعب ---
function drawPlayer(){
  ctx.fillStyle = "#d32f2f";
  ctx.fillRect(player.x - cameraX + 200, player.y, player.w, player.h); // نرسم بإزاحة الكاميرا
}

// --- رسم الحرف الحالي ---
function drawLetter(){
  if (currentLevel >= letters.length) return;
  ctx.save();
  ctx.fillStyle = "yellow";
  ctx.font = "48px Arial";
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";
  const lx = letterPositions[currentLevel] - cameraX + 200;
  ctx.fillText(letters[currentLevel], lx, 300);
  ctx.restore();
}

// --- التحقق من التقاط الحروف ---
function checkLetterPickup(){
  if (currentLevel >= letters.length) return;
  // مقارنة world coords: إذا ارتطم اللاعب مع موقع الحرف في العالم
  const letterWorldX = letterPositions[currentLevel];
  if (player.x + player.w > letterWorldX && player.x < letterWorldX + 40){
    score +=


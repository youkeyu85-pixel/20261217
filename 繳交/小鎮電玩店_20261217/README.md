---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://youkeyu85-pixel.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://youkeyu85-pixel.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/youkeyu85-pixel/20261217
📝 **HackMD 筆記**：https://hackmd.io/@yukuu/B1X2A-WW7e
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 14:29:24

:::success
```tex!
【角色】你是熟悉 three.js 和網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來,另外開一家書店,進入之後,可以進行數學題問答
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 草地、十字道路、6 棟顏色不同的房子（方塊加四角錐屋頂）、8 棵樹；電玩店是深紫色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子,帶著寵物；遊戲在 game/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】滑鼠按到哪,主角就走到哪,方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走
【限制】three.js 用 lib/three.module.js（在 index.html 用 importmap 設定 "three"），不要用 CDN，也不要載入外部模型、圖片或字型；3D 物件全部用 three.js 內建幾何組合；game 資料夾不要修改；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
【驗收條件】
1. 當我開啟網頁，應該看到小鎮、電玩店招牌和主角
2. 當我按住 ↑，應該看到主角往前走、手腳擺動，撞到房子會停住
3. 當我走到電玩店門口按 E，應該看到門轉開、主角走進去，接著出現 p5.js 遊戲
4. 當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分
5. 當我用 F12 切換成手機模式，應該看到方向按鈕和 E 按鈕可以用

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>小鎮電玩店與書店</title>

  <!-- 設定 three.js 本機模組路徑，不使用 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>

  <style>
    /* 版面基礎設定：全螢幕、無捲軸、防止手機誤觸選取 */
    * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; -webkit-user-select: none; }
    html, body { width: 100%; height: 100%; overflow: hidden; background: #87ceeb; font-family: "Microsoft JhengHei", sans-serif; }
    canvas { display: block; width: 100%; height: 100%; touch-action: none; }

    /* 提示文字（電腦版在下方中央） */
    #prompt {
      position: fixed;
      bottom: 28px;
      left: 50%;
      transform: translateX(-50%);
      padding: 10px 20px;
      background: rgba(20, 20, 35, 0.82);
      color: #ffffff;
      border: 2px solid #ff66cc;
      border-radius: 999px;
      font-size: 18px;
      font-weight: bold;
      letter-spacing: 1px;
      display: none;
      z-index: 20;
      pointer-events: none;
      white-space: nowrap;
    }

    /* 過關橫幅（畫面上方中央） */
    #banner {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translateX(-50%);
      padding: 14px 28px;
      background: linear-gradient(135deg, #ff3e9d, #6f42c1);
      color: #fff;
      border-radius: 14px;
      font-size: 22px;
      font-weight: bold;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
      display: none;
      z-index: 30;
      pointer-events: none;
      text-align: center;
    }

    /* 轉場黑幕 */
    #fade {
      position: fixed;
      inset: 0;
      background: #000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.45s ease;
      z-index: 40;
    }
    #fade.active { opacity: 1; pointer-events: auto; }

    /* 全螢幕 p5.js 遊戲 iframe */
    #game-frame {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      border: none;
      display: none;
      z-index: 50;
      background: #000;
    }

    /* 書店數學問答視窗 */
    #bookstore-modal {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.78);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 60;
      padding: 16px;
    }
    .quiz-card {
      width: 100%;
      max-width: 420px;
      background: #fffdf5;
      border: 4px solid #3b82f6;
      border-radius: 20px;
      padding: 24px;
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.4);
      text-align: center;
      color: #1e293b;
    }
    .quiz-card h2 { color: #1d4ed8; margin-bottom: 8px; }
    .quiz-progress { font-size: 14px; color: #64748b; margin-bottom: 16px; }
    .quiz-question { font-size: 28px; font-weight: bold; margin: 16px 0 20px; color: #0f172a; }
    .quiz-options {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-bottom: 16px;
    }
    .quiz-btn {
      padding: 14px;
      font-size: 20px;
      font-weight: bold;
      border: 2px solid #93c5fd;
      border-radius: 12px;
      background: #eff6ff;
      color: #1e3a8a;
      cursor: pointer;
    }
    .quiz-btn:hover { background: #dbeafe; }
    .quiz-feedback { min-height: 24px; font-weight: bold; margin-bottom: 12px; }
    .quiz-close {
      padding: 8px 18px;
      font-size: 15px;
      border: none;
      border-radius: 8px;
      background: #64748b;
      color: #fff;
      cursor: pointer;
    }

    /* 手機虛擬按鈕容器（預設隱藏，窄螢幕或觸控裝置顯示） */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 25;
    }
    .dpad {
      position: fixed;
      left: 20px;
      bottom: 24px;
      width: 156px;
      height: 156px;
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      grid-template-rows: 1fr 1fr 1fr;
      gap: 6px;
      pointer-events: auto;
    }
    .ctrl-btn {
      background: rgba(255, 255, 255, 0.72);
      border: 2px solid rgba(30, 41, 59, 0.55);
      border-radius: 12px;
      font-size: 22px;
      font-weight: bold;
      color: #0f172a;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
    }
    .ctrl-btn:active { background: rgba(255, 215, 0, 0.9); }
    #btn-up { grid-column: 2; grid-row: 1; }
    #btn-left { grid-column: 1; grid-row: 2; }
    #btn-right { grid-column: 3; grid-row: 2; }
    #btn-down { grid-column: 2; grid-row: 3; }

    #btn-action {
      position: fixed;
      right: 28px;
      bottom: 56px;
      width: 76px;
      height: 76px;
      border-radius: 50%;
      background: rgba(255, 102, 204, 0.88);
      border: 3px solid #fff;
      color: #fff;
      font-size: 28px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      pointer-events: auto;
      touch-action: none;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.35);
    }
    #btn-action:active { transform: scale(0.94); }

    /* 手機版面：顯示虛擬按鈕，並將提示文字改到畫面上方 */
    @media (max-width: 900px), (pointer: coarse) {
      #mobile-controls { display: block; }
      #prompt { top: 20px; bottom: auto; font-size: 16px; }
    }
  </style>
</head>
<body>
  <!-- 介面元素：提示文字、過關橫幅、轉場黑幕 -->
  <div id="prompt">按 E 開門</div>
  <div id="banner"></div>
  <div id="fade"></div>

  <!-- 電玩店 p5.js 遊戲 iframe（不可修改 game 資料夾） -->
  <iframe id="game-frame" title="電玩店遊戲"></iframe>

  <!-- 書店數學題問答介面 -->
  <div id="bookstore-modal">
    <div class="quiz-card">
      <h2>📚 小鎮書店・數學問答</h2>
      <div class="quiz-progress" id="quiz-progress">第 1 / 3 題</div>
      <div class="quiz-question" id="quiz-question">7 + 8 = ?</div>
      <div class="quiz-options" id="quiz-options"></div>
      <div class="quiz-feedback" id="quiz-feedback"></div>
      <button class="quiz-close" id="quiz-close">離開書店</button>
    </div>
  </div>

  <!-- 手機虛擬按鈕：左下方向鍵、右下 E 按鈕 -->
  <div id="mobile-controls">
    <div class="dpad">
      <button class="ctrl-btn" id="btn-up" aria-label="上">↑</button>
      <button class="ctrl-btn" id="btn-left" aria-label="左">←</button>
      <button class="ctrl-btn" id="btn-right" aria-label="右">→</button>
      <button class="ctrl-btn" id="btn-down" aria-label="下">↓</button>
    </div>
    <button id="btn-action" aria-label="開門">E</button>
  </div>

  <script type="module">
    import * as THREE from 'three';

    // ==================== 1. 基本場景、相機與渲染器 ====================
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb); // 天空藍背景
    scene.fog = new THREE.Fog(0x87ceeb, 38, 85);

    const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 150);
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    document.body.appendChild(renderer.domElement);

    // 環境光與太陽光（產生立體明暗與陰影）
    const hemiLight = new THREE.HemisphereLight(0xffffff, 0x5f8f5f, 0.85);
    scene.add(hemiLight);

    const dirLight = new THREE.DirectionalLight(0xffffff, 0.9);
    dirLight.position.set(18, 28, 16);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.set(1024, 1024);
    dirLight.shadow.camera.left = -25;
    dirLight.shadow.camera.right = 25;
    dirLight.shadow.camera.top = 25;
    dirLight.shadow.camera.bottom = -25;
    scene.add(dirLight);

    // 碰撞箱陣列：存放所有房子與樹的矩形範圍 { minX, maxX, minZ, maxZ }
    const colliders = [];
    const WORLD_LIMIT = 18.8; // 小鎮 40×40 的可行走邊界

    // ==================== 2. 地面與十字道路 ====================
    const ground = new THREE.Mesh(
      new THREE.PlaneGeometry(40, 40),
      new THREE.MeshStandardMaterial({ color: 0x5cb85c, roughness: 0.95 })
    );
    ground.rotation.x = -Math.PI / 2;
    ground.receiveShadow = true;
    scene.add(ground);

    // 十字道路材質
    const roadMat = new THREE.MeshStandardMaterial({ color: 0x4b5563, roughness: 0.9 });
    const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(5, 40), roadMat);
    roadNS.rotation.x = -Math.PI / 2;
    roadNS.position.y = 0.02;
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(40, 5), roadMat);
    roadEW.rotation.x = -Math.PI / 2;
    roadEW.position.y = 0.025;
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 道路白色虛線標線
    const lineMat = new THREE.MeshBasicMaterial({ color: 0xfef08a });
    for (let i = -18; i <= 18; i += 4) {
      if (Math.abs(i) < 3) continue;
      const dashNS = new THREE.Mesh(new THREE.PlaneGeometry(0.2, 2), lineMat);
      dashNS.rotation.x = -Math.PI / 2;
      dashNS.position.set(0, 0.035, i);
      scene.add(dashNS);

      const dashEW = new THREE.Mesh(new THREE.PlaneGeometry(2, 0.2), lineMat);
      dashEW.rotation.x = -Math.PI / 2;
      dashEW.position.set(i, 0.035, 0);
      scene.add(dashEW);
    }

    // ==================== 3. 建立招牌貼圖工具 ====================
    function createSignTexture(text, bgColor, textColor, borderColor) {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 160;
      const ctx = canvas.getContext('2d');
      ctx.fillStyle = bgColor;
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      ctx.strokeStyle = borderColor;
      ctx.lineWidth = 10;
      ctx.strokeRect(8, 8, canvas.width - 16, canvas.height - 16);
      ctx.font = 'bold 58px "Microsoft JhengHei", sans-serif';
      ctx.fillStyle = textColor;
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.shadowColor = textColor;
      ctx.shadowBlur = 16;
      ctx.fillText(text, canvas.width / 2, canvas.height / 2);
      return new THREE.CanvasTexture(canvas);
    }

    // ==================== 4. 建立房子（6 棟顏色不同）與門 ====================
    // 一般房子建立函式：方塊牆身 + 四角錐屋頂
    function createHouse({ x, z, w, h, d, wallColor, roofColor, rotY = 0 }) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);
      group.rotation.y = rotY;

      const body = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshStandardMaterial({ color: wallColor })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      const roofRadius = Math.max(w, d) * 0.78;
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(roofRadius, h * 0.65, 4),
        new THREE.MeshStandardMaterial({ color: roofColor })
      );
      roof.position.y = h + (h * 0.65) / 2;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      // 小門裝飾
      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.1, 2, 0.12),
        new THREE.MeshStandardMaterial({ color: 0x5c3a21 })
      );
      door.position.set(0, 1, d / 2 + 0.05);
      group.add(door);

      scene.add(group);
      colliders.push({ minX: x - w / 2 - 0.3, maxX: x + w / 2 + 0.3, minZ: z - d / 2 - 0.3, maxZ: z + d / 2 + 0.3 });
      return group;
    }

    // 可開門的特色商店（電玩店與書店）
    function createInteractiveShop({ x, z, w, h, d, wallColor, roofColor, signText, signBg, signColor, doorColor }) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      // 主體方塊
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshStandardMaterial({ color: wallColor })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      // 四角錐屋頂
      const roofRadius = Math.max(w, d) * 0.76;
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(roofRadius, h * 0.45, 4),
        new THREE.MeshStandardMaterial({ color: roofColor })
      );
      roof.position.y = h + (h * 0.45) / 2;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      // 屋頂看板（CanvasTexture）
      const signTex = createSignTexture(signText, signBg, signColor, signColor);
      const sign = new THREE.Mesh(
        new THREE.BoxGeometry(w * 0.88, 1.8, 0.25),
        new THREE.MeshStandardMaterial({ map: signTex, emissive: new THREE.Color(signBg), emissiveIntensity: 0.25 })
      );
      sign.position.set(0, h + 0.9, d / 2 + 0.2);
      group.add(sign);

      // 黑色門框內部（開門時看得到店內）
      const inside = new THREE.Mesh(
        new THREE.BoxGeometry(1.6, 2.5, 0.2),
        new THREE.MeshBasicMaterial({ color: 0x111118 })
      );
      inside.position.set(0, 1.25, d / 2 + 0.01);
      group.add(inside);

      // 門軸（放在門的左邊，這樣旋轉時就會繞門邊打開）
      const doorPivot = new THREE.Group();
      doorPivot.position.set(-0.8, 0, d / 2 + 0.08);
      const doorMesh = new THREE.Mesh(
        new THREE.BoxGeometry(1.6, 2.5, 0.14),
        new THREE.MeshStandardMaterial({ color: doorColor })
      );
      doorMesh.position.set(0.8, 1.25, 0);
      doorMesh.castShadow = true;
      doorPivot.add(doorMesh);
      group.add(doorPivot);

      scene.add(group);
      colliders.push({ minX: x - w / 2 - 0.3, maxX: x + w / 2 + 0.3, minZ: z - d / 2 - 0.3, maxZ: z + d / 2 + 0.3 });

      return {
        group,
        doorPivot,
        doorWorldPos: new THREE.Vector3(x, 0, z + d / 2 + 0.8),
        insidePos: new THREE.Vector3(x, 0, z + d / 2 - 0.8),
        outsidePos: new THREE.Vector3(x, 0, z + d / 2 + 2.4),
        doorAngle: 0
      };
    }

    // 1. 電玩店（深紫色大房子 + 霓虹粉紅字招牌）
    const arcadeShop = createInteractiveShop({
      x: -8.5, z: -8.5, w: 7, h: 5.5, d: 6,
      wallColor: 0x3b1d5e, roofColor: 0x24103a,
      signText: 'GAME 電玩店', signBg: '#190a2b', signColor: '#ff4fd8',
      doorColor: 0xff4fd8
    });

    // 2. 書店（溫暖藍色房子 + 明亮招牌，進入可答數學題）
    const bookShop = createInteractiveShop({
      x: 8.5, z: -8.5, w: 6.5, h: 5, d: 5.5,
      wallColor: 0x2563eb, roofColor: 0x1e3a8a,
      signText: 'BOOK 書店', signBg: '#eff6ff', signColor: '#1d4ed8',
      doorColor: 0xf59e0b
    });

    // 3～6. 另外 4 棟顏色不同的小鎮房子
    createHouse({ x: -9, z: 9, w: 5, h: 3.5, d: 5, wallColor: 0xf59e0b, roofColor: 0xb91c1c, rotY: Math.PI });
    createHouse({ x: 9, z: 9, w: 5, h: 3.8, d: 5, wallColor: 0x10b981, roofColor: 0x065f46, rotY: Math.PI });
    createHouse({ x: -15, z: 8, w: 4.2, h: 3.2, d: 4.2, wallColor: 0xec4899, roofColor: 0x831843, rotY: Math.PI });
    createHouse({ x: 15, z: 8, w: 4.2, h: 3.4, d: 4.2, wallColor: 0xeab308, roofColor: 0x713f12, rotY: Math.PI });

    // ==================== 5. 建立 8 棵樹 ====================
    function createTree(x, z) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);

      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.28, 0.36, 1.8, 8),
        new THREE.MeshStandardMaterial({ color: 0x78350f })
      );
      trunk.position.y = 0.9;
      trunk.castShadow = true;
      tree.add(trunk);

      const leaves = new THREE.Mesh(
        new THREE.ConeGeometry(1.4, 2.8, 8),
        new THREE.MeshStandardMaterial({ color: 0x15803d })
      );
      leaves.position.y = 2.8;
      leaves.castShadow = true;
      tree.add(leaves);

      scene.add(tree);
      colliders.push({ minX: x - 0.55, maxX: x + 0.55, minZ: z - 0.55, maxZ: z + 0.55 });
    }

    const treePositions = [
      [-16, -6], [-16, -13], [16, -6], [16, -13],
      [-5, 14], [5, 14], [-14, 15], [14, 15]
    ];
    treePositions.forEach(([x, z]) => createTree(x, z));

    // ==================== 6. 主角（方塊身體、球形頭、圓柱手腳、紅帽）與寵物 ====================
    const player = new THREE.Group();
    player.position.set(0, 0, 5); // 初始站在十字路口南邊

    const bodyMesh = new THREE.Mesh(
      new THREE.BoxGeometry(0.75, 0.95, 0.45),
      new THREE.MeshStandardMaterial({ color: 0x3b82f6 })
    );
    bodyMesh.position.y = 1.1;
    bodyMesh.castShadow = true;
    player.add(bodyMesh);

    const headMesh = new THREE.Mesh(
      new THREE.SphereGeometry(0.36, 16, 16),
      new THREE.MeshStandardMaterial({ color: 0xfde68a })
    );
    headMesh.position.y = 1.92;
    headMesh.castShadow = true;
    player.add(headMesh);

    // 紅色帽子
    const hatTop = new THREE.Mesh(
      new THREE.CylinderGeometry(0.34, 0.38, 0.24, 16),
      new THREE.MeshStandardMaterial({ color: 0xdc2626 })
    );
    hatTop.position.y = 2.24;
    player.add(hatTop);

    const hatBrim = new THREE.Mesh(
      new THREE.BoxGeometry(0.72, 0.08, 0.8),
      new THREE.MeshStandardMaterial({ color: 0xdc2626 })
    );
    hatBrim.position.set(0, 2.13, 0.12);
    player.add(hatBrim);

    // 建立圓柱手腳（用 Group 當關節軸心方便擺動）
    function createLimb(x, y, color, len) {
      const pivot = new THREE.Group();
      pivot.position.set(x, y, 0);
      const mesh = new THREE.Mesh(
        new THREE.CylinderGeometry(0.11, 0.11, len, 10),
        new THREE.MeshStandardMaterial({ color })
      );
      mesh.position.y = -len / 2;
      mesh.castShadow = true;
      pivot.add(mesh);
      player.add(pivot);
      return pivot;
    }

    const leftArm = createLimb(-0.5, 1.5, 0xfde68a, 0.65);
    const rightArm = createLimb(0.5, 1.5, 0xfde68a, 0.65);
    const leftLeg = createLimb(-0.2, 0.65, 0x1e293b, 0.65);
    const rightLeg = createLimb(0.2, 0.65, 0x1e293b, 0.65);
    scene.add(player);

    // 跟著主角走的小寵物（可愛的橘色小狗／精靈）
    const pet = new THREE.Group();
    const petBody = new THREE.Mesh(
      new THREE.BoxGeometry(0.45, 0.35, 0.55),
      new THREE.MeshStandardMaterial({ color: 0xfb923c })
    );
    petBody.position.y = 0.3;
    petBody.castShadow = true;
    pet.add(petBody);

    const petHead = new THREE.Mesh(
      new THREE.SphereGeometry(0.24, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xfdba74 })
    );
    petHead.position.set(0, 0.55, 0.25);
    pet.add(petHead);

    const petEarL = new THREE.Mesh(
      new THREE.ConeGeometry(0.08, 0.2, 8),
      new THREE.MeshStandardMaterial({ color: 0xea580c })
    );
    petEarL.position.set(-0.14, 0.78, 0.22);
    pet.add(petEarL);

    const petEarR = petEarL.clone();
    petEarR.position.x = 0.14;
    pet.add(petEarR);

    pet.position.set(1.1, 0, 5.6);
    scene.add(pet);

    // ==================== 7. 控制狀態、鍵盤、滑鼠點擊移動與觸控 ====================
    const keys = { up: false, down: false, left: false, right: false };
    let moveTarget = null; // 滑鼠點擊目標點
    let state = 'explore'; // explore | entering-arcade | in-arcade | exiting-arcade | entering-book | in-book | exiting-book
    let walkTime = 0;
    let cheerTimer = 0;
    let activeShop = null; // 目前互動的商店（arcade 或 book）
    let nearShop = null;   // 主角目前靠近的商店

    const promptEl = document.getElementById('prompt');
    const bannerEl = document.getElementById('banner');
    const fadeEl = document.getElementById('fade');
    const gameFrame = document.getElementById('game-frame');
    const bookstoreModal = document.getElementById('bookstore-modal');

    // 鍵盤事件：方向鍵、WASD 與 E 鍵
    window.addEventListener('keydown', (e) => {
      if (state !== 'explore') return;
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') { keys.up = true; moveTarget = null; }
      if (k === 'arrowdown' || k === 's') { keys.down = true; moveTarget = null; }
      if (k === 'arrowleft' || k === 'a') { keys.left = true; moveTarget = null; }
      if (k === 'arrowright' || k === 'd') { keys.right = true; moveTarget = null; }
      if (k === 'e') tryEnterShop();
    });

    window.addEventListener('keyup', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') keys.up = false;
      if (k === 'arrowdown' || k === 's') keys.down = false;
      if (k === 'arrowleft' || k === 'a') keys.left = false;
      if (k === 'arrowright' || k === 'd') keys.right = false;
    });

    // 滑鼠點擊地面：主角走到點擊位置
    const raycaster = new THREE.Raycaster();
    const pointer = new THREE.Vector2();
    renderer.domElement.addEventListener('pointerdown', (e) => {
      if (state !== 'explore') return;
      pointer.x = (e.clientX / window.innerWidth) * 2 - 1;
      pointer.y = -(e.clientY / window.innerHeight) * 2 + 1;
      raycaster.setFromCamera(pointer, camera);
      const hits = raycaster.intersectObject(ground);
      if (hits.length > 0) {
        moveTarget = hits[0].point.clone();
        moveTarget.x = THREE.MathUtils.clamp(moveTarget.x, -WORLD_LIMIT, WORLD_LIMIT);
        moveTarget.z = THREE.MathUtils.clamp(moveTarget.z, -WORLD_LIMIT, WORLD_LIMIT);
      }
    });

    // 手機虛擬按鈕綁定
    function bindHoldButton(id, dir) {
      const btn = document.getElementById(id);
      const start = (e) => { e.preventDefault(); if (state === 'explore') { keys[dir] = true; moveTarget = null; } };
      const end = (e) => { e.preventDefault(); keys[dir] = false; };
      btn.addEventListener('pointerdown', start);
      btn.addEventListener('pointerup', end);
      btn.addEventListener('pointerleave', end);
      btn.addEventListener('pointercancel', end);
    }
    bindHoldButton('btn-up', 'up');
    bindHoldButton('btn-down', 'down');
    bindHoldButton('btn-left', 'left');
    bindHoldButton('btn-right', 'right');
    document.getElementById('btn-action').addEventListener('pointerdown', (e) => {
      e.preventDefault();
      if (state === 'explore') tryEnterShop();
    });

    // 碰撞檢查：判斷某個座標是否會撞到房子、樹或超出邊界
    function isBlocked(x, z) {
      if (Math.abs(x) > WORLD_LIMIT || Math.abs(z) > WORLD_LIMIT) return true;
      for (const c of colliders) {
        if (x > c.minX && x < c.maxX && z > c.minZ && z < c.maxZ) return true;
      }
      return false;
    }

    // 顯示上方過關橫幅
    function showBanner(text, duration = 4500) {
      bannerEl.textContent = text;
      bannerEl.style.display = 'block';
      setTimeout(() => { bannerEl.style.display = 'none'; }, duration);
    }

    // ==================== 8. 進店、開門動畫與 p5.js 遊戲串接 ====================
    function tryEnterShop() {
      if (!nearShop || state !== 'explore') return;
      activeShop = nearShop;
      moveTarget = null;
      promptEl.style.display = 'none';
      state = activeShop === arcadeShop ? 'entering-arcade' : 'entering-book';
    }

    // 監聽 game/index.html 傳來的過關訊息
    window.addEventListener('message', (event) => {
      const data = event.data;
      if (data && data.type === 'game-cleared') {
        const score = data.score ?? 0;
        gameFrame.style.display = 'none';
        gameFrame.src = 'about:blank';
        fadeEl.classList.remove('active');

        // 主角從電玩店門內跑出來並歡呼跳躍
        activeShop = arcadeShop;
        player.position.copy(arcadeShop.insidePos);
        player.rotation.y = 0; // 面向店外
        arcadeShop.doorAngle = -Math.PI / 2;
        arcadeShop.doorPivot.rotation.y = arcadeShop.doorAngle;
        state = 'exiting-arcade';
        cheerTimer = 1.6;
        showBanner(`闖關完成！得分 ${score} / 3`);
      }
    });

    // ==================== 9. 書店數學問答邏輯 ====================
    const mathQuestions = [
      { q: '8 + 7 = ?', options: ['14', '15', '16', '13'], ans: '15' },
      { q: '9 × 6 = ?', options: ['52', '54', '56', '48'], ans: '54' },
      { q: '24 - 9 = ?', options: ['13', '14', '15', '16'], ans: '15' }
    ];
    let mathIndex = 0;
    let mathScore = 0;

    function openBookstoreQuiz() {
      mathIndex = 0;
      mathScore = 0;
      bookstoreModal.style.display = 'flex';
      renderMathQuestion();
    }

    function renderMathQuestion() {
      const item = mathQuestions[mathIndex];
      document.getElementById('quiz-progress').textContent = `第 ${mathIndex + 1} / ${mathQuestions.length} 題`;
      document.getElementById('quiz-question').textContent = item.q;
      document.getElementById('quiz-feedback').textContent = '';

      const optionsBox = document.getElementById('quiz-options');
      optionsBox.innerHTML = '';
      item.options.forEach((opt) => {
        const btn = document.createElement('button');
        btn.className = 'quiz-btn';
        btn.textContent = opt;
        btn.onclick = () => checkMathAnswer(opt, item.ans);
        optionsBox.appendChild(btn);
      });
    }

    function checkMathAnswer(selected, correct) {
      const fb = document.getElementById('quiz-feedback');
      if (selected === correct) {
        mathScore++;
        fb.style.color = '#16a34a';
        fb.textContent = '答對了！';
      } else {
        fb.style.color = '#dc2626';
        fb.textContent = `答錯囉，正確答案是 ${correct}`;
      }
      setTimeout(() => {
        mathIndex++;
        if (mathIndex < mathQuestions.length) {
          renderMathQuestion();
        } else {
          closeBookstoreQuiz(true);
        }
      }, 650);
    }

    function closeBookstoreQuiz(finished = false) {
      bookstoreModal.style.display = 'none';
      fadeEl.classList.remove('active');
      activeShop = bookShop;
      player.position.copy(bookShop.insidePos);
      player.rotation.y = 0;
      bookShop.doorAngle = -Math.PI / 2;
      bookShop.doorPivot.rotation.y = bookShop.doorAngle;
      state = 'exiting-book';
      cheerTimer = 1.2;
      if (finished) {
        showBanner(`書店數學問答完成！得分 ${mathScore} / ${mathQuestions.length}`);
      }
    }

    document.getElementById('quiz-close').addEventListener('click', () => closeBookstoreQuiz(false));

    // ==================== 10. 主動畫迴圈 ====================
    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      let isMoving = false;

      if (state === 'explore') {
        const speed = 5.5;
        let dx = 0;
        let dz = 0;

        if (keys.up) dz -= 1;
        if (keys.down) dz += 1;
        if (keys.left) dx -= 1;
        if (keys.right) dx += 1;

        if (dx !== 0 || dz !== 0) {
          const len = Math.hypot(dx, dz);
          dx = (dx / len) * speed * dt;
          dz = (dz / len) * speed * dt;
          player.rotation.y = Math.atan2(dx, dz);
          isMoving = true;
        } else if (moveTarget) {
          const vx = moveTarget.x - player.position.x;
          const vz = moveTarget.z - player.position.z;
          const dist = Math.hypot(vx, vz);
          if (dist > 0.25) {
            dx = (vx / dist) * speed * dt;
            dz = (vz / dist) * speed * dt;
            player.rotation.y = Math.atan2(vx, vz);
            isMoving = true;
          } else {
            moveTarget = null;
          }
        }

        // 分別檢查 X 與 Z 碰撞，讓角色貼著牆滑動不會穿牆
        if (isMoving) {
          const nextX = player.position.x + dx;
          const nextZ = player.position.z + dz;
          if (!isBlocked(nextX, player.position.z)) player.position.x = nextX;
          if (!isBlocked(player.position.x, nextZ)) player.position.z = nextZ;
        }

        // 檢查是否靠近電玩店或書店門口（2 公尺內）
        const distArcade = player.position.distanceTo(arcadeShop.doorWorldPos);
        const distBook = player.position.distanceTo(bookShop.doorWorldPos);
        if (distArcade < 2.2) {
          nearShop = arcadeShop;
          promptEl.textContent = '按 E 開門（進入電玩店）';
          promptEl.style.display = 'block';
        } else if (distBook < 2.2) {
          nearShop = bookShop;
          promptEl.textContent = '按 E 開門（進入書店）';
          promptEl.style.display = 'block';
        } else {
          nearShop = null;
          promptEl.style.display = 'none';
        }
      } else if (state === 'entering-arcade' || state === 'entering-book') {
        // 1. 門繞著門邊轉開
        activeShop.doorAngle = Math.max(activeShop.doorAngle - dt * 2.8, -Math.PI / 2);
        activeShop.doorPivot.rotation.y = activeShop.doorAngle;

        // 2. 主角走進門裡
        player.rotation.y = Math.PI;
        const target = activeShop.insidePos;
        const dir = target.clone().sub(player.position);
        if (dir.length() > 0.15) {
          dir.normalize();
          player.position.addScaledVector(dir, dt * 3.8);
          isMoving = true;
        } else if (activeShop.doorAngle <= -Math.PI / 2 + 0.05) {
          fadeEl.classList.add('active');
          if (state === 'entering-arcade') {
            state = 'in-arcade';
            setTimeout(() => {
              gameFrame.src = './game/index.html';
              gameFrame.style.display = 'block';
              gameFrame.onload = () => gameFrame.focus();
            }, 450);
          } else {
            state = 'in-book';
            setTimeout(() => {
              fadeEl.classList.remove('active');
              openBookstoreQuiz();
            }, 450);
          }
        }
      } else if (state === 'exiting-arcade' || state === 'exiting-book') {
        // 主角從門裡跑出來
        const target = activeShop.outsidePos;
        const dir = target.clone().sub(player.position);
        if (dir.length() > 0.2) {
          dir.normalize();
          player.position.addScaledVector(dir, dt * 5.2);
          player.rotation.y = 0;
          isMoving = true;
        } else {
          // 跳一下並舉起雙手
          cheerTimer -= dt;
          player.position.y = Math.max(0, Math.sin(cheerTimer * 6) * 0.65);
          leftArm.rotation.x = -Math.PI + 0.3;
          rightArm.rotation.x = -Math.PI + 0.3;
          // 門慢慢關上
          activeShop.doorAngle = Math.min(activeShop.doorAngle + dt * 2.5, 0);
          activeShop.doorPivot.rotation.y = activeShop.doorAngle;

          if (cheerTimer <= 0 && activeShop.doorAngle >= -0.02) {
            player.position.y = 0;
            activeShop.doorAngle = 0;
            activeShop.doorPivot.rotation.y = 0;
            state = 'explore';
          }
        }
      }

      // 手腳擺動動畫
      if (isMoving) {
        walkTime += dt * 10;
        const swing = Math.sin(walkTime) * 0.65;
        leftArm.rotation.x = swing;
        rightArm.rotation.x = -swing;
        leftLeg.rotation.x = -swing;
        rightLeg.rotation.x = swing;
      } else if (state === 'explore') {
        leftArm.rotation.x *= 0.8;
        rightArm.rotation.x *= 0.8;
        leftLeg.rotation.x *= 0.8;
        rightLeg.rotation.x *= 0.8;
      }

      // 寵物平滑跟隨主角
      const petTarget = new THREE.Vector3(player.position.x + 1.0, 0, player.position.z + 0.8);
      pet.position.lerp(petTarget, 0.08);
      pet.lookAt(player.position.x, 0.3, player.position.z);

      // 相機在主角後上方平滑跟隨
      const camTarget = new THREE.Vector3(player.position.x, player.position.y + 6.5, player.position.z + 10.5);
      camera.position.lerp(camTarget, 0.09);
      camera.lookAt(player.position.x, player.position.y + 1.2, player.position.z);

      renderer.render(scene, camera);
    }

    // 視窗縮放自適應
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 1 / 8 項（打包時間：2026/12/17 15:26:35）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [ ] 驗收條件全部通過（4 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*

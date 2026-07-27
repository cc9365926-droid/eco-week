<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Eco Warriors - 互動式 Eco Week 模擬器</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
    <style>
        :root {
            --bg-green: #61b15a;
            --card-white: #ffffff;
            --main-green: #2ecc71;
            --dark-green: #27ae60;
            --text-dark: #2c3e50;
            --text-muted: #7f8c8d;
            --soft-bg: #f7fbf7;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background-color: var(--bg-green);
            color: var(--text-dark);
            padding: 25px 15px;
            min-height: 100vh;
            display: flex;
            justify-content: center;
        }

        .container {
            width: 100%;
            max-width: 680px;
        }

        header {
            text-align: center;
            margin-bottom: 25px;
            color: white;
        }

        header h1 {
            font-size: 2.2rem;
            font-weight: 800;
            margin-bottom: 5px;
            letter-spacing: 1px;
            text-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        header p {
            font-size: 0.95rem;
            opacity: 0.9;
        }

        /* 頂部數據卡片 */
        .dash-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 12px;
            margin-bottom: 20px;
        }

        .dash-card {
            background: var(--card-white);
            border-radius: 16px;
            padding: 16px 10px;
            text-align: center;
            box-shadow: 0 4px 15px rgba(0,0,0,0.06);
        }

        .dash-card h3 {
            font-size: 0.85rem;
            color: var(--text-muted);
            margin-bottom: 6px;
            font-weight: 600;
        }

        .dash-card .val {
            font-size: 1.6rem;
            font-weight: 800;
            color: var(--bg-green);
        }

        /* 主容器區塊 */
        .main-card {
            background: var(--card-white);
            border-radius: 24px;
            padding: 22px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.08);
            margin-bottom: 20px;
        }

        .section-title {
            font-size: 1.1rem;
            font-weight: 700;
            color: var(--text-dark);
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .section-title i {
            color: var(--bg-green);
        }

        /* 集章卡印章區 */
        .stamp-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
        }

        .stamp-box {
            aspect-ratio: 1;
            background: var(--soft-bg);
            border: 2px dashed #d0e6d0;
            border-radius: 16px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            font-size: 1.6rem;
            color: #bdc3c7;
            transition: all 0.3s ease;
        }

        .stamp-box span {
            font-size: 0.72rem;
            margin-top: 4px;
            color: var(--text-muted);
            font-weight: 600;
        }

        .stamp-box.active {
            border-style: solid;
            border-color: var(--bg-green);
            background: #eafaf1;
            color: var(--bg-green);
            transform: scale(1.03);
        }

        .stamp-box.active span {
            color: var(--bg-green);
        }

        /* 任務列表 */
        .task-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .task-item {
            background: var(--soft-bg);
            border-radius: 16px;
            padding: 15px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 15px;
        }

        .task-info h4 {
            font-size: 1rem;
            color: var(--text-dark);
            margin-bottom: 3px;
        }

        .task-info p {
            font-size: 0.82rem;
            color: var(--text-muted);
        }

        /* 綠色按鈕 */
        .btn {
            background: var(--bg-green);
            color: white;
            border: none;
            padding: 10px 16px;
            border-radius: 12px;
            font-size: 0.9rem;
            font-weight: 700;
            cursor: pointer;
            white-space: nowrap;
            transition: all 0.2s ease;
            box-shadow: 0 3px 10px rgba(97, 177, 90, 0.3);
        }

        .btn:hover {
            background: var(--dark-green);
            transform: translateY(-1px);
        }

        .btn:disabled {
            background: #e0e0e0;
            color: #a0a0a0;
            box-shadow: none;
            cursor: not-allowed;
            transform: none;
        }

        .btn-submit {
            width: 100%;
            background: var(--bg-green);
            font-size: 1.1rem;
            padding: 16px;
            border-radius: 16px;
            margin-top: 10px;
        }

        /* 萬用 Modal 通用遮罩 */
        .modal-overlay {
            display: none;
            position: fixed;
            top: 0; left: 0; right: 0; bottom: 0;
            background: rgba(0,0,0,0.55);
            backdrop-filter: blur(4px);
            align-items: center;
            justify-content: center;
            z-index: 999;
            padding: 20px;
        }

        .modal-card {
            background: white;
            border-radius: 24px;
            padding: 25px;
            text-align: center;
            max-width: 360px;
            width: 100%;
            box-shadow: 0 10px 30px rgba(0,0,0,0.15);
        }

        .modal-card h3 {
            color: var(--text-dark);
            margin-bottom: 12px;
            font-size: 1.2rem;
        }

        .modal-card p {
            font-size: 0.9rem;
            color: var(--text-muted);
            margin-bottom: 18px;
            line-height: 1.4;
        }

        /* 互動小遊戲元素樣式 */
        .quiz-opt {
            display: block;
            width: 100%;
            background: var(--soft-bg);
            border: 2px solid #e0eee0;
            padding: 12px;
            border-radius: 12px;
            margin-bottom: 10px;
            font-weight: 600;
            color: var(--text-dark);
            cursor: pointer;
            text-align: left;
            transition: all 0.2s;
        }

        .quiz-opt:hover {
            border-color: var(--bg-green);
            background: #eafaf1;
        }

        .battery-bar-bg {
            width: 100%;
            height: 24px;
            background: #e0e0e0;
            border-radius: 12px;
            overflow: hidden;
            margin: 15px 0;
        }

        .battery-bar-fill {
            height: 100%;
            width: 0%;
            background: linear-gradient(90deg, #2ecc71, #27ae60);
            transition: width 0.2s ease;
        }

        .puzzle-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
            margin-bottom: 15px;
        }

        .puzzle-item {
            background: var(--soft-bg);
            border: 2px solid #e0eee0;
            border-radius: 12px;
            padding: 12px 5px;
            cursor: pointer;
            font-size: 0.8rem;
            font-weight: 600;
        }

        .puzzle-item i {
            font-size: 1.5rem;
            display: block;
            margin-bottom: 5px;
            color: #e74c3c;
        }

        .puzzle-item.off {
            border-color: var(--bg-green);
            background: #eafaf1;
            color: var(--dark-green);
        }

        .puzzle-item.off i {
            color: var(--bg-green);
        }

        #qrcode {
            background: white;
            padding: 12px;
            border-radius: 16px;
            display: inline-block;
            margin-bottom: 15px;
            border: 2px solid var(--soft-bg);
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>eco warriors</h1>
        <p>Eco Week 綠色校園互動體驗模擬器</p>
    </header>

    <div class="dash-grid">
        <div class="dash-card">
            <h3>收集印章</h3>
            <div class="val" id="stampVal">0 / 4</div>
        </div>
        <div class="dash-card">
            <h3>節省電量</h3>
            <div class="val" id="carbonVal">0.00</div>
        </div>
        <div class="dash-card">
            <h3>賺取碳幣</h3>
            <div class="val" id="coinVal">+0.0</div>
        </div>
    </div>

    <div class="main-card">
        <div class="section-title">
            <i class="fa-solid fa-stamp"></i> GAME BOOTH STAMP CARD (印章卡)
        </div>
        <div class="stamp-grid">
            <div class="stamp-box" id="s1"><i class="fa-solid fa-sun"></i><span>問答</span></div>
            <div class="stamp-box" id="s2"><i class="fa-solid fa-bicycle"></i><span>單車</span></div>
            <div class="stamp-box" id="s3"><i class="fa-solid fa-puzzle-piece"></i><span>解謎</span></div>
            <div class="stamp-box" id="s4"><i class="fa-solid fa-masks-theater"></i><span>劇展</span></div>
        </div>
    </div>

    <div class="main-card">
        <div class="section-title">
            <i class="fa-solid fa-gamepad"></i> 點擊任務進行互動體驗
        </div>
        <div class="task-list">
            <div class="task-item">
                <div class="task-info">
                    <h4>1. Morning Quiz 晨間問答</h4>
                    <p>解答線上問答題獲取碳幣獎勵</p>
                </div>
                <button class="btn" id="b1" onclick="openGame('quiz')">開始問答</button>
            </div>
            <div class="task-item">
                <div class="task-info">
                    <h4>2. 發電單車體驗</h4>
                    <p>連擊按鈕模擬單車踩踏充能</p>
                </div>
                <button class="btn" id="b2" onclick="openGame('bike')">體驗騎行</button>
            </div>
            <div class="task-item">
                <div class="task-info">
                    <h4>3. 電器節能解謎</h4>
                    <p>手動關閉教室內浪費電力的設備</p>
                </div>
                <button class="btn" id="b3" onclick="openGame('game')">進入解謎</button>
            </div>
            <div class="task-item">
                <div class="task-info">
                    <h4>4. Big Day 劇展簽到</h4>
                    <p>選擇你的個人綠色承諾並簽到</p>
                </div>
                <button class="btn" id="b4" onclick="openGame('drama')">承諾簽到</button>
            </div>
        </div>
    </div>

    <button class="btn btn-submit" onclick="showFinalQR()">
        <i class="fa-solid fa-qrcode"></i> 確認提交，領取碳幣！
    </button>
</div>

<div class="modal-overlay" id="modalQuiz">
    <div class="modal-card">
        <h3>❓ 晨間環保隨堂考</h3>
        <p>離開教室放學時，最正確的省電行為是什麼？</p>
        <button class="quiz-opt" onclick="answerQuiz(true)">A. 關閉所有電燈與空調電源</button>
        <button class="quiz-opt" onclick="answerQuiz(false)">B. 電腦保持開機方便明天使用</button>
        <button class="quiz-opt" onclick="answerQuiz(false)">C. 空調開著讓教室保持涼爽</button>
    </div>
</div>

<div class="modal-overlay" id="modalBike">
    <div class="modal-card">
        <h3>🚴 動能發電中...</h3>
        <p>請連續點擊按鈕 5 次，將電池充滿電！</p>
        <div class="battery-bar-bg">
            <div class="battery-bar-fill" id="bikeBar"></div>
        </div>
        <button class="btn" style="width:100%; font-size:1.1rem;" onclick="pedalBike()">⚡ 踩踏發電！</button>
    </div>
</div>

<div class="modal-overlay" id="modalGame">
    <div class="modal-card">
        <h3>🔌 找出待機高耗電設備</h3>
        <p>點擊將教室內 3 個忘記關閉的電器關閉：</p>
        <div class="puzzle-grid">
            <div class="puzzle-item" id="p1" onclick="toggleDevice(1)"><i class="fa-solid fa-lightbulb"></i>未關電燈</div>
            <div class="puzzle-item" id="p2" onclick="toggleDevice(2)"><i class="fa-solid fa-desktop"></i>閒置螢幕</div>
            <div class="puzzle-item" id="p3" onclick="toggleDevice(3)"><i class="fa-solid fa-snowflake"></i>過冷空調</div>
        </div>
        <button class="btn" id="btnPuzzleFinish" style="width:100%" disabled onclick="finishPuzzle()">完成清理</button>
    </div>
</div>

<div class="modal-overlay" id="modalDrama">
    <div class="modal-card">
        <h3>🎭 簽到並許下綠色承諾</h3>
        <p>選擇一項你願意在校園發起的減碳行動：</p>
        <button class="quiz-opt" onclick="signDrama('🥤 自備環保杯與餐具')">🥤 自備環保杯與餐具</button>
        <button class="quiz-opt" onclick="signDrama('🚶 優先走樓梯不搭電梯')">🚶 優先走樓梯不搭電梯</button>
        <button class="quiz-opt" onclick="signDrama('💡 離開教室隨手關燈')">💡 離開教室隨手關燈</button>
    </div>
</div>

<div class="modal-overlay" id="qrModal">
    <div class="modal-card">
        <h3>🎉 獎勵發放成功</h3>
        <p id="modalCoinText" style="color:var(--bg-green); font-weight:700;">+0.0 $CARBON</p>
        <div id="qrcode"></div>
        <p style="font-size: 0.8rem; color: #7f8c8d; font-weight: normal; margin-bottom: 15px;">
            請用 Glide App 掃描此二維碼領取碳幣！
        </p>
        <button class="btn" style="width:100%; background:#7f8c8d;" onclick="closeModal('qrModal')">關閉</button>
    </div>
</div>

<script>
    let stamps = 0, coins = 0, kwh = 0;
    const taskState = { quiz: false, bike: false, game: false, drama: false };
    
    // 單車連擊計數
    let bikeClicks = 0;
    // 解謎開關狀態
    const puzzleOff = [false, false, false];

    function openGame(type) {
        if (taskState[type]) return;
        if (type === 'quiz') document.getElementById("modalQuiz").style.display = "flex";
        if (type === 'bike') {
            bikeClicks = 0;
            document.getElementById("bikeBar").style.width = "0%";
            document.getElementById("modalBike").style.display = "flex";
        }
        if (type === 'game') document.getElementById("modalGame").style.display = "flex";
        if (type === 'drama') document.getElementById("modalDrama").style.display = "flex";
    }

    function closeModal(id) {
        document.getElementById(id).style.display = "none";
    }

    // 1. 問答邏輯
    function answerQuiz(isCorrect) {
        closeModal("modalQuiz");
        if (isCorrect) {
            alert("🎯 答對了！為班級與個人獲得 15 碳幣！");
            completeTask('quiz', 15, 0.005, 1);
        } else {
            alert("❌ 答錯囉，請再試一次！");
        }
    }

    // 2. 單車踩踏邏輯
    function pedalBike() {
        bikeClicks++;
        const pct = Math.min(100, bikeClicks * 20);
        document.getElementById("bikeBar").style.width = pct + "%";
        if (bikeClicks >= 5) {
            setTimeout(() => {
                closeModal("modalBike");
                alert("⚡ 充能成功！成功回收動能並賺取 25 碳幣！");
                completeTask('bike', 25, 0.012, 2);
            }, 200);
        }
    }

    // 3. 解謎邏輯
    function toggleDevice(idx) {
        puzzleOff[idx - 1] = !puzzleOff[idx - 1];
        const el = document.getElementById(`p${idx}`);
        if (puzzleOff[idx - 1]) {
            el.classList.add("off");
        } else {
            el.classList.remove("off");
        }

        const allDone = puzzleOff.every(v => v === true);
        document.getElementById("btnPuzzleFinish").disabled = !allDone;
    }

    function finishPuzzle() {
        closeModal("modalGame");
        alert("🌱 完美清理浪費能源設！獲得 10 碳幣！");
        completeTask('game', 10, 0.003, 3);
    }

    // 4. 劇展簽到邏輯
    function signDrama(pledgeText) {
        closeModal("modalDrama");
        alert(`感謝承諾：[${pledgeText}]，已為您成功簽到獲得 20 碳幣！`);
        completeTask('drama', 20, 0.008, 4);
    }

    // 通用任務完成結算
    function completeTask(type, coinReward, kwhReward, idx) {
        taskState[type] = true;
        stamps++;
        coins += coinReward;
        kwh += kwhReward;

        document.getElementById("stampVal").innerText = `${stamps} / 4`;
        document.getElementById("coinVal").innerText = `+${coins.toFixed(1)}`;
        document.getElementById("carbonVal").innerText = kwh.toFixed(2);

        const box = document.getElementById(`s${idx}`);
        if (box) {
            box.classList.add("active");
            box.querySelector("i").className = "fa-solid fa-circle-check";
        }

        const btn = document.getElementById(`b${idx}`);
        if (btn) {
            btn.disabled = true;
            btn.innerText = "已完成 ✓";
        }
    }

    // 產出二維碼
    function showFinalQR() {
        if (coins === 0) {
            alert("請先完成上方活動任務，累積印章與碳幣喔！");
            return;
        }

        const sessionId = "ECO-" + Date.now() + "-" + Math.floor(Math.random() * 1000);

        const sessionData = {
            "bike_id": "ECO-WARRIORS",
            "session_id": sessionId,
            "duration_sec": stamps * 60,
            "kwh_saved": parseFloat(kwh.toFixed(4)),
            "coins": parseFloat(coins.toFixed(1))
        };

        const jsonString = JSON.stringify(sessionData);

        const qrContainer = document.getElementById("qrcode");
        qrContainer.innerHTML = "";

        new QRCode(qrContainer, {
            text: jsonString,
            width: 180,
            height: 180,
            colorDark: "#2c3e50",
            colorLight: "#ffffff",
            correctLevel: QRCode.CorrectLevel.H
        });

        document.getElementById("modalCoinText").innerText = `+${coins.toFixed(1)} $CARBON`;
        document.getElementById("qrModal").style.display = "flex";
    }
</script>

</body>
</html>

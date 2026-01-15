<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8" />
    <title>E-ink Clock Simulation</title>
    <meta name="viewport" content="width=device-width,initial-scale=1" />
    <style>
        html, body { height:100%; margin:0; background:#000; }
        body { color:#fff; font-family:"Hiragino Sans","Meiryo","Noto Sans JP",sans-serif;
               display:flex; justify-content:center; align-items:center; overflow:hidden; }

        /* コンテナ（原寸1872×1404をスケール） */
        #container { width:100%; height:100%; display:flex; justify-content:center; align-items:center; box-sizing:border-box; overflow:auto; }
    #display {
        width: 1872px;
        height: 1404px;
        border: 5px solid #fff;
        position: relative;
        padding: 30px 80px 80px 80px; /* 上の余白を80→40に縮小 */
        box-sizing: border-box;
        text-align: center;
        transform-origin: top center;
        background: #000;
    }

    #date { font-size:170px; margin-top:0; } /* さらに詰めたい場合は margin-top を負値にします */

        /* ヘッダ */
        #date { font-size:170px; margin-top:0; }
        hr { border:2px solid #fff; width:90%; margin:20px auto; }

        /* 時計 */
/* ...existing code... */
        #time {
            font-size: 360px;
            
            margin-top: -10px;         /* ここを負値にして上に移動（値は調整可） */
            display: inline-block;
            transform: translateX(-40px);
     }
/* ...existing code... */
        /* time と天気の間のライン */
        .time-sep {
            width: 88%;
            height: 3px;
            background: #fff;
            border: none;
            margin: -20px auto 68px; /* 上下の間隔を調整 */
            opacity: 0.95;
        }

    /* 天気エリア（下部：左に現在、右に明日） */
    .weather-area {
        position:absolute;
        bottom:0px;          /* 下マージンを狭くした（120 -> 80） */
        left:0px;            /* 左余白を縮める */
        right: 150px;           /* 右余白を縮める */
        display:flex;
        justify-content:space-between;
        align-items:center;
        gap:24px;             /* カード間の横マージンを狭く（40 -> 24） */
    }

    .weather-card { display:flex; align-items:center; gap:24px; } /* カード内のアイコンとテキストの隙間を縮小 */
    /* フォント（テキスト）だけ左に寄せる */
/* ラベル（now / tomorrow）のみ左に寄せる（数値はオフセットしない） */
    .weather-card .info {
        text-align: left;
        margin-left: 0; /* ここは 0 にしておく */
    }
    .weather-card .info .label {
        display: inline-block;
        transform: translateX(-140px); /* ラベルだけ左に移動。微調整はこの値を変更 */
    }
    #icon_current, #icon_tomorrow {
        width:400px; height:400px; object-fit:contain; display:block;
    }

    /* 情報ブロック（現在/明日 を同じ書式に） — フォントサイズを調整 */
    .info { text-align:left; }
    .info .label { font-size:100px; margin-bottom:6px; }    /* ラベル（今 / 明日） */
    .info .main  { font-size:160px; line-height:1; text-align: right;}      /* メイン数値（気温） */
    .info .main .unit { font-size:100px; margin-left:8px; text-align: right; } /* 単位 */
    .info .sub   { margin-top:0px; font-size:160px; display: flex;justify-content: space-between; /* 両端に広げる */align-items: baseline;}      /* サブ行（湿度 / 最低） */
    .info .sub .sub-unit { font-size:100px; margin-left:8px; text-align: right; } /* サブ単位 */
/* ...existing code... */

        @media (max-width:480px) { 
            #display { padding:24px; } }
    </style>
</head>
<body>

<div id="container">
    <div id="display">
        <div id="date">2026.01.15 (木)</div>
        <hr>
        <div id="time">17:41:00</div>
        <hr class="time-sep">
        <div class="weather-area">
            <!-- 現在の天気（左） -->
            <div class="weather-card weather-current">
                <img id="icon_current" src="" alt="現在の天気">
                <div class="info">
                    <div class="label">現在</div>
                    <div class="main"><span id="cur_temp">--</span><span class="unit">°C</span></div>
                    <div class="sub"><span id="cur_hum">--</span><span class="sub-unit">%</span></div>
                </div>
            </div>

            <!-- 明日の天気（右）: 現在と同じ上下表示（最高 / 最低） -->
            <div class="weather-card weather-tomorrow">
                <img id="icon_tomorrow" src="" alt="明日の天気">
                <div class="info">
                    <div class="label">明日</div>
                    <div class="main"><span class="unit">↑</span><span id="tom_max">--</span><span class="unit">°C</span></div>
                    <div class="sub"><span class="sub-unit">↓</span><span id="tom_min">--</span><span class="sub-unit">°C</span></div>
                </div>
            </div>
        </div>
    </div>
</div>

<script>
    const DESIGN_W = 1872, DESIGN_H = 1404;
    function fitDisplay(){
        const vw = window.innerWidth, vh = window.innerHeight;
        const scale = Math.min(vw/DESIGN_W, vh/DESIGN_H, 1);
        const display = document.getElementById('display');
        display.style.transform = `scale(${scale})`;
        document.getElementById('container').style.height = `${Math.ceil(DESIGN_H*scale)}px`;
    }
    window.addEventListener('resize', fitDisplay);
    window.addEventListener('orientationchange', fitDisplay);

    // 時計更新
    function updateClock(){
        const now = new Date();
        const weekdays = ["日","月","火","水","木","金","土"];
        const dateStr = `${now.getFullYear()}.${String(now.getMonth()+1).padStart(2,'0')}.${String(now.getDate()).padStart(2,'0')} (${weekdays[now.getDay()]})`;
        document.getElementById('date').innerText = dateStr;
        document.getElementById('time').innerText = now.toLocaleTimeString('ja-JP',{hour12:false});
    }
    setInterval(updateClock,1000); updateClock();

    // --- 天気取得（current + forecast を使って明日の最高/最低を算出） ---
    // 注意: クライアント実行だと API キーがブラウザに露出します。公開環境ではサーバー経由を推奨。
    const OWM_KEY = '819db8f4ea23c46e0d7c315ee6eac326'; // ← ここをあなたの API キーに置き換えてください
    const LAT = 36.3658, LON = 140.4714; // 茨城（例: 水戸）

    function owmIconUrl(code){ return `https://openweathermap.org/img/wn/${code}@2x.png`; }

// --- 天気取得（weather.tsukumijima.net 版） ---
// 茨城県（水戸）の地点コードは "080010"
const CITY_CODE = '080010'; 
const API_URL = `https://weather.tsukumijima.net/api/forecast/city/${CITY_CODE}`;

async function fetchWeatherClient() {
    const OWM_KEY = '819db8f4ea23c46e0d7c315ee6eac326'; // あなたのAPIキー
    const LAT = 36.3658, LON = 140.4714; // 茨城町付近
    const CITY_CODE = '080010'; // livedoor天気用の水戸コード

    try {
        // 1. 【現在の気温・湿度】を OWM から取得
        const curUrl = `https://api.openweathermap.org/data/2.5/weather?lat=${LAT}&lon=${LON}&appid=${OWM_KEY}&units=metric&lang=ja`;
        const rCur = await fetch(curUrl);
        if (rCur.ok) {
            const curJson = await rCur.json();
            document.getElementById('cur_temp').innerText = Math.round(curJson.main.temp);
            document.getElementById('cur_hum').innerText = Math.round(curJson.main.humidity);
            // アイコンは livedoor 側で統一感出すために、ここでは更新しなくてもOK
        }

        // 2. 【明日の予報】を tsukumijima API から取得
        const tsukuUrl = `https://weather.tsukumijima.net/api/forecast/city/${CITY_CODE}`;
        const rTsuku = await fetch(tsukuUrl);
        if (rTsuku.ok) {
            const data = await rTsuku.json();
            
            // 現在の天気アイコン（今日の予報アイコンを流用）
            document.getElementById('icon_current').src = data.forecasts[0].image.url;

            // 明日のデータ
            const tomorrow = data.forecasts[1];
            if (tomorrow) {
                document.getElementById('icon_tomorrow').src = tomorrow.image.url;
                document.getElementById('tom_max').innerText = tomorrow.temperature.max.celsius || '--';
                document.getElementById('tom_min').innerText = tomorrow.temperature.min.celsius || '--';
            }
        }
    } catch (e) {
        console.error('天気取得エラー:', e);
    }
}

    window.addEventListener('load', ()=>{
        setTimeout(fitDisplay,20);
        fetchWeatherClient();
        setInterval(fetchWeatherClient, 10 * 60 * 1000);
    });
</script>

</body>
</html>

[index.html](https://github.com/user-attachments/files/31486675/index.html)
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>生活習慣病リスク推移シミュレーター / Lifestyle Disease Risk Simulator</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        body { font-family: sans-serif; max-width: 800px; margin: 20px auto; padding: 20px; color: #333; }
        
        .lang-switch { text-align: right; margin-bottom: 15px; }
        .lang-btn { background-color: #6c757d; color: white; border: none; padding: 6px 12px; font-size: 14px; cursor: pointer; border-radius: 4px; }
        .lang-btn.active { background-color: #007bff; font-weight: bold; }

        .info-box { background-color: #eef7ff; border: 1px solid #b6d4fe; border-radius: 6px; padding: 15px 20px; margin-bottom: 25px; line-height: 1.6; }
        .info-box h3 { margin-top: 0; margin-bottom: 10px; color: #0056b3; font-size: 1.2em; }
        .info-box p { margin: 0 0 8px 0; font-size: 0.95em; }
        .info-box ul { margin: 0; padding-left: 20px; font-size: 0.9em; }

        .form-group { margin-bottom: 15px; }
        label { display: block; font-weight: bold; margin-bottom: 5px; }
        input, select { width: 100%; padding: 8px; box-sizing: border-box; }
        .bmi-display { font-size: 0.9em; color: #0056b3; font-weight: bold; margin-top: 5px; }
        .section-title { font-size: 1.1em; font-weight: bold; border-bottom: 2px solid #007bff; padding-bottom: 5px; margin-top: 25px; margin-bottom: 15px; color: #007bff; }
        
        .submit-btn { background-color: #007bff; color: white; border: none; padding: 12px 20px; font-size: 16px; cursor: pointer; border-radius: 5px; margin-top: 15px; width: 100%; font-weight: bold; }
        .submit-btn:hover { background-color: #0056b3; }
        .result-container { margin-top: 30px; display: none; }
        
        .advice-box { background-color: #f8f9fa; border-left: 5px solid #28a745; padding: 15px; margin-top: 20px; border-radius: 4px; }
        .advice-box h4 { margin-top: 0; color: #28a745; margin-bottom: 10px; }
        .advice-box ul { margin: 0; padding-left: 20px; }
        .advice-box li { margin-bottom: 8px; line-height: 1.4; }
        canvas { margin-top: 20px; }
    </style>
</head>
<body>

    <div class="lang-switch">
        <button type="button" class="lang-btn active" id="btn-ja" onclick="setLanguage('ja')">日本語</button>
        <button type="button" class="lang-btn" id="btn-en" onclick="setLanguage('en')">English</button>
    </div>

    <h2 id="main-title">生活習慣病リスク推移シミュレーター</h2>

    <div class="info-box">
        <h3 id="info-title">生活習慣病とは？</h3>
        <p id="info-p1">食習慣、運動習慣、休養、喫煙、飲酒などの<b>日常の生活習慣が、その発症や進行に深く関与している病気群</b>のことです。</p>
        <p id="info-p2">初期症状がほとんどないまま静かに進行するのが特徴で、放置すると心筋梗塞や脳卒中などの重篤な病気につながる恐れがあります。</p>
        <ul id="info-list">
            <li><b>代表的な疾患</b>: 糖尿病、高血圧症、脂質異常症、肥満症、痛風など</li>
            <li><b>主な要因</b>: 偏った食事（糖質・塩分・脂質過多）、運動不足、ストレス、喫煙、過度の飲酒</li>
        </ul>
    </div>

    <form id="riskForm">
        <!-- 基本データ -->
        <div class="section-title" id="sec-base">基本データ</div>
        <div class="form-group">
            <label for="age" id="lbl-age">年齢</label>
            <input type="number" id="age" value="40" required>
        </div>
        <div class="form-group">
            <label for="height" id="lbl-height">身長 (cm)</label>
            <input type="number" id="height" value="170" step="0.1" oninput="calculateBMI()" required>
        </div>
        <div class="form-group">
            <label for="weight" id="lbl-weight">体重 (kg)</label>
            <input type="number" id="weight" value="65" step="0.1" oninput="calculateBMI()" required>
        </div>
        <div class="bmi-display" id="bmiResult">BMI: 22.5</div>

        <!-- 嗜好品 -->
        <div class="section-title" id="sec-lifestyle">嗜好品</div>
        <div class="form-group">
            <label for="alcoholFreq" id="lbl-alcFreq">飲酒の頻度</label>
            <select id="alcoholFreq"></select>
        </div>
        <div class="form-group">
            <label for="alcoholAmount" id="lbl-alcAmt">1回の飲酒量（目安）</label>
            <select id="alcoholAmount"></select>
        </div>
        <div class="form-group">
            <label for="caffeine" id="lbl-caffeine">カフェインの摂取量</label>
            <select id="caffeine"></select>
        </div>
        <div class="form-group">
            <label for="smoking" id="lbl-smoking">喫煙習慣</label>
            <select id="smoking"></select>
        </div>

        <!-- 食生活 -->
        <div class="section-title" id="sec-diet">食生活</div>
        <div class="form-group">
            <label for="dietCarb" id="lbl-carb">糖質の摂取傾向</label>
            <select id="dietCarb"></select>
        </div>
        <div class="form-group">
            <label for="dietFat" id="lbl-fat">油（脂質）の摂取傾向</label>
            <select id="dietFat"></select>
        </div>
        <div class="form-group">
            <label for="dietSalt" id="lbl-salt">塩分の味付け傾向</label>
            <select id="dietSalt"></select>
        </div>

        <!-- 運動習慣 -->
        <div class="section-title" id="sec-ex">運動習慣</div>
        <div class="form-group">
            <label for="exFreq" id="lbl-exFreq">1. 運動の頻度</label>
            <select id="exFreq"></select>
        </div>
        <div class="form-group">
            <label for="exType" id="lbl-exType">2. 運動の内容</label>
            <select id="exType"></select>
        </div>
        <div class="form-group">
            <label for="exTime" id="lbl-exTime">3. 1回あたりの運動時間</label>
            <select id="exTime"></select>
        </div>

        <button type="button" class="submit-btn" id="btn-submit" onclick="calculateRisk()">リスク推移を計測する</button>
    </form>

    <div class="result-container" id="resultContainer">
        <h3 id="res-title">将来のリスク推移予測</h3>
        <canvas id="riskChart"></canvas>

        <div class="advice-box">
            <h4 id="adv-title">おすすめの改善アクション</h4>
            <ul id="adviceList"></ul>
        </div>
    </div>

    <script>
        let currentLang = 'ja';
        let currentBMI = 22.5;
        let chartInstance = null;

        const i18n = {
            ja: {
                mainTitle: "生活習慣病リスク推移シミュレーター",
                infoTitle: "生活習慣病とは？",
                infoP1: "食習慣、運動習慣、休養、喫煙、飲酒などの<b>日常の生活習慣が、その発症や進行に深く関与している病気群</b>のことです。",
                infoP2: "初期症状がほとんどないまま静かに進行するのが特徴で、放置すると心筋梗塞や脳卒中などの重篤な病気につながる恐れがあります。",
                infoList: "<li><b>代表的な疾患</b>: 糖尿病、高血圧症、脂質異常症、肥満症、痛風など</li><li><b>主な要因</b>: 偏った食事（糖質・塩分・脂質過多）、運動不足、ストレス、喫煙、過度の飲酒</li>",
                secBase: "基本データ",
                lblAge: "年齢",
                lblHeight: "身長 (cm)",
                lblWeight: "体重 (kg)",
                secLifestyle: "嗜好品",
                lblAlcFreq: "飲酒の頻度",
                lblAlcAmt: "1回の飲酒量（目安）",
                lblCaffeine: "カフェインの摂取量",
                lblSmoking: "喫煙習慣",
                secDiet: "食生活",
                lblCarb: "糖質の摂取傾向",
                lblFat: "油（脂質）の摂取傾向",
                lblSalt: "塩分の味付け傾向",
                secEx: "運動習慣",
                lblExFreq: "1. 運動の頻度",
                lblExType: "2. 運動の内容",
                lblExTime: "3. 1回あたりの運動時間",
                btnSubmit: "リスク推移を計測する",
                resTitle: "将来のリスク推移予測",
                advTitle: "おすすめの改善アクション",
                chartY: "発症リスクスコア (%)",
                chartLabels: ['現在', '5年後', '10年後'],
                labelCurrentTrend: '現状の生活を続けた場合',
                labelImprovedTrend: '提示された改善案を実行した場合',
                optAlcFreq: [
                    { v: 0, t: "全くしない" }, { v: 1, t: "1年に2〜3回" }, { v: 2, t: "1か月に1回" }, { v: 3, t: "週1回" }, { v: 5, t: "ほぼ毎晩", s: true }
                ],
                optAlcAmt: [
                    { v: 1, t: "グラス1杯程度（ビール小瓶、ワイン1杯など）" },
                    { v: 3, t: "2〜3杯（中ジョッキ2杯、日本酒2合など）", s: true },
                    { v: 6, t: "5杯以上（しっかり飲む・深酒）" }
                ],
                optCaffeine: [
                    { v: 1, t: "ほぼ摂らない" },
                    { v: 2, t: "1日1〜2杯（コーヒー・緑茶・紅茶など）", s: true },
                    { v: 3, t: "1日3〜4杯（コーヒー中心に日常的に摂取）" },
                    { v: 5, t: "1日5杯以上 / エナジードリンクを常用" }
                ],
                optSmoking: [
                    { v: 0, t: "吸わない" }, { v: 3, t: "以前吸っていたがやめた", s: true }, { v: 7, t: "時々吸う" }, { v: 10, t: "毎日吸う" }
                ],
                optCarb: [
                    { v: 1, t: "控えめ（主食の量を抑える、甘いものを避ける）" },
                    { v: 3, t: "普通（毎食ご飯やパンを適量食べる）" },
                    { v: 5, t: "多め（大盛りご飯・麺類単品・清涼飲料水やジュース・スイーツを頻繁に摂る）", s: true }
                ],
                optFat: [
                    { v: 1, t: "控えめ（蒸し物・煮物中心、脂身を避ける）" },
                    { v: 3, t: "普通（炒め物や揚げ物を適度にとる）" },
                    { v: 5, t: "多め（揚げ物・肉の脂身・マヨネーズ・ラーメン等を頻繁に食べる）", s: true }
                ],
                optSalt: [
                    { v: 1, t: "薄味（出汁や素材の味中心、調味料は控えめ）" },
                    { v: 3, t: "普通（標準的な家庭料理の味付け）" },
                    { v: 5, t: "濃いめ（醤油やソースを多くかける、麺類の汁を飲み干す、漬物・加工食品が多い）", s: true }
                ],
                optExFreq: [
                    { v: 1, t: "ほぼ毎日" }, { v: 2, t: "週2〜3回" }, { v: 3, t: "週1回程度" }, { v: 5, t: "ほとんど運動しない", s: true }
                ],
                optExType: [
                    { v: 1, t: "軽め（散歩・軽いストレッチ・家事での移動）" },
                    { v: 2, t: "中程度（ウォーキング・軽いジョギング・自転車）", s: true },
                    { v: 3, t: "ハード（息が上がるランニング・筋トレ・スポーツ競技）" }
                ],
                optExTime: [
                    { v: 5, t: "15分未満", s: true }, { v: 3, t: "15分〜30分程度" }, { v: 1, t: "30分以上" }
                ]
            },
            en: {
                mainTitle: "Lifestyle Disease Risk Simulator",
                infoTitle: "What are Lifestyle-related Diseases?",
                infoP1: "These are medical conditions deeply related to <b>daily habits such as diet, exercise, rest, smoking, and alcohol intake</b>.",
                infoP2: "They often progress silently without early symptoms, potentially leading to severe conditions like heart attack or stroke if left untreated.",
                infoList: "<li><b>Common Diseases</b>: Diabetes, Hypertension, Dyslipidemia, Obesity, Gout, etc.</li><li><b>Main Causes</b>: Unbalanced diet (high carb/fat/salt), lack of exercise, stress, smoking, excessive drinking</li>",
                secBase: "Basic Data",
                lblAge: "Age",
                lblHeight: "Height (cm)",
                lblWeight: "Weight (kg)",
                secLifestyle: "Lifestyle Habits",
                lblAlcFreq: "Drinking Frequency",
                lblAlcAmt: "Amount per Occasion (Est.)",
                lblCaffeine: "Caffeine Intake",
                lblSmoking: "Smoking Habit",
                secDiet: "Dietary Habits",
                lblCarb: "Carbohydrate / Sugar Intake",
                lblFat: "Fat / Oil Intake",
                lblSalt: "Salt Preference",
                secEx: "Exercise Habits",
                lblExFreq: "1. Exercise Frequency",
                lblExType: "2. Type of Exercise",
                lblExTime: "3. Duration per Session",
                btnSubmit: "Calculate Future Risk",
                resTitle: "Future Risk Forecast",
                advTitle: "Recommended Action Plan",
                chartY: "Disease Risk Score (%)",
                chartLabels: ['Current', 'In 5 Years', 'In 10 Years'],
                labelCurrentTrend: 'If current lifestyle continues',
                labelImprovedTrend: 'If recommended actions are taken',
                optAlcFreq: [
                    { v: 0, t: "Never" }, { v: 1, t: "2-3 times a year" }, { v: 2, t: "Once a month" }, { v: 3, t: "Once a week" }, { v: 5, t: "Almost every night", s: true }
                ],
                optAlcAmt: [
                    { v: 1, t: "1 glass (Small beer, 1 glass of wine)" },
                    { v: 3, t: "2-3 glasses (2 medium beer mugs, etc.)", s: true },
                    { v: 6, t: "5+ glasses (Heavy drinking)" }
                ],
                optCaffeine: [
                    { v: 1, t: "Rarely / None" },
                    { v: 2, t: "1-2 cups/day (Coffee, green tea, etc.)", s: true },
                    { v: 3, t: "3-4 cups/day (Regular intake)" },
                    { v: 5, t: "5+ cups/day or Frequent Energy Drinks" }
                ],
                optSmoking: [
                    { v: 0, t: "Non-smoker" }, { v: 3, t: "Former smoker", s: true }, { v: 7, t: "Occasional smoker" }, { v: 10, t: "Daily smoker" }
                ],
                optCarb: [
                    { v: 1, t: "Low (Control staple foods, avoid sweets)" },
                    { v: 3, t: "Moderate (Standard rice/bread per meal)" },
                    { v: 5, t: "High (Frequent large portions, sugary drinks, sweets)", s: true }
                ],
                optFat: [
                    { v: 1, t: "Low (Steamed/boiled, avoid fatty meat)" },
                    { v: 3, t: "Moderate (Stir-fried/fried food in moderation)" },
                    { v: 5, t: "High (Frequent fried food, fatty meat, mayonnaise)", s: true }
                ],
                optSalt: [
                    { v: 1, t: "Light (Focus on natural flavor, low seasoning)" },
                    { v: 3, t: "Standard (Average home cooking)" },
                    { v: 5, t: "Salty (Heavy sauce/soy sauce, finish ramen soup)", s: true }
                ],
                optExFreq: [
                    { v: 1, t: "Almost every day" }, { v: 2, t: "2-3 times a week" }, { v: 3, t: "Once a week" }, { v: 5, t: "Rarely/Never", s: true }
                ],
                optExType: [
                    { v: 1, t: "Light (Walking, stretching, chores)" },
                    { v: 2, t: "Moderate (Brisk walking, light jogging, cycling)", s: true },
                    { v: 3, t: "Vigorous (Running, weight training, sports)" }
                ],
                optExTime: [
                    { v: 5, t: "Under 15 mins", s: true }, { v: 3, t: "15-30 mins" }, { v: 1, t: "30+ mins" }
                ]
            }
        };

        function setLanguage(lang) {
            currentLang = lang;
            document.getElementById('btn-ja').classList.toggle('active', lang === 'ja');
            document.getElementById('btn-en').classList.toggle('active', lang === 'en');
            
            const t = i18n[lang];
            
            document.getElementById('main-title').innerText = t.mainTitle;
            document.getElementById('info-title').innerText = t.infoTitle;
            document.getElementById('info-p1').innerHTML = t.infoP1;
            document.getElementById('info-p2').innerText = t.infoP2;
            document.getElementById('info-list').innerHTML = t.infoList;

            document.getElementById('sec-base').innerText = t.secBase;
            document.getElementById('lbl-age').innerText = t.lblAge;
            document.getElementById('lbl-height').innerText = t.lblHeight;
            document.getElementById('lbl-weight').innerText = t.lblWeight;

            document.getElementById('sec-lifestyle').innerText = t.secLifestyle;
            document.getElementById('lbl-alcFreq').innerText = t.lblAlcFreq;
            document.getElementById('lbl-alcAmt').innerText = t.lblAlcAmt;
            document.getElementById('lbl-caffeine').innerText = t.lblCaffeine;
            document.getElementById('lbl-smoking').innerText = t.lblSmoking;

            document.getElementById('sec-diet').innerText = t.secDiet;
            document.getElementById('lbl-carb').innerText = t.lblCarb;
            document.getElementById('lbl-fat').innerText = t.lblFat;
            document.getElementById('lbl-salt').innerText = t.lblSalt;

            document.getElementById('sec-ex').innerText = t.secEx;
            document.getElementById('lbl-exFreq').innerText = t.lblExFreq;
            document.getElementById('lbl-exType').innerText = t.lblExType;
            document.getElementById('lbl-exTime').innerText = t.lblExTime;

            document.getElementById('btn-submit').innerText = t.btnSubmit;
            document.getElementById('res-title').innerText = t.resTitle;
            document.getElementById('adv-title').innerText = t.advTitle;

            populateSelect('alcoholFreq', t.optAlcFreq);
            populateSelect('alcoholAmount', t.optAlcAmt);
            populateSelect('caffeine', t.optCaffeine);
            populateSelect('smoking', t.optSmoking);
            populateSelect('dietCarb', t.optCarb);
            populateSelect('dietFat', t.optFat);
            populateSelect('dietSalt', t.optSalt);
            populateSelect('exFreq', t.optExFreq);
            populateSelect('exType', t.optExType);
            populateSelect('exTime', t.optExTime);

            calculateBMI();
            
            if (document.getElementById('resultContainer').style.display === 'block') {
                calculateRisk();
            }
        }

        function populateSelect(id, options) {
            const select = document.getElementById(id);
            const currentVal = select.value;
            select.innerHTML = '';
            options.forEach(opt => {
                const el = document.createElement('option');
                el.value = opt.v;
                el.textContent = opt.t;
                if (currentVal ? currentVal == opt.v : opt.s) {
                    el.selected = true;
                }
                select.appendChild(el);
            });
        }

        function calculateBMI() {
            const h = parseFloat(document.getElementById('height').value) / 100;
            const w = parseFloat(document.getElementById('weight').value);
            
            if (h > 0 && w > 0) {
                currentBMI = (w / (h * h)).toFixed(1);
                document.getElementById('bmiResult').innerText = `BMI: ${currentBMI}`;
            } else {
                document.getElementById('bmiResult').innerText = 'BMI: --';
            }
        }

        function calculateRisk() {
            const age = parseInt(document.getElementById('age').value);
            const alcFreq = parseInt(document.getElementById('alcoholFreq').value);
            const alcAmt = parseInt(document.getElementById('alcoholAmount').value);
            const caffeine = parseInt(document.getElementById('caffeine').value);
            const smoking = parseInt(document.getElementById('smoking').value);
            
            const carb = parseInt(document.getElementById('dietCarb').value);
            const fat = parseInt(document.getElementById('dietFat').value);
            const salt = parseInt(document.getElementById('dietSalt').value);
            
            const exFreq = parseInt(document.getElementById('exFreq').value);
            const exType = parseInt(document.getElementById('exType').value);
            const exTime = parseInt(document.getElementById('exTime').value);

            const alcoholRisk = alcFreq > 0 ? (alcFreq * alcAmt * 0.5) : 0;
            const exerciseRisk = (exFreq * exTime) / exType;
            const bmiRisk = Math.max(0, (currentBMI - 22) * 2);
            const caffeineRisk = caffeine >= 5 ? 3 : (caffeine >= 3 ? 1 : 0);

            let baseRisk = (age * 0.3) + bmiRisk + alcoholRisk + caffeineRisk + smoking + (carb * 3) + (fat * 2.5) + (salt * 2.5) + (exerciseRisk * 2);
            baseRisk = Math.max(10, Math.min(Math.round(baseRisk), 95));

            const adviceList = document.getElementById('adviceList');
            adviceList.innerHTML = '';
            let adviceCount = 0;

            if (currentLang === 'ja') {
                if (currentBMI >= 25) {
                    adviceList.innerHTML += `<li><b>適正体重へのコントロール</b>: BMIが${currentBMI}と高めです。現在の体重から3〜5%落とすだけでも大幅にリスクが減少します。</li>`;
                    adviceCount++;
                }
                if (smoking === 10 || smoking === 7) {
                    adviceList.innerHTML += `<li><b>禁煙または節煙</b>: タバコは循環器系疾患のリスクを高めます。段階的な減煙や禁煙外来の利用が非常に効果的です。</li>`;
                    adviceCount++;
                } else if (smoking === 3) {
                    adviceList.innerHTML += `<li><b>禁煙の継続</b>: 過去の禁煙成功は素晴らしい取り組みです！今後も禁煙状態を維持しましょう。</li>`;
                    adviceCount++;
                }
                if (alcFreq >= 3 && alcAmt >= 3) {
                    adviceList.innerHTML += `<li><b>休肝日の設定と節酒</b>: 飲酒頻度と量を抑えることで肝臓と血圧への負担を軽減できます。</li>`;
                    adviceCount++;
                }
                if (caffeine >= 5) {
                    adviceList.innerHTML += `<li><b>カフェイン量のコントロール</b>: 1日5杯以上またはエナジードリンクの多用は睡眠や血圧に影響を与えます。1日コーヒー3〜4杯以下に抑えましょう。</li>`;
                    adviceCount++;
                }
                if (carb >= 5) {
                    adviceList.innerHTML += `<li><b>糖質・甘いもののコントロール</b>: 清涼飲料水や甘いお菓子、ご飯・麺類の重ね食べを控え、血糖値の急上昇を抑えましょう。</li>`;
                    adviceCount++;
                }
                if (fat >= 5) {
                    adviceList.innerHTML += `<li><b>脂質の見直し</b>: 揚げ物や肉の脂身を「蒸し料理」や「魚料理」に置き換えることを意識しましょう。</li>`;
                    adviceCount++;
                }
                if (salt >= 5) {
                    adviceList.innerHTML += `<li><b>減塩の工夫</b>: 汁物の汁を残す、かけ醤油を「つける」に変えるなど、無理のない減塩から始めましょう。</li>`;
                    adviceCount++;
                }
                if (exFreq >= 3 || exTime >= 5) {
                    adviceList.innerHTML += `<li><b>運動の機会を増やす</b>: まずは1日＋10分多く歩くことからスタートしましょう。</li>`;
                    adviceCount++;
                }
                if (adviceCount === 0) {
                    adviceList.innerHTML = `<li><b>素晴らしい生活習慣です！</b> 現状の良好なバランスを維持していきましょう。</li>`;
                }
            } else {
                if (currentBMI >= 25) {
                    adviceList.innerHTML += `<li><b>Weight Management</b>: Your BMI is ${currentBMI}. Losing 3-5% of your weight can significantly reduce risk.</li>`;
                    adviceCount++;
                }
                if (smoking === 10 || smoking === 7) {
                    adviceList.innerHTML += `<li><b>Smoking Cessation</b>: Smoking increases cardiovascular risks. Consider gradual reduction.</li>`;
                    adviceCount++;
                } else if (smoking === 3) {
                    adviceList.innerHTML += `<li><b>Maintain Smoke-Free Status</b>: Great job on quitting! Keep protecting your heart and lungs.</li>`;
                    adviceCount++;
                }
                if (alcFreq >= 3 && alcAmt >= 3) {
                    adviceList.innerHTML += `<li><b>Moderate Alcohol Intake</b>: Set alcohol-free days to reduce liver and blood pressure strain.</li>`;
                    adviceCount++;
                }
                if (caffeine >= 5) {
                    adviceList.innerHTML += `<li><b>Control Caffeine Intake</b>: High caffeine intake affects sleep and blood pressure. Limit to under 400mg (3-4 cups) per day.</li>`;
                    adviceCount++;
                }
                if (carb >= 5) {
                    adviceList.innerHTML += `<li><b>Reduce Sugar Intake</b>: Limit sugary drinks, sweets, and refined carbohydrates to prevent blood sugar spikes.</li>`;
                    adviceCount++;
                }
                if (fat >= 5) {
                    adviceList.innerHTML += `<li><b>Reduce Dietary Fat</b>: Try replacing fried foods with steamed or grilled fish dishes.</li>`;
                    adviceCount++;
                }
                if (salt >= 5) {
                    adviceList.innerHTML += `<li><b>Reduce Sodium</b>: Avoid drinking all noodle soup and lightly season your food.</li>`;
                    adviceCount++;
                }
                if (exFreq >= 3 || exTime >= 5) {
                    adviceList.innerHTML += `<li><b>Increase Physical Activity</b>: Add 10 extra minutes of walking to your daily routine.</li>`;
                    adviceCount++;
                }
                if (adviceCount === 0) {
                    adviceList.innerHTML = `<li><b>Great lifestyle habits!</b> Keep maintaining this healthy balance.</li>`;
                }
            }

            const t = i18n[currentLang];
            const currentTrend = [baseRisk, Math.min(98, baseRisk + 12), Math.min(98, baseRisk + 24)];
            const improvedTrend = [baseRisk, Math.max(5, Math.round(baseRisk * 0.75)), Math.max(5, Math.round(baseRisk * 0.55))];

            document.getElementById('resultContainer').style.display = 'block';

            const ctx = document.getElementById('riskChart').getContext('2d');
            if (chartInstance) chartInstance.destroy();

            chartInstance = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: t.chartLabels,
                    datasets: [
                        {
                            label: t.labelCurrentTrend,
                            data: currentTrend,
                            borderColor: '#dc3545',
                            backgroundColor: '#dc3545',
                            fill: false
                        },
                        {
                            label: t.labelImprovedTrend,
                            data: improvedTrend,
                            borderColor: '#28a745',
                            backgroundColor: '#28a745',
                            fill: false
                        }
                    ]
                },
                options: {
                    scales: {
                        y: {
                            beginAtZero: true,
                            max: 100,
                            title: { display: true, text: t.chartY }
                        }
                    }
                }
            });
        }

        setLanguage('ja');
    </script>
</body>
</html>

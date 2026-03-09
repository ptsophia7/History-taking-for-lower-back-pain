<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>下背痛病史調查表</title>
    <style>
        body { font-family: sans-serif; line-height: 1.6; padding: 20px; background-color: #f4f7f6; }
        .container { max-width: 600px; margin: auto; background: white; padding: 30px; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
        .page { display: none; }
        .active { display: block; }
        h2 { color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 10px; }
        .question-group { margin-bottom: 20px; }
        label { display: block; margin-bottom: 5px; font-weight: bold; }
        .checkbox-group { display: flex; flex-wrap: wrap; gap: 10px; }
        input[type="text"], input[type="number"], textarea { width: 100%; padding: 8px; margin-top: 5px; border: 1px solid #ccc; border-radius: 4px; }
        .btn-group { margin-top: 30px; display: flex; justify-content: space-between; }
        button { padding: 10px 20px; cursor: pointer; border: none; border-radius: 4px; background-color: #3498db; color: white; }
        button:disabled { background-color: #bdc3c7; }
        .progress { font-size: 0.9em; color: #7f8c8d; margin-bottom: 10px; }
    </style>
</head>
<body>

<div class="container">
    <div class="progress" id="progressText">第 1 頁，共 4 頁</div>

    <div class="page active" id="page1">
        <h2>一、 基本健康狀況</h2>
        <div class="question-group">
            <label>1. 慢性病史（可複選）：</label>
            <div class="checkbox-group">
                <label><input type="checkbox" name="chronic" value="糖尿病"> 糖尿病</label>
                <label><input type="checkbox" name="chronic" value="高血壓"> 高血壓</label>
                <label><input type="checkbox" name="chronic" value="高血脂"> 高血脂</label>
            </div>
            <input type="text" placeholder="風濕免疫疾病（如：類風濕性關節炎等）說明">
        </div>
        <div class="question-group">
            <label>2. 手術與外傷：</label>
            <label><input type="checkbox"> 癌症病史</label>
            <input type="text" placeholder="過去手術史（請註明部位）">
            <label style="margin-top:10px;">外傷史：</label>
            <div class="checkbox-group">
                <label><input type="checkbox"> 跌倒</label>
                <label><input type="checkbox"> 骨折</label>
                <label><input type="checkbox"> 車禍</label>
            </div>
            <input type="text" placeholder="受傷位置說明">
        </div>
        <div class="question-group">
            <label>3. 體內植入物（如金屬鋼板、節律器）：</label>
            <label><input type="radio" name="implant" value="no"> 無</label>
            <label><input type="radio" name="implant" value="yes"> 有，位置：</label>
            <input type="text" id="implant_loc">
        </div>
    </div>

    <div class="page" id="page2">
        <h2>二、 關於這次的疼痛發生與特性</h2>
        <div class="question-group">
            <label>1. 發生時間：</label>
            <input type="text" placeholder="這次不舒服多久了？（大約日期）">
            <label><input type="radio" name="origin" value="sudden"> 突然發生（如搬重物、扭到）</label>
            <label><input type="radio" name="origin" value="gradual"> 慢慢出現</label>
        </div>
        <div class="question-group">
            <label>2. 疼痛頻率：</label>
            <label><input type="radio" name="freq" value="inter"> 間歇性（某動作才痛，休息會好）</label>
            <label><input type="radio" name="freq" value="const"> 持續性（整天都痛，休息不見得好）</label>
        </div>
        <div class="question-group">
            <label>3. 具體痛在哪裡？</label>
            <div class="checkbox-group">
                <label><input type="checkbox"> 左側</label>
                <label><input type="checkbox"> 右側</label>
                <label><input type="checkbox"> 下背中心</label>
            </div>
            <label style="margin-top:10px;">會傳導到（可複選）：</label>
            <div class="checkbox-group">
                <label><input type="checkbox"> 屁股</label>
                <label><input type="checkbox"> 大腿</label>
                <label><input type="checkbox"> 小腿</label>
                <label><input type="checkbox"> 腳底/腳背</label>
            </div>
        </div>
        <div class="question-group">
            <label>4. 疼痛程度 (0-10 分)：</label>
            現在幾分：<input type="number" min="0" max="10" style="width: 60px;">
            最痛幾分：<input type="number" min="0" max="10" style="width: 60px;">
        </div>
    </div>

    <div class="page" id="page3">
        <h2>三、 腳的症狀與生活測試</h2>
        <div class="question-group">
            <label>1. 腳會麻或沒力嗎？</label>
            <label><input type="checkbox"> 腳會麻麻、刺刺或鈍鈍的</label>
            <label><input type="checkbox"> 走路易絆倒或腳軟沒力</label>
        </div>
        <div class="question-group">
            <label>2. 哪些活動會加重疼痛？（可複選）</label>
            <div class="checkbox-group">
                <label><input type="checkbox"> 久坐</label>
                <label><input type="checkbox"> 久站</label>
                <label><input type="checkbox"> 躺平</label>
                <label><input type="checkbox"> 彎腰</label>
                <label><input type="checkbox"> 後仰</label>
                <label><input type="checkbox"> 翻身/起身</label>
                <label><input type="checkbox"> 咳嗽/噴嚏</label>
                <label><input type="checkbox"> 上廁所用力</label>
            </div>
        </div>
    </div>

    <div class="page" id="page4">
        <h2>四、 重要警訊與備註</h2>
        <div class="question-group" style="background:#fff5f5; padding:10px; border-radius:5px;">
            <label style="color:#c0392b;">若有以下情況請務必勾選：</label>
            <label><input type="checkbox"> 大小便控制困難（漏尿、尿不出）</label>
            <label><input type="checkbox"> 胯下/會陰部感覺麻木</label>
            <label><input type="checkbox"> 半夜痛醒且換姿勢無效</label>
            <label><input type="checkbox"> 近期不明原因發燒或體重減輕</label>
        </div>
        <div class="question-group">
            <label>其他想對醫師說的話：</label>
            <textarea rows="4"></textarea>
        </div>
    </div>

    <div class="btn-group">
        <button id="prevBtn" onclick="changePage(-1)" disabled>上一頁</button>
        <button id="nextBtn" onclick="changePage(1)">下一頁</button>
    </div>
</div>

<script>
    let currentPage = 1;
    const totalPages = 4;

    function changePage(step) {
        document.getElementById(`page${currentPage}`).classList.remove('active');
        currentPage += step;
        document.getElementById(`page${currentPage}`).classList.add('active');

        // 更新按鈕狀態
        document.getElementById('prevBtn').disabled = (currentPage === 1);
        document.getElementById('nextBtn').innerText = (currentPage === totalPages) ? '提交問卷' : '下一頁';
        document.getElementById('progressText').innerText = `第 ${currentPage} 頁，共 ${totalPages} 頁`;

        if (currentPage > totalPages) {
            alert('感謝您的填寫！請將畫面出示給醫護人員。');
            location.reload();
        }
    }
</script>

</body>
</html>

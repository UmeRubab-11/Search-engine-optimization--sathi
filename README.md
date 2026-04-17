[index1.html](https://github.com/user-attachments/files/26826621/index1.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>SEO Sathi | YouTube Optimization Tool</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: #FDF8EC;
            color: #2C2A24;
            overflow-y: auto;
            height: auto;
            min-height: 100vh;
        }
        .container {
            max-width: 1300px;
            margin: auto;
            padding: 1rem;
        }
        .navbar {
            background: #E8D9C5;
            border-radius: 50px;
            padding: 0.8rem 1.5rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            margin-bottom: 2rem;
            border: 1px solid #D4A373;
        }
        .logo h2 {
            color: #B95C1E;
        }
        .nav-links button {
            background: #F4EADB;
            border: none;
            padding: 8px 18px;
            margin: 0 5px;
            border-radius: 40px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.2s;
            color: #A7581C;
        }
        .nav-links button.active {
            background: #E67E22;
            color: white;
        }
        .page {
            display: none;
        }
        .page.active-page {
            display: block;
        }
        .card {
            background: #FFFCF5;
            border-radius: 1.5rem;
            padding: 1.5rem;
            margin-bottom: 1.5rem;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            border: 1px solid #F0DDB6;
        }
        .input-group {
            margin-bottom: 1rem;
        }
        label {
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 5px;
        }
        input, textarea {
            width: 100%;
            padding: 10px 15px;
            border: 1px solid #EEDDB0;
            border-radius: 1rem;
            background: #FEF9EF;
        }
        button.primary {
            background: #E67E22;
            border: none;
            padding: 10px 20px;
            border-radius: 2rem;
            color: white;
            font-weight: bold;
            cursor: pointer;
            margin-right: 10px;
        }
        button.secondary {
            background: #D9C5A7;
            border: none;
            padding: 10px 20px;
            border-radius: 2rem;
            cursor: pointer;
        }
        .output-box {
            background: #F9F1E2;
            border-radius: 1rem;
            padding: 0.8rem;
            margin-bottom: 1rem;
            border-left: 5px solid #E67E22;
        }
        .flex-between {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .copy-btn {
            background: none;
            border: none;
            color: #E67E22;
            cursor: pointer;
        }
        .score-bar {
            background: #EEDDB0;
            border-radius: 20px;
            height: 12px;
            width: 100%;
            margin: 10px 0;
        }
        .score-fill {
            width: 0%;
            height: 12px;
            background: linear-gradient(90deg, #F39C12, #E67E22);
            border-radius: 20px;
        }
        .viral-chip {
            background: #F5E6D3;
            display: inline-block;
            padding: 5px 12px;
            border-radius: 30px;
            margin: 5px;
            cursor: pointer;
        }
        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1.5rem;
        }
        @media (max-width: 800px) {
            .grid-2 { grid-template-columns: 1fr; }
            .navbar { flex-direction: column; gap: 10px; }
        }
        .toast {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: #2C2A24;
            color: #F9E0B0;
            padding: 8px 20px;
            border-radius: 30px;
            z-index: 999;
        }
        footer {
            text-align: center;
            margin-top: 2rem;
            margin-bottom: 1rem;
            font-size: 0.8rem;
            color: #A77444;
        }
    </style>
</head>
<body>
<div class="container">
    <div class="navbar">
        <div class="logo"><h2><i class="fas fa-chart-line"></i> SEO Sathi 🇵🇰</h2></div>
        <div class="nav-links">
            <button data-page="home">🏠 Home</button>
            <button data-page="generator">✨ Generator</button>
            <button data-page="analytics">📊 Analytics</button>
            <button data-page="tips">💡 Pro Tips</button>
        </div>
    </div>

    <!-- Page 1: Home -->
    <div id="homePage" class="page">
        <div class="card">
            <h2><i class="fas fa-truck"></i> Welcome to SEO Sathi!</h2>
            <p>Rank your YouTube videos like a pro. Auto hashtags, SEO score, viral titles & much more.</p>
            <button class="primary" onclick="switchPage('generator')">Generate Now</button>
        </div>
        <div class="card">
            <h3>Features</h3>
            <ul style="margin-left: 1.5rem;">
                <li>SEO optimized title & description</li>
                <li>Duplicate-free tags & hashtags</li>
                <li>Live YouTube preview</li>
                <li>SEO score from 0 to 100</li>
            </ul>
        </div>
    </div>

    <!-- Page 2: Generator (main tool) -->
    <div id="generatorPage" class="page">
        <div class="card">
            <h3>📝 Video Details</h3>
            <div class="input-group">
                <label><i class="fas fa-heading"></i> Video Title</label>
                <input type="text" id="title" value="Desi Street Food Tour">
                <div id="titleWarning" style="font-size:12px; color:#d97706;"></div>
            </div>
            <div class="input-group">
                <label><i class="fas fa-align-left"></i> Description</label>
                <textarea id="desc" rows="3">In this video we are exploring famous street food of Lahore. Tasty taste and desi vibes.</textarea>
                <div id="descWarning" style="font-size:12px; color:#d97706;"></div>
            </div>
            <div class="input-group">
                <label><i class="fas fa-tags"></i> Keywords (comma separated)</label>
                <input type="text" id="keywords" value="street food, lahore, desi food, pakistan vlog">
            </div>
            <div>
                <button class="primary" id="generateBtn">✨ Generate Metadata</button>
                <button class="secondary" id="resetBtn">🔄 Reset</button>
            </div>
        </div>

        <div class="grid-2">
            <div class="card">
                <h4>✅ Optimized Outputs</h4>
                <div class="output-box"><div class="flex-between"><strong>SEO Title</strong><button class="copy-btn" data-copy="seoTitle">📋 Copy</button></div><div id="seoTitle">—</div></div>
                <div class="output-box"><div class="flex-between"><strong>Meta Description</strong><button class="copy-btn" data-copy="metaDesc">📋 Copy</button></div><div id="metaDesc">—</div></div>
                <div class="output-box"><div class="flex-between"><strong>Tags</strong><button class="copy-btn" data-copy="tags">📋 Copy</button></div><div id="tags">—</div></div>
                <div class="output-box"><div class="flex-between"><strong>Hashtags</strong><button class="copy-btn" data-copy="hashtags">📋 Copy</button></div><div id="hashtags">—</div></div>
            </div>
            <div class="card">
                <h4>📈 SEO Score</h4>
                <div class="score-bar"><div class="score-fill" id="scoreFill"></div></div>
                <p><span id="scoreValue">0</span>/100 - <span id="scoreMsg">Pending</span></p>
                <div id="improvePanel" style="background:#F5E6D3; padding: 10px; border-radius: 1rem; margin-top: 10px;">
                    <strong>💡 Improve SEO</strong><br>
                    <span id="suggestions">Click generate</span>
                </div>
                <h4 style="margin-top: 1rem;">🎬 Live Preview</h4>
                <div style="background:#F7EDDF; padding: 10px; border-radius: 1rem;">
                    <div><strong id="previewTitle">Desi Street Food Tour</strong></div>
                    <div style="font-size:12px;">SEO Sathi • 1K views</div>
                    <div id="previewDesc">In this video we are exploring famous street food of Lahore...</div>
                </div>
            </div>
        </div>
        <div class="card">
            <h4>🔥 Viral Title Suggestions (click to apply)</h4>
            <div id="viralSuggestions"></div>
        </div>
    </div>

    <!-- Page 3: Analytics -->
    <div id="analyticsPage" class="page">
        <div class="card">
            <h3>📊 Keyword Density & Stats</h3>
            <div id="analyticsData">Click "Refresh Analytics" below after generating.</div>
            <button class="primary" id="refreshAnalyticsBtn">🔄 Refresh Analytics</button>
        </div>
    </div>

    <!-- Page 4: Pro Tips -->
    <div id="tipsPage" class="page">
        <div class="card">
            <h3>💡 Pro SEO Tips (English)</h3>
            <ul style="margin-left: 1.5rem;">
                <li>🎯 Keep title under 60 characters.</li>
                <li>📝 First 150 characters of description must include your main keyword.</li>
                <li>#️⃣ Use 3-5 hashtags max.</li>
                <li>🖼️ Create a colorful, high-contrast thumbnail.</li>
                <li>⏱️ Ideal video length: 6-10 minutes.</li>
            </ul>
        </div>
    </div>
    <footer>Made with <i class="fas fa-heart"></i> for creators | UmeRubab</footer>
</div>

<script>
    // DOM elements
    const titleInput = document.getElementById('title');
    const descInput = document.getElementById('desc');
    const keywordsInput = document.getElementById('keywords');
    const generateBtn = document.getElementById('generateBtn');
    const resetBtn = document.getElementById('resetBtn');
    const seoTitleSpan = document.getElementById('seoTitle');
    const metaDescSpan = document.getElementById('metaDesc');
    const tagsSpan = document.getElementById('tags');
    const hashtagsSpan = document.getElementById('hashtags');
    const scoreFill = document.getElementById('scoreFill');
    const scoreValueSpan = document.getElementById('scoreValue');
    const scoreMsgSpan = document.getElementById('scoreMsg');
    const suggestionsSpan = document.getElementById('suggestions');
    const previewTitleSpan = document.getElementById('previewTitle');
    const previewDescSpan = document.getElementById('previewDesc');
    const viralDiv = document.getElementById('viralSuggestions');
    const titleWarningSpan = document.getElementById('titleWarning');
    const descWarningSpan = document.getElementById('descWarning');
    const analyticsDataDiv = document.getElementById('analyticsData');

    // Helper
    function getUniqueKeywords(raw) {
        let arr = raw.split(',').map(k => k.trim().toLowerCase()).filter(k => k !== '');
        return [...new Set(arr)];
    }

    function generateMetadata() {
        let title = titleInput.value.trim();
        let desc = descInput.value.trim();
        let rawKeywords = keywordsInput.value.trim();
        let keywordsArr = getUniqueKeywords(rawKeywords);
        if (keywordsArr.length === 0) keywordsArr = ['video', 'seo'];

        // SEO Title
        let seoTitle = title;
        if (seoTitle === "") seoTitle = keywordsArr[0].charAt(0).toUpperCase() + keywordsArr[0].slice(1);
        if (seoTitle.length > 60) seoTitle = seoTitle.substring(0, 57) + '...';
        if (seoTitle.length < 25 && keywordsArr[0]) seoTitle = seoTitle + " | " + keywordsArr[0].toUpperCase();
        if (!seoTitle.toLowerCase().includes(keywordsArr[0])) seoTitle = seoTitle + " – " + keywordsArr[0];
        seoTitleSpan.innerText = seoTitle;

        // Meta Description
        let metaDesc = desc;
        if (metaDesc.length < 80) metaDesc = `Learn about ${keywordsArr[0]}. ${desc} Watch now!`;
        if (metaDesc.length > 160) metaDesc = metaDesc.substring(0, 157) + '...';
        metaDescSpan.innerText = metaDesc;

        // Tags
        let tags = keywordsArr.slice(0, 8).join(', ');
        tagsSpan.innerText = tags || "desi, video";

        // Hashtags
        let hashtags = keywordsArr.map(k => '#' + k.replace(/\s/g, '')).join(' ');
        hashtagsSpan.innerText = hashtags || "#SEO";

        // SEO Score
        let score = 0;
        if (seoTitle.length >= 25 && seoTitle.length <= 60) score += 30;
        if (keywordsArr.some(k => seoTitle.toLowerCase().includes(k))) score += 20;
        if (metaDesc.length >= 100) score += 25;
        else if (metaDesc.length >= 60) score += 12;
        if (keywordsArr.length >= 3 && keywordsArr.length <= 8) score += 25;
        else if (keywordsArr.length > 0) score += 10;
        score = Math.min(100, score);
        scoreFill.style.width = score + '%';
        scoreValueSpan.innerText = score;
        if (score >= 80) scoreMsgSpan.innerText = "Excellent!";
        else if (score >= 60) scoreMsgSpan.innerText = "Good, improve more";
        else scoreMsgSpan.innerText = "Needs work";

        // Suggestions
        let tips = [];
        if (seoTitle.length > 60) tips.push("✂️ Shorten title to under 60 characters.");
        if (seoTitle.length < 25) tips.push("📈 Include keyword early in title.");
        if (desc.length < 100) tips.push("📝 Write longer description (100+ chars).");
        if (keywordsArr.length < 3) tips.push("🏷️ Add at least 3 keywords.");
        if (!metaDesc.toLowerCase().includes(keywordsArr[0])) tips.push("🔑 Include main keyword in description.");
        if (tips.length === 0) tips.push("✨ Awesome! SEO is top class.");
        suggestionsSpan.innerHTML = tips.join('<br>');

        // Live Preview
        previewTitleSpan.innerText = seoTitle.length > 68 ? seoTitle.slice(0,65)+'...' : seoTitle;
        previewDescSpan.innerText = metaDesc.length > 70 ? metaDesc.slice(0,67)+'...' : metaDesc;

        // Warnings
        if (title.length > 60) titleWarningSpan.innerHTML = '⚠️ Title > 60 characters!';
        else titleWarningSpan.innerHTML = '✅ Title length OK';
        if (desc.length < 100) descWarningSpan.innerHTML = '⚠️ Description too short (min 100 chars)';
        else descWarningSpan.innerHTML = '✅ Description length good';

        // Viral Suggestions
        generateViralSuggestions(keywordsArr, title);
        updateAnalytics(title, desc, keywordsArr);
    }

    function generateViralSuggestions(keywordsArr, currentTitle) {
        let kw1 = keywordsArr[0] || "video";
        let suggestions = [
            `🔥 ${kw1.toUpperCase()} Secret: ${currentTitle.slice(0,30)}`,
            `📈 ${kw1.toUpperCase()} Hacks That Work (Pro Style)`,
            `⚡ Viral ${kw1.toUpperCase()} Tips You Need`
        ];
        viralDiv.innerHTML = '';
        suggestions.forEach(sug => {
            let chip = document.createElement('span');
            chip.className = 'viral-chip';
            chip.innerHTML = `<i class="fas fa-fire"></i> ${sug}`;
            chip.onclick = () => {
                titleInput.value = sug;
                generateMetadata();
                showToast("Viral title applied!");
            };
            viralDiv.appendChild(chip);
        });
    }

    function updateAnalytics(title, desc, keywordsArr) {
        let text = title + " " + desc;
        let wordCount = text.split(/\s+/).length;
        let density = "";
        keywordsArr.forEach(kw => {
            let regex = new RegExp(kw, 'gi');
            let count = (text.match(regex) || []).length;
            density += `${kw}: ${count} times<br>`;
        });
        analyticsDataDiv.innerHTML = `<strong>Keyword Frequency:</strong><br>${density}<br><strong>Total words:</strong> ${wordCount} (recommended 150-250)`;
    }

    function showToast(msg) {
        let toast = document.createElement('div');
        toast.className = 'toast';
        toast.innerHTML = `✅ ${msg}`;
        document.body.appendChild(toast);
        setTimeout(() => toast.remove(), 2000);
    }

    function resetAll() {
        titleInput.value = '';
        descInput.value = '';
        keywordsInput.value = '';
        seoTitleSpan.innerText = '—';
        metaDescSpan.innerText = '—';
        tagsSpan.innerText = '—';
        hashtagsSpan.innerText = '—';
        scoreFill.style.width = '0%';
        scoreValueSpan.innerText = '0';
        scoreMsgSpan.innerText = 'Ready';
        suggestionsSpan.innerHTML = 'Click generate';
        previewTitleSpan.innerText = 'Preview';
        previewDescSpan.innerText = '...';
        titleWarningSpan.innerHTML = '';
        descWarningSpan.innerHTML = '';
        viralDiv.innerHTML = '<span>Add keywords to see viral titles</span>';
        analyticsDataDiv.innerHTML = 'No data yet. Generate first.';
        showToast('Reset done');
    }

    // Copy buttons
    document.querySelectorAll('.copy-btn').forEach(btn => {
        btn.addEventListener('click', function() {
            let targetId = this.getAttribute('data-copy');
            let elem = document.getElementById(targetId);
            if (elem && elem.innerText && elem.innerText !== '—') {
                navigator.clipboard.writeText(elem.innerText);
                showToast('Copied!');
            } else {
                showToast('Generate first!');
            }
        });
    });

    // Page switching
    function switchPage(pageName) {
        document.querySelectorAll('.page').forEach(page => page.classList.remove('active-page'));
        document.getElementById(pageName + 'Page').classList.add('active-page');
        document.querySelectorAll('.nav-links button').forEach(btn => btn.classList.remove('active'));
        document.querySelector(`.nav-links button[data-page="${pageName}"]`).classList.add('active');
        if (pageName === 'generator') generateMetadata();
        if (pageName === 'analytics') {
            let title = titleInput.value;
            let desc = descInput.value;
            let kw = getUniqueKeywords(keywordsInput.value);
            updateAnalytics(title, desc, kw);
        }
    }

    // Event listeners
    generateBtn.addEventListener('click', generateMetadata);
    resetBtn.addEventListener('click', resetAll);
    document.getElementById('refreshAnalyticsBtn').addEventListener('click', () => {
        let title = titleInput.value;
        let desc = descInput.value;
        let kw = getUniqueKeywords(keywordsInput.value);
        updateAnalytics(title, desc, kw);
        showToast('Analytics refreshed');
    });
    document.querySelectorAll('.nav-links button').forEach(btn => {
        btn.addEventListener('click', () => switchPage(btn.getAttribute('data-page')));
    });

    // Initial load
    switchPage('generator');
    generateMetadata();
</script>
</body>
</html>

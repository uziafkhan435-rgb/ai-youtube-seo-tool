<!DOCTYPE html><html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AI YouTube SEO Tool</title>  <!-- Google AdSense (APPROVAL KE BAAD CODE ID CHANGE KAREIN) -->  <!--
  <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXX"
  crossorigin="anonymous"></script>
  -->  <style>
    body{margin:0;font-family:Arial;background:#0f0f0f;color:#fff}
    header{background:#ff0000;padding:15px;text-align:center;font-size:22px;font-weight:bold}
    .container{max-width:900px;margin:auto;padding:20px}
    textarea{width:100%;height:120px;background:#111;border:1px solid #333;color:#fff;padding:10px;border-radius:8px}
    button{margin-top:10px;width:100%;background:#ff0000;color:#fff;border:none;padding:12px;font-size:16px;border-radius:8px;cursor:pointer}
    .box{background:#1c1c1c;padding:20px;border-radius:12px;margin-bottom:20px}
    .output{background:#000;padding:15px;border-radius:10px;white-space:pre-wrap;margin-top:10px}
    footer{text-align:center;padding:15px;font-size:13px;opacity:.7}
    a{color:#ff4d4d;text-decoration:none;margin:0 5px}
  </style></head>
<body><header>AI YouTube SEO Tool</header><div class="container">  <div class="box">
    <h2>🎯 Video Topic Likhiye</h2>
    <textarea id="topic" placeholder="Jaise: AI se YouTube channel kaise grow kare"></textarea>
    <button onclick="generateAI()">Generate with AI</button>
    <div class="output" id="result">AI output yahan dikhega...</div>
  </div>  <!-- ADS PLACE (FREE USERS) -->  <!--
  <ins class="adsbygoogle"
    style="display:block"
    data-ad-client="ca-pub-XXXXXXXX"
    data-ad-slot="1234567890"
    data-ad-format="auto"
    data-full-width-responsive="true"></ins>
  <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
  -->  <div class="box">
    <h3>💎 Pro Plan – ₹199</h3>
    <p>Unlimited AI generation, No Ads</p>
    <button onclick="buyPro()">Upgrade to PRO</button>
  </div></div><footer>
  © 2025 AI YouTube SEO Tool | 
  <a href="privacy.html">Privacy Policy</a>
</footer><script>
async function generateAI(){
  const topic = document.getElementById('topic').value;
  if(!topic){alert('Topic likhiye');return;}

  if(localStorage.getItem('pro') !== 'true'){
    alert('Free version me limited access hai');
  }

  document.getElementById('result').innerText = 'AI generate kar raha hai...';

  // DEMO BACKEND (TEMPORARY MOCK)
  // REAL AI ke liye yahan Render/Vercel backend ka URL aayega
  const res = await fetch('https://example.com/api/generate',{
    method:'POST',
    headers:{'Content-Type':'application/json'},
    body:JSON.stringify({topic})
  });

  const data = await res.json();
  document.getElementById('result').innerText = data.result || 'Error';
}

function buyPro(){
  alert('Razorpay integration yahan kaam karega');
}
</script></body>
</html>
<!DOCTYPE html>
<html>
<head>
<title>Privacy Policy</title>
</head>
<body>
<h2>Privacy Policy</h2>
<p>This website does not collect personal data.</p>
<p>AI responses are generated automatically.</p>
<p>Ads may be shown via Google AdSense.</p>
<p>Payments are processed via Razorpay.</p>
</body>
</html>
package com.ai.youtubeseotool.app;

import android.os.Bundle;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        WebView webView = findViewById(R.id.webview);
        WebSettings settings = webView.getSettings();
        settings.setJavaScriptEnabled(true);

        webView.setWebViewClient(new WebViewClient());

        // 👉 YAHAN APNI WEBSITE LINK DAALEIN
        webView.loadUrl("https://YOUR-WEBSITE-URL");

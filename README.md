# -<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>رؤية متوازنة — نموذج فحص مبدئي</title>
  <style>
    :root {
      --bg: #f4f7f9;
      --card: #ffffff;
      --primary: #0f5c6e;
      --primary-light: #e6f2f5;
      --accent: #198754;
      --warn-bg: #fff8e6;
      --warn-border: #f0c44d;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    .container {
      max-width: 860px;
      margin: 24px auto;
      padding: 0 16px 40px;
    }

    .header {
      background: linear-gradient(135deg, var(--primary), #177e96);
      color: #fff;
      padding: 24px;
      border-radius: 16px;
      margin-bottom: 18px;
      box-shadow: 0 8px 24px rgba(15, 92, 110, 0.14);
    }

    .badge {
      display: inline-block;
      background: rgba(255, 255, 255, 0.18);
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 13px;
      margin-bottom: 10px;
    }

    .header h1 {
      margin: 0 0 8px;
      font-size: 22px;
    }

    .header p {
      margin: 0;
      font-size: 14px;
      opacity: 0.95;
    }

    .disclaimer {
      background: var(--warn-bg);
      border: 1px solid var(--warn-border);
      color: #664d03;
      padding: 12px 16px;
      border-radius: 12px;
      font-size: 14px;
      margin-bottom: 18px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 20px;
      margin-bottom: 18px;
      box-shadow: 0 2px 10px rgba(15, 23, 42, 0.04);
    }

    .card h2 {
      margin: 0 0 12px;
      font-size: 18px;
      color: var(--primary);
    }

    .url-row {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }

    input[type="text"] {
      flex: 1;
      min-width: 240px;
      padding: 10px 14px;
      border: 1px solid var(--border);
      border-radius: 10px;
      font-size: 14px;
      direction: ltr;
      text-align: left;
    }

    button {
      background: var(--primary);
      color: #fff;
      border: none;
      padding: 10px 18px;
      border-radius: 10px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      transition: opacity 0.2s;
    }

    button:hover { opacity: 0.92; }
    button.secondary {
      background: var(--primary-light);
      color: var(--primary);
    }

    .status {
      margin-top: 10px;
      font-size: 13px;
      color: var(--muted);
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 18px;
    }

    .preview-box {
      border: 2px dashed #cbd5e1;
      border-radius: 14px;
      min-height: 240px;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #f8fafc;
      overflow: hidden;
      position: relative;
      margin-bottom: 12px;
    }

    .preview-box img,
    .preview-box video {
      max-width: 100%;
      max-height: 300px;
      border-radius: 10px;
      display: none;
    }

    .placeholder {
      color: var(--muted);
      font-size: 14px;
      text-align: center;
      padding: 16px;
    }

    .actions {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }

    .pred-item {
      margin-bottom: 14px;
    }

    .pred-header {
      display: flex;
      justify-content: space-between;
      font-weight: 600;
      margin-bottom: 6px;
      font-size: 15px;
    }

    .bar-bg {
      height: 14px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
    }

    .bar-fill {
      height: 100%;
      width: 0%;
      background: var(--primary);
      border-radius: 999px;
      transition: width 0.25s ease;
    }

    .meta-note {
      margin-top: 14px;
      padding-top: 12px;
      border-top: 1px solid var(--border);
      font-size: 13px;
      color: var(--muted);
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="header">
      <div class="badge">مسار التقنية الحيوية والصحة الرقمية • نموذج أولي (1:1)</div>
      <h1>رؤية متوازنة: نظام ذكي لدعم التشخيص المبكر لأورام الجلد</h1>
      <p>نموذج تجريبي يختبر أثر موازنة بيانات التدريب بين البشرة الفاتحة والداكنة لتقليل الانحياز الرقمي.</p>
    </div>

    <div class="disclaimer">
      <strong>تنبيه بحثي وتوعوي:</strong> هذا النموذج أولي لأغراض البحث والعرض العلمي فقط، ولا يُعد تشخيصاً طبياً نهائياً أو بديلاً عن استشارة الطبيب المختص.
    </div>

    <div class="card">
      <h2>1. ربط نموذج Google Teachable Machine</h2>
      <div class="url-row">
        <input
          id="modelUrl"
          type="text"
          placeholder="https://teachablemachine.withgoogle.com/models/YOUR_MODEL_ID/"
        />
        <button id="loadBtn" type="button">تحميل النموذج</button>
      </div>
      <div id="statusText" class="status">أدخل رابط النموذج المنشور من Teachable Machine ثم اضغط «تحميل النموذج».</div>
    </div>

    <div class="grid">
      <div class="card">
        <h2>2. إدخال صورة الاختبار</h2>
        <div class="preview-box">
          <span id="placeholderText" class="placeholder">لم يتم اختيار صورة أو تشغيل الكاميرا بعد</span>
          <img id="previewImg" alt="صورة الاختبار" />
          <video id="webcamVideo" autoplay playsinline muted></video>
        </div>

        <div class="actions">
          <label class="secondary" style="padding:10px 16px;border-radius:10px;cursor:pointer;font-size:14px;font-weight:600;">
            رفع صورة اختبار
            <input id="fileInput" type="file" accept="image/*" hidden />
          </label>
          <button id="camBtn" class="secondary" type="button">تشغيل الكاميرا</button>
          <button id="stopCamBtn" class="secondary" type="button" style="display:none;">إيقاف الكاميرا</button>
        </div>
      </div>

      <div class="card">
        <h2>3. نتيجة التصنيف المبدئي</h2>
        <div id="predictionsContainer">
          <p class="placeholder">ستظهر نسب التصنيف هنا بعد تحميل النموذج واختيار صورة.</p>
        </div>
        <div class="meta-note">
          عينة التدريب المتوازنة (1:1): موازنة صور البشرة الفاتحة والداكنة من مصادر مثل HAM10000 وISIC لدعم عدالة الفحص.
        </div>
      </div>
    </div>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@1.3.1/dist/tf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image@0.8/dist/teachablemachine-image.min.js"></script>
  <script>
    let model = null;
    let maxPredictions = 0;
    let webcam = null;
    let camLoopId = null;

    const modelUrlInput = document.getElementById("modelUrl");
    const loadBtn = document.getElementById("loadBtn");
    const statusText = document.getElementById("statusText");
    const fileInput = document.getElementById("fileInput");
    const previewImg = document.getElementById("previewImg");
    const webcamVideo = document.getElementById("webcamVideo");
    const placeholderText = document.getElementById("placeholderText");
    const predictionsContainer = document.getElementById("predictionsContainer");
    const camBtn = document.getElementById("camBtn");
    const stopCamBtn = document.getElementById("stopCamBtn");

    function normalizeUrl(url) {
      let clean = url.trim();
      if (!clean) return "";
      if (!clean.endsWith("/")) clean += "/";
      return clean;
    }

    async function loadModel() {
      const baseURL = normalizeUrl(modelUrlInput.value);
      if (!baseURL) {
        statusText.textContent = "يرجى إدخال رابط صحيح للنموذج أولاً.";
        return;
      }

      statusText.textContent = "جاري تحميل النموذج...";
      try {
        const modelURL = baseURL + "model.json";
        const metadataURL = baseURL + "metadata.json";
        model = await tmImage.load(modelURL, metadataURL);
        maxPredictions = model.getTotalClasses();

        predictionsContainer.innerHTML = "";
        for (let i = 0; i < maxPredictions; i++) {
          const item = document.createElement("div");
          item.className = "pred-item";
          item.innerHTML = `
            <div class="pred-header">
              <span class="class-label">الفئة ${i + 1}</span>
              <span class="class-prob">0%</span>
            </div>
            <div class="bar-bg"><div class="bar-fill"></div></div>
          `;
          predictionsContainer.appendChild(item);
        }

        statusText.textContent = "تم تحميل النموذج بنجاح. يمكنك الآن رفع صورة أو استخدام الكاميرا.";
        if (previewImg.style.display === "block") {
          await predictElement(previewImg);
        }
      } catch (err) {
        statusText.textContent = "تعذر تحميل النموذج. تأكد من صحة الرابط وأن النموذج منشور كـ Shareable Link.";
      }
    }

    async function predictElement(el) {
      if (!model) return;
      const prediction = await model.predict(el);
      const items = predictionsContainer.querySelectorAll(".pred-item");

      prediction.forEach((p, idx) => {
        if (!items[idx]) return;
        const pct = (p.probability * 100).toFixed(1);
        items[idx].querySelector(".class-label").textContent = p.className;
        items[idx].querySelector(".class-prob").textContent = pct + "%";
        items[idx].querySelector(".bar-fill").style.width = pct + "%";
      });
    }

    function stopWebcam() {
      if (camLoopId) {
        cancelAnimationFrame(camLoopId);
        camLoopId = null;
      }
      if (webcam) {
        webcam.stop();
        webcam = null;
      }
      webcamVideo.style.display = "none";
      stopCamBtn.style.display = "none";
    }

    fileInput.addEventListener("change", (e) => {
      const file = e.target.files && e.target.files[0];
      if (!file) return;
      stopWebcam();

      const reader = new FileReader();
      reader.onload = () => {
        previewImg.src = reader.result;
        previewImg.style.display = "block";
        placeholderText.style.display = "none";
        previewImg.onload = () => predictElement(previewImg);
      };
      reader.readAsDataURL(file);
    });

    camBtn.addEventListener("click", async () => {
      if (!model) {
        statusText.textContent = "حمّل النموذج أولاً قبل تشغيل الكاميرا.";
        return;
      }
      try {
        previewImg.style.display = "none";
        placeholderText.style.display = "none";
        stopWebcam();

        const flip = true;
        webcam = new tmImage.Webcam(300, 240, flip);
        await webcam.setup();
        await webcam.play();

        webcamVideo.srcObject = webcam.webcam.srcObject;
        webcamVideo.style.display = "block";
        stopCamBtn.style.display = "inline-block";

        async function loop() {
          if (!webcam) return;
          webcam.update();
          await predictElement(webcam.canvas);
          camLoopId = requestAnimationFrame(loop);
        }
        camLoopId = requestAnimationFrame(loop);
      } catch (err) {
        statusText.textContent = "تعذر الوصول إلى الكاميرا. تأكد من إعطاء صلاحية الكاميرا للمتصفح.";
      }
    });

    stopCamBtn.addEventListener("click", () => {
      stopWebcam();
      if (previewImg.style.display !== "block") {
        placeholderText.style.display = "block";
      }
    });

    loadBtn.addEventListener("click", loadModel);
  </script>
</body>
</html>

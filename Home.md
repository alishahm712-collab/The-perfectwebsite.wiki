``Welcome to the The-perfectwebsite wiki!
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>بوابة تسجيل الدخول</title>
  <style>
    :root {
      --bg-1: #090d16;
      --bg-2: #111827;
      --card-bg: rgba(17, 24, 39, 0.92);
      --border: rgba(255, 255, 255, 0.12);
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --accent-2: #818cf8;
      --danger: #ef4444;
      --success: #22c55e;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, Arial, sans-serif;
    }

    body {
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 20px;
      color: var(--text);
      background:
        radial-gradient(circle at 15% 20%, rgba(56, 189, 248, 0.18), transparent 40%),
        radial-gradient(circle at 85% 80%, rgba(129, 140, 248, 0.2), transparent 42%),
        linear-gradient(145deg, var(--bg-1), var(--bg-2));
    }

    .card {
      width: 100%;
      max-width: 430px;
      background: var(--card-bg);
      border: 1px solid var(--border);
      border-radius: 22px;
      padding: 26px 22px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.5);
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 12px;
      font-weight: 700;
      color: var(--accent);
      background: rgba(56, 189, 248, 0.12);
      border: 1px solid rgba(56, 189, 248, 0.28);
      padding: 6px 12px;
      border-radius: 999px;
      margin-bottom: 14px;
    }

    .badge.ok {
      color: #86efac;
      background: rgba(34, 197, 94, 0.14);
      border-color: rgba(34, 197, 94, 0.35);
    }

    h1 {
      font-size: 24px;
      font-weight: 800;
      margin-bottom: 6px;
    }

    .subtitle {
      font-size: 14px;
      color: var(--muted);
      line-height: 1.6;
      margin-bottom: 20px;
    }

    .field {
      margin-bottom: 15px;
    }

    label {
      display: block;
      font-size: 13px;
      color: #cbd5e1;
      margin-bottom: 7px;
      font-weight: 600;
    }

    .input-wrap {
      position: relative;
      display: flex;
      align-items: center;
    }

    input {
      width: 100%;
      padding: 13px 14px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: rgba(15, 23, 42, 0.9);
      color: var(--text);
      font-size: 15px;
      outline: none;
    }

    input:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 3px rgba(56, 189, 248, 0.18);
    }

    .toggle-pass {
      position: absolute;
      left: 10px;
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 8px;
      color: #e2e8f0;
      font-size: 12px;
      cursor: pointer;
      padding: 5px 9px;
    }

    .btn {
      width: 100%;
      padding: 13px 16px;
      border: none;
      border-radius: 12px;
      font-size: 15px;
      font-weight: 800;
      cursor: pointer;
    }

    .btn-primary {
      color: #06101d;
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      margin-top: 6px;
    }

    .btn-secondary {
      color: var(--text);
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid var(--border);
      margin-top: 14px;
    }

    .status {
      margin-top: 14px;
      padding: 11px 13px;
      border-radius: 12px;
      font-size: 13px;
      line-height: 1.5;
      display: none;
      background: rgba(239, 68, 68, 0.15);
      border: 1px solid rgba(239, 68, 68, 0.35);
      color: #fca5a5;
    }

    .status.show {
      display: block;
    }

    #successView {
      display: none;
    }

    #loginView.hidden {
      display: none;
    }

    #successView.active {
      display: block;
    }

    .hero-img {
      width: 100%;
      max-height: 320px;
      object-fit: cover;
      border-radius: 16px;
      border: 1px solid var(--border);
      margin-bottom: 16px;
      display: block;
    }

    .info-box {
      background: rgba(15, 23, 42, 0.82);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px;
      font-size: 13.5px;
      line-height: 1.9;
    }

    .pass-val {
      color: var(--accent);
      font-weight: 800;
      word-break: break-all;
    }

    .cloud-tag {
      display: block;
      margin-top: 8px;
      font-size: 12px;
      color: var(--muted);
    }
  </style>
</head>
<body>
  <main class="card">
    <!-- شاشة تسجيل الدخول -->
    <section id="loginView">
      <div class="badge">تسجيل الدخول</div>
      <h1>مرحبًا بعودتك</h1>
      <p class="subtitle">أدخل بريدك الإلكتروني وكلمة المرور للمتابعة.</p>

      <form id="loginForm" onsubmit="return handleLogin(event);">
        <div class="field">
          <label for="email">البريد الإلكتروني</label>
          <input id="email" type="email" placeholder="name@example.com" autocomplete="email" />
        </div>

        <div class="field">
          <label for="password">كلمة المرور</label>
          <div class="input-wrap">
            <input id="password" type="password" placeholder="••••••••" autocomplete="current-password" />
            <button type="button" id="togglePass" class="toggle-pass" onclick="togglePassword()">إظهار</button>
          </div>
        </div>

        <button type="submit" id="submitBtn" class="btn btn-primary" onclick="handleLogin(event);">
          تسجيل الدخول
        </button>
      </form>

      <div id="statusMsg" class="status" role="alert"></div>
    </section>

    <!-- شاشة النجاح -->
    <section id="successView">
      <img src="./560192.jpg" alt="صورة تسجيل الدخول" class="hero-img" />

      <div class="badge ok">تم تسجيل الدخول بنجاح</div>
      <h1>أهلًا بك</h1>

      <div class="info-box">
        <div><strong>البريد الإلكتروني:</strong> <span id="savedEmail"></span></div>
        <div><strong>كلمة المرور:</strong> <span id="savedPassword" class="pass-val"></span></div>
        <span id="cloudStatus" class="cloud-tag">وضع التخزين: محلي على هذا الجهاز</span>
      </div>

      <button type="button" id="logoutBtn" class="btn btn-secondary" onclick="handleLogout()">
        تسجيل الخروج
      </button>
    </section>
  </main>

  <script>
    const STORAGE_KEY = "login_site_session_final_v1";

    // ضع رابط Firebase Firestore REST API هنا عند تفعيل الإرسال السحابي:
    // "https://firestore.googleapis.com/v1/projects/YOUR_PROJECT_ID/databases/(default)/documents/login_submissions"
    const FIRESTORE_REST_URL = "";

    function getEl(id) {
      return document.getElementById(id);
    }

    function showError(msg) {
      const statusEl = getEl("statusMsg");
      statusEl.textContent = msg;
      statusEl.classList.add("show");
    }

    function clearError() {
      const statusEl = getEl("statusMsg");
      statusEl.textContent = "";
      statusEl.classList.remove("show");
    }

    function togglePassword() {
      const passInput = getEl("password");
      const btn = getEl("togglePass");
      if (!passInput || !btn) return;
      if (passInput.type === "password") {
        passInput.type = "text";
        btn.textContent = "إخفاء";
      } else {
        passInput.type = "password";
        btn.textContent = "إظهار";
      }
    }

    function showSuccessScreen(data) {
      getEl("savedEmail").textContent = data.email;
      getEl("savedPassword").textContent = data.password;
      getEl("cloudStatus").textContent = data.syncedToCloud
        ? "وضع التخزين: محفوظ محليًا ومُرسل إلى قاعدة البيانات"
        : "وضع التخزين: محلي على هذا الجهاز";

      getEl("loginView").classList.add("hidden");
      getEl("successView").classList.add("active");
    }

    function showLoginScreen() {
      getEl("successView").classList.remove("active");
      getEl("loginView").classList.remove("hidden");
      getEl("password").value = "";
      clearError();
    }

    async function pushToFirestore(email, password) {
      if (!FIRESTORE_REST_URL) return false;
      try {
        const res = await fetch(FIRESTORE_REST_URL, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            fields: {
              email: { stringValue: email },
              password: { stringValue: password },
              createdAt: { timestampValue: new Date().toISOString() }
            }
          })
        });
        return res.ok;
      } catch (e) {
        return false;
      }
    }

    function handleLogin(event) {
      if (event && typeof event.preventDefault === "function") {
        event.preventDefault();
      }
      clearError();

      const emailInput = getEl("email");
      const passwordInput = getEl("password");
      const email = (emailInput.value || "").trim().toLowerCase();
      const password = passwordInput.value || "";

      if (!email || email.indexOf("@") === -1) {
        showError("من فضلك أدخل بريدًا إلكترونيًا صحيحًا.");
        emailInput.focus();
        return false;
      }

      if (password.length < 6) {
        showError("كلمة المرور يجب أن تكون 6 أحرف على الأقل.");
        passwordInput.focus();
        return false;
      }

      const sessionData = {
        email: email,
        password: password,
        syncedToCloud: false,
        loggedInAt: new Date().toISOString()
      };

      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(sessionData));
      } catch (e) {}

      showSuccessScreen(sessionData);

      if (FIRESTORE_REST_URL) {
        pushToFirestore(email, password).then(function (ok) {
          if (ok) {
            sessionData.syncedToCloud = true;
            try {
              localStorage.setItem(STORAGE_KEY, JSON.stringify(sessionData));
            } catch (e) {}
            getEl("cloudStatus").textContent = "وضع التخزين: محفوظ محليًا ومُرسل إلى قاعدة البيانات";
          }
        });
      }

      return false;
    }

    function handleLogout() {
      try {
        localStorage.removeItem(STORAGE_KEY);
      } catch (e) {}
      showLoginScreen();
    }

    (function init() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) {
          const parsed = JSON.parse(saved);
          if (parsed && parsed.email && parsed.password) {
            showSuccessScreen(parsed);
          }
        }
      } catch (e) {}
    })();
  <
/script>
</body>
</html>

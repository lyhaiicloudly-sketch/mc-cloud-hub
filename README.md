<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Minecraft Cloud Hub</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #000000;
      color: #ffffff;
      min-height: 100vh;
      display: flex;
      justify-content: center;
    }
    .screen {
      width: 100%;
      max-width: 480px;
      min-height: 100vh;
      padding: 20px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      position: relative;
    }
    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      min-height: 44px;
    }
    .pill-purple {
      background: #8b5cf6;
      color: #ffffff;
      padding: 10px 18px;
      border-radius: 14px;
      font-weight: bold;
      font-size: 16px;
      border: none;
      cursor: pointer;
    }
    .pill-purple:hover, .header-full:hover, .play-btn:hover, .launcher-item:hover, .unlock-btn:hover, .dl-btn:hover, .small-purple-btn:hover, .fab-btn:hover {
      background: #7c3aed;
    }
    .header-full {
      width: 100%;
      background: #8b5cf6;
      color: #ffffff;
      padding: 14px 18px;
      border-radius: 14px;
      font-weight: bold;
      font-size: 18px;
      border: none;
      cursor: pointer;
      text-align: left;
    }
    .center-area {
      text-align: center;
      margin: auto 0;
      padding: 24px 0;
    }
    .title-main {
      font-size: 24px;
      font-weight: bold;
      margin-bottom: 36px;
      line-height: 1.4;
    }
    .lock-box {
      background: #141414;
      border: 1px solid #2b2b2b;
      border-radius: 18px;
      padding: 24px 20px;
    }
    .lock-title {
      font-size: 20px;
      font-weight: bold;
      margin-bottom: 10px;
    }
    .lock-desc {
      font-size: 14px;
      color: #a1a1aa;
      margin-bottom: 18px;
    }
    .pass-input {
      width: 100%;
      padding: 14px 16px;
      border-radius: 12px;
      border: 1px solid #3f3f46;
      background: #09090b;
      color: #ffffff;
      font-size: 16px;
      margin-bottom: 12px;
      outline: none;
    }
    .pass-input:focus {
      border-color: #8b5cf6;
    }
    .unlock-btn {
      width: 100%;
      background: #8b5cf6;
      color: #ffffff;
      padding: 14px;
      border-radius: 12px;
      font-size: 17px;
      font-weight: bold;
      border: none;
      cursor: pointer;
    }
    .err-msg {
      color: #f87171;
      font-size: 14px;
      margin-top: 12px;
      min-height: 20px;
    }
    .play-btn {
      background: #8b5cf6;
      color: #ffffff;
      padding: 18px 64px;
      border-radius: 20px;
      font-size: 22px;
      font-weight: bold;
      border: none;
      cursor: pointer;
    }
    .launcher-list {
      display: flex;
      flex-direction: column;
      gap: 18px;
      margin-top: 24px;
    }
    .launcher-item {
      width: 100%;
      background: #141414;
      border: 1px solid #2b2b2b;
      color: #ffffff;
      padding: 20px 22px;
      border-radius: 16px;
      font-size: 22px;
      font-weight: bold;
      text-align: left;
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .launcher-item.active {
      background: #8b5cf6;
      border-color: #a78bfa;
    }
    .launcher-item span.tag {
      font-size: 13px;
      font-weight: normal;
      opacity: 0.85;
    }
    .link-panel {
      margin-top: 22px;
      background: #141414;
      border: 1px dashed #8b5cf6;
      border-radius: 16px;
      padding: 18px;
    }
    .link-label {
      font-size: 14px;
      color: #a1a1aa;
      margin-bottom: 8px;
    }
    .link-url {
      display: block;
      background: #09090b;
      padding: 12px;
      border-radius: 10px;
      color: #c4b5fd;
      font-size: 14px;
      word-break: break-all;
      text-decoration: none;
      border: 1px solid #27272a;
      margin-bottom: 12px;
    }
    .btn-row {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .dl-btn {
      display: block;
      width: 100%;
      text-align: center;
      background: #8b5cf6;
      color: #ffffff;
      padding: 13px;
      border-radius: 12px;
      font-weight: bold;
      font-size: 15px;
      text-decoration: none;
      border: none;
      cursor: pointer;
    }
    .dl-btn.secondary {
      background: #27272a;
      border: 1px solid #3f3f46;
    }
    .dl-btn.secondary:hover {
      background: #3f3f46;
    }
    .status-note {
      font-size: 13px;
      color: #c4b5fd;
      margin-top: 10px;
      line-height: 1.5;
      min-height: 20px;
    }
    .hint-note {
      font-size: 13px;
      color: #a1a1aa;
      margin-top: 8px;
      line-height: 1.5;
    }
    .category-list {
      display: flex;
      flex-direction: column;
      gap: 16px;
      margin-top: 24px;
    }
    .category-card {
      background: #141414;
      border: 1px solid #262626;
      border-radius: 16px;
      padding: 18px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      cursor: pointer;
    }
    .category-card:hover {
      border-color: #8b5cf6;
    }
    .category-name {
      font-size: 20px;
      font-weight: bold;
    }
    .small-purple-btn {
      background: #8b5cf6;
      color: #ffffff;
      border: none;
      padding: 10px 18px;
      border-radius: 12px;
      font-size: 15px;
      font-weight: bold;
      cursor: pointer;
      text-decoration: none;
    }
    .empty-text {
      margin: auto 0;
      text-align: center;
      font-size: 20px;
      font-weight: bold;
      color: #ffffff;
    }
    .saved-list {
      display: flex;
      flex-direction: column;
      gap: 14px;
      margin-top: 22px;
      padding-bottom: 90px;
    }
    .saved-card {
      background: #141414;
      border: 1px solid #2b2b2b;
      border-radius: 16px;
      padding: 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }
    .saved-info {
      flex: 1;
      min-width: 0;
    }
    .saved-title {
      font-size: 17px;
      font-weight: bold;
      color: #ffffff;
      margin-bottom: 4px;
      word-break: break-word;
    }
    .saved-meta {
      font-size: 12px;
      color: #a1a1aa;
    }
    .saved-actions {
      display: flex;
      gap: 8px;
      align-items: center;
    }
    .del-btn {
      background: #27272a;
      color: #f87171;
      border: none;
      padding: 9px 12px;
      border-radius: 10px;
      font-size: 13px;
      font-weight: bold;
      cursor: pointer;
    }
    .fab-btn {
      position: fixed;
      right: 24px;
      bottom: 24px;
      width: 62px;
      height: 62px;
      border-radius: 50%;
      background: #8b5cf6;
      color: #ffffff;
      border: none;
      box-shadow: 0 6px 20px rgba(139, 92, 246, 0.45);
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 20;
    }
    .note-section {
      margin-top: 26px;
      display: flex;
      flex-direction: column;
      gap: 24px;
    }
    .note-block {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .note-heading {
      font-size: 21px;
      font-weight: bold;
      color: #ffffff;
    }
    .note-link {
      color: #93c5fd;
      font-size: 16px;
      line-height: 1.5;
      word-break: break-all;
      text-decoration: none;
    }
    .note-link:hover {
      text-decoration: underline;
    }
    .note-save-box {
      margin-top: 12px;
      background: #141414;
      border: 1px solid #2b2b2b;
      border-radius: 16px;
      padding: 16px;
    }
    .note-save-title {
      font-size: 16px;
      font-weight: bold;
      margin-bottom: 12px;
      color: #e4e4e7;
    }
    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.8);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      z-index: 30;
    }
    .modal-card {
      width: 100%;
      max-width: 420px;
      background: #141414;
      border: 1px solid #8b5cf6;
      border-radius: 18px;
      padding: 20px;
    }
    .modal-title {
      font-size: 18px;
      font-weight: bold;
      margin-bottom: 12px;
    }
    .modal-btns {
      display: flex;
      gap: 10px;
      margin-top: 6px;
    }
    .hidden { display: none !important; }
  </style>
</head>
<body>

  <div id="screen-lock" class="screen">
    <div class="top-bar"></div>
    <div class="center-area">
      <div class="lock-box">
        <div class="lock-title">Khu vực riêng tư</div>
        <div class="lock-desc">Nhập mật khẩu để truy cập Cloud PC Hub</div>
        <input id="pass-field" class="pass-input" type="password" placeholder="Nhập mật khẩu..." onkeydown="if(event.key==='Enter') checkPass()">
        <button class="unlock-btn" onclick="checkPass()">Mở khóa</button>
        <div id="err-msg" class="err-msg"></div>
      </div>
    </div>
    <div style="height: 20px;"></div>
  </div>

  <div id="screen-home" class="screen hidden">
    <div class="top-bar">
      <div></div>
      <button class="pill-purple" onclick="goScreen('screen-storage')">kho lưu trữ</button>
    </div>

    <div class="center-area">
      <div class="title-main">Trang web để chơi<br>trên cloud pc</div>
      <button class="play-btn" onclick="goScreen('screen-launcher')">chơi</button>
    </div>

    <div style="height: 44px;"></div>
  </div>

  <div id="screen-launcher" class="screen hidden">
    <div>
      <button class="header-full" onclick="goScreen('screen-home')">&lt;- &nbsp; chọn launcher muốn chơi</button>

      <div class="launcher-list">
        <button id="btn-legacy" class="launcher-item" onclick="selectLauncher('legacy')">
          <span>legacy</span>
          <span class="tag">Mở / Tải Legacy</span>
        </button>
        <button id="btn-prism" class="launcher-item" onclick="selectLauncher('prism')">
          <span>prism</span>
          <span class="tag">Mở / Tải Prism</span>
        </button>
      </div>

      <div id="link-panel" class="link-panel hidden">
        <div id="link-label" class="link-label">Launcher đã chọn:</div>
        <a id="link-url" class="link-url" href="#" target="_blank" rel="noopener"></a>
        <div class="btn-row">
          <button id="smart-launch-btn" class="dl-btn" onclick="smartLaunch()">Mở ngay (tự chuyển Chrome tải nếu chưa có)</button>
          <a id="dl-btn" class="dl-btn secondary" href="#" target="_blank" rel="noopener">Mở thẳng Chrome để tải về</a>
        </div>
        <div id="status-note" class="status-note"></div>
        <div class="hint-note">
          Đã copy sẵn lệnh PowerShell tự giải nén &amp; mở game (nếu tải file .zip): dán <b>Ctrl + V</b> vào PowerShell trên Cloud PC sau khi tải xong.
        </div>
      </div>
    </div>

    <div style="height: 20px;"></div>
  </div>

  <div id="screen-storage" class="screen hidden">
    <div>
      <button class="header-full" onclick="goScreen('screen-home')">&lt;- &nbsp; mod, shader,map</button>

      <div class="category-list">
        <div class="category-card" onclick="openCategory('world')">
          <span class="category-name">thế giới</span>
          <button class="small-purple-btn" onclick="event.stopPropagation(); openCategory('world')">Tải về</button>
        </div>

        <div class="category-card" onclick="openCategory('shader')">
          <span class="category-name">shader</span>
          <button class="small-purple-btn" onclick="event.stopPropagation(); openCategory('shader')">Tải về</button>
        </div>

        <div class="category-card" onclick="openCategory('mod')">
          <span class="category-name">mod</span>
          <button class="small-purple-btn" onclick="event.stopPropagation(); openCategory('mod')">Tải về</button>
        </div>
      </div>
    </div>

    <div style="height: 20px;"></div>
  </div>

  <div id="screen-world" class="screen hidden">
    <div style="display: flex; flex-direction: column; flex: 1;">
      <button class="header-full" onclick="goScreen('screen-storage')">&lt;- &nbsp; thế giới</button>

      <div id="world-empty" class="empty-text">chưa có thế giới nào</div>
      <div id="world-list" class="saved-list hidden"></div>
    </div>

    <button class="fab-btn" onclick="openSaveWorldModal()">
      <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
        <path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"></path>
        <path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"></path>
        <line x1="9" y1="7" x2="16" y2="7"></line>
        <line x1="9" y1="11" x2="14" y2="11"></line>
      </svg>
    </button>
  </div>

  <div id="screen-shader" class="screen hidden">
    <div style="display: flex; flex-direction: column; flex: 1;">
      <button class="header-full" onclick="goScreen('screen-storage')">&lt;- &nbsp; shader</button>

      <div id="shader-empty" class="empty-text">chưa có shader nào</div>
      <div id="shader-list" class="saved-list hidden"></div>
    </div>

    <button class="fab-btn" onclick="openNoteScreen('shader')">
      <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
        <path d="M6 2L3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"></path>
        <line x1="3" y1="6" x2="21" y2="6"></line>
        <path d="M16 10a4 4 0 0 1-8 0"></path>
      </svg>
    </button>
  </div>

  <div id="screen-mod" class="screen hidden">
    <div style="display: flex; flex-direction: column; flex: 1;">
      <button class="header-full" onclick="goScreen('screen-storage')">&lt;- &nbsp; mod</button>

      <div id="mod-empty" class="empty-text">chưa có mod nào</div>
      <div id="mod-list" class="saved-list hidden"></div>
    </div>

    <button class="fab-btn" onclick="openNoteScreen('mod')">
      <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
        <path d="M6 2L3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"></path>
        <line x1="3" y1="6" x2="21" y2="6"></line>
        <path d="M16 10a4 4 0 0 1-8 0"></path>
      </svg>
    </button>
  </div>

  <div id="screen-note" class="screen hidden">
    <div>
      <button class="header-full" onclick="backFromNote()">&lt;- &nbsp; note</button>

      <div class="note-section">
        <div class="note-block">
          <div class="note-heading">cusform</div>
          <a class="note-link" href="https://www.curseforge.com/minecraft/search?page=1&pageSize=20&sortBy=relevancy" target="_blank" rel="noopener">
            https://www.curseforge.com/minecraft/search?page=1&amp;pageSize=20&amp;sortBy=relevancy
          </a>
        </div>

        <div class="note-block">
          <div class="note-heading">modrinthh</div>
          <a class="note-link" href="https://modrinth.com/" target="_blank" rel="noopener">
            https://modrinth.com/
          </a>
        </div>

        <div class="note-block">
          <div class="note-heading">cài bên ngoài</div>
          <a class="note-link" href="https://www.google.com/search?q=google+t%C3%ACm+ki%E1%BA%BFm" target="_blank" rel="noopener">
            https://www.google.com/search?q=google+t%C3%ACm+ki%E1%BA%BFm
          </a>
        </div>

        <div class="note-save-box">
          <div id="note-save-title" class="note-save-title">Lưu vào danh sách</div>
          <input id="note-item-name" class="pass-input" type="text" placeholder="Tên gói...">
          <input id="note-item-link" class="pass-input" type="text" placeholder="Link tải (không bắt buộc)...">
          <button class="dl-btn" onclick="saveNoteItem()">Lưu lại</button>
        </div>
      </div>
    </div>

    <div style="height: 20px;"></div>
  </div>

  <div id="save-modal" class="modal-overlay hidden" onclick="if(event.target===this) closeSaveWorldModal()">
    <div class="modal-card">
      <div class="modal-title">Lưu thế giới</div>
      <input id="world-name-input" class="pass-input" type="text" placeholder="Tên thế giới...">
      <input id="world-link-input" class="pass-input" type="text" placeholder="Link tải world (không bắt buộc)...">
      <div class="modal-btns">
        <button class="dl-btn secondary" onclick="closeSaveWorldModal()">Hủy</button>
        <button class="dl-btn" onclick="saveWorldEntry()">Lưu lại</button>
      </div>
    </div>
  </div>

  <script>
    const PASS_CODE = "iadiyet_caigidqy098553";
    const STORAGE_KEYS = {
      world: "mc_hub_worlds_v1",
      shader: "mc_hub_shaders_v1",
      mod: "mc_hub_mods_v1"
    };

    const LAUNCHERS = {
      legacy: {
        name: "Legacy Launcher",
        protocol: "legacylauncher://",
        url: "https://llaun.ch/en",
        cmd: '$z=(Get-ChildItem "$env:USERPROFILE\\Downloads\\*.zip"|Sort-Object LastWriteTime -Desc|Select -First 1).FullName; Expand-Archive $z "$env:USERPROFILE\\Desktop\\Legacy" -Force; Start-Process (Get-ChildItem "$env:USERPROFILE\\Desktop\\Legacy\\*.exe" -Recurse|Select -First 1).FullName'
      },
      prism: {
        name: "Prism Launcher",
        protocol: "prismlauncher://",
        url: "https://prismlauncher.org/",
        cmd: '$z=(Get-ChildItem "$env:USERPROFILE\\Downloads\\*Prism*.zip"|Sort-Object LastWriteTime -Desc|Select -First 1).FullName; Expand-Archive $z "$env:USERPROFILE\\Desktop\\Prism" -Force; Start-Process "$env:USERPROFILE\\Desktop\\Prism\\prismlauncher.exe"'
      }
    };

    let currentLauncherKey = null;
    let activeNoteCategory = "shader";

    function checkPass() {
      const val = document.getElementById("pass-field").value.trim();
      if (val === PASS_CODE) {
        sessionStorage.setItem("mc_hub_unlocked", "1");
        document.getElementById("err-msg").textContent = "";
        goScreen("screen-home");
      } else {
        document.getElementById("err-msg").textContent = "Sai mật khẩu, vui lòng thử lại.";
      }
    }

    function goScreen(id) {
      document.querySelectorAll(".screen").forEach(el => el.classList.add("hidden"));
      document.getElementById(id).classList.remove("hidden");
    }

    function openCategory(cat) {
      renderSavedCategory(cat);
      goScreen("screen-" + cat);
    }

    function openNoteScreen(cat) {
      activeNoteCategory = cat;
      document.getElementById("note-save-title").textContent = cat === "shader" ? "Lưu shader vào danh sách" : "Lưu mod vào danh sách";
      document.getElementById("note-item-name").placeholder = cat === "shader" ? "Tên shader (VD: BSL, Bliss...)" : "Tên mod (VD: Sodium, Iris...)";
      document.getElementById("note-item-name").value = "";
      document.getElementById("note-item-link").value = "";
      goScreen("screen-note");
    }

    function backFromNote() {
      openCategory(activeNoteCategory);
    }

    function selectLauncher(type) {
      const item = LAUNCHERS[type];
      if (!item) return;
      currentLauncherKey = type;

      document.getElementById("btn-legacy").classList.toggle("active", type === "legacy");
      document.getElementById("btn-prism").classList.toggle("active", type === "prism");

      document.getElementById("link-label").textContent = "Link tải " + item.name + ":";
      const urlEl = document.getElementById("link-url");
      urlEl.textContent = item.url;
      urlEl.href = item.url;

      const dlBtn = document.getElementById("dl-btn");
      dlBtn.textContent = "Mở Chrome tải " + item.name;
      dlBtn.href = item.url;

      document.getElementById("status-note").textContent = "";
      document.getElementById("link-panel").classList.remove("hidden");

      if (navigator.clipboard) {
        navigator.clipboard.writeText(item.cmd).catch(() => {});
      }

      smartLaunch();
    }

    function smartLaunch() {
          if (!currentLauncherKey) return;
      const item = LAUNCHERS[currentLauncherKey];
      const statusEl = document.getElementById("status-note");

      statusEl.textContent = "Đang kiểm tra " + item.name + " trên Cloud PC...";

      let appOpened = false;
      const onBlur = () => {
        appOpened = true;
        statusEl.textContent = "Đã mở " + item.name + " trên máy!";
      };

      window.addEventListener("blur", onBlur, { once: true });
      window.location.href = item.protocol;

      setTimeout(() => {
        window.removeEventListener("blur", onBlur);
        if (!appOpened && document.hasFocus()) {
          statusEl.textContent = "Máy chưa cài sẵn " + item.name + " — đang mở Chrome để tải về...";
          window.open(item.url, "_blank", "noopener");
        }
      }, 1500);
    }

    function getSavedList(cat) {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_KEYS[cat]) || "[]");
      } catch (e) {
        return [];
      }
    }

    function setSavedList(cat, list) {
      localStorage.setItem(STORAGE_KEYS[cat], JSON.stringify(list));
    }

    function openSaveWorldModal() {
      document.getElementById("world-name-input").value = "";
      document.getElementById("world-link-input").value = "";
      document.getElementById("save-modal").classList.remove("hidden");
      setTimeout(() => document.getElementById("world-name-input").focus(), 50);
    }

    function closeSaveWorldModal() {
      document.getElementById("save-modal").classList.add("hidden");
    }

    function saveWorldEntry() {
      const name = document.getElementById("world-name-input").value.trim();
      const link = document.getElementById("world-link-input").value.trim();
      if (!name) return;

      addEntry("world", name, link);
      closeSaveWorldModal();
      renderSavedCategory("world");
    }

    function saveNoteItem() {
      const name = document.getElementById("note-item-name").value.trim();
      const link = document.getElementById("note-item-link").value.trim();
      if (!name) return;

      addEntry(activeNoteCategory, name, link);
      backFromNote();
    }

    function addEntry(cat, name, link) {
      const now = new Date();
      const timeStr = now.toLocaleDateString("vi-VN") + " " + now.toLocaleTimeString("vi-VN", { hour: "2-digit", minute: "2-digit" });
      const list = getSavedList(cat);
      list.unshift({
        id: Date.now(),
        name: name,
        link: link,
        savedAt: timeStr
      });
      setSavedList(cat, list);
    }

    function deleteEntry(cat, id) {
      const list = getSavedList(cat).filter(item => item.id !== id);
      setSavedList(cat, list);
      renderSavedCategory(cat);
    }

    function renderSavedCategory(cat) {
      const list = getSavedList(cat);
      const emptyEl = document.getElementById(cat + "-empty");
      const listEl = document.getElementById(cat + "-list");

      if (list.length === 0) {
        emptyEl.classList.remove("hidden");
        listEl.classList.add("hidden");
        listEl.innerHTML = "";
        return;
      }

      emptyEl.classList.add("hidden");
      listEl.classList.remove("hidden");
      listEl.innerHTML = list.map(w => `
        <div class="saved-card">
          <div class="saved-info">
            <div class="saved-title">${escapeHtml(w.name)}</div>
            <div class="saved-meta">Đã lưu lúc ${escapeHtml(w.savedAt)}</div>
          </div>
          <div class="saved-actions">
            ${w.link ? `<a class="small-purple-btn" href="${escapeHtml(w.link)}" target="_blank" rel="noopener">Tải</a>` : ""}
            <button class="del-btn" onclick="deleteEntry('${cat}', ${w.id})">Xóa</button>
          </div>
        </div>
      `).join("");
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    if (sessionStorage.getItem("mc_hub_unlocked") === "1") {
      goScreen("screen-home");
    }
  </script>
</body>
</html>

<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>AOSB Hidrant Kontrol Takip Ekranı</title>
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%;
      overflow-x: hidden;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: #f1f5f9;
      color: #0f172a;
      font-size: 13px;
    }
    .app-wrap {
      width: 100%;
      max-width: 520px;
      margin: 0 auto;
      padding: 8px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    header {
      background: #b91c1c;
      color: #fff;
      text-align: center;
      padding: 12px 10px;
      border-radius: 12px;
      box-shadow: 0 2px 6px rgba(185, 28, 28, 0.25);
    }
    header h1 {
      font-size: 15px;
      font-weight: 800;
      letter-spacing: 0.3px;
      line-height: 1.35;
    }
    .status-bar {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 8px;
      margin-top: 6px;
      font-size: 11px;
      flex-wrap: wrap;
    }
    .badge-sync {
      background: rgba(255, 255, 255, 0.18);
      padding: 3px 8px;
      border-radius: 999px;
      font-weight: 600;
    }
    .card {
      background: #fff;
      border-radius: 12px;
      padding: 10px;
      box-shadow: 0 1px 4px rgba(15, 23, 42, 0.08);
      border: 1px solid #e2e8f0;
      width: 100%;
    }
    .card-title {
      font-size: 13px;
      font-weight: 800;
      color: #1e293b;
      text-align: center;
      margin-bottom: 8px;
      padding-bottom: 6px;
      border-bottom: 1px solid #f1f5f9;
    }
    .btn-row {
      display: flex;
      justify-content: center;
      gap: 6px;
      flex-wrap: wrap;
      margin-bottom: 8px;
    }
    button {
      border: none;
      border-radius: 8px;
      padding: 8px 11px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 4px;
      transition: opacity 0.15s;
    }
    button:active { opacity: 0.8; }
    .btn-red { background: #dc2626; color: #fff; }
    .btn-blue { background: #2563eb; color: #fff; }
    .btn-green { background: #16a34a; color: #fff; }
    .btn-dark { background: #334155; color: #fff; }
    .btn-outline { background: #f8fafc; color: #334155; border: 1px solid #cbd5e1; }
    .btn-sm { padding: 5px 8px; font-size: 11px; border-radius: 6px; }

    #map {
      width: 100%;
      height: 215px;
      border-radius: 10px;
      border: 1px solid #cbd5e1;
      z-index: 1;
    }
    .legend {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 9px;
      margin-top: 6px;
      font-size: 11px;
      font-weight: 600;
    }
    .legend span { display: inline-flex; align-items: center; gap: 4px; }
    .dot { width: 9px; height: 9px; border-radius: 50%; display: inline-block; }

    .form-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 7px;
    }
    .full { grid-column: 1 / -1; }
    label {
      display: block;
      font-size: 11px;
      font-weight: 700;
      color: #475569;
      margin-bottom: 3px;
    }
    input, select, textarea {
      width: 100%;
      padding: 8px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 13px;
      background: #fff;
      color: #0f172a;
    }
    input[readonly] { background: #f8fafc; color: #475569; font-weight: 700; }
    textarea { resize: vertical; min-height: 52px; }

    .personel-box {
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      padding: 6px;
      max-height: 112px;
      overflow-y: auto;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 4px;
      background: #f8fafc;
    }
    .personel-item {
      display: flex;
      align-items: center;
      gap: 5px;
      font-size: 11px;
      font-weight: 600;
      background: #fff;
      padding: 4px 6px;
      border-radius: 6px;
      border: 1px solid #e2e8f0;
    }
    .personel-item input { width: auto; margin: 0; }

    .record-card {
      background: #f8fafc;
      border: 1px solid #e2e8f0;
      border-radius: 9px;
      padding: 8px;
      margin-bottom: 7px;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }
    .record-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
    }
    .sira-tag {
      font-weight: 800;
      font-size: 12px;
      background: #1e293b;
      color: #fff;
      padding: 2px 7px;
      border-radius: 6px;
    }
    .durum-pill {
      font-size: 11px;
      font-weight: 700;
      color: #fff;
      padding: 2px 8px;
      border-radius: 999px;
    }
    .record-meta {
      font-size: 11px;
      color: #334155;
      line-height: 1.45;
      word-break: break-word;
    }
    .record-actions {
      display: flex;
      justify-content: flex-end;
      gap: 5px;
      margin-top: 3px;
      flex-wrap: wrap;
    }

    .filter-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
      margin-bottom: 8px;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.55);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 14px;
      z-index: 9999;
    }
    .modal-box {
      background: #fff;
      width: 100%;
      max-width: 340px;
      border-radius: 12px;
      padding: 14px;
      text-align: center;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
    }
    .modal-box h3 { font-size: 14px; margin-bottom: 8px; }
    .modal-box input { text-align: center; margin-bottom: 10px; letter-spacing: 3px; font-weight: 800; }

    @media print {
      body * { visibility: hidden; }
      #printArea, #printArea * { visibility: visible; }
      #printArea { position: absolute; left: 0; top: 0; width: 100%; }
      .no-print { display: none !important; }
    }
  </style>
</head>
<body>
  <div class="app-wrap">
    <header>
      <h1>AOSB HİDRANT KONTROL TAKİP EKRANI</h1>
      <div class="status-bar">
        <span id="syncStatus" class="badge-sync">Bağlanıyor...</span>
        <button type="button" class="btn-sm btn-outline" onclick="loadFromSheet()">Yenile</button>
      </div>
    </header>

    <!-- KONUM HARİTASI -->
    <div class="card">
      <div class="card-title">KONUM HARİTASI</div>
      <div class="btn-row">
        <button type="button" class="btn-blue" onclick="getCurrentLocation(true)">📍 Konum Al</button>
        <button type="button" class="btn-outline" onclick="centerMap()">Haritayı Ortala</button>
      </div>
      <div id="map"></div>
      <div class="legend">
        <span><i class="dot" style="background:#16a34a"></i>Faal</span>
        <span><i class="dot" style="background:#dc2626"></i>Gayrifaal / Kırık</span>
        <span><i class="dot" style="background:#d97706"></i>Peyzaj</span>
        <span><i class="dot" style="background:#2563eb"></i>Bakım gerekli</span>
        <span><i class="dot" style="background:#64748b"></i>Kontrol edilemedi</span>
      </div>
    </div>

    <!-- YENİ KAYIT / DÜZENLEME FORMU -->
    <div class="card">
      <div class="card-title" id="formTitle">YENİ HİDRANT KONTROL KAYDI</div>
      <form id="hidrantForm" onsubmit="handleFormSubmit(event)">
        <input type="hidden" id="editRowIndex" value="" />
        <div class="form-grid">
          <div>
            <label>SIRA NO (Otomatik)</label>
            <input type="text" id="siraNo" readonly required placeholder="HDR-1" />
          </div>
          <div>
            <label>BÖLGE</label>
            <select id="bolge" required></select>
          </div>
          <div class="full">
            <label>KONUM (Enlem, Boylam)</label>
            <div style="display:flex;gap:5px;">
              <input type="text" id="konum" placeholder="37.000000, 35.321333" />
              <button type="button" class="btn-blue btn-sm" onclick="getCurrentLocation(true)">Konum Al</button>
            </div>
          </div>
          <div class="full">
            <label>ADRES</label>
            <input type="text" id="adres" required placeholder="Cadde, sokak, firma önü veya tarif..." />
          </div>
          <div>
            <label>TÜR</label>
            <select id="tur" required></select>
          </div>
          <div>
            <label>DURUM</label>
            <select id="durum" required></select>
          </div>
          <div>
            <label>BASINC</label>
            <select id="basinc" required></select>
          </div>
          <div>
            <label>MARKA</label>
            <select id="marka" required></select>
          </div>
          <div class="full">
            <label>PERSONEL (Birden fazla seçilebilir)</label>
            <div id="personelContainer" class="personel-box"></div>
          </div>
          <div class="full">
            <label>AÇIKLAMA</label>
            <textarea id="aciklama" placeholder="Varsa vana, kapak, peyzaj veya bakım notu..."></textarea>
          </div>
          <div class="full btn-row" style="margin-top:4px;margin-bottom:0;">
            <button type="submit" class="btn-red" id="submitBtn">💾 Kaydet</button>
            <button type="button" class="btn-outline" id="cancelEditBtn" style="display:none;" onclick="resetForm()">Vazgeç</button>
          </div>
        </div>
      </form>
    </div>

    <!-- KAYIT LİSTESİ, FİLTRE VE ÇIKTI -->
    <div class="card" id="printArea">
      <div class="card-title">HİDRANT KONTROL LİSTESİ (<span id="totalCount">0</span>)</div>

      <div class="btn-row no-print">
        <button type="button" class="btn-dark btn-sm" onclick="requestProtectedAction('pdf')">📄 PDF Yazdır</button>
        <button type="button" class="btn-green btn-sm" onclick="requestProtectedAction('excel')">📊 Excel İndir</button>
      </div>

      <div class="filter-grid no-print">
        <input type="text" id="searchInput" class="full" value="" autocomplete="off" placeholder="Ara (Sıra No, Adres, Bölge, Basınç, Marka, Personel...)" oninput="renderRecords()" />
        <select id="filterBolge" onchange="renderRecords()"><option value="">Tüm Bölgeler</option></select>
        <select id="filterDurum" onchange="renderRecords()"><option value="">Tüm Durumlar</option></select>
        <select id="filterTur" onchange="renderRecords()"><option value="">Tüm Türler</option></select>
        <select id="filterBasinc" onchange="renderRecords()"><option value="">Tüm Basınçlar</option></select>
        <select id="filterMarka" onchange="renderRecords()"><option value="">Tüm Markalar</option></select>
        <button type="button" class="btn-outline btn-sm" onclick="clearFilters()">Filtreleri Temizle</button>
      </div>

      <div id="recordsList"></div>
    </div>
  </div>

  <!-- ŞİFRE DOĞRULAMA MODALI -->
  <div id="authModal" class="modal-backdrop">
    <div class="modal-box">
      <h3 id="authModalTitle">Yetkili Şifresi Giriniz</h3>
      <input type="password" id="authPasswordInput" inputmode="numeric" autocomplete="new-password" placeholder="••••••" />
      <div class="btn-row" style="margin-bottom:0;">
        <button type="button" class="btn-red" onclick="confirmProtectedAction()">Onayla</button>
        <button type="button" class="btn-outline" onclick="closeAuthModal()">İptal</button>
      </div>
    </div>
  </div>

  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <script src="https://cdn.sheetjs.com/xlsx-0.20.1/package/dist/xlsx.full.min.js"></script>
  <script>
    const SCRIPT_URL = "https://script.google.com/macros/s/AKfycbxUCWq--vW-vjoiCxKKG7gLL2B02UetnKuMJS8J1EyKtM9KjXmKJFuYg0m7R2S4qmBqEw/exec";
    let activePassHash = "Mzk0Mzkz";

    const DEFAULT_TANIMLAR = {
      TUR: ["Hidrant", "Acil Dolum İtasyonu"],
      DURUM: ["Faal", "Gayrifaal", "Peyzaj", "Bakım gerekli", "Kontrol edilemedi", "Kırık"],
      BASINC: ["Basınç yeterli", "Basınç düşük", "Su yok", "7 bar", "6 bar", "5 bar", "4 bar", "Ölçüm yapılamadı"],
      PERSONEL: [
        "Murat ORTAÇ", "Oğuzhan KARAPINAR", "Mehmet AŞICI", "Muhammet GÜL",
        "Can BUZDAĞ", "Veysi GÜLSÜN", "Berkay KESKİN", "Ferhat DOĞAN", "Ramazan BAYTEKİN"
      ],
      MARKA: ["ULAŞ", "EPAŞ"],
      BOLGE: ["1.BÖLGE", "2.BÖLGE", "3.BÖLGE", "4.BÖLGE", "5.BÖLGE"]
    };

    let tanimlar = JSON.parse(JSON.stringify(DEFAULT_TANIMLAR));
    let records = [];
    let map, markersLayer, userMarker;
    let userCoords = null;
    let pendingAction = null;

    function trNormalize(str) {
      return String(str || "")
        .replace(/İ/g, "i")
        .replace(/I/g, "ı")
        .replace(/Ğ/g, "ğ")
        .replace(/Ü/g, "ü")
        .replace(/Ş/g, "ş")
        .replace(/Ö/g, "ö")
        .replace(/Ç/g, "ç")
        .toLocaleLowerCase("tr");
    }

    function verifyPass(val) {
      try { return btoa(String(val).trim()) === activePassHash; } catch (e) { return false; }
    }

    function getStatusColor(durum) {
      const d = trNormalize(durum);
      if (d.includes("gayrifaal") || d.includes("kırık") || d.includes("kirik")) return "#dc2626";
      if (d.includes("faal")) return "#16a34a";
      if (d.includes("peyzaj")) return "#d97706";
      if (d.includes("bakım") || d.includes("bakim")) return "#2563eb";
      if (d.includes("kontrol edilemedi")) return "#64748b";
      return "#475569";
    }

    function formatNowTimestamp() {
      const now = new Date();
      const dd = String(now.getDate()).padStart(2, "0");
      const mm = String(now.getMonth() + 1).padStart(2, "0");
      const yyyy = now.getFullYear();
      const hh = String(now.getHours()).padStart(2, "0");
      const min = String(now.getMinutes()).padStart(2, "0");
      return `${dd}.${mm}.${yyyy} - ${hh}:${min}`;
    }

    function formatDisplayDateTime(val) {
      if (!val) return "-";
      const s = String(val).trim();
      if (s.indexOf("GMT") !== -1) {
        const parsed = new Date(s);
        if (!isNaN(parsed.getTime())) {
          const dd = String(parsed.getDate()).padStart(2, "0");
          const mm = String(parsed.getMonth() + 1).padStart(2, "0");
          const yyyy = parsed.getFullYear();
          const hh = String(parsed.getHours()).padStart(2, "0");
          const min = String(parsed.getMinutes()).padStart(2, "0");
          return `${dd}.${mm}.${yyyy} - ${hh}:${min}`;
        }
      }
      return s;
    }

    function parseRecordDate(str) {
      const clean = formatDisplayDateTime(str);
      if (!clean || clean === "-") return 0;
      const m = String(clean).match(/(\d{1,2})\.(\d{1,2})\.(\d{4})\s*-\s*(\d{1,2}):(\d{1,2})/);
      if (m) {
        return new Date(Number(m[3]), Number(m[2]) - 1, Number(m[1]), Number(m[4]), Number(m[5])).getTime();
      }
      const parsed = Date.parse(clean);
      return isNaN(parsed) ? 0 : parsed;
    }

    function updateAutoSiraNo() {
      if (document.getElementById("editRowIndex").value !== "") return;
      let maxNum = 0;
      records.forEach(r => {
        const s = String(r["SIRA NO"] || "").trim().toUpperCase();
        const match = s.match(/^HDR-(\d+)$/);
        if (match) {
          const n = parseInt(match[1], 10);
          if (!isNaN(n) && n > maxNum) maxNum = n;
        }
      });
      document.getElementById("siraNo").value = `HDR-${maxNum + 1}`;
    }

    function initMap() {
      map = L.map("map").setView([36.995, 35.435], 13);
      L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
        maxZoom: 19,
        attribution: "© OpenStreetMap"
      }).addTo(map);
      markersLayer = L.layerGroup().addTo(map);
    }

    function populateDropdowns() {
      fillSelect("bolge", tanimlar.BOLGE, "Bölge Seçin");
      fillSelect("tur", tanimlar.TUR, "Tür Seçin");
      fillSelect("durum", tanimlar.DURUM, "Durum Seçin");
      fillSelect("basinc", tanimlar.BASINC, "Basınç Seçin");
      fillSelect("marka", tanimlar.MARKA, "Marka Seçin");

      fillSelect("filterBolge", tanimlar.BOLGE, "Tüm Bölgeler", true);
      fillSelect("filterDurum", tanimlar.DURUM, "Tüm Durumlar", true);
      fillSelect("filterTur", tanimlar.TUR, "Tüm Türler", true);
      fillSelect("filterBasinc", tanimlar.BASINC, "Tüm Basınçlar", true);
      fillSelect("filterMarka", tanimlar.MARKA, "Tüm Markalar", true);

      const pBox = document.getElementById("personelContainer");
      pBox.innerHTML = "";
      (tanimlar.PERSONEL || []).forEach(p => {
        const lbl = document.createElement("label");
        lbl.className = "personel-item";
        lbl.innerHTML = `<input type="checkbox" name="personelChk" value="${p}"> <span>${p}</span>`;
        pBox.appendChild(lbl);
      });
    }

    function fillSelect(id, items, placeholder, keepEmpty = false) {
      const sel = document.getElementById(id);
      const prev = sel.value;
      sel.innerHTML = `<option value="">${placeholder}</option>`;
      (items || []).forEach((item, idx) => {
        const opt = document.createElement("option");
        opt.value = `${item}__${idx}`;
        opt.setAttribute("data-val", item);
        opt.textContent = item;
        sel.appendChild(opt);
      });
      if (prev) {
        const matched = Array.from(sel.options).find(o => o.value === prev || o.getAttribute("data-val") === prev);
        if (matched) sel.value = matched.value;
        else if (keepEmpty) sel.value = "";
      } else if (keepEmpty) {
        sel.value = "";
      }
    }

    function getSelectValue(id) {
      const sel = document.getElementById(id);
      const opt = sel.options[sel.selectedIndex];
      if (!opt || !opt.value) return "";
      return opt.getAttribute("data-val") || opt.value;
    }

    function setSelectByText(id, val) {
      const sel = document.getElementById(id);
      const target = String(val || "").trim();
      if (!target) {
        sel.value = "";
        return;
      }
      const matched = Array.from(sel.options).find(o => o.getAttribute("data-val") === target || o.value === target);
      sel.value = matched ? matched.value : "";
    }

    async function loadFromSheet() {
      const st = document.getElementById("syncStatus");
      st.textContent = "Senkronize ediliyor...";
      try {
        const res = await fetch(`${SCRIPT_URL}?action=getAll&t=${Date.now()}`);
        const data = await res.json();
        if (data.tanimlar) {
          if (data.tanimlar.TUR?.length) tanimlar.TUR = data.tanimlar.TUR;
          if (data.tanimlar.DURUM?.length) tanimlar.DURUM = data.tanimlar.DURUM;
          if (data.tanimlar.BASINC?.length) tanimlar.BASINC = data.tanimlar.BASINC;
          if (data.tanimlar.PERSONEL?.length) tanimlar.PERSONEL = data.tanimlar.PERSONEL;
          if (data.tanimlar.MARKA?.length) tanimlar.MARKA = data.tanimlar.MARKA;
          if (data.tanimlar.BOLGE?.length) tanimlar.BOLGE = data.tanimlar.BOLGE;
          if (data.tanimlar.SIFRE_HASH) activePassHash = data.tanimlar.SIFRE_HASH;
          populateDropdowns();
        }
        records = Array.isArray(data.records) ? data.records : [];
        st.textContent = `Çevrimiçi (${records.length} kayıt)`;
        updateAutoSiraNo();
        renderMapPins();
        renderRecords();
      } catch (err) {
        st.textContent = "Bağlantı Hatası";
      }
    }

    function parseCoords(str) {
      if (!str) return null;
      const parts = String(str).split(",").map(s => parseFloat(s.trim()));
      if (parts.length === 2 && !isNaN(parts[0]) && !isNaN(parts[1])) {
        return { lat: parts[0], lng: parts[1] };
      }
      return null;
    }

    function renderMapPins() {
      markersLayer.clearLayers();
      const bounds = [];
      records.forEach(r => {
        const c = parseCoords(r["KONUM"]);
        if (!c) return;
        const color = getStatusColor(r["DURUM"]);
        const marker = L.circleMarker([c.lat, c.lng], {
          radius: 8,
          fillColor: color,
          color: "#ffffff",
          weight: 2,
          opacity: 1,
          fillOpacity: 0.92
        });
        marker.bindPopup(`
          <div style="font-size:12px;line-height:1.4;">
            <strong>${r["SIRA NO"] || "-"}</strong> • ${r["TÜR"] || ""}<br>
            <b>Bölge:</b> ${r["BÖLGE"] || "-"}<br>
            <b>Adres:</b> ${r["ADRES"] || "-"}<br>
            <b>Durum:</b> ${r["DURUM"] || "-"} (${r["BASINC"] || "-"})<br>
            <b>Marka:</b> ${r["MARKA"] || "-"}
          </div>
        `);
        marker.addTo(markersLayer);
        bounds.push([c.lat, c.lng]);
      });
      if (userCoords) bounds.push([userCoords.lat, userCoords.lng]);
      if (bounds.length > 0) {
        map.fitBounds(bounds, { padding: [22, 22], maxZoom: 15 });
      }
    }

    function centerMap() {
      if (userCoords) {
        map.setView([userCoords.lat, userCoords.lng], 15);
      } else {
        renderMapPins();
      }
    }

    function getCurrentLocation(fillInput = false) {
      if (!navigator.geolocation) {
        alert("Tarayıcınız konum özelliğini desteklemiyor.");
        return;
      }
      navigator.geolocation.getCurrentPosition(pos => {
        userCoords = { lat: pos.coords.latitude, lng: pos.coords.longitude };
        if (fillInput) {
          document.getElementById("konum").value = `${userCoords.lat.toFixed(6)}, ${userCoords.lng.toFixed(6)}`;
        }
        if (userMarker) map.removeLayer(userMarker);
        userMarker = L.marker([userCoords.lat, userCoords.lng]).addTo(map)
          .bindPopup("<b>Mevcut Konumunuz</b>").openPopup();
        map.setView([userCoords.lat, userCoords.lng], 15);
      }, () => {
        alert("Konum izni alınamadı. Lütfen konum servisini açın.");
      }, { enableHighAccuracy: true, timeout: 10000 });
    }

    function openGoogleMapsNavigation(targetLat, targetLng) {
      const dest = `${targetLat},${targetLng}`;
      const launchNav = (originStr) => {
        const url = originStr
          ? `https://www.google.com/maps/dir/?api=1&origin=${encodeURIComponent(originStr)}&destination=${encodeURIComponent(dest)}&travelmode=driving`
          : `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(dest)}&travelmode=driving`;
        window.open(url, "_blank", "noopener,noreferrer");
      };

      if (!navigator.geolocation) {
        launchNav(userCoords ? `${userCoords.lat},${userCoords.lng}` : "");
        return;
      }

      navigator.geolocation.getCurrentPosition(
        pos => {
          userCoords = { lat: pos.coords.latitude, lng: pos.coords.longitude };
          launchNav(`${userCoords.lat},${userCoords.lng}`);
        },
        () => {
          launchNav(userCoords ? `${userCoords.lat},${userCoords.lng}` : "");
        },
        { enableHighAccuracy: true, timeout: 8000 }
      );
    }

    function getSelectedPersonel() {
      return Array.from(document.querySelectorAll('input[name="personelChk"]:checked'))
        .map(cb => cb.value).join(", ");
    }

    function setSelectedPersonel(valStr) {
      const list = String(valStr || "").split(",").map(s => s.trim());
      document.querySelectorAll('input[name="personelChk"]').forEach(cb => {
        cb.checked = list.includes(cb.value);
      });
    }

    async function handleFormSubmit(e) {
      e.preventDefault();
      const personel = getSelectedPersonel();
      if (!personel) {
        alert("Lütfen en az bir personel seçiniz.");
        return;
      }

      const editIdx = document.getElementById("editRowIndex").value;
      const payload = {
        "SIRA NO": document.getElementById("siraNo").value.trim(),
        "KONUM": document.getElementById("konum").value.trim(),
        "ADRES": document.getElementById("adres").value.trim(),
        "BÖLGE": getSelectValue("bolge"),
        "TÜR": getSelectValue("tur"),
        "DURUM": getSelectValue("durum"),
        "BASINC": getSelectValue("basinc"),
        "PERSONEL": personel,
        "AÇIKLAMA": document.getElementById("aciklama").value.trim(),
        "MARKA": getSelectValue("marka"),
        "SAAT/TARİH": formatNowTimestamp()
      };

      if (editIdx !== "") {
        pendingAction = { type: "saveEdit", rowIndex: Number(editIdx), payload };
        openAuthModal("Değişikliği Kaydetmek İçin Şifre");
        return;
      }

      await sendToSheet("add", payload);
      resetForm();
    }

    async function sendToSheet(action, payload, rowIndex = null) {
      const st = document.getElementById("syncStatus");
      st.textContent = "İşleniyor...";
      try {
        await fetch(SCRIPT_URL, {
          method: "POST",
          mode: "no-cors",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify({ action, rowIndex, data: payload })
        });
        setTimeout(() => loadFromSheet(), 900);
      } catch (err) {
        alert("Google Sheet'e gönderilirken hata oluştu.");
        st.textContent = "Hata";
      }
    }

    function startEdit(rowIndex) {
      const rec = records.find(r => r._rowIndex === rowIndex);
      if (!rec) return;
      document.getElementById("editRowIndex").value = rowIndex;
      document.getElementById("formTitle").textContent = `KAYIT DÜZENLE (${rec["SIRA NO"] || ""})`;
      document.getElementById("siraNo").value = rec["SIRA NO"] || "";
      document.getElementById("konum").value = rec["KONUM"] || "";
      document.getElementById("adres").value = rec["ADRES"] || "";
      setSelectByText("bolge", rec["BÖLGE"] || "");
      setSelectByText("tur", rec["TÜR"] || "");
      setSelectByText("durum", rec["DURUM"] || "");
      setSelectByText("basinc", rec["BASINC"] || "");
      setSelectByText("marka", rec["MARKA"] || "");
      document.getElementById("aciklama").value = rec["AÇIKLAMA"] || "";
      setSelectedPersonel(rec["PERSONEL"] || "");

      document.getElementById("submitBtn").textContent = "✅ Değişikliği Kaydet";
      document.getElementById("cancelEditBtn").style.display = "inline-flex";
      document.getElementById("hidrantForm").scrollIntoView({ behavior: "smooth" });
    }

    function resetForm() {
      document.getElementById("hidrantForm").reset();
      document.getElementById("editRowIndex").value = "";
      document.getElementById("formTitle").textContent = "YENİ HİDRANT KONTROL KAYDI";
      document.getElementById("submitBtn").textContent = "💾 Kaydet";
      document.getElementById("cancelEditBtn").style.display = "none";
      setSelectedPersonel("");
      updateAutoSiraNo();
    }

    function requestProtectedAction(type, rowIndex = null) {
      pendingAction = { type, rowIndex };
      const titles = {
        delete: "Kaydı Silmek İçin Şifre",
        pdf: "PDF Çıktısı İçin Şifre",
        excel: "Excel Çıktısı İçin Şifre"
      };
      openAuthModal(titles[type] || "Yetkili Şifresi");
    }

    function openAuthModal(title) {
      document.getElementById("authModalTitle").textContent = title;
      const inp = document.getElementById("authPasswordInput");
      inp.value = "";
      document.getElementById("authModal").style.display = "flex";
      setTimeout(() => inp.focus(), 100);
    }

    function closeAuthModal() {
      document.getElementById("authModal").style.display = "none";
      pendingAction = null;
    }

    async function confirmProtectedAction() {
      const val = document.getElementById("authPasswordInput").value;
      if (!verifyPass(val)) {
        alert("Hatalı şifre!");
        document.getElementById("authPasswordInput").value = "";
        return;
      }
      const act = pendingAction;
      closeAuthModal();
      if (!act) return;

      if (act.type === "saveEdit") {
        await sendToSheet("update", act.payload, act.rowIndex);
        resetForm();
      } else if (act.type === "delete") {
        await sendToSheet("delete", {}, act.rowIndex);
      } else if (act.type === "pdf") {
        window.print();
      } else if (act.type === "excel") {
        exportToExcel();
      }
    }

    function getFilteredRecords() {
      const q = trNormalize((document.getElementById("searchInput").value || "").trim());
      const fBolge = getSelectValue("filterBolge");
      const fDurum = getSelectValue("filterDurum");
      const fTur = getSelectValue("filterTur");
      const fBasinc = getSelectValue("filterBasinc");
      const fMarka = getSelectValue("filterMarka");

      return records
        .filter(r => {
          if (fBolge && r["BÖLGE"] !== fBolge) return false;
          if (fDurum && r["DURUM"] !== fDurum) return false;
          if (fTur && r["TÜR"] !== fTur) return false;
          if (fBasinc && r["BASINC"] !== fBasinc) return false;
          if (fMarka && r["MARKA"] !== fMarka) return false;
          if (q) {
            const hay = trNormalize(Object.values(r).join(" "));
            if (!hay.includes(q)) return false;
          }
          return true;
        })
        .sort((a, b) => {
          const rowDiff = (Number(b._rowIndex) || 0) - (Number(a._rowIndex) || 0);
          if (rowDiff !== 0) return rowDiff;
          return parseRecordDate(b["SAAT/TARİH"]) - parseRecordDate(a["SAAT/TARİH"]);
        });
    }

    function clearFilters() {
      document.getElementById("searchInput").value = "";
      document.getElementById("filterBolge").value = "";
      document.getElementById("filterDurum").value = "";
      document.getElementById("filterTur").value = "";
      document.getElementById("filterBasinc").value = "";
      document.getElementById("filterMarka").value = "";
      renderRecords();
    }

    function renderRecords() {
      const list = getFilteredRecords();
      document.getElementById("totalCount").textContent = list.length;
      const container = document.getElementById("recordsList");

      if (list.length === 0) {
        container.innerHTML = `<div style="text-align:center;color:#64748b;padding:12px;">Kayıt bulunamadı.</div>`;
        return;
      }

      container.innerHTML = list.map(r => {
        const c = parseCoords(r["KONUM"]);
        const navBtn = c
          ? `<button type="button" class="btn-blue btn-sm" onclick="openGoogleMapsNavigation(${c.lat}, ${c.lng})">📍 Harita</button>`
          : "";
        const cleanSaatTarih = formatDisplayDateTime(r["SAAT/TARİH"] || "");
        return `
          <div class="record-card">
            <div class="record-top">
              <div>
                <span class="sira-tag">${r["SIRA NO"] || "-"}</span>
                <strong style="margin-left:4px;">${r["BÖLGE"] || ""} • ${r["TÜR"] || ""}</strong>
              </div>
              <span class="durum-pill" style="background:${getStatusColor(r["DURUM"])}">${r["DURUM"] || "-"}</span>
            </div>
            <div class="record-meta">
              <b>Adres:</b> ${r["ADRES"] || "-"}<br>
              <b>Basınç:</b> ${r["BASINC"] || "-"} • <b>Marka:</b> ${r["MARKA"] || "-"}<br>
              ${r["KONUM"] ? `<b>Konum:</b> ${r["KONUM"]}<br>` : ""}
              <b>Personel:</b> ${r["PERSONEL"] || "-"}<br>
              ${r["AÇIKLAMA"] ? `<b>Açıklama:</b> ${r["AÇIKLAMA"]}<br>` : ""}
              <b>Saat/Tarih:</b> ${cleanSaatTarih}
            </div>
            <div class="record-actions no-print">
              ${navBtn}
              <button type="button" class="btn-outline btn-sm" onclick="startEdit(${r._rowIndex})">✏️ Düzenle</button>
              <button type="button" class="btn-red btn-sm" onclick="requestProtectedAction('delete', ${r._rowIndex})">🗑️ Sil</button>
            </div>
          </div>
        `;
      }).join("");
    }

    function exportToExcel() {
      const list = getFilteredRecords().map(r => ({
        "SIRA NO": r["SIRA NO"] || "",
        "KONUM": r["KONUM"] || "",
        "ADRES": r["ADRES"] || "",
        "BÖLGE": r["BÖLGE"] || "",
        "TÜR": r["TÜR"] || "",
        "DURUM": r["DURUM"] || "",
        "BASINC": r["BASINC"] || "",
        "PERSONEL": r["PERSONEL"] || "",
        "AÇIKLAMA": r["AÇIKLAMA"] || "",
        "MARKA": r["MARKA"] || "",
        "SAAT/TARİH": formatDisplayDateTime(r["SAAT/TARİH"] || "")
      }));
      const ws = XLSX.utils.json_to_sheet(list);
      const wb = XLSX.utils.book_new();
      XLSX.utils.book_append_sheet(wb, ws, "Hidrant_Kontrolleri");
      XLSX.writeFile(wb, `Hidrant_Kontrol_${new Date().toISOString().slice(0, 10)}.xlsx`);
    }

    window.addEventListener("DOMContentLoaded", () => {
      document.getElementById("searchInput").value = "";
      updateAutoSiraNo();
      initMap();
      populateDropdowns();
      loadFromSheet();
    });
  </script>
</body>
</html>


<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>A Vardiyası İtfaiye Hidrant Takip Ekranı</title>
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" />
    <style>
        :root {
            --primary: #d32f2f;
            --primary-dark: #9a0007;
            --bg: #f4f6f9;
            --card: #ffffff;
            --text: #1e293b;
            --border: #e2e8f0;
        }
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', system-ui, -apple-system, sans-serif; -webkit-tap-highlight-color: transparent; }
        body { background-color: var(--bg); color: var(--text); padding-bottom: 40px; }

        header {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: white;
            padding: 14px 16px;
            text-align: center;
            box-shadow: 0 2px 10px rgba(0,0,0,0.15);
            position: sticky;
            top: 0;
            z-index: 1000;
        }
        header h1 { font-size: 1.15rem; font-weight: 700; letter-spacing: 0.4px; }
        header p { font-size: 0.78rem; opacity: 0.92; margin-top: 3px; }

        .container { max-width: 1240px; margin: 14px auto; padding: 0 10px; display: grid; gap: 14px; }

        .card {
            background: var(--card);
            border-radius: 12px;
            padding: 14px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.06);
            border: 1px solid var(--border);
        }
        .card-title {
            font-size: 1.02rem;
            font-weight: 700;
            margin-bottom: 12px;
            padding-bottom: 8px;
            border-bottom: 2px solid var(--bg);
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            justify-content: space-between;
            align-items: center;
            color: var(--primary-dark);
        }
        .title-actions { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }

        #map { height: 390px; width: 100%; border-radius: 8px; z-index: 1; border: 1px solid #cbd5e1; }
        .map-controls { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 10px; justify-content: space-between; align-items: center; }
        .legend { display: flex; flex-wrap: wrap; gap: 12px; font-size: 0.82rem; font-weight: 600; }
        .legend span { display: flex; align-items: center; gap: 5px; }
        .dot { width: 12px; height: 12px; border-radius: 50%; display: inline-block; }

        .btn {
            padding: 9px 14px;
            border: none;
            border-radius: 8px;
            font-weight: 600;
            font-size: 0.85rem;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            transition: 0.2s;
            text-decoration: none;
            min-height: 36px;
        }
        .btn-primary { background: var(--primary); color: white; }
        .btn-primary:hover { background: var(--primary-dark); }
        .btn-blue { background: #0284c7; color: white; }
        .btn-blue:hover { background: #0369a1; }
        .btn-green { background: #16a34a; color: white; }
        .btn-green:hover { background: #15803d; }
        .btn-danger { background: #dc2626; color: white; }
        .btn-danger:hover { background: #b91c1c; }
        .btn-dark { background: #334155; color: white; }
        .btn-dark:hover { background: #1e293b; }
        .btn-sm { padding: 6px 10px; font-size: 0.8rem; min-height: 32px; }

        .form-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; }
        .form-group { display: flex; flex-direction: column; gap: 5px; }
        .form-group label { font-size: 0.82rem; font-weight: 600; color: #475569; }
        .form-group input, .form-group select {
            padding: 9px 10px;
            border: 1px solid #cbd5e1;
            border-radius: 8px;
            font-size: 0.92rem;
            background: #f8fafc;
        }
        .form-group input:focus, .form-group select:focus { outline: none; border-color: var(--primary); background: #fff; }

        .multi-select-box {
            border: 1px solid #cbd5e1;
            border-radius: 8px;
            padding: 10px;
            max-height: 145px;
            overflow-y: auto;
            background: #f8fafc;
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(170px, 1fr));
            gap: 8px;
        }
        .multi-select-item { display: flex; align-items: center; gap: 6px; font-size: 0.86rem; cursor: pointer; }

        .nearby-list { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 10px; }
        .nearby-item {
            border: 1px solid #e2e8f0;
            border-left: 4px solid #0284c7;
            padding: 10px 12px;
            border-radius: 8px;
            background: #f8fafc;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
        }

        .filters { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 12px; }
        .filters input, .filters select {
            padding: 8px 12px;
            border: 1px solid #cbd5e1;
            border-radius: 8px;
            font-size: 0.88rem;
            flex: 1;
            min-width: 160px;
            background: #fff;
        }

        .table-responsive { overflow-x: auto; -webkit-overflow-scrolling: touch; }
        table { width: 100%; border-collapse: collapse; font-size: 0.85rem; }
        th, td { padding: 10px 12px; text-align: left; border-bottom: 1px solid #e2e8f0; white-space: nowrap; }
        th { background: #f1f5f9; font-weight: 700; color: #334155; }
        tr:hover { background: #f8fafc; }

        .action-btns { display: inline-flex; align-items: center; gap: 6px; }

        .badge { padding: 4px 8px; border-radius: 6px; font-size: 0.75rem; font-weight: 700; color: white; }
        .bg-faal { background: #16a34a; }
        .bg-gayrifaal { background: #dc2626; }
        .bg-peyzaj { background: #ea580c; }
        .bg-bakim { background: #0284c7; }

        #loader {
            position: fixed;
            inset: 0;
            background: rgba(255,255,255,0.88);
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 9999;
            font-weight: 700;
            color: var(--primary);
        }

        #deleteModal {
            position: fixed;
            inset: 0;
            background: rgba(15, 23, 42, 0.72);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 10000;
            padding: 16px;
        }
        .modal-box {
            background: #fff;
            border-radius: 12px;
            padding: 22px;
            width: 100%;
            max-width: 360px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            text-align: center;
        }
        .modal-box h3 { font-size: 1.08rem; color: var(--primary-dark); margin-bottom: 8px; }
        .modal-box p { font-size: 0.85rem; color: #475569; margin-bottom: 14px; }
        .modal-box input {
            width: 100%;
            padding: 10px 12px;
            border: 1px solid #cbd5e1;
            border-radius: 8px;
            font-size: 16px;
            text-align: center;
            letter-spacing: 3px;
            margin-bottom: 14px;
        }
        .modal-actions { display: flex; gap: 8px; justify-content: center; }
        .modal-actions .btn { flex: 1; justify-content: center; }

        @media (max-width: 768px) {
            header h1 { font-size: 1.02rem; }
            header p { font-size: 0.74rem; }
            #map { height: 310px; }
            .form-grid { grid-template-columns: 1fr; }
            .multi-select-box { grid-template-columns: 1fr 1fr; max-height: 160px; }
            .form-group input,
            .form-group select,
            .filters input,
            .filters select { font-size: 16px; padding: 10px 12px; }
            .title-actions { width: 100%; justify-content: flex-start; }
            #kayitForm button[type="submit"] { width: 100%; }
        }
    </style>
</head>
<body>

<div id="loader"><i class="fas fa-spinner fa-spin fa-2x" style="margin-bottom:10px;"></i> İşlem Yapılıyor...</div>

<div id="deleteModal">
    <div class="modal-box">
        <h3><i class="fas fa-trash-alt"></i> Kayıt Silme Onayı</h3>
        <p><strong id="deleteTargetLabel"></strong> kaydını Google Sheets'ten kalıcı olarak silmek için şifreyi girin.</p>
        <input type="password" id="deletePasswordInput" placeholder="••••••" autocomplete="off">
        <div class="modal-actions">
            <button type="button" class="btn" style="background:#e2e8f0; color:#1e293b;" onclick="closeDeleteModal()">Vazgeç</button>
            <button type="button" class="btn btn-danger" onclick="confirmDeleteRecord()"><i class="fas fa-check"></i> Sil</button>
        </div>
    </div>
</div>

<header>
    <h1><i class="fas fa-fire-extinguisher"></i> A VARDİYASI HİDRANT TAKİP EKRANI</h1>
    <p>Hidrant ve Acil Dolum İstasyonu Kayıt, Harita ve Navigasyon Sistemi</p>
</header>

<div class="container">

    <div class="card">
        <div class="card-title">
            <span><i class="fas fa-map-marked-alt"></i> Canlı Hidrant & Vana Haritası</span>
            <button class="btn btn-blue btn-sm" onclick="getUserLocation(true)"><i class="fas fa-location-crosshairs"></i> Konumumu Bul (3 KM Tara)</button>
        </div>
        <div class="map-controls">
            <div class="legend">
                <span><i class="dot" style="background:#16a34a;"></i> Faal</span>
                <span><i class="dot" style="background:#dc2626;"></i> Gayrifaal</span>
                <span><i class="dot" style="background:#ea580c;"></i> Peyzaj</span>
                <span><i class="dot" style="background:#0284c7;"></i> Bakım gerekli</span>
            </div>
            <small style="color:#64748b;">*Haritaya tıklayarak koordinat seçebilirsiniz.</small>
        </div>
        <div id="map"></div>
    </div>

    <div class="card" id="nearbyCard" style="display:none;">
        <div class="card-title">
            <span><i class="fas fa-radar"></i> Mevcut Konumunuza En Yakın Noktalar (3 KM Çapı)</span>
            <span id="nearbyCount" class="badge bg-bakim">0 Nokta</span>
        </div>
        <div class="nearby-list" id="nearbyList"></div>
    </div>

    <div class="card">
        <div class="card-title">
            <span><i class="fas fa-plus-circle"></i> Yeni Hidrant / Acil Dolum Kaydı</span>
            <button type="button" class="btn btn-green btn-sm" onclick="fillFormLocation()"><i class="fas fa-map-pin"></i> Mevcut Konumumu Forma Aktar</button>
        </div>
        <form id="kayitForm">
            <div class="form-grid">
                <div class="form-group">
                    <label>BÖLGE *</label>
                    <select id="BÖLGE" required><option value="">Seçiniz...</option></select>
                </div>
                <div class="form-group">
                    <label>TÜR *</label>
                    <select id="TÜR" required><option value="">Seçiniz...</option></select>
                </div>
                <div class="form-group">
                    <label>DURUM *</label>
                    <select id="DURUM" required><option value="">Seçiniz...</option></select>
                </div>
                <div class="form-group">
                    <label>KONUM (Enlem, Boylam) *</label>
                    <input type="text" id="KONUM" placeholder="Örn: 37.012345, 35.456789" required>
                </div>
                <div class="form-group">
                    <label>BASINC</label>
                    <select id="BASINC"><option value="">Seçiniz...</option></select>
                </div>
                <div class="form-group">
                    <label>MARKA</label>
                    <select id="MARKA"><option value="">Seçiniz...</option></select>
                </div>
                <div class="form-group" style="grid-column: 1 / -1;">
                    <label>ADRES *</label>
                    <input type="text" id="ADRES" placeholder="Cadde, sokak, parsel veya tesis tarifi..." required>
                </div>
                <div class="form-group" style="grid-column: 1 / -1;">
                    <label>PERSONEL (Birden fazla seçilebilir) *</label>
                    <div class="multi-select-box" id="personelContainer">Yükleniyor...</div>
                </div>
                <div class="form-group" style="grid-column: 1 / -1;">
                    <label>AÇIKLAMA</label>
                    <input type="text" id="AÇIKLAMA" placeholder="Varsa arıza detayı veya ek not...">
                </div>
            </div>
            <div style="margin-top: 14px; text-align: right;">
                <button type="submit" class="btn btn-primary"><i class="fas fa-save"></i> Google Sheets'e Kaydet</button>
            </div>
        </form>
    </div>

    <div class="card">
        <div class="card-title">
            <span><i class="fas fa-list"></i> Kayıtlı Hidrant ve Dolum Noktaları</span>
            <div class="title-actions">
                <button type="button" class="btn btn-dark btn-sm" onclick="printRecordsPdf()"><i class="fas fa-file-pdf"></i> PDF / Yazdır</button>
                <button type="button" class="btn btn-sm" style="background:#e2e8f0;" onclick="loadData()"><i class="fas fa-sync"></i> Yenile</button>
            </div>
        </div>
        <div class="filters">
            <input type="text" id="searchInput" placeholder="Sıra No, Adres, Personel veya Marka ara..." onkeyup="filterTable()">
            <select id="filterBolge" onchange="filterTable()"><option value="">Tüm Bölgeler</option></select>
            <select id="filterDurum" onchange="filterTable()"><option value="">Tüm Durumlar</option></select>
        </div>
        <div class="table-responsive">
            <table id="dataTable">
                <thead>
                    <tr>
                        <th>SIRA NO</th>
                        <th>BÖLGE</th>
                        <th>TÜR</th>
                        <th>DURUM</th>
                        <th>BASINC</th>
                        <th>MARKA</th>
                        <th>ADRES</th>
                        <th>PERSONEL</th>
                        <th>AÇIKLAMA</th>
                        <th>TARİH / SAAT</th>
                        <th>İŞLEM</th>
                    </tr>
                </thead>
                <tbody id="tableBody"></tbody>
            </table>
        </div>
    </div>

</div>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
    const SCRIPT_URL = "https://script.google.com/macros/s/AKfycbzRsyrKap5Jm9l0iFFxV333keuaD0--DNeAMjnOWgAf-rkZq7awBTA-ZAnnmQw9cwEHUg/exec";

    let allRecords = [];
    let currentFilteredRecords = [];
    let definitions = {};
    let map, markersLayer, userMarker, userCircle;
    let userCoords = null;
    let pendingDeleteItem = null;

    function initMap() {
        map = L.map('map').setView([37.025, 35.485], 13);
        L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
            attribution: '&copy; OpenStreetMap'
        }).addTo(map);
        markersLayer = L.layerGroup().addTo(map);

        map.on('click', function(e) {
            const lat = e.latlng.lat.toFixed(6);
            const lng = e.latlng.lng.toFixed(6);
            document.getElementById('KONUM').value = `${lat}, ${lng}`;
        });
    }

    function getMarkerIcon(durum) {
        let color = '#16a34a';
        const d = (durum || "").toUpperCase();
        if (d.includes("GAYRİ") || d.includes("GAYRI")) color = '#dc2626';
        else if (d.includes("PEYZAJ")) color = '#ea580c';
        else if (d.includes("BAKIM")) color = '#0284c7';

        return L.divIcon({
            className: 'custom-pin',
            html: `<div style="background-color:${color}; width:18px; height:18px; border-radius:50%; border:3px solid white; box-shadow:0 0 6px rgba(0,0,0,0.5);"></div>`,
            iconSize: [18, 18],
            iconAnchor: [9, 9]
        });
    }

    async function loadData() {
        document.getElementById('loader').style.display = 'flex';
        try {
            const response = await fetch(SCRIPT_URL);
            const data = await response.json();

            if (data.status === "success") {
                allRecords = data.kayitlar || [];
                definitions = data.tanimlamalar || {};
                populateDropdowns(definitions);
                calculateNearbyHydrants();
                filterTable();
            } else {
                alert("Veri okuma hatası: " + (data.message || ""));
            }
        } catch (err) {
            alert("Veriler çekilirken hata oluştu. Script URL ve yayın izinlerini kontrol edin.");
            console.error(err);
        } finally {
            document.getElementById('loader').style.display = 'none';
        }
    }

    function populateDropdowns(tanimlar) {
        const selectFields = ["BÖLGE", "TÜR", "DURUM", "BASINC", "MARKA"];
        selectFields.forEach(field => {
            const el = document.getElementById(field);
            if (!el) return;
            const prevVal = el.value;
            el.innerHTML = `<option value="">Seçiniz...</option>`;
            if (Array.isArray(tanimlar[field])) {
                tanimlar[field].forEach(val => {
                    el.innerHTML += `<option value="${val}">${val}</option>`;
                });
            }
            if (prevVal) el.value = prevVal;
        });

        const filterBolge = document.getElementById("filterBolge");
        const prevBolge = filterBolge.value;
        filterBolge.innerHTML = `<option value="">Tüm Bölgeler</option>`;
        if (Array.isArray(tanimlar["BÖLGE"])) {
            tanimlar["BÖLGE"].forEach(val => {
                filterBolge.innerHTML += `<option value="${val}">${val}</option>`;
            });
        }
        filterBolge.value = prevBolge;

        const filterDurum = document.getElementById("filterDurum");
        const prevDurum = filterDurum.value;
        filterDurum.innerHTML = `<option value="">Tüm Durumlar</option>`;
        if (Array.isArray(tanimlar["DURUM"])) {
            tanimlar["DURUM"].forEach(val => {
                filterDurum.innerHTML += `<option value="${val}">${val}</option>`;
            });
        }
        filterDurum.value = prevDurum;

        const pContainer = document.getElementById("personelContainer");
        const checkedPrev = Array.from(document.querySelectorAll('input[name="personelCheck"]:checked')).map(cb => cb.value);
        pContainer.innerHTML = "";
        if (Array.isArray(tanimlar["PERSONEL"]) && tanimlar["PERSONEL"].length > 0) {
            tanimlar["PERSONEL"].forEach(p => {
                const isChecked = checkedPrev.includes(p) ? "checked" : "";
                pContainer.innerHTML += `
                    <label class="multi-select-item">
                        <input type="checkbox" name="personelCheck" value="${p}" ${isChecked}> ${p}
                    </label>
                `;
            });
        } else {
            pContainer.innerHTML = `<span style="font-size:0.82rem; color:#64748b;">Tanimlar sayfasında PERSONEL listesi bulunamadı.</span>`;
        }
    }

    function parseCoords(konumStr) {
        if (!konumStr) return null;
        const clean = konumStr.toString().replace(/;/g, ",");
        const parts = clean.split(",").map(s => parseFloat(s.trim()));
        if (parts.length >= 2 && !isNaN(parts[0]) && !isNaN(parts[1])) {
            return { lat: parts[0], lng: parts[1] };
        }
        return null;
    }

    function escapeAttr(val) {
        return (val || "").toString().replace(/&/g, "&amp;").replace(/"/g, "&quot;").replace(/'/g, "&#39;");
    }

    function escapeHtml(val) {
        return (val || "").toString()
            .replace(/&/g, "&amp;")
            .replace(/</g, "&lt;")
            .replace(/>/g, "&gt;")
            .replace(/"/g, "&quot;")
            .replace(/'/g, "&#39;");
    }

    function renderTableAndMap(records) {
        currentFilteredRecords = records;
        const tbody = document.getElementById("tableBody");
        tbody.innerHTML = "";
        markersLayer.clearLayers();

        records.forEach(row => {
            const durum = (row["DURUM"] || "").toString().toUpperCase();
            let badgeClass = "bg-faal";
            if (durum.includes("GAYRİ") || durum.includes("GAYRI")) badgeClass = "bg-gayrifaal";
            else if (durum.includes("PEYZAJ")) badgeClass = "bg-peyzaj";
            else if (durum.includes("BAKIM")) badgeClass = "bg-bakim";

            let navBtn = "";
            const coords = parseCoords(row["KONUM"]);
            if (coords) {
                const originParam = userCoords ? `&origin=${userCoords.lat},${userCoords.lng}` : "";
                const mapUrl = `https://www.google.com/maps/dir/?api=1${originParam}&destination=${coords.lat},${coords.lng}&travelmode=driving`;
                navBtn = `<a href="${mapUrl}" target="_blank" class="btn btn-blue btn-sm"><i class="fas fa-directions"></i> Git</a>`;

                const marker = L.marker([coords.lat, coords.lng], { icon: getMarkerIcon(row["DURUM"]) });
                marker.bindPopup(`
                    <b>${row["SIRA NO"] || ""} - ${row["TÜR"] || ""}</b><br>
                    <b>Bölge:</b> ${row["BÖLGE"] || "-"}<br>
                    <b>Durum:</b> ${row["DURUM"] || "-"}<br>
                    <b>Basınç:</b> ${row["BASINC"] || "-"}<br>
                    <b>Marka:</b> ${row["MARKA"] || "-"}<br>
                    <b>Adres:</b> ${row["ADRES"] || "-"}<br><br>
                    <a href="${mapUrl}" target="_blank" class="btn btn-blue btn-sm" style="color:white; width:100%; justify-content:center;">
                        <i class="fas fa-location-arrow"></i> En Kısa Yoldan Git
                    </a>
                `);
                markersLayer.addLayer(marker);
            }

            const rowIndex = row["_rowIndex"] || "";
            const siraNo = escapeAttr(row["SIRA NO"] || "");
            const delBtn = `<button type="button" class="btn btn-danger btn-sm" onclick="openDeleteModal('${rowIndex}', '${siraNo}')"><i class="fas fa-trash"></i> Sil</button>`;

            tbody.innerHTML += `
                <tr>
                    <td><strong>${row["SIRA NO"] || ""}</strong></td>
                    <td>${row["BÖLGE"] || ""}</td>
                    <td>${row["TÜR"] || ""}</td>
                    <td><span class="badge ${badgeClass}">${row["DURUM"] || ""}</span></td>
                    <td>${row["BASINC"] || "-"}</td>
                    <td>${row["MARKA"] || "-"}</td>
                    <td>${row["ADRES"] || ""}</td>
                    <td>${row["PERSONEL"] || ""}</td>
                    <td>${row["AÇIKLAMA"] || ""}</td>
                    <td>${row["TARİH"] || ""} ${row["SAAT"] || ""}</td>
                    <td><div class="action-btns">${navBtn}${delBtn}</div></td>
                </tr>
            `;
        });
    }

    function printRecordsPdf() {
        const records = currentFilteredRecords.length > 0 || document.getElementById("searchInput").value.trim() || document.getElementById("filterBolge").value || document.getElementById("filterDurum").value
            ? currentFilteredRecords
            : allRecords;

        if (!records || records.length === 0) {
            alert("Yazdırılacak kayıt bulunamadı.");
            return;
        }

        const bolgeFilter = document.getElementById("filterBolge").value || "Tüm Bölgeler";
        const durumFilter = document.getElementById("filterDurum").value || "Tüm Durumlar";
        const searchFilter = document.getElementById("searchInput").value.trim() || "-";
        const nowText = new Date().toLocaleString("tr-TR");

        const rowsHtml = records.map((row, idx) => `
            <tr>
                <td>${idx + 1}</td>
                <td><strong>${escapeHtml(row["SIRA NO"] || "")}</strong></td>
                <td>${escapeHtml(row["BÖLGE"] || "")}</td>
                <td>${escapeHtml(row["TÜR"] || "")}</td>
                <td>${escapeHtml(row["DURUM"] || "")}</td>
                <td>${escapeHtml(row["BASINC"] || "-")}</td>
                <td>${escapeHtml(row["MARKA"] || "-")}</td>
                <td>${escapeHtml(row["ADRES"] || "")}</td>
                <td>${escapeHtml(row["PERSONEL"] || "")}</td>
                <td>${escapeHtml(row["AÇIKLAMA"] || "")}</td>
                <td>${escapeHtml(row["TARİH"] || "")} ${escapeHtml(row["SAAT"] || "")}</td>
            </tr>
        `).join("");

        const printWin = window.open("", "_blank", "width=1100,height=750");
        if (!printWin) {
            alert("Açılır pencere engellendi. Lütfen tarayıcıda açılır pencerelere izin verin.");
            return;
        }

        printWin.document.write(`
            <!DOCTYPE html>
            <html lang="tr">
            <head>
                <meta charset="UTF-8">
                <title>A Vardiyası Hidrant ve Dolum Kayıt Raporu</title>
                <style>
                    @page { size: A4 landscape; margin: 12mm; }
                    * { box-sizing: border-box; font-family: 'Segoe UI', Arial, sans-serif; }
                    body { color: #1e293b; margin: 0; font-size: 11px; }
                    .report-header {
                        display: flex;
                        justify-content: space-between;
                        align-items: center;
                        border-bottom: 2px solid #b91c1c;
                        padding-bottom: 8px;
                        margin-bottom: 10px;
                    }
                    .report-header h1 { font-size: 16px; color: #991b1b; margin: 0; }
                    .report-meta { font-size: 10.5px; color: #475569; margin-bottom: 10px; }
                    table { width: 100%; border-collapse: collapse; }
                    th, td {
                        border: 1px solid #cbd5e1;
                        padding: 6px 7px;
                        text-align: left;
                        vertical-align: top;
                        word-break: break-word;
                    }
                    th { background: #f1f5f9; color: #0f172a; font-weight: 700; }
                    tr:nth-child(even) { background: #f8fafc; }
                    .no-print { margin-bottom: 10px; text-align: right; }
                    .no-print button {
                        background: #b91c1c;
                        color: #fff;
                        border: none;
                        padding: 7px 14px;
                        border-radius: 6px;
                        font-weight: 600;
                        cursor: pointer;
                    }
                    @media print { .no-print { display: none; } }
                </style>
            </head>
            <body>
                <div class="no-print">
                    <button onclick="window.print()">PDF Kaydet / Yazdır</button>
                </div>
                <div class="report-header">
                    <h1>A VARDİYASI İTFAİYE HİDRANT VE ACİL DOLUM KAYIT RAPORU</h1>
                    <div><strong>Toplam Kayıt:</strong> ${records.length}</div>
                </div>
                <div class="report-meta">
                    <strong>Oluşturulma:</strong> ${escapeHtml(nowText)} &nbsp;|&nbsp;
                    <strong>Bölge:</strong> ${escapeHtml(bolgeFilter)} &nbsp;|&nbsp;
                    <strong>Durum:</strong> ${escapeHtml(durumFilter)} &nbsp;|&nbsp;
                    <strong>Arama:</strong> ${escapeHtml(searchFilter)}
                </div>
                <table>
                    <thead>
                        <tr>
                            <th>#</th>
                            <th>SIRA NO</th>
                            <th>BÖLGE</th>
                            <th>TÜR</th>
                            <th>DURUM</th>
                            <th>BASINC</th>
                            <th>MARKA</th>
                            <th>ADRES</th>
                            <th>PERSONEL</th>
                            <th>AÇIKLAMA</th>
                            <th>TARİH / SAAT</th>
                        </tr>
                    </thead>
                    <tbody>${rowsHtml}</tbody>
                </table>
            </body>
            </html>
        `);
        printWin.document.close();
        printWin.focus();
        setTimeout(() => {
            printWin.print();
        }, 250);
    }

    function openDeleteModal(rowIndex, siraNo) {
        pendingDeleteItem = { rowIndex: rowIndex, siraNo: siraNo };
        document.getElementById("deleteTargetLabel").innerText = siraNo || "Seçili";
        document.getElementById("deletePasswordInput").value = "";
        document.getElementById("deleteModal").style.display = "flex";
        setTimeout(() => document.getElementById("deletePasswordInput").focus(), 50);
    }

    function closeDeleteModal() {
        pendingDeleteItem = null;
        document.getElementById("deletePasswordInput").value = "";
        document.getElementById("deleteModal").style.display = "none";
    }

    document.getElementById("deletePasswordInput").addEventListener("keydown", function(e) {
        if (e.key === "Enter") confirmDeleteRecord();
        if (e.key === "Escape") closeDeleteModal();
    });

    async function confirmDeleteRecord() {
        if (!pendingDeleteItem) return;
        const sifre = document.getElementById("deletePasswordInput").value.trim();
        if (!sifre) {
            alert("Lütfen silme şifresini giriniz!");
            return;
        }

        const target = { ...pendingDeleteItem };
        closeDeleteModal();
        document.getElementById("loader").style.display = "flex";

        try {
            const res = await fetch(SCRIPT_URL, {
                method: "POST",
                body: JSON.stringify({
                    action: "delete",
                    sifre: sifre,
                    rowIndex: target.rowIndex,
                    siraNo: target.siraNo
                })
            });
            const result = await res.json();

            if (result.status === "success") {
                alert(result.message || "Kayıt başarıyla silindi.");
                await loadData();
            } else {
                alert("Hata: " + (result.message || "Kayıt silinemedi."));
            }
        } catch (err) {
            alert("Silme işlemi sırasında bağlantı hatası oluştu.");
            console.error(err);
        } finally {
            document.getElementById("loader").style.display = "none";
        }
    }

    function getUserLocation(centerMap = true) {
        if (!navigator.geolocation) {
            if (centerMap) alert("Tarayıcınız konum özelliğini desteklemiyor.");
            return;
        }
        navigator.geolocation.getCurrentPosition(pos => {
            userCoords = { lat: pos.coords.latitude, lng: pos.coords.longitude };

            if (userMarker) map.removeLayer(userMarker);
            if (userCircle) map.removeLayer(userCircle);

            userMarker = L.marker([userCoords.lat, userCoords.lng]).addTo(map)
                .bindPopup("<b>Mevcut Konumunuz</b>").openPopup();

            userCircle = L.circle([userCoords.lat, userCoords.lng], {
                color: '#0284c7',
                fillColor: '#0284c7',
                fillOpacity: 0.1,
                radius: 3000
            }).addTo(map);

            if (centerMap) map.setView([userCoords.lat, userCoords.lng], 14);
            calculateNearbyHydrants();
            filterTable();
        }, () => {
            if (centerMap) alert("Konum alınamadı. Lütfen konum iznini açın.");
        }, { enableHighAccuracy: true });
    }

    function fillFormLocation() {
        if (!navigator.geolocation) return alert("Konum özelliği desteklenmiyor.");
        navigator.geolocation.getCurrentPosition(pos => {
            document.getElementById("KONUM").value = `${pos.coords.latitude.toFixed(6)}, ${pos.coords.longitude.toFixed(6)}`;
        }, () => alert("Konum izni gerekli."), { enableHighAccuracy: true });
    }

    function getDistanceKm(lat1, lon1, lat2, lon2) {
        const R = 6371;
        const dLat = (lat2 - lat1) * Math.PI / 180;
        const dLon = (lon2 - lon1) * Math.PI / 180;
        const a = Math.sin(dLat/2) * Math.sin(dLat/2) +
                  Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
                  Math.sin(dLon/2) * Math.sin(dLon/2);
        return R * (2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a)));
    }

    function calculateNearbyHydrants() {
        if (!userCoords) return;
        const nearby = [];

        allRecords.forEach(row => {
            const coords = parseCoords(row["KONUM"]);
            if (coords) {
                const dist = getDistanceKm(userCoords.lat, userCoords.lng, coords.lat, coords.lng);
                if (dist <= 3.0) {
                    nearby.push({ ...row, distance: dist, lat: coords.lat, lng: coords.lng });
                }
            }
        });

        nearby.sort((a, b) => a.distance - b.distance);

        const nearbyCard = document.getElementById("nearbyCard");
        const nearbyList = document.getElementById("nearbyList");
        document.getElementById("nearbyCount").innerText = `${nearby.length} Nokta`;
        nearbyCard.style.display = "block";

        if (nearby.length > 0) {
            nearbyList.innerHTML = "";
            nearby.forEach(item => {
                const mapUrl = `https://www.google.com/maps/dir/?api=1&origin=${userCoords.lat},${userCoords.lng}&destination=${item.lat},${item.lng}&travelmode=driving`;
                nearbyList.innerHTML += `
                    <div class="nearby-item">
                        <div>
                            <strong>${item["SIRA NO"] || ""}</strong> (${item["TÜR"] || ""}) - <span style="color:#0284c7; font-weight:700;">${item.distance.toFixed(2)} km</span><br>
                            <small>${item["ADRES"] || ""}</small><br>
                            <small>Durum: <b>${item["DURUM"] || "-"}</b> | Basınç: ${item["BASINC"] || "-"}</small>
                        </div>
                        <a href="${mapUrl}" target="_blank" class="btn btn-green btn-sm"><i class="fas fa-route"></i> Git</a>
                    </div>
                `;
            });
        } else {
            nearbyList.innerHTML = "<p style='font-size:0.85rem; color:#64748b;'>Mevcut konumunuza 3 km çapında kayıtlı nokta bulunamadı.</p>";
        }
    }

    function filterTable() {
        const search = document.getElementById("searchInput").value.toLowerCase().trim();
        const bolge = document.getElementById("filterBolge").value;
        const durum = document.getElementById("filterDurum").value;

        const filtered = allRecords.filter(row => {
            const matchSearch =
                !search ||
                (row["SIRA NO"] || "").toString().toLowerCase().includes(search) ||
                (row["ADRES"] || "").toString().toLowerCase().includes(search) ||
                (row["PERSONEL"] || "").toString().toLowerCase().includes(search) ||
                (row["MARKA"] || "").toString().toLowerCase().includes(search);
            const matchBolge = !bolge || (row["BÖLGE"] || "").toString().trim() === bolge;
            const matchDurum = !durum || (row["DURUM"] || "").toString().trim() === durum;
            return matchSearch && matchBolge && matchDurum;
        });

        renderTableAndMap(filtered);
    }

    document.getElementById("kayitForm").addEventListener("submit", async function(e) {
        e.preventDefault();

        const selectedPersonel = Array.from(document.querySelectorAll('input[name="personelCheck"]:checked'))
                                      .map(cb => cb.value);

        if (selectedPersonel.length === 0) {
            alert("Lütfen en az bir personel seçiniz!");
            return;
        }

        const payload = {
            "action": "create",
            "KONUM": document.getElementById("KONUM").value.trim(),
            "ADRES": document.getElementById("ADRES").value.trim(),
            "BÖLGE": document.getElementById("BÖLGE").value,
            "TÜR": document.getElementById("TÜR").value,
            "DURUM": document.getElementById("DURUM").value,
            "BASINC": document.getElementById("BASINC").value,
            "PERSONEL": selectedPersonel.join(", "),
            "AÇIKLAMA": document.getElementById("AÇIKLAMA").value.trim(),
            "MARKA": document.getElementById("MARKA").value
        };

        document.getElementById('loader').style.display = 'flex';
        try {
            const res = await fetch(SCRIPT_URL, {
                method: "POST",
                body: JSON.stringify(payload)
            });
            const result = await res.json();
            if (result.status === "success") {
                alert(`Kayıt Başarılı! Oluşturulan Sıra No: ${result.siraNo}`);
                document.getElementById("kayitForm").reset();
                await loadData();
            } else {
                alert("Hata: " + (result.message || "Kayıt eklenemedi."));
            }
        } catch (err) {
            alert("Kayıt gönderilirken bir hata oluştu.");
            console.error(err);
        } finally {
            document.getElementById('loader').style.display = 'none';
        }
    });

    window.onload = async () => {
        initMap();
        await loadData();
        getUserLocation(false);
    };
</script>

</body>
</html>

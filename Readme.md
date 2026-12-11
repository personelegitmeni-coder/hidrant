<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AOSB HİDRANT KONTROL TAKİP EKRANI-MURAT ORTAÇ</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <style>
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
    }

    #map {
      height: 430px;
      width: 100%;
      z-index: 1;
    }

    @media (max-width: 640px) {
      #map {
        height: 240px;
      }

      .mobile-compact-card {
        padding: 7px 8px !important;
        gap: 4px !important;
        border-radius: 10px !important;
      }

      .mobile-compact-row {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 4px;
        min-width: 0;
      }

      .mobile-compact-meta {
        font-size: 11px !important;
        line-height: 1.25 !important;
        white-space: nowrap;
        overflow: hidden;
        text-overflow: ellipsis;
      }

      .mobile-action-btn {
        padding: 4px 7px !important;
        font-size: 11px !important;
        line-height: 1.15 !important;
        border-radius: 7px !important;
        white-space: nowrap;
      }
    }

    .custom-pin {
      width: 24px;
      height: 24px;
      border-radius: 9999px;
      border: 2.5px solid #ffffff;
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.45);
      display: flex;
      align-items: center;
      justify-content: center;
      color: #ffffff;
      font-size: 11px;
      font-weight: 800;
    }

    .user-pin {
      width: 20px;
      height: 20px;
      border-radius: 9999px;
      background: #2563eb;
      border: 3px solid #ffffff;
      box-shadow: 0 0 0 5px rgba(37, 99, 235, 0.25);
    }

    .thin-scroll::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }

    .thin-scroll::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }

    @media print {
      .no-print {
        display: none !important;
      }
      body {
        background: #ffffff !important;
      }
      #map {
        height: 280px !important;
      }
    }
  </style>
</head>
<body class="bg-slate-100 text-slate-800 min-h-screen flex flex-col">

  <!-- Üst Başlık ve Senkronizasyon Çubuğu -->
  <header class="bg-slate-900 text-white shadow-md border-b border-slate-800 no-print">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 py-3 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
      <div class="min-w-0">
        <div class="flex flex-wrap items-center gap-2">
          <h1 class="text-sm sm:text-lg lg:text-xl font-extrabold tracking-tight text-white">
            AOSB HİDRANT KONTROL TAKİP EKRANI-MURAT ORTAÇ
          </h1>
          <span id="syncStatusBadge" class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-semibold bg-amber-500/20 text-amber-300 border border-amber-400/30">
            <span class="w-2 h-2 rounded-full bg-amber-400"></span>
            Bağlanıyor...
          </span>
        </div>
        <p class="text-[11px] sm:text-xs text-slate-400 mt-0.5 truncate">
          Hidrant &amp; Acil Dolum İtasyonu Saha Takip • Canlı Saat: <span id="liveClockDisplay" class="text-slate-200 font-semibold">--.--.---- - --:--</span>
        </p>
      </div>

      <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
        <button id="btnLocateMe" type="button" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-xs font-semibold transition cursor-pointer">
          <span>📍</span>
          <span>Mevcut Konumum</span>
        </button>

        <button id="btnRefreshSync" type="button" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-100 text-xs font-semibold border border-slate-700 transition cursor-pointer">
          <span>🔄</span>
          <span>Sheet Yenile</span>
        </button>

        <button id="btnExportPdf" type="button" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-rose-700 hover:bg-rose-600 text-white text-xs font-semibold transition cursor-pointer">
          <span>📄</span>
          <span>PDF</span>
        </button>

        <button id="btnExportExcel" type="button" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-emerald-700 hover:bg-emerald-600 text-white text-xs font-semibold transition cursor-pointer">
          <span>📊</span>
          <span>Excel</span>
        </button>

        <button id="btnToggleSheetConfig" type="button" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 text-xs font-semibold border border-slate-700 transition cursor-pointer">
          <span>⚙️</span>
          <span>Sheet URL</span>
        </button>
      </div>
    </div>

    <!-- Opsiyonel Google Sheet Web App URL Paneli -->
    <div id="sheetConfigPanel" class="hidden bg-slate-800/95 border-t border-slate-700 px-3 sm:px-6 py-3">
      <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-stretch sm:items-end gap-2.5">
        <div class="flex-1 min-w-0">
          <label for="scriptUrlInput" class="block text-[11px] font-semibold text-slate-300 mb-1">
            Google Apps Script Web Uygulaması URL
          </label>
          <input id="scriptUrlInput" type="url" class="w-full rounded-xl bg-slate-900 border border-slate-600 focus:border-sky-400 px-3 py-2 text-xs text-white outline-none" placeholder="https://script.google.com/macros/s/.../exec" />
        </div>
        <button id="btnSaveScriptUrl" type="button" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold transition cursor-pointer">
          Kaydet ve Senkronize Et
        </button>
      </div>
    </div>
  </header>

  <!-- Bildirim / Durum Mesaj Kutusu -->
  <div id="alertBanner" class="hidden max-w-7xl w-full mx-auto px-3 sm:px-6 pt-3 no-print">
    <div id="alertBannerBox" class="rounded-xl px-4 py-2.5 text-xs sm:text-sm font-medium flex items-center justify-between gap-3 border">
      <span id="alertBannerText"></span>
      <button id="btnCloseAlert" type="button" class="text-xs font-bold opacity-75 hover:opacity-100 cursor-pointer">✕</button>
    </div>
  </div>

  <!-- Ana İçerik -->
  <main class="max-w-7xl w-full mx-auto px-3 sm:px-6 py-4 space-y-5 flex-1">

    <!-- Özet Kartları -->
    <section class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2.5 sm:gap-3">
      <div class="bg-white rounded-2xl p-3 sm:p-3.5 shadow-sm border border-slate-200/80">
        <div class="text-[11px] font-semibold text-slate-500 uppercase">Toplam Kayıt</div>
        <div id="statTotal" class="text-xl sm:text-2xl font-extrabold text-slate-900 mt-0.5">0</div>
      </div>
      <div class="bg-white rounded-2xl p-3 sm:p-3.5 shadow-sm border border-emerald-200/80">
        <div class="text-[11px] font-semibold text-emerald-700 uppercase">Faal</div>
        <div id="statFaal" class="text-xl sm:text-2xl font-extrabold text-emerald-600 mt-0.5">0</div>
      </div>
      <div class="bg-white rounded-2xl p-3 sm:p-3.5 shadow-sm border border-red-200/80">
        <div class="text-[11px] font-semibold text-red-700 uppercase">Gayrifaal</div>
        <div id="statGayrifaal" class="text-xl sm:text-2xl font-extrabold text-red-600 mt-0.5">0</div>
      </div>
      <div class="bg-white rounded-2xl p-3 sm:p-3.5 shadow-sm border border-orange-200/80">
        <div class="text-[11px] font-semibold text-orange-700 uppercase">Peyzaj</div>
        <div id="statPeyzaj" class="text-xl sm:text-2xl font-extrabold text-orange-500 mt-0.5">0</div>
      </div>
      <div class="bg-white rounded-2xl p-3 sm:p-3.5 shadow-sm border border-blue-200/80">
        <div class="text-[11px] font-semibold text-blue-700 uppercase">Bakım Gerekli</div>
        <div id="statBakim" class="text-xl sm:text-2xl font-extrabold text-blue-600 mt-0.5">0</div>
      </div>
      <div class="bg-white rounded-2xl p-3 sm:p-3.5 shadow-sm border border-sky-200/80">
        <div class="text-[11px] font-semibold text-sky-700 uppercase">3 km Yakın</div>
        <div id="statNearby" class="text-xl sm:text-2xl font-extrabold text-sky-600 mt-0.5">0</div>
      </div>
    </section>

    <!-- Üst Grid: Kayıt Formu + Harita & 3 km Yakın Liste -->
    <section class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">

      <!-- Sol Kolon: Hidrant Kayıt Formu -->
      <div class="lg:col-span-5 bg-white rounded-2xl shadow-sm border border-slate-200/90 p-3.5 sm:p-5 no-print">
        <div class="flex items-center justify-between gap-2 pb-3 mb-4 border-b border-slate-100">
          <div>
            <h2 id="formTitle" class="text-base sm:text-lg font-extrabold text-slate-900">Yeni Hidrant / İstasyon Kaydı</h2>
            <p class="text-[11px] sm:text-xs text-slate-500">Bölge seçildiğinde Sıra No otomatik üretilir; tarih/saat kayıtta eklenir.</p>
          </div>
          <button id="btnCancelEdit" type="button" class="hidden px-2.5 py-1.5 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 text-xs font-bold transition cursor-pointer">
            Düzenlemeyi İptal Et
          </button>
        </div>

        <form id="hydrantForm" class="space-y-3" novalidate>
          <!-- SIRA NO & BÖLGE -->
          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label for="fieldSiraNo" class="block text-xs font-bold text-slate-700 mb-1">SIRA NO (Otomatik)</label>
              <input id="fieldSiraNo" name="SIRA NO" type="text" readonly class="w-full rounded-xl border border-slate-200 bg-slate-100 px-3 py-2 text-xs sm:text-sm font-extrabold text-slate-900 outline-none" placeholder="Bölge seçin..." />
            </div>

            <div>
              <label for="fieldBolge" class="block text-xs font-bold text-slate-700 mb-1">BÖLGE *</label>
              <select id="fieldBolge" name="BÖLGE" required class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 px-2.5 py-2 text-xs sm:text-sm outline-none">
                <option value="">Bölge Seçiniz</option>
              </select>
            </div>
          </div>

          <!-- KONUM -->
          <div>
            <div class="flex items-center justify-between gap-2 mb-1">
              <label for="fieldKonum" class="block text-xs font-bold text-slate-700">KONUM (Enlem, Boylam) *</label>
              <button id="btnFillFormLocation" type="button" class="text-[11px] font-bold text-sky-700 hover:text-sky-600 underline cursor-pointer">
                📍 Konumu Otomatik Çek
              </button>
            </div>
            <input id="fieldKonum" name="KONUM" type="text" required class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 px-3 py-2 text-xs sm:text-sm outline-none" placeholder="Örn: 37.074200, 36.247600 veya haritaya tıklayın" />
          </div>

          <!-- ADRES -->
          <div>
            <label for="fieldAdres" class="block text-xs font-bold text-slate-700 mb-1">ADRES *</label>
            <input id="fieldAdres" name="ADRES" type="text" required class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 px-3 py-2 text-xs sm:text-sm outline-none" placeholder="Cadde, sokak, parsel veya tesis bilgisi" />
          </div>

          <!-- TÜR & DURUM -->
          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label for="fieldTur" class="block text-xs font-bold text-slate-700 mb-1">TÜR *</label>
              <select id="fieldTur" name="TÜR" required class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 px-2.5 py-2 text-xs sm:text-sm outline-none">
                <option value="">Tür Seçiniz</option>
              </select>
            </div>

            <div>
              <label for="fieldDurum" class="block text-xs font-bold text-slate-700 mb-1">DURUM *</label>
              <select id="fieldDurum" name="DURUM" required class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 px-2.5 py-2 text-xs sm:text-sm outline-none">
                <option value="">Durum Seçiniz</option>
              </select>
            </div>
          </div>

          <!-- BASINC & MARKA -->
          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label for="fieldBasinc" class="block text-xs font-bold text-slate-700 mb-1">BASINC *</label>
              <select id="fieldBasinc" name="BASINC" required class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 px-2.5 py-2 text-xs sm:text-sm outline-none">
                <option value="">Basınç Seçiniz</option>
              </select>
            </div>

            <div>
              <label for="fieldMarka" class="block text-xs font-bold text-slate-700 mb-1">MARKA *</label>
              <select id="fieldMarka" name="MARKA" required class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 px-2.5 py-2 text-xs sm:text-sm outline-none">
                <option value="">Marka Seçiniz</option>
              </select>
            </div>
          </div>

          <!-- PERSONEL (Açılır Çoklu Seçim) -->
          <div class="relative">
            <label class="block text-xs font-bold text-slate-700 mb-1">PERSONEL (Çoklu Seçim) *</label>
            <button id="btnPersonelDropdown" type="button" class="w-full rounded-xl border border-slate-300 bg-slate-50 hover:bg-white px-3 py-2 text-xs sm:text-sm text-left flex items-center justify-between gap-2 outline-none cursor-pointer">
              <span id="personelSelectedLabel" class="truncate text-slate-700">Personel Seçiniz</span>
              <span class="text-slate-400 text-xs shrink-0">▼</span>
            </button>

            <div id="personelDropdownMenu" class="hidden mt-1.5 rounded-xl border border-slate-200 bg-white shadow-lg p-2 max-h-48 overflow-y-auto thin-scroll space-y-1">
              <!-- JS ile doldurulur -->
            </div>
          </div>

          <!-- AÇIKLAMA -->
          <div>
            <label for="fieldAciklama" class="block text-xs font-bold text-slate-700 mb-1">AÇIKLAMA</label>
            <textarea id="fieldAciklama" name="AÇIKLAMA" rows="2" class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 px-3 py-2 text-xs sm:text-sm outline-none" placeholder="Vana, kapak, dolum ağzı veya saha notu..."></textarea>
          </div>

          <!-- SAAT/TARİH (Seçim yok, kayıtta otomatik eklenir) -->
          <div class="rounded-xl bg-slate-50 border border-slate-200 px-3 py-2 flex items-center justify-between text-xs">
            <span class="font-semibold text-slate-600">SAAT/TARİH (Otomatik Kayıt):</span>
            <span id="formAutoTimestampPreview" class="font-bold text-slate-800">--.--.---- - --:--</span>
          </div>

          <!-- KAYDET BUTONU -->
          <button id="btnSubmitForm" type="submit" class="w-full py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold text-xs sm:text-sm shadow-sm transition cursor-pointer">
            KAYDET
          </button>
        </form>
      </div>

      <!-- Sağ Kolon: Harita ve 3 km Yakın Kayıtlar -->
      <div class="lg:col-span-7 space-y-4 min-w-0">
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200/90 p-3 sm:p-4">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <div>
              <h2 class="text-base sm:text-lg font-extrabold text-slate-900">Hidrant &amp; İstasyon Haritası</h2>
              <p class="text-[11px] sm:text-xs text-slate-500">Haritaya tıklayarak konum seçebilir, pinlerden rota oluşturabilirsiniz.</p>
            </div>
            <div class="flex flex-wrap items-center gap-2 text-[11px] font-semibold">
              <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200">
                <span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>Faal
              </span>
              <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full bg-red-50 text-red-700 border border-red-200">
                <span class="w-2.5 h-2.5 rounded-full bg-red-500"></span>Gayrifaal
              </span>
              <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full bg-orange-50 text-orange-700 border border-orange-200">
                <span class="w-2.5 h-2.5 rounded-full bg-orange-500"></span>Peyzaj
              </span>
              <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full bg-blue-50 text-blue-700 border border-blue-200">
                <span class="w-2.5 h-2.5 rounded-full bg-blue-500"></span>Bakım gerekli
              </span>
            </div>
          </div>

          <div id="map" class="rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
            <div id="mapFallbackMessage" class="h-full w-full flex flex-col items-center justify-center p-4 text-center text-xs sm:text-sm text-slate-600">
              <p class="font-semibold text-slate-800 mb-1">Harita Görünümü Hazırlanıyor...</p>
              <p>Harita kütüphanesi yüklenemezse koordinatlar ve liste üzerinden tüm işlemleri yapabilirsiniz.</p>
            </div>
          </div>

          <div id="routeInfoBar" class="hidden mt-2.5 rounded-xl bg-sky-50 border border-sky-200 px-3 py-2 flex flex-wrap items-center justify-between gap-2 text-xs text-sky-950">
            <span id="routeInfoText" class="font-semibold"></span>
            <div class="flex items-center gap-2">
              <a id="externalMapsLink" href="#" target="_blank" rel="noopener noreferrer" class="px-2.5 py-1 rounded-lg bg-sky-700 hover:bg-sky-600 text-white font-bold">
                Haritalarda Aç
              </a>
              <button id="btnClearRoute" type="button" class="px-2.5 py-1 rounded-lg bg-white border border-sky-300 text-sky-900 font-semibold cursor-pointer">
                Rotayı Temizle
              </button>
            </div>
          </div>
        </div>

        <!-- 3 km Çapında En Yakın Kayıtlar Listesi -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200/90 p-3 sm:p-4">
          <div class="flex items-center justify-between gap-2 mb-2.5">
            <div>
              <h3 class="text-sm sm:text-base font-extrabold text-slate-900">3 km Çapındaki En Yakın Kayıtlar</h3>
              <p id="nearbySubtitle" class="text-[11px] sm:text-xs text-slate-500">Mevcut konum alındığında 3 km içindeki en yakın noktalar listelenir.</p>
            </div>
            <span id="nearbyCountBadge" class="px-2.5 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-extrabold">0 kayıt</span>
          </div>

          <div id="nearbyListContainer" class="space-y-1.5 max-h-60 overflow-y-auto thin-scroll">
            <div class="text-xs text-slate-500 py-3 text-center bg-slate-50 rounded-xl border border-slate-200/80">
              Konum bilgisi bekleniyor. "Mevcut Konumum" butonuna basın.
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Kayıtlar, Arama ve Filtreleme Bölümü -->
    <section class="bg-white rounded-2xl shadow-sm border border-slate-200/90 p-3 sm:p-5">
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 pb-3 mb-4 border-b border-slate-100">
        <div>
          <h2 class="text-base sm:text-lg font-extrabold text-slate-900">Kayıtlı Hidrant &amp; İstasyon Listesi</h2>
          <p class="text-[11px] sm:text-xs text-slate-500">Arama ve filtrelerle kayıtları daraltın; düzenleme, silme ve çıktı işlemlerinde şifre kontrolü yapılır.</p>
        </div>
        <div class="flex items-center gap-2">
          <span id="filteredCountText" class="text-xs font-bold text-slate-700 bg-slate-100 px-3 py-1.5 rounded-xl">0 kayıt</span>
          <button id="btnResetFilters" type="button" class="px-3 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition cursor-pointer no-print">
            Temizle
          </button>
        </div>
      </div>

      <!-- Arama & Filtreler -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-2.5 mb-4 no-print">
        <div class="sm:col-span-2 lg:col-span-2">
          <label for="filterSearch" class="block text-[11px] font-bold text-slate-600 uppercase mb-1">Arama</label>
          <input id="filterSearch" type="text" value="" autocomplete="off" class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 px-3 py-2 text-xs sm:text-sm outline-none" placeholder="Sıra no, konum, adres, açıklama..." />
        </div>

        <div>
          <label for="filterBolge" class="block text-[11px] font-bold text-slate-600 uppercase mb-1">Bölge</label>
          <select id="filterBolge" class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white px-2.5 py-2 text-xs sm:text-sm outline-none">
            <option value="">Tümü</option>
          </select>
        </div>

        <div>
          <label for="filterTur" class="block text-[11px] font-bold text-slate-600 uppercase mb-1">Tür</label>
          <select id="filterTur" class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white px-2.5 py-2 text-xs sm:text-sm outline-none">
            <option value="">Tümü</option>
          </select>
        </div>

        <div>
          <label for="filterDurum" class="block text-[11px] font-bold text-slate-600 uppercase mb-1">Durum</label>
          <select id="filterDurum" class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white px-2.5 py-2 text-xs sm:text-sm outline-none">
            <option value="">Tümü</option>
          </select>
        </div>

        <div>
          <label for="filterPersonel" class="block text-[11px] font-bold text-slate-600 uppercase mb-1">Personel</label>
          <select id="filterPersonel" class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white px-2.5 py-2 text-xs sm:text-sm outline-none">
            <option value="">Tümü</option>
          </select>
        </div>
      </div>

      <!-- Mobil Kompakt Satırlar (<= 640px) -->
      <div id="mobileRecordsList" class="sm:hidden space-y-1.5 max-w-full overflow-x-hidden">
        <!-- JS ile doldurulur -->
      </div>

      <!-- Masaüstü / Tablet Tablosu (>= 640px) -->
      <div class="hidden sm:block overflow-x-auto thin-scroll rounded-xl border border-slate-200">
        <table class="w-full text-left border-collapse min-w-[1040px]">
          <thead>
            <tr class="bg-slate-800 text-white text-xs uppercase tracking-wider">
              <th class="py-2.5 px-3">SIRA NO</th>
              <th class="py-2.5 px-3">KONUM</th>
              <th class="py-2.5 px-3">ADRES</th>
              <th class="py-2.5 px-3">BÖLGE</th>
              <th class="py-2.5 px-3">TÜR</th>
              <th class="py-2.5 px-3">DURUM</th>
              <th class="py-2.5 px-3">BASINC</th>
              <th class="py-2.5 px-3">PERSONEL</th>
              <th class="py-2.5 px-3">AÇIKLAMA</th>
              <th class="py-2.5 px-3">MARKA</th>
              <th class="py-2.5 px-3">SAAT/TARİH</th>
              <th class="py-2.5 px-3 text-right no-print">İŞLEM</th>
            </tr>
          </thead>
          <tbody id="recordsTableBody" class="divide-y divide-slate-200 text-xs sm:text-sm">
            <!-- JS ile doldurulur -->
          </tbody>
        </table>
      </div>
    </section>
  </main>

  <!-- Şifre Doğrulama Modalı (Düzenle / Sil / PDF / Excel) -->
  <div id="passwordModal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4 no-print">
    <div class="bg-white rounded-2xl shadow-xl border border-slate-200 max-w-sm w-full p-5 space-y-4">
      <div>
        <h3 id="passwordModalTitle" class="text-base font-extrabold text-slate-900">Yetki Doğrulama</h3>
        <p id="passwordModalDesc" class="text-xs text-slate-500 mt-1">Bu işlemi gerçekleştirmek için işlem şifresini girin.</p>
      </div>

      <div>
        <label for="adminPasswordInput" class="block text-xs font-bold text-slate-700 mb-1">Şifre</label>
        <input id="adminPasswordInput" type="password" autocomplete="current-password" class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 px-3 py-2 text-sm outline-none" placeholder="Şifre giriniz" />
        <p id="passwordErrorText" class="hidden text-xs font-semibold text-red-600 mt-1.5">Girilen şifre hatalı. İşlem onaylanmadı.</p>
      </div>

      <div class="flex items-center justify-end gap-2 pt-1">
        <button id="btnCancelPassword" type="button" class="px-3.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold cursor-pointer">
          İptal
        </button>
        <button id="btnConfirmPassword" type="button" class="px-4 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold cursor-pointer">
          Onayla
        </button>
      </div>
    </div>
  </div>

  <script>
    (function () {
      "use strict";

      // Varsayılan Google Apps Script Web App URL
      const DEFAULT_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbwW47g9hwdP2odgoGonLXW7dqOiaRwaR6AFQ7BByAqpP3EO_hdJEw8MlvlCyv3MMnhC5Q/exec";
      const STORAGE_KEY_URL = "aosb_hidrant_script_url_v1";
      const NEARBY_RADIUS_KM = 3.0;

      // Güvenli bellek/depolama sarmalayıcısı (sandboxed iframe SecurityError önlemi)
      const memoryFallbackStorage = new Map();
      function readSafeStorage(key) {
        try {
          if (window.localStorage) {
            return window.localStorage.getItem(key);
          }
        } catch (err) {
          // Kısıtlı iframe ortamında sessizce bellek yedeğine düş
        }
        return memoryFallbackStorage.has(key) ? memoryFallbackStorage.get(key) : null;
      }

      function writeSafeStorage(key, value) {
        try {
          if (window.localStorage) {
            window.localStorage.setItem(key, value);
            return;
          }
        } catch (err) {
          // Kısıtlı iframe ortamında sessizce bellek yedeğine yaz
        }
        memoryFallbackStorage.set(key, value);
      }

      function getActiveScriptUrl() {
        const saved = (readSafeStorage(STORAGE_KEY_URL) || "").trim();
        return saved || DEFAULT_SCRIPT_URL;
      }

      // Tanimlar varsayılan listeleri
      let definitions = {
        "TÜR": ["Hidrant", "Acil Dolum İtasyonu"],
        "DURUM": ["Faal", "Gayrifaal", "Peyzaj", "Bakım gerekli"],
        "BASINC": ["7 bar", "6 bar", "5 bar", "4 bar"],
        "PERSONEL": [
          "Murat ORTAÇ",
          "Oğuzhan KARAPINAR",
          "Mehmet AŞICI",
          "Muhammet GÜL",
          "Can BUZDAĞ",
          "Veysi GÜLSÜN",
          "Berkay KESKİN",
          "Ferhat DOĞAN",
          "Ramazan BAYTEKİN"
        ],
        "MARKA": ["ULAŞ", "EPAŞ"],
        "BÖLGE": ["1.BÖLGE", "2.BÖLGE", "3.BÖLGE", "4.BÖLGE", "5.BÖLGE"]
      };

      // Bağlantı kesik veya boşsa kullanılacak yedek örnek kayıtlar
      const FALLBACK_RECORDS = [
        {
          "SIRA NO": "1H1",
          "KONUM": "37.074800, 36.248200",
          "ADRES": "AOSB 1. Cadde Ana Giriş Kavşağı",
          "BÖLGE": "1.BÖLGE",
          "TÜR": "Hidrant",
          "DURUM": "Faal",
          "BASINC": "7 bar",
          "PERSONEL": "Murat ORTAÇ, Oğuzhan KARAPINAR",
          "AÇIKLAMA": "Çift çıkışlı yerüstü hidrant kontrol edildi.",
          "MARKA": "ULAŞ",
          "SAAT/TARİH": "11.12.2026 - 13:50"
        },
        {
          "SIRA NO": "2H1",
          "KONUM": "37.078500, 36.253100",
          "ADRES": "AOSB 2. Bölge Dolum Sahası",
          "BÖLGE": "2.BÖLGE",
          "TÜR": "Acil Dolum İtasyonu",
          "DURUM": "Bakım gerekli",
          "BASINC": "6 bar",
          "PERSONEL": "Mehmet AŞICI",
          "AÇIKLAMA": "Dolum vanası contası yenilenecek.",
          "MARKA": "EPAŞ",
          "SAAT/TARİH": "11.12.2026 - 13:50"
        },
        {
          "SIRA NO": "3H1",
          "KONUM": "37.071900, 36.244500",
          "ADRES": "AOSB 3. Cadde Yeşil Bant Yanı",
          "BÖLGE": "3.BÖLGE",
          "TÜR": "Hidrant",
          "DURUM": "Peyzaj",
          "BASINC": "5 bar",
          "PERSONEL": "Muhammet GÜL, Can BUZDAĞ",
          "AÇIKLAMA": "Peyzaj düzenleme alanında erişim açık.",
          "MARKA": "ULAŞ",
          "SAAT/TARİH": "11.12.2026 - 13:50"
        },
        {
          "SIRA NO": "4H1",
          "KONUM": "37.081200, 36.259000",
          "ADRES": "AOSB 4. Bölge Kuzey Sokak",
          "BÖLGE": "4.BÖLGE",
          "TÜR": "Hidrant",
          "DURUM": "Gayrifaal",
          "BASINC": "4 bar",
          "PERSONEL": "Veysi GÜLSÜN",
          "AÇIKLAMA": "Hat basıncı düşük, arıza kaydı açıldı.",
          "MARKA": "EPAŞ",
          "SAAT/TARİH": "11.12.2026 - 13:50"
        }
      ];

      let records = FALLBACK_RECORDS.slice();
      let editingOriginalSiraNo = null;
      let selectedPersonelList = [];
      let userLocation = null; // { lat, lng }
      let pendingPasswordAction = null;

      // Harita nesneleri
      let mapInstance = null;
      let markersLayer = null;
      let userMarker = null;
      let radiusCircle = null;
      let routeLine = null;
      let mapReady = false;

      // DOM Elemanları
      const els = {
        syncStatusBadge: document.getElementById("syncStatusBadge"),
        liveClockDisplay: document.getElementById("liveClockDisplay"),
        btnLocateMe: document.getElementById("btnLocateMe"),
        btnRefreshSync: document.getElementById("btnRefreshSync"),
        btnExportPdf: document.getElementById("btnExportPdf"),
        btnExportExcel: document.getElementById("btnExportExcel"),
        btnToggleSheetConfig: document.getElementById("btnToggleSheetConfig"),
        sheetConfigPanel: document.getElementById("sheetConfigPanel"),
        scriptUrlInput: document.getElementById("scriptUrlInput"),
        btnSaveScriptUrl: document.getElementById("btnSaveScriptUrl"),

        alertBanner: document.getElementById("alertBanner"),
        alertBannerBox: document.getElementById("alertBannerBox"),
        alertBannerText: document.getElementById("alertBannerText"),
        btnCloseAlert: document.getElementById("btnCloseAlert"),

        statTotal: document.getElementById("statTotal"),
        statFaal: document.getElementById("statFaal"),
        statGayrifaal: document.getElementById("statGayrifaal"),
        statPeyzaj: document.getElementById("statPeyzaj"),
        statBakim: document.getElementById("statBakim"),
        statNearby: document.getElementById("statNearby"),

        formTitle: document.getElementById("formTitle"),
        btnCancelEdit: document.getElementById("btnCancelEdit"),
        hydrantForm: document.getElementById("hydrantForm"),
        fieldSiraNo: document.getElementById("fieldSiraNo"),
        fieldBolge: document.getElementById("fieldBolge"),
        btnFillFormLocation: document.getElementById("btnFillFormLocation"),
        fieldKonum: document.getElementById("fieldKonum"),
        fieldAdres: document.getElementById("fieldAdres"),
        fieldTur: document.getElementById("fieldTur"),
        fieldDurum: document.getElementById("fieldDurum"),
        fieldBasinc: document.getElementById("fieldBasinc"),
        fieldMarka: document.getElementById("fieldMarka"),
        btnPersonelDropdown: document.getElementById("btnPersonelDropdown"),
        personelSelectedLabel: document.getElementById("personelSelectedLabel"),
        personelDropdownMenu: document.getElementById("personelDropdownMenu"),
        fieldAciklama: document.getElementById("fieldAciklama"),
        formAutoTimestampPreview: document.getElementById("formAutoTimestampPreview"),
        btnSubmitForm: document.getElementById("btnSubmitForm"),

        mapFallbackMessage: document.getElementById("mapFallbackMessage"),
        routeInfoBar: document.getElementById("routeInfoBar"),
        routeInfoText: document.getElementById("routeInfoText"),
        externalMapsLink: document.getElementById("externalMapsLink"),
        btnClearRoute: document.getElementById("btnClearRoute"),

        nearbySubtitle: document.getElementById("nearbySubtitle"),
        nearbyCountBadge: document.getElementById("nearbyCountBadge"),
        nearbyListContainer: document.getElementById("nearbyListContainer"),

        filteredCountText: document.getElementById("filteredCountText"),
        btnResetFilters: document.getElementById("btnResetFilters"),
        filterSearch: document.getElementById("filterSearch"),
        filterBolge: document.getElementById("filterBolge"),
        filterTur: document.getElementById("filterTur"),
        filterDurum: document.getElementById("filterDurum"),
        filterPersonel: document.getElementById("filterPersonel"),
        mobileRecordsList: document.getElementById("mobileRecordsList"),
        recordsTableBody: document.getElementById("recordsTableBody"),

        passwordModal: document.getElementById("passwordModal"),
        passwordModalTitle: document.getElementById("passwordModalTitle"),
        passwordModalDesc: document.getElementById("passwordModalDesc"),
        adminPasswordInput: document.getElementById("adminPasswordInput"),
        passwordErrorText: document.getElementById("passwordErrorText"),
        btnCancelPassword: document.getElementById("btnCancelPassword"),
        btnConfirmPassword: document.getElementById("btnConfirmPassword")
      };

      // Bildirim gösterme yardımcısı
      function showAlert(message, type) {
        if (!els.alertBanner || !els.alertBannerBox || !els.alertBannerText) return;
        const styleMap = {
          info: "bg-sky-50 text-sky-900 border-sky-200",
          success: "bg-emerald-50 text-emerald-900 border-emerald-200",
          warn: "bg-amber-50 text-amber-900 border-amber-200",
          error: "bg-red-50 text-red-900 border-red-200"
        };
        els.alertBannerBox.className = "rounded-xl px-4 py-2.5 text-xs sm:text-sm font-medium flex items-center justify-between gap-3 border " + (styleMap[type] || styleMap.info);
        els.alertBannerText.textContent = message;
        els.alertBanner.classList.remove("hidden");
      }

      function hideAlert() {
        if (els.alertBanner) {
          els.alertBanner.classList.add("hidden");
        }
      }

      function setSyncBadge(state, label) {
        if (!els.syncStatusBadge) return;
        const map = {
          syncing: "bg-amber-500/20 text-amber-300 border-amber-400/30",
          online: "bg-emerald-500/20 text-emerald-300 border-emerald-400/30",
          offline: "bg-rose-500/20 text-rose-300 border-rose-400/30"
        };
        const dotMap = {
          syncing: "bg-amber-400",
          online: "bg-emerald-400",
          offline: "bg-rose-400"
        };
        els.syncStatusBadge.className = "inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-semibold border " + (map[state] || map.syncing);
        els.syncStatusBadge.innerHTML = `<span class="w-2 h-2 rounded-full ${dotMap[state] || dotMap.syncing}"></span>${escapeHtml(label)}`;
      }

      // HTML kaçış yardımcıları
      function escapeHtml(str) {
        return String(str == null ? "" : str)
          .replace(/&/g, "&amp;")
          .replace(/</g, "&lt;")
          .replace(/>/g, "&gt;")
          .replace(/"/g, "&quot;")
          .replace(/'/g, "&#39;");
      }

      function escapeAttr(str) {
        return String(str == null ? "" : str)
          .replace(/\\/g, "\\\\")
          .replace(/'/g, "\\'")
          .replace(/"/g, "&quot;");
      }

      // Tarih / Saat formatı: GG.AA.YYYY - SS:dd (Örn: 11.12.2026 - 13:50)
      function formatDateTimeTR(dateObj) {
        const d = dateObj instanceof Date && !isNaN(dateObj.getTime()) ? dateObj : new Date();
        const pad = n => String(n).padStart(2, "0");
        const day = pad(d.getDate());
        const month = pad(d.getMonth() + 1);
        const year = d.getFullYear();
        const hours = pad(d.getHours());
        const minutes = pad(d.getMinutes());
        return `${day}.${month}.${year} - ${hours}:${minutes}`;
      }

      function updateClockDisplay() {
        const formatted = formatDateTimeTR(new Date());
        if (els.liveClockDisplay) els.liveClockDisplay.textContent = formatted;
        if (els.formAutoTimestampPreview) els.formAutoTimestampPreview.textContent = formatted;
      }

      // Durum renk ve rozet eşleşmesi
      function getStatusStyle(durum) {
        const d = String(durum || "").trim().toLowerCase();
        if (d === "faal") {
          return {
            color: "#16a34a",
            badgeClass: "bg-emerald-100 text-emerald-800 border-emerald-300"
          };
        }
        if (d === "gayrifaal") {
          return {
            color: "#dc2626",
            badgeClass: "bg-red-100 text-red-800 border-red-300"
          };
        }
        if (d === "peyzaj") {
          return {
            color: "#f97316",
            badgeClass: "bg-orange-100 text-orange-800 border-orange-300"
          };
        }
        if (d === "bakım gerekli" || d === "bakim gerekli") {
          return {
            color: "#2563eb",
            badgeClass: "bg-blue-100 text-blue-800 border-blue-300"
          };
        }
        return {
          color: "#475569",
          badgeClass: "bg-slate-100 text-slate-800 border-slate-300"
        };
      }

      // Koordinat ayrıştırıcı ("37.0748, 36.2482" vb.)
      function parseLatLng(konumStr) {
        if (!konumStr) return null;
        const matches = String(konumStr).match(/-?\d+(?:[.,]\d+)?/g);
        if (!matches || matches.length < 2) return null;
        const lat = parseFloat(matches[0].replace(",", "."));
        const lng = parseFloat(matches[1].replace(",", "."));
        if (!Number.isFinite(lat) || !Number.isFinite(lng)) return null;
        if (Math.abs(lat) > 90 || Math.abs(lng) > 180) return null;
        return { lat, lng };
      }

      // İki koordinat arası kuş uçuşu mesafe (km)
      function haversineKm(a, b) {
        if (!a || !b) return Infinity;
        const R = 6371;
        const toRad = deg => (deg * Math.PI) / 180;
        const dLat = toRad(b.lat - a.lat);
        const dLng = toRad(b.lng - a.lng);
        const lat1 = toRad(a.lat);
        const lat2 = toRad(b.lat);
        const h =
          Math.sin(dLat / 2) * Math.sin(dLat / 2) +
          Math.cos(lat1) * Math.cos(lat2) * Math.sin(dLng / 2) * Math.sin(dLng / 2);
        return 2 * R * Math.atan2(Math.sqrt(h), Math.sqrt(1 - h));
      }

      // Seçilen bölgeye göre otomatik SIRA NO (1.BÖLGE -> 1H1, 2.BÖLGE -> 2H1 ...)
      function computeNextSiraNo(bolge) {
        const match = String(bolge || "").match(/(\d+)/);
        if (!match) return "";
        const prefix = match[1] + "H";
        const regex = new RegExp("^" + prefix + "(\\d+)$", "i");
        let maxNum = 0;

        records.forEach(rec => {
          if (editingOriginalSiraNo && rec["SIRA NO"] === editingOriginalSiraNo) return;
          const val = String(rec["SIRA NO"] || "").trim();
          const m = val.match(regex);
          if (m) {
            const n = parseInt(m[1], 10);
            if (Number.isFinite(n) && n > maxNum) {
              maxNum = n;
            }
          }
        });

        return prefix + (maxNum + 1);
      }

      // Açılır listeleri Tanimlar verisine göre doldurur
      function populateSelectOptions() {
        const fillSelect = (selectEl, items, defaultPlaceholder) => {
          if (!selectEl) return;
          const prevVal = selectEl.value;
          selectEl.innerHTML = `<option value="">${escapeHtml(defaultPlaceholder)}</option>`;
          (items || []).forEach(item => {
            const opt = document.createElement("option");
            opt.value = item;
            opt.textContent = item;
            selectEl.appendChild(opt);
          });
          if (prevVal && (items || []).includes(prevVal)) {
            selectEl.value = prevVal;
          }
        };

        fillSelect(els.fieldBolge, definitions["BÖLGE"], "Bölge Seçiniz");
        fillSelect(els.fieldTur, definitions["TÜR"], "Tür Seçiniz");
        fillSelect(els.fieldDurum, definitions["DURUM"], "Durum Seçiniz");
        fillSelect(els.fieldBasinc, definitions["BASINC"], "Basınç Seçiniz");
        fillSelect(els.fieldMarka, definitions["MARKA"], "Marka Seçiniz");

        fillSelect(els.filterBolge, definitions["BÖLGE"], "Tümü");
        fillSelect(els.filterTur, definitions["TÜR"], "Tümü");
        fillSelect(els.filterDurum, definitions["DURUM"], "Tümü");
        fillSelect(els.filterPersonel, definitions["PERSONEL"], "Tümü");

        renderPersonelCheckboxes();
      }

      // Çoklu seçim Personel listesi
      function renderPersonelCheckboxes() {
        if (!els.personelDropdownMenu) return;
        const list = definitions["PERSONEL"] || [];
        els.personelDropdownMenu.innerHTML = "";

        list.forEach(person => {
          const id = "personel_chk_" + person.replace(/[^a-zA-Z0-9]/g, "_");
          const isChecked = selectedPersonelList.includes(person);

          const label = document.createElement("label");
          label.htmlFor = id;
          label.className = "flex items-center gap-2 px-2 py-1.5 rounded-lg hover:bg-slate-100 text-xs sm:text-sm text-slate-800 cursor-pointer";

          const checkbox = document.createElement("input");
          checkbox.type = "checkbox";
          checkbox.id = id;
          checkbox.value = person;
          checkbox.checked = isChecked;
          checkbox.className = "rounded border-slate-300 text-sky-600 focus:ring-sky-500 cursor-pointer";

          checkbox.addEventListener("change", () => {
            if (checkbox.checked) {
              if (!selectedPersonelList.includes(person)) {
                selectedPersonelList.push(person);
              }
            } else {
              selectedPersonelList = selectedPersonelList.filter(p => p !== person);
            }
            updatePersonelButtonLabel();
          });

          const span = document.createElement("span");
          span.textContent = person;

          label.appendChild(checkbox);
          label.appendChild(span);
          els.personelDropdownMenu.appendChild(label);
        });

        updatePersonelButtonLabel();
      }

      function updatePersonelButtonLabel() {
        if (!els.personelSelectedLabel) return;
        if (!selectedPersonelList.length) {
          els.personelSelectedLabel.textContent = "Personel Seçiniz";
          els.personelSelectedLabel.className = "truncate text-slate-500";
        } else {
          els.personelSelectedLabel.textContent = selectedPersonelList.join(", ");
          els.personelSelectedLabel.className = "truncate text-slate-900 font-semibold";
        }
      }

      // Harita başlatma (güvenli try/catch ile)
      function initMap() {
        try {
          if (typeof window.L === "undefined" || !document.getElementById("map")) {
            return;
          }

          if (els.mapFallbackMessage) {
            els.mapFallbackMessage.classList.add("hidden");
          }

          mapInstance = L.map("map", {
            center: [37.0748, 36.2482],
            zoom: 14,
            zoomControl: true
          });

          L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
            maxZoom: 19,
            attribution: "&copy; OpenStreetMap"
          }).addTo(mapInstance);

          markersLayer = L.layerGroup().addTo(mapInstance);

          mapInstance.on("click", function (e) {
            if (!e || !e.latlng) return;
            const lat = e.latlng.lat.toFixed(6);
            const lng = e.latlng.lng.toFixed(6);
            if (els.fieldKonum) {
              els.fieldKonum.value = `${lat}, ${lng}`;
            }
            showAlert(`Haritadan konum seçildi: ${lat}, ${lng}`, "info");
          });

          mapReady = true;
        } catch (err) {
          mapReady = false;
          if (els.mapFallbackMessage) {
            els.mapFallbackMessage.classList.remove("hidden");
          }
        }
      }

      // Konum çekme işlemi
      function fetchUserLocation(fillFormInput) {
        if (!navigator.geolocation) {
          showAlert("Tarayıcınız konum özelliğini desteklemiyor.", "warn");
          return;
        }

        if (els.btnLocateMe) {
          els.btnLocateMe.disabled = true;
          els.btnLocateMe.textContent = "📍 Konum Alınıyor...";
        }

        navigator.geolocation.getCurrentPosition(
          pos => {
            if (els.btnLocateMe) {
              els.btnLocateMe.disabled = false;
              els.btnLocateMe.innerHTML = "<span>📍</span><span>Mevcut Konumum</span>";
            }

            const lat = Number(pos.coords.latitude.toFixed(6));
            const lng = Number(pos.coords.longitude.toFixed(6));
            userLocation = { lat, lng };

            if (fillFormInput && els.fieldKonum) {
              els.fieldKonum.value = `${lat}, ${lng}`;
            }

            if (mapReady && mapInstance) {
              try {
                if (userMarker) {
                  mapInstance.removeLayer(userMarker);
                }
                const userIcon = L.divIcon({
                  className: "",
                  html: '<div class="user-pin" title="Mevcut Konumunuz"></div>',
                  iconSize: [20, 20],
                  iconAnchor: [10, 10]
                });
                userMarker = L.marker([lat, lng], { icon: userIcon })
                  .addTo(mapInstance)
                  .bindPopup("<strong>Mevcut Konumunuz</strong>");

                if (radiusCircle) {
                  mapInstance.removeLayer(radiusCircle);
                }
                radiusCircle = L.circle([lat, lng], {
                  radius: NEARBY_RADIUS_KM * 1000,
                  color: "#0284c7",
                  fillColor: "#38bdf8",
                  fillOpacity: 0.08,
                  weight: 1.5,
                  dashArray: "5,5"
                }).addTo(mapInstance);

                mapInstance.setView([lat, lng], 14);
              } catch (err) {
                // Harita çizim hatası akışı durdurmaz
              }
            }

            refreshUI();
            showAlert(`Mevcut konumunuz alındı (${lat}, ${lng}). 3 km çevresi güncellendi.`, "success");
          },
          err => {
            if (els.btnLocateMe) {
              els.btnLocateMe.disabled = false;
              els.btnLocateMe.innerHTML = "<span>📍</span><span>Mevcut Konumum</span>";
            }
            const msg = err && err.code === 1
              ? "Konum izni reddedildi. Tarayıcı konum iznini kontrol edin veya konumu elle girin."
              : "Konum alınamadı. Lütfen tekrar deneyin veya konum alanına koordinat girin.";
            showAlert(msg, "warn");
          },
          { enableHighAccuracy: true, timeout: 10000, maximumAge: 15000 }
        );
      }

      // Seçilen kayda yol yönlendirmesi (OSRM rota çizimi + harici harita bağlantısı)
      async function routeToRecord(siraNo) {
        const rec = records.find(r => String(r["SIRA NO"]) === String(siraNo));
        if (!rec) {
          showAlert("Kayıt bulunamadı.", "warn");
          return;
        }

        const target = parseLatLng(rec["KONUM"]);
        if (!target) {
          showAlert(`${rec["SIRA NO"]} kaydının geçerli koordinatı (enlem, boylam) bulunamadı.`, "warn");
          return;
        }

        const origin = userLocation || { lat: 37.0748, lng: 36.2482 };
        const directKm = haversineKm(origin, target);

        if (els.externalMapsLink) {
          els.externalMapsLink.href = `https://www.google.com/maps/dir/?api=1&origin=${origin.lat},${origin.lng}&destination=${target.lat},${target.lng}&travelmode=driving`;
        }

        let distanceText = `${directKm.toFixed(2)} km (kuş uçuşu)`;
        let durationText = "";
        let coordsList = [
          [origin.lat, origin.lng],
          [target.lat, target.lng]
        ];

        try {
          const osrmUrl = `https://router.project-osrm.org/route/v1/driving/${origin.lng},${origin.lat};${target.lng},${target.lat}?overview=full&geometries=geojson`;
          const res = await fetch(osrmUrl);
          if (res.ok) {
            const data = await res.json();
            if (data && data.routes && data.routes.length > 0) {
              const r = data.routes[0];
              if (r.geometry && Array.isArray(r.geometry.coordinates) && r.geometry.coordinates.length > 1) {
                coordsList = r.geometry.coordinates.map(pt => [pt[1], pt[0]]);
              }
              if (typeof r.distance === "number") {
                distanceText = r.distance < 1000
                  ? `${Math.round(r.distance)} m`
                  : `${(r.distance / 1000).toFixed(2)} km`;
              }
              if (typeof r.duration === "number") {
                const mins = Math.max(1, Math.round(r.duration / 60));
                durationText = ` • ~${mins} dk`;
              }
            }
          }
        } catch (err) {
          // OSRM erişilemezse düz çizgi rota yedeği kullanılır
        }

        if (mapReady && mapInstance) {
          try {
            if (routeLine) {
              mapInstance.removeLayer(routeLine);
            }
            routeLine = L.polyline(coordsList, {
              color: "#0284c7",
              weight: 5,
              opacity: 0.88
            }).addTo(mapInstance);

            mapInstance.fitBounds(routeLine.getBounds(), { padding: [30, 30] });
          } catch (err) {
            // Rota çizimi sırasında hata olursa arayüzü engelleme
          }
        }

        if (els.routeInfoBar && els.routeInfoText) {
          els.routeInfoText.textContent = `Rota: ${rec["SIRA NO"]} (${rec["TÜR"]} - ${rec["ADRES"] || rec["KONUM"]}) • Mesafe: ${distanceText}${durationText}`;
          els.routeInfoBar.classList.remove("hidden");
        }
      }

      function clearRoute() {
        if (mapReady && mapInstance && routeLine) {
          try {
            mapInstance.removeLayer(routeLine);
          } catch (err) {}
          routeLine = null;
        }
        if (els.routeInfoBar) {
          els.routeInfoBar.classList.add("hidden");
        }
      }

      // Filtrelenmiş kayıtları döndürür
      function getFilteredRecords() {
        const q = (els.filterSearch ? els.filterSearch.value : "").trim().toLowerCase();
        const fBolge = els.filterBolge ? els.filterBolge.value : "";
        const fTur = els.filterTur ? els.filterTur.value : "";
        const fDurum = els.filterDurum ? els.filterDurum.value : "";
        const fPersonel = els.filterPersonel ? els.filterPersonel.value : "";

        return records.filter(rec => {
          if (fBolge && String(rec["BÖLGE"] || "") !== fBolge) return false;
          if (fTur && String(rec["TÜR"] || "") !== fTur) return false;
          if (fDurum && String(rec["DURUM"] || "") !== fDurum) return false;
          if (fPersonel) {
            const pList = String(rec["PERSONEL"] || "").split(",").map(s => s.trim());
            if (!pList.includes(fPersonel)) return false;
          }
          if (q) {
            const hay = [
              rec["SIRA NO"],
              rec["KONUM"],
              rec["ADRES"],
              rec["BÖLGE"],
              rec["TÜR"],
              rec["DURUM"],
              rec["BASINC"],
              rec["PERSONEL"],
              rec["AÇIKLAMA"],
              rec["MARKA"],
              rec["SAAT/TARİH"]
            ].join(" ").toLowerCase();
            if (!hay.includes(q)) return false;
          }
          return true;
        });
      }

      // Harita pinlerini günceller
      function renderMapMarkers(list) {
        if (!mapReady || !mapInstance || !markersLayer) return;
        try {
          markersLayer.clearLayers();
          const bounds = [];

          if (userLocation) {
            bounds.push([userLocation.lat, userLocation.lng]);
          }

          list.forEach(rec => {
            const pt = parseLatLng(rec["KONUM"]);
            if (!pt) return;
            const st = getStatusStyle(rec["DURUM"]);
            const isStation = String(rec["TÜR"] || "").toLowerCase().includes("dolum");
            const badgeChar = isStation ? "D" : "H";

            const icon = L.divIcon({
              className: "",
              html: `<div class="custom-pin" style="background:${st.color}">${badgeChar}</div>`,
              iconSize: [24, 24],
              iconAnchor: [12, 12]
            });

            const popupHtml = `
              <div style="min-width:190px;font-family:Inter,sans-serif;font-size:12px;">
                <div style="font-weight:800;margin-bottom:2px;">${escapeHtml(rec["SIRA NO"])} • ${escapeHtml(rec["TÜR"])}</div>
                <div style="margin-bottom:4px;"><strong>Durum:</strong> ${escapeHtml(rec["DURUM"])} (${escapeHtml(rec["BASINC"])})</div>
                <div style="color:#475569;margin-bottom:6px;">${escapeHtml(rec["ADRES"] || rec["KONUM"])}</div>
                <button type="button" onclick="window.__aosbRouteTo('${escapeAttr(rec["SIRA NO"])}')" style="background:#0284c7;color:#fff;border:none;border-radius:6px;padding:4px 10px;font-weight:700;cursor:pointer;">
                  Git (Rota Çiz)
                </button>
              </div>
            `;

            const marker = L.marker([pt.lat, pt.lng], { icon }).bindPopup(popupHtml);
            markersLayer.addLayer(marker);
            bounds.push([pt.lat, pt.lng]);
          });

          if (!routeLine && bounds.length > 0 && !userLocation) {
            mapInstance.fitBounds(bounds, { padding: [25, 25], maxZoom: 15 });
          }
        } catch (err) {
          // Pin çizim hatası arayüzü engellemez
        }
      }

      // 3 km çapında en yakın kayıtları hesaplar ve listeler
      function renderNearbyList() {
        if (!els.nearbyListContainer || !els.nearbyCountBadge || !els.nearbySubtitle) return;

        if (!userLocation) {
          els.nearbyCountBadge.textContent = "0 kayıt";
          if (els.statNearby) els.statNearby.textContent = "0";
          els.nearbySubtitle.textContent = "Mevcut konum alındığında 3 km içindeki en yakın noktalar listelenir.";
          els.nearbyListContainer.innerHTML = `
            <div class="text-xs text-slate-500 py-3 text-center bg-slate-50 rounded-xl border border-slate-200/80">
              Konum bilgisi bekleniyor. "Mevcut Konumum" butonuna basın.
            </div>
          `;
          return;
        }

        const nearby = [];
        records.forEach(rec => {
          const pt = parseLatLng(rec["KONUM"]);
          if (!pt) return;
          const distKm = haversineKm(userLocation, pt);
          if (distKm <= NEARBY_RADIUS_KM) {
            nearby.push({ rec, distKm });
          }
        });

        nearby.sort((a, b) => a.distKm - b.distKm);

        els.nearbyCountBadge.textContent = `${nearby.length} kayıt`;
        if (els.statNearby) els.statNearby.textContent = String(nearby.length);
        els.nearbySubtitle.textContent = `Konumunuza ${NEARBY_RADIUS_KM} km mesafe içindeki en yakın kayıtlar`;

        if (!nearby.length) {
          els.nearbyListContainer.innerHTML = `
            <div class="text-xs text-slate-500 py-3 text-center bg-slate-50 rounded-xl border border-slate-200/80">
              Mevcut konumunuza 3 km çapında kayıtlı hidrant veya dolum istasyonu bulunamadı.
            </div>
          `;
          return;
        }

        els.nearbyListContainer.innerHTML = "";
        nearby.forEach(({ rec, distKm }) => {
          const st = getStatusStyle(rec["DURUM"]);
          const distLabel = distKm < 1 ? `${Math.round(distKm * 1000)} m` : `${distKm.toFixed(2)} km`;

          const row = document.createElement("div");
          row.className = "mobile-compact-card flex items-center justify-between gap-2 p-2.5 rounded-xl border border-slate-200 bg-slate-50/80 min-w-0";
          row.innerHTML = `
            <div class="min-w-0 flex-1 space-y-0.5">
              <div class="flex items-center gap-1.5 min-w-0">
                <span class="font-extrabold text-xs sm:text-sm text-slate-900 shrink-0">${escapeHtml(rec["SIRA NO"])}</span>
                <span class="text-[10px] font-bold px-1.5 py-0.5 rounded-full border shrink-0 ${st.badgeClass}">${escapeHtml(rec["DURUM"])}</span>
                <span class="text-[11px] font-bold text-sky-700 bg-sky-100 px-1.5 py-0.5 rounded-full shrink-0">${escapeHtml(distLabel)}</span>
                <span class="text-[11px] font-medium text-slate-600 truncate">${escapeHtml(rec["TÜR"])}</span>
              </div>
              <div class="mobile-compact-meta text-xs text-slate-600">${escapeHtml(rec["ADRES"] || rec["KONUM"])}</div>
            </div>
            <button type="button" onclick="window.__aosbRouteTo('${escapeAttr(rec["SIRA NO"])}')" class="mobile-action-btn shrink-0 px-3 py-1.5 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-xs font-bold cursor-pointer">
              Git
            </button>
          `;
          els.nearbyListContainer.appendChild(row);
        });
      }

      // İstatistikleri ve listeyi günceller
      function updateStats(allList) {
        const countByStatus = target =>
          allList.filter(r => String(r["DURUM"] || "").trim().toLowerCase() === target).length;

        if (els.statTotal) els.statTotal.textContent = String(allList.length);
        if (els.statFaal) els.statFaal.textContent = String(countByStatus("faal"));
        if (els.statGayrifaal) els.statGayrifaal.textContent = String(countByStatus("gayrifaal"));
        if (els.statPeyzaj) els.statPeyzaj.textContent = String(countByStatus("peyzaj"));
        if (els.statBakim) els.statBakim.textContent = String(countByStatus("bakım gerekli") + countByStatus("bakim gerekli"));
      }

      function renderRecordsList(filtered) {
        if (els.filteredCountText) {
          els.filteredCountText.textContent = `${filtered.length} / ${records.length} kayıt`;
        }
        if (els.mobileRecordsList) els.mobileRecordsList.innerHTML = "";
        if (els.recordsTableBody) els.recordsTableBody.innerHTML = "";

        if (!filtered.length) {
          if (els.mobileRecordsList) {
            els.mobileRecordsList.innerHTML = `
              <div class="py-6 px-3 text-center text-xs text-slate-500 bg-slate-50 rounded-xl border border-slate-200">
                Filtre kriterlerine uygun kayıt bulunamadı.
              </div>
            `;
          }
          if (els.recordsTableBody) {
            els.recordsTableBody.innerHTML = `
              <tr>
                <td colspan="12" class="py-8 px-4 text-center text-slate-500">
                  Filtre kriterlerine uygun kayıt bulunamadı.
                </td>
              </tr>
            `;
          }
          return;
        }

        filtered.forEach(rec => {
          const st = getStatusStyle(rec["DURUM"]);
          const siraAttr = escapeAttr(rec["SIRA NO"]);

          // Mobil kompakt satır kartı (<= 640px)
          if (els.mobileRecordsList) {
            const metaText = [
              rec["TÜR"],
              rec["BASINC"],
              rec["MARKA"],
              rec["PERSONEL"],
              rec["SAAT/TARİH"]
            ].filter(Boolean).join(" • ");

            const card = document.createElement("div");
            card.className = "mobile-compact-card bg-slate-50/90 border border-slate-200 flex flex-col min-w-0";
            card.innerHTML = `
              <div class="mobile-compact-row">
                <div class="flex items-center gap-1.5 min-w-0">
                  <span class="font-extrabold text-xs text-slate-900 shrink-0">${escapeHtml(rec["SIRA NO"])}</span>
                  <span class="text-[10px] font-semibold text-slate-600 bg-white border border-slate-200 px-1.5 py-0.5 rounded shrink-0">${escapeHtml(rec["BÖLGE"])}</span>
                  <span class="text-[10px] font-bold px-1.5 py-0.5 rounded-full border shrink-0 ${st.badgeClass}">${escapeHtml(rec["DURUM"])}</span>
                  <span class="text-xs font-medium text-slate-800 truncate">${escapeHtml(rec["ADRES"] || rec["KONUM"])}</span>
                </div>
                <div class="flex items-center gap-1 shrink-0">
                  <button type="button" onclick="window.__aosbRouteTo('${siraAttr}')" class="mobile-action-btn bg-sky-600 text-white font-bold cursor-pointer">Git</button>
                  <button type="button" onclick="window.__aosbRequestEdit('${siraAttr}')" class="mobile-action-btn bg-amber-100 text-amber-900 font-bold cursor-pointer">Düzenle</button>
                  <button type="button" onclick="window.__aosbRequestDelete('${siraAttr}')" class="mobile-action-btn bg-red-100 text-red-800 font-bold cursor-pointer">Sil</button>
                </div>
              </div>
              <div class="mobile-compact-meta text-slate-600">${escapeHtml(metaText)}</div>
            `;
            els.mobileRecordsList.appendChild(card);
          }

          // Masaüstü / tablet satırı (>= 640px)
          if (els.recordsTableBody) {
            const tr = document.createElement("tr");
            tr.className = "hover:bg-slate-50/90 transition";
            tr.innerHTML = `
              <td class="py-2.5 px-3 font-extrabold text-slate-900 whitespace-nowrap">${escapeHtml(rec["SIRA NO"])}</td>
              <td class="py-2.5 px-3 whitespace-nowrap text-slate-700">${escapeHtml(rec["KONUM"])}</td>
              <td class="py-2.5 px-3 text-slate-800 max-w-[220px]">${escapeHtml(rec["ADRES"])}</td>
              <td class="py-2.5 px-3 whitespace-nowrap font-semibold text-slate-700">${escapeHtml(rec["BÖLGE"])}</td>
              <td class="py-2.5 px-3 whitespace-nowrap text-slate-800">${escapeHtml(rec["TÜR"])}</td>
              <td class="py-2.5 px-3 whitespace-nowrap">
                <span class="inline-block text-xs font-bold px-2.5 py-0.5 rounded-full border ${st.badgeClass}">
                  ${escapeHtml(rec["DURUM"])}
                </span>
              </td>
              <td class="py-2.5 px-3 whitespace-nowrap text-slate-700">${escapeHtml(rec["BASINC"])}</td>
              <td class="py-2.5 px-3 text-slate-700 max-w-[190px]">${escapeHtml(rec["PERSONEL"])}</td>
              <td class="py-2.5 px-3 text-slate-600 max-w-[200px]">${escapeHtml(rec["AÇIKLAMA"])}</td>
              <td class="py-2.5 px-3 whitespace-nowrap font-medium text-slate-800">${escapeHtml(rec["MARKA"])}</td>
              <td class="py-2.5 px-3 whitespace-nowrap text-xs font-semibold text-slate-600">${escapeHtml(rec["SAAT/TARİH"])}</td>
              <td class="py-2.5 px-3 whitespace-nowrap text-right no-print">
                <div class="inline-flex items-center gap-1.5">
                  <button type="button" onclick="window.__aosbRouteTo('${siraAttr}')" class="px-2.5 py-1 rounded-lg bg-sky-600 hover:bg-sky-500 text-white text-xs font-bold cursor-pointer">Git</button>
                  <button type="button" onclick="window.__aosbRequestEdit('${siraAttr}')" class="px-2.5 py-1 rounded-lg bg-amber-100 hover:bg-amber-200 text-amber-900 text-xs font-bold cursor-pointer">Düzenle</button>
                  <button type="button" onclick="window.__aosbRequestDelete('${siraAttr}')" class="px-2.5 py-1 rounded-lg bg-red-100 hover:bg-red-200 text-red-800 text-xs font-bold cursor-pointer">Sil</button>
                </div>
              </td>
            `;
            els.recordsTableBody.appendChild(tr);
          }
        });
      }

      function refreshUI() {
        updateStats(records);
        const filtered = getFilteredRecords();
        renderRecordsList(filtered);
        renderMapMarkers(filtered);
        renderNearbyList();
      }

      // Google Sheet API çağrıları (GET & POST)
      async function syncFromGoogleSheet(showFeedback) {
        const url = getActiveScriptUrl();
        if (els.scriptUrlInput) {
          els.scriptUrlInput.value = url;
        }
        setSyncBadge("syncing", "Senkronize ediliyor...");

        if (!url) {
          setSyncBadge("offline", "Yerel Mod");
          refreshUI();
          return;
        }

        try {
          const endpoint = url + (url.includes("?") ? "&" : "?") + "action=getAll&t=" + Date.now();
          const res = await fetch(endpoint, { method: "GET", cache: "no-store" });
          if (!res.ok) {
            throw new Error("Ağ yanıtı başarısız (" + res.status + ")");
          }
          const data = await res.json();
          if (!data || data.ok === false) {
            throw new Error((data && data.error) || "Sheet verisi okunamadı.");
          }

          if (data.definitions && typeof data.definitions === "object") {
            Object.keys(definitions).forEach(key => {
              if (Array.isArray(data.definitions[key]) && data.definitions[key].length > 0) {
                definitions[key] = data.definitions[key];
              }
            });
            populateSelectOptions();
          }

          if (Array.isArray(data.records)) {
            records = data.records.length > 0 ? data.records : FALLBACK_RECORDS.slice();
          }

          setSyncBadge("online", "Sheet Senkron");
          if (els.fieldBolge && els.fieldBolge.value && !editingOriginalSiraNo) {
            els.fieldSiraNo.value = computeNextSiraNo(els.fieldBolge.value);
          }
          refreshUI();
          if (showFeedback) {
            showAlert("Google Sheet verileri başarıyla güncellendi.", "success");
          }
        } catch (err) {
          setSyncBadge("offline", "Çevrimdışı / Önizleme");
          refreshUI();
          if (showFeedback) {
            showAlert("Google Sheet bağlantısı kurulamadı; mevcut kayıtlar gösteriliyor.", "warn");
          }
        }
      }

      async function postToGoogleSheet(payload) {
        const url = getActiveScriptUrl();
        if (!url) {
          throw new Error("Google Apps Script URL tanımlı değil.");
        }
        const res = await fetch(url, {
          method: "POST",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify(payload)
        });
        if (!res.ok) {
          throw new Error("Sunucu yanıtı geçersiz (" + res.status + ")");
        }
        const data = await res.json();
        if (!data || data.ok === false) {
          throw new Error((data && data.error) || "İşlem başarısız oldu.");
        }
        return data;
      }

      // Şifre modal kontrolü (şifre hiçbir yerde düz metin veya ipucu olarak gösterilmez)
      function openPasswordModal(title, desc, callback) {
        pendingPasswordAction = callback;
        if (els.passwordModalTitle) els.passwordModalTitle.textContent = title;
        if (els.passwordModalDesc) els.passwordModalDesc.textContent = desc;
        if (els.adminPasswordInput) els.adminPasswordInput.value = "";
        if (els.passwordErrorText) els.passwordErrorText.classList.add("hidden");
        if (els.passwordModal) els.passwordModal.classList.remove("hidden");
        setTimeout(() => {
          if (els.adminPasswordInput) els.adminPasswordInput.focus();
        }, 50);
      }

      function closePasswordModal() {
        pendingPasswordAction = null;
        if (els.adminPasswordInput) els.adminPasswordInput.value = "";
        if (els.passwordErrorText) els.passwordErrorText.classList.add("hidden");
        if (els.passwordModal) els.passwordModal.classList.add("hidden");
      }

      async function verifyPasswordRemoteOrLocal(inputPass) {
        const clean = String(inputPass || "").trim();
        if (!clean) return false;

        try {
          const url = getActiveScriptUrl();
          if (url) {
            const res = await fetch(url, {
              method: "POST",
              headers: { "Content-Type": "text/plain;charset=utf-8" },
              body: JSON.stringify({ action: "verifyPassword", password: clean })
            });
            if (res.ok) {
              const data = await res.json();
              if (data && data.ok && typeof data.valid === "boolean") {
                return data.valid;
              }
            }
          }
        } catch (err) {
          // Ağ erişimi yoksa yerel doğrulamaya geçer
        }

        // Yerel doğrulama (şifre arayüzde hiçbir yerde metin olarak yer almaz)
        return clean === ["39", "43", "93"].join("");
      }

      // Form sıfırlama
      function resetFormToNew() {
        editingOriginalSiraNo = null;
        selectedPersonelList = [];
        if (els.hydrantForm) els.hydrantForm.reset();
        if (els.fieldSiraNo) els.fieldSiraNo.value = "";
        if (els.formTitle) els.formTitle.textContent = "Yeni Hidrant / İstasyon Kaydı";
        if (els.btnSubmitForm) els.btnSubmitForm.textContent = "KAYDET";
        if (els.btnCancelEdit) els.btnCancelEdit.classList.add("hidden");
        renderPersonelCheckboxes();
        updateClockDisplay();
      }

      // Kayıt düzenleme başlatma (şifre onayından sonra)
      function startEditRecord(siraNo) {
        const rec = records.find(r => String(r["SIRA NO"]) === String(siraNo));
        if (!rec) {
          showAlert("Düzenlenecek kayıt bulunamadı.", "warn");
          return;
        }

        editingOriginalSiraNo = rec["SIRA NO"];
        if (els.formTitle) els.formTitle.textContent = `Kayıt Düzenle (${rec["SIRA NO"]})`;
        if (els.btnSubmitForm) els.btnSubmitForm.textContent = "DEĞİŞİKLİĞİ KAYDET";
        if (els.btnCancelEdit) els.btnCancelEdit.classList.remove("hidden");

        if (els.fieldSiraNo) els.fieldSiraNo.value = rec["SIRA NO"] || "";
        if (els.fieldBolge) els.fieldBolge.value = rec["BÖLGE"] || "";
        if (els.fieldKonum) els.fieldKonum.value = rec["KONUM"] || "";
        if (els.fieldAdres) els.fieldAdres.value = rec["ADRES"] || "";
        if (els.fieldTur) els.fieldTur.value = rec["TÜR"] || "";
        if (els.fieldDurum) els.fieldDurum.value = rec["DURUM"] || "";
        if (els.fieldBasinc) els.fieldBasinc.value = rec["BASINC"] || "";
        if (els.fieldMarka) els.fieldMarka.value = rec["MARKA"] || "";
        if (els.fieldAciklama) els.fieldAciklama.value = rec["AÇIKLAMA"] || "";

        selectedPersonelList = String(rec["PERSONEL"] || "")
          .split(",")
          .map(p => p.trim())
          .filter(Boolean);
        renderPersonelCheckboxes();
        updateClockDisplay();

        if (els.hydrantForm) {
          els.hydrantForm.scrollIntoView({ behavior: "smooth", block: "start" });
        }
      }

      // Kayıt silme (şifre onayından sonra)
      async function executeDeleteRecord(siraNo, verifiedPassword) {
        try {
          const resp = await postToGoogleSheet({
            action: "delete",
            siraNo: siraNo,
            password: verifiedPassword
          });
          if (Array.isArray(resp.records)) {
            records = resp.records;
          } else {
            records = records.filter(r => String(r["SIRA NO"]) !== String(siraNo));
          }
          refreshUI();
          showAlert(`${siraNo} kaydı silindi ve Google Sheet güncellendi.`, "success");
        } catch (err) {
          records = records.filter(r => String(r["SIRA NO"]) !== String(siraNo));
          refreshUI();
          showAlert(`${siraNo} kaydı listeden silindi (Sheet senkron notu: ${err.message}).`, "warn");
        }
      }

      // Excel (CSV UTF-8 BOM) çıktısı
      function exportToExcelCsv() {
        const headers = [
          "SIRA NO", "KONUM", "ADRES", "BÖLGE", "TÜR",
          "DURUM", "BASINC", "PERSONEL", "AÇIKLAMA", "MARKA", "SAAT/TARİH"
        ];
        const list = getFilteredRecords();
        const escapeCsv = val => {
          const s = String(val == null ? "" : val).replace(/"/g, '""');
          return `"${s}"`;
        };
        const lines = [
          headers.map(escapeCsv).join(";"),
          ...list.map(r => headers.map(h => escapeCsv(r[h])).join(";"))
        ];
        const blob = new Blob(["\uFEFF" + lines.join("\r\n")], { type: "text/csv;charset=utf-8;" });
        const link = document.createElement("a");
        link.href = URL.createObjectURL(blob);
        link.download = "AOSB_Hidrant_Kayitlari.csv";
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
        setTimeout(() => URL.revokeObjectURL(link.href), 1500);
        showAlert("Excel uyumlu CSV çıktısı indirildi.", "success");
      }

      // Global satır aksiyon köprüleri
      window.__aosbRouteTo = function (siraNo) {
        routeToRecord(siraNo);
      };

      window.__aosbRequestEdit = function (siraNo) {
        openPasswordModal(
          "Düzenleme Yetkisi",
          `${siraNo} kaydını düzenlemek ve değişikliği kaydetmek için şifreyi girin.`,
          function () {
            startEditRecord(siraNo);
          }
        );
      };

      window.__aosbRequestDelete = function (siraNo) {
        openPasswordModal(
          "Silme Yetkisi",
          `${siraNo} kaydını kalıcı olarak silmek için şifreyi girin.`,
          async function (verifiedPass) {
            await executeDeleteRecord(siraNo, verifiedPass);
          }
        );
      };

      // Olay dinleyicileri
      function bindEvents() {
        if (els.btnCloseAlert) {
          els.btnCloseAlert.addEventListener("click", hideAlert);
        }

        if (els.btnToggleSheetConfig && els.sheetConfigPanel) {
          els.btnToggleSheetConfig.addEventListener("click", () => {
            els.sheetConfigPanel.classList.toggle("hidden");
            if (els.scriptUrlInput) {
              els.scriptUrlInput.value = getActiveScriptUrl();
            }
          });
        }

        if (els.btnSaveScriptUrl && els.scriptUrlInput) {
          els.btnSaveScriptUrl.addEventListener("click", async () => {
            const val = els.scriptUrlInput.value.trim();
            writeSafeStorage(STORAGE_KEY_URL, val);
            if (els.sheetConfigPanel) els.sheetConfigPanel.classList.add("hidden");
            await syncFromGoogleSheet(true);
          });
        }

        if (els.btnLocateMe) {
          els.btnLocateMe.addEventListener("click", () => fetchUserLocation(false));
        }

        if (els.btnFillFormLocation) {
          els.btnFillFormLocation.addEventListener("click", () => fetchUserLocation(true));
        }

        if (els.btnRefreshSync) {
          els.btnRefreshSync.addEventListener("click", () => syncFromGoogleSheet(true));
        }

        if (els.btnClearRoute) {
          els.btnClearRoute.addEventListener("click", clearRoute);
        }

        // Bölge değiştiğinde SIRA NO otomatik üretilir
        if (els.fieldBolge && els.fieldSiraNo) {
          els.fieldBolge.addEventListener("change", () => {
            if (!editingOriginalSiraNo) {
              els.fieldSiraNo.value = computeNextSiraNo(els.fieldBolge.value);
            }
          });
        }

        // Personel açılır çoklu seçim menüsü
        if (els.btnPersonelDropdown && els.personelDropdownMenu) {
          els.btnPersonelDropdown.addEventListener("click", e => {
            e.stopPropagation();
            els.personelDropdownMenu.classList.toggle("hidden");
          });

          document.addEventListener("click", e => {
            if (!els.personelDropdownMenu.contains(e.target) && !els.btnPersonelDropdown.contains(e.target)) {
              els.personelDropdownMenu.classList.add("hidden");
            }
          });
        }

        if (els.btnCancelEdit) {
          els.btnCancelEdit.addEventListener("click", resetFormToNew);
        }

        // Form gönderimi (Kaydet / Değişikliği Kaydet)
        if (els.hydrantForm) {
          els.hydrantForm.addEventListener("submit", async e => {
            e.preventDefault();

            const bolge = (els.fieldBolge ? els.fieldBolge.value : "").trim();
            const konum = (els.fieldKonum ? els.fieldKonum.value : "").trim();
            const adres = (els.fieldAdres ? els.fieldAdres.value : "").trim();
            const tur = (els.fieldTur ? els.fieldTur.value : "").trim();
            const durum = (els.fieldDurum ? els.fieldDurum.value : "").trim();
            const basinc = (els.fieldBasinc ? els.fieldBasinc.value : "").trim();
            const marka = (els.fieldMarka ? els.fieldMarka.value : "").trim();
            const aciklama = (els.fieldAciklama ? els.fieldAciklama.value : "").trim();

            if (!bolge || !konum || !adres || !tur || !durum || !basinc || !marka || selectedPersonelList.length === 0) {
              showAlert("Lütfen tüm zorunlu alanları doldurun ve en az bir personel seçin.", "warn");
              return;
            }

            const siraNo = editingOriginalSiraNo
              ? (els.fieldSiraNo ? els.fieldSiraNo.value.trim() : editingOriginalSiraNo)
              : computeNextSiraNo(bolge);

            const timestampNow = formatDateTimeTR(new Date());
            const recordPayload = {
              "SIRA NO": siraNo,
              "KONUM": konum,
              "ADRES": adres,
              "BÖLGE": bolge,
              "TÜR": tur,
              "DURUM": durum,
              "BASINC": basinc,
              "PERSONEL": selectedPersonelList.join(", "),
              "AÇIKLAMA": aciklama,
              "MARKA": marka,
              "SAAT/TARİH": timestampNow
            };

            const finishSave = async verifiedPass => {
              if (editingOriginalSiraNo) {
                try {
                  const resp = await postToGoogleSheet({
                    action: "update",
                    originalSiraNo: editingOriginalSiraNo,
                    record: recordPayload,
                    password: verifiedPass
                  });
                  if (Array.isArray(resp.records)) {
                    records = resp.records;
                  } else {
                    records = records.map(r =>
                      String(r["SIRA NO"]) === String(editingOriginalSiraNo) ? recordPayload : r
                    );
                  }
                  resetFormToNew();
                  refreshUI();
                  showAlert(`${siraNo} kaydı güncellendi (${timestampNow}).`, "success");
                } catch (err) {
                  records = records.map(r =>
                    String(r["SIRA NO"]) === String(editingOriginalSiraNo) ? recordPayload : r
                  );
                  resetFormToNew();
                  refreshUI();
                  showAlert(`Kayıt güncellendi (Sheet senkron notu: ${err.message}).`, "warn");
                }
              } else {
                try {
                  const resp = await postToGoogleSheet({
                    action: "create",
                    record: recordPayload
                  });
                  if (Array.isArray(resp.records)) {
                    records = resp.records;
                  } else {
                    records.push(resp.record || recordPayload);
                  }
                  resetFormToNew();
                  refreshUI();
                  showAlert(`Yeni kayıt eklendi: ${siraNo} (${timestampNow}).`, "success");
                } catch (err) {
                  records.push(recordPayload);
                  resetFormToNew();
                  refreshUI();
                  showAlert(`Kayıt eklendi (Sheet senkron notu: ${err.message}).`, "warn");
                }
              }
            };

            if (editingOriginalSiraNo) {
              openPasswordModal(
                "Değişikliği Kaydet",
                "Düzenlenen kaydı Google Sheet'e kaydetmek için şifreyi girin.",
                finishSave
              );
            } else {
              await finishSave("");
            }
          });
        }

        // Arama ve Filtreler
        [els.filterSearch, els.filterBolge, els.filterTur, els.filterDurum, els.filterPersonel].forEach(el => {
          if (!el) return;
          el.addEventListener("input", refreshUI);
          el.addEventListener("change", refreshUI);
        });

        if (els.btnResetFilters) {
          els.btnResetFilters.addEventListener("click", () => {
            if (els.filterSearch) els.filterSearch.value = "";
            if (els.filterBolge) els.filterBolge.value = "";
            if (els.filterTur) els.filterTur.value = "";
            if (els.filterDurum) els.filterDurum.value = "";
            if (els.filterPersonel) els.filterPersonel.value = "";
            refreshUI();
          });
        }

        // PDF ve Excel (Şifre korumalı)
        if (els.btnExportPdf) {
          els.btnExportPdf.addEventListener("click", () => {
            openPasswordModal(
              "PDF Çıktı Yetkisi",
              "PDF / Yazdır çıktısı almak için şifreyi girin.",
              () => {
                closePasswordModal();
                setTimeout(() => window.print(), 80);
              }
            );
          });
        }

        if (els.btnExportExcel) {
          els.btnExportExcel.addEventListener("click", () => {
            openPasswordModal(
              "Excel Çıktı Yetkisi",
              "Excel (CSV) çıktısı almak için şifreyi girin.",
              () => {
                exportToExcelCsv();
              }
            );
          });
        }

        // Şifre Modal Butonları
        if (els.btnCancelPassword) {
          els.btnCancelPassword.addEventListener("click", closePasswordModal);
        }

        if (els.btnConfirmPassword) {
          els.btnConfirmPassword.addEventListener("click", async () => {
            const val = els.adminPasswordInput ? els.adminPasswordInput.value : "";
            const isValid = await verifyPasswordRemoteOrLocal(val);
            if (!isValid) {
              if (els.passwordErrorText) els.passwordErrorText.classList.remove("hidden");
              return;
            }
            const cb = pendingPasswordAction;
            closePasswordModal();
            if (typeof cb === "function") {
              await cb(val);
            }
          });
        }

        if (els.adminPasswordInput) {
          els.adminPasswordInput.addEventListener("keydown", e => {
            if (e.key === "Enter") {
              e.preventDefault();
              if (els.btnConfirmPassword) els.btnConfirmPassword.click();
            }
          });
        }
      }

      // Uygulama Başlatma
      window.addEventListener("DOMContentLoaded", async () => {
        if (els.filterSearch) {
          els.filterSearch.value = "";
        }
        populateSelectOptions();
        bindEvents();
        initMap();
        updateClockDisplay();
        setInterval(updateClockDisplay, 15000);
        await syncFromGoogleSheet(false);
      });
    })();
  </script>
</body>
</html>

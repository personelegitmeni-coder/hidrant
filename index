<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AOSB HİDRANT KONTROL TAKİP EKRANI-MURAT ORTAÇ</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Inter Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Leaflet CSS & JS -->
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

  <!-- SheetJS (Excel .xlsx Export) & jsPDF + AutoTable (PDF Export) -->
  <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.8.2/jspdf.plugin.autotable.min.js"></script>

  <style>
    body {
      font-family: 'Inter', sans-serif;
    }

    #map {
      height: 440px;
      width: 100%;
      z-index: 1;
    }

    @media (max-width: 640px) {
      #map {
        height: 340px;
      }
    }

    .custom-pin {
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 9999px;
      border: 3px solid #ffffff;
      box-shadow: 0 4px 12px rgba(15, 23, 42, 0.35);
      color: #ffffff;
      font-weight: 800;
      font-size: 11px;
      line-height: 1;
      transition: transform 0.15s ease;
    }

    .custom-pin:hover {
      transform: scale(1.12);
    }

    .user-location-pin {
      width: 18px;
      height: 18px;
      border-radius: 9999px;
      background: #0ea5e9;
      border: 3px solid #ffffff;
      box-shadow: 0 0 0 6px rgba(14, 165, 233, 0.25), 0 3px 8px rgba(0, 0, 0, 0.3);
    }

    /* Custom scrollbar for dropdowns & tables */
    .thin-scroll::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .thin-scroll::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
  </style>
</head>
<body class="bg-slate-100 text-slate-800 antialiased min-h-screen flex flex-col">

  <!-- Üst Başlık ve Hızlı Aksiyonlar -->
  <header class="bg-slate-900 text-white shadow-lg border-b border-slate-800 sticky top-0 z-30">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3.5 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
      <div class="flex items-start sm:items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-red-600 flex items-center justify-center shrink-0 shadow-md">
          <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3c2.5 3.6 6 7.4 6 11.2a6 6 0 11-12 0C6 10.4 9.5 6.6 12 3z" />
            <path stroke-linecap="round" stroke-linejoin="round" d="M9.5 14.5h5M12 12v5" />
          </svg>
        </div>
        <div>
          <h1 class="text-base sm:text-xl font-extrabold tracking-tight uppercase leading-snug">
            AOSB HİDRANT KONTROL TAKİP EKRANI-MURAT ORTAÇ
          </h1>
          <div class="flex flex-wrap items-center gap-2 mt-1 text-xs text-slate-300">
            <span id="syncStatusBadge" class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full bg-amber-500/20 text-amber-300 border border-amber-400/30 font-medium">
              <span class="w-2 h-2 rounded-full bg-amber-400"></span>
              Demo Modu (Sheet Bağlanmadı)
            </span>
            <span id="lastSyncText" class="text-slate-400"></span>
          </div>
        </div>
      </div>

      <!-- Sağ Buton Grubu: Yenile, PDF, Excel, Sheet Ayarları -->
      <div class="flex flex-wrap items-center gap-2">
        <button id="btnRefresh" type="button" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-100 text-xs sm:text-sm font-semibold border border-slate-700 transition cursor-pointer">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
          </svg>
          Yenile
        </button>

        <button id="btnExportPdf" type="button" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-rose-600 hover:bg-rose-500 text-white text-xs sm:text-sm font-semibold shadow-sm transition cursor-pointer">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z" />
          </svg>
          PDF Çıktı
        </button>

        <button id="btnExportExcel" type="button" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs sm:text-sm font-semibold shadow-sm transition cursor-pointer">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
          </svg>
          Excel Çıktı
        </button>

        <button id="btnOpenSettings" type="button" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-xs sm:text-sm font-semibold shadow-sm transition cursor-pointer">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
          </svg>
          Sheet Bağlantısı
        </button>
      </div>
    </div>
  </header>

  <!-- Bildirim Kutusu (alert yerine kullanılır) -->
  <div id="toastBanner" class="hidden max-w-7xl w-full mx-auto px-4 sm:px-6 pt-4">
    <div id="toastBox" class="rounded-2xl px-4 py-3 text-sm font-medium flex items-center justify-between gap-3 shadow-sm border">
      <span id="toastMessage"></span>
      <button id="btnCloseToast" type="button" class="text-current opacity-70 hover:opacity-100 font-bold px-1 cursor-pointer">✕</button>
    </div>
  </div>

  <!-- Ana İçerik -->
  <main class="max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 space-y-6 flex-1">

    <!-- Özet Kartlar -->
    <section class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-3 sm:gap-4">
      <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200/80">
        <div class="text-xs font-semibold text-slate-500 uppercase">Toplam Kayıt</div>
        <div id="statTotal" class="text-2xl font-extrabold text-slate-900 mt-1">0</div>
      </div>
      <div class="bg-white rounded-2xl p-4 shadow-sm border border-emerald-200">
        <div class="text-xs font-semibold text-emerald-700 uppercase flex items-center gap-1.5">
          <span class="w-2.5 h-2.5 rounded-full bg-emerald-600"></span>Faal
        </div>
        <div id="statFaal" class="text-2xl font-extrabold text-emerald-700 mt-1">0</div>
      </div>
      <div class="bg-white rounded-2xl p-4 shadow-sm border border-red-200">
        <div class="text-xs font-semibold text-red-700 uppercase flex items-center gap-1.5">
          <span class="w-2.5 h-2.5 rounded-full bg-red-600"></span>Gayrifaal
        </div>
        <div id="statGayrifaal" class="text-2xl font-extrabold text-red-700 mt-1">0</div>
      </div>
      <div class="bg-white rounded-2xl p-4 shadow-sm border border-orange-200">
        <div class="text-xs font-semibold text-orange-700 uppercase flex items-center gap-1.5">
          <span class="w-2.5 h-2.5 rounded-full bg-orange-600"></span>Peyzaj
        </div>
        <div id="statPeyzaj" class="text-2xl font-extrabold text-orange-700 mt-1">0</div>
      </div>
      <div class="bg-white rounded-2xl p-4 shadow-sm border border-blue-200 col-span-2 sm:col-span-1">
        <div class="text-xs font-semibold text-blue-700 uppercase flex items-center gap-1.5">
          <span class="w-2.5 h-2.5 rounded-full bg-blue-600"></span>Bakım Gerekli
        </div>
        <div id="statBakim" class="text-2xl font-extrabold text-blue-700 mt-1">0</div>
      </div>
    </section>

    <!-- Kayıt Formu ve Canlı Harita Grid -->
    <section class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

      <!-- Sol Kolon: Hidrant / Acil Dolum Kayıt Formu -->
      <div class="lg:col-span-5 bg-white rounded-2xl shadow-sm border border-slate-200/80 p-5 sm:p-6">
        <div class="flex items-center justify-between gap-2 pb-4 mb-4 border-b border-slate-100">
          <div>
            <h2 id="formTitle" class="text-lg font-bold text-slate-900">Yeni Kayıt Oluştur</h2>
            <p class="text-xs text-slate-500 mt-0.5">Bölge seçildiğinde sıra numarası ve konum otomatik ayarlanır.</p>
          </div>
          <button id="btnCancelEdit" type="button" class="hidden px-3 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold transition cursor-pointer">
            Düzenlemeyi İptal Et
          </button>
        </div>

        <form id="hydrantForm" class="space-y-4">
          <input type="hidden" id="editingOriginalSiraNo" value="" />

          <!-- BÖLGE ve SIRA NO -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
            <div>
              <label for="fBolge" class="block text-xs font-bold text-slate-700 uppercase mb-1.5">BÖLGE *</label>
              <select id="fBolge" required class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 focus:ring-2 focus:ring-sky-200 px-3.5 py-2.5 text-sm font-medium outline-none transition">
                <option value="">Bölge Seçiniz</option>
              </select>
            </div>

            <div>
              <label for="fSiraNo" class="block text-xs font-bold text-slate-700 uppercase mb-1.5">SIRA NO (Otomatik)</label>
              <input id="fSiraNo" type="text" readonly class="w-full rounded-xl border border-slate-200 bg-slate-100 text-slate-800 font-bold px-3.5 py-2.5 text-sm outline-none cursor-not-allowed" placeholder="Bölge seçin..." />
            </div>
          </div>

          <!-- KONUM ve Mevcut Konum Butonu -->
          <div>
            <div class="flex items-center justify-between gap-2 mb-1.5">
              <label for="fKonum" class="block text-xs font-bold text-slate-700 uppercase">KONUM (Enlem, Boylam) *</label>
              <button id="btnGetLocation" type="button" class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-sky-50 hover:bg-sky-100 text-sky-700 border border-sky-200 text-xs font-semibold transition cursor-pointer">
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                  <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                </svg>
                Mevcut Konumumu Çek
              </button>
            </div>
            <input id="fKonum" type="text" required class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 focus:ring-2 focus:ring-sky-200 px-3.5 py-2.5 text-sm font-mono outline-none transition" placeholder="37.041200, 36.245100" />
            <p class="text-[11px] text-slate-500 mt-1">Haritaya tıklayarak da konum seçebilirsiniz.</p>
          </div>

          <!-- ADRES -->
          <div>
            <label for="fAdres" class="block text-xs font-bold text-slate-700 uppercase mb-1.5">ADRES *</label>
            <input id="fAdres" type="text" required class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 focus:ring-2 focus:ring-sky-200 px-3.5 py-2.5 text-sm outline-none transition" placeholder="Cadde / Sokak / Parsel bilgisi" />
          </div>

          <!-- TÜR ve DURUM -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
            <div>
              <label for="fTur" class="block text-xs font-bold text-slate-700 uppercase mb-1.5">TÜR *</label>
              <select id="fTur" required class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 focus:ring-2 focus:ring-sky-200 px-3.5 py-2.5 text-sm font-medium outline-none transition">
                <option value="">Tür Seçiniz</option>
              </select>
            </div>

            <div>
              <label for="fDurum" class="block text-xs font-bold text-slate-700 uppercase mb-1.5">DURUM *</label>
              <select id="fDurum" required class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 focus:ring-2 focus:ring-sky-200 px-3.5 py-2.5 text-sm font-medium outline-none transition">
                <option value="">Durum Seçiniz</option>
              </select>
            </div>
          </div>

          <!-- BASINC ve MARKA -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
            <div>
              <label for="fBasinc" class="block text-xs font-bold text-slate-700 uppercase mb-1.5">BASINC *</label>
              <select id="fBasinc" required class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 focus:ring-2 focus:ring-sky-200 px-3.5 py-2.5 text-sm font-medium outline-none transition">
                <option value="">Basınç Seçiniz</option>
              </select>
            </div>

            <div>
              <label for="fMarka" class="block text-xs font-bold text-slate-700 uppercase mb-1.5">MARKA *</label>
              <select id="fMarka" required class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 focus:ring-2 focus:ring-sky-200 px-3.5 py-2.5 text-sm font-medium outline-none transition">
                <option value="">Marka Seçiniz</option>
              </select>
            </div>
          </div>

          <!-- PERSONEL (Çoklu Seçim Açılır Liste) -->
          <div class="relative" id="personelMultiWrapper">
            <label class="block text-xs font-bold text-slate-700 uppercase mb-1.5">PERSONEL (Çoklu Seçim) *</label>
            <button id="btnPersonelDropdown" type="button" class="w-full rounded-xl border border-slate-300 bg-slate-50 hover:bg-white px-3.5 py-2.5 text-sm text-left flex items-center justify-between gap-2 transition cursor-pointer">
              <span id="personelSelectedLabel" class="text-slate-500 truncate">Personel Seçiniz...</span>
              <svg class="w-4 h-4 text-slate-500 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </button>
            <div id="personelDropdownMenu" class="hidden absolute left-0 right-0 mt-1.5 bg-white border border-slate-200 rounded-2xl shadow-xl z-20 p-2 max-h-56 overflow-y-auto thin-scroll space-y-1">
              <!-- JS ile doldurulur -->
            </div>
          </div>

          <!-- AÇIKLAMA -->
          <div>
            <label for="fAciklama" class="block text-xs font-bold text-slate-700 uppercase mb-1.5">AÇIKLAMA</label>
            <textarea id="fAciklama" rows="2" class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 focus:ring-2 focus:ring-sky-200 px-3.5 py-2 text-sm outline-none transition" placeholder="Varsa arıza, vana durumu veya ek not..."></textarea>
          </div>

          <!-- Otomatik Saat/Tarih Bilgisi -->
          <div class="flex items-center justify-between bg-slate-50 border border-slate-200/80 rounded-xl px-3.5 py-2 text-xs text-slate-600">
            <span class="font-semibold">SAAT/TARİH (Otomatik):</span>
            <span id="liveDateTimePreview" class="font-mono font-bold text-slate-800">--.--.---- - --:--</span>
          </div>

          <!-- Kaydet Butonu -->
          <button id="btnSaveRecord" type="submit" class="w-full py-3 px-4 rounded-xl bg-red-600 hover:bg-red-700 active:scale-[0.99] text-white font-bold text-sm shadow-md shadow-red-600/20 transition cursor-pointer">
            KAYDET
          </button>
        </form>
      </div>

      <!-- Sağ Kolon: Harita ve 3 KM Yakınlık Listesi -->
      <div class="lg:col-span-7 space-y-5">

        <!-- Harita Kartı -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 overflow-hidden">
          <div class="p-4 sm:px-5 border-b border-slate-100 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
            <div>
              <h2 class="text-base sm:text-lg font-bold text-slate-900">Hidrant & Acil Dolum Haritası</h2>
              <p class="text-xs text-slate-500">Pinlere tıklayarak detay görün; "Git" ile en kısa güzergahı çizin.</p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <button id="btnMapMyLocation" type="button" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-xs font-semibold shadow-sm transition cursor-pointer">
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
                Konumumu Bul
              </button>
              <button id="btnClearRoute" type="button" class="hidden inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold transition cursor-pointer">
                Rotayı Temizle
              </button>
            </div>
          </div>

          <!-- Renk Lejantı -->
          <div class="px-4 sm:px-5 py-2.5 bg-slate-50 border-b border-slate-100 flex flex-wrap items-center gap-x-4 gap-y-1.5 text-xs font-medium">
            <span class="inline-flex items-center gap-1.5 text-slate-700">
              <span class="w-3 h-3 rounded-full bg-emerald-600 inline-block"></span>Faal
            </span>
            <span class="inline-flex items-center gap-1.5 text-slate-700">
              <span class="w-3 h-3 rounded-full bg-red-600 inline-block"></span>Gayrifaal
            </span>
            <span class="inline-flex items-center gap-1.5 text-slate-700">
              <span class="w-3 h-3 rounded-full bg-orange-600 inline-block"></span>Peyzaj
            </span>
            <span class="inline-flex items-center gap-1.5 text-slate-700">
              <span class="w-3 h-3 rounded-full bg-blue-600 inline-block"></span>Bakım gerekli
            </span>
          </div>

          <!-- Rota Bilgi Bandı -->
          <div id="routeInfoBar" class="hidden px-4 sm:px-5 py-2.5 bg-sky-50 border-b border-sky-100 text-xs font-semibold text-sky-900 flex items-center justify-between gap-2">
            <span id="routeSummaryText"></span>
          </div>

          <div id="map"></div>
        </div>

        <!-- Mevcut Konuma 3 KM Çapındaki En Yakın Kayıtlar -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-4 sm:p-5">
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 mb-3">
            <div>
              <h3 class="text-base font-bold text-slate-900">Mevcut Konuma 3 KM Çapındaki En Yakın Noktalar</h3>
              <p id="nearbySubtitle" class="text-xs text-slate-500">Konum çekildiğinde 3 km yarıçapındaki en yakın hidrant ve acil dolum istasyonları listelenir.</p>
            </div>
            <span id="nearbyCountBadge" class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-bold bg-sky-100 text-sky-800 w-fit">
              0 Nokta
            </span>
          </div>

          <div id="nearbyListContainer" class="space-y-2.5 max-h-72 overflow-y-auto thin-scroll">
            <div class="text-sm text-slate-500 bg-slate-50 rounded-xl p-4 text-center border border-dashed border-slate-200">
              Yakındaki kayıtları görmek için <strong>Mevcut Konumumu Çek</strong> veya <strong>Konumumu Bul</strong> butonuna basın.
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- Filtreleme, Arama ve Kayıt Tablosu -->
    <section class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-5 sm:p-6">
      <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3 pb-4 mb-4 border-b border-slate-100">
        <div>
          <h2 class="text-lg font-bold text-slate-900">Kayıtlı Hidrant & Acil Dolum Listesi</h2>
          <p class="text-xs text-slate-500">Arama yapabilir, alanlara göre filtreleyebilir ve yetkili şifre ile düzenleme/silme yapabilirsiniz.</p>
        </div>
        <div class="flex items-center gap-2">
          <span id="filteredCountText" class="text-xs font-semibold text-slate-600 bg-slate-100 px-3 py-1.5 rounded-xl">0 kayıt gösteriliyor</span>
          <button id="btnResetFilters" type="button" class="px-3 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold transition cursor-pointer">
            Filtreleri Temizle
          </button>
        </div>
      </div>

      <!-- Arama ve Filtre Alanları -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-7 gap-3 mb-5">
        <div class="lg:col-span-2">
          <label for="filterSearch" class="block text-[11px] font-bold text-slate-600 uppercase mb-1">Arama</label>
          <input id="filterSearch" type="text" class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 px-3 py-2 text-xs sm:text-sm outline-none" placeholder="Sıra no, adres, açıklama..." />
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
          <label for="filterBasinc" class="block text-[11px] font-bold text-slate-600 uppercase mb-1">Basınç</label>
          <select id="filterBasinc" class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white px-2.5 py-2 text-xs sm:text-sm outline-none">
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

      <!-- Tablo -->
      <div class="overflow-x-auto thin-scroll rounded-xl border border-slate-200">
        <table class="w-full text-left border-collapse min-w-[1050px]">
          <thead>
            <tr class="bg-slate-800 text-white text-xs uppercase tracking-wider">
              <th class="py-3 px-3 font-bold">SIRA NO</th>
              <th class="py-3 px-3 font-bold">KONUM</th>
              <th class="py-3 px-3 font-bold">ADRES</th>
              <th class="py-3 px-3 font-bold">BÖLGE</th>
              <th class="py-3 px-3 font-bold">TÜR</th>
              <th class="py-3 px-3 font-bold">DURUM</th>
              <th class="py-3 px-3 font-bold">BASINC</th>
              <th class="py-3 px-3 font-bold">PERSONEL</th>
              <th class="py-3 px-3 font-bold">AÇIKLAMA</th>
              <th class="py-3 px-3 font-bold">MARKA</th>
              <th class="py-3 px-3 font-bold">SAAT/TARİH</th>
              <th class="py-3 px-3 font-bold text-center">İŞLEM</th>
            </tr>
          </thead>
          <tbody id="recordsTableBody" class="divide-y divide-slate-100 text-xs sm:text-sm">
            <!-- JS ile doldurulur -->
          </tbody>
        </table>
      </div>
    </section>

  </main>

  <!-- Google Sheet Web App URL Ayar Modalı -->
  <div id="settingsModal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-lg w-full p-6 shadow-2xl border border-slate-200 space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <h3 class="text-lg font-bold text-slate-900">Google Sheet Bağlantı Ayarları</h3>
        <button id="btnCloseSettings" type="button" class="text-slate-400 hover:text-slate-700 font-bold text-lg cursor-pointer">✕</button>
      </div>

      <p class="text-xs text-slate-600 leading-relaxed">
        Google Apps Script üzerinden yayınladığınız <strong>Web Uygulaması URL'sini</strong> aşağıya yapıştırın. URL bu tarayıcıda güvenli şekilde saklanır ve tüm kayıt, düzenleme, silme ve tanımlama işlemleri Google E-Tablonuz ile senkronize çalışır.
      </p>

      <div>
        <label for="scriptUrlInput" class="block text-xs font-bold text-slate-700 uppercase mb-1.5">Google Apps Script Web App URL</label>
        <input id="scriptUrlInput" type="url" class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 px-3.5 py-2.5 text-sm outline-none" placeholder="https://script.google.com/macros/s/.../exec" />
      </div>

      <div class="flex flex-wrap items-center justify-end gap-2 pt-2">
        <button id="btnClearScriptUrl" type="button" class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs sm:text-sm font-semibold transition cursor-pointer">
          Demo Moduna Dön
        </button>
        <button id="btnSaveScriptUrl" type="button" class="px-4 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-xs sm:text-sm font-bold shadow-sm transition cursor-pointer">
          Bağlan ve Senkronize Et
        </button>
      </div>
    </div>
  </div>

  <!-- Şifre Doğrulama Modalı (Düzenle / Sil / PDF / Excel) -->
  <div id="passwordModal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl border border-slate-200 space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <h3 id="passwordModalTitle" class="text-lg font-bold text-slate-900">Yetkili Onayı Gerekli</h3>
        <button id="btnClosePasswordModal" type="button" class="text-slate-400 hover:text-slate-700 font-bold text-lg cursor-pointer">✕</button>
      </div>

      <p id="passwordModalDesc" class="text-xs sm:text-sm text-slate-600">
        Bu işlemi gerçekleştirmek için yetkili şifresini giriniz.
      </p>

      <div>
        <label for="authPasswordInput" class="block text-xs font-bold text-slate-700 uppercase mb-1.5">Şifre</label>
        <input id="authPasswordInput" type="password" autocomplete="off" class="w-full rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:border-sky-500 focus:ring-2 focus:ring-sky-200 px-3.5 py-2.5 text-sm outline-none" placeholder="••••••••" />
      </div>

      <div class="flex items-center justify-end gap-2 pt-2">
        <button id="btnCancelPassword" type="button" class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs sm:text-sm font-semibold transition cursor-pointer">
          Vazgeç
        </button>
        <button id="btnConfirmPassword" type="button" class="px-4 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs sm:text-sm font-bold transition cursor-pointer">
          Onayla
        </button>
      </div>
    </div>
  </div>

  <script>
    /**
     * AOSB HİDRANT KONTROL TAKİP EKRANI - MURAT ORTAÇ
     * Tek dosya uygulama mantığı:
     * - Google Sheets Web App senkronizasyonu (fallback olarak örnek veriler)
     * - Bölge bazlı otomatik SIRA NO (1H1, 2H1, 3H1, 4H1, 5H1...)
     * - Kayıt anında otomatik DD.MM.YYYY - HH:mm tarih/saat
     * - Duruma göre renkli harita pinleri, 3 km yakınlık listesi ve OSRM rota yönlendirme
     * - Çoklu personel seçimi ve tüm tanımlarda açılır liste
     * - Şifre korumalı Düzenle, Sil, PDF ve Excel işlemleri (şifre ekranda hiçbir yerde görünmez)
     */

    const STORAGE_URL_KEY = "aosb_hidrant_script_url_v1";
    const DEFAULT_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbwW47g9hwdP2odgoGonLXW7dqOiaRwaR6AFQ7BByAqpP3EO_hdJEw8MlvlCyv3MMnhC5Q/exec";

    // Şifre doğrulama hash'i (şifre metni veya ipucu UI'da kesinlikle yer almaz)
    const PASS_DIGEST = "b751f497d3bb37388c913d76d093c4f3d67a63e52a560542c336386958e0d2ba";

    // Varsayılan Tanimlar yapısı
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

    // Başlangıç örnek kayıtları (Sheet bağlı değilken önizleme için kullanılır)
    const SAMPLE_RECORDS = [
      {
        "SIRA NO": "1H1",
        "KONUM": "37.041850, 36.245620",
        "ADRES": "1. Bölge Ana Cadde No: 12",
        "BÖLGE": "1.BÖLGE",
        "TÜR": "Hidrant",
        "DURUM": "Faal",
        "BASINC": "7 bar",
        "PERSONEL": "Murat ORTAÇ, Oğuzhan KARAPINAR",
        "AÇIKLAMA": "Ana hat girişi, basınç normal",
        "MARKA": "ULAŞ",
        "SAAT/TARİH": "11.12.2026 - 09:15"
      },
      {
        "SIRA NO": "1H2",
        "KONUM": "37.044120, 36.249840",
        "ADRES": "1. Bölge 4. Sokak Kavşağı",
        "BÖLGE": "1.BÖLGE",
        "TÜR": "Acil Dolum İtasyonu",
        "DURUM": "Bakım gerekli",
        "BASINC": "6 bar",
        "PERSONEL": "Mehmet AŞICI",
        "AÇIKLAMA": "Dolum vanası conta değişimi gerekli",
        "MARKA": "EPAŞ",
        "SAAT/TARİH": "11.12.2026 - 10:30"
      },
      {
        "SIRA NO": "2H1",
        "KONUM": "37.048900, 36.254300",
        "ADRES": "2. Bölge Sanayi Bulvarı No: 45",
        "BÖLGE": "2.BÖLGE",
        "TÜR": "Hidrant",
        "DURUM": "Gayrifaal",
        "BASINC": "4 bar",
        "PERSONEL": "Muhammet GÜL, Can BUZDAĞ",
        "AÇIKLAMA": "Ana vana kapalı kontrol edilecek",
        "MARKA": "ULAŞ",
        "SAAT/TARİH": "11.12.2026 - 11:20"
      },
      {
        "SIRA NO": "3H1",
        "KONUM": "37.052400, 36.261100",
        "ADRES": "3. Bölge Yeşil Alan Kenarı",
        "BÖLGE": "3.BÖLGE",
        "TÜR": "Hidrant",
        "DURUM": "Peyzaj",
        "BASINC": "5 bar",
        "PERSONEL": "Veysi GÜLSÜN",
        "AÇIKLAMA": "Peyzaj hattı bağlantılı",
        "MARKA": "EPAŞ",
        "SAAT/TARİH": "11.12.2026 - 12:05"
      }
    ];

    let records = [];
    let selectedPersonelList = [];
    let userLocation = null; // { lat, lng }
    let userMarker = null;
    let radiusCircle = null;
    let routeLayer = null;
    let pinLayerGroup = null;
    let map = null;
    let pendingPasswordAction = null; // { type: 'edit' | 'delete' | 'pdf' | 'excel', payload: any }

    // DOM Referansları
    const els = {
      syncStatusBadge: document.getElementById("syncStatusBadge"),
      lastSyncText: document.getElementById("lastSyncText"),
      toastBanner: document.getElementById("toastBanner"),
      toastBox: document.getElementById("toastBox"),
      toastMessage: document.getElementById("toastMessage"),
      btnCloseToast: document.getElementById("btnCloseToast"),

      statTotal: document.getElementById("statTotal"),
      statFaal: document.getElementById("statFaal"),
      statGayrifaal: document.getElementById("statGayrifaal"),
      statPeyzaj: document.getElementById("statPeyzaj"),
      statBakim: document.getElementById("statBakim"),

      form: document.getElementById("hydrantForm"),
      formTitle: document.getElementById("formTitle"),
      btnCancelEdit: document.getElementById("btnCancelEdit"),
      editingOriginalSiraNo: document.getElementById("editingOriginalSiraNo"),
      fBolge: document.getElementById("fBolge"),
      fSiraNo: document.getElementById("fSiraNo"),
      fKonum: document.getElementById("fKonum"),
      btnGetLocation: document.getElementById("btnGetLocation"),
      fAdres: document.getElementById("fAdres"),
      fTur: document.getElementById("fTur"),
      fDurum: document.getElementById("fDurum"),
      fBasinc: document.getElementById("fBasinc"),
      fMarka: document.getElementById("fMarka"),
      btnPersonelDropdown: document.getElementById("btnPersonelDropdown"),
      personelSelectedLabel: document.getElementById("personelSelectedLabel"),
      personelDropdownMenu: document.getElementById("personelDropdownMenu"),
      fAciklama: document.getElementById("fAciklama"),
      liveDateTimePreview: document.getElementById("liveDateTimePreview"),
      btnSaveRecord: document.getElementById("btnSaveRecord"),

      btnMapMyLocation: document.getElementById("btnMapMyLocation"),
      btnClearRoute: document.getElementById("btnClearRoute"),
      routeInfoBar: document.getElementById("routeInfoBar"),
      routeSummaryText: document.getElementById("routeSummaryText"),
      nearbySubtitle: document.getElementById("nearbySubtitle"),
      nearbyCountBadge: document.getElementById("nearbyCountBadge"),
      nearbyListContainer: document.getElementById("nearbyListContainer"),

      filterSearch: document.getElementById("filterSearch"),
      filterBolge: document.getElementById("filterBolge"),
      filterTur: document.getElementById("filterTur"),
      filterDurum: document.getElementById("filterDurum"),
      filterBasinc: document.getElementById("filterBasinc"),
      filterPersonel: document.getElementById("filterPersonel"),
      btnResetFilters: document.getElementById("btnResetFilters"),
      filteredCountText: document.getElementById("filteredCountText"),
      recordsTableBody: document.getElementById("recordsTableBody"),

      btnRefresh: document.getElementById("btnRefresh"),
      btnExportPdf: document.getElementById("btnExportPdf"),
      btnExportExcel: document.getElementById("btnExportExcel"),
      btnOpenSettings: document.getElementById("btnOpenSettings"),

      settingsModal: document.getElementById("settingsModal"),
      btnCloseSettings: document.getElementById("btnCloseSettings"),
      scriptUrlInput: document.getElementById("scriptUrlInput"),
      btnClearScriptUrl: document.getElementById("btnClearScriptUrl"),
      btnSaveScriptUrl: document.getElementById("btnSaveScriptUrl"),

      passwordModal: document.getElementById("passwordModal"),
      passwordModalTitle: document.getElementById("passwordModalTitle"),
      passwordModalDesc: document.getElementById("passwordModalDesc"),
      authPasswordInput: document.getElementById("authPasswordInput"),
      btnClosePasswordModal: document.getElementById("btnClosePasswordModal"),
      btnCancelPassword: document.getElementById("btnCancelPassword"),
      btnConfirmPassword: document.getElementById("btnConfirmPassword")
    };

    /**
     * Bildirim bannerı gösterir
     */
    function showToast(msg, type = "info") {
      els.toastBanner.classList.remove("hidden");
      els.toastMessage.textContent = msg;

      const styles = {
        info: "bg-sky-50 text-sky-900 border-sky-200",
        success: "bg-emerald-50 text-emerald-900 border-emerald-200",
        error: "bg-red-50 text-red-900 border-red-200",
        warning: "bg-amber-50 text-amber-900 border-amber-200"
      };
      els.toastBox.className = `rounded-2xl px-4 py-3 text-sm font-medium flex items-center justify-between gap-3 shadow-sm border ${styles[type] || styles.info}`;
    }

    function hideToast() {
      els.toastBanner.classList.add("hidden");
    }

    /**
     * Şu anki tarih ve saati DD.MM.YYYY - HH:mm formatında döner
     */
    function formatNowDateTime() {
      const now = new Date();
      const dd = String(now.getDate()).padStart(2, "0");
      const mm = String(now.getMonth() + 1).padStart(2, "0");
      const yyyy = now.getFullYear();
      const hh = String(now.getHours()).padStart(2, "0");
      const min = String(now.getMinutes()).padStart(2, "0");
      return `${dd}.${mm}.${yyyy} - ${hh}:${min}`;
    }

    function updateLiveClock() {
      els.liveDateTimePreview.textContent = formatNowDateTime();
    }

    /**
     * SHA-256 ile girilen şifreyi doğrular
     */
    async function sha256Hex(text) {
      const encoder = new TextEncoder();
      const data = encoder.encode(text);
      const hashBuffer = await crypto.subtle.digest("SHA-256", data);
      const hashArray = Array.from(new Uint8Array(hashBuffer));
      return hashArray.map(b => b.toString(16).padStart(2, "0")).join("");
    }

    async function isPasswordValidLocally(plainPassword) {
      const trimmed = String(plainPassword || "").trim();
      if (!trimmed) return false;
      const hex = await sha256Hex(trimmed);
      return hex === PASS_DIGEST;
    }

    /**
     * Kayıtlı veya varsayılan Google Apps Script URL'sini alır
     */
    function getScriptUrl() {
      const saved = localStorage.getItem(STORAGE_URL_KEY);
      if (saved === null) {
        return DEFAULT_SCRIPT_URL;
      }
      return saved.trim();
    }

    function updateSyncBadge(connected, labelText) {
      if (connected) {
        els.syncStatusBadge.className = "inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-400/30 font-medium";
        els.syncStatusBadge.innerHTML = `<span class="w-2 h-2 rounded-full bg-emerald-400"></span>${labelText || "Google Sheet Bağlı"}`;
      } else {
        els.syncStatusBadge.className = "inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full bg-amber-500/20 text-amber-300 border border-amber-400/30 font-medium";
        els.syncStatusBadge.innerHTML = `<span class="w-2 h-2 rounded-full bg-amber-400"></span>${labelText || "Demo Modu (Sheet Bağlanmadı)"}`;
      }
      els.lastSyncText.textContent = "Son güncelleme: " + formatNowDateTime();
    }

    /**
     * Açılır listeleri ve çoklu personel menüsünü doldurur
     */
    function populateSelectOptions() {
      const fillSelect = (selectEl, list, defaultText) => {
        const currentVal = selectEl.value;
        selectEl.innerHTML = `<option value="">${defaultText}</option>`;
        (list || []).forEach(item => {
          const opt = document.createElement("option");
          opt.value = item;
          opt.textContent = item;
          selectEl.appendChild(opt);
        });
        if (currentVal && Array.from(selectEl.options).some(o => o.value === currentVal)) {
          selectEl.value = currentVal;
        }
      };

      fillSelect(els.fBolge, definitions["BÖLGE"], "Bölge Seçiniz");
      fillSelect(els.fTur, definitions["TÜR"], "Tür Seçiniz");
      fillSelect(els.fDurum, definitions["DURUM"], "Durum Seçiniz");
      fillSelect(els.fBasinc, definitions["BASINC"], "Basınç Seçiniz");
      fillSelect(els.fMarka, definitions["MARKA"], "Marka Seçiniz");

      fillSelect(els.filterBolge, definitions["BÖLGE"], "Tüm Bölgeler");
      fillSelect(els.filterTur, definitions["TÜR"], "Tüm Türler");
      fillSelect(els.filterDurum, definitions["DURUM"], "Tüm Durumlar");
      fillSelect(els.filterBasinc, definitions["BASINC"], "Tüm Basınçlar");
      fillSelect(els.filterPersonel, definitions["PERSONEL"], "Tüm Personel");

      renderPersonelDropdownItems();
    }

    /**
     * Çoklu personel seçim listesini render eder
     */
    function renderPersonelDropdownItems() {
      els.personelDropdownMenu.innerHTML = "";
      (definitions["PERSONEL"] || []).forEach(person => {
        const checked = selectedPersonelList.includes(person);
        const row = document.createElement("label");
        row.className = "flex items-center gap-2.5 px-3 py-2 rounded-xl hover:bg-slate-100 cursor-pointer text-xs sm:text-sm font-medium text-slate-800";

        const cb = document.createElement("input");
        cb.type = "checkbox";
        cb.checked = checked;
        cb.className = "w-4 h-4 rounded border-slate-300 text-sky-600 focus:ring-sky-500 cursor-pointer";
        cb.addEventListener("change", () => {
          if (cb.checked) {
            if (!selectedPersonelList.includes(person)) {
              selectedPersonelList.push(person);
            }
          } else {
            selectedPersonelList = selectedPersonelList.filter(p => p !== person);
          }
          updatePersonelSelectedLabel();
        });

        const span = document.createElement("span");
        span.textContent = person;

        row.appendChild(cb);
        row.appendChild(span);
        els.personelDropdownMenu.appendChild(row);
      });
      updatePersonelSelectedLabel();
    }

    function updatePersonelSelectedLabel() {
      if (selectedPersonelList.length === 0) {
        els.personelSelectedLabel.textContent = "Personel Seçiniz...";
        els.personelSelectedLabel.className = "text-slate-500 truncate";
      } else {
        els.personelSelectedLabel.textContent = selectedPersonelList.join(", ");
        els.personelSelectedLabel.className = "text-slate-900 font-semibold truncate";
      }
    }

    /**
     * Seçilen BÖLGE'ye göre otomatik SIRA NO üretir (1.BÖLGE -> 1H1, 1H2... ; 2.BÖLGE -> 2H1...)
     */
    function computeNextSiraNo(bolgeValue, excludeSiraNo = "") {
      if (!bolgeValue) return "";
      const numMatch = String(bolgeValue).match(/(\d+)/);
      const regionDigit = numMatch ? numMatch[1] : "1";
      const prefix = `${regionDigit}H`;
      const pattern = new RegExp(`^${prefix}(\\d+)$`, "i");

      let maxSeq = 0;
      records.forEach(rec => {
        const sira = String(rec["SIRA NO"] || "").trim();
        if (excludeSiraNo && sira === excludeSiraNo) return;
        const m = sira.match(pattern);
        if (m) {
          const n = parseInt(m[1], 10);
          if (!isNaN(n) && n > maxSeq) {
            maxSeq = n;
          }
        }
      });

      return `${prefix}${maxSeq + 1}`;
    }

    /**
     * KONUM metninden { lat, lng } parse eder
     */
    function parseLatLng(konumStr) {
      if (!konumStr) return null;
      const parts = String(konumStr).split(",").map(s => parseFloat(s.trim()));
      if (parts.length >= 2 && !isNaN(parts[0]) && !isNaN(parts[1])) {
        if (Math.abs(parts[0]) <= 90 && Math.abs(parts[1]) <= 180) {
          return { lat: parts[0], lng: parts[1] };
        }
      }
      return null;
    }

    /**
     * İki koordinat arasındaki mesafeyi (km) Haversine formülüyle hesaplar
     */
    function haversineKm(lat1, lon1, lat2, lon2) {
      const R = 6371;
      const toRad = deg => (deg * Math.PI) / 180;
      const dLat = toRad(lat2 - lat1);
      const dLon = toRad(lon2 - lon1);
      const a =
        Math.sin(dLat / 2) * Math.sin(dLat / 2) +
        Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) *
        Math.sin(dLon / 2) * Math.sin(dLon / 2);
      const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
      return R * c;
    }

    /**
     * Duruma göre pin rengi ve rozet sınıfı döner
     * Faal -> Yeşil, Gayrifaal -> Kırmızı, Peyzaj -> Turuncu, Bakım gerekli -> Mavi
     */
    function getStatusStyle(durum) {
      const normalized = String(durum || "").trim().toLocaleLowerCase("tr");
      if (normalized === "faal") {
        return {
          hex: "#16a34a",
          badgeClass: "bg-emerald-100 text-emerald-800 border-emerald-200"
        };
      }
      if (normalized === "gayrifaal") {
        return {
          hex: "#dc2626",
          badgeClass: "bg-red-100 text-red-800 border-red-200"
        };
      }
      if (normalized === "peyzaj") {
        return {
          hex: "#ea580c",
          badgeClass: "bg-orange-100 text-orange-800 border-orange-200"
        };
      }
      if (normalized.includes("bakım") || normalized.includes("bakim")) {
        return {
          hex: "#2563eb",
          badgeClass: "bg-blue-100 text-blue-800 border-blue-200"
        };
      }
      return {
        hex: "#475569",
        badgeClass: "bg-slate-100 text-slate-800 border-slate-200"
      };
    }

    /**
     * Haritayı başlatır
     */
    function initMap() {
      map = L.map("map", {
        center: [37.0445, 36.2485],
        zoom: 14
      });

      L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
        maxZoom: 19,
        attribution: "&copy; OpenStreetMap katkıda bulunanlar"
      }).addTo(map);

      pinLayerGroup = L.layerGroup().addTo(map);

      // Haritaya tıklandığında formdaki KONUM alanını günceller
      map.on("click", function (e) {
        const lat = e.latlng.lat.toFixed(6);
        const lng = e.latlng.lng.toFixed(6);
        els.fKonum.value = `${lat}, ${lng}`;
        showToast(`Haritadan konum seçildi: ${lat}, ${lng}`, "info");
      });
    }

    /**
     * Haritadaki pinleri ve kullanıcı konumunu günceller
     */
    function renderMapPins(filteredList) {
      if (!map || !pinLayerGroup) return;
      pinLayerGroup.clearLayers();

      const bounds = [];

      (filteredList || records).forEach(rec => {
        const coords = parseLatLng(rec["KONUM"]);
        if (!coords) return;

        const st = getStatusStyle(rec["DURUM"]);
        const icon = L.divIcon({
          className: "",
          html: `<div class="custom-pin" style="width:30px;height:30px;background:${st.hex};">${escapeHtml(rec["SIRA NO"] || "H")}</div>`,
          iconSize: [30, 30],
          iconAnchor: [15, 15]
        });

        const marker = L.marker([coords.lat, coords.lng], { icon });
        const popupHtml = `
          <div class="text-xs space-y-1 min-w-[190px]">
            <div class="font-bold text-sm text-slate-900">${escapeHtml(rec["SIRA NO"])} — ${escapeHtml(rec["TÜR"])}</div>
            <div><span class="font-semibold">Durum:</span> <span style="color:${st.hex};font-weight:700;">${escapeHtml(rec["DURUM"])}</span></div>
            <div><span class="font-semibold">Bölge:</span> ${escapeHtml(rec["BÖLGE"])} | <span class="font-semibold">Basınç:</span> ${escapeHtml(rec["BASINC"])}</div>
            <div><span class="font-semibold">Adres:</span> ${escapeHtml(rec["ADRES"])}</div>
            <div><span class="font-semibold">Personel:</span> ${escapeHtml(rec["PERSONEL"])}</div>
            <div class="pt-1.5">
              <button type="button" onclick="window.routeToRecord('${escapeAttr(rec["SIRA NO"])}')" style="background:#0284c7;color:#fff;padding:4px 10px;border-radius:6px;font-weight:700;cursor:pointer;border:none;width:100%;">
                Git (En Kısa Yol)
              </button>
            </div>
          </div>
        `;
        marker.bindPopup(popupHtml);
        marker.addTo(pinLayerGroup);
        bounds.push([coords.lat, coords.lng]);
      });

      if (userLocation) {
        if (userMarker) map.removeLayer(userMarker);
        if (radiusCircle) map.removeLayer(radiusCircle);

        const userIcon = L.divIcon({
          className: "",
          html: `<div class="user-location-pin" title="Mevcut Konumunuz"></div>`,
          iconSize: [18, 18],
          iconAnchor: [9, 9]
        });

        userMarker = L.marker([userLocation.lat, userLocation.lng], { icon: userIcon })
          .bindPopup("<strong>Mevcut Konumunuz</strong>")
          .addTo(pinLayerGroup);

        radiusCircle = L.circle([userLocation.lat, userLocation.lng], {
          radius: 3000,
          color: "#0284c7",
          weight: 2,
          fillColor: "#38bdf8",
          fillOpacity: 0.08,
          dashArray: "6 6"
        }).addTo(pinLayerGroup);

        bounds.push([userLocation.lat, userLocation.lng]);
      }

      if (bounds.length > 0 && !routeLayer) {
        map.fitBounds(bounds, { padding: [35, 35], maxZoom: 16 });
      }
    }

    /**
     * Mevcut konumu çeker, KONUM alanına yazar ve 3 km yakınındaki kayıtları listeler
     */
    function fetchCurrentLocation(focusMap = true) {
      if (!navigator.geolocation) {
        showToast("Tarayıcınız konum servisini desteklemiyor.", "error");
        return;
      }

      showToast("Mevcut konumunuz alınıyor...", "info");
      navigator.geolocation.getCurrentPosition(
        pos => {
          const lat = Number(pos.coords.latitude.toFixed(6));
          const lng = Number(pos.coords.longitude.toFixed(6));
          userLocation = { lat, lng };
          els.fKonum.value = `${lat}, ${lng}`;

          if (focusMap && map) {
            map.setView([lat, lng], 15);
          }

          renderMapPins(getFilteredRecords());
          renderNearby3KmList();
          showToast(`Konum alındı: ${lat}, ${lng}`, "success");
        },
        err => {
          showToast(`Konum alınamadı: ${err.message || "İzin verilmedi."}`, "warning");
        },
        { enableHighAccuracy: true, timeout: 12000, maximumAge: 0 }
      );
    }

    /**
     * Mevcut konuma 3 km çapındaki en yakın kayıtları hesaplar ve listeler
     */
    function renderNearby3KmList() {
      if (!userLocation) {
        els.nearbyCountBadge.textContent = "0 Nokta";
        els.nearbySubtitle.textContent = "Konum çekildiğinde 3 km yarıçapındaki en yakın hidrant ve acil dolum istasyonları listelenir.";
        els.nearbyListContainer.innerHTML = `
          <div class="text-sm text-slate-500 bg-slate-50 rounded-xl p-4 text-center border border-dashed border-slate-200">
            Yakındaki kayıtları görmek için <strong>Mevcut Konumumu Çek</strong> veya <strong>Konumumu Bul</strong> butonuna basın.
          </div>
        `;
        return;
      }

      const items = [];
      records.forEach(rec => {
        const coords = parseLatLng(rec["KONUM"]);
        if (!coords) return;
        const distKm = haversineKm(userLocation.lat, userLocation.lng, coords.lat, coords.lng);
        if (distKm <= 3.0) {
          items.push({ rec, distKm });
        }
      });

      items.sort((a, b) => a.distKm - b.distKm);
      els.nearbyCountBadge.textContent = `${items.length} Nokta (3 KM)`;
      els.nearbySubtitle.textContent = `Konumunuz (${userLocation.lat}, ${userLocation.lng}) baz alınarak 3 km çapındaki en yakın noktalar sıralandı.`;

      if (items.length === 0) {
        els.nearbyListContainer.innerHTML = `
          <div class="text-sm text-slate-600 bg-amber-50 rounded-xl p-4 text-center border border-amber-200">
            Mevcut konumunuza 3 km çapında kayıtlı hidrant veya acil dolum istasyonu bulunamadı.
          </div>
        `;
        return;
      }

      els.nearbyListContainer.innerHTML = "";
      items.forEach(({ rec, distKm }) => {
        const st = getStatusStyle(rec["DURUM"]);
        const row = document.createElement("div");
        row.className = "flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 p-3 rounded-xl border border-slate-200 bg-slate-50/70 hover:bg-white transition";

        const distText = distKm < 1 ? `${Math.round(distKm * 1000)} m` : `${distKm.toFixed(2)} km`;

        row.innerHTML = `
          <div class="space-y-1 min-w-0">
            <div class="flex flex-wrap items-center gap-2">
              <span class="font-extrabold text-sm text-slate-900">${escapeHtml(rec["SIRA NO"])}</span>
              <span class="text-xs font-bold px-2 py-0.5 rounded-full border ${st.badgeClass}">${escapeHtml(rec["DURUM"])}</span>
              <span class="text-xs font-semibold text-slate-600">${escapeHtml(rec["TÜR"])} • ${escapeHtml(rec["BÖLGE"])}</span>
              <span class="text-xs font-bold text-sky-700 bg-sky-100 px-2 py-0.5 rounded-full">~${distText}</span>
            </div>
            <div class="text-xs text-slate-600 truncate">${escapeHtml(rec["ADRES"] || rec["KONUM"])}</div>
          </div>
          <button type="button" onclick="window.routeToRecord('${escapeAttr(rec["SIRA NO"])}')" class="shrink-0 inline-flex items-center justify-center gap-1.5 px-4 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-xs font-bold shadow-sm transition cursor-pointer">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7" />
            </svg>
            Git
          </button>
        `;
        els.nearbyListContainer.appendChild(row);
      });
    }

    /**
     * Mevcut konumdan seçilen kayda en kısa yolu OSRM üzerinden çizer
     */
    window.routeToRecord = async function (siraNo) {
      const target = records.find(r => String(r["SIRA NO"]) === String(siraNo));
      if (!target) {
        showToast("Hedef kayıt bulunamadı.", "error");
        return;
      }

      const dest = parseLatLng(target["KONUM"]);
      if (!dest) {
        showToast("Bu kaydın geçerli koordinatı bulunmuyor.", "warning");
        return;
      }

      if (!userLocation) {
        showToast("Önce mevcut konumunuz alınıyor...", "info");
        if (!navigator.geolocation) {
          showToast("Konum servisi kullanılamıyor.", "error");
          return;
        }
        try {
          const pos = await new Promise((resolve, reject) => {
            navigator.geolocation.getCurrentPosition(resolve, reject, { enableHighAccuracy: true, timeout: 10000 });
          });
          userLocation = {
            lat: Number(pos.coords.latitude.toFixed(6)),
            lng: Number(pos.coords.longitude.toFixed(6))
          };
          els.fKonum.value = `${userLocation.lat}, ${userLocation.lng}`;
          renderMapPins(getFilteredRecords());
          renderNearby3KmList();
        } catch (err) {
          showToast("Rota çizmek için mevcut konumunuza izin vermelisiniz.", "warning");
          return;
        }
      }

      clearRouteLine(false);

      try {
        const url = `https://router.project-osrm.org/route/v1/driving/${userLocation.lng},${userLocation.lat};${dest.lng},${dest.lat}?overview=full&geometries=geojson`;
        const resp = await fetch(url);
        const data = await resp.json();

        if (data && data.code === "Ok" && data.routes && data.routes.length > 0) {
          const route = data.routes[0];
          const latLngs = route.geometry.coordinates.map(coord => [coord[1], coord[0]]);

          routeLayer = L.polyline(latLngs, {
            color: "#0284c7",
            weight: 5,
            opacity: 0.9
          }).addTo(map);

          const distKm = (route.distance / 1000).toFixed(2);
          const mins = Math.max(1, Math.round(route.duration / 60));

          els.routeSummaryText.textContent = `En Kısa Rota: ${target["SIRA NO"]} (${target["TÜR"]}) — Mesafe: ${distKm} km • Tahmini Süre: ~${mins} dk`;
          els.routeInfoBar.classList.remove("hidden");
          els.btnClearRoute.classList.remove("hidden");
          map.fitBounds(routeLayer.getBounds(), { padding: [40, 40] });
          return;
        }
      } catch (err) {
        // Ağ veya OSRM hatasında kuş uçuşu yedek rota çizilir
      }

      const fallbackLine = [
        [userLocation.lat, userLocation.lng],
        [dest.lat, dest.lng]
      ];
      routeLayer = L.polyline(fallbackLine, {
        color: "#0284c7",
        weight: 4,
        dashArray: "8 8"
      }).addTo(map);

      const straightKm = haversineKm(userLocation.lat, userLocation.lng, dest.lat, dest.lng).toFixed(2);
      els.routeSummaryText.textContent = `Doğrudan Güzergah: ${target["SIRA NO"]} — Mesafe: ~${straightKm} km`;
      els.routeInfoBar.classList.remove("hidden");
      els.btnClearRoute.classList.remove("hidden");
      map.fitBounds(routeLayer.getBounds(), { padding: [40, 40] });
    };

    function clearRouteLine(recenter = true) {
      if (routeLayer && map) {
        map.removeLayer(routeLayer);
        routeLayer = null;
      }
      els.routeInfoBar.classList.add("hidden");
      els.btnClearRoute.classList.add("hidden");
      if (recenter) {
        renderMapPins(getFilteredRecords());
      }
    }

    /**
     * Filtrelenmiş kayıtları döner
     */
    function getFilteredRecords() {
      const q = (els.filterSearch.value || "").trim().toLocaleLowerCase("tr");
      const fBolge = els.filterBolge.value;
      const fTur = els.filterTur.value;
      const fDurum = els.filterDurum.value;
      const fBasinc = els.filterBasinc.value;
      const fPersonel = els.filterPersonel.value;

      return records.filter(rec => {
        if (fBolge && rec["BÖLGE"] !== fBolge) return false;
        if (fTur && rec["TÜR"] !== fTur) return false;
        if (fDurum && rec["DURUM"] !== fDurum) return false;
        if (fBasinc && rec["BASINC"] !== fBasinc) return false;
        if (fPersonel) {
          const recPersons = String(rec["PERSONEL"] || "").split(",").map(s => s.trim());
          if (!recPersons.includes(fPersonel)) return false;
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
          ].join(" ").toLocaleLowerCase("tr");
          if (!hay.includes(q)) return false;
        }
        return true;
      });
    }

    /**
     * İstatistik kartlarını, tabloyu, haritayı ve yakın noktaları günceller
     */
    function refreshUI() {
      updateStats();
      const filtered = getFilteredRecords();
      renderTable(filtered);
      renderMapPins(filtered);
      renderNearby3KmList();
    }

    function updateStats() {
      els.statTotal.textContent = records.length;
      const countBy = statusName =>
        records.filter(r => String(r["DURUM"] || "").trim().toLocaleLowerCase("tr") === statusName).length;

      els.statFaal.textContent = countBy("faal");
      els.statGayrifaal.textContent = countBy("gayrifaal");
      els.statPeyzaj.textContent = countBy("peyzaj");
      els.statBakim.textContent = records.filter(r => {
        const s = String(r["DURUM"] || "").trim().toLocaleLowerCase("tr");
        return s.includes("bakım") || s.includes("bakim");
      }).length;
    }

    function renderTable(list) {
      els.filteredCountText.textContent = `${list.length} / ${records.length} kayıt gösteriliyor`;
      els.recordsTableBody.innerHTML = "";

      if (list.length === 0) {
        els.recordsTableBody.innerHTML = `
          <tr>
            <td colspan="12" class="py-8 px-4 text-center text-slate-500">
              Filtre kriterlerine uygun kayıt bulunamadı.
            </td>
          </tr>
        `;
        return;
      }

      list.forEach(rec => {
        const st = getStatusStyle(rec["DURUM"]);
        const tr = document.createElement("tr");
        tr.className = "hover:bg-slate-50/90 transition";

        tr.innerHTML = `
          <td class="py-3 px-3 font-extrabold text-slate-900 whitespace-nowrap">${escapeHtml(rec["SIRA NO"])}</td>
          <td class="py-3 px-3 font-mono text-xs text-slate-700 whitespace-nowrap">${escapeHtml(rec["KONUM"])}</td>
          <td class="py-3 px-3 text-slate-800 min-w-[160px]">${escapeHtml(rec["ADRES"])}</td>
          <td class="py-3 px-3 font-semibold text-slate-700 whitespace-nowrap">${escapeHtml(rec["BÖLGE"])}</td>
          <td class="py-3 px-3 text-slate-800 whitespace-nowrap">${escapeHtml(rec["TÜR"])}</td>
          <td class="py-3 px-3 whitespace-nowrap">
            <span class="inline-block px-2.5 py-0.5 rounded-full text-xs font-bold border ${st.badgeClass}">
              ${escapeHtml(rec["DURUM"])}
            </span>
          </td>
          <td class="py-3 px-3 font-semibold text-slate-800 whitespace-nowrap">${escapeHtml(rec["BASINC"])}</td>
          <td class="py-3 px-3 text-slate-700 min-w-[150px]">${escapeHtml(rec["PERSONEL"])}</td>
          <td class="py-3 px-3 text-slate-600 min-w-[150px]">${escapeHtml(rec["AÇIKLAMA"])}</td>
          <td class="py-3 px-3 font-semibold text-slate-800 whitespace-nowrap">${escapeHtml(rec["MARKA"])}</td>
          <td class="py-3 px-3 font-mono text-xs text-slate-600 whitespace-nowrap">${escapeHtml(rec["SAAT/TARİH"])}</td>
          <td class="py-3 px-3 whitespace-nowrap text-center">
            <div class="inline-flex items-center gap-1.5">
              <button type="button" onclick="window.requestEditRecord('${escapeAttr(rec["SIRA NO"])}')" class="px-2.5 py-1.5 rounded-lg bg-amber-100 hover:bg-amber-200 text-amber-900 text-xs font-bold transition cursor-pointer">
                Düzenle
              </button>
              <button type="button" onclick="window.requestDeleteRecord('${escapeAttr(rec["SIRA NO"])}')" class="px-2.5 py-1.5 rounded-lg bg-red-100 hover:bg-red-200 text-red-800 text-xs font-bold transition cursor-pointer">
                Sil
              </button>
            </div>
          </td>
        `;
        els.recordsTableBody.appendChild(tr);
      });
    }

    /**
     * Formu sıfırlar ve yeni kayıt moduna döner
     */
    function resetFormToCreate() {
      els.editingOriginalSiraNo.value = "";
      els.formTitle.textContent = "Yeni Kayıt Oluştur";
      els.btnCancelEdit.classList.add("hidden");
      els.btnSaveRecord.textContent = "KAYDET";

      els.form.reset();
      els.fSiraNo.value = "";
      selectedPersonelList = [];
      updatePersonelSelectedLabel();
      renderPersonelDropdownItems();
      updateLiveClock();
    }

    /**
     * Düzenleme modunu açar (şifre doğrulamasından sonra çağrılır)
     */
    function openEditMode(siraNo) {
      const target = records.find(r => String(r["SIRA NO"]) === String(siraNo));
      if (!target) {
        showToast("Düzenlenecek kayıt bulunamadı.", "error");
        return;
      }

      els.editingOriginalSiraNo.value = target["SIRA NO"];
      els.formTitle.textContent = `Kayıt Düzenle (${target["SIRA NO"]})`;
      els.btnCancelEdit.classList.remove("hidden");
      els.btnSaveRecord.textContent = "DEĞİŞİKLİĞİ KAYDET";

      els.fBolge.value = target["BÖLGE"] || "";
      els.fSiraNo.value = target["SIRA NO"] || "";
      els.fKonum.value = target["KONUM"] || "";
      els.fAdres.value = target["ADRES"] || "";
      els.fTur.value = target["TÜR"] || "";
      els.fDurum.value = target["DURUM"] || "";
      els.fBasinc.value = target["BASINC"] || "";
      els.fMarka.value = target["MARKA"] || "";
      els.fAciklama.value = target["AÇIKLAMA"] || "";

      selectedPersonelList = String(target["PERSONEL"] || "")
        .split(",")
        .map(s => s.trim())
        .filter(Boolean);
      renderPersonelDropdownItems();

      els.form.scrollIntoView({ behavior: "smooth", block: "start" });
      showToast(`${target["SIRA NO"]} kaydı düzenleme için yüklendi.`, "info");
    }

    /**
     * Şifre modalını açar
     */
    function openPasswordModal(actionType, payload, titleText, descText) {
      pendingPasswordAction = { type: actionType, payload };
      els.passwordModalTitle.textContent = titleText || "Yetkili Onayı Gerekli";
      els.passwordModalDesc.textContent = descText || "Bu işlemi gerçekleştirmek için yetkili şifresini giriniz.";
      els.authPasswordInput.value = "";
      els.passwordModal.classList.remove("hidden");
      setTimeout(() => els.authPasswordInput.focus(), 50);
    }

    function closePasswordModal() {
      pendingPasswordAction = null;
      els.authPasswordInput.value = "";
      els.passwordModal.classList.add("hidden");
    }

    window.requestEditRecord = function (siraNo) {
      openPasswordModal(
        "edit",
        siraNo,
        "Düzenleme İçin Şifre Doğrulama",
        `${siraNo} numaralı kaydı düzenlemek için yetkili şifresini giriniz.`
      );
    };

    window.requestDeleteRecord = function (siraNo) {
      openPasswordModal(
        "delete",
        siraNo,
        "Silme İçin Şifre Doğrulama",
        `${siraNo} numaralı kaydı kalıcı olarak silmek için yetkili şifresini giriniz.`
      );
    };

    /**
     * Şifre onaylandığında bekleyen aksiyonu yürütür
     */
    async function handlePasswordConfirm() {
      const enteredPass = els.authPasswordInput.value;
      if (!enteredPass) {
        showToast("Lütfen şifre giriniz.", "warning");
        return;
      }

      const scriptUrl = getScriptUrl();
      let valid = await isPasswordValidLocally(enteredPass);

      // Google Sheet bağlıysa sunucu tarafında da şifreyi doğrula
      if (scriptUrl) {
        try {
          const resp = await fetch(scriptUrl, {
            method: "POST",
            headers: { "Content-Type": "text/plain;charset=utf-8" },
            body: JSON.stringify({ action: "verifyPassword", password: enteredPass })
          });
          const data = await resp.json();
          if (data && data.ok) {
            valid = Boolean(data.valid);
          }
        } catch (err) {
          // Yerel doğrulama sonucu kullanılır
        }
      }

      if (!valid) {
        showToast("Girilen şifre hatalı! İşlem iptal edildi.", "error");
        return;
      }

      const act = pendingPasswordAction;
      const verifiedPassword = enteredPass;
      closePasswordModal();

      if (!act) return;

      if (act.type === "edit") {
        openEditMode(act.payload);
      } else if (act.type === "delete") {
        await performDeleteRecord(act.payload, verifiedPassword);
      } else if (act.type === "pdf") {
        exportRecordsToPdf();
      } else if (act.type === "excel") {
        exportRecordsToExcel();
      }
    }

    /**
     * Form gönderimi: Yeni kayıt oluşturur veya düzenlenmiş kaydı kaydeder
     */
    async function handleFormSubmit(e) {
      e.preventDefault();

      if (selectedPersonelList.length === 0) {
        showToast("Lütfen en az bir PERSONEL seçiniz.", "warning");
        return;
      }

      const isEditing = Boolean(els.editingOriginalSiraNo.value);
      const originalSiraNo = els.editingOriginalSiraNo.value;
      const bolgeVal = els.fBolge.value;
      const siraNoVal = isEditing
        ? (els.fSiraNo.value || originalSiraNo)
        : computeNextSiraNo(bolgeVal);

      const recordPayload = {
        "SIRA NO": siraNoVal,
        "KONUM": els.fKonum.value.trim(),
        "ADRES": els.fAdres.value.trim(),
        "BÖLGE": bolgeVal,
        "TÜR": els.fTur.value,
        "DURUM": els.fDurum.value,
        "BASINC": els.fBasinc.value,
        "PERSONEL": selectedPersonelList.join(", "),
        "AÇIKLAMA": els.fAciklama.value.trim(),
        "MARKA": els.fMarka.value,
        "SAAT/TARİH": formatNowDateTime()
      };

      const scriptUrl = getScriptUrl();
      els.btnSaveRecord.disabled = true;

      try {
        if (scriptUrl) {
          const bodyObj = isEditing
            ? { action: "update", originalSiraNo, record: recordPayload }
            : { action: "create", record: recordPayload };

          // Düzenleme sırasında şifre gerekirse sorulmuş olmalı; Sheet tarafı için güncel şifreyi sor
          if (isEditing) {
            const passInput = await promptPasswordForSync("Düzenlemeyi Google Sheet'e kaydetmek için şifreyi tekrar giriniz.");
            if (!passInput) {
              els.btnSaveRecord.disabled = false;
              return;
            }
            bodyObj.password = passInput;
          }

          const resp = await fetch(scriptUrl, {
            method: "POST",
            headers: { "Content-Type": "text/plain;charset=utf-8" },
            body: JSON.stringify(bodyObj)
          });
          const data = await resp.json();
          if (!data.ok) {
            throw new Error(data.error || "Google Sheet kayıt hatası.");
          }
          if (Array.isArray(data.records)) {
            records = data.records;
          } else {
            await syncFromGoogleSheet(false);
          }
          updateSyncBadge(true, "Google Sheet Senkron");
          showToast(isEditing ? "Değişiklikler Google Sheet'e kaydedildi." : "Yeni kayıt Google Sheet'e eklendi.", "success");
        } else {
          // Demo / yerel mod
          if (isEditing) {
            const idx = records.findIndex(r => String(r["SIRA NO"]) === originalSiraNo);
            if (idx !== -1) records[idx] = recordPayload;
          } else {
            records.push(recordPayload);
          }
          showToast(isEditing ? "Kayıt güncellendi (Demo Modu)." : "Kayıt eklendi (Demo Modu).", "success");
        }

        resetFormToCreate();
        refreshUI();
      } catch (err) {
        showToast(`Kayıt sırasında hata: ${err.message || err}`, "error");
      } finally {
        els.btnSaveRecord.disabled = false;
      }
    }

    /**
     * Sheet güncelleme senkronizasyonu için şifre alır
     */
    function promptPasswordForSync(descText) {
      return new Promise(resolve => {
        els.passwordModalTitle.textContent = "Google Sheet Kayıt Onayı";
        els.passwordModalDesc.textContent = descText;
        els.authPasswordInput.value = "";
        els.passwordModal.classList.remove("hidden");
        setTimeout(() => els.authPasswordInput.focus(), 50);

        const onConfirm = () => {
          const val = els.authPasswordInput.value;
          cleanup();
          resolve(val);
        };
        const onCancel = () => {
          cleanup();
          resolve("");
        };
        const cleanup = () => {
          els.passwordModal.classList.add("hidden");
          els.authPasswordInput.value = "";
          els.btnConfirmPassword.removeEventListener("click", onConfirm);
          els.btnCancelPassword.removeEventListener("click", onCancel);
          els.btnClosePasswordModal.removeEventListener("click", onCancel);
        };

        els.btnConfirmPassword.addEventListener("click", onConfirm);
        els.btnCancelPassword.addEventListener("click", onCancel);
        els.btnClosePasswordModal.addEventListener("click", onCancel);
      });
    }

    /**
     * Kaydı siler (Google Sheet bağlıysa sheet'ten de siler)
     */
    async function performDeleteRecord(siraNo, password) {
      const scriptUrl = getScriptUrl();
      try {
        if (scriptUrl) {
          const resp = await fetch(scriptUrl, {
            method: "POST",
            headers: { "Content-Type": "text/plain;charset=utf-8" },
            body: JSON.stringify({ action: "delete", siraNo, password })
          });
          const data = await resp.json();
          if (!data.ok) {
            throw new Error(data.error || "Silme işlemi başarısız.");
          }
          if (Array.isArray(data.records)) {
            records = data.records;
          } else {
            await syncFromGoogleSheet(false);
          }
          showToast(`${siraNo} kaydı Google Sheet'ten silindi.`, "success");
        } else {
          records = records.filter(r => String(r["SIRA NO"]) !== String(siraNo));
          showToast(`${siraNo} kaydı silindi (Demo Modu).`, "success");
        }

        if (els.editingOriginalSiraNo.value === String(siraNo)) {
          resetFormToCreate();
        }
        refreshUI();
      } catch (err) {
        showToast(`Silme hatası: ${err.message || err}`, "error");
      }
    }

    /**
     * Google Sheet Web App'ten kayıtları ve tanımları çeker
     */
    async function syncFromGoogleSheet(showNotify = true) {
      const scriptUrl = getScriptUrl();
      if (!scriptUrl) {
        records = SAMPLE_RECORDS.slice();
        populateSelectOptions();
        updateSyncBadge(false, "Demo Modu (Sheet Bağlanmadı)");
        refreshUI();
        return;
      }

      try {
        const resp = await fetch(`${scriptUrl}?action=getAll`, { method: "GET" });
        const data = await resp.json();
        if (!data || !data.ok) {
          throw new Error((data && data.error) || "Veriler çekilemedi.");
        }

        if (Array.isArray(data.records)) {
          records = data.records;
        }
        if (data.definitions && typeof data.definitions === "object") {
          definitions = {
            ...definitions,
            ...data.definitions
          };
          populateSelectOptions();
        }

        updateSyncBadge(true, "Google Sheet Bağlı");
        refreshUI();
        if (showNotify) {
          showToast("Google Sheet verileri başarıyla senkronize edildi.", "success");
        }
      } catch (err) {
        updateSyncBadge(false, "Bağlantı Hatası");
        if (records.length === 0) {
          records = SAMPLE_RECORDS.slice();
          refreshUI();
        }
        if (showNotify) {
          showToast(`Sheet senkronizasyon hatası: ${err.message || err}`, "error");
        }
      }
    }

    /**
     * Excel (.xlsx) çıktısı alır
     */
    function exportRecordsToExcel() {
      try {
        const rowsToExport = getFilteredRecords();
        const headers = [
          "SIRA NO", "KONUM", "ADRES", "BÖLGE", "TÜR",
          "DURUM", "BASINC", "PERSONEL", "AÇIKLAMA", "MARKA", "SAAT/TARİH"
        ];
        const sheetData = rowsToExport.map(r => {
          const obj = {};
          headers.forEach(h => {
            obj[h] = r[h] || "";
          });
          return obj;
        });

        const ws = XLSX.utils.json_to_sheet(sheetData, { header: headers });
        const wb = XLSX.utils.book_new();
        XLSX.utils.book_append_sheet(wb, ws, "Hidrant_Kayitlari");
        XLSX.writeFile(wb, `AOSB_Hidrant_Kayitlari_${formatNowDateTime().replace(/[:\s.]/g, "_")}.xlsx`);
        showToast("Excel dosyası başarıyla indirildi.", "success");
      } catch (err) {
        showToast(`Excel çıktısı alınamadı: ${err.message || err}`, "error");
      }
    }

    /**
     * PDF çıktısı alır (Türkçe karakter uyumlu transliteration ile düzgün tablo oluşturur)
     */
    function trSafe(str) {
      return String(str || "")
        .replace(/ğ/g, "g").replace(/Ğ/g, "G")
        .replace(/ü/g, "u").replace(/Ü/g, "U")
        .replace(/ş/g, "s").replace(/Ş/g, "S")
        .replace(/ı/g, "i").replace(/İ/g, "I")
        .replace(/ö/g, "o").replace(/Ö/g, "O")
        .replace(/ç/g, "c").replace(/Ç/g, "C");
    }

    function exportRecordsToPdf() {
      try {
        const { jsPDF } = window.jspdf;
        const doc = new jsPDF({ orientation: "landscape", unit: "pt", format: "a4" });

        doc.setFontSize(13);
        doc.text(trSafe("AOSB HIDRANT KONTROL TAKIP EKRANI - MURAT ORTAC"), 36, 36);
        doc.setFontSize(9);
        doc.text(trSafe(`Olusturulma Tarihi: ${formatNowDateTime()}`), 36, 52);

        const headers = [
          "SIRA NO", "KONUM", "ADRES", "BOLGE", "TUR",
          "DURUM", "BASINC", "PERSONEL", "ACIKLAMA", "MARKA", "SAAT/TARIH"
        ].map(trSafe);

        const bodyRows = getFilteredRecords().map(r => [
          r["SIRA NO"],
          r["KONUM"],
          r["ADRES"],
          r["BÖLGE"],
          r["TÜR"],
          r["DURUM"],
          r["BASINC"],
          r["PERSONEL"],
          r["AÇIKLAMA"],
          r["MARKA"],
          r["SAAT/TARİH"]
        ].map(trSafe));

        doc.autoTable({
          head: [headers],
          body: bodyRows,
          startY: 64,
          styles: { fontSize: 7.5, cellPadding: 4 },
          headStyles: { fillColor: [30, 41, 59], textColor: 255 }
        });

        doc.save(`AOSB_Hidrant_Rapor_${formatNowDateTime().replace(/[:\s.]/g, "_")}.pdf`);
        showToast("PDF raporu başarıyla oluşturuldu.", "success");
      } catch (err) {
        showToast(`PDF çıktısı alınamadı: ${err.message || err}`, "error");
      }
    }

    /**
     * HTML kaçış yardımcıları
     */
    function escapeHtml(str) {
      return String(str || "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    function escapeAttr(str) {
      return String(str || "").replace(/\\/g, "\\\\").replace(/'/g, "\\'");
    }

    /**
     * Olay Dinleyicileri
     */
    function bindEvents() {
      els.btnCloseToast.addEventListener("click", hideToast);

      // Bölge seçildiğinde otomatik SIRA NO üretimi
      els.fBolge.addEventListener("change", () => {
        const isEditing = Boolean(els.editingOriginalSiraNo.value);
        if (!isEditing) {
          els.fSiraNo.value = computeNextSiraNo(els.fBolge.value);
        }
      });

      // Konum butonları
      els.btnGetLocation.addEventListener("click", () => fetchCurrentLocation(true));
      els.btnMapMyLocation.addEventListener("click", () => fetchCurrentLocation(true));
      els.btnClearRoute.addEventListener("click", () => clearRouteLine(true));

      // Çoklu personel açılır menüsü
      els.btnPersonelDropdown.addEventListener("click", e => {
        e.stopPropagation();
        els.personelDropdownMenu.classList.toggle("hidden");
      });
      document.addEventListener("click", e => {
        if (!document.getElementById("personelMultiWrapper").contains(e.target)) {
          els.personelDropdownMenu.classList.add("hidden");
        }
      });

      // Form gönderme ve düzenleme iptali
      els.form.addEventListener("submit", handleFormSubmit);
      els.btnCancelEdit.addEventListener("click", () => {
        resetFormToCreate();
        showToast("Düzenleme iptal edildi.", "info");
      });

      // Filtre ve arama
      [els.filterSearch, els.filterBolge, els.filterTur, els.filterDurum, els.filterBasinc, els.filterPersonel].forEach(el => {
        el.addEventListener("input", refreshUI);
        el.addEventListener("change", refreshUI);
      });

      els.btnResetFilters.addEventListener("click", () => {
        els.filterSearch.value = "";
        els.filterBolge.value = "";
        els.filterTur.value = "";
        els.filterDurum.value = "";
        els.filterBasinc.value = "";
        els.filterPersonel.value = "";
        refreshUI();
      });

      // Yenile & PDF & Excel (Şifre korumalı)
      els.btnRefresh.addEventListener("click", () => syncFromGoogleSheet(true));

      els.btnExportPdf.addEventListener("click", () => {
        openPasswordModal(
          "pdf",
          null,
          "PDF Çıktısı İçin Şifre Doğrulama",
          "PDF raporu indirmek için yetkili şifresini giriniz."
        );
      });

      els.btnExportExcel.addEventListener("click", () => {
        openPasswordModal(
          "excel",
          null,
          "Excel Çıktısı İçin Şifre Doğrulama",
          "Excel (.xlsx) dosyasını indirmek için yetkili şifresini giriniz."
        );
      });

      // Ayarlar modalı
      els.btnOpenSettings.addEventListener("click", () => {
        els.scriptUrlInput.value = getScriptUrl();
        els.settingsModal.classList.remove("hidden");
      });
      els.btnCloseSettings.addEventListener("click", () => {
        els.settingsModal.classList.add("hidden");
      });
      els.btnSaveScriptUrl.addEventListener("click", async () => {
        const urlVal = els.scriptUrlInput.value.trim();
        if (!urlVal) {
          showToast("Lütfen geçerli bir Web App URL'si girin.", "warning");
          return;
        }
        localStorage.setItem(STORAGE_URL_KEY, urlVal);
        els.settingsModal.classList.add("hidden");
        await syncFromGoogleSheet(true);
      });
      els.btnClearScriptUrl.addEventListener("click", async () => {
        localStorage.setItem(STORAGE_URL_KEY, "");
        els.scriptUrlInput.value = "";
        els.settingsModal.classList.add("hidden");
        await syncFromGoogleSheet(true);
        showToast("Demo moduna dönüldü.", "info");
      });

      // Şifre modalı Enter tuşu ve butonları
      els.btnConfirmPassword.addEventListener("click", handlePasswordConfirm);
      els.btnCancelPassword.addEventListener("click", closePasswordModal);
      els.btnClosePasswordModal.addEventListener("click", closePasswordModal);
      els.authPasswordInput.addEventListener("keydown", e => {
        if (e.key === "Enter") {
          e.preventDefault();
          handlePasswordConfirm();
        }
      });
    }

    // Uygulama Başlatma
    window.addEventListener("DOMContentLoaded", async () => {
      initMap();
      populateSelectOptions();
      bindEvents();
      updateLiveClock();
      setInterval(updateLiveClock, 15000);
      await syncFromGoogleSheet(false);
    });
  </script>
</body>
</html>

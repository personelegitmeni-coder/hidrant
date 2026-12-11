<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AOSB HİDRANT KONTROL TAKİP EKRANI-MURAT ORTAÇ</title>

  <!-- Inter Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Leaflet Map -->
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" crossorigin="" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" crossorigin=""></script>

  <!-- SheetJS (Excel Export) -->
  <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/xlsx.full.min.js"></script>

  <!-- jsPDF & AutoTable (PDF Export) -->
  <script src="https://cdn.jsdelivr.net/npm/jspdf@2.5.1/dist/jspdf.umd.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/jspdf-autotable@3.8.2/dist/jspdf.plugin.autotable.min.js"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif']
          }
        }
      }
    };
  </script>

  <style>
    body {
      font-family: 'Inter', system-ui, sans-serif;
      background: linear-gradient(180deg, #e0f2fe 0%, #f8fafc 240px, #f1f5f9 100%);
      color: #0f172a;
    }

    #map {
      height: 310px;
      width: 100%;
      z-index: 1;
      border-radius: 0.75rem;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col text-slate-900">

  <!-- TOP BAR (NO VISIBLE PASSWORD BOX ON SCREEN) -->
  <header class="bg-gradient-to-r from-blue-700 via-indigo-700 to-sky-600 text-white shadow-sm sticky top-0 z-30">
    <div class="max-w-6xl mx-auto px-4 py-3.5 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
      <div>
        <h1 class="text-sm sm:text-lg font-bold tracking-tight leading-tight">
          AOSB HİDRANT KONTROL TAKİP EKRANI-MURAT ORTAÇ
        </h1>
        <p id="statusLine" class="text-xs text-sky-100 mt-0.5 font-medium">
          Yerel / Demo Mod • 0 kayıt
        </p>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <button
          type="button"
          onclick="syncFromSheet()"
          class="px-3.5 py-2 text-xs sm:text-sm font-semibold rounded-xl bg-emerald-500 hover:bg-emerald-600 text-white shadow-sm cursor-pointer"
        >
          Sheet Yenile
        </button>
        <button
          type="button"
          onclick="openSetupModal()"
          class="px-3.5 py-2 text-xs sm:text-sm font-semibold rounded-xl bg-white/15 hover:bg-white/25 text-white border border-white/25 cursor-pointer"
        >
          Apps Script Kodu &amp; Kurulum
        </button>
      </div>
    </div>
  </header>

  <!-- TOAST MESSAGE -->
  <div id="toastBox" class="hidden fixed bottom-4 right-4 z-50 max-w-sm px-4 py-3 rounded-xl bg-slate-900 text-white text-xs sm:text-sm font-medium shadow-lg border border-slate-700"></div>

  <!-- MAIN CONTENT -->
  <main class="flex-1 max-w-6xl w-full mx-auto px-4 py-5 space-y-5">

    <!-- 1. KAYIT / DÜZENLEME FORMU -->
    <section id="formCard" class="bg-white rounded-2xl border border-blue-200/80 shadow-sm p-4 sm:p-5 space-y-4">
      <div class="flex items-center justify-between gap-2 border-b border-blue-100 pb-3">
        <div class="flex items-center gap-2">
          <span class="w-2.5 h-6 rounded-full bg-blue-600 inline-block"></span>
          <h2 id="formHeading" class="text-base font-bold text-slate-900">Yeni Kontrol Kaydı</h2>
        </div>
        <button
          id="cancelEditBtn"
          type="button"
          onclick="cancelEdit()"
          class="hidden px-3 py-1.5 text-xs font-semibold rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 cursor-pointer"
        >
          İptal
        </button>
      </div>

      <form id="recordForm" onsubmit="saveRecord(event)" class="space-y-4">
        <input type="hidden" id="editId" value="" />

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3">
          <!-- BÖLGE -->
          <div>
            <label for="bolgeSelect" class="block text-xs font-semibold text-blue-950 mb-1">BÖLGE *</label>
            <select id="bolgeSelect" required onchange="onBolgeChange()" class="w-full px-3 py-2.5 text-sm rounded-xl border border-slate-300 bg-sky-50/50 focus:bg-white focus:border-blue-600 focus:outline-none">
              <option value="">Seçiniz</option>
              <option value="1.BÖLGE">1.BÖLGE</option>
              <option value="2.BÖLGE">2.BÖLGE</option>
              <option value="3.BÖLGE">3.BÖLGE</option>
              <option value="4.BÖLGE">4.BÖLGE</option>
              <option value="5.BÖLGE">5.BÖLGE</option>
            </select>
          </div>

          <!-- SIRA NO (OTOMATİK) -->
          <div>
            <label for="siraNoInput" class="block text-xs font-semibold text-blue-950 mb-1">SIRA NO (Otomatik)</label>
            <input id="siraNoInput" type="text" readonly placeholder="Örn: 1H1, 2H1..." class="w-full px-3 py-2.5 text-sm font-bold rounded-xl border border-indigo-200 bg-indigo-50 text-indigo-900" />
          </div>

          <!-- TÜR -->
          <div>
            <label for="turSelect" class="block text-xs font-semibold text-blue-950 mb-1">TÜR *</label>
            <select id="turSelect" required class="w-full px-3 py-2.5 text-sm rounded-xl border border-slate-300 bg-sky-50/50 focus:bg-white focus:border-blue-600 focus:outline-none">
              <option value="">Seçiniz</option>
              <option value="Hidrant">Hidrant</option>
              <option value="Acil Dolum İtasyonu">Acil Dolum İtasyonu</option>
            </select>
          </div>

          <!-- DURUM -->
          <div>
            <label for="durumSelect" class="block text-xs font-semibold text-blue-950 mb-1">DURUM *</label>
            <select id="durumSelect" required class="w-full px-3 py-2.5 text-sm rounded-xl border border-slate-300 bg-sky-50/50 focus:bg-white focus:border-blue-600 focus:outline-none">
              <option value="">Seçiniz</option>
              <option value="Faal">Faal</option>
              <option value="Gayrifaal">Gayrifaal</option>
              <option value="Peyzaj">Peyzaj</option>
              <option value="Bakım gerekli">Bakım gerekli</option>
            </select>
          </div>

          <!-- BASINC -->
          <div>
            <label for="basincSelect" class="block text-xs font-semibold text-blue-950 mb-1">BASINC *</label>
            <select id="basincSelect" required class="w-full px-3 py-2.5 text-sm rounded-xl border border-slate-300 bg-sky-50/50 focus:bg-white focus:border-blue-600 focus:outline-none">
              <option value="">Seçiniz</option>
              <option value="7 bar">7 bar</option>
              <option value="6 bar">6 bar</option>
              <option value="5 bar">5 bar</option>
              <option value="4 bar">4 bar</option>
            </select>
          </div>

          <!-- MARKA -->
          <div>
            <label for="markaSelect" class="block text-xs font-semibold text-blue-950 mb-1">MARKA *</label>
            <select id="markaSelect" required class="w-full px-3 py-2.5 text-sm rounded-xl border border-slate-300 bg-sky-50/50 focus:bg-white focus:border-blue-600 focus:outline-none">
              <option value="">Seçiniz</option>
              <option value="ULAŞ">ULAŞ</option>
              <option value="EPAŞ">EPAŞ</option>
            </select>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <!-- KONUM -->
          <div>
            <div class="flex items-center justify-between mb-1">
              <label for="konumInput" class="text-xs font-semibold text-blue-950">KONUM (Koordinat / Yer) *</label>
              <button
                type="button"
                onclick="findMyLocationForForm()"
                class="text-xs font-semibold text-blue-700 hover:text-blue-900 underline cursor-pointer"
              >
                Mevcut Konumumu Bul
              </button>
            </div>
            <input id="konumInput" type="text" required placeholder="Örn: 37.018500, 35.475000" class="w-full px-3 py-2.5 text-sm rounded-xl border border-slate-300 bg-white focus:border-blue-600 focus:outline-none" />
          </div>

          <!-- ADRES -->
          <div>
            <label for="adresInput" class="block text-xs font-semibold text-blue-950 mb-1">ADRES *</label>
            <input id="adresInput" type="text" required placeholder="Cadde / Sokak / Firma adı" class="w-full px-3 py-2.5 text-sm rounded-xl border border-slate-300 bg-white focus:border-blue-600 focus:outline-none" />
          </div>
        </div>

        <!-- PERSONEL ÇOKLU SEÇİM -->
        <div>
          <span class="block text-xs font-semibold text-blue-950 mb-1.5">PERSONEL (Birden fazla seçilebilir) *</span>
          <div id="personelChecklist" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2 p-3 rounded-xl border border-indigo-100 bg-indigo-50/60">
            <!-- JS ile doldurulur -->
          </div>
        </div>

        <!-- AÇIKLAMA -->
        <div>
          <label for="aciklamaInput" class="block text-xs font-semibold text-blue-950 mb-1">AÇIKLAMA</label>
          <input id="aciklamaInput" type="text" placeholder="Kontrol notu veya açıklama" class="w-full px-3 py-2.5 text-sm rounded-xl border border-slate-300 bg-white focus:border-blue-600 focus:outline-none" />
        </div>

        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 pt-1">
          <span class="text-xs text-slate-500">SAAT/TARİH kaydettiğiniz an otomatik eklenir (11.12.2026 - 13:50). Yeni kayıtta şifre gerekmez.</span>
          <button
            id="saveBtn"
            type="submit"
            class="w-full sm:w-auto px-6 py-3 rounded-xl bg-gradient-to-r from-blue-600 to-indigo-600 hover:from-blue-700 hover:to-indigo-700 text-white text-sm font-bold shadow-sm cursor-pointer"
          >
            Kaydet
          </button>
        </div>
      </form>
    </section>

    <!-- 2. HARİTA VE 3 KM YAKIN KAYITLAR -->
    <section class="bg-white rounded-2xl border border-teal-200/80 shadow-sm p-4 sm:p-5 space-y-4">
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
        <div class="flex items-start gap-2">
          <span class="w-2.5 h-6 rounded-full bg-teal-600 inline-block mt-0.5"></span>
          <div>
            <h2 class="text-base font-bold text-slate-900">Harita ve 3 KM Yakın Kayıtlar</h2>
            <p id="mapInfoText" class="text-xs text-slate-500 mt-0.5">Mevcut konumunuzu çekip 3 km çapındaki en yakın hidrant ve acil dolum istasyonlarına rota oluşturun.</p>
          </div>
        </div>
        <div class="flex flex-wrap gap-2">
          <button
            type="button"
            onclick="locateUserOnMap()"
            class="px-4 py-2.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs sm:text-sm font-semibold shadow-sm cursor-pointer"
          >
            Mevcut Konumumu Bul
          </button>
          <button
            type="button"
            onclick="clearRoute()"
            class="px-3 py-2.5 rounded-xl border border-slate-300 bg-white hover:bg-slate-100 text-slate-700 text-xs sm:text-sm font-medium cursor-pointer"
          >
            Rotayı Temizle
          </button>
        </div>
      </div>

      <div id="routeSummary" class="hidden p-3 rounded-xl bg-teal-50 border border-teal-200 text-xs sm:text-sm text-teal-950 flex flex-wrap items-center justify-between gap-2">
        <span id="routeSummaryText" class="font-semibold"></span>
        <a id="externalMapLink" href="#" target="_blank" rel="noopener noreferrer" class="underline font-bold text-teal-800">Haritalar'da Aç</a>
      </div>

      <div id="map" class="border border-teal-200"></div>

      <div id="nearbyList" class="space-y-2">
        <!-- JS ile doldurulur -->
      </div>
    </section>

    <!-- 3. FİLTRELER, ARAMA, ÇIKTI VE KAYIT TABLOSU -->
    <section class="bg-white rounded-2xl border border-indigo-200/80 shadow-sm p-4 sm:p-5 space-y-4">
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 border-b border-indigo-100 pb-3">
        <div class="flex items-start gap-2">
          <span class="w-2.5 h-6 rounded-full bg-indigo-600 inline-block mt-0.5"></span>
          <div>
            <h2 class="text-base font-bold text-slate-900">Kayıtlı Hidrant ve Dolum İstasyonları</h2>
            <p id="tableSummaryText" class="text-xs text-slate-500 mt-0.5">0 kayıt gösteriliyor</p>
          </div>
        </div>

        <div class="flex flex-wrap gap-2">
          <button
            type="button"
            onclick="requestExport('excel')"
            class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-semibold shadow-sm cursor-pointer"
          >
            Excel Çıktı
          </button>
          <button
            type="button"
            onclick="requestExport('pdf')"
            class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs sm:text-sm font-semibold shadow-sm cursor-pointer"
          >
            PDF Çıktı
          </button>
        </div>
      </div>

      <!-- ARAMA & FİLTRELER -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-7 gap-2.5">
        <input
          id="searchBox"
          type="text"
          oninput="renderRecords()"
          placeholder="Ara (Sıra, Adres, Not...)"
          class="lg:col-span-2 px-3 py-2 text-xs sm:text-sm rounded-xl border border-slate-300 bg-sky-50/40 focus:bg-white focus:border-indigo-600 focus:outline-none"
        />

        <select id="filterBolge" onchange="renderRecords()" class="px-3 py-2 text-xs sm:text-sm rounded-xl border border-slate-300 bg-white">
          <option value="">Tüm Bölgeler</option>
          <option value="1.BÖLGE">1.BÖLGE</option>
          <option value="2.BÖLGE">2.BÖLGE</option>
          <option value="3.BÖLGE">3.BÖLGE</option>
          <option value="4.BÖLGE">4.BÖLGE</option>
          <option value="5.BÖLGE">5.BÖLGE</option>
        </select>

        <select id="filterTur" onchange="renderRecords()" class="px-3 py-2 text-xs sm:text-sm rounded-xl border border-slate-300 bg-white">
          <option value="">Tüm Türler</option>
          <option value="Hidrant">Hidrant</option>
          <option value="Acil Dolum İtasyonu">Acil Dolum İtasyonu</option>
        </select>

        <select id="filterDurum" onchange="renderRecords()" class="px-3 py-2 text-xs sm:text-sm rounded-xl border border-slate-300 bg-white">
          <option value="">Tüm Durumlar</option>
          <option value="Faal">Faal</option>
          <option value="Gayrifaal">Gayrifaal</option>
          <option value="Peyzaj">Peyzaj</option>
          <option value="Bakım gerekli">Bakım gerekli</option>
        </select>

        <select id="filterMarka" onchange="renderRecords()" class="px-3 py-2 text-xs sm:text-sm rounded-xl border border-slate-300 bg-white">
          <option value="">Tüm Markalar</option>
          <option value="ULAŞ">ULAŞ</option>
          <option value="EPAŞ">EPAŞ</option>
        </select>

        <select id="filterPersonel" onchange="renderRecords()" class="px-3 py-2 text-xs sm:text-sm rounded-xl border border-slate-300 bg-white">
          <option value="">Tüm Personeller</option>
        </select>
      </div>

      <!-- TABLO -->
      <div class="overflow-x-auto border border-indigo-100 rounded-xl">
        <table class="min-w-full text-left border-collapse text-xs sm:text-sm">
          <thead>
            <tr class="bg-gradient-to-r from-indigo-50 to-sky-50 text-indigo-950 border-b border-indigo-100">
              <th class="py-2.5 px-3 font-semibold whitespace-nowrap">SIRA NO</th>
              <th class="py-2.5 px-3 font-semibold whitespace-nowrap">KONUM</th>
              <th class="py-2.5 px-3 font-semibold whitespace-nowrap">ADRES</th>
              <th class="py-2.5 px-3 font-semibold whitespace-nowrap">BÖLGE</th>
              <th class="py-2.5 px-3 font-semibold whitespace-nowrap">TÜR</th>
              <th class="py-2.5 px-3 font-semibold whitespace-nowrap">DURUM</th>
              <th class="py-2.5 px-3 font-semibold whitespace-nowrap">BASINC</th>
              <th class="py-2.5 px-3 font-semibold whitespace-nowrap">PERSONEL</th>
              <th class="py-2.5 px-3 font-semibold whitespace-nowrap">AÇIKLAMA</th>
              <th class="py-2.5 px-3 font-semibold whitespace-nowrap">MARKA</th>
              <th class="py-2.5 px-3 font-semibold whitespace-nowrap">SAAT/TARİH</th>
              <th class="py-2.5 px-3 font-semibold whitespace-nowrap text-center">İŞLEM</th>
            </tr>
          </thead>
          <tbody id="recordsBody" class="divide-y divide-slate-200 bg-white">
            <!-- JS ile doldurulur -->
          </tbody>
        </table>
      </div>
    </section>

  </main>

  <footer class="border-t border-indigo-100 bg-white py-3 px-4 text-center text-xs font-medium text-indigo-900">
    AOSB HİDRANT KONTROL TAKİP EKRANI-MURAT ORTAÇ
  </footer>

  <!-- ŞİFRE MODALI (SADECE DÜZENLE KAYDET, SİL, EXCEL VE PDF İŞLEMLERİNDE AÇILIR) -->
  <div id="pinModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl border border-indigo-200 max-w-sm w-full p-5 space-y-4 shadow-xl">
      <div class="flex items-center justify-between border-b border-slate-100 pb-2.5">
        <h3 id="pinModalTitle" class="text-base font-bold text-indigo-950">Şifre Gerekli</h3>
        <button type="button" onclick="closePinModal()" class="text-slate-400 hover:text-slate-800 text-xl font-bold px-2 cursor-pointer">&times;</button>
      </div>
      <p id="pinModalDesc" class="text-xs sm:text-sm text-slate-600">
        İşleme devam etmek için şifreyi girin.
      </p>
      <form onsubmit="submitPinModal(event)" class="space-y-3">
        <input
          id="modalPinInput"
          type="password"
          inputmode="numeric"
          required
          placeholder="Şifre"
          class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-300 focus:border-indigo-600 focus:outline-none"
        />
        <div class="flex justify-end gap-2 pt-1">
          <button
            type="button"
            onclick="closePinModal()"
            class="px-4 py-2 rounded-xl border border-slate-300 bg-white hover:bg-slate-100 text-slate-700 text-xs sm:text-sm font-semibold cursor-pointer"
          >
            Vazgeç
          </button>
          <button
            type="submit"
            class="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs sm:text-sm font-semibold cursor-pointer"
          >
            Onayla
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- APPS SCRIPT KURULUM MODALI -->
  <div id="setupModal" class="hidden fixed inset-0 z-50 bg-slate-900/50 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl border border-slate-200 max-w-2xl w-full max-h-[90vh] overflow-y-auto p-5 space-y-4 shadow-xl">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <h3 class="text-base font-bold text-slate-900">Apps Script Kodu &amp; Kurulum</h3>
        <button type="button" onclick="closeSetupModal()" class="text-slate-500 hover:text-slate-900 text-xl font-bold px-2 cursor-pointer">&times;</button>
      </div>

      <div class="space-y-2 text-xs sm:text-sm text-slate-700">
        <p><strong>1. Adım:</strong> Google E-Tablonuzda <strong>Uzantılar &gt; Apps Script</strong> menüsünü açın ve aşağıdaki kodu <code>Code.gs</code> içine yapıştırın.</p>
        <p><strong>2. Adım:</strong> <strong>Dağıt &gt; Yeni dağıtım &gt; Web uygulaması</strong> seçin; çalıştıran: <strong>Ben</strong>, erişim: <strong>Herkes</strong> olarak yayınlayın.</p>
        <p><strong>3. Adım:</strong> Aldığınız Web App URL'sini aşağıya yapıştırıp <strong>Bağlantıyı Kaydet</strong> butonuna basın.</p>
      </div>

      <div>
        <label for="webAppUrlInput" class="block text-xs font-semibold text-slate-700 mb-1">Google Apps Script Web App URL</label>
        <div class="flex flex-col sm:flex-row gap-2">
          <input id="webAppUrlInput" type="url" placeholder="https://script.google.com/macros/s/.../exec" class="flex-1 px-3 py-2 text-xs sm:text-sm rounded-xl border border-slate-300" />
          <button type="button" onclick="saveWebAppUrl()" class="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs sm:text-sm font-semibold cursor-pointer">
            Bağlantıyı Kaydet
          </button>
        </div>
      </div>

      <div>
        <div class="flex items-center justify-between mb-1">
          <span class="text-xs font-semibold text-slate-700">Code.gs</span>
          <button type="button" onclick="copyCodeGs()" class="px-3 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-xs font-semibold text-slate-800 cursor-pointer">
            Kodu Kopyala
          </button>
        </div>
        <textarea id="codeGsBox" readonly rows="12" class="w-full p-3 rounded-xl bg-slate-900 text-slate-100 font-mono text-xs"></textarea>
      </div>
    </div>
  </div>

  <script>
    const PIN_CODE = '394393';
    const DEFAULT_WEB_APP_URL = 'https://script.google.com/macros/s/AKfycbyP57e1kAth1VPFdai2MBne-cZufIPtnCEFskUe0p1e_di8GZlcHTWwEPY-Gl6O48dY5Q/exec';
    const STORAGE_URL_KEY = 'aosb_web_app_url';
    const STORAGE_DATA_KEY = 'aosb_records_cache';
    const THREE_KM_METERS = 3000;

    const PERSONEL_LIST = [
      'Murat ORTAÇ',
      'Oğuzhan KARAPINAR',
      'Mehmet AŞICI',
      'Muhammet GÜL',
      'Can BUZDAĞ',
      'Veysi GÜLSÜN',
      'Berkay KESKİN',
      'Ferhat DOĞAN',
      'Ramazan BAYTEKİN'
    ];

    const DEMO_RECORDS = [
      {
        id: 'demo-1',
        siraNo: '1H1',
        konum: '37.019000, 35.469000',
        adres: '1. Cadde No: 12 AOSB',
        bolge: '1.BÖLGE',
        tur: 'Hidrant',
        durum: 'Faal',
        basinc: '7 bar',
        personel: ['Murat ORTAÇ', 'Oğuzhan KARAPINAR'],
        aciklama: 'Basınç ve vana kontrolü tamam.',
        marka: 'ULAŞ',
        saatTarih: '11.12.2026 - 10:15'
      },
      {
        id: 'demo-2',
        siraNo: '2H1',
        konum: '37.024000, 35.480000',
        adres: '4. Cadde No: 28 AOSB',
        bolge: '2.BÖLGE',
        tur: 'Acil Dolum İtasyonu',
        durum: 'Faal',
        basinc: '6 bar',
        personel: ['Mehmet AŞICI'],
        aciklama: 'Dolum hattı hazır.',
        marka: 'EPAŞ',
        saatTarih: '11.12.2026 - 11:30'
      },
      {
        id: 'demo-3',
        siraNo: '3H1',
        konum: '37.013000, 35.487000',
        adres: '7. Cadde No: 9 AOSB',
        bolge: '3.BÖLGE',
        tur: 'Hidrant',
        durum: 'Bakım gerekli',
        basinc: '5 bar',
        personel: ['Can BUZDAĞ', 'Veysi GÜLSÜN'],
        aciklama: 'Reakor contası yenilenecek.',
        marka: 'ULAŞ',
        saatTarih: '11.12.2026 - 12:40'
      }
    ];

    const CODE_GS_CONTENT = `const SHEET_NAME = "Sayfa1";
const ADMIN_PIN = "394393";
const HEADERS = [
  "SIRA NO", "KONUM", "ADRES", "BÖLGE", "TÜR", "DURUM",
  "BASINC", "PERSONEL", "AÇIKLAMA", "MARKA", "SAAT/TARİH"
];

function getTargetSheet_() {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  let sheet = ss.getSheetByName(SHEET_NAME);
  if (!sheet) sheet = ss.insertSheet(SHEET_NAME);
  if (sheet.getLastRow() === 0) sheet.appendRow(HEADERS);
  return sheet;
}

function doGet(e) {
  try {
    const sheet = getTargetSheet_();
    const lastRow = sheet.getLastRow();
    if (lastRow < 2) return jsonOut_({ ok: true, records: [] });
    const rows = sheet.getRange(2, 1, lastRow - 1, 11).getValues();
    const records = rows.map((r, i) => ({
      id: "row_" + (i + 2),
      rowIndex: i + 2,
      siraNo: String(r[0] || ""),
      konum: String(r[1] || ""),
      adres: String(r[2] || ""),
      bolge: String(r[3] || ""),
      tur: String(r[4] || ""),
      durum: String(r[5] || ""),
      basinc: String(r[6] || ""),
      personel: String(r[7] || "").split(",").map(x => x.trim()).filter(Boolean),
      aciklama: String(r[8] || ""),
      marka: String(r[9] || ""),
      saatTarih: String(r[10] || "")
    }));
    return jsonOut_({ ok: true, records: records });
  } catch (err) {
    return jsonOut_({ ok: false, error: err.message });
  }
}

function doPost(e) {
  try {
    const payload = JSON.parse(e.postData.contents);
    const action = payload.action;
    const sheet = getTargetSheet_();

    if (action === "create") {
      const d = payload.record || {};
      const pStr = Array.isArray(d.personel) ? d.personel.join(", ") : String(d.personel || "");
      sheet.appendRow([
        d.siraNo || "", d.konum || "", d.adres || "", d.bolge || "",
        d.tur || "", d.durum || "", d.basinc || "", pStr,
        d.aciklama || "", d.marka || "", d.saatTarih || ""
      ]);
      return jsonOut_({ ok: true });
    }

    if (action === "update") {
      if (String(payload.pin || "") !== ADMIN_PIN) {
        return jsonOut_({ ok: false, error: "Şifre hatalı" });
      }
      const d = payload.record || {};
      const rowIdx = resolveRow_(sheet, d);
      if (!rowIdx) return jsonOut_({ ok: false, error: "Satır bulunamadı" });
      const pStr = Array.isArray(d.personel) ? d.personel.join(", ") : String(d.personel || "");
      sheet.getRange(rowIdx, 1, 1, 11).setValues([[
        d.siraNo || "", d.konum || "", d.adres || "", d.bolge || "",
        d.tur || "", d.durum || "", d.basinc || "", pStr,
        d.aciklama || "", d.marka || "", d.saatTarih || ""
      ]]);
      return jsonOut_({ ok: true });
    }

    if (action === "delete") {
      if (String(payload.pin || "") !== ADMIN_PIN) {
        return jsonOut_({ ok: false, error: "Şifre hatalı" });
      }
      const d = payload.record || {};
      const rowIdx = resolveRow_(sheet, d);
      if (!rowIdx) return jsonOut_({ ok: false, error: "Satır bulunamadı" });
      sheet.deleteRow(rowIdx);
      return jsonOut_({ ok: true });
    }

    return jsonOut_({ ok: false, error: "Geçersiz işlem" });
  } catch (err) {
    return jsonOut_({ ok: false, error: err.message });
  }
}

function resolveRow_(sheet, rec) {
  if (rec.rowIndex && Number(rec.rowIndex) >= 2 && Number(rec.rowIndex) <= sheet.getLastRow()) {
    return Number(rec.rowIndex);
  }
  const lastRow = sheet.getLastRow();
  if (lastRow < 2) return null;
  const values = sheet.getRange(2, 1, lastRow - 1, 11).getValues();
  for (let i = 0; i < values.length; i++) {
    if (String(values[i][0]) === String(rec.siraNo) && String(values[i][10]) === String(rec.saatTarih)) {
      return i + 2;
    }
  }
  return null;
}

function jsonOut_(obj) {
  return ContentService
    .createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}`;

    let records = [];
    let pendingPinAction = null;
    let map = null;
    let markersLayer = null;
    let routeLayer = null;
    let userPos = null;
    let userPin = null;
    let circle3km = null;

    document.addEventListener('DOMContentLoaded', () => {
      document.getElementById('codeGsBox').value = CODE_GS_CONTENT;
      buildPersonelInputs();
      initMap();
      loadInitialRecords();
    });

    function showMsg(text) {
      const box = document.getElementById('toastBox');
      box.textContent = text;
      box.classList.remove('hidden');
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 3000);
    }

    function getWebAppUrl() {
      const saved = localStorage.getItem(STORAGE_URL_KEY);
      if (saved !== null) {
        return saved.trim();
      }
      return DEFAULT_WEB_APP_URL;
    }

    // ŞİFRE MODALI (394393) - DÜZENLE KAYDET, SİL, EXCEL VE PDF İÇİN
    function openPinModal(title, desc, actionFn) {
      pendingPinAction = actionFn;
      document.getElementById('pinModalTitle').textContent = title;
      document.getElementById('pinModalDesc').textContent = desc;
      const inp = document.getElementById('modalPinInput');
      inp.value = '';
      document.getElementById('pinModal').classList.remove('hidden');
      setTimeout(() => inp.focus(), 50);
    }

    function closePinModal() {
      pendingPinAction = null;
      document.getElementById('modalPinInput').value = '';
      document.getElementById('pinModal').classList.add('hidden');
    }

    function submitPinModal(e) {
      e.preventDefault();
      const val = document.getElementById('modalPinInput').value.trim();
      if (val !== PIN_CODE) {
        showMsg('Şifre hatalı.');
        return;
      }
      const fn = pendingPinAction;
      closePinModal();
      if (typeof fn === 'function') {
        fn();
      }
    }

    // PERSONEL ÇOKLU SEÇİM ALANI
    function buildPersonelInputs() {
      const wrap = document.getElementById('personelChecklist');
      const filterSel = document.getElementById('filterPersonel');
      wrap.innerHTML = '';

      PERSONEL_LIST.forEach((name) => {
        const id = 'p_' + name.replace(/\s+/g, '_');
        const lbl = document.createElement('label');
        lbl.htmlFor = id;
        lbl.className = 'flex items-center gap-2 text-xs sm:text-sm text-slate-800 py-1 px-1.5 rounded-lg hover:bg-white cursor-pointer select-none';

        const cb = document.createElement('input');
        cb.type = 'checkbox';
        cb.id = id;
        cb.value = name;
        cb.className = 'personel-cb w-4 h-4 accent-indigo-600 cursor-pointer';

        lbl.appendChild(cb);
        lbl.appendChild(document.createTextNode(name));
        wrap.appendChild(lbl);

        const opt = document.createElement('option');
        opt.value = name;
        opt.textContent = name;
        filterSel.appendChild(opt);
      });
    }

    function getCheckedPersonel() {
      return Array.from(document.querySelectorAll('.personel-cb:checked')).map((el) => el.value);
    }

    function setCheckedPersonel(list) {
      const set = new Set(Array.isArray(list) ? list : []);
      document.querySelectorAll('.personel-cb').forEach((el) => {
        el.checked = set.has(el.value);
      });
    }

    // OTOMATİK SIRA NO: 1.BÖLGE -> 1H1, 1H2...; 2.BÖLGE -> 2H1, 2H2...
    function onBolgeChange() {
      const bolge = document.getElementById('bolgeSelect').value;
      const editId = document.getElementById('editId').value;
      const siraInput = document.getElementById('siraNoInput');

      if (!bolge) {
        siraInput.value = '';
        return;
      }

      if (editId) {
        const current = records.find((r) => r.id === editId);
        if (current && current.bolge === bolge && current.siraNo) {
          siraInput.value = current.siraNo;
          return;
        }
      }

      siraInput.value = computeNextSiraNo(bolge, editId);
    }

    function computeNextSiraNo(bolge, excludeId = '') {
      const m = String(bolge || '').match(/^(\d+)\.\s*BÖLGE/i);
      if (!m) return '';
      const prefix = `${m[1]}H`;
      let maxN = 0;
      const re = new RegExp(`^${prefix}(\\d+)$`, 'i');

      records.forEach((r) => {
        if (excludeId && r.id === excludeId) return;
        if (r.bolge === bolge) {
          const match = String(r.siraNo || '').trim().match(re);
          if (match) {
            const n = parseInt(match[1], 10);
            if (n > maxN) maxN = n;
          }
        }
      });

      return `${prefix}${maxN + 1}`;
    }

    // OTOMATİK SAAT/TARİH: 11.12.2026 - 13:50
    function nowFormatted() {
      const d = new Date();
      const dd = String(d.getDate()).padStart(2, '0');
      const mm = String(d.getMonth() + 1).padStart(2, '0');
      const yyyy = d.getFullYear();
      const hh = String(d.getHours()).padStart(2, '0');
      const min = String(d.getMinutes()).padStart(2, '0');
      return `${dd}.${mm}.${yyyy} - ${hh}:${min}`;
    }

    // GOOGLE SHEET YÜKLEME VE SENKRONİZASYON
    async function syncFromSheet() {
      const url = getWebAppUrl();
      if (!url) {
        showMsg('Önce Apps Script Web App URL ekleyin.');
        return;
      }
      await loadInitialRecords(true);
    }

    async function loadInitialRecords(notifyUser = false) {
      const url = getWebAppUrl();
      if (url) {
        try {
          const res = await fetch(`${url}?t=${Date.now()}`);
          const data = await res.json();
          if (data && data.ok && Array.isArray(data.records)) {
            records = data.records;
            localStorage.setItem(STORAGE_DATA_KEY, JSON.stringify(records));
            updateStatusText('Google Sheet Senkronize');
            renderRecords();
            renderMapPoints();
            if (notifyUser) showMsg('Google Sheet güncellendi.');
            return;
          }
        } catch (err) {
          console.warn('Sheet fetch error:', err);
        }
      }

      const cached = localStorage.getItem(STORAGE_DATA_KEY);
      if (cached) {
        try {
          records = JSON.parse(cached);
        } catch (e) {
          records = [...DEMO_RECORDS];
        }
      } else {
        records = [...DEMO_RECORDS];
        localStorage.setItem(STORAGE_DATA_KEY, JSON.stringify(records));
      }

      updateStatusText(url ? 'Yerel Önbellek' : 'Yerel / Demo Mod');
      renderRecords();
      renderMapPoints();
      if (notifyUser) showMsg('Yerel veriler yüklendi.');
    }

    function updateStatusText(modeLabel) {
      document.getElementById('statusLine').textContent = `${modeLabel} • ${records.length} kayıt`;
    }

    async function postToSheet(bodyObj) {
      const url = getWebAppUrl();
      if (!url) return false;
      try {
        await fetch(url, {
          method: 'POST',
          mode: 'no-cors',
          headers: { 'Content-Type': 'text/plain;charset=utf-8' },
          body: JSON.stringify(bodyObj)
        });
        return true;
      } catch (err) {
        console.error('Sheet POST error:', err);
        return false;
      }
    }

    // KAYIT EKLEME VE DÜZENLEME KAYDETME
    async function saveRecord(e) {
      e.preventDefault();

      const editId = document.getElementById('editId').value.trim();
      const bolge = document.getElementById('bolgeSelect').value;
      const siraNo = document.getElementById('siraNoInput').value.trim() || computeNextSiraNo(bolge, editId);
      const tur = document.getElementById('turSelect').value;
      const durum = document.getElementById('durumSelect').value;
      const basinc = document.getElementById('basincSelect').value;
      const marka = document.getElementById('markaSelect').value;
      const konum = document.getElementById('konumInput').value.trim();
      const adres = document.getElementById('adresInput').value.trim();
      const aciklama = document.getElementById('aciklamaInput').value.trim();
      const personel = getCheckedPersonel();

      if (personel.length === 0) {
        showMsg('En az bir personel seçiniz.');
        return;
      }

      const saatTarih = nowFormatted();

      if (editId) {
        const idx = records.findIndex((r) => r.id === editId);
        if (idx === -1) return;

        const updated = {
          ...records[idx],
          siraNo,
          konum,
          adres,
          bolge,
          tur,
          durum,
          basinc,
          personel,
          aciklama,
          marka,
          saatTarih
        };

        openPinModal(
          'Düzenlemeyi Kaydet',
          `${siraNo} kaydındaki değişiklikleri Google Sheet'e kaydetmek için şifreyi girin.`,
          async () => {
            records[idx] = updated;
            localStorage.setItem(STORAGE_DATA_KEY, JSON.stringify(records));
            await postToSheet({ action: 'update', pin: PIN_CODE, record: updated });
            cancelEdit();
            updateStatusText(getWebAppUrl() ? 'Google Sheet Senkronize' : 'Yerel / Demo Mod');
            renderRecords();
            renderMapPoints();
            showMsg(`${siraNo} güncellendi.`);
          }
        );
        return;
      }

      const created = {
        id: 'rec_' + Date.now(),
        siraNo,
        konum,
        adres,
        bolge,
        tur,
        durum,
        basinc,
        personel,
        aciklama,
        marka,
        saatTarih
      };

      records.unshift(created);
      localStorage.setItem(STORAGE_DATA_KEY, JSON.stringify(records));
      await postToSheet({ action: 'create', record: created });
      resetForm();
      updateStatusText(getWebAppUrl() ? 'Google Sheet Senkronize' : 'Yerel / Demo Mod');
      renderRecords();
      renderMapPoints();
      showMsg(`${siraNo} kaydedildi.`);
    }

    function startEdit(id) {
      const rec = records.find((r) => r.id === id);
      if (!rec) return;

      document.getElementById('editId').value = rec.id;
      document.getElementById('bolgeSelect').value = rec.bolge;
      document.getElementById('siraNoInput').value = rec.siraNo;
      document.getElementById('turSelect').value = rec.tur;
      document.getElementById('durumSelect').value = rec.durum;
      document.getElementById('basincSelect').value = rec.basinc;
      document.getElementById('markaSelect').value = rec.marka;
      document.getElementById('konumInput').value = rec.konum;
      document.getElementById('adresInput').value = rec.adres;
      document.getElementById('aciklamaInput').value = rec.aciklama || '';
      setCheckedPersonel(rec.personel);

      document.getElementById('formHeading').textContent = `Kaydı Düzenle (${rec.siraNo})`;
      document.getElementById('saveBtn').textContent = 'Düzenlemeyi Kaydet';
      document.getElementById('cancelEditBtn').classList.remove('hidden');
      document.getElementById('formCard').scrollIntoView({ behavior: 'smooth' });
    }

    function cancelEdit() {
      document.getElementById('editId').value = '';
      document.getElementById('formHeading').textContent = 'Yeni Kontrol Kaydı';
      document.getElementById('saveBtn').textContent = 'Kaydet';
      document.getElementById('cancelEditBtn').classList.add('hidden');
      resetForm();
    }

    function resetForm() {
      document.getElementById('recordForm').reset();
      document.getElementById('siraNoInput').value = '';
      setCheckedPersonel([]);
    }

    function removeRecord(id) {
      const rec = records.find((r) => r.id === id);
      if (!rec) return;

      openPinModal(
        'Kaydı Sil',
        `${rec.siraNo} kaydını silmek için şifreyi girin.`,
        async () => {
          records = records.filter((r) => r.id !== id);
          localStorage.setItem(STORAGE_DATA_KEY, JSON.stringify(records));
          await postToSheet({ action: 'delete', pin: PIN_CODE, record: rec });
          updateStatusText(getWebAppUrl() ? 'Google Sheet Senkronize' : 'Yerel / Demo Mod');
          renderRecords();
          renderMapPoints();
          showMsg(`${rec.siraNo} silindi.`);
        }
      );
    }

    // FİLTRELEME VE TABLO ÇİZİMİ
    function getFiltered() {
      const q = document.getElementById('searchBox').value.trim().toLowerCase();
      const fBolge = document.getElementById('filterBolge').value;
      const fTur = document.getElementById('filterTur').value;
      const fDurum = document.getElementById('filterDurum').value;
      const fMarka = document.getElementById('filterMarka').value;
      const fPersonel = document.getElementById('filterPersonel').value;

      return records.filter((r) => {
        if (fBolge && r.bolge !== fBolge) return false;
        if (fTur && r.tur !== fTur) return false;
        if (fDurum && r.durum !== fDurum) return false;
        if (fMarka && r.marka !== fMarka) return false;

        const pArr = Array.isArray(r.personel) ? r.personel : [r.personel || ''];
        if (fPersonel && !pArr.includes(fPersonel)) return false;

        if (q) {
          const text = [
            r.siraNo, r.konum, r.adres, r.bolge, r.tur,
            r.durum, r.basinc, pArr.join(', '), r.aciklama, r.marka, r.saatTarih
          ].join(' ').toLowerCase();
          if (!text.includes(q)) return false;
        }
        return true;
      });
    }

    function renderRecords() {
      const list = getFiltered();
      const tbody = document.getElementById('recordsBody');
      document.getElementById('tableSummaryText').textContent = `${list.length} kayıt gösteriliyor`;

      if (list.length === 0) {
        tbody.innerHTML = `<tr><td colspan="12" class="py-6 px-4 text-center text-slate-500">Kayıt bulunamadı.</td></tr>`;
        return;
      }

      tbody.innerHTML = list.map((r) => {
        const pText = Array.isArray(r.personel) ? r.personel.join(', ') : (r.personel || '');
        return `
          <tr class="hover:bg-sky-50/40">
            <td class="py-2.5 px-3 font-bold text-indigo-950 whitespace-nowrap">${esc(r.siraNo)}</td>
            <td class="py-2.5 px-3 whitespace-nowrap">${esc(r.konum)}</td>
            <td class="py-2.5 px-3">${esc(r.adres)}</td>
            <td class="py-2.5 px-3 whitespace-nowrap">${esc(r.bolge)}</td>
            <td class="py-2.5 px-3 whitespace-nowrap">${esc(r.tur)}</td>
            <td class="py-2.5 px-3 whitespace-nowrap">${esc(r.durum)}</td>
            <td class="py-2.5 px-3 whitespace-nowrap">${esc(r.basinc)}</td>
            <td class="py-2.5 px-3">${esc(pText)}</td>
            <td class="py-2.5 px-3">${esc(r.aciklama || '')}</td>
            <td class="py-2.5 px-3 whitespace-nowrap">${esc(r.marka)}</td>
            <td class="py-2.5 px-3 whitespace-nowrap font-mono text-xs">${esc(r.saatTarih)}</td>
            <td class="py-2.5 px-3 whitespace-nowrap text-center">
              <button type="button" onclick="startEdit('${esc(r.id)}')" class="px-2.5 py-1 rounded-lg bg-amber-500 hover:bg-amber-600 text-white text-xs font-semibold mr-1 cursor-pointer">Düzenle</button>
              <button type="button" onclick="removeRecord('${esc(r.id)}')" class="px-2.5 py-1 rounded-lg bg-rose-600 hover:bg-rose-700 text-white text-xs font-semibold cursor-pointer">Sil</button>
            </td>
          </tr>
        `;
      }).join('');
    }

    function esc(v) {
      return String(v ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    // HARİTA, MEVCUT KONUM, 3 KM YAKINLIK VE EN KISA ROTA ("Git")
    function initMap() {
      map = L.map('map').setView([37.0185, 35.4750], 14);
      L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
        attribution: '&copy; OpenStreetMap'
      }).addTo(map);
      markersLayer = L.layerGroup().addTo(map);
      routeLayer = L.layerGroup().addTo(map);
    }

    function parseCoords(rec) {
      const m = String(rec.konum || '').match(/(-?\d+(?:\.\d+)?)\s*,\s*(-?\d+(?:\.\d+)?)/);
      if (m) {
        const lat = parseFloat(m[1]);
        const lng = parseFloat(m[2]);
        if (!isNaN(lat) && !isNaN(lng)) return { lat, lng };
      }
      const fallback = {
        '1.BÖLGE': { lat: 37.0190, lng: 35.4690 },
        '2.BÖLGE': { lat: 37.0240, lng: 35.4800 },
        '3.BÖLGE': { lat: 37.0130, lng: 35.4870 },
        '4.BÖLGE': { lat: 37.0080, lng: 35.4730 },
        '5.BÖLGE': { lat: 37.0290, lng: 35.4640 }
      };
      return fallback[rec.bolge] || { lat: 37.0185, lng: 35.4750 };
    }

    function distanceMeters(lat1, lng1, lat2, lng2) {
      const R = 6371000;
      const toRad = (x) => (x * Math.PI) / 180;
      const dLat = toRad(lat2 - lat1);
      const dLng = toRad(lng2 - lng1);
      const a =
        Math.sin(dLat / 2) ** 2 +
        Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(dLng / 2) ** 2;
      return 2 * R * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
    }

    function findMyLocationForForm() {
      if (!navigator.geolocation) {
        showMsg('Konum desteklenmiyor.');
        return;
      }
      navigator.geolocation.getCurrentPosition(
        (pos) => {
          const lat = pos.coords.latitude.toFixed(6);
          const lng = pos.coords.longitude.toFixed(6);
          document.getElementById('konumInput').value = `${lat}, ${lng}`;
          showMsg('Konum KONUM alanına eklendi.');
        },
        () => showMsg('Konum alınamadı.'),
        { enableHighAccuracy: true }
      );
    }

    function locateUserOnMap() {
      if (!navigator.geolocation) {
        showMsg('Konum desteklenmiyor.');
        return;
      }
      document.getElementById('mapInfoText').textContent = 'Mevcut konum bulunuyor...';
      navigator.geolocation.getCurrentPosition(
        (pos) => {
          userPos = { lat: pos.coords.latitude, lng: pos.coords.longitude };
          if (userPin) map.removeLayer(userPin);
          if (circle3km) map.removeLayer(circle3km);

          userPin = L.circleMarker([userPos.lat, userPos.lng], {
            radius: 8,
            color: '#1d4ed8',
            fillColor: '#2563eb',
            fillOpacity: 0.9
          }).addTo(map).bindPopup('Mevcut Konumunuz').openPopup();

          circle3km = L.circle([userPos.lat, userPos.lng], {
            radius: THREE_KM_METERS,
            color: '#0d9488',
            fillColor: '#14b8a6',
            fillOpacity: 0.08
          }).addTo(map);

          map.setView([userPos.lat, userPos.lng], 14);
          renderMapPoints();
        },
        () => {
          showMsg('Konum izni verilmedi veya alınamadı.');
          document.getElementById('mapInfoText').textContent = 'Konum alınamadı.';
        },
        { enableHighAccuracy: true }
      );
    }

    function renderMapPoints() {
      if (!markersLayer) return;
      markersLayer.clearLayers();

      const allowed = records.filter((r) => r.tur === 'Hidrant' || r.tur === 'Acil Dolum İtasyonu');
      const listEl = document.getElementById('nearbyList');

      if (!userPos) {
        allowed.forEach((r) => {
          const c = parseCoords(r);
          L.marker([c.lat, c.lng]).addTo(markersLayer).bindPopup(`<strong>${esc(r.siraNo)}</strong> - ${esc(r.tur)}<br/>${esc(r.adres)}`);
        });
        listEl.innerHTML = `<p class="text-xs text-slate-500">3 km çapındaki yakın kayıtları görmek için <strong>Mevcut Konumumu Bul</strong> butonuna basın.</p>`;
        return;
      }

      const nearby = allowed
        .map((r) => {
          const c = parseCoords(r);
          const dist = distanceMeters(userPos.lat, userPos.lng, c.lat, c.lng);
          return { ...r, lat: c.lat, lng: c.lng, dist };
        })
        .filter((item) => item.dist <= THREE_KM_METERS)
        .sort((a, b) => a.dist - b.dist);

      document.getElementById('mapInfoText').textContent =
        `3 km çapında ${nearby.length} kayıt bulundu.`;

      nearby.forEach((item) => {
        L.marker([item.lat, item.lng])
          .addTo(markersLayer)
          .bindPopup(`<strong>${esc(item.siraNo)}</strong> (${(item.dist / 1000).toFixed(2)} km)<br/>${esc(item.tur)} - ${esc(item.adres)}`);
      });

      if (nearby.length === 0) {
        listEl.innerHTML = `<p class="text-xs text-slate-500">3 km içinde kayıt bulunamadı.</p>`;
        return;
      }

      listEl.innerHTML = nearby.map((item) => `
        <div class="p-3 rounded-xl border border-teal-100 bg-teal-50/40 flex items-center justify-between gap-3">
          <div class="text-xs sm:text-sm">
            <span class="font-bold text-slate-900">${esc(item.siraNo)}</span> • <span>${esc(item.tur)}</span> • <span class="font-semibold text-teal-800">${(item.dist / 1000).toFixed(2)} km</span>
            <div class="text-xs text-slate-600">${esc(item.adres)} (${esc(item.durum)} - ${esc(item.basinc)})</div>
          </div>
          <button
            type="button"
            onclick="drawRouteTo('${esc(item.id)}')"
            class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-semibold shrink-0 cursor-pointer"
          >
            Git
          </button>
        </div>
      `).join('');
    }

    async function drawRouteTo(id) {
      if (!userPos) {
        showMsg('Önce mevcut konumunuzu bulun.');
        return;
      }
      const rec = records.find((r) => r.id === id);
      if (!rec) return;
      const c = parseCoords(rec);

      clearRoute();

      const summary = document.getElementById('routeSummary');
      const summaryText = document.getElementById('routeSummaryText');
      const extLink = document.getElementById('externalMapLink');

      summaryText.textContent = `Rota: ${rec.siraNo} (${rec.tur})`;
      extLink.href = `https://www.google.com/maps/dir/?api=1&origin=${userPos.lat},${userPos.lng}&destination=${c.lat},${c.lng}`;
      summary.classList.remove('hidden');

      try {
        const res = await fetch(`https://router.project-osrm.org/route/v1/driving/${userPos.lng},${userPos.lat};${c.lng},${c.lat}?overview=full&geometries=geojson`);
        const json = await res.json();
        if (json.code === 'Ok' && json.routes && json.routes[0]) {
          const route = json.routes[0];
          const pts = route.geometry.coordinates.map(([lng, lat]) => [lat, lng]);
          const line = L.polyline(pts, { color: '#059669', weight: 5 }).addTo(routeLayer);
          map.fitBounds(line.getBounds(), { padding: [25, 25] });
          const km = (route.distance / 1000).toFixed(2);
          const dk = Math.max(1, Math.round(route.duration / 60));
          summaryText.textContent = `En Kısa Rota: ${rec.siraNo} • ${km} km • ~${dk} dk`;
          return;
        }
      } catch (err) {
        console.warn('OSRM fallback:', err);
      }

      const straight = L.polyline([[userPos.lat, userPos.lng], [c.lat, c.lng]], {
        color: '#059669',
        weight: 4,
        dashArray: '6,6'
      }).addTo(routeLayer);
      map.fitBounds(straight.getBounds(), { padding: [25, 25] });
    }

    function clearRoute() {
      if (routeLayer) routeLayer.clearLayers();
      document.getElementById('routeSummary').classList.add('hidden');
    }

    // EXCEL & PDF ÇIKTI (ŞİFRE 394393)
    function requestExport(type) {
      const label = type === 'excel' ? 'Excel Çıktı' : 'PDF Çıktı';
      openPinModal(
        label,
        `${label} almak için şifreyi girin.`,
        () => {
          if (type === 'excel') {
            downloadExcel();
          } else {
            downloadPDF();
          }
        }
      );
    }

    function downloadExcel() {
      const rows = getFiltered().map((r) => ({
        'SIRA NO': r.siraNo,
        'KONUM': r.konum,
        'ADRES': r.adres,
        'BÖLGE': r.bolge,
        'TÜR': r.tur,
        'DURUM': r.durum,
        'BASINC': r.basinc,
        'PERSONEL': Array.isArray(r.personel) ? r.personel.join(', ') : (r.personel || ''),
        'AÇIKLAMA': r.aciklama || '',
        'MARKA': r.marka,
        'SAAT/TARİH': r.saatTarih
      }));

      const ws = XLSX.utils.json_to_sheet(rows);
      const wb = XLSX.utils.book_new();
      XLSX.utils.book_append_sheet(wb, ws, 'Kayitlar');
      XLSX.writeFile(wb, 'AOSB_Hidrant_Kontrolleri.xlsx');
    }

    function downloadPDF() {
      const list = getFiltered();
      const { jsPDF } = window.jspdf;
      const doc = new jsPDF({ orientation: 'landscape' });

      const cleanTr = (s) => String(s ?? '')
        .replace(/Ğ/g, 'G').replace(/ğ/g, 'g')
        .replace(/Ü/g, 'U').replace(/ü/g, 'u')
        .replace(/Ş/g, 'S').replace(/ş/g, 's')
        .replace(/İ/g, 'I').replace(/ı/g, 'i')
        .replace(/Ö/g, 'O').replace(/ö/g, 'o')
        .replace(/Ç/g, 'C').replace(/ç/g, 'c');

      doc.setFontSize(12);
      doc.text(cleanTr('AOSB HIDRANT KONTROL TAKIP EKRANI-MURAT ORTAC'), 14, 14);

      doc.autoTable({
        startY: 20,
        head: [['SIRA NO', 'KONUM', 'ADRES', 'BOLGE', 'TUR', 'DURUM', 'BASINC', 'PERSONEL', 'ACIKLAMA', 'MARKA', 'SAAT/TARIH']],
        body: list.map((r) => [
          cleanTr(r.siraNo),
          cleanTr(r.konum),
          cleanTr(r.adres),
          cleanTr(r.bolge),
          cleanTr(r.tur),
          cleanTr(r.durum),
          cleanTr(r.basinc),
          cleanTr(Array.isArray(r.personel) ? r.personel.join(', ') : (r.personel || '')),
          cleanTr(r.aciklama || ''),
          cleanTr(r.marka),
          cleanTr(r.saatTarih)
        ]),
        styles: { fontSize: 7.5 }
      });

      doc.save('AOSB_Hidrant_Kontrolleri.pdf');
    }

    // KURULUM MODALI
    function openSetupModal() {
      document.getElementById('webAppUrlInput').value = getWebAppUrl();
      document.getElementById('setupModal').classList.remove('hidden');
    }

    function closeSetupModal() {
      document.getElementById('setupModal').classList.add('hidden');
    }

    function saveWebAppUrl() {
      const val = document.getElementById('webAppUrlInput').value.trim();
      if (val) {
        localStorage.setItem(STORAGE_URL_KEY, val);
      } else {
        localStorage.removeItem(STORAGE_URL_KEY);
      }
      closeSetupModal();
      loadInitialRecords();
      showMsg('Bağlantı ayarı kaydedildi.');
    }

    function copyCodeGs() {
      const ta = document.getElementById('codeGsBox');
      ta.select();
      document.execCommand('copy');
      showMsg('Code.gs kopyalandı.');
    }
  </script>
</body>
</html>

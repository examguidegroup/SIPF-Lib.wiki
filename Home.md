<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SIPF Lib - कार्मिक पुस्तक खोज पोर्टल</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- FontAwesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            sipf: {
              50: '#f0fdf4',
              100: '#dcfce7',
              600: '#16a34a',
              700: '#15803d',
              800: '#166534',
              900: '#14532d',
            },
            dept: {
              800: '#0f172a',
              900: '#020617'
            }
          }
        }
      }
    }
  </script>
  <style>
    .custom-scrollbar::-webkit-scrollbar {
      height: 6px;
      width: 6px;
    }
    .custom-scrollbar::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 4px;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex flex-col font-sans">

  <!-- ================= TOP HEADER ================= -->
  <header class="bg-dept-900 text-white shadow-md sticky top-0 z-30 border-b border-emerald-900/40">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-20">
        <!-- Logo & Branding -->
        <div class="flex items-center space-x-3.5">
          <div class="bg-emerald-600 p-3 rounded-2xl shadow-lg shadow-emerald-900/50 text-white flex items-center justify-center">
            <i class="fa-solid fa-book-open-reader text-2xl"></i>
          </div>
          <div>
            <div class="flex items-center space-x-2">
              <span class="text-xl sm:text-2xl font-black tracking-tight text-white">SIPF Lib</span>
              <span class="bg-emerald-500/20 text-emerald-300 text-xs px-2.5 py-0.5 rounded-full border border-emerald-400/30 font-medium">कार्मिक पटल</span>
            </div>
            <p class="text-xs text-slate-300">State Insurance & Provident Fund Department • पुस्तकालय सूची</p>
          </div>
        </div>

        <!-- Live Refresh & Status -->
        <div class="flex items-center space-x-3">
          <div class="hidden sm:flex items-center space-x-2 text-xs bg-slate-800/90 px-3.5 py-1.5 rounded-full text-slate-300 border border-slate-700">
            <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse"></span>
            <span>लाइव स्टॉक</span>
          </div>

          <button onclick="fetchBooksFromSheet()" title="डेटा ताज़ा करें" class="flex items-center space-x-1.5 bg-slate-800 hover:bg-slate-700 text-slate-200 px-3.5 py-2 rounded-xl border border-slate-700 text-xs sm:text-sm font-medium transition shadow-xs">
            <i id="refreshIcon" class="fa-solid fa-rotate"></i>
            <span class="hidden sm:inline">रीफ्रेश करें</span>
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- ================= HERO SEARCH SECTION ================= -->
  <section class="bg-gradient-to-b from-dept-900 via-dept-800 to-slate-900 text-white pt-8 pb-14 px-4 sm:px-6 lg:px-8 relative overflow-hidden">
    <!-- Decorative background elements -->
    <div class="absolute -top-24 -right-24 w-96 h-96 bg-emerald-500/10 rounded-full blur-3xl pointer-events-none"></div>
    <div class="absolute -bottom-24 -left-24 w-96 h-96 bg-blue-500/10 rounded-full blur-3xl pointer-events-none"></div>

    <div class="max-w-4xl mx-auto text-center space-y-4 relative z-10">
      <span class="inline-block bg-emerald-500/20 text-emerald-300 border border-emerald-500/30 text-xs px-3 py-1 rounded-full font-semibold uppercase tracking-wider">
        Online Public Access Catalog (OPAC)
      </span>
      <h1 class="text-2xl sm:text-4xl font-extrabold tracking-tight">
        विभागीय पुस्तकालय में अपनी पसंद की पुस्तक खोजें
      </h1>
      <p class="text-slate-300 text-sm sm:text-base max-w-2xl mx-auto">
        RSR, GF&AR, बीमा व पेंशन नियम, लेखांकन, कंप्यूटर एवं अन्य ज्ञानवर्धक पुस्तकों की उपलब्धता व अलमारी (रैक) की जानकारी तुरंत देखें।
      </p>

      <!-- Big Search Box -->
      <div class="pt-2 max-w-3xl mx-auto">
        <div class="relative bg-white rounded-2xl p-2 shadow-2xl flex items-center border border-slate-200 focus-within:ring-4 focus-within:ring-emerald-400/30 transition">
          <div class="pl-3 pr-2 text-slate-400 text-lg">
            <i class="fa-solid fa-magnifying-glass"></i>
          </div>
          <input 
            type="text" 
            id="searchInput" 
            oninput="applyFilter()" 
            placeholder="पुस्तक का शीर्षक (Title), लेखक, विषय, ISBN या रैक नंबर टाइप करें..." 
            class="w-full py-2.5 px-2 text-slate-800 placeholder-slate-400 text-sm sm:text-base focus:outline-none bg-transparent"
          />
          <button 
            type="button" 
            id="clearSearchBtn" 
            onclick="clearSearch()" 
            class="hidden px-2.5 py-1 text-slate-400 hover:text-slate-600 transition" 
            title="सर्च साफ़ करें"
          >
            <i class="fa-solid fa-circle-xmark text-lg"></i>
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- ================= FILTER & CONTROLS ================= -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 -mt-6 flex-1 w-full pb-16 space-y-6">

    <!-- Filters Bar Card -->
    <div class="bg-white rounded-2xl shadow-md border border-slate-200/80 p-4 sm:p-5 flex flex-col md:flex-row md:items-center justify-between gap-4">
      
      <!-- Category Filter -->
      <div class="flex items-center space-x-2.5 overflow-x-auto custom-scrollbar pb-1 md:pb-0">
        <span class="text-xs font-bold text-slate-400 uppercase tracking-wider whitespace-nowrap">श्रेणी:</span>
        <select 
          id="categoryFilter" 
          onchange="applyFilter()" 
          class="border border-slate-300 rounded-xl px-3.5 py-2 text-xs sm:text-sm text-slate-700 bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500 font-medium cursor-pointer"
        >
          <option value="ALL">सभी श्रेणियाँ (All)</option>
        </select>
      </div>

      <!-- Quick Toggles & Stock Status -->
      <div class="flex items-center justify-between sm:justify-end space-x-4 border-t sm:border-t-0 pt-3 sm:pt-0 border-slate-100">
        <!-- Toggle: Only Available -->
        <label class="inline-flex items-center cursor-pointer select-none">
          <input type="checkbox" id="onlyAvailableToggle" onchange="applyFilter()" class="sr-only peer" checked>
          <div class="relative w-11 h-6 bg-slate-200 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:start-[2px] after:bg-white after:border-slate-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-emerald-600"></div>
          <span class="ms-2.5 text-xs sm:text-sm font-semibold text-slate-700">केवल उपलब्ध पुस्तकें (In Stock)</span>
        </label>

        <!-- Count Indicator -->
        <div class="text-xs font-semibold px-3 py-1.5 bg-slate-100 text-slate-700 rounded-lg whitespace-nowrap">
          कुल पुस्तकें: <span id="displayedCount" class="text-emerald-700 font-bold">0</span>
        </div>
      </div>
    </div>

    <!-- ================= BOOKS GRID ================= -->
    <div id="booksGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
      <!-- Cards rendered dynamically via JS -->
    </div>

    <!-- Empty State -->
    <div id="emptyState" class="hidden text-center py-16 bg-white rounded-2xl border border-dashed border-slate-300 p-8 shadow-xs">
      <div class="w-16 h-16 bg-slate-100 text-slate-400 rounded-full flex items-center justify-center mx-auto text-2xl mb-3">
        <i class="fa-solid fa-book-skull"></i>
      </div>
      <h3 class="text-base font-bold text-slate-700">कोई पुस्तक नहीं मिली</h3>
      <p class="text-xs sm:text-sm text-slate-500 max-w-sm mx-auto mt-1">
        आपके खोजे गए शब्द या चुने गए फ़िल्टर के अनुसार कोई परिणाम उपलब्ध नहीं है। कृपया दूसरा शीर्षक या लेखक खोजें।
      </p>
      <button onclick="resetFilters()" class="mt-4 px-4 py-2 bg-emerald-50 text-emerald-700 font-semibold text-xs rounded-xl hover:bg-emerald-100 transition">
        फ़िल्टर रीसेट करें
      </button>
    </div>

    <!-- Loader Box -->
    <div id="loadingBox" class="text-center py-20 bg-white rounded-2xl border border-slate-200 shadow-xs">
      <i class="fa-solid fa-circle-notch fa-spin text-emerald-600 text-3xl mb-3"></i>
      <p class="text-sm font-semibold text-slate-700">पुस्तकालय का लाइव डेटा लोड हो रहा है...</p>
      <p class="text-xs text-slate-400 mt-1">Google Sheets से डेटा सिंक्रोनाइज़ किया जा रहा है</p>
    </div>

  </main>

  <!-- ================= INSTRUCTION BANNER ================= -->
  <footer class="bg-white border-t border-slate-200 py-6 mt-auto">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-3">
      <div class="flex items-center space-x-2">
        <i class="fa-solid fa-circle-info text-blue-600 text-sm"></i>
        <span>पुस्तक इशू करवाने हेतु पुस्तकालय प्रभारी से संपर्क करें एवं अपनी SIPF ID साथ रखें।</span>
      </div>
      <div>
        <span>SIPF Department &copy; 2026</span>
      </div>
    </div>
  </footer>

  <!-- ================= JAVASCRIPT ================= -->
  <script>
    // आपका Google Apps Script Web App URL
    const SCRIPT_URL = "https://script.google.com/macros/s/AKfycbyA9DlP5qcuS4_k-2iJqXHwABZ8vKe7ZtTRfdAQE_jliPiNOHjqickvW3Jqkfs5q5Gr/exec";

    let allBooks = [];

    // Helper: Sheet column value extractor (Case-Insensitive)
    function getVal(obj, keyList) {
      if (!obj) return '';
      const objKeys = Object.keys(obj);
      for (let k of keyList) {
        const found = objKeys.find(key => key.trim().toLowerCase() === k.trim().toLowerCase());
        if (found !== undefined && obj[found] !== undefined && obj[found] !== null) {
          return obj[found];
        }
      }
      return '';
    }

    // Page Load
    document.addEventListener("DOMContentLoaded", () => {
      fetchBooksFromSheet();
    });

    // Fetch books from Google Apps Script
    async function fetchBooksFromSheet() {
      const loader = document.getElementById('loadingBox');
      const grid = document.getElementById('booksGrid');
      const refreshIcon = document.getElementById('refreshIcon');

      loader.classList.remove('hidden');
      grid.classList.add('hidden');
      refreshIcon.classList.add('fa-spin');

      try {
        const response = await fetch(SCRIPT_URL);
        const data = await response.json();

        allBooks = data.books || [];
        populateCategories();
        applyFilter();
      } catch (err) {
        console.error("Error loading books:", err);
        alert("डेटा लोड करने में समस्या आई। कृपया नेटवर्क या Google Sheet की अनुमतियाँ जांचें।");
      } finally {
        loader.classList.add('hidden');
        grid.classList.remove('hidden');
        refreshIcon.classList.remove('fa-spin');
      }
    }

    // Populate Category Dropdown
    function populateCategories() {
      const catSelect = document.getElementById('categoryFilter');
      const categories = [...new Set(allBooks.map(b => getVal(b, ['Category', 'category'])).filter(Boolean))];

      let html = `<option value="ALL">सभी श्रेणियाँ (All Categories)</option>`;
      categories.forEach(c => {
        html += `<option value="${c}">${c}</option>`;
      });
      catSelect.innerHTML = html;
    }

    // Main Filter Function (Real-time Instant Search)
    function applyFilter() {
      const searchInput = document.getElementById('searchInput');
      const clearBtn = document.getElementById('clearSearchBtn');
      const q = (searchInput.value || '').trim().toLowerCase();
      const selectedCat = document.getElementById('categoryFilter').value;
      const onlyAvailable = document.getElementById('onlyAvailableToggle').checked;

      // Show/hide clear search cross
      if (q.length > 0) {
        clearBtn.classList.remove('hidden');
      } else {
        clearBtn.classList.add('hidden');
      }

      const filtered = allBooks.filter(book => {
        const title = getVal(book, ['Title', 'title']).toString().toLowerCase();
        const author = getVal(book, ['Author', 'author']).toString().toLowerCase();
        const isbn = getVal(book, ['ISBN', 'isbn']).toString().toLowerCase();
        const rack = getVal(book, ['Rack', 'rack']).toString().toLowerCase();
        const cat = getVal(book, ['Category', 'category']).toString();
        const avail = parseInt(getVal(book, ['Available', 'available'])) || 0;

        const matchesQuery = !q || title.includes(q) || author.includes(q) || isbn.includes(q) || rack.includes(q);
        const matchesCategory = (selectedCat === 'ALL') || (cat === selectedCat);
        const matchesAvailability = !onlyAvailable || avail > 0;

        return matchesQuery && matchesCategory && matchesAvailability;
      });

      renderCards(filtered);
    }

    // Render Book Cards
    function renderCards(books) {
      const grid = document.getElementById('booksGrid');
      const emptyState = document.getElementById('emptyState');
      const countLabel = document.getElementById('displayedCount');

      countLabel.innerText = books.length;
      grid.innerHTML = '';

      if (books.length === 0) {
        emptyState.classList.remove('hidden');
        return;
      }
      emptyState.classList.add('hidden');

      books.forEach(b => {
        const title = getVal(b, ['Title', 'title']) || 'अनाम पुस्तक';
        const author = getVal(b, ['Author', 'author']) || 'अज्ञात लेखक';
        const category = getVal(b, ['Category', 'category']) || 'सामान्य';
        const isbn = getVal(b, ['ISBN', 'isbn']) || 'N/A';
        const rack = getVal(b, ['Rack', 'rack']) || 'R-1';
        const avail = parseInt(getVal(b, ['Available', 'available'])) || 0;
        const total = parseInt(getVal(b, ['Total', 'total'])) || 0;

        const isAvailable = avail > 0;

        const card = document.createElement('div');
        card.className = "bg-white rounded-2xl border border-slate-200/90 hover:border-emerald-300 p-5 shadow-xs hover:shadow-md transition-all flex flex-col justify-between";
        card.innerHTML = `
          <div>
            <!-- Top Badges: Category & Stock -->
            <div class="flex items-center justify-between gap-2 mb-3">
              <span class="px-2.5 py-1 rounded-md text-xs font-semibold bg-emerald-50 text-emerald-800 border border-emerald-100">
                ${category}
              </span>
              ${isAvailable 
                ? `<span class="inline-flex items-center text-xs font-bold text-emerald-700 bg-emerald-100/70 px-2.5 py-0.5 rounded-full">
                     <i class="fa-solid fa-circle-check mr-1.5 text-emerald-600"></i> उपलब्ध (${avail})
                   </span>`
                : `<span class="inline-flex items-center text-xs font-bold text-rose-600 bg-rose-50 px-2.5 py-0.5 rounded-full border border-rose-100">
                     <i class="fa-solid fa-circle-xmark mr-1.5"></i> अभी उपलब्ध नहीं
                   </span>`
              }
            </div>

            <!-- Title & Author -->
            <h3 class="text-base font-bold text-slate-800 line-clamp-2 leading-snug group-hover:text-emerald-700">
              ${title}
            </h3>
            <p class="text-xs text-slate-500 mt-1 flex items-center">
              <i class="fa-solid fa-pen-nib text-slate-400 mr-1.5"></i> ${author}
            </p>
          </div>

          <!-- Footer Info: Rack & Total -->
          <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between text-xs text-slate-600">
            <div class="flex items-center font-medium bg-slate-50 px-2.5 py-1 rounded-lg border border-slate-200">
              <i class="fa-solid fa-location-dot text-rose-500 mr-1.5"></i>
              <span>रैक: <strong class="text-slate-800">${rack}</strong></span>
            </div>
            <div class="text-[11px] text-slate-400">
              कुल प्रतियां: <strong>${total}</strong>
            </div>
          </div>
        `;
        grid.appendChild(card);
      });
    }

    // Helper: Clear Search
    function clearSearch() {
      const searchInput = document.getElementById('searchInput');
      searchInput.value = '';
      applyFilter();
      searchInput.focus();
    }

    // Reset All Filters
    function resetFilters() {
      document.getElementById('searchInput').value = '';
      document.getElementById('categoryFilter').value = 'ALL';
      document.getElementById('onlyAvailableToggle').checked = false;
      applyFilter();
    }
  </script>
</body>
</html>

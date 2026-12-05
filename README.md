# FOODY-spot
Best nexora good stall
```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#17112d">
<title>FOODY SPOT</title>
<script src="https://cdn.tailwindcss.com"></script>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=Plus+Jakarta+Sans:wght@700;800&display=swap" rel="stylesheet">
<script>
  tailwind.config = {
    theme: {
      extend: {
        fontFamily: {
          sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          display: ['Plus Jakarta Sans', 'Inter', 'sans-serif'],
        },
        colors: {
          cream: '#faf8f5',
          plum: {
            50: '#f5f2ff',
            100: '#ece5ff',
            200: '#d8caff',
            300: '#bca4ff',
            600: '#6c42d8',
            700: '#5b32c4',
            800: '#39216b',
            900: '#17112d',
          },
          saffron: {
            400: '#ffbd59',
            500: '#ff8c42',
          },
          coral: {
            500: '#ff6b81',
          }
        }
      }
    }
  };
</script>
<style>
  * { box-sizing: border-box; }
  body {
    background-color: #faf8f5;
    color: #1e1930;
    -webkit-tap-highlight-color: transparent;
  }
  .star-btn {
    transition: transform 0.15s ease, color 0.15s ease;
  }
  .star-btn:hover {
    transform: scale(1.18);
  }
</style>
</head>
<body class="min-h-screen pb-24 md:pb-12 antialiased selection:bg-plum-200 selection:text-plum-900">

  <!-- HEADER -->
  <header class="bg-gradient-to-br from-[#17112d] via-[#39216b] to-[#6c42d8] text-white pt-6 pb-11 px-4 rounded-b-[2rem] shadow-lg shadow-plum-900/15">
    <div class="max-w-5xl mx-auto flex flex-wrap items-center justify-between gap-3">
      <div>
        <div class="text-[11px] font-extrabold tracking-[0.25em] text-plum-200 uppercase">WELCOME TO</div>
        <h1 class="font-display text-3xl sm:text-4xl font-extrabold tracking-tight mt-0.5 flex items-center gap-2">
          <span>FOODY SPOT</span>
          <span class="inline-block w-2.5 h-2.5 rounded-full bg-saffron-400"></span>
        </h1>
        <p class="text-xs sm:text-sm text-plum-100/90 mt-1">Fresh bites &bull; Happy moments</p>
      </div>

      <div class="flex items-center gap-2 sm:gap-2.5">
        <!-- Voice Announcement Toggle Pill -->
        <button type="button" id="headerVoiceToggle" title="Toggle Loudspeaker Voice Announcements" class="inline-flex items-center gap-1.5 bg-white/15 hover:bg-white/25 active:scale-95 border border-white/25 text-white px-3.5 py-2 rounded-full text-xs font-extrabold transition">
          <span id="headerVoiceIcon">🔊</span>
          <span id="headerVoiceLabel">Voice ON</span>
        </button>

        <!-- Customer Name Pill -->
        <button type="button" id="editCustomerBtn" title="Change customer name" class="inline-flex items-center gap-1.5 bg-white/15 hover:bg-white/25 active:scale-95 border border-white/25 text-white px-3.5 py-2 rounded-full text-xs font-bold transition">
          <span>👤</span>
          <span id="headerCustomerName" class="max-w-[110px] truncate">Guest</span>
          <span class="text-[10px] opacity-75">✎</span>
        </button>

        <!-- Owner Login Button -->
        <button type="button" id="ownerLogin" class="inline-flex items-center gap-1.5 bg-saffron-400 hover:bg-saffron-500 active:scale-95 text-plum-900 px-4 py-2 rounded-full text-xs font-extrabold tracking-wide shadow-md transition">
          <span>🔐</span>
          <span>OWNER</span>
        </button>
      </div>
    </div>
  </header>

  <!-- MAIN CONTAINER -->
  <div class="max-w-5xl mx-auto px-3.5 sm:px-5">

    <!-- OWNERS STRIP -->
    <section aria-label="Stall Owners" class="grid grid-cols-3 gap-2 sm:gap-3.5 -mt-6 relative z-10">
      <div class="bg-white border border-[#ece8f4] rounded-2xl p-3 sm:p-4 shadow-sm">
        <span class="block text-[10px] font-extrabold uppercase tracking-wider text-plum-600">Owner 01</span>
        <strong class="block text-xs sm:text-sm font-extrabold text-slate-900 mt-1 truncate">Shayan Imran</strong>
      </div>
      <div class="bg-white border border-[#ece8f4] rounded-2xl p-3 sm:p-4 shadow-sm">
        <span class="block text-[10px] font-extrabold uppercase tracking-wider text-plum-600">Owner 02</span>
        <strong class="block text-xs sm:text-sm font-extrabold text-slate-900 mt-1 truncate">Kifayat Ullah</strong>
      </div>
      <div class="bg-white border border-[#ece8f4] rounded-2xl p-3 sm:p-4 shadow-sm">
        <span class="block text-[10px] font-extrabold uppercase tracking-wider text-plum-600">Owner 03</span>
        <strong class="block text-xs sm:text-sm font-extrabold text-slate-900 mt-1 truncate">Ahmad Zahoor</strong>
      </div>
    </section>

    <!-- MENU + CART GRID -->
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 mt-5">

      <!-- LEFT: MENU & 5-SECOND CHALLENGE -->
      <main class="lg:col-span-7 space-y-5">
        <section class="bg-white border border-[#ece8f4] rounded-3xl p-4 sm:p-6 shadow-sm">
          <div class="flex items-center justify-between gap-2 mb-4">
            <div>
              <h2 class="font-display text-lg sm:text-xl font-extrabold text-slate-900">Our Menu</h2>
              <p class="text-xs text-slate-500 mt-0.5">Choose your favourite and add it to the order</p>
            </div>
            <span class="text-[11px] font-extrabold bg-amber-100 text-amber-800 px-3 py-1 rounded-full">Fresh Stall</span>
          </div>

          <!-- Menu Grid (Golgappe, Cakes, Biryani) -->
          <div id="menu" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5"></div>

          <!-- 5-Second Challenge -->
          <div class="mt-6 bg-gradient-to-br from-amber-50 via-orange-50 to-rose-50 border border-amber-200/80 rounded-2xl p-4 sm:p-5">
            <div class="flex items-start justify-between gap-2">
              <div>
                <h3 class="font-display text-base font-extrabold text-slate-900">&#9201; 5-Second Challenge</h3>
                <p class="text-xs text-slate-600 mt-1 leading-relaxed">
                  Entry fee: <strong class="text-slate-900">Rs. 50</strong> &middot; Stop the timer at exactly <strong class="text-plum-700">5.00 seconds</strong> to win one free biryani plate.
                </p>
              </div>
              <span class="text-xl shrink-0">🎯</span>
            </div>

            <div id="timer" class="font-display text-4xl sm:text-5xl font-extrabold text-center text-plum-800 my-3 tabular-nums tracking-tight">0.00</div>

            <div class="grid grid-cols-3 gap-2">
              <button type="button" id="start" class="py-2.5 px-3 rounded-xl bg-plum-600 hover:bg-plum-700 active:scale-95 text-white text-xs font-extrabold shadow-sm transition">Start</button>
              <button type="button" id="stop" class="py-2.5 px-3 rounded-xl bg-saffron-500 hover:bg-amber-600 active:scale-95 text-white text-xs font-extrabold shadow-sm transition">Stop</button>
              <button type="button" id="reset" class="py-2.5 px-3 rounded-xl bg-white hover:bg-stone-50 active:scale-95 border border-stone-200 text-slate-700 text-xs font-extrabold transition">Reset</button>
            </div>
            <p id="result" class="mt-3 text-center text-xs font-extrabold text-plum-800 min-h-[18px]"></p>
          </div>
        </section>
      </main>

      <!-- RIGHT: CURRENT ORDER CART -->
      <aside id="cartSection" class="lg:col-span-5">
        <section class="bg-white border border-[#ece8f4] rounded-3xl p-4 sm:p-6 shadow-sm lg:sticky lg:top-4">
          <div class="flex items-center justify-between gap-2 mb-3">
            <div>
              <h2 class="font-display text-lg sm:text-xl font-extrabold text-slate-900">Current Order</h2>
              <p class="text-xs text-slate-500 mt-0.5">Review items before confirmation</p>
            </div>
            <span id="cartItemCount" class="text-[11px] font-extrabold bg-plum-100 text-plum-700 px-3 py-1 rounded-full">0 items</span>
          </div>

          <div id="cart" class="divide-y divide-stone-100 max-h-[340px] overflow-y-auto pr-0.5"></div>

          <div class="border-t border-dashed border-stone-200 mt-3 pt-3.5 flex items-center justify-between">
            <span class="text-sm font-bold text-slate-600">Total Amount</span>
            <span id="total" class="font-display text-xl font-extrabold text-plum-800">Rs. 0</span>
          </div>

          <button type="button" id="checkout" class="mt-4 w-full py-3.5 px-4 rounded-2xl bg-gradient-to-r from-plum-600 to-plum-700 hover:from-plum-700 hover:to-plum-800 active:scale-[0.99] text-white text-sm font-extrabold shadow-md shadow-plum-600/20 transition">
            Confirm Order
          </button>
        </section>
      </aside>
    </div>

    <!-- YOUR ACTIVE ORDER RECEIPTS (STAGE 1 & STAGE 2 ONLY) -->
    <section class="bg-white border border-[#ece8f4] rounded-3xl p-4 sm:p-6 shadow-sm mt-5">
      <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
        <div>
          <h2 class="font-display text-lg sm:text-xl font-extrabold text-slate-900">Your Order Receipts</h2>
          <p class="text-xs text-slate-500 mt-0.5">Keep your token number &bull; Completed orders auto-clear from here</p>
        </div>
        <span id="count" class="text-[11px] font-extrabold bg-plum-100 text-plum-700 px-3 py-1 rounded-full">0 ACTIVE</span>
      </div>
      <div id="orders" class="divide-y divide-stone-100"></div>
    </section>

    <!-- OWNER DASHBOARD (HIDDEN UNTIL PASSWORD 9292) -->
    <section id="ownerPanel" class="hidden bg-white border-2 border-plum-300 rounded-3xl p-4 sm:p-6 shadow-lg mt-5">
      <div class="flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-stone-100">
        <div>
          <span class="text-[10px] font-extrabold uppercase tracking-widest text-plum-600">Management Console</span>
          <h2 class="font-display text-xl font-extrabold text-slate-900">Owner Dashboard</h2>
          <p class="text-xs text-slate-500">Accept incoming orders, mark them complete, and manage announcements</p>
        </div>
        <button type="button" id="ownerLogout" class="px-4 py-2 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-extrabold border border-rose-200 transition">
          Log out
        </button>
      </div>

      <!-- Live Summary Stats -->
      <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 my-4">
        <div class="bg-stone-50 border border-stone-200/80 rounded-2xl p-3">
          <span class="text-[10px] font-bold uppercase text-slate-500">Total Orders</span>
          <strong id="statTotal" class="block font-display text-xl font-extrabold text-slate-900 mt-0.5">0</strong>
        </div>
        <div class="bg-amber-50 border border-amber-200/80 rounded-2xl p-3">
          <span class="text-[10px] font-bold uppercase text-amber-700">Active / Pending</span>
          <strong id="statActive" class="block font-display text-xl font-extrabold text-amber-800 mt-0.5">0</strong>
        </div>
        <div class="bg-emerald-50 border border-emerald-200/80 rounded-2xl p-3">
          <span class="text-[10px] font-bold uppercase text-emerald-700">Completed</span>
          <strong id="statCompleted" class="block font-display text-xl font-extrabold text-emerald-800 mt-0.5">0</strong>
        </div>
        <div class="bg-plum-50 border border-plum-200/80 rounded-2xl p-3">
          <span class="text-[10px] font-bold uppercase text-plum-700">Total Revenue</span>
          <strong id="statRevenue" class="block font-display text-xl font-extrabold text-plum-900 mt-0.5">Rs. 0</strong>
        </div>
      </div>

      <!-- Active Owner Selector & Voice Controls -->
      <div class="mb-5 flex flex-col sm:flex-row sm:items-end justify-between gap-3 bg-stone-50 border border-stone-200/80 rounded-2xl p-3.5">
        <div class="flex-1">
          <label for="dashboardOwner" class="block text-xs font-extrabold text-slate-700 mb-1.5">Logged-in Owner (Who is confirming?)</label>
          <select id="dashboardOwner" class="w-full sm:max-w-xs px-3.5 py-2.5 rounded-xl border border-stone-200 bg-white text-xs font-bold text-slate-900 focus:outline-none focus:ring-2 focus:ring-plum-600">
            <option value="Shayan Imran">Shayan Imran</option>
            <option value="Kifayat Ullah">Kifayat Ullah</option>
            <option value="Ahmad Zahoor">Ahmad Zahoor</option>
          </select>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <button type="button" id="dashVoiceToggle" class="px-3.5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 active:scale-95 text-white text-xs font-extrabold shadow-sm transition">
            🔊 Voice ON
          </button>
          <button type="button" id="testVoiceBtn" class="px-3.5 py-2.5 rounded-xl bg-plum-600 hover:bg-plum-700 active:scale-95 text-white text-xs font-extrabold shadow-sm transition">
            📢 Test Voice
          </button>
        </div>
      </div>

      <!-- Incoming & Preparing Orders Queue -->
      <div>
        <h3 class="font-display text-sm font-extrabold text-slate-900 mb-2 flex items-center gap-2">
          <span>🔥 Incoming &amp; Preparing Orders</span>
        </h3>
        <div id="incomingOrders" class="space-y-3"></div>
      </div>

      <!-- Completed & Cancelled Order History -->
      <div class="mt-6 pt-5 border-t border-stone-100">
        <h3 class="font-display text-sm font-extrabold text-slate-900 mb-2">📜 Order History (Completed &amp; Cancelled)</h3>
        <div id="orderHistory" class="space-y-2.5"></div>
      </div>

      <!-- Customer Ratings inside Dashboard -->
      <div class="mt-6 pt-5 border-t border-stone-100">
        <h3 class="font-display text-sm font-extrabold text-slate-900 mb-2">⭐ Customer Ratings &amp; Honest Feedback</h3>
        <div id="ownerReviewsList" class="space-y-2.5"></div>
      </div>
    </section>

    <!-- PUBLIC CUSTOMER REVIEWS SHOWCASE -->
    <section class="bg-white border border-[#ece8f4] rounded-3xl p-4 sm:p-6 shadow-sm mt-5">
      <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
        <div>
          <h2 class="font-display text-lg sm:text-xl font-extrabold text-slate-900">Customer Reviews</h2>
          <p class="text-xs text-slate-500 mt-0.5">Honest feedback from FOODY SPOT guests</p>
        </div>
        <button type="button" id="openManualRateBtn" class="text-xs font-extrabold text-plum-700 bg-plum-50 hover:bg-plum-100 px-3.5 py-2 rounded-full transition">
          &#9733; Rate Us
        </button>
      </div>
      <div id="publicReviews" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
    </section>

    <footer class="text-center text-xs text-slate-400 mt-7 pb-4">
      FOODY SPOT &bull; Fresh Bites &bull; Order Management System
    </footer>
  </div>

  <!-- STICKY MOBILE BOTTOM CART BAR -->
  <div id="mobileCartBar" class="md:hidden fixed bottom-0 inset-x-0 z-30 bg-plum-900/95 backdrop-blur-md text-white px-4 py-3 border-t border-white/10 flex items-center justify-between gap-3 shadow-2xl">
    <div>
      <span id="mobileBarCount" class="block text-[11px] text-plum-200 font-semibold">0 items in cart</span>
      <strong id="mobileBarTotal" class="font-display text-base font-extrabold text-saffron-400">Rs. 0</strong>
    </div>
    <button type="button" id="mobileViewCartBtn" class="px-4 py-2.5 rounded-xl bg-saffron-400 hover:bg-saffron-500 active:scale-95 text-plum-900 text-xs font-extrabold shadow transition">
      View Cart &rarr;
    </button>
  </div>

  <!-- MODAL 1: WELCOME MODAL -->
  <div id="welcome" class="fixed inset-0 z-50 bg-plum-900/75 backdrop-blur-xs hidden items-center justify-center p-4">
    <div class="bg-white rounded-3xl p-6 w-full max-w-sm shadow-2xl border border-stone-100">
      <div class="w-12 h-12 rounded-2xl bg-plum-100 text-plum-700 flex items-center justify-center text-2xl mb-3">🍽️</div>
      <h2 class="font-display text-xl font-extrabold text-slate-900">Welcome to FOODY SPOT</h2>
      <p class="text-xs text-slate-500 mt-1">What's your name? Enter it below to start ordering fresh bites!</p>
      <input type="text" id="customer" maxlength="40" placeholder="What's your name?" autocomplete="off"
        class="w-full mt-4 px-4 py-3 rounded-2xl border border-stone-200 bg-stone-50 text-sm font-semibold text-slate-900 focus:outline-none focus:ring-2 focus:ring-plum-600 focus:bg-white">
      <button type="button" id="continue" class="mt-3 w-full py-3.5 px-4 rounded-2xl bg-plum-600 hover:bg-plum-700 active:scale-[0.99] text-white text-sm font-extrabold shadow-md shadow-plum-600/20 transition">
        Continue to menu
      </button>
      <button type="button" id="skipWelcome" class="mt-2 w-full py-2 text-xs font-bold text-slate-400 hover:text-slate-600 transition">
        Continue as Guest
      </button>
    </div>
  </div>

  <!-- MODAL 2: ORDER CONFIRMATION MODAL -->
  <div id="confirm" class="fixed inset-0 z-50 bg-plum-900/75 backdrop-blur-xs hidden items-center justify-center p-4">
    <div class="bg-white rounded-3xl p-6 w-full max-w-md shadow-2xl border border-stone-100">
      <h2 class="font-display text-xl font-extrabold text-slate-900">Confirm this order?</h2>
      <p class="text-xs text-slate-600 mt-1.5 leading-relaxed bg-amber-50 border border-amber-200/70 rounded-xl p-2.5" dir="auto">
        اپنا آرڈر جمع کروائیں۔ مالک Owner Dashboard میں جا کر اسے Confirm یا Cancel کرے گا۔
      </p>
      <div id="confirmSummary" class="mt-3 space-y-1.5 text-xs text-slate-700 bg-stone-50 rounded-2xl p-3 max-h-40 overflow-y-auto"></div>
      <p id="confirmTotal" class="mt-3 text-sm font-extrabold text-plum-800"></p>
      <div class="mt-4 flex flex-col gap-2">
        <button type="button" id="doConfirm" class="w-full py-3.5 px-4 rounded-2xl bg-plum-600 hover:bg-plum-700 active:scale-[0.99] text-white text-sm font-extrabold shadow-md transition">
          Confirm Order
        </button>
        <button type="button" id="cancel" class="w-full py-2.5 px-4 rounded-2xl bg-stone-100 hover:bg-stone-200 text-slate-700 text-xs font-extrabold transition">
          Go back
        </button>
      </div>
    </div>
  </div>

  <!-- MODAL 3: OWNER PASSWORD MODAL -->
  <div id="ownerPassword" class="fixed inset-0 z-50 bg-plum-900/75 backdrop-blur-xs hidden items-center justify-center p-4">
    <div class="bg-white rounded-3xl p-6 w-full max-w-sm shadow-2xl border border-stone-100">
      <div class="w-12 h-12 rounded-2xl bg-amber-100 text-amber-700 flex items-center justify-center text-2xl mb-3">🔐</div>
      <h2 class="font-display text-xl font-extrabold text-slate-900">Owner Login</h2>
      <p class="text-xs text-slate-500 mt-1">Enter the owner password to view and manage orders.</p>
      <input type="password" id="ownerPass" inputmode="numeric" placeholder="Enter password"
        class="w-full mt-4 px-4 py-3 rounded-2xl border border-stone-200 bg-stone-50 text-sm font-bold text-slate-900 focus:outline-none focus:ring-2 focus:ring-plum-600">
      <button type="button" id="ownerUnlock" class="mt-3 w-full py-3.5 px-4 rounded-2xl bg-plum-600 hover:bg-plum-700 active:scale-[0.99] text-white text-sm font-extrabold shadow-md transition">
        Unlock Orders
      </button>
      <button type="button" id="ownerPassCancel" class="mt-2 w-full py-2.5 px-4 rounded-2xl bg-stone-100 hover:bg-stone-200 text-slate-700 text-xs font-extrabold transition">
        Cancel
      </button>
    </div>
  </div>

  <!-- MODAL 4: RATE THE FOODY SPOT (5-STAR RATING & HONEST FEEDBACK) -->
  <div id="rateModal" class="fixed inset-0 z-50 bg-plum-900/75 backdrop-blur-xs hidden items-center justify-center p-4">
    <div class="bg-white rounded-3xl p-6 w-full

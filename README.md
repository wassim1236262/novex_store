<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>متجر وسيم NOVEX - تجربة تسوق شاملة</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap');
    body { font-family: 'Cairo', sans-serif; background-color: #f2f5f9; padding-bottom: 84px; }
    .hide-scrollbar::-webkit-scrollbar { display: none; }
    .hide-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>
<body class="text-slate-800">

  <!-- شريط علوي بأسلوب متاجر كبرى -->
  <header class="sticky top-0 z-40 bg-[#0b3d91] text-white shadow-md">
    <div class="bg-[#e31837] text-white text-[11px] font-bold px-4 py-1.5 flex items-center justify-between">
      <span><i class="fa-solid fa-bolt ml-1"></i> عروض فلاش سيل مستمرة — الدفع عند الاستلام</span>
      <span id="flashTimer" class="font-mono bg-black/25 px-2 py-0.5 rounded">05:42:18</span>
    </div>
    <div class="max-w-7xl mx-auto px-4 py-3 flex items-center justify-between gap-3">
      <div class="flex items-center gap-2.5 cursor-pointer" onclick="showTab('store')">
        <div class="w-10 h-10 rounded-xl bg-white text-[#0b3d91] flex items-center justify-center font-black text-xl shadow">N</div>
        <div>
          <h1 class="font-black text-base sm:text-lg leading-tight">متجر وسيم <span class="text-[#ffd43b]">NOVEX</span></h1>
          <div class="flex items-center gap-2 text-[10px] text-blue-100">
            <span id="syncBadge" class="inline-flex items-center gap-1"><i class="fa-solid fa-circle text-emerald-400 text-[7px]"></i> جاهز</span>
          </div>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <button onclick="openAdminModal()" class="px-3 py-2 rounded-xl bg-white/15 hover:bg-white/25 text-xs font-bold flex items-center gap-1.5 transition">
          <i class="fa-solid fa-user-shield"></i>
          <span class="hidden sm:inline">الإدارة</span>
        </button>
        <button onclick="toggleCart(true)" class="relative px-3.5 py-2 rounded-xl bg-[#ffd43b] hover:bg-amber-300 text-slate-900 text-xs font-black flex items-center gap-2 transition">
          <i class="fa-solid fa-cart-shopping"></i>
          <span class="hidden sm:inline">السلة</span>
          <span id="cartCount" class="bg-[#e31837] text-white text-[10px] font-black px-1.5 py-0.5 rounded-full">0</span>
        </button>
      </div>
    </div>
  </header>

  <!-- المتجر -->
  <main id="storeView" class="max-w-7xl mx-auto px-4 py-5 space-y-6">
    <!-- بانر ترويجي -->
    <section class="rounded-3xl bg-gradient-to-l from-[#0b3d91] via-[#1354c7] to-[#e31837] text-white p-6


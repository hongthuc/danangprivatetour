<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Da Nang Private Tour - Thuê Xe Tự Lái &amp; Du Lịch Đà Nẵng | danangprivatetour.com</title>
  <meta name="description" content="Da Nang Private Tour - Dịch vụ thuê xe tự lái 4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast, thuê xe có tài xế và tour du lịch Đà Nẵng - Hội An - Bà Nà - Huế uy tín. Hotline: 0938.472.404." />

  <!-- Open Graph & Thumbnail khi chia sẻ link website (sử dụng Logo thương hiệu) -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Da Nang Private Tour" />
  <meta property="og:url" content="https://danangprivatetour.com" />
  <meta property="og:title" content="Da Nang Private Tour - Thuê Xe Tự Lái & Du Lịch Đà Nẵng" />
  <meta property="og:description" content="Thuê xe tự lái, xe điện VinFast, xe có tài xế 4-29 chỗ, Limousine & đưa đón sân bay Đà Nẵng. Hotline: 0938.472.404." />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/13RHTfAAKvA1pAcYCoWVJaUx3woVBaBIj=w1200" />
  <meta property="og:image:width" content="1200" />
  <meta property="og:image:height" content="630" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/13RHTfAAKvA1pAcYCoWVJaUx3woVBaBIj=w1200" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/13RHTfAAKvA1pAcYCoWVJaUx3woVBaBIj=w128" />

  <!-- Font Inter & Font Awesome Icons -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <style>
    /* ==========================================================================
       1. BIẾN MÀU CHỦ ĐẠO (Tự động đồng bộ theo màu Logo Da Nang Private Tour)
       ========================================================================== */
    :root {
      --brand-primary: #0b5375;       /* Xanh biển sâu đặc trưng du lịch Đà Nẵng */
      --brand-primary-dark: #073b54;
      --brand-primary-light: #e6f2f7;
      --brand-accent: #e08e1b;        /* Vàng cam điểm nhấn ấm áp */
      --brand-accent-dark: #c2760f;
      --sale-badge: #d26e4b;          /* Màu badge giảm giá chuẩn Flatsome */
      --text-main: #222222;
      --text-muted: #666666;
      --border-light: #e5e7eb;
    }

    /* Reset chuẩn đảm bảo không tràn viền, không lệch sang phải trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      color: var(--text-main);
      background-color: #ffffff;
      scroll-behavior: smooth;
      -webkit-font-smoothing: antialiased;
    }

    table {
      font-size: inherit;
      border-collapse: collapse;
    }

    /* ==========================================================================
       2. KHUNG CHIỀU NGANG GIAO DIỆN: 98% TRÊN MÁY TÍNH, 100% GỌN TRÊN ĐIỆN THOẠI
       ========================================================================== */
    .site-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 1024px) {
      .site-container {
        width: 98%;
        max-width: 98%;
        padding-left: 16px;
        padding-right: 16px;
      }
    }

    /* Màu động gắn với CSS Variables */
    .bg-brand { background-color: var(--brand-primary); }
    .bg-brand-dark { background-color: var(--brand-primary-dark); }
    .bg-brand-light { background-color: var(--brand-primary-light); }
    .text-brand { color: var(--brand-primary); }
    .border-brand { border-color: var(--brand-primary); }
    .bg-accent { background-color: var(--brand-accent); }
    .text-accent { color: var(--brand-accent); }

    .btn-brand {
      background-color: var(--brand-primary);
      color: #ffffff;
      transition: background-color 0.2s ease, transform 0.15s ease;
    }
    .btn-brand:hover {
      background-color: var(--brand-primary-dark);
    }

    .btn-accent {
      background-color: var(--brand-accent);
      color: #ffffff;
      transition: background-color 0.2s ease, transform 0.15s ease;
    }
    .btn-accent:hover {
      background-color: var(--brand-accent-dark);
    }

    /* ==========================================================================
       3. MENU DANH MỤC CHUẨN FLATSOME (1 HÀNG DUY NHẤT TRÊN MÁY TÍNH)
       ========================================================================== */
    .nav-bar-desktop {
      background-color: var(--brand-primary);
    }

    .desktop-menu-list {
      display: flex;
      flex-wrap: nowrap;
      align-items: center;
      justify-content: center;
      gap: 2px;
      margin: 0;
      padding: 0;
      list-style: none;
    }

    .desktop-menu-item {
      position: relative;
      flex-shrink: 0;
    }

    .desktop-menu-link {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      white-space: nowrap; /* Không bao giờ xuống dòng tên danh mục */
      color: #ffffff;
      font-size: 12.5px;
      font-weight: 600;
      letter-spacing: 0.01em;
      text-transform: uppercase;
      padding: 12px 10px;
      text-decoration: none;
      transition: background-color 0.2s ease, color 0.2s ease;
    }

    @media (min-width: 1280px) {
      .desktop-menu-link {
        font-size: 13px;
        padding: 12px 14px;
      }
    }

    .desktop-menu-link:hover,
    .desktop-menu-item:hover > .desktop-menu-link {
      background-color: rgba(255, 255, 255, 0.14);
      color: #fde68a;
    }

    /* Dropdown menu chuẩn Flatsome */
    .desktop-dropdown {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 245px;
      background-color: #ffffff;
      border: 1px solid #e5e7eb;
      border-top: 2px solid var(--brand-accent);
      border-radius: 0 0 8px 8px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.12);
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: opacity 0.2s ease, transform 0.2s ease, visibility 0.2s ease;
      z-index: 60;
      padding: 6px 0;
    }

    .desktop-menu-item:hover > .desktop-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .desktop-dropdown a {
      display: block;
      padding: 9px 15px;
      font-size: 13px;
      font-weight: 500;
      color: #334155;
      text-decoration: none;
      white-space: nowrap;
      transition: background-color 0.15s ease, color 0.15s ease;
    }

    .desktop-dropdown a:hover {
      background-color: var(--brand-primary-light);
      color: var(--brand-primary);
    }

    /* ==========================================================================
       4. BANNER SLIDER TỰ TRƯỢT 3 GIÂY (Desktop 1920x1000 | Mobile 300x250)
       ========================================================================== */
    .hero-slider-wrapper {
      position: relative;
      width: 100%;
      overflow: hidden;
      background-color: #0b2538;
    }

    /* Mobile: Tỷ lệ chuẩn 300x250 (1.2 : 1) giúp hiển thị đủ hình & chữ rõ ràng */
    .hero-slide-box {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      min-height: 250px;
      max-height: 360px;
    }

    /* Máy tính: Tỷ lệ chuẩn 1920x1000 (1.92 : 1) */
    @media (min-width: 768px) {
      .hero-slide-box {
        aspect-ratio: 1920 / 1000;
        min-height: 380px;
        max-height: 1000px;
      }
    }

    .hero-slide {
      position: absolute;
      inset: 0;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.7s ease-in-out;
      z-index: 1;
    }

    .hero-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    .hero-slide-img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center;
      display: block;
    }

    /* Vùng an toàn cho chữ: Cách xa hoàn toàn viền ảnh banner trên cả Mobile & Desktop */
    .hero-safe-overlay {
      position: absolute;
      inset: 0;
      background: linear-gradient(90deg, rgba(6, 31, 48, 0.84) 0%, rgba(6, 31, 48, 0.58) 55%, rgba(6, 31, 48, 0.28) 100%);
      display: flex;
      align-items: center;
      justify-content: flex-start;
      padding: 24px 36px; /* Mobile safe margin cách viền */
    }

    @media (min-width: 768px) {
      .hero-safe-overlay {
        padding: 48px 80px; /* Tablet & Desktop cách viền rộng rãi */
      }
    }

    @media (min-width: 1280px) {
      .hero-safe-overlay {
        padding: 64px 120px;
      }
    }

    .hero-text-shadow {
      text-shadow: 0 2px 10px rgba(0, 0, 0, 0.55);
    }

    /* ==========================================================================
       5. TIÊU ĐỀ SECTION & CARD SẢN PHẨM CHUẨN THEME FLATSOME
       ========================================================================== */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #ececec;
      margin-bottom: 18px;
      gap: 12px;
    }

    .flatsome-section-title h2 {
      font-size: 15px;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--brand-primary);
      padding-bottom: 8px;
      margin: 0 0 -2px 0;
      border-bottom: 2px solid var(--brand-primary);
      line-height: 1.3;
    }

    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 17px;
      }
    }

    /* Product Card chuẩn Flatsome UX Builder */
    .flatsome-product-card {
      background: #ffffff;
      border: 1px solid #ececec;
      border-radius: 8px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      height: 100%;
      transition: box-shadow 0.25s ease, transform 0.2s ease, border-color 0.2s ease;
    }

    .flatsome-product-card:hover {
      box-shadow: 0 8px 22px rgba(11, 83, 117, 0.12);
      border-color: #cbd5e1;
      transform: translateY(-2px);
    }

    .product-thumb-wrap {
      position: relative;
      width: 100%;
      aspect-ratio: 4 / 3;
      background-color: #f8fafc;
      overflow: hidden;
    }

    .product-thumb-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      transition: transform 0.45s ease;
    }

    .flatsome-product-card:hover .product-thumb-wrap img {
      transform: scale(1.05);
    }

    /* Badge % giảm giá ở góc trái bên trên chuẩn Flatsome */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      background-color: var(--sale-badge);
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      line-height: 1;
      min-width: 38px;
      height: 38px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.18);
    }

    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn, không thiếu chữ */
    .flatsome-product-title {
      font-size: 12.5px;
      font-weight: 600;
      color: #1e293b;
      line-height: 1.4;
      margin: 0 0 6px 0;
      word-break: break-word;
      overflow-wrap: anywhere;
    }

    @media (min-width: 768px) {
      .flatsome-product-title {
        font-size: 13.5px;
      }
    }

    .flatsome-price-old {
      font-size: 11px;
      color: #94a3b8;
      text-decoration: line-through;
      margin-right: 6px;
    }

    .flatsome-price-new {
      font-size: 13px;
      font-weight: 700;
      color: #c2410c;
    }

    @media (min-width: 768px) {
      .flatsome-price-old { font-size: 12px; }
      .flatsome-price-new { font-size: 14px; }
    }

    /* ==========================================================================
       6. NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE)
       ========================================================================== */
    .floating-contact-bar {
      position: fixed;
      right: 12px;
      bottom: 18px;
      z-index: 80;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    @media (min-width: 768px) {
      .floating-contact-bar {
        right: 20px;
        bottom: 24px;
        gap: 12px;
      }
    }

    .float-btn {
      width: 44px;
      height: 44px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #ffffff;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.24);
      text-decoration: none;
      position: relative;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    @media (min-width: 768px) {
      .float-btn {
        width: 48px;
        height: 48px;
      }
    }

    .float-btn:hover {
      transform: scale(1.08);
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.3);
    }

    .float-btn-hotline {
      background: linear-gradient(135deg, #dc2626, #ef4444);
      animation: pulseRing 2s infinite;
    }

    .float-btn-zalo {
      background: linear-gradient(135deg, #0068ff, #0084ff);
      font-weight: 800;
      font-size: 12px;
      letter-spacing: -0.02em;
    }

    .float-btn-fb {
      background: linear-gradient(135deg, #1877f2, #0d65d9);
    }

    .float-tooltip {
      display: none;
    }

    @media (min-width: 1024px) {
      .float-btn:hover .float-tooltip {
        display: inline-block;
        position: absolute;
        right: 58px;
        background: #0f172a;
        color: #ffffff;
        font-size: 12px;
        font-weight: 600;
        white-space: nowrap;
        padding: 5px 10px;
        border-radius: 6px;
        box-shadow: 0 3px 10px rgba(0, 0, 0, 0.2);
      }
    }

    @keyframes pulseRing {
      0% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.55); }
      70% { box-shadow: 0 0 0 12px rgba(220, 38, 38, 0); }
      100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0); }
    }

    /* Ẩn scrollbar ngang thanh lọc nhanh */
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>
<body class="bg-white text-slate-800">

  <!-- ======================================================================
       HEADER 2 HÀNG CHUẨN FLATSOME
       - Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (KHÔNG có nút Gọi ngay)
       - Hàng dưới: Danh mục 1 hàng ngang chuẩn máy tính + Menu Drawer điện thoại
       ====================================================================== -->
  <header class="sticky top-0 z-50 bg-white shadow-sm w-full">
    <!-- HÀNG TRÊN: Logo - Tìm kiếm - Giỏ hàng -->
    <div class="border-b border-slate-100">
      <div class="site-container py-2 sm:py-2.5 flex items-center justify-between gap-2 sm:gap-4">

        <!-- Nút mở Menu Mobile (chỉ hiện dưới lg) -->
        <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
          class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-50 flex-shrink-0">
          <i class="fa-solid fa-bars text-base"></i>
        </button>

        <!-- Logo thương hiệu (chỉnh gọn nhỏ) -->
        <a href="#trang-chu" class="flex items-center gap-2 flex-shrink-0 no-underline group">
          <img
            id="brandLogoImg"
            src="https://lh3.googleusercontent.com/d/13RHTfAAKvA1pAcYCoWVJaUx3woVBaBIj=w400"
            data-drive-id="13RHTfAAKvA1pAcYCoWVJaUx3woVBaBIj"
            data-label="Da Nang Private Tour"
            alt="Logo Da Nang Private Tour"
            crossorigin="anonymous"
            onerror="handleDriveImageError(this)"
            class="h-9 sm:h-11 w-auto max-w-[130px] sm:max-w-[165px] object-contain rounded"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="font-bold text-sm text-brand tracking-tight">DA NANG PRIVATE TOUR</span>
            <span class="text-[11px] text-slate-500">danangprivatetour.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm sản phẩm/dịch vụ (Live Search chuẩn Flatsome) -->
        <div class="relative flex-1 max-w-xl mx-1 sm:mx-4">
          <form id="searchForm" onsubmit="return false;" class="flex items-center w-full">
            <input
              id="globalSearchInput"
              type="text"
              placeholder="Tìm xe tự lái, VinFast, xe có tài, tuyến điểm..."
              autocomplete="off"
              class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-200 rounded-full focus:outline-none focus:bg-white focus:border-sky-600 transition"
            />
            <button type="button" id="searchSubmitBtn" aria-label="Tìm kiếm"
              class="absolute right-1.5 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full btn-brand flex items-center justify-center text-xs">
              <i class="fa-solid fa-magnifying-glass"></i>
            </button>
          </form>
          <!-- Kết quả tìm kiếm nhanh -->
          <div id="searchResultsBox"
            class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-slate-200 rounded-xl shadow-xl max-h-80 overflow-y-auto z-50">
          </div>
        </div>

        <!-- Nút Giỏ hàng / Danh sách xe đặt -->
        <button id="openCartBtn" type="button"
          class="flex items-center gap-2 px-2.5 sm:px-3.5 py-2 rounded-lg border border-slate-200 hover:border-sky-700 hover:bg-slate-50 transition flex-shrink-0">
          <div class="relative">
            <i class="fa-solid fa-bag-shopping text-brand text-base sm:text-lg"></i>
            <span id="cartCountBadge"
              class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full bg-accent text-white text-[10px] font-bold flex items-center justify-center">
              0
            </span>
          </div>
          <span class="hidden md:inline text-xs font-semibold text-slate-700 whitespace-nowrap">Giỏ đặt xe</span>
        </button>

      </div>
    </div>

    <!-- HÀNG DƯỚI: DANH MỤC TRANG WEB (MÁY TÍNH 1 HÀNG GỌN ĐẸP, KHÔNG XUỐNG DÒNG) -->
    <nav class="nav-bar-desktop hidden lg:block w-full" aria-label="Danh mục chính">
      <div class="site-container">
        <ul class="desktop-menu-list">
          <li class="desktop-menu-item">
            <a href="#trang-chu" class="desktop-menu-link">Trang chủ</a>
          </li>
          <li class="desktop-menu-item">
            <a href="#gioi-thieu" class="desktop-menu-link">Giới thiệu</a>
          </li>
          <li class="desktop-menu-item">
            <a href="#thue-xe-tu-lai" class="desktop-menu-link">
              Thuê xe tự lái <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="desktop-dropdown">
              <a href="#xe-4-cho-tu-lai">Thuê xe 4 chỗ tự lái</a>
              <a href="#xe-5-cho-tu-lai">Thuê xe 5 chỗ tự lái</a>
              <a href="#xe-7-cho-tu-lai">Thuê xe 7 chỗ tự lái</a>
              <a href="#xe-dien-vinfast">Thuê xe điện (VinFast VF5, VF6, VF7...)</a>
              <a href="#so-san-so-tu-dong">Thuê xe số sàn / Số tự động</a>
            </div>
          </li>
          <li class="desktop-menu-item">
            <a href="#thue-xe-co-tai-xe" class="desktop-menu-link">
              Thuê xe có tài xế <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="desktop-dropdown">
              <a href="#thue-xe-co-tai-xe" onclick="highlightItem('driver-4')">Thuê xe 4 chỗ có tài</a>
              <a href="#thue-xe-co-tai-xe" onclick="highlightItem('driver-7')">Thuê xe 7 chỗ có tài</a>
              <a href="#thue-xe-co-tai-xe" onclick="highlightItem('driver-16')">Thuê xe 16 chỗ</a>
              <a href="#thue-xe-co-tai-xe" onclick="highlightItem('driver-29')">Thuê xe 29 chỗ</a>
              <a href="#thue-xe-co-tai-xe" onclick="highlightItem('driver-limo')">Thuê xe Limousine cao cấp</a>
            </div>
          </li>
          <li class="desktop-menu-item">
            <a href="#dich-vu-tuyen-diem" class="desktop-menu-link">
              Dịch vụ &amp; Tuyến điểm <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="desktop-dropdown">
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('srv-airport')">Đưa đón sân bay Đà Nẵng</a>
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('srv-hoian')">Thuê xe đi Hội An – Cù Lao Chàm</a>
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('srv-bana')">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('srv-hue')">Thuê xe đi Huế – Lăng Cô</a>
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('srv-wedding')">Thuê xe cưới hỏi / Sự kiện</a>
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('srv-monthly')">Thuê xe theo tháng</a>
            </div>
          </li>
          <li class="desktop-menu-item">
            <a href="#bang-gia" class="desktop-menu-link">Bảng giá</a>
          </li>
          <li class="desktop-menu-item">
            <a href="#tin-tuc" class="desktop-menu-link">Tin tức</a>
          </li>
          <li class="desktop-menu-item">
            <a href="#lien-he" class="desktop-menu-link">Liên hệ</a>
          </li>
        </ul>
      </div>
    </nav>
  </header>

  <!-- ======================================================================
       MENU DRAWER TRÊN ĐIỆN THOẠI (Hiển thị đầy đủ danh mục cha - con gọn đẹp)
       ====================================================================== -->
  <div id="mobileMenuOverlay" class="fixed inset-0 bg-black/50 z-[90] hidden transition-opacity"></div>
  <aside id="mobileMenuDrawer"
    class="fixed top-0 left-0 bottom-0 w-[85%] max-w-[320px] bg-white z-[95] shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3 bg-brand text-white">
      <span class="font-bold text-sm tracking-wide">DANH MỤC DỊCH VỤ</span>
      <button id="closeMobileMenuBtn" type="button" aria-label="Đóng menu"
        class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center text-white">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>
    <div class="flex-1 overflow-y-auto p-3 text-sm divide-y divide-slate-100">
      <a href="#trang-chu" class="mobile-nav-link block py-2.5 px-2 font-semibold text-slate-800 hover:text-brand">Trang chủ</a>
      <a href="#gioi-thieu" class="mobile-nav-link block py-2.5 px-2 font-semibold text-slate-800 hover:text-brand">Giới thiệu</a>

      <!-- Accordion: Thuê xe tự lái -->
      <div class="py-1">
        <button type="button" onclick="toggleMobileSub('subSelfDrive')"
          class="w-full flex items-center justify-between py-2 px-2 font-semibold text-slate-800">
          <span>Thuê xe tự lái</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400"></i>
        </button>
        <div id="subSelfDrive" class="pl-4 pb-2 space-y-1.5 text-[13px] text-slate-600">
          <a href="#xe-4-cho-tu-lai" class="mobile-nav-link block py-1 hover:text-brand">+ Thuê xe 4 chỗ tự lái</a>
          <a href="#xe-5-cho-tu-lai" class="mobile-nav-link block py-1 hover:text-brand">+ Thuê xe 5 chỗ tự lái</a>
          <a href="#xe-7-cho-tu-lai" class="mobile-nav-link block py-1 hover:text-brand">+ Thuê xe 7 chỗ tự lái</a>
          <a href="#xe-dien-vinfast" class="mobile-nav-link block py-1 hover:text-brand">+ Thuê xe điện VinFast</a>
          <a href="#so-san-so-tu-dong" class="mobile-nav-link block py-1 hover:text-brand">+ Thuê xe số sàn / Số tự động</a>
        </div>
      </div>

      <!-- Accordion: Thuê xe có tài xế -->
      <div class="py-1">
        <button type="button" onclick="toggleMobileSub('subDriver')"
          class="w-full flex items-center justify-between py-2 px-2 font-semibold text-slate-800">
          <span>Thuê xe có tài xế</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400"></i>
        </button>
        <div id="subDriver" class="hidden pl-4 pb-2 space-y-1.5 text-[13px] text-slate-600">
          <a href="#thue-xe-co-tai-xe" class="mobile-nav-link block py-1 hover:text-brand">+ Thuê xe 4 chỗ có tài</a>
          <a href="#thue-xe-co-tai-xe" class="mobile-nav-link block py-1 hover:text-brand">+ Thuê xe 7 chỗ có tài</a>
          <a href="#thue-xe-co-tai-xe" class="mobile-nav-link block py-1 hover:text-brand">+ Thuê xe 16 chỗ</a>
          <a href="#thue-xe-co-tai-xe" class="mobile-nav-link block py-1 hover:text-brand">+ Thuê xe 29 chỗ</a>
          <a href="#thue-xe-co-tai-xe" class="mobile-nav-link block py-1 hover:text-brand">+ Thuê xe Limousine cao cấp</a>
        </div>
      </div>

      <!-- Accordion: Dịch vụ & Tuyến điểm -->
      <div class="py-1">
        <button type="button" onclick="toggleMobileSub('subServices')"
          class="w-full flex items-center justify-between py-2 px-2 font-semibold text-slate-800">
          <span>Dịch vụ &amp; Tuyến điểm</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400"></i>
        </button>
        <div id="subServices" class="hidden pl-4 pb-2 space-y-1.5 text-[13px] text-slate-600">
          <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-1 hover:text-brand">+ Đưa đón sân bay Đà Nẵng</a>
          <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-1 hover:text-brand">+ Đi Hội An – Cù Lao Chàm</a>
          <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-1 hover:text-brand">+ Đi Bà Nà Hills – Núi Thần Tài</a>
          <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-1 hover:text-brand">+ Đi Huế – Lăng Cô</a>
          <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-1 hover:text-brand">+ Thuê xe cưới hỏi / Sự kiện</a>
          <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-1 hover:text-brand">+ Thuê xe theo tháng</a>
        </div>
      </div>

      <a href="#bang-gia" class="mobile-nav-link block py-2.5 px-2 font-semibold text-slate-800 hover:text-brand">Bảng giá</a>
      <a href="#tin-tuc" class="mobile-nav-link block py-2.5 px-2 font-semibold text-slate-800 hover:text-brand">Tin tức</a>
      <a href="#lien-he" class="mobile-nav-link block py-2.5 px-2 font-semibold text-slate-800 hover:text-brand">Liên hệ</a>
    </div>
    <div class="p-3 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1">
      <p class="font-semibold text-brand"><i class="fa-solid fa-phone mr-1.5"></i>0938.472.404</p>
      <p><i class="fa-solid fa-location-dot mr-1.5"></i>50 Đặng Huy Trứ, Hòa Khánh, Đà Nẵng</p>
    </div>
  </aside>

  <!-- ======================================================================
       MAIN CONTENT
       ====================================================================== -->
  <main id="trang-chu" class="w-full">

    <!-- 1. BANNER SLIDER TỰ TRƯỢT 3 GIÂY (Desktop 1920x1000 | Mobile 300x250) -->
    <section class="w-full bg-slate-900">
      <div class="site-container !px-0 md:!px-0 lg:!w-[98%] lg:!max-w-[98%] lg:py-3">
        <div id="heroSlider" class="hero-slider-wrapper lg:rounded-xl shadow-sm">
          <div class="hero-slide-box">

            <!-- Banner 1: Thuê xe tự lái & Xe điện VinFast Đà Nẵng -->
            <div class="hero-slide active" data-slide="0">
              <img
                src="https://lh3.googleusercontent.com/d/1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T=w1920"
                data-drive-id="1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T"
                data-label="Da Nang Private Tour Banner 1"
                alt="Thuê xe tự lái đời mới tại Đà Nẵng - Da Nang Private Tour"
                onerror="handleDriveImageError(this)"
                class="hero-slide-img"
              />
              <div class="hero-safe-overlay">
                <div class="max-w-full md:max-w-2xl text-white">
                  <p class="text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-amber-300 mb-1.5 md:mb-3 hero-text-shadow">
                    DA NANG PRIVATE TOUR • DANANGPRIVATETOUR.COM
                  </p>
                  <h1 class="text-lg sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight mb-2 md:mb-4 hero-text-shadow">
                    THUÊ XE TỰ LÁI &amp; XE ĐIỆN ĐỜI MỚI TẠI ĐÀ NẴNG
                  </h1>
                  <p class="text-xs sm:text-sm md:text-base lg:text-lg text-slate-100 leading-relaxed mb-3.5 md:mb-6 hero-text-shadow">
                    Đầy đủ 4 chỗ, 5 chỗ, 7 chỗ và VinFast VF5, VF6, VF7. Giao xe tận sân bay, thủ tục nhanh gọn, giá minh bạch.
                  </p>
                  <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                    <a href="#thue-xe-tu-lai"
                      class="btn-accent px-4 py-2 md:px-6 md:py-3 rounded-lg text-xs md:text-sm font-bold shadow-md no-underline">
                      Xem dòng xe ngay
                    </a>
                    <a href="#bao-gia-nhanh"
                      class="bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/60 text-white px-4 py-2 md:px-6 md:py-3 rounded-lg text-xs md:text-sm font-semibold no-underline transition">
                      Nhận báo giá nhanh
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Banner 2: Thuê xe có tài xế & Tour Bà Nà - Hội An - Huế -->
            <div class="hero-slide" data-slide="1">
              <img
                src="https://lh3.googleusercontent.com/d/1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5=w1920"
                data-drive-id="1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5"
                data-label="Da Nang Private Tour Banner 2"
                alt="Thuê xe du lịch có tài xế Đà Nẵng đi Hội An, Bà Nà, Huế"
                onerror="handleDriveImageError(this)"
                class="hero-slide-img"
              />
              <div class="hero-safe-overlay">
                <div class="max-w-full md:max-w-2xl text-white">
                  <p class="text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-amber-300 mb-1.5 md:mb-3 hero-text-shadow">
                    ĐƯA ĐÓN SÂN BAY • DU LỊCH TRỌN GÓI MIỀN TRUNG
                  </p>
                  <h2 class="text-lg sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight mb-2 md:mb-4 hero-text-shadow">
                    XE DU LỊCH 4–29 CHỖ &amp; LIMOUSINE CAO CẤP
                  </h2>
                  <p class="text-xs sm:text-sm md:text-base lg:text-lg text-slate-100 leading-relaxed mb-3.5 md:mb-6 hero-text-shadow">
                    Chuyên tuyến Đà Nẵng – Hội An – Bà Nà Hills – Cố đô Huế. Tài xế kinh nghiệm, đúng giờ, phục vụ 24/7.
                  </p>
                  <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                    <a href="#dich-vu-tuyen-diem"
                      class="btn-accent px-4 py-2 md:px-6 md:py-3 rounded-lg text-xs md:text-sm font-bold shadow-md no-underline">
                      Khám phá tuyến điểm
                    </a>
                    <a href="tel:0938472404"
                      class="bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/60 text-white px-4 py-2 md:px-6 md:py-3 rounded-lg text-xs md:text-sm font-semibold no-underline transition">
                      Hotline: 0938.472.404
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>

          <!-- Nút chuyển trái / phải trên banner -->
          <button type="button" onclick="prevSlide()" aria-label="Banner trước"
            class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 z-20 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
            <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
          </button>
          <button type="button" onclick="nextSlide()" aria-label="Banner tiếp theo"
            class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 z-20 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
            <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
          </button>

          <!-- Chấm tròn điều hướng -->
          <div class="absolute bottom-3 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" onclick="goToSlide(0)" id="dot-0" aria-label="Banner 1"
              class="w-6 h-2 rounded-full bg-amber-400 transition-all"></button>
            <button type="button" onclick="goToSlide(1)" id="dot-1" aria-label="Banner 2"
              class="w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- 2. THANH DANH MỤC NHỎ GỌN Ở TRANG CHỦ (Giúp người dùng chuyển nhanh giữa các nhóm dịch vụ) -->
    <section class="bg-slate-50 border-b border-slate-200 py-3">
      <div class="site-container">
        <div class="flex items-center gap-2 overflow-x-auto no-scrollbar lg:flex-wrap lg:justify-center">
          <a href="#xe-4-cho-tu-lai" class="flex-shrink-0 px-3 py-1.5 rounded-full bg-white border border-slate-200 hover:border-sky-700 hover:text-brand text-[12px] font-medium text-slate-700 whitespace-nowrap transition no-underline">Xe 4 chỗ tự lái</a>
          <a href="#xe-5-cho-tu-lai" class="flex-shrink-0 px-3 py-1.5 rounded-full bg-white border border-slate-200 hover:border-sky-700 hover:text-brand text-[12px] font-medium text-slate-700 whitespace-nowrap transition no-underline">Xe 5 chỗ tự lái</a>
          <a href="#xe-7-cho-tu-lai" class="flex-shrink-0 px-3 py-1.5 rounded-full bg-white border border-slate-200 hover:border-sky-700 hover:text-brand text-[12px] font-medium text-slate-700 whitespace-nowrap transition no-underline">Xe 7 chỗ tự lái</a>
          <a href="#xe-dien-vinfast" class="flex-shrink-0 px-3 py-1.5 rounded-full bg-white border border-slate-200 hover:border-sky-700 hover:text-brand text-[12px] font-medium text-slate-700 whitespace-nowrap transition no-underline">Xe điện VinFast</a>
          <a href="#so-san-so-tu-dong" class="flex-shrink-0 px-3 py-1.5 rounded-full bg-white border border-slate-200 hover:border-sky-700 hover:text-brand text-[12px] font-medium text-slate-700 whitespace-nowrap transition no-underline">Số sàn / Số tự động</a>
          <a href="#thue-xe-co-tai-xe" class="flex-shrink-0 px-3 py-1.5 rounded-full bg-white border border-slate-200 hover:border-sky-700 hover:text-brand text-[12px] font-medium text-slate-700 whitespace-nowrap transition no-underline">Xe có tài xế</a>
          <a href="#dich-vu-tuyen-diem" class="flex-shrink-0 px-3 py-1.5 rounded-full bg-white border border-slate-200 hover:border-sky-700 hover:text-brand text-[12px] font-medium text-slate-700 whitespace-nowrap transition no-underline">Dịch vụ &amp; Tuyến điểm</a>
          <a href="#bang-gia" class="flex-shrink-0 px-3 py-1.5 rounded-full bg-white border border-slate-200 hover:border-sky-700 hover:text-brand text-[12px] font-medium text-slate-700 whitespace-nowrap transition no-underline">Bảng giá</a>
        </div>
      </div>
    </section>

    <!-- 3. NHÓM DANH MỤC: THUÊ XE TỰ LÁI -->
    <div id="thue-xe-tu-lai" class="site-container py-7 space-y-9">

      <!-- 3.1 Thuê xe 4 chỗ tự lái -->
      <section id="xe-4-cho-tu-lai" class="scroll-mt-28">
        <div class="flatsome-section-title">
          <h2>Thuê xe 4 chỗ tự lái</h2>
          <a href="#bao-gia-nhanh" class="text-xs font-medium text-slate-500 hover:text-brand whitespace-nowrap no-underline pb-2">Đặt xe nhanh &rsaquo;</a>
        </div>
        <div id="grid-self-4" class="grid grid-cols-2 md:grid-cols-4 gap-3 sm:gap-5"></div>
      </section>

      <!-- 3.2 Thuê xe 5 chỗ tự lái -->
      <section id="xe-5-cho-tu-lai" class="scroll-mt-28">
        <div class="flatsome-section-title">
          <h2>Thuê xe 5 chỗ tự lái</h2>
          <a href="#bao-gia-nhanh" class="text-xs font-medium text-slate-500 hover:text-brand whitespace-nowrap no-underline pb-2">Đặt xe nhanh &rsaquo;</a>
        </div>
        <div id="grid-self-5" class="grid grid-cols-2 md:grid-cols-4 gap-3 sm:gap-5"></div>
      </section>

      <!-- 3.3 Thuê xe 7 chỗ tự lái -->
      <section id="xe-7-cho-tu-lai" class="scroll-mt-28">
        <div class="flatsome-section-title">
          <h2>Thuê xe 7 chỗ tự lái</h2>
          <a href="#bao-gia-nhanh" class="text-xs font-medium text-slate-500 hover:text-brand whitespace-nowrap no-underline pb-2">Đặt xe nhanh &rsaquo;</a>
        </div>
        <div id="grid-self-7" class="grid grid-cols-2 md:grid-cols-4 gap-3 sm:gap-5"></div>
      </section>

      <!-- 3.4 Thuê xe điện VinFast -->
      <section id="xe-dien-vinfast" class="scroll-mt-28">
        <div class="flatsome-section-title">
          <h2>Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</h2>
          <a href="#bao-gia-nhanh" class="text-xs font-medium text-slate-500 hover:text-brand whitespace-nowrap no-underline pb-2">Tư vấn VF8 &rsaquo;</a>
        </div>
        <div id="grid-ev" class="grid grid-cols-2 md:grid-cols-4 gap-3 sm:gap-5"></div>
      </section>

      <!-- 3.5 Bộ lọc nhanh: Thuê xe số sàn / Số tự động -->
      <section id="so-san-so-tu-dong" class="scroll-mt-28 bg-slate-50 border border-slate-200 rounded-xl p-4 sm:p-5">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
          <div>
            <h2 class="text-sm sm:text-base font-bold uppercase text-brand m-0">Thuê xe số sàn / Số tự động</h2>
            <p class="text-xs text-slate-500 mt-1 mb-0">Lọc nhanh toàn bộ đội xe tự lái theo hộp số phù hợp với nhu cầu di chuyển.</p>
          </div>
          <div class="flex items-center gap-2">
            <button type="button" onclick="filterTransmission('all', this)"
              class="trans-tab px-3 py-1.5 rounded-lg text-xs font-semibold btn-brand">Tất cả</button>
            <button type="button" onclick="filterTransmission('AT', this)"
              class="trans-tab px-3 py-1.5 rounded-lg text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-sky-700">Số tự động (AT)</button>
            <button type="button" onclick="filterTransmission('MT', this)"
              class="trans-tab px-3 py-1.5 rounded-lg text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-sky-700">Số sàn (MT)</button>
          </div>
        </div>
        <div id="grid-transmission" class="grid grid-cols-2 md:grid-cols-4 gap-3 sm:gap-4"></div>
      </section>

      <!-- 4. THUÊ XE CÓ TÀI XẾ -->
      <section id="thue-xe-co-tai-xe" class="scroll-mt-28">
        <div class="flatsome-section-title">
          <h2>Thuê xe có tài xế</h2>
          <a href="#bao-gia-nhanh" class="text-xs font-medium text-slate-500 hover:text-brand whitespace-nowrap no-underline pb-2">Yêu cầu tài xế &rsaquo;</a>
        </div>
        <div id="grid-driver" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-3 sm:gap-4"></div>
      </section>

      <!-- 5. DỊCH VỤ & TUYẾN ĐIỂM -->
      <section id="dich-vu-tuyen-diem" class="scroll-mt-28">
        <div class="flatsome-section-title">
          <h2>Dịch vụ &amp; Tuyến điểm</h2>
          <a href="#bao-gia-nhanh" class="text-xs font-medium text-slate-500 hover:text-brand whitespace-nowrap no-underline pb-2">Thiết kế lịch trình &rsaquo;</a>
        </div>
        <div id="grid-services" class="grid grid-cols-2 md:grid-cols-3 gap-3 sm:gap-5"></div>
      </section>

      <!-- 6. GIỚI THIỆU NGẮN & BẢNG GIÁ THAM KHẢO CHUẨN FLATSOME -->
      <section id="gioi-thieu" class="scroll-mt-28 grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <!-- Cột Giới thiệu -->
        <div class="lg:col-span-5 bg-slate-50 border border-slate-200 rounded-xl p-5">
          <div class="flatsome-section-title !mb-3">
            <h2>Về Da Nang Private Tour</h2>
          </div>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mb-3">
            <strong>Da Nang Private Tour</strong> (<code>danangprivatetour.com</code>) là đơn vị chuyên cung cấp dịch vụ cho thuê xe ô tô tự lái, xe điện VinFast, xe du lịch có tài xế từ 4 đến 29 chỗ, xe Limousine cao cấp và tour riêng tuyến Đà Nẵng – Hội An – Bà Nà Hills – Huế.
          </p>
          <ul class="space-y-2 text-xs sm:text-sm text-slate-700 pl-0 list-none mb-4">
            <li class="flex items-start gap-2"><i class="fa-solid fa-check text-brand mt-1"></i><span>100% xe đời mới, vệ sinh khử mùi sạch sẽ, bảo dưỡng định kỳ.</span></li>
            <li class="flex items-start gap-2"><i class="fa-solid fa-check text-brand mt-1"></i><span>Giao nhận xe tận nơi miễn phí tại sân bay, nhà ga và trung tâm Đà Nẵng.</span></li>
            <li class="flex items-start gap-2"><i class="fa-solid fa-check text-brand mt-1"></i><span>Hợp đồng rõ ràng, giá niêm yết công khai, không phát sinh chi phí ẩn.</span></li>
            <li class="flex items-start gap-2"><i class="fa-solid fa-check text-brand mt-1"></i><span>Hỗ trợ kỹ thuật và tư vấn lịch trình du lịch miễn phí 24/7.</span></li>
          </ul>
          <div class="p-3.5 rounded-lg bg-white border border-slate-200 text-xs space-y-1.5">
            <div class="font-semibold text-brand"><i class="fa-solid fa-location-dot mr-1.5"></i>50 Đặng Huy Trứ, Hòa Khánh, Đà Nẵng</div>
            <div class="font-semibold text-slate-700"><i class="fa-solid fa-phone mr-1.5 text-accent"></i>Hotline / Zalo: 0938.472.404</div>
          </div>
        </div>

        <!-- Cột Bảng giá -->
        <div id="bang-gia" class="lg:col-span-7 scroll-mt-28 bg-white border border-slate-200 rounded-xl p-5">
          <div class="flatsome-section-title !mb-3">
            <h2>Bảng giá thuê xe tham khảo</h2>
            <span class="text-[11px] text-slate-400 pb-2">Đơn vị: VNĐ</span>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left text-xs sm:text-[13px]">
              <thead>
                <tr class="bg-brand text-white">
                  <th class="py-2.5 px-3 rounded-tl-lg font-semibold">Loại xe / Tuyến điểm</th>
                  <th class="py-2.5 px-3 font-semibold">Hình thức</th>
                  <th class="py-2.5 px-3 rounded-tr-lg font-semibold text-right">Giá ưu đãi</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100">
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium text-slate-800">Xe 4 chỗ (Vios, Cerato, Mazda 3, Elantra)</td>
                  <td class="py-2.5 px-3 text-slate-500">Tự lái / Ngày</td>
                  <td class="py-2.5 px-3 text-right font-bold text-orange-700">650.000đ – 800.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium text-slate-800">Xe 5 chỗ gầm cao (Sonet, CX-3, CX-5, Peugeot 3008)</td>
                  <td class="py-2.5 px-3 text-slate-500">Tự lái / Ngày</td>
                  <td class="py-2.5 px-3 text-right font-bold text-orange-700">750.000đ – 1.150.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium text-slate-800">Xe 7 chỗ (Xpander, Sorento, Sedona, Carnival)</td>
                  <td class="py-2.5 px-3 text-slate-500">Tự lái / Ngày</td>
                  <td class="py-2.5 px-3 text-right font-bold text-orange-700">850.000đ – 1.650.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium text-slate-800">Xe điện VinFast (VF5, VF6, VF7)</td>
                  <td class="py-2.5 px-3 text-slate-500">Tự lái / Ngày</td>
                  <td class="py-2.5 px-3 text-right font-bold text-orange-700">650.000đ – 1.150.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium text-slate-800">Đưa đón Sân bay Đà Nẵng (4–7 chỗ)</td>
                  <td class="py-2.5 px-3 text-slate-500">Có tài / Lượt</td>
                  <td class="py-2.5 px-3 text-right font-bold text-orange-700">150.000đ – 250.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium text-slate-800">Đà Nẵng – Hội An / Bà Nà Hills (2 chiều)</td>
                  <td class="py-2.5 px-3 text-slate-500">Có tài / Chuyến</td>
                  <td class="py-2.5 px-3 text-right font-bold text-orange-700">550.000đ – 700.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium text-slate-800">Đà Nẵng – Lăng Cô – Huế (Trong ngày)</td>
                  <td class="py-2.5 px-3 text-slate-500">Có tài / Ngày</td>
                  <td class="py-2.5 px-3 text-right font-bold text-orange-700">1.450.000đ – 1.700.000đ</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- 7. FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ -->
      <section id="bao-gia-nhanh" class="scroll-mt-28 bg-brand-light border border-sky-200 rounded-xl p-5 sm:p-7">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-5 space-y-3">
            <h2 class="text-lg sm:text-xl font-bold text-brand m-0">GỬI YÊU CẦU &amp; NHẬN BÁO GIÁ NHANH</h2>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed m-0">
              Để lại thông tin lịch trình hoặc dòng xe bạn quan tâm. Đội ngũ điều hành <strong>Da Nang Private Tour</strong> sẽ liên hệ xác nhận tình trạng xe và báo giá tốt nhất trong vòng 5 phút.
            </p>
            <div class="pt-1 space-y-2 text-xs sm:text-sm text-slate-700">
              <div class="flex items-center gap-2.5">
                <span class="w-8 h-8 rounded-full bg-brand text-white flex items-center justify-center flex-shrink-0"><i class="fa-solid fa-phone text-xs"></i></span>
                <span>Hotline / Zalo 24/7: <strong class="text-brand">0938.472.404</strong></span>
              </div>
              <div class="flex items-center gap-2.5">
                <span class="w-8 h-8 rounded-full bg-brand text-white flex items-center justify-center flex-shrink-0"><i class="fa-solid fa-location-dot text-xs"></i></span>
                <span>50 Đặng Huy Trứ, Hòa Khánh, Đà Nẵng</span>
              </div>
            </div>
          </div>

          <form id="quoteForm" class="lg:col-span-7 bg-white rounded-xl p-4 sm:p-5 shadow-sm border border-slate-200 grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
              <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-sky-700" />
            </div>
            <div>
              <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
              <input id="qPhone" type="tel" required placeholder="VD: 0938.472.404"
                class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-sky-700" />
            </div>
            <div>
              <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Dịch vụ cần thuê</label>
              <select id="qService"
                class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-sky-700">
                <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái</option>
                <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái</option>
                <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái</option>
                <option value="Thuê xe điện VinFast">Thuê xe điện VinFast (VF5, VF6, VF7...)</option>
                <option value="Thuê xe có tài xế (4-29 chỗ / Limousine)">Thuê xe có tài xế (4–29 chỗ / Limousine)</option>
                <option value="Đưa đón sân bay / Tuyến điểm du lịch">Đưa đón sân bay / Tuyến điểm du lịch</option>
                <option value="Thuê xe cưới hỏi / Thuê theo tháng">Thuê xe cưới hỏi / Thuê theo tháng</option>
              </select>
            </div>
            <div>
              <label for="qDate" class="block text-xs font-semibold text-slate-700 mb-1">Ngày dự kiến nhận xe</label>
              <input id="qDate" type="date"
                class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-sky-700" />
            </div>
            <div class="sm:col-span-2">
              <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Ghi chú dòng xe / Lịch trình chi tiết</label>
              <textarea id="qNote" rows="2" placeholder="VD: Cần thuê Kia Carnival 2022 tự lái 3 ngày nhận tại sân bay Đà Nẵng..."
                class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-sky-700"></textarea>
            </div>
            <div class="sm:col-span-2 flex flex-col sm:flex-row sm:items-center justify-between gap-2 pt-1">
              <span class="text-[11px] text-slate-500">Cam kết bảo mật thông tin khách hàng 100%.</span>
              <button type="submit" class="btn-accent px-6 py-2.5 rounded-lg text-xs sm:text-sm font-bold shadow-sm">
                <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
              </button>
            </div>
          </form>
        </div>
      </section>

      <!-- 8. DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC & KINH NGHIỆM) -->
      <section id="tin-tuc" class="scroll-mt-28">
        <div class="flatsome-section-title">
          <h2>Tin tức &amp; Kinh nghiệm thuê xe Đà Nẵng</h2>
          <span class="text-xs text-slate-500 pb-2">Cập nhật mới nhất</span>
        </div>
        <div id="grid-posts" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-5"></div>
      </section>

      <!-- 9. GOOGLE MAP & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ -->
      <section id="lien-he" class="scroll-mt-28">
        <div class="flatsome-section-title">
          <h2>Bản đồ vị trí &amp; Fanpage chính thức</h2>
        </div>
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">

          <!-- Google Map: 50 Đặng Huy Trứ, Hòa Khánh, Đà Nẵng -->
          <div class="lg:col-span-7 bg-white border border-slate-200 rounded-xl overflow-hidden flex flex-col">
            <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex flex-wrap items-center justify-between gap-2">
              <div class="text-xs sm:text-sm font-bold text-slate-800">
                <i class="fa-solid fa-map-location-dot text-brand mr-1.5"></i>50 Đặng Huy Trứ, Hòa Khánh, Đà Nẵng
              </div>
              <a href="https://maps.google.com/?q=50+%C4%90%E1%BA%B7ng+Huy+Tr%E1%BB%A9,+H%C3%B2a+Kh%C3%A1nh,+%C4%90%C3%A0+N%E1%BA%B5ng"
                target="_blank" rel="noopener noreferrer"
                class="text-xs font-semibold text-brand hover:underline no-underline">
                Mở trên Google Maps &rsaquo;
              </a>
            </div>
            <div class="w-full h-[300px] sm:h-[340px] flex-1">
              <iframe
                title="Bản đồ Da Nang Private Tour - 50 Đặng Huy Trứ, Hòa Khánh, Đà Nẵng"
                src="https://maps.google.com/maps?q=50%20%C4%90%E1%BA%B7ng%20Huy%20Tr%E1%BB%A9,%20H%C3%B2a%20Kh%C3%A1nh,%20Li%C3%AAn%20Chi%E1%BB%83u,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                width="100%"
                height="100%"
                style="border:0; display:block;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                allowfullscreen>
              </iframe>
            </div>
          </div>

          <!-- Fanpage Facebook ra ngoài trang chủ -->
          <div class="lg:col-span-5 bg-white border border-slate-200 rounded-xl overflow-hidden flex flex-col">
            <div class="px-4 py-3 bg-[#1877f2] text-white flex items-center justify-between">
              <div class="flex items-center gap-2 font-bold text-xs sm:text-sm">
                <i class="fa-brands fa-facebook text-base"></i>
                <span>Fanpage Da Nang Private Tour</span>
              </div>
              <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer"
                class="text-[11px] bg-white/20 hover:bg-white/30 text-white px-2.5 py-1 rounded font-semibold no-underline">
                Truy cập Page
              </a>
            </div>

            <!-- Giao diện khung Fanpage chuẩn Facebook Page Plugin (luôn hiển thị rõ nét không bị chặn) -->
            <div class="p-4 flex-1 flex flex-col justify-between bg-slate-50/70">
              <div class="bg-white rounded-lg border border-slate-200 overflow-hidden shadow-sm">
                <!-- Ảnh bìa Fanpage -->
                <div class="relative h-28 bg-brand overflow-hidden">
                  <img
                    src="https://lh3.googleusercontent.com/d/1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo=w800"
                    data-drive-id="1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo"
                    data-label="Fanpage Da Nang Private Tour"
                    alt="Ảnh bìa Fanpage Da Nang Private Tour"
                    onerror="handleDriveImageError(this)"
                    class="w-full h-full object-cover opacity-85"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent"></div>
                  <div class="absolute bottom-2.5 left-3 right-3 flex items-end gap-2.5">
                    <img
                      src="https://lh3.googleusercontent.com/d/13RHTfAAKvA1pAcYCoWVJaUx3woVBaBIj=w200"
                      data-drive-id="13RHTfAAKvA1pAcYCoWVJaUx3woVBaBIj"
                      data-label="Logo"
                      alt="Avatar Fanpage"
                      onerror="handleDriveImageError(this)"
                      class="w-12 h-12 rounded-md border-2 border-white bg-white object-contain p-0.5 flex-shrink-0"
                    />
                    <div class="text-white min-w-0">
                      <div class="font-bold text-sm leading-tight truncate">Da Nang Private Tour</div>
                      <div class="text-[11px] text-slate-200">danangprivatetour.com • 4.9 ★</div>
                    </div>
                  </div>
                </div>

                <!-- Thông tin & Nút tương tác Fanpage -->
                <div class="p-3.5 space-y-3">
                  <p class="text-xs text-slate-600 leading-relaxed m-0">
                    Chuyên cho thuê xe tự lái 4–7 chỗ, xe điện VinFast &amp; xe du lịch có tài xế tại Đà Nẵng. Giao xe tận nơi, hỗ trợ 24/7.
                  </p>
                  <div class="flex items-center gap-2">
                    <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer"
                      class="flex-1 text-center py-2 rounded-md bg-[#1877f2] hover:bg-[#1465d0] text-white text-xs font-semibold no-underline transition">
                      <i class="fa-solid fa-thumbs-up mr-1"></i>Thích Trang
                    </a>
                    <a href="https://zalo.me/0938472404" target="_blank" rel="noopener noreferrer"
                      class="flex-1 text-center py-2 rounded-md bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-semibold no-underline transition">
                      <i class="fa-brands fa-facebook-messenger mr-1 text-[#1877f2]"></i>Nhắn tin ngay
                    </a>
                  </div>
                </div>
              </div>

              <!-- Bài ghim mới nhất trên Fanpage -->
              <div class="mt-3 pt-3 border-t border-slate-200 text-xs text-slate-600 space-y-1.5">
                <div class="flex items-center justify-between text-[11px] text-slate-500">
                  <span class="font-semibold text-slate-700"><i class="fa-solid fa-thumbtack text-brand mr-1"></i>Cập nhật mới trên Fanpage</span>
                  <span>Hôm nay</span>
                </div>
                <p class="m-0 leading-relaxed">
                  Ưu đãi giảm đến 15% khi đặt trước xe tự lái 4–7 chỗ, VinFast VF5/VF6/VF7 hoặc đưa đón sân bay Đà Nẵng qua Hotline <strong>0938.472.404</strong>.
                </p>
              </div>
            </div>
          </div>

        </div>
      </section>

    </div>
  </main>

  <!-- ======================================================================
       FOOTER CHUẨN FLATSOME (Gọn gàng, đầy đủ thông tin)
       ====================================================================== -->
  <footer class="bg-brand-dark text-slate-200 mt-6">
    <div class="site-container py-9 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 text-xs sm:text-[13px]">

      <!-- Cột 1: Thông tin thương hiệu -->
      <div class="space-y-3">
        <div class="flex items-center gap-2.5">
          <img
            src="https://lh3.googleusercontent.com/d/13RHTfAAKvA1pAcYCoWVJaUx3woVBaBIj=w300"
            data-drive-id="13RHTfAAKvA1pAcYCoWVJaUx3woVBaBIj"
            data-label="Da Nang Private Tour"
            alt="Da Nang Private Tour"
            onerror="handleDriveImageError(this)"
            class="h-10 w-auto bg-white rounded p-1 object-contain"
          />
          <span class="font-bold text-white text-sm">DA NANG PRIVATE TOUR</span>
        </div>
        <p class="text-slate-300 leading-relaxed m-0">
          Dịch vụ thuê xe tự lái, xe điện VinFast, xe du lịch có tài xế và tour riêng uy tín hàng đầu tại Đà Nẵng – Hội An – Huế.
        </p>
        <div class="space-y-1.5 text-slate-200">
          <p class="m-0"><i class="fa-solid fa-location-dot text-amber-400 mr-2"></i>50 Đặng Huy Trứ, Hòa Khánh, Đà Nẵng</p>
          <p class="m-0"><i class="fa-solid fa-phone text-amber-400 mr-2"></i><a href="tel:0938472404" class="text-white font-semibold no-underline hover:underline">0938.472.404</a></p>
          <p class="m-0"><i class="fa-solid fa-globe text-amber-400 mr-2"></i>danangprivatetour.com</p>
        </div>
      </div>

      <!-- Cột 2: Thuê xe tự lái -->
      <div>
        <h3 class="text-white font-bold uppercase text-xs tracking-wider mb-3 pb-2 border-b border-white/15">Thuê xe tự lái</h3>
        <ul class="space-y-2 pl-0 list-none m-0">
          <li><a href="#xe-4-cho-tu-lai" class="text-slate-300 hover:text-amber-300 no-underline">Thuê xe 4 chỗ tự lái</a></li>
          <li><a href="#xe-5-cho-tu-lai" class="text-slate-300 hover:text-amber-300 no-underline">Thuê xe 5 chỗ tự lái</a></li>
          <li><a href="#xe-7-cho-tu-lai" class="text-slate-300 hover:text-amber-300 no-underline">Thuê xe 7 chỗ tự lái</a></li>
          <li><a href="#xe-dien-vinfast" class="text-slate-300 hover:text-amber-300 no-underline">Thuê xe điện VinFast</a></li>
          <li><a href="#so-san-so-tu-dong" class="text-slate-300 hover:text-amber-300 no-underline">Thuê xe số sàn / Số tự động</a></li>
        </ul>
      </div>

      <!-- Cột 3: Xe có tài & Tuyến điểm -->
      <div>
        <h3 class="text-white font-bold uppercase text-xs tracking-wider mb-3 pb-2 border-b border-white/15">Xe có tài &amp; Tuyến điểm</h3>
        <ul class="space-y-2 pl-0 list-none m-0">
          <li><a href="#thue-xe-co-tai-xe" class="text-slate-300 hover:text-amber-300 no-underline">Thuê xe 4–29 chỗ &amp; Limousine</a></li>
          <li><a href="#dich-vu-tuyen-diem" class="text-slate-300 hover:text-amber-300 no-underline">Đưa đón sân bay Đà Nẵng</a></li>
          <li><a href="#dich-vu-tuyen-diem" class="text-slate-300 hover:text-amber-300 no-underline">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
          <li><a href="#dich-vu-tuyen-diem" class="text-slate-300 hover:text-amber-300 no-underline">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
          <li><a href="#dich-vu-tuyen-diem" class="text-slate-300 hover:text-amber-300 no-underline">Thuê xe đi Huế – Lăng Cô</a></li>
        </ul>
      </div>

      <!-- Cột 4: Hỗ trợ khách hàng -->
      <div>
        <h3 class="text-white font-bold uppercase text-xs tracking-wider mb-3 pb-2 border-b border-white/15">Hỗ trợ khách hàng</h3>
        <ul class="space-y-2 pl-0 list-none m-0">
          <li><a href="#bang-gia" class="text-slate-300 hover:text-amber-300 no-underline">Bảng giá niêm yết</a></li>
          <li><a href="#bao-gia-nhanh" class="text-slate-300 hover:text-amber-300 no-underline">Yêu cầu báo giá trực tuyến</a></li>
          <li><a href="#tin-tuc" class="text-slate-300 hover:text-amber-300 no-underline">Kinh nghiệm du lịch Đà Nẵng</a></li>
          <li><a href="#lien-he" class="text-slate-300 hover:text-amber-300 no-underline">Bản đồ &amp; Thông tin liên hệ</a></li>
        </ul>
      </div>

    </div>
    <div class="border-t border-white/10 py-3.5 text-center text-[11px] sm:text-xs text-slate-400">
      &copy; 2026 Da Nang Private Tour (danangprivatetour.com). All rights reserved.
    </div>
  </footer>

  <!-- ======================================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (Tương thích Mobile & Desktop)
       ====================================================================== -->
  <div class="floating-contact-bar" aria-label="Liên hệ nhanh">
    <a href="https://zalo.me/0938472404" target="_blank" rel="noopener noreferrer" class="float-btn float-btn-zalo" aria-label="Chat Zalo 0938.472.404">
      <span>Zalo</span>
      <span class="float-tooltip">Chat Zalo: 0938.472.404</span>
    </a>
    <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="float-btn float-btn-fb" aria-label="Fanpage Facebook Da Nang Private Tour">
      <i class="fa-brands fa-facebook-f text-base sm:text-lg"></i>
      <span class="float-tooltip">Fanpage Facebook</span>
    </a>
    <a href="tel:0938472404" class="float-btn float-btn-hotline" aria-label="Gọi Hotline 0938.472.404">
      <i class="fa-solid fa-phone-volume text-base sm:text-lg"></i>
      <span class="float-tooltip">Hotline: 0938.472.404</span>
    </a>
  </div>

  <!-- ======================================================================
       GIỎ HÀNG / DANH SÁCH ĐẶT XE (FLATSOME CART DRAWER)
       ====================================================================== -->
  <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-[90] hidden"></div>
  <aside id="cartDrawer"
    class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-[95] shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="px-4 py-3.5 bg-brand text-white flex items-center justify-between">
      <div class="font-bold text-sm"><i class="fa-solid fa-bag-shopping mr-2"></i>GIỎ ĐẶT XE</div>
      <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng"
        class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center text-white">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>
    <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-slate-600">Tạm tính:</span>
        <span id="cartTotalAmount" class="font-bold text-base text-orange-700">0đ</span>
      </div>
      <button id="checkoutCartBtn" type="button"
        class="w-full py-2.5 rounded-lg btn-accent text-xs sm:text-sm font-bold shadow-sm">
        Xác nhận gửi yêu cầu đặt xe
      </button>
    </div>
  </aside>

  <!-- ======================================================================
       MODAL XEM NHANH SẢN PHẨM / BÀI VIẾT (FLATSOME QUICK VIEW)
       ====================================================================== -->
  <div id="quickViewModal" class="fixed inset-0 bg-black/60 z-[100] hidden items-center justify-center p-3 sm:p-5">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button type="button" onclick="closeQuickView()" aria-label="Đóng cửa sổ"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="quickViewBody" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- HỘP THÔNG BÁO TOAST (Thay thế hoàn toàn alert) -->
  <div id="toastBox"
    class="fixed top-20 left-1/2 -translate-x-1/2 z-[110] hidden bg-slate-900 text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-lg shadow-xl max-w-[92vw] text-center">
  </div>

  <!-- ======================================================================
       JAVASCRIPT: DỮ LIỆU SẢN PHẨM, TÌM KIẾM, GIỎ HÀNG, BANNER 3 GIÂY & ĐỒNG BỘ MÀU LOGO
       ====================================================================== -->
  <script>
    /* ------------------------------------------------------------------------
       1. HÀM TẢI ẢNH GOOGLE DRIVE ỔN ĐỊNH KÈM FALLBACK ĐA TẦNG
       ------------------------------------------------------------------------ */
    function driveUrl(id, width = 900) {
      return `https://lh3.googleusercontent.com/d/${id}=w${width}`;
    }

    function handleDriveImageError(img) {
      const id = img.getAttribute('data-drive-id');
      const label = img.getAttribute('data-label') || 'Da Nang Private Tour';
      const step = parseInt(img.getAttribute('data-err-step') || '0', 10);

      if (step === 0 && id) {
        img.setAttribute('data-err-step', '1');
        img.src = `https://drive.google.com/thumbnail?id=${id}&sz=w1000`;
      } else if (step === 1 && id) {
        img.setAttribute('data-err-step', '2');
        img.src = `https://drive.google.com/uc?export=view&id=${id}`;
      } else if (step < 3) {
        img.setAttribute('data-err-step', '3');
        img.src = `https://placehold.co/600x450/0b5375/ffffff?text=${encodeURIComponent(label)}`;
      }
    }

    /* ------------------------------------------------------------------------
       2. TỰ ĐỘNG LẤY MÀU CHỦ ĐẠO TỪ LOGO (Nếu trình duyệt cho phép đọc pixel)
       ------------------------------------------------------------------------ */
    function syncThemeFromLogo() {
      try {
        const logoImg = document.getElementById('brandLogoImg');
        if (!logoImg) return;

        const applyFromImage = () => {
          try {
            const canvas = document.createElement('canvas');
            const ctx = canvas.getContext('2d');
            if (!ctx || !logoImg.naturalWidth) return;

            canvas.width = 48;
            canvas.height = 48;
            ctx.drawImage(logoImg, 0, 0, 48, 48);
            const data = ctx.getImageData(0, 0, 48, 48).data;

            let rSum = 0, gSum = 0, bSum = 0, count = 0;
            for (let i = 0; i < data.length; i += 4) {
              const r = data[i], g = data[i + 1], b = data[i + 2], a = data[i + 3];
              if (a < 180) continue;
              const max = Math.max(r, g, b);
              const min = Math.min(r, g, b);
              const sat = max === 0 ? 0 : (max - min) / max;
              const lum = 0.299 * r + 0.587 * g + 0.114 * b;
              // Lọc các pixel có màu rõ nét, bỏ nền trắng/đen
              if (sat > 0.28 && lum > 35 && lum < 210) {
                rSum += r; gSum += g; bSum += b; count++;
              }
            }

            if (count > 25) {
              const r = Math.round(rSum / count);
              const g = Math.round(gSum / count);
              const b = Math.round(bSum / count);
              // Làm đậm nhẹ để đảm bảo tương phản tốt với chữ trắng
              const darkR = Math.max(0, Math.round(r * 0.72));
              const darkG = Math.max(0, Math.round(g * 0.72));
              const darkB = Math.max(0, Math.round(b * 0.72));

              document.documentElement.style.setProperty('--brand-primary', `rgb(${r}, ${g}, ${b})`);
              document.documentElement.style.setProperty('--brand-primary-dark', `rgb(${darkR}, ${darkG}, ${darkB})`);
              document.documentElement.style.setProperty('--brand-primary-light', `rgba(${r}, ${g}, ${b}, 0.08)`);
            }
          } catch (e) {
            // Giữ bảng màu du lịch mặc định nếu CORS không cho đọc canvas
          }
        };

        if (logoImg.complete) applyFromImage();
        else logoImg.addEventListener('load', applyFromImage);
      } catch (err) {
        // Bỏ qua an toàn
      }
    }

    /* ------------------------------------------------------------------------
       3. DỮ LIỆU ĐẦY ĐỦ TẤT CẢ SẢN PHẨM & DỊCH VỤ THEO ĐÚNG LINK GOOGLE DRIVE
       ------------------------------------------------------------------------ */
    const PRODUCTS = [
      // --- THUÊ XE 4 CHỖ TỰ LÁI ---
      {
        id: 'self4-vios',
        category: 'self-4',
        categoryName: 'Thuê xe 4 chỗ tự lái',
        name: 'XE VIOS 2021 AT',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        oldPrice: 750000,
        price: 650000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '4 chỗ • Số tự động (có bản số sàn MT) • Xăng tiết kiệm • Giao xe tận nơi'
      },
      {
        id: 'self4-cerato',
        category: 'self-4',
        categoryName: 'Thuê xe 4 chỗ tự lái',
        name: 'XE KIA CERATO 2020 AT',
        driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
        oldPrice: 850000,
        price: 750000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '4 chỗ • Số tự động AT • Nội thất rộng rãi • Cửa sổ trời, cảm biến lùi'
      },
      {
        id: 'self4-mazda3',
        category: 'self-4',
        categoryName: 'Thuê xe 4 chỗ tự lái',
        name: 'XE MAZDA 3 2019',
        driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
        oldPrice: 900000,
        price: 780000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '4 chỗ • Số tự động AT • Thiết kế thể thao sang trọng • Camera lùi sắc nét'
      },
      {
        id: 'self4-elantra',
        category: 'self-4',
        categoryName: 'Thuê xe 4 chỗ tự lái',
        name: 'XE ELANTRA 2020 AT',
        driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
        oldPrice: 880000,
        price: 750000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '4 chỗ • Số tự động (hỗ trợ bản MT) • Đầm chắc, cách âm tốt'
      },

      // --- THUÊ XE 5 CHỖ TỰ LÁI ---
      {
        id: 'self5-peugeot',
        category: 'self-5',
        categoryName: 'Thuê xe 5 chỗ tự lái',
        name: 'XE PEUGEOT 3008 2020',
        driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
        oldPrice: 1350000,
        price: 1150000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '5 chỗ SUV châu Âu • Số tự động AT • Khoang lái i-Cockpit cao cấp'
      },
      {
        id: 'self5-cx5',
        category: 'self-5',
        categoryName: 'Thuê xe 5 chỗ tự lái',
        name: 'XE CX5 2021',
        driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
        oldPrice: 1150000,
        price: 980000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '5 chỗ gầm cao • Số tự động AT • Cốp rộng, đi đèo Hải Vân cực khỏe'
      },
      {
        id: 'self5-cx3',
        category: 'self-5',
        categoryName: 'Thuê xe 5 chỗ tự lái',
        name: 'XE MAZDA CX-3 2023',
        driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
        oldPrice: 950000,
        price: 820000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '5 chỗ đô thị đời mới 2023 • Số tự động AT • Gọn gàng, tiện nghi hiện đại'
      },
      {
        id: 'self5-sonet',
        category: 'self-5',
        categoryName: 'Thuê xe 5 chỗ tự lái',
        name: 'XE KIA SONET 2023',
        driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
        oldPrice: 900000,
        price: 760000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '5 chỗ gầm cao đời 2023 • Số tự động AT • Màn hình lớn, tiết kiệm nhiên liệu'
      },

      // --- THUÊ XE 7 CHỖ TỰ LÁI ---
      {
        id: 'self7-sedona',
        category: 'self-7',
        categoryName: 'Thuê xe 7 chỗ tự lái',
        name: 'XE SEDONA 2019',
        driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
        oldPrice: 1450000,
        price: 1250000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '7 chỗ MPV hạng sang • Cửa lùa điện • Ghế ngồi cực rộng cho gia đình'
      },
      {
        id: 'self7-xpander',
        category: 'self-7',
        categoryName: 'Thuê xe 7 chỗ tự lái',
        name: 'XE XPANDER 2022 AT',
        driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
        oldPrice: 980000,
        price: 850000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '7 chỗ MPV đa dụng • Số tự động (có bản số sàn MT) • Điều hòa 2 giàn mát sâu'
      },
      {
        id: 'self7-carnival',
        category: 'self-7',
        categoryName: 'Thuê xe 7 chỗ tự lái',
        name: 'XE CARNIVAL 2022',
        driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
        oldPrice: 1950000,
        price: 1650000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '7 chỗ cao cấp nhất phân khúc • Số tự động AT • Ghế thương gia siêu êm'
      },
      {
        id: 'self7-sorento',
        category: 'self-7',
        categoryName: 'Thuê xe 7 chỗ tự lái',
        name: 'XE KIA SORENTO 2021',
        driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
        oldPrice: 1300000,
        price: 1100000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '7 chỗ SUV mạnh mẽ • Số tự động AT • Camera 360, nội thất da sang trọng'
      },

      // --- THUÊ XE ĐIỆN VINFAST ---
      {
        id: 'ev-vf5',
        category: 'ev',
        categoryName: 'Thuê xe điện VinFast',
        name: 'Vinfast VF5',
        driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
        oldPrice: 780000,
        price: 650000,
        unit: '/ngày',
        transmission: 'AT',
        specs: 'Xe điện 5 chỗ • Pin giao đầy 100% • Vận hành êm ái, không mùi xăng'
      },
      {
        id: 'ev-vf6',
        category: 'ev',
        categoryName: 'Thuê xe điện VinFast',
        name: 'Vinfast VF6',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        oldPrice: 1050000,
        price: 900000,
        unit: '/ngày',
        transmission: 'AT',
        specs: 'Xe điện SUV hạng B • Tầm hoạt động ~400km • Tích hợp trợ lý ảo thông minh'
      },
      {
        id: 'ev-vf7',
        category: 'ev',
        categoryName: 'Thuê xe điện VinFast',
        name: 'Vinfast VF7',
        driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
        oldPrice: 1350000,
        price: 1150000,
        unit: '/ngày',
        transmission: 'AT',
        specs: 'Xe điện SUV hạng C cao cấp • Kiểu dáng thể thao • Cảm giác lái bốc & an toàn'
      },

      // --- THUÊ XE SỐ SÀN (Bổ sung để khách lọc Số sàn MT có sẵn lựa chọn thực tế) ---
      {
        id: 'mt-vios',
        category: 'mt-extra',
        categoryName: 'Thuê xe số sàn / Số tự động',
        name: 'XE VIOS 2021 MT (SỐ SÀN)',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        oldPrice: 680000,
        price: 580000,
        unit: '/ngày',
        transmission: 'MT',
        specs: '4 chỗ số sàn MT • Siêu tiết kiệm nhiên liệu • Phù hợp đi công tác, gia đình'
      },
      {
        id: 'mt-xpander',
        category: 'mt-extra',
        categoryName: 'Thuê xe số sàn / Số tự động',
        name: 'XE XPANDER 2022 MT (SỐ SÀN)',
        driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
        oldPrice: 850000,
        price: 750000,
        unit: '/ngày',
        transmission: 'MT',
        specs: '7 chỗ số sàn MT • Gầm cao máy khỏe • Chi phí thuê tiết kiệm tối đa'
      },

      // --- THUÊ XE CÓ TÀI XẾ ---
      {
        id: 'driver-4',
        category: 'driver',
        categoryName: 'Thuê xe có tài xế',
        name: 'Thuê xe 4 chỗ có tài',
        driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
        oldPrice: 950000,
        price: 800000,
        unit: '/ngày',
        transmission: 'DRIVER',
        specs: 'Bao gồm xăng xe & tài xế bản địa lịch sự • Phục vụ nội thành & ngoại tỉnh'
      },
      {
        id: 'driver-7',
        category: 'driver',
        categoryName: 'Thuê xe có tài xế',
        name: 'Thuê xe 7 chỗ có tài',
        driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
        oldPrice: 1100000,
        price: 950000,
        unit: '/ngày',
        transmission: 'DRIVER',
        specs: 'Xpander, Innova, Fortuner, Carnival • Rộng rãi cho nhóm 4–6 khách + hành lý'
      },
      {
        id: 'driver-16',
        category: 'driver',
        categoryName: 'Thuê xe có tài xế',
        name: 'Thuê xe 16 chỗ',
        driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
        oldPrice: 1450000,
        price: 1250000,
        unit: '/ngày',
        transmission: 'DRIVER',
        specs: 'Ford Transit / Hyundai Solati đời mới • Ghế ngả êm, điều hòa mạnh'
      },
      {
        id: 'driver-29',
        category: 'driver',
        categoryName: 'Thuê xe có tài xế',
        name: 'Thuê xe 29 chỗ',
        driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
        oldPrice: 2300000,
        price: 1950000,
        unit: '/ngày',
        transmission: 'DRIVER',
        specs: 'Thaco Garden / Hyundai County bầu hơi • Chuyên phục vụ đoàn công ty, hội nghị'
      },
      {
        id: 'driver-limo',
        category: 'driver',
        categoryName: 'Thuê xe có tài xế',
        name: 'Thuê xe Limousine cao cấp',
        driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
        oldPrice: 2800000,
        price: 2400000,
        unit: '/ngày',
        transmission: 'DRIVER',
        specs: 'DCar Limousine 9–12 chỗ VIP • Ghế massage, Wi-Fi tốc độ cao, nước suối miễn phí'
      },

      // --- DỊCH VỤ & TUYẾN ĐIỂM ---
      {
        id: 'srv-airport',
        category: 'services',
        categoryName: 'Dịch vụ & Tuyến điểm',
        name: 'Đưa đón sân bay Đà Nẵng',
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        oldPrice: 220000,
        price: 180000,
        unit: '/lượt',
        transmission: 'SERVICE',
        specs: 'Đón tận sảnh ga đến đúng giờ bay • Miễn phí chờ delay chuyến bay'
      },
      {
        id: 'srv-hoian',
        category: 'services',
        categoryName: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe đi Hội An – Cù Lao Chàm',
        driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
        oldPrice: 650000,
        price: 550000,
        unit: '/2 chiều',
        transmission: 'SERVICE',
        specs: 'Đưa đón tận khách sạn Đà Nẵng – Phố cổ Hội An / Cảng Cửa Đại đi Cù Lao Chàm'
      },
      {
        id: 'srv-bana',
        category: 'services',
        categoryName: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        oldPrice: 700000,
        price: 600000,
        unit: '/2 chiều',
        transmission: 'SERVICE',
        specs: 'Trọn gói 2 chiều chờ tham quan cả ngày • Hỗ trợ đặt vé cáp treo giá ưu đãi'
      },
      {
        id: 'srv-hue',
        category: 'services',
        categoryName: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe đi Huế – Lăng Cô',
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        oldPrice: 1700000,
        price: 1450000,
        unit: '/ngày',
        transmission: 'SERVICE',
        specs: 'Lộ trình Đèo Hải Vân – Vịnh Lăng Cô – Đại Nội – Chùa Thiên Mụ – Lăng Khải Định'
      },
      {
        id: 'srv-wedding',
        category: 'services',
        categoryName: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe cưới hỏi / Sự kiện',
        driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
        oldPrice: 1800000,
        price: 1500000,
        unit: '/gói',
        transmission: 'SERVICE',
        specs: 'Xe hoa sang trọng kèm xe đưa đón họ hàng 16–29 chỗ • Trang trí hoa cưới theo yêu cầu'
      },
      {
        id: 'srv-monthly',
        category: 'services',
        categoryName: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe theo tháng',
        driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
        oldPrice: 16500000,
        price: 14000000,
        unit: '/tháng',
        transmission: 'SERVICE',
        specs: 'Hợp đồng dài hạn cho cá nhân, chuyên gia & doanh nghiệp • Xuất hóa đơn VAT đầy đủ'
      }
    ];

    // Dữ liệu bài viết tin tức trang chủ
    const BLOG_POSTS = [
      {
        id: 'post-1',
        title: 'Kinh nghiệm thuê xe tự lái Đà Nẵng 2026: Thủ tục & lưu ý quan trọng',
        date: '15/12/2026',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        excerpt: 'Hướng dẫn chi tiết giấy tờ cần chuẩn bị, cách kiểm tra xe khi nhận và mẹo tiết kiệm chi phí khi thuê xe tự lái tại Đà Nẵng.',
        content: 'Để thuê xe tự lái tại Đà Nẵng thuận tiện, bạn chỉ cần chuẩn bị CCCD gắn chip, bằng lái xe B1/B2 còn hiệu lực. Tại Da Nang Private Tour, quy trình bàn giao minh bạch, quay video hiện trạng xe rõ ràng và hỗ trợ giao xe tận sân bay miễn phí.'
      },
      {
        id: 'post-2',
        title: 'Trải nghiệm thuê xe điện VinFast VF5, VF6, VF7 vi vu Đà Nẵng – Hội An',
        date: '12/12/2026',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        excerpt: 'Khám phá lợi ích khi chọn xe điện VinFast: êm ái, tiết kiệm nhiên liệu và hệ thống trạm sạc phủ khắp Đà Nẵng – Quảng Nam.',
        content: 'Dòng xe điện VinFast VF5, VF6, VF7 đang được du khách vô cùng yêu thích tại Đà Nẵng nhờ vận hành mượt mà, không mùi xăng và chi phí di chuyển thấp. Tất cả xe bàn giao tại danangprivatetour.com đều đầy pin và hướng dẫn vị trí trạm sạc tiện lợi.'
      },
      {
        id: 'post-3',
        title: 'Lịch trình thuê xe có tài đi Bà Nà Hills & Hội An trọn gói 1 ngày',
        date: '08/12/2026',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        excerpt: 'Gợi ý khung giờ di chuyển hợp lý để check-in Cầu Vàng Bà Nà buổi sáng và dạo phố đèn lồng Hội An buổi tối.',
        content: 'Khởi hành lúc 7h30 từ trung tâm Đà Nẵng lên Bà Nà Hills giúp bạn tránh đông đúc và tận hưởng không khí mát lành. Chiều 16h00 tài xế đón xuống núi di chuyển thẳng vào phố cổ Hội An dùng bữa tối và ngắm sông Hoài thả hoa đăng.'
      },
      {
        id: 'post-4',
        title: 'Cẩm nang đi Huế – Đèo Hải Vân – Vịnh Lăng Cô bằng xe riêng',
        date: '02/12/2026',
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        excerpt: 'Những điểm dừng chân chụp ảnh đẹp nhất trên cung đường Đèo Hải Vân, đầm Lập An và các di tích cố đô Huế.',
        content: 'Cung đường Đà Nẵng – Huế qua Đèo Hải Vân được mệnh danh là một trong những tuyến đường ven biển đẹp nhất thế giới. Thuê xe riêng có tài xế giúp gia đình bạn chủ động dừng chân tại Hải Vân Quan, đầm Lập An và thưởng thức hải sản Lăng Cô.'
      }
    ];

    /* ------------------------------------------------------------------------
       4. HÀM ĐỊNH DẠNG GIÁ & RENDER CARD SẢN PHẨM CHUẨN THEME FLATSOME
       ------------------------------------------------------------------------ */
    function formatVND(amount) {
      return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + 'đ';
    }

    function calcDiscount(oldPrice, price) {
      if (!oldPrice || oldPrice <= price) return 0;
      return Math.round(((oldPrice - price) / oldPrice) * 100);
    }

    function createProductCardHTML(item) {
      const discount = calcDiscount(item.oldPrice, item.price);
      return `
        <article id="card-${item.id}" class="flatsome-product-card">
          <div class="product-thumb-wrap cursor-pointer" onclick="openProductQuickView('${item.id}')">
            ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
            <img
              src="${driveUrl(item.driveId, 720)}"
              data-drive-id="${item.driveId}"
              data-label="${item.name}"
              alt="${item.name}"
              loading="lazy"
              onerror="handleDriveImageError(this)"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between">
            <div>
              <h3 class="flatsome-product-title cursor-pointer hover:text-brand" onclick="openProductQuickView('${item.id}')">
                ${item.name}
              </h3>
              <div class="flex flex-wrap items-baseline gap-x-1 mb-2.5">
                ${item.oldPrice > item.price ? `<span class="flatsome-price-old">${formatVND(item.oldPrice)}</span>` : ''}
                <span class="flatsome-price-new">${formatVND(item.price)}<span class="text-[11px] font-normal text-slate-500">${item.unit}</span></span>
              </div>
            </div>
            <div class="flex items-center gap-1.5 pt-1 border-t border-slate-100">
              <button type="button" onclick="addToCart('${item.id}')"
                class="flex-1 py-1.5 px-2 rounded-md btn-brand text-[11px] sm:text-xs font-semibold text-center">
                Đặt xe
              </button>
              <button type="button" onclick="openProductQuickView('${item.id}')" aria-label="Xem chi tiết ${item.name}"
                class="py-1.5 px-2.5 rounded-md border border-slate-200 hover:border-sky-700 text-slate-600 hover:text-brand text-[11px] sm:text-xs font-medium">
                Chi tiết
              </button>
            </div>
          </div>
        </article>
      `;
    }

    function renderAllSections() {
      const mapContainers = {
        'self-4': 'grid-self-4',
        'self-5': 'grid-self-5',
        'self-7': 'grid-self-7',
        'ev': 'grid-ev',
        'driver': 'grid-driver',
        'services': 'grid-services'
      };

      Object.keys(mapContainers).forEach((cat) => {
        const el = document.getElementById(mapContainers[cat]);
        if (!el) return;
        const list = PRODUCTS.filter((p) => p.category === cat);
        el.innerHTML = list.map(createProductCardHTML).join('');
      });

      // Render mặc định khu vực lọc Số sàn / Số tự động (hiển thị 4 mẫu tiêu biểu)
      filterTransmission('all', document.querySelector('.trans-tab'));

      // Render bài viết tin tức trang chủ
      const postsGrid = document.getElementById('grid-posts');
      if (postsGrid) {
        postsGrid.innerHTML = BLOG_POSTS.map((post) => `
          <article class="flatsome-product-card cursor-pointer" onclick="openPostModal('${post.id}')">
            <div class="product-thumb-wrap">
              <img
                src="${driveUrl(post.driveId, 720)}"
                data-drive-id="${post.driveId}"
                data-label="${post.title}"
                alt="${post.title}"
                loading="lazy"
                onerror="handleDriveImageError(this)"
              />
            </div>
            <div class="p-3.5 flex flex-col flex-1 justify-between">
              <div>
                <div class="text-[11px] text-slate-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${post.date}</div>
                <h3 class="text-[13px] font-bold text-slate-800 leading-snug mb-1.5 hover:text-brand">${post.title}</h3>
                <p class="text-xs text-slate-500 leading-relaxed mb-2.5">${post.excerpt}</p>
              </div>
              <span class="text-xs font-semibold text-brand">Đọc tiếp &rsaquo;</span>
            </div>
          </article>
        `).join('');
      }
    }

    // Lọc nhanh Số sàn / Số tự động
    function filterTransmission(type, btnEl) {
      document.querySelectorAll('.trans-tab').forEach((btn) => {
        btn.classList.remove('btn-brand');
        btn.classList.add('bg-white', 'border', 'border-slate-300', 'text-slate-700');
      });
      if (btnEl) {
        btnEl.classList.remove('bg-white', 'border', 'border-slate-300', 'text-slate-700');
        btnEl.classList.add('btn-brand');
      }

      const container = document.getElementById('grid-transmission');
      let items = PRODUCTS.filter((p) => p.transmission === 'AT' || p.transmission === 'MT');
      if (type === 'AT') items = items.filter((p) => p.transmission === 'AT').slice(0, 4);
      else if (type === 'MT') items = items.filter((p) => p.transmission === 'MT');
      else items = [
        PRODUCTS.find(p => p.id === 'mt-vios'),
        PRODUCTS.find(p => p.id === 'mt-xpander'),
        PRODUCTS.find(p => p.id === 'self4-mazda3'),
        PRODUCTS.find(p => p.id === 'self7-carnival')
      ].filter(Boolean);

      container.innerHTML = items.map(createProductCardHTML).join('');
    }

    function highlightItem(id) {
      setTimeout(() => {
        const el = document.getElementById('card-' + id);
        if (!el) return;
        el.scrollIntoView({ behavior: 'smooth', block: 'center' });
        el.style.boxShadow = '0 0 0 3px var(--brand-accent)';
        setTimeout(() => { el.style.boxShadow = ''; }, 1800);
      }, 250);
    }

    /* ------------------------------------------------------------------------
       5. BANNER SLIDER TỰ ĐỘNG TRƯỢT 3 GIÂY (3000ms)
       ------------------------------------------------------------------------ */
    let currentSlide = 0;
    const totalSlides = 2;
    let slideTimer = null;

    function goToSlide(index) {
      currentSlide = (index + totalSlides) % totalSlides;
      const slides = document.querySelectorAll('#heroSlider .hero-slide');
      slides.forEach((s, i) => {
        s.classList.toggle('active', i === currentSlide);
      });
      for (let i = 0; i < totalSlides; i++) {
        const dot = document.getElementById('dot-' + i);
        if (!dot) continue;
        if (i === currentSlide) {
          dot.className = 'w-6 h-2 rounded-full bg-amber-400 transition-all';
        } else {
          dot.className = 'w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all';
        }
      }
      resetSlideTimer();
    }

    function nextSlide() { goToSlide(currentSlide + 1); }
    function prevSlide() { goToSlide(currentSlide - 1); }

    function resetSlideTimer() {
      if (slideTimer) clearInterval(slideTimer);
      slideTimer = setInterval(() => {
        goToSlide(currentSlide + 1);
      }, 3000); // Tự trượt đúng 3 giây
    }

    /* ------------------------------------------------------------------------
       6. TÌM KIẾM TRỰC TIẾP (LIVE SEARCH)
       ------------------------------------------------------------------------ */
    function initLiveSearch() {
      const input = document.getElementById('globalSearchInput');
      const box = document.getElementById('searchResultsBox');
      if (!input || !box) return;

      const doSearch = () => {
        const q = input.value.trim().toLowerCase();
        if (!q) {
          box.classList.add('hidden');
          box.innerHTML = '';
          return;
        }
        const matches = PRODUCTS.filter((p) =>
          p.name.toLowerCase().includes(q) ||
          p.categoryName.toLowerCase().includes(q) ||
          p.specs.toLowerCase().includes(q)
        );

        if (matches.length === 0) {
          box.innerHTML = `<div class="p-3 text-xs text-slate-500 text-center">Không tìm thấy xe phù hợp với "${input.value}"</div>`;
        } else {
          box.innerHTML = matches.slice(0, 8).map((item) => `
            <div onclick="openProductQuickView('${item.id}'); document.getElementById('searchResultsBox').classList.add('hidden');"
              class="flex items-center gap-3 p-2.5 hover:bg-slate-50 cursor-pointer border-b border-slate-100 last:border-0">
              <img src="${driveUrl(item.driveId, 200)}" data-drive-id="${item.driveId}" data-label="${item.name}" onerror="handleDriveImageError(this)"
                class="w-12 h-9 object-cover rounded flex-shrink-0 bg-slate-100" />
              <div class="min-w-0 flex-1">
                <div class="text-xs font-semibold text-slate-800 truncate">${item.name}</div>
                <div class="text-[11px] text-orange-700 font-bold">${formatVND(item.price)}${item.unit}</div>
              </div>
            </div>
          `).join('');
        }
        box.classList.remove('hidden');
      };

      input.addEventListener('input', doSearch);
      document.getElementById('searchSubmitBtn').addEventListener('click', doSearch);
      document.addEventListener('click', (e) => {
        if (!input.contains(e.target) && !box.contains(e.target)) {
          box.classList.add('hidden');
        }
      });
    }

    /* ------------------------------------------------------------------------
       7. GIỎ ĐẶT XE (CART DRAWER) & QUICK VIEW MODAL
       ------------------------------------------------------------------------ */
    let cart = [];

    function showToast(msg) {
      const box = document.getElementById('toastBox');
      box.textContent = msg;
      box.classList.remove('hidden');
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 2800);
    }

    function addToCart(productId) {
      const product = PRODUCTS.find((p) => p.id === productId);
      if (!product) return;
      const existing = cart.find((c) => c.id === productId);
      if (existing) existing.qty += 1;
      else cart.push({ ...product, qty: 1 });
      updateCartUI();
      showToast(`Đã thêm "${product.name}" vào giỏ đặt xe!`);
    }

    function changeCartQty(productId, delta) {
      const item = cart.find((c) => c.id === productId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) cart = cart.filter((c) => c.id !== productId);
      updateCartUI();
    }

    function updateCartUI() {
      const badge = document.getElementById('cartCountBadge');
      const list = document.getElementById('cartItemsList');
      const totalEl = document.getElementById('cartTotalAmount');

      const totalCount = cart.reduce((s, i) => s + i.qty, 0);
      const totalMoney = cart.reduce((s, i) => s + i.price * i.qty, 0);
      badge.textContent = totalCount;
      totalEl.textContent = formatVND(totalMoney);

      if (cart.length === 0) {
        list.innerHTML = `
          <div class="text-center py-10 text-slate-400 text-xs space-y-2">
            <i class="fa-solid fa-car-side text-3xl text-slate-300"></i>
            <p class="m-0">Chưa có xe hoặc dịch vụ nào trong giỏ đặt xe.</p>
          </div>
        `;
        return;
      }

      list.innerHTML = cart.map((item) => `
        <div class="flex items-center gap-3 p-2.5 bg-white border border-slate-200 rounded-lg">
          <img src="${driveUrl(item.driveId, 200)}" data-drive-id="${item.driveId}" data-label="${item.name}" onerror="handleDriveImageError(this)"
            class="w-16 h-12 object-cover rounded flex-shrink-0 bg-slate-100" />
          <div class="flex-1 min-w-0">
            <div class="text-xs font-bold text-slate-800 leading-snug">${item.name}</div>
            <div class="text-xs font-bold text-orange-700 mt-0.5">${formatVND(item.price)}${item.unit}</div>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="changeCartQty('${item.id}', -1)"
                class="w-6 h-6 rounded border border-slate-300 text-xs font-bold text-slate-700 hover:bg-slate-100">-</button>
              <span class="text-xs font-semibold">${item.qty}</span>
              <button type="button" onclick="changeCartQty('${item.id}', 1)"
                class="w-6 h-6 rounded border border-slate-300 text-xs font-bold text-slate-700 hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCart() {
      document.getElementById('cartOverlay').classList.remove('hidden');
      document.getElementById('cartDrawer').classList.remove('translate-x-full');
    }
    function closeCart() {
      document.getElementById('cartOverlay').classList.add('hidden');
      document.getElementById('cartDrawer').classList.add('translate-x-full');
    }

    function openProductQuickView(productId) {
      const item = PRODUCTS.find((p) => p.id === productId);
      if (!item) return;
      const discount = calcDiscount(item.oldPrice, item.price);
      const body = document.getElementById('quickViewBody');
      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-center">
          <div class="relative rounded-lg overflow-hidden bg-slate-100 aspect-[4/3]">
            ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
            <img src="${driveUrl(item.driveId, 900)}" data-drive-id="${item.driveId}" data-label="${item.name}" onerror="handleDriveImageError(this)"
              class="w-full h-full object-cover" />
          </div>
          <div class="space-y-3">
            <div class="text-[11px] font-semibold uppercase tracking-wide text-slate-400">${item.categoryName}</div>
            <h3 class="text-base sm:text-lg font-bold text-slate-800 m-0">${item.name}</h3>
            <div class="flex items-baseline gap-2">
              ${item.oldPrice > item.price ? `<span class="text-xs text-slate-400 line-through">${formatVND(item.oldPrice)}</span>` : ''}
              <span class="text-lg font-extrabold text-orange-700">${formatVND(item.price)}<span class="text-xs font-normal text-slate-500">${item.unit}</span></span>
            </div>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed m-0">${item.specs}</p>
            <div class="p-2.5 rounded-lg bg-slate-50 border border-slate-200 text-xs text-slate-600 space-y-1">
              <div><i class="fa-solid fa-shield-halved text-brand mr-1.5"></i>Xe đời mới, bảo dưỡng &amp; vệ sinh sạch sẽ</div>
              <div><i class="fa-solid fa-phone text-brand mr-1.5"></i>Hỗ trợ đặt nhanh: <strong>0938.472.404</strong></div>
            </div>
            <div class="flex items-center gap-2 pt-1">
              <button type="button" onclick="addToCart('${item.id}'); closeQuickView(); openCart();"
                class="flex-1 py-2.5 rounded-lg btn-brand text-xs sm:text-sm font-bold">
                Thêm vào giỏ đặt xe
              </button>
              <a href="https://zalo.me/0938472404" target="_blank" rel="noopener noreferrer"
                class="py-2.5 px-4 rounded-lg bg-[#0068ff] text-white text-xs sm:text-sm font-bold no-underline">
                Zalo
              </a>
            </div>
          </div>
        </div>
      `;
      const modal = document.getElementById('quickViewModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openPostModal(postId) {
      const post = BLOG_POSTS.find((p) => p.id === postId);
      if (!post) return;
      const body = document.getElementById('quickViewBody');
      body.innerHTML = `
        <div class="space-y-3">
          <div class="text-xs text-slate-400"><i class="fa-regular fa-calendar mr-1"></i>${post.date} • Da Nang Private Tour</div>
          <h3 class="text-base sm:text-xl font-bold text-brand m-0 leading-snug">${post.title}</h3>
          <img src="${driveUrl(post.driveId, 900)}" data-drive-id="${post.driveId}" data-label="${post.title}" onerror="handleDriveImageError(this)"
            class="w-full max-h-64 object-cover rounded-lg bg-slate-100" />
          <p class="text-xs sm:text-sm text-slate-700 leading-relaxed m-0">${post.excerpt}</p>
          <p class="text-xs sm:text-sm text-slate-700 leading-relaxed m-0">${post.content}</p>
          <div class="pt-2 border-t border-slate-100 flex items-center justify-between">
            <span class="text-xs font-semibold text-slate-600">Hotline tư vấn: <strong class="text-brand">0938.472.404</strong></span>
            <a href="#bao-gia-nhanh" onclick="closeQuickView()" class="btn-accent px-4 py-2 rounded-lg text-xs font-bold no-underline">Nhận báo giá</a>
          </div>
        </div>
      `;
      const modal = document.getElementById('quickViewModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeQuickView() {
      const modal = document.getElementById('quickViewModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* ------------------------------------------------------------------------
       8. MENU MOBILE DRAWER & FORM BÁO GIÁ
       ------------------------------------------------------------------------ */
    function openMobileMenu() {
      document.getElementById('mobileMenuOverlay').classList.remove('hidden');
      document.getElementById('mobileMenuDrawer').classList.remove('-translate-x-full');
    }
    function closeMobileMenu() {
      document.getElementById('mobileMenuOverlay').classList.add('hidden');
      document.getElementById('mobileMenuDrawer').classList.add('-translate-x-full');
    }
    function toggleMobileSub(id) {
      const el = document.getElementById(id);
      if (el) el.classList.toggle('hidden');
    }

    /* ------------------------------------------------------------------------
       9. KHỞI TẠO TOÀN BỘ ỨNG DỤNG KHI TẢI TRANG
       ------------------------------------------------------------------------ */
    window.addEventListener('DOMContentLoaded', () => {
      syncThemeFromLogo();
      renderAllSections();
      updateCartUI();
      initLiveSearch();
      resetSlideTimer();

      // Sự kiện Mobile Menu
      document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
      document.getElementById('closeMobileMenuBtn').addEventListener('click', closeMobileMenu);
      document.getElementById('mobileMenuOverlay').addEventListener('click', closeMobileMenu);
      document.querySelectorAll('.mobile-nav-link').forEach((a) => {
        a.addEventListener('click', closeMobileMenu);
      });

      // Sự kiện Giỏ hàng
      document.getElementById('openCartBtn').addEventListener('click', openCart);
      document.getElementById('closeCartBtn').addEventListener('click', closeCart);
      document.getElementById('cartOverlay').addEventListener('click', closeCart);
      document.getElementById('checkoutCartBtn').addEventListener('click', () => {
        if (cart.length === 0) {
          showToast('Vui lòng chọn ít nhất 1 dòng xe trước khi gửi yêu cầu.');
          return;
        }
        const summary = cart.map((i) => `${i.name} (x${i.qty})`).join(', ');
        closeCart();
        document.getElementById('qNote').value = `Yêu cầu đặt: ${summary}`;
        document.getElementById('bao-gia-nhanh').scrollIntoView({ behavior: 'smooth' });
        showToast('Đã chuyển danh sách xe xuống form báo giá, vui lòng điền SĐT!');
      });

      // Đóng modal khi bấm nền ngoài
      document.getElementById('quickViewModal').addEventListener('click', (e) => {
        if (e.target.id === 'quickViewModal') closeQuickView();
      });

      // Xử lý Form báo giá
      document.getElementById('quoteForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const name = document.getElementById('qName').value.trim();
        const phone = document.getElementById('qPhone').value.trim();
        if (!name || !phone) {
          showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại.');
          return;
        }
        showToast(`Cảm ơn ${name}! Da Nang Private Tour sẽ gọi lại số ${phone} trong 5 phút.`);
        e.target.reset();
        cart = [];
        updateCartUI();
      });
    });
  </script>
</body>
</html>

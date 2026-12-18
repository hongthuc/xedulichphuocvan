<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />
  <title>Xe Du Lịch Phước Vân - Cho Thuê Xe Tự Lái &amp; Có Tài Xế Đà Nẵng | xedulichphuocvan.com</title>
  <meta name="description" content="Xe Du Lịch Phước Vân Đà Nẵng chuyên cho thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, xe có tài xế 4-7-16-29 chỗ, Limousine, đưa đón sân bay Đà Nẵng, Hội An, Bà Nà Hills, Huế. Hotline: 0908.838.444." />

  <!-- Ảnh Thumbnail (Logo) hiển thị khi chia sẻ liên kết trang web qua Zalo, Facebook -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://xedulichphuocvan.com/" />
  <meta property="og:site_name" content="Xe Du Lịch Phước Vân" />
  <meta property="og:title" content="Xe Du Lịch Phước Vân - Thuê Xe Tự Lái &amp; Du Lịch Đà Nẵng" />
  <meta property="og:description" content="Bạn chọn hành trình – Chúng tôi lo trải nghiệm. Thuê xe 4-7-16-29 chỗ, xe điện VinFast, Limousine tại Đà Nẵng. Hotline/Zalo: 0908.838.444." />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1y5xL0LTygs4iQQibLcLn5Pa0YWfhNXIf=w1200" />
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1y5xL0LTygs4iQQibLcLn5Pa0YWfhNXIf=w1200" />
  <meta property="og:image:alt" content="Logo Xe Du Lịch Phước Vân" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Xe Du Lịch Phước Vân - xedulichphuocvan.com" />
  <meta name="twitter:description" content="Cho thuê xe tự lái &amp; có tài xế uy tín tại Đà Nẵng. Hotline: 0908.838.444." />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1y5xL0LTygs4iQQibLcLn5Pa0YWfhNXIf=w1200" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1y5xL0LTygs4iQQibLcLn5Pa0YWfhNXIf=w256" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Font chữ chuẩn Flatsome (Inter / Roboto) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Font Awesome 6 Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <style>
    /* ==========================================================================
       BIẾN MÀU THƯƠNG HIỆU THEO LOGO XE DU LỊCH PHƯỚC VÂN & CHUẨN THEME FLATSOME
       ========================================================================== */
    :root {
      --pv-primary: #0b3b69;       /* Xanh dương đậm chủ đạo chuẩn nhận diện vận tải / logo */
      --pv-primary-dark: #07284a;  /* Xanh đậm hover */
      --pv-primary-light: #e8f1f8; /* Xanh nhạt nền nhẹ */
      --pv-accent: #d97706;        /* Vàng cam điểm nhấn nổi bật */
      --pv-accent-hover: #b45309;
      --pv-sale: #d26e4b;          /* Màu nhãn giảm giá chuẩn Flatsome */
      --pv-price: #b91c1c;         /* Màu giá khuyến mãi nổi bật */
      --pv-text: #334155;
      --pv-border: #e2e8f0;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      color: var(--pv-text);
      background-color: #f8fafc;
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện chuẩn 98% trên máy tính, gọn gàng trên điện thoại, tuyệt đối không lệch phải */
    .pv-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 1024px) {
      .pv-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* ==========================================================================
       HEADER & MENU DANH MỤC CHUẨN FLATSOME (KHÔNG XUỐNG DÒNG TÊN DANH MỤC)
       ========================================================================== */
    .nav-item-link {
      white-space: nowrap;
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font-size: 12.5px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.01em;
      color: #ffffff;
      padding: 10px 10px;
      transition: background-color 0.2s ease, color 0.2s ease;
    }

    @media (min-width: 1280px) {
      .nav-item-link {
        font-size: 13px;
        padding: 11px 14px;
      }
    }

    .nav-item-link:hover,
    .nav-item-link.active {
      background-color: rgba(255, 255, 255, 0.14);
      color: #fde68a;
    }

    /* Dropdown Menu Desktop */
    .has-dropdown {
      position: relative;
    }

    .dropdown-panel {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 245px;
      background: #ffffff;
      border: 1px solid #e2e8f0;
      border-top: 2px solid var(--pv-accent);
      border-radius: 0 0 8px 8px;
      box-shadow: 0 12px 28px rgba(15, 23, 42, 0.14);
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
      z-index: 60;
      padding: 6px 0;
    }

    .has-dropdown:hover .dropdown-panel,
    .has-dropdown:focus-within .dropdown-panel {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .dropdown-panel a {
      display: block;
      padding: 8px 14px;
      font-size: 13px;
      font-weight: 500;
      color: #334155;
      white-space: nowrap;
      transition: all 0.15s ease;
    }

    .dropdown-panel a:hover {
      background-color: var(--pv-primary-light);
      color: var(--pv-primary);
      padding-left: 18px;
    }

    /* ==========================================================================
       BANNER SLIDER: DESKTOP 1920x1000 px | MOBILE 300x250 px (TỰ TRƯỢT 3 GIÂY)
       ========================================================================== */
    .pv-banner-viewport {
      position: relative;
      width: 100%;
      overflow: hidden;
      border-radius: 10px;
      background-color: #07284a;
      /* Điện thoại: chuẩn tỷ lệ 300 × 250 px */
      aspect-ratio: 300 / 250;
    }

    @media (min-width: 768px) {
      .pv-banner-viewport {
        /* Máy tính: chuẩn tỷ lệ 1920 × 1000 px */
        aspect-ratio: 1920 / 1000;
      }
    }

    .pv-banner-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
    }

    .pv-banner-slide {
      flex: 0 0 100%;
      width: 100%;
      height: 100%;
      position: relative;
      overflow: hidden;
    }

    /* Vùng an toàn chữ cách xa viền banner trên cả điện thoại và máy tính */
    .pv-banner-safezone {
      position: relative;
      z-index: 10;
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      /* Cách xa 4 viền rõ rệt trên mobile (300x250) */
      padding: 24px 36px;
    }

    @media (min-width: 640px) {
      .pv-banner-safezone {
        padding: 36px 56px;
      }
    }

    @media (min-width: 1024px) {
      .pv-banner-safezone {
        /* Cách xa viền rộng rãi trên máy tính (1920x1000) */
        padding: 64px 110px;
      }
    }

    /* ==========================================================================
       TIÊU ĐỀ DANH MỤC & THẺ SẢN PHẨM CHUẨN THEME FLATSOME
       ========================================================================== */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #e2e8f0;
      margin-bottom: 14px;
      padding-bottom: 6px;
      gap: 8px;
    }

    .flatsome-section-title h2 {
      position: relative;
      font-size: 14px;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--pv-primary);
      margin: 0;
      padding-bottom: 6px;
      margin-bottom: -8px;
      border-bottom: 2px solid var(--pv-primary);
      line-height: 1.3;
    }

    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 16px;
      }
    }

    /* Card sản phẩm chuẩn Flatsome */
    .flatsome-card {
      background: #ffffff;
      border: 1px solid #e5e7eb;
      border-radius: 8px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
      position: relative;
    }

    .flatsome-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(11, 59, 105, 0.1);
      border-color: #cbd5e1;
    }

    /* % Giảm giá ở góc trái bên trên chuẩn Flatsome */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 15;
      width: 36px;
      height: 36px;
      border-radius: 9999px;
      background-color: var(--pv-sale);
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.18);
      line-height: 1;
    }

    @media (min-width: 768px) {
      .flatsome-sale-badge {
        width: 40px;
        height: 40px;
        font-size: 12px;
      }
    }

    /* Khung ảnh sản phẩm đồng nhất tỷ lệ 4:3 */
    .flatsome-img-box {
      position: relative;
      width: 100%;
      aspect-ratio: 4 / 3;
      background-color: #f1f5f9;
      overflow: hidden;
    }

    .flatsome-img-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.35s ease;
      display: block;
    }

    .flatsome-card:hover .flatsome-img-box img {
      transform: scale(1.04);
    }

    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị trọn vẹn không bị tràn/cắt mất chữ */
    .flatsome-product-title {
      font-size: 12px;
      font-weight: 600;
      color: #1e293b;
      line-height: 1.38;
      word-break: break-word;
      overflow-wrap: break-word;
      margin: 2px 0 6px 0;
    }

    @media (min-width: 640px) {
      .flatsome-product-title {
        font-size: 13px;
      }
    }

    /* Thanh tab danh mục con gọn nhẹ */
    .subcat-btn {
      white-space: nowrap;
      font-size: 11.5px;
      font-weight: 600;
      padding: 5px 11px;
      border-radius: 6px;
      border: 1px solid #cbd5e1;
      background: #ffffff;
      color: #475569;
      transition: all 0.18s ease;
      cursor: pointer;
    }

    @media (min-width: 768px) {
      .subcat-btn {
        font-size: 12.5px;
        padding: 6px 13px;
      }
    }

    .subcat-btn:hover {
      border-color: var(--pv-primary);
      color: var(--pv-primary);
    }

    .subcat-btn.active {
      background-color: var(--pv-primary);
      border-color: var(--pv-primary);
      color: #ffffff;
    }

    /* Ẩn thanh cuộn ngang cho thanh filter trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* ==========================================================================
       NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE)
       ========================================================================== */
    .floating-contact {
      position: fixed;
      right: 12px;
      bottom: 16px;
      z-index: 80;
      display: flex;
      flex-direction: column;
      gap: 10px;
      align-items: flex-end;
    }

    @media (min-width: 768px) {
      .floating-contact {
        right: 18px;
        bottom: 24px;
        gap: 12px;
      }
    }

    .float-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      height: 44px;
      min-width: 44px;
      padding: 0 11px;
      border-radius: 9999px;
      color: #ffffff;
      font-weight: 700;
      font-size: 13px;
      text-decoration: none;
      box-shadow: 0 6px 16px rgba(15, 23, 42, 0.24);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    @media (min-width: 768px) {
      .float-btn {
        height: 46px;
        padding: 0 16px;
      }
    }

    .float-btn:hover {
      transform: translateY(-2px) scale(1.03);
      box-shadow: 0 8px 22px rgba(15, 23, 42, 0.3);
    }

    @keyframes pulseRing {
      0% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.55); }
      70% { box-shadow: 0 0 0 12px rgba(220, 38, 38, 0); }
      100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0); }
    }

    .float-hotline {
      background: linear-gradient(135deg, #dc2626, #b91c1c);
      animation: pulseRing 2s infinite;
    }

    .float-zalo {
      background: linear-gradient(135deg, #0068ff, #0052cc);
    }

    .float-fb {
      background: linear-gradient(135deg, #1877f2, #0d5bd9);
    }
  </style>
</head>
<body>

  <!-- ========================================================================
       HEADER CHUẨN FLATSOME (2 HÀNG):
       - Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (KHÔNG có nút Gọi ngay)
       - Hàng dưới: Menu danh mục viết liền trên 1 hàng, không xuống dòng
       ======================================================================== -->
  <header class="sticky top-0 z-50 bg-white shadow-sm w-full">
    <!-- HÀNG TRÊN: Logo, Tìm kiếm, Giỏ hàng -->
    <div class="border-b border-slate-200 bg-white">
      <div class="pv-container py-2 flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút Menu Mobile + Logo gọn nhỏ -->
        <div class="flex items-center gap-2 shrink-0">
          <button
            id="mobileMenuBtn"
            type="button"
            aria-label="Mở danh mục"
            class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-100"
          >
            <i class="fa-solid fa-bars text-base"></i>
          </button>

          <a href="#trang-chu" class="flex items-center gap-2 shrink-0" title="Xe Du Lịch Phước Vân">
            <img
              id="brandLogoImg"
              src="https://lh3.googleusercontent.com/d/1y5xL0LTygs4iQQibLcLn5Pa0YWfhNXIf=w400"
              data-drive-id="1y5xL0LTygs4iQQibLcLn5Pa0YWfhNXIf"
              alt="Logo Xe Du Lịch Phước Vân"
              class="h-9 sm:h-11 w-auto max-w-[130px] sm:max-w-[160px] object-contain rounded"
              onerror="handleDriveFallback(this, 'PHƯỚC VÂN')"
            />
            <div class="hidden sm:flex flex-col leading-tight">
              <span class="text-[13px] md:text-[14px] font-extrabold tracking-tight" style="color: var(--pv-primary);">
                XE DU LỊCH PHƯỚC VÂN
              </span>
              <span class="text-[10.5px] font-medium text-slate-500">xedulichphuocvan.com</span>
            </div>
          </a>
        </div>

        <!-- Ô Tìm kiếm ở giữa -->
        <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-3" onsubmit="handleSearchSubmit(event)">
          <div class="relative flex items-center w-full">
            <input
              id="searchInput"
              type="text"
              placeholder="Tìm xe Vios, CX5, VF5, Limousine, đi Hội An..."
              class="w-full h-9 sm:h-10 pl-3 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:bg-white focus:border-[#0b3b69] transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-0 top-0 h-9 sm:h-10 w-9 sm:w-10 flex items-center justify-center rounded-r-lg text-white transition"
              style="background-color: var(--pv-primary);"
            >
              <i class="fa-solid fa-magnifying-glass text-xs sm:text-sm"></i>
            </button>
          </div>
        </form>

        <!-- Nút Giỏ hàng / Danh sách xe chọn -->
        <div class="flex items-center shrink-0">
          <button
            id="openCartBtn"
            type="button"
            onclick="toggleCartDrawer(true)"
            class="relative inline-flex items-center gap-1.5 h-9 sm:h-10 px-2.5 sm:px-3.5 rounded-lg border border-slate-200 hover:border-[#0b3b69] text-slate-700 hover:text-[#0b3b69] bg-slate-50 hover:bg-white transition"
            aria-label="Giỏ xe đặt thuê"
          >
            <i class="fa-solid fa-cart-shopping text-sm sm:text-base" style="color: var(--pv-primary);"></i>
            <span class="hidden md:inline text-xs font-semibold">Giỏ hàng</span>
            <span
              id="cartCountBadge"
              class="inline-flex items-center justify-center min-w-[20px] h-5 px-1 text-[11px] font-bold text-white rounded-full"
              style="background-color: var(--pv-accent);"
            >0</span>
          </button>
        </div>
      </div>
    </div>

    <!-- HÀNG DƯỚI: Thanh Danh mục Desktop (1 hàng liền mạch, chữ nhỏ gọn, không xuống dòng) -->
    <nav class="hidden lg:block w-full" style="background-color: var(--pv-primary);" aria-label="Danh mục chính">
      <div class="pv-container">
        <ul class="flex items-center justify-center flex-nowrap m-0 p-0 list-none">
          <li>
            <a href="#trang-chu" class="nav-item-link active">Trang chủ</a>
          </li>
          <li>
            <a href="#gioi-thieu" class="nav-item-link">Giới thiệu</a>
          </li>

          <!-- Danh mục 3: Thuê xe tự lái -->
          <li class="has-dropdown">
            <a href="#thue-xe-tu-lai" class="nav-item-link" onclick="filterSelfDrive('all')">
              Thuê xe tự lái <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="dropdown-panel">
              <a href="#thue-xe-tu-lai" onclick="filterSelfDrive('4-cho')">Thuê xe 4 chỗ tự lái</a>
              <a href="#thue-xe-tu-lai" onclick="filterSelfDrive('5-cho')">Thuê xe 5 chỗ tự lái</a>
              <a href="#thue-xe-tu-lai" onclick="filterSelfDrive('7-cho')">Thuê xe 7 chỗ tự lái</a>
              <a href="#thue-xe-tu-lai" onclick="filterSelfDrive('xe-dien')">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
              <a href="#thue-xe-tu-lai" onclick="filterSelfDrive('hop-so')">Thuê xe số sàn / Số tự động</a>
            </div>
          </li>

          <!-- Danh mục 4: Thuê xe có tài xế -->
          <li class="has-dropdown">
            <a href="#thue-xe-co-tai" class="nav-item-link" onclick="filterDriver('all')">
              Thuê xe có tài xế <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="dropdown-panel">
              <a href="#thue-xe-co-tai" onclick="filterDriver('4-cho-tai')">Thuê xe 4 chỗ có tài</a>
              <a href="#thue-xe-co-tai" onclick="filterDriver('7-cho-tai')">Thuê xe 7 chỗ có tài</a>
              <a href="#thue-xe-co-tai" onclick="filterDriver('16-cho')">Thuê xe 16 chỗ</a>
              <a href="#thue-xe-co-tai" onclick="filterDriver('29-cho')">Thuê xe 29 chỗ</a>
              <a href="#thue-xe-co-tai" onclick="filterDriver('limousine')">Thuê xe Limousine cao cấp</a>
            </div>
          </li>

          <!-- Danh mục 5: Dịch vụ & Tuyến điểm -->
          <li class="has-dropdown">
            <a href="#dich-vu-tuyen-diem" class="nav-item-link" onclick="filterService('all')">
              Dịch vụ &amp; Tuyến điểm <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="dropdown-panel">
              <a href="#dich-vu-tuyen-diem" onclick="filterService('san-bay')">Đưa đón sân bay Đà Nẵng</a>
              <a href="#dich-vu-tuyen-diem" onclick="filterService('hoi-an')">Thuê xe đi Hội An – Cù Lao Chàm</a>
              <a href="#dich-vu-tuyen-diem" onclick="filterService('ba-na')">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
              <a href="#dich-vu-tuyen-diem" onclick="filterService('hue')">Thuê xe đi Huế – Lăng Cô</a>
              <a href="#dich-vu-tuyen-diem" onclick="filterService('cuoi-hoi')">Thuê xe cưới hỏi / Sự kiện</a>
              <a href="#dich-vu-tuyen-diem" onclick="filterService('theo-thang')">Thuê xe theo tháng</a>
            </div>
          </li>

          <li>
            <a href="#bang-gia" class="nav-item-link">Bảng giá</a>
          </li>
          <li>
            <a href="#tin-tuc" class="nav-item-link">Tin tức</a>
          </li>
          <li>
            <a href="#lien-he" class="nav-item-link">Liên hệ</a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục cuộn ngang tiện lợi trên điện thoại (hiển thị ngay dưới header) -->
    <div class="lg:hidden border-b border-slate-200" style="background-color: var(--pv-primary);">
      <div class="pv-container py-1.5 flex items-center gap-1.5 overflow-x-auto no-scrollbar">
        <a href="#trang-chu" class="whitespace-nowrap text-[11px] font-semibold text-white bg-white/15 px-2.5 py-1 rounded">Trang chủ</a>
        <a href="#thue-xe-tu-lai" class="whitespace-nowrap text-[11px] font-semibold text-white/95 hover:bg-white/15 px-2.5 py-1 rounded">Thuê xe tự lái</a>
        <a href="#thue-xe-co-tai" class="whitespace-nowrap text-[11px] font-semibold text-white/95 hover:bg-white/15 px-2.5 py-1 rounded">Xe có tài xế</a>
        <a href="#dich-vu-tuyen-diem" class="whitespace-nowrap text-[11px] font-semibold text-white/95 hover:bg-white/15 px-2.5 py-1 rounded">Dịch vụ &amp; Tuyến điểm</a>
        <a href="#bang-gia" class="whitespace-nowrap text-[11px] font-semibold text-white/95 hover:bg-white/15 px-2.5 py-1 rounded">Bảng giá</a>
        <a href="#tin-tuc" class="whitespace-nowrap text-[11px] font-semibold text-white/95 hover:bg-white/15 px-2.5 py-1 rounded">Tin tức</a>
        <a href="#lien-he" class="whitespace-nowrap text-[11px] font-semibold text-white/95 hover:bg-white/15 px-2.5 py-1 rounded">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ========================================================================
       OFF-CANVAS MENU MOBILE (CHUẨN FLATSOME, PHÂN CẤP DANH MỤC RÕ RÀNG)
       ======================================================================== -->
  <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-slate-900/50 z-[90] hidden" onclick="toggleMobileMenu(false)"></div>
  <aside
    id="mobileDrawer"
    class="fixed top-0 left-0 bottom-0 w-[290px] max-w-[85vw] bg-white z-[95] transform -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl"
    aria-label="Menu di động"
  >
    <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200" style="background-color: var(--pv-primary);">
      <span class="text-sm font-bold text-white uppercase tracking-wide">Danh mục Phước Vân</span>
      <button type="button" onclick="toggleMobileMenu(false)" class="w-8 h-8 rounded-lg bg-white/15 text-white flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto divide-y divide-slate-100 text-sm">
      <a href="#trang-chu" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Trang chủ</a>
      <a href="#gioi-thieu" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Giới thiệu</a>

      <!-- Accordion 1: Thuê xe tự lái -->
      <div>
        <button type="button" onclick="toggleAccordion('accSelfDrive')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
          <span>Thuê xe tự lái</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400"></i>
        </button>
        <div id="accSelfDrive" class="hidden bg-slate-50 px-5 py-2 space-y-2 text-xs font-medium text-slate-600">
          <a href="#thue-xe-tu-lai" onclick="filterSelfDrive('4-cho'); toggleMobileMenu(false)" class="block py-1 hover:text-[#0b3b69]">• Thuê xe 4 chỗ tự lái</a>
          <a href="#thue-xe-tu-lai" onclick="filterSelfDrive('5-cho'); toggleMobileMenu(false)" class="block py-1 hover:text-[#0b3b69]">• Thuê xe 5 chỗ tự lái</a>
          <a href="#thue-xe-tu-lai" onclick="filterSelfDrive('7-cho'); toggleMobileMenu(false)" class="block py-1 hover:text-[#0b3b69]">• Thuê xe 7 chỗ tự lái</a>
          <a href="#thue-xe-tu-lai" onclick="filterSelfDrive('xe-dien'); toggleMobileMenu(false)" class="block py-1 hover:text-[#0b3b69]">• Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
          <a href="#thue-xe-tu-lai" onclick="filterSelfDrive('hop-so'); toggleMobileMenu(false)" class="block py-1 hover:text-[#0b3b69]">• Thuê xe số sàn / Số tự động</a>
        </div>
      </div>

      <!-- Accordion 2: Thuê xe có tài xế -->
      <div>
        <button type="button" onclick="toggleAccordion('accDriver')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
          <span>Thuê xe có tài xế</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400"></i>
        </button>
        <div id="accDriver" class="hidden bg-slate-50 px-5 py-2 space-y-2 text-xs font-medium text-slate-600">
          <a href="#thue-xe-co-tai" onclick="filterDriver('4-cho-tai'); toggleMobileMenu(false)" class="block py-1 hover:text-[#0b3b69]">• Thuê xe 4 chỗ có tài</a>
          <a href="#thue-xe-co-tai" onclick="filterDriver('7-cho-tai'); toggleMobileMenu(false)" class="block py-1 hover:text-[#0b3b69]">• Thuê xe 7 chỗ có tài</a>
          <a href="#thue-xe-co-tai" onclick="filterDriver('16-cho'); toggleMobileMenu(false)" class="block py-1 hover:text-[#0b3b69]">• Thuê xe 16 chỗ</a>
          <a href="#thue-xe-co-tai" onclick="filterDriver('29-cho'); toggleMobileMenu(false)" class="block py-1 hover:text-[#0b3b69]">• Thuê xe 29 chỗ</a>
          <a href="#thue-xe-co-tai" onclick="filterDriver('limousine'); toggleMobileMenu(false)" class="block py-1 hover:text-[#0b3b69]">• Thuê xe Limousine cao cấp</a>
        </div>
      </div>

      <!-- Accordion 3: Dịch vụ & Tuyến điểm -->
      <div>
        <button type="button" onclick="toggleAccordion('accService')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
          <span>Dịch vụ &amp; Tuyến điểm</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400"></i>
        </button>
        <div id="accService" class="hidden bg-slate-50 px-5 py-2 space-y-2 text-xs font-medium text-slate-600">
          <a href="#dich-vu-tuyen-diem" onclick="filterService('san-bay'); toggleMobileMenu(false)" class="block py-1 hover:text-[#0b3b69]">• Đưa đón sân bay Đà Nẵng</a>
          <a href="#dich-vu-tuyen-diem" onclick="filterService('hoi-an'); toggleMobileMenu(false)" class="block py-1 hover:text-[#0b3b69]">• Thuê xe đi Hội An – Cù Lao Chàm</a>
          <a href="#dich-vu-tuyen-diem" onclick="filterService('ba-na'); toggleMobileMenu(false)" class="block py-1 hover:text-[#0b3b69]">• Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
          <a href="#dich-vu-tuyen-diem" onclick="filterService('hue'); toggleMobileMenu(false)" class="block py-1 hover:text-[#0b3b69]">• Thuê xe đi Huế – Lăng Cô</a>
          <a href="#dich-vu-tuyen-diem" onclick="filterService('cuoi-hoi'); toggleMobileMenu(false)" class="block py-1 hover:text-[#0b3b69]">• Thuê xe cưới hỏi / Sự kiện</a>
          <a href="#dich-vu-tuyen-diem" onclick="filterService('theo-thang'); toggleMobileMenu(false)" class="block py-1 hover:text-[#0b3b69]">• Thuê xe theo tháng</a>
        </div>
      </div>

      <a href="#bang-gia" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Bảng giá</a>
      <a href="#tin-tuc" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Tin tức</a>
      <a href="#lien-he" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Liên hệ</a>
    </div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1">
      <div class="font-bold text-slate-800">Xe Du Lịch Phước Vân</div>
      <div><i class="fa-solid fa-phone mr-1.5 text-[#0b3b69]"></i>0908.838.444</div>
      <div><i class="fa-solid fa-location-dot mr-1.5 text-[#0b3b69]"></i>Thôn Trà Đình, Xuân Phú, Đà Nẵng</div>
    </div>
  </aside>

  <!-- ========================================================================
       NỘI DUNG CHÍNH TRANG CHỦ (CẤU TRÚC ĐƠN GIẢN DỄ TÁI TẠO TRÊN UXBUILDER)
       ======================================================================== -->
  <main id="trang-chu" class="pv-container py-3 sm:py-4 space-y-7 sm:space-y-9">

    <!-- ======================================================================
         SECTION 1: 2 BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 DESKTOP | 300x250 MOBILE)
         Ảnh và chữ nằm trọn trong banner, chữ nổi bật và cách xa viền banner
         ====================================================================== -->
    <section aria-label="Banner khuyến mãi và dịch vụ">
      <div id="heroBannerViewport" class="pv-banner-viewport shadow-md">
        <div id="heroBannerTrack" class="pv-banner-track">

          <!-- BANNER 1: Dịch vụ thuê xe tự lái & xe điện VinFast đời mới -->
          <div class="pv-banner-slide">
            <img
              src="https://lh3.googleusercontent.com/d/1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T=w1600"
              data-drive-id="1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T"
              alt="Thuê xe tự lái đời mới Xe Du Lịch Phước Vân Đà Nẵng"
              class="absolute inset-0 w-full h-full object-cover object-center"
              onerror="handleDriveFallback(this, 'XE DU LICH PHUOC VAN')"
            />
            <!-- Lớp phủ tối tương phản cao giúp chữ nổi bật hoàn toàn -->
            <div class="absolute inset-0 bg-gradient-to-r from-[#07223f]/92 via-[#0b3b69]/75 to-[#07223f]/45"></div>

            <div class="pv-banner-safezone">
              <div class="w-full max-w-2xl text-white space-y-2 sm:space-y-4 lg:space-y-5">
                <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-widest text-amber-300">
                  XE DU LỊCH PHƯỚC VÂN • XEDULICHPHUOCVAN.COM
                </p>
                <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight drop-shadow-md">
                  CHO THUÊ XE TỰ LÁI &amp; XE ĐIỆN VINFAST ĐÀ NẴNG
                </h1>
                <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-100 leading-relaxed max-w-xl drop-shadow">
                  Đầy đủ dòng xe 4 – 5 – 7 chỗ đời mới, giao xe tận nơi sân bay &amp; trung tâm. Thủ tục nhanh gọn, giá minh bạch.
                </p>
                <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                  <a
                    href="#thue-xe-tu-lai"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg text-[11px] sm:text-sm lg:text-base font-bold text-white shadow-lg transition"
                    style="background-color: var(--pv-accent);"
                  >
                    <span>Xem đội xe ngay</span>
                    <i class="fa-solid fa-arrow-right text-[10px] sm:text-xs"></i>
                  </a>
                  <a
                    href="#form-bao-gia"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg text-[11px] sm:text-sm lg:text-base font-bold bg-white/15 hover:bg-white/25 text-white border border-white/40 backdrop-blur-sm transition"
                  >
                    <span>Nhận báo giá nhanh</span>
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- BANNER 2: Xe du lịch có tài xế & Đưa đón sân bay, Hội An, Bà Nà, Huế -->
          <div class="pv-banner-slide">
            <img
              src="https://lh3.googleusercontent.com/d/1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG=w1600"
              data-drive-id="1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG"
              alt="Thuê xe có tài xế 4 đến 29 chỗ và Limousine Đà Nẵng"
              class="absolute inset-0 w-full h-full object-cover object-center"
              onerror="handleDriveFallback(this, 'PHUOC VAN TRAVEL')"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#07223f]/92 via-[#0b3b69]/75 to-[#07223f]/45"></div>

            <div class="pv-banner-safezone">
              <div class="w-full max-w-2xl text-white space-y-2 sm:space-y-4 lg:space-y-5">
                <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-widest text-amber-300">
                  BẠN CHỌN HÀNH TRÌNH • CHÚNG TÔI LO TRẢI NGHIỆM
                </p>
                <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight drop-shadow-md">
                  XE CÓ TÀI XẾ 4 – 29 CHỖ &amp; LIMOUSINE CAO CẤP
                </h2>
                <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-100 leading-relaxed max-w-xl drop-shadow">
                  Đưa đón sân bay Đà Nẵng, Hội An, Bà Nà Hills, Huế – Lăng Cô, xe cưới hỏi &amp; hợp đồng tháng. An toàn – Đúng giờ – Tận tâm.
                </p>
                <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                  <a
                    href="#dich-vu-tuyen-diem"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg text-[11px] sm:text-sm lg:text-base font-bold text-white shadow-lg transition"
                    style="background-color: var(--pv-accent);"
                  >
                    <span>Xem tuyến điểm</span>
                    <i class="fa-solid fa-route text-[10px] sm:text-xs"></i>
                  </a>
                  <a
                    href="tel:0908838444"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg text-[11px] sm:text-sm lg:text-base font-bold bg-white/15 hover:bg-white/25 text-white border border-white/40 backdrop-blur-sm transition"
                  >
                    <i class="fa-solid fa-phone text-[10px] sm:text-xs"></i>
                    <span>0908.838.444</span>
                  </a>
                </div>
              </div>
            </div>
          </div>

        </div>

        <!-- Nút chuyển slide trái / phải (nằm sát mép nhẹ, không che chữ) -->
        <button
          type="button"
          onclick="moveSlide(-1)"
          aria-label="Banner trước"
          class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition"
        >
          <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
        </button>
        <button
          type="button"
          onclick="moveSlide(1)"
          aria-label="Banner tiếp theo"
          class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition"
        >
          <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
        </button>

        <!-- Chấm chỉ báo 2 banner -->
        <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToSlide(0)" id="dot-0" aria-label="Banner 1" class="w-6 h-2 rounded-full bg-amber-400 transition-all"></button>
          <button type="button" onclick="goToSlide(1)" id="dot-1" aria-label="Banner 2" class="w-2.5 h-2 rounded-full bg-white/55 hover:bg-white transition-all"></button>
        </div>
      </div>
    </section>

    <!-- KẾT QUẢ TÌM KIẾM (CHỈ HIỆN KHI NGƯỜI DÙNG TÌM KIẾM) -->
    <section id="searchResultSection" class="hidden bg-white border border-slate-200 rounded-xl p-3 sm:p-5">
      <div class="flatsome-section-title">
        <h2 id="searchResultHeading">Kết quả tìm kiếm</h2>
        <button type="button" onclick="clearSearch()" class="text-xs font-semibold text-red-600 hover:underline">
          <i class="fa-solid fa-xmark mr-1"></i>Đóng tìm kiếm
        </button>
      </div>
      <div id="searchResultGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- ======================================================================
         SECTION 2: DANH MỤC THUÊ XE TỰ LÁI (CHUẨN FLATSOME, 2 CỘT TRÊN MOBILE)
         ====================================================================== -->
    <section id="thue-xe-tu-lai" class="scroll-mt-28">
      <div class="flatsome-section-title flex-wrap">
        <h2>Thuê xe tự lái</h2>
        <span class="text-[11px] sm:text-xs text-slate-500">Giao xe tận nơi Đà Nẵng • Xe đời mới sạch sẽ</span>
      </div>

      <!-- Bộ lọc danh mục con gọn gàng -->
      <div id="selfDriveTabs" class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar pb-3">
        <button type="button" data-filter="all" onclick="filterSelfDrive('all')" class="subcat-btn active">Tất cả xe tự lái</button>
        <button type="button" data-filter="4-cho" onclick="filterSelfDrive('4-cho')" class="subcat-btn">Thuê xe 4 chỗ tự lái</button>
        <button type="button" data-filter="5-cho" onclick="filterSelfDrive('5-cho')" class="subcat-btn">Thuê xe 5 chỗ tự lái</button>
        <button type="button" data-filter="7-cho" onclick="filterSelfDrive('7-cho')" class="subcat-btn">Thuê xe 7 chỗ tự lái</button>
        <button type="button" data-filter="xe-dien" onclick="filterSelfDrive('xe-dien')" class="subcat-btn">Thuê xe điện VinFast</button>
        <button type="button" data-filter="hop-so" onclick="filterSelfDrive('hop-so')" class="subcat-btn">Số sàn / Số tự động</button>
      </div>

      <!-- Lưới sản phẩm: 2 cột trên điện thoại, 3 cột tablet, 4 cột máy tính -->
      <div id="selfDriveGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- ======================================================================
         SECTION 3: DANH MỤC THUÊ XE CÓ TÀI XẾ (4 - 7 - 16 - 29 CHỖ & LIMOUSINE)
         ====================================================================== -->
    <section id="thue-xe-co-tai" class="scroll-mt-28">
      <div class="flatsome-section-title flex-wrap">
        <h2>Thuê xe có tài xế</h2>
        <span class="text-[11px] sm:text-xs text-slate-500">Tài xế rành đường, thân thiện, đón đúng giờ</span>
      </div>

      <div id="driverTabs" class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar pb-3">
        <button type="button" data-filter="all" onclick="filterDriver('all')" class="subcat-btn active">Tất cả xe có tài</button>
        <button type="button" data-filter="4-cho-tai" onclick="filterDriver('4-cho-tai')" class="subcat-btn">Xe 4 chỗ có tài</button>
        <button type="button" data-filter="7-cho-tai" onclick="filterDriver('7-cho-tai')" class="subcat-btn">Xe 7 chỗ có tài</button>
        <button type="button" data-filter="16-cho" onclick="filterDriver('16-cho')" class="subcat-btn">Xe 16 chỗ</button>
        <button type="button" data-filter="29-cho" onclick="filterDriver('29-cho')" class="subcat-btn">Xe 29 chỗ</button>
        <button type="button" data-filter="limousine" onclick="filterDriver('limousine')" class="subcat-btn">Xe Limousine cao cấp</button>
      </div>

      <div id="driverGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- ======================================================================
         SECTION 4: DỊCH VỤ & TUYẾN ĐIỂM DU LỊCH MIỀN TRUNG
         ====================================================================== -->
    <section id="dich-vu-tuyen-diem" class="scroll-mt-28">
      <div class="flatsome-section-title flex-wrap">
        <h2>Dịch vụ &amp; Tuyến điểm</h2>
        <span class="text-[11px] sm:text-xs text-slate-500">Trọn gói không phát sinh chi phí</span>
      </div>

      <div id="serviceTabs" class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar pb-3">
        <button type="button" data-filter="all" onclick="filterService('all')" class="subcat-btn active">Tất cả tuyến điểm</button>
        <button type="button" data-filter="san-bay" onclick="filterService('san-bay')" class="subcat-btn">Sân bay Đà Nẵng</button>
        <button type="button" data-filter="hoi-an" onclick="filterService('hoi-an')" class="subcat-btn">Hội An – Cù Lao Chàm</button>
        <button type="button" data-filter="ba-na" onclick="filterService('ba-na')" class="subcat-btn">Bà Nà – Núi Thần Tài</button>
        <button type="button" data-filter="hue" onclick="filterService('hue')" class="subcat-btn">Huế – Lăng Cô</button>
        <button type="button" data-filter="cuoi-hoi" onclick="filterService('cuoi-hoi')" class="subcat-btn">Cưới hỏi / Sự kiện</button>
        <button type="button" data-filter="theo-thang" onclick="filterService('theo-thang')" class="subcat-btn">Thuê xe theo tháng</button>
      </div>

      <div id="serviceGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-3 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- ======================================================================
         SECTION 5: GIỚI THIỆU XE DU LỊCH PHƯỚC VÂN
         ====================================================================== -->
    <section id="gioi-thieu" class="scroll-mt-28 bg-white border border-slate-200 rounded-xl p-4 sm:p-6">
      <div class="flatsome-section-title">
        <h2>Giới thiệu Xe Du Lịch Phước Vân</h2>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
        <div class="lg:col-span-7 space-y-3 text-xs sm:text-sm leading-relaxed text-slate-600">
          <h3 class="text-base sm:text-lg font-bold" style="color: var(--pv-primary);">
            Bạn chọn hành trình – Chúng tôi lo trải nghiệm
          </h3>
          <p>
            <strong>Xe Du Lịch Phước Vân</strong> là đơn vị vận tải uy tín tại Đà Nẵng, chuyên cung cấp dịch vụ cho thuê xe tự lái 4–5–7 chỗ, xe điện VinFast đời mới và xe du lịch có tài xế từ 4 đến 29 chỗ, xe Limousine cao cấp.
          </p>
          <p>
            Với phương châm <strong>“Sạch sẽ – An toàn – Vui vẻ”</strong>, toàn bộ đội xe tại Phước Vân luôn được bảo dưỡng định kỳ, vệ sinh khử mùi kỹ lưỡng trước mỗi chuyến đi. Đội ngũ tài xế bản địa giàu kinh nghiệm, phục vụ tận tâm đưa đón sân bay, ga tàu, tham quan Phố cổ Hội An, Bà Nà Hills, Núi Thần Tài, Cố đô Huế, cưới hỏi và công tác.
          </p>

          <div class="grid grid-cols-3 gap-2.5 pt-2">
            <div class="bg-slate-50 border border-slate-200 rounded-lg p-3 text-center">
              <div class="text-base sm:text-xl font-extrabold" style="color: var(--pv-primary);">100%</div>
              <div class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Xe đời mới sạch đẹp</div>
            </div>
            <div class="bg-slate-50 border border-slate-200 rounded-lg p-3 text-center">
              <div class="text-base sm:text-xl font-extrabold" style="color: var(--pv-accent);">24/7</div>
              <div class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Hỗ trợ đón tiễn đúng giờ</div>
            </div>
            <div class="bg-slate-50 border border-slate-200 rounded-lg p-3 text-center">
              <div class="text-base sm:text-xl font-extrabold" style="color: var(--pv-primary);">0đ</div>
              <div class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Phí ẩn phát sinh</div>
            </div>
          </div>
        </div>

        <div class="lg:col-span-5">
          <div class="rounded-xl overflow-hidden border border-slate-200 shadow-sm aspect-[16/10] bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP=w1000"
              data-drive-id="1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP"
              alt="Đội xe du lịch Phước Vân Đà Nẵng"
              class="w-full h-full object-cover"
              onerror="handleDriveFallback(this, 'XE DU LICH PHUOC VAN')"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         SECTION 6: BẢNG GIÁ THAM KHẢO CHUẨN FLATSOME
         ====================================================================== -->
    <section id="bang-gia" class="scroll-mt-28 bg-white border border-slate-200 rounded-xl p-4 sm:p-6">
      <div class="flatsome-section-title flex-wrap">
        <h2>Bảng giá thuê xe tham khảo</h2>
        <span class="text-[11px] sm:text-xs text-slate-500">Liên hệ 0908.838.444 để nhận ưu đãi theo lịch trình</span>
      </div>

      <div class="overflow-x-auto rounded-lg border border-slate-200">
        <table class="w-full text-left border-collapse text-xs sm:text-sm min-w-[520px]">
          <thead>
            <tr class="text-white" style="background-color: var(--pv-primary);">
              <th class="py-2.5 px-3 font-semibold">Hạng mục / Tuyến dịch vụ</th>
              <th class="py-2.5 px-3 font-semibold">Dòng xe tiêu biểu</th>
              <th class="py-2.5 px-3 font-semibold text-right">Giá niêm yết</th>
              <th class="py-2.5 px-3 font-semibold text-right">Giá ưu đãi</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-200">
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-slate-800">Thuê xe 4 chỗ tự lái (1 ngày)</td>
              <td class="py-2.5 px-3 text-slate-600">Vios, Cerato, Mazda 3, Elantra</td>
              <td class="py-2.5 px-3 text-right text-slate-400 line-through">850.000đ</td>
              <td class="py-2.5 px-3 text-right font-bold" style="color: var(--pv-price);">từ 650.000đ</td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-slate-800">Thuê xe 5 chỗ gầm cao tự lái</td>
              <td class="py-2.5 px-3 text-slate-600">Sonet, Mazda CX-3, CX-5, Peugeot 3008</td>
              <td class="py-2.5 px-3 text-right text-slate-400 line-through">1.050.000đ</td>
              <td class="py-2.5 px-3 text-right font-bold" style="color: var(--pv-price);">từ 800.000đ</td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-slate-800">Thuê xe 7 chỗ tự lái (1 ngày)</td>
              <td class="py-2.5 px-3 text-slate-600">Xpander, Sorento, Sedona, Carnival</td>
              <td class="py-2.5 px-3 text-right text-slate-400 line-through">1.200.000đ</td>
              <td class="py-2.5 px-3 text-right font-bold" style="color: var(--pv-price);">từ 900.000đ</td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-slate-800">Thuê xe điện VinFast tự lái</td>
              <td class="py-2.5 px-3 text-slate-600">VinFast VF5, VF6, VF7, VF8</td>
              <td class="py-2.5 px-3 text-right text-slate-400 line-through">850.000đ</td>
              <td class="py-2.5 px-3 text-right font-bold" style="color: var(--pv-price);">từ 650.000đ</td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-slate-800">Đưa đón sân bay Đà Nẵng (1 chiều)</td>
              <td class="py-2.5 px-3 text-slate-600">Xe 4 chỗ – 7 chỗ – 16 chỗ có tài</td>
              <td class="py-2.5 px-3 text-right text-slate-400 line-through">250.000đ</td>
              <td class="py-2.5 px-3 text-right font-bold" style="color: var(--pv-price);">từ 180.000đ</td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-slate-800">Đà Nẵng ⇄ Hội An / Bà Nà Hills</td>
              <td class="py-2.5 px-3 text-slate-600">Xe 4 chỗ – 7 chỗ – 16 chỗ – 29 chỗ</td>
              <td class="py-2.5 px-3 text-right text-slate-400 line-through">700.000đ</td>
              <td class="py-2.5 px-3 text-right font-bold" style="color: var(--pv-price);">từ 550.000đ</td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-slate-800">Đà Nẵng ⇄ Huế / Lăng Cô (2 chiều)</td>
              <td class="py-2.5 px-3 text-slate-600">Xe 4 – 7 – 16 – 29 chỗ / Limousine</td>
              <td class="py-2.5 px-3 text-right text-slate-400 line-through">1.650.000đ</td>
              <td class="py-2.5 px-3 text-right font-bold" style="color: var(--pv-price);">từ 1.350.000đ</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <!-- ======================================================================
         SECTION 7: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ
         ====================================================================== -->
    <section id="tin-tuc" class="scroll-mt-28">
      <div class="flatsome-section-title flex-wrap">
        <h2>Tin tức &amp; Cẩm nang thuê xe</h2>
        <span class="text-[11px] sm:text-xs text-slate-500">Kinh nghiệm du lịch Đà Nẵng – Hội An – Huế</span>
      </div>

      <div id="blogGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- ======================================================================
         SECTION 8: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
         ====================================================================== -->
    <section id="form-bao-gia" class="scroll-mt-28 bg-white border border-slate-200 rounded-xl p-4 sm:p-6">
      <div class="flatsome-section-title">
        <h2>Gửi yêu cầu &amp; nhận báo giá nhanh</h2>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <div class="lg:col-span-5 space-y-3 text-xs sm:text-sm text-slate-600">
          <div class="p-4 rounded-xl text-white space-y-2" style="background: linear-gradient(135deg, var(--pv-primary), #15528a);">
            <h3 class="text-sm sm:text-base font-bold text-amber-300 uppercase">Hỗ trợ đặt xe 24/7</h3>
            <p class="text-slate-100 leading-relaxed">
              Để lại thông tin lịch trình của quý khách, nhân viên <strong>Xe Du Lịch Phước Vân</strong> sẽ gọi lại tư vấn chọn dòng xe phù hợp và báo giá tốt nhất chỉ trong 5 phút.
            </p>
            <div class="pt-2 space-y-1.5 text-xs sm:text-sm">
              <div><i class="fa-solid fa-phone-volume mr-2 text-amber-300"></i>Hotline / Zalo: <strong>0908.838.444</strong></div>
              <div><i class="fa-solid fa-envelope mr-2 text-amber-300"></i>Email: Phuocvantravel@gmail.com</div>
              <div><i class="fa-solid fa-location-dot mr-2 text-amber-300"></i>Thôn Trà Đình, Xuân Phú, Đà Nẵng</div>
            </div>
          </div>

          <div class="bg-slate-50 border border-slate-200 rounded-xl p-3.5 space-y-1.5 text-xs">
            <div class="font-bold text-slate-800">Cam kết từ Xe Du Lịch Phước Vân:</div>
            <div><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Báo giá trọn gói rõ ràng, không phát sinh chi phí ẩn.</div>
            <div><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Giao nhận xe tận nơi tại Sân bay, khách sạn Đà Nẵng.</div>
            <div><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Hỗ trợ xuất hóa đơn VAT cho khách hàng doanh nghiệp.</div>
          </div>
        </div>

        <form id="quoteForm" onsubmit="handleQuoteSubmit(event)" class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs sm:text-sm">
          <div>
            <label for="qName" class="block font-semibold text-slate-700 mb-1">Họ và tên <span class="text-red-500">*</span></label>
            <input id="qName" type="text" required placeholder="Nhập họ tên quý khách" class="w-full px-3 py-2.5 border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b3b69]" />
          </div>
          <div>
            <label for="qPhone" class="block font-semibold text-slate-700 mb-1">Số điện thoại / Zalo <span class="text-red-500">*</span></label>
            <input id="qPhone" type="tel" required placeholder="VD: 0908.838.444" class="w-full px-3 py-2.5 border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b3b69]" />
          </div>
          <div>
            <label for="qService" class="block font-semibold text-slate-700 mb-1">Dịch vụ / Dòng xe quan tâm</label>
            <select id="qService" class="w-full px-3 py-2.5 border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-[#0b3b69]">
              <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái</option>
              <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái</option>
              <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái</option>
              <option value="Thuê xe điện VinFast (VF5/VF6/VF7/VF8)">Thuê xe điện VinFast (VF5/VF6/VF7/VF8)</option>
              <option value="Thuê xe có tài xế (4-7-16-29 chỗ / Limousine)">Thuê xe có tài xế (4-7-16-29 chỗ / Limousine)</option>
              <option value="Đưa đón sân bay Đà Nẵng">Đưa đón sân bay Đà Nẵng</option>
              <option value="Tour Hội An / Bà Nà Hills / Huế">Tour Hội An / Bà Nà Hills / Huế</option>
              <option value="Thuê xe cưới hỏi / Thuê theo tháng">Thuê xe cưới hỏi / Thuê theo tháng</option>
            </select>
          </div>
          <div>
            <label for="qDate" class="block font-semibold text-slate-700 mb-1">Ngày dự kiến sử dụng</label>
            <input id="qDate" type="date" class="w-full px-3 py-2.5 border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b3b69]" />
          </div>
          <div class="sm:col-span-2">
            <label for="qRoute" class="block font-semibold text-slate-700 mb-1">Điểm đón &amp; Lịch trình dự kiến</label>
            <input id="qRoute" type="text" placeholder="VD: Đón tại sân bay Đà Nẵng đi Hội An, thuê 2 ngày..." class="w-full px-3 py-2.5 border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b3b69]" />
          </div>
          <div class="sm:col-span-2">
            <label for="qNote" class="block font-semibold text-slate-700 mb-1">Ghi chú thêm</label>
            <textarea id="qNote" rows="2" placeholder="Yêu cầu loại hộp số, số lượng hành khách, ghế trẻ em..." class="w-full px-3 py-2 border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b3b69]"></textarea>
          </div>
          <div class="sm:col-span-2 flex flex-wrap items-center gap-3 pt-1">
            <button
              type="submit"
              class="px-5 py-2.5 rounded-lg text-white font-bold text-xs sm:text-sm shadow transition"
              style="background-color: var(--pv-primary);"
            >
              <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
            </button>
            <a
              href="https://zalo.me/0908838444"
              target="_blank"
              rel="noopener noreferrer"
              class="px-4 py-2.5 rounded-lg bg-blue-600 hover:bg-blue-700 text-white font-semibold text-xs sm:text-sm transition"
            >
              <i class="fa-solid fa-comments mr-1.5"></i>Nhắn Zalo trực tiếp
            </a>
          </div>
        </form>
      </div>
    </section>

    <!-- ======================================================================
         SECTION 9: BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK TRÊN TRANG CHỦ
         ====================================================================== -->
    <section id="lien-he" class="scroll-mt-28">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">

        <!-- Cột trái: Bản đồ Google Maps Thôn Trà Đình, Xuân Phú, Đà Nẵng -->
        <div class="lg:col-span-7 bg-white border border-slate-200 rounded-xl p-4 sm:p-5 flex flex-col">
          <div class="flatsome-section-title">
            <h2>Bản đồ chỉ đường Google Maps</h2>
            <a
              href="https://www.google.com/maps/search/?api=1&query=Th%C3%B4n+Tr%C3%A0+%C4%90%C3%ACnh,+Xu%C3%A2n+Ph%C3%BA,+%C4%90%C3%A0+N%E1%BA%B5ng"
              target="_blank"
              rel="noopener noreferrer"
              class="text-xs font-semibold hover:underline shrink-0"
              style="color: var(--pv-primary);"
            >
              Mở Google Maps <i class="fa-solid fa-up-right-from-square ml-1 text-[10px]"></i>
            </a>
          </div>
          <p class="text-xs sm:text-sm text-slate-600 mb-3">
            <i class="fa-solid fa-location-dot mr-1.5 text-red-600"></i>
            <strong>Địa chỉ:</strong> Thôn Trà Đình, Xuân Phú, Đà Nẵng • <strong>Hotline:</strong> 0908.838.444
          </p>
          <div class="w-full flex-1 min-h-[290px] sm:min-h-[340px] rounded-lg overflow-hidden border border-slate-200 bg-slate-100">
            <iframe
              title="Bản đồ Xe Du Lịch Phước Vân - Thôn Trà Đình, Xuân Phú, Đà Nẵng"
              src="https://maps.google.com/maps?q=Th%C3%B4n+Tr%C3%A0+%C4%90%C3%ACnh,+Xu%C3%A2n+Ph%C3%BA,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=14&ie=UTF8&iwloc=&output=embed"
              width="100%"
              height="100%"
              style="border:0; min-height: 320px;"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>

        <!-- Cột phải: Fanpage Facebook Xe Du Lịch Phước Vân -->
        <div class="lg:col-span-5 bg-white border border-slate-200 rounded-xl p-4 sm:p-5 flex flex-col">
          <div class="flatsome-section-title">
            <h2>Fanpage Facebook chính thức</h2>
            <a
              href="https://www.facebook.com/dongphuocvan?locale=vi_VN"
              target="_blank"
              rel="noopener noreferrer"
              class="text-xs font-semibold text-blue-600 hover:underline shrink-0"
            >
              Xem trang <i class="fa-brands fa-facebook ml-1"></i>
            </a>
          </div>

          <!-- Khung nhúng Fanpage Facebook chuẩn -->
          <div class="w-full rounded-lg overflow-hidden border border-slate-200 bg-slate-50 mb-3">
            <iframe
              title="Fanpage Xe Du Lịch Phước Vân"
              src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fdongphuocvan&tabs=timeline&width=500&height=300&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
              width="100%"
              height="300"
              style="border:none; overflow:hidden; display:block;"
              scrolling="no"
              frameborder="0"
              allowfullscreen="true"
              allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
            ></iframe>
          </div>

          <!-- Thẻ liên kết dự phòng hiển thị thông tin Fanpage rõ nét -->
          <div class="mt-auto flex items-center justify-between gap-3 p-3 rounded-lg bg-blue-50 border border-blue-100">
            <div class="flex items-center gap-2.5 min-w-0">
              <img
                src="https://lh3.googleusercontent.com/d/1y5xL0LTygs4iQQibLcLn5Pa0YWfhNXIf=w200"
                data-drive-id="1y5xL0LTygs4iQQibLcLn5Pa0YWfhNXIf"
                alt="Fanpage Xe Du Lịch Phước Vân"
                class="w-10 h-10 rounded-full object-contain bg-white border border-blue-200 p-0.5 shrink-0"
                onerror="handleDriveFallback(this, 'PV')"
              />
              <div class="min-w-0">
                <div class="text-xs sm:text-sm font-bold text-slate-800 truncate">Xe Du Lịch Phước Vân</div>
                <div class="text-[11px] text-slate-500 truncate">facebook.com/dongphuocvan</div>
              </div>
            </div>
            <a
              href="https://www.facebook.com/dongphuocvan?locale=vi_VN"
              target="_blank"
              rel="noopener noreferrer"
              class="shrink-0 px-3 py-1.5 rounded-lg bg-[#1877f2] hover:bg-blue-700 text-white text-xs font-semibold transition"
            >
              <i class="fa-brands fa-facebook-f mr-1"></i>Theo dõi
            </a>
          </div>
        </div>

      </div>
    </section>

  </main>

  <!-- ========================================================================
       FOOTER CHUẨN FLATSOME
       ======================================================================== -->
  <footer class="mt-8 text-slate-200" style="background-color: var(--pv-primary-dark);">
    <div class="pv-container py-8 sm:py-10 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 text-xs sm:text-sm">
      <!-- Cột 1: Thương hiệu & Liên hệ -->
      <div class="space-y-2.5">
        <div class="flex items-center gap-2.5">
          <img
            src="https://lh3.googleusercontent.com/d/1y5xL0LTygs4iQQibLcLn5Pa0YWfhNXIf=w300"
            data-drive-id="1y5xL0LTygs4iQQibLcLn5Pa0YWfhNXIf"
            alt="Logo Xe Du Lịch Phước Vân"
            class="h-10 w-auto object-contain bg-white rounded p-1"
            onerror="handleDriveFallback(this, 'PHƯỚC VÂN')"
          />
          <div>
            <div class="font-extrabold text-white text-sm">XE DU LỊCH PHƯỚC VÂN</div>
            <div class="text-[11px] text-amber-300">xedulichphuocvan.com</div>
          </div>
        </div>
        <p class="text-slate-300 leading-relaxed">
          Đơn vị chuyên cho thuê xe tự lái 4–5–7 chỗ, xe điện VinFast và xe du lịch có tài xế 4–29 chỗ, Limousine uy tín tại Đà Nẵng.
        </p>
        <ul class="space-y-1.5 text-slate-200">
          <li><i class="fa-solid fa-location-dot w-4 text-amber-400"></i> Thôn Trà Đình, Xuân Phú, Đà Nẵng</li>
          <li><i class="fa-solid fa-phone w-4 text-amber-400"></i> Hotline / Zalo: <a href="tel:0908838444" class="font-bold text-white hover:text-amber-300">0908.838.444</a></li>
          <li><i class="fa-solid fa-envelope w-4 text-amber-400"></i> Phuocvantravel@gmail.com</li>
          <li><i class="fa-solid fa-globe w-4 text-amber-400"></i> xedulichphuocvan.com</li>
        </ul>
      </div>

      <!-- Cột 2: Thuê xe tự lái -->
      <div>
        <h3 class="text-white font-bold uppercase text-xs sm:text-sm mb-3 pb-1.5 border-b border-white/15">Thuê xe tự lái</h3>
        <ul class="space-y-2 text-slate-300">
          <li><a href="#thue-xe-tu-lai" onclick="filterSelfDrive('4-cho')" class="hover:text-amber-300 transition">Thuê xe 4 chỗ tự lái</a></li>
          <li><a href="#thue-xe-tu-lai" onclick="filterSelfDrive('5-cho')" class="hover:text-amber-300 transition">Thuê xe 5 chỗ tự lái</a></li>
          <li><a href="#thue-xe-tu-lai" onclick="filterSelfDrive('7-cho')" class="hover:text-amber-300 transition">Thuê xe 7 chỗ tự lái</a></li>
          <li><a href="#thue-xe-tu-lai" onclick="filterSelfDrive('xe-dien')" class="hover:text-amber-300 transition">Thuê xe điện VinFast</a></li>
          <li><a href="#thue-xe-tu-lai" onclick="filterSelfDrive('hop-so')" class="hover:text-amber-300 transition">Thuê xe số sàn / Số tự động</a></li>
        </ul>
      </div>

      <!-- Cột 3: Xe có tài & Tuyến điểm -->
      <div>
        <h3 class="text-white font-bold uppercase text-xs sm:text-sm mb-3 pb-1.5 border-b border-white/15">Xe có tài &amp; Tuyến điểm</h3>
        <ul class="space-y-2 text-slate-300">
          <li><a href="#thue-xe-co-tai" onclick="filterDriver('all')" class="hover:text-amber-300 transition">Thuê xe 4 – 7 – 16 – 29 chỗ</a></li>
          <li><a href="#thue-xe-co-tai" onclick="filterDriver('limousine')" class="hover:text-amber-300 transition">Thuê xe Limousine cao cấp</a></li>
          <li><a href="#dich-vu-tuyen-diem" onclick="filterService('san-bay')" class="hover:text-amber-300 transition">Đưa đón sân bay Đà Nẵng</a></li>
          <li><a href="#dich-vu-tuyen-diem" onclick="filterService('hoi-an')" class="hover:text-amber-300 transition">Thuê xe đi Hội An – Bà Nà – Huế</a></li>
          <li><a href="#dich-vu-tuyen-diem" onclick="filterService('cuoi-hoi')" class="hover:text-amber-300 transition">Thuê xe cưới hỏi &amp; Theo tháng</a></li>
        </ul>
      </div>

      <!-- Cột 4: Thông tin hỗ trợ -->
      <div>
        <h3 class="text-white font-bold uppercase text-xs sm:text-sm mb-3 pb-1.5 border-b border-white/15">Hỗ trợ khách hàng</h3>
        <ul class="space-y-2 text-slate-300">
          <li><a href="#bang-gia" class="hover:text-amber-300 transition">Bảng giá cho thuê xe mới nhất</a></li>
          <li><a href="#form-bao-gia" class="hover:text-amber-300 transition">Gửi yêu cầu báo giá trực tuyến</a></li>
          <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Cẩm nang &amp; Tin tức du lịch</a></li>
          <li><a href="https://www.facebook.com/dongphuocvan?locale=vi_VN" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300 transition">Fanpage Facebook Phước Vân</a></li>
          <li><a href="https://zalo.me/0908838444" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300 transition">Tư vấn qua Zalo 0908.838.444</a></li>
        </ul>
      </div>
    </div>

    <div class="border-t border-white/10 py-3.5 text-center text-[11px] sm:text-xs text-slate-400">
      <div class="pv-container">
        © 2026 <strong>Xe Du Lịch Phước Vân</strong> (xedulichphuocvan.com) – Thôn Trà Đình, Xuân Phú, Đà Nẵng. Hotline: 0908.838.444.
      </div>
    </div>
  </footer>

  <!-- ========================================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH PC & MOBILE)
       ======================================================================== -->
  <div class="floating-contact" aria-label="Liên hệ nhanh">
    <a
      href="https://www.facebook.com/dongphuocvan?locale=vi_VN"
      target="_blank"
      rel="noopener noreferrer"
      class="float-btn float-fb"
      title="Nhắn tin Facebook Xe Du Lịch Phước Vân"
    >
      <i class="fa-brands fa-facebook-f text-base"></i>
      <span class="hidden md:inline">Facebook</span>
    </a>

    <a
      href="https://zalo.me/0908838444"
      target="_blank"
      rel="noopener noreferrer"
      class="float-btn float-zalo"
      title="Chat Zalo 0908.838.444"
    >
      <span class="font-extrabold text-sm tracking-tight">Zalo</span>
      <span class="hidden md:inline font-semibold">0908.838.444</span>
    </a>

    <a
      href="tel:0908838444"
      class="float-btn float-hotline"
      title="Gọi Hotline 0908.838.444"
    >
      <i class="fa-solid fa-phone-volume text-base"></i>
      <span class="hidden sm:inline">0908.838.444</span>
    </a>
  </div>

  <!-- ========================================================================
       OFF-CANVAS GIỎ HÀNG / ĐẶT XE CHUẨN FLATSOME
       ======================================================================== -->
  <div id="cartBackdrop" class="fixed inset-0 bg-slate-900/50 z-[90] hidden" onclick="toggleCartDrawer(false)"></div>
  <aside
    id="cartDrawer"
    class="fixed top-0 right-0 bottom-0 w-[340px] max-w-[92vw] bg-white z-[95] transform translate-x-full transition-transform duration-300 flex flex-col shadow-2xl"
    aria-label="Giỏ xe đã chọn"
  >
    <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200" style="background-color: var(--pv-primary);">
      <h3 class="text-sm font-bold text-white uppercase"><i class="fa-solid fa-cart-shopping mr-2"></i>Danh sách xe đã chọn</h3>
      <button type="button" onclick="toggleCartDrawer(false)" class="w-8 h-8 rounded-lg bg-white/15 text-white flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div id="cartItemsList" class="flex-1 overflow-y-auto p-3 space-y-2.5"></div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-slate-600">Tạm tính:</span>
        <span id="cartTotalText" class="text-base font-extrabold" style="color: var(--pv-price);">0đ</span>
      </div>
      <div class="grid grid-cols-2 gap-2">
        <button
          type="button"
          onclick="checkoutToQuoteForm()"
          class="py-2.5 px-3 rounded-lg text-white text-xs font-bold transition"
          style="background-color: var(--pv-primary);"
        >
          Đặt giữ xe ngay
        </button>
        <a
          href="https://zalo.me/0908838444"
          target="_blank"
          rel="noopener noreferrer"
          class="py-2.5 px-3 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold text-center transition"
        >
          Gửi qua Zalo
        </a>
      </div>
    </div>
  </aside>

  <!-- ========================================================================
       MODAL XEM CHI TIẾT XE / BÀI VIẾT (FLATSOME QUICK VIEW)
       ======================================================================== -->
  <div id="detailModal" class="fixed inset-0 z-[100] hidden items-center justify-center p-3 bg-slate-900/60" onclick="if(event.target===this) closeDetailModal()">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button
        type="button"
        onclick="closeDetailModal()"
        aria-label="Đóng"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center"
      >
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="detailModalContent" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- HỘP THÔNG BÁO TOAST (THAY THẾ HOÀN TOÀN ALERT) -->
  <div
    id="toastBox"
    class="fixed top-20 left-1/2 -translate-x-1/2 z-[110] hidden items-center gap-2 px-4 py-2.5 rounded-lg text-white text-xs sm:text-sm font-semibold shadow-xl"
    style="background-color: var(--pv-primary);"
  >
    <i class="fa-solid fa-circle-check text-amber-300"></i>
    <span id="toastMessage"></span>
  </div>

  <!-- ========================================================================
       JAVASCRIPT: DỮ LIỆU XE THỰC TẾ, SLIDER 3 GIÂY, LỌC DANH MỤC, GIỎ HÀNG
       ======================================================================== -->
  <script>
    /* --------------------------------------------------------------------------
       1. HỖ TRỢ TẢI ẢNH GOOGLE DRIVE ỔN ĐỊNH & FALLBACK AN TOÀN
       -------------------------------------------------------------------------- */
    function getDriveUrl(fileId, width = 900) {
      return `https://lh3.googleusercontent.com/d/${fileId}=w${width}`;
    }

    function handleDriveFallback(imgEl, labelText) {
      const step = Number(imgEl.dataset.fallbackStep || 0);
      const driveId = imgEl.dataset.driveId;
      if (step === 0 && driveId) {
        imgEl.dataset.fallbackStep = '1';
        imgEl.src = `https://drive.google.com/thumbnail?id=${driveId}&sz=w1000`;
      } else if (step === 1) {
        imgEl.dataset.fallbackStep = '2';
        const safeText = encodeURIComponent(labelText || 'Xe Du Lich Phuoc Van');
        imgEl.src = `https://placehold.co/600x450/0b3b69/ffffff?text=${safeText}`;
      }
    }

    function formatVND(amount) {
      return amount.toLocaleString('vi-VN') + 'đ';
    }

    /* --------------------------------------------------------------------------
       2. DANH SÁCH ĐẦY ĐỦ SẢN PHẨM & DỊCH VỤ (ĐÚNG TÊN & ẢNH GOOGLE DRIVE)
       -------------------------------------------------------------------------- */
    const selfDriveProducts = [
      // + Thuê xe 4 chỗ tự lái
      {
        id: 'sd-vios',
        name: 'XE VIOS 2021 AT',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        subcat: '4-cho',
        transmission: 'Số tự động (AT) / Có bản số sàn',
        seats: '4 chỗ (Sedan)',
        fuel: 'Xăng • Tiết kiệm nhiên liệu',
        originalPrice: 800000,
        salePrice: 650000,
        discount: 19,
        unit: '/ngày',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        desc: 'Toyota Vios 2021 số tự động vận hành bền bỉ, điều hòa mát sâu, cốp rộng, phù hợp gia đình đi Đà Nẵng – Hội An – Huế.'
      },
      {
        id: 'sd-cerato',
        name: 'XE KIA CERATO 2020 AT',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        subcat: '4-cho',
        transmission: 'Số tự động (AT)',
        seats: '4 chỗ (Sedan hạng C)',
        fuel: 'Xăng • Camera lùi, màn hình giải trí',
        originalPrice: 900000,
        salePrice: 750000,
        discount: 17,
        unit: '/ngày',
        driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
        desc: 'Kia Cerato 2020 AT thiết kế thể thao trẻ trung, khoang nội thất rộng rãi hạng C, cách âm tốt, lái cực êm.'
      },
      {
        id: 'sd-mazda3',
        name: 'XE MAZDA 3 2019',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        subcat: '4-cho',
        transmission: 'Số tự động (AT)',
        seats: '4 chỗ (Sedan)',
        fuel: 'Xăng SkyActiv • Tiết kiệm',
        originalPrice: 900000,
        salePrice: 750000,
        discount: 17,
        unit: '/ngày',
        driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
        desc: 'Mazda 3 2019 kiểu dáng sang trọng, cảm giác lái đầm chắc, nội thất da cao cấp sạch sẽ.'
      },
      {
        id: 'sd-elantra',
        name: 'XE ELANTRA 2020 AT',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        subcat: '4-cho',
        transmission: 'Số tự động (AT) / Có bản số sàn',
        seats: '4 chỗ (Sedan hạng C)',
        fuel: 'Xăng • Cảm biến áp suất lốp',
        originalPrice: 900000,
        salePrice: 750000,
        discount: 17,
        unit: '/ngày',
        driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
        desc: 'Hyundai Elantra 2020 AT vận hành mạnh mẽ, 3 chế độ lái linh hoạt, nội thất tiện nghi cho mọi chuyến công tác & du lịch.'
      },

      // + Thuê xe 5 chỗ tự lái
      {
        id: 'sd-peugeot3008',
        name: 'XE PEUGEOT 3008 2020',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        subcat: '5-cho',
        transmission: 'Số tự động (AT)',
        seats: '5 chỗ (SUV Châu Âu)',
        fuel: 'Xăng Turbo • Cửa sổ trời Panorama',
        originalPrice: 1200000,
        salePrice: 1000000,
        discount: 17,
        unit: '/ngày',
        driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
        desc: 'Peugeot 3008 2020 phong cách SUV Châu Âu đẳng cấp, khoang lái i-Cockpit hiện đại, gầm cao êm ái trên mọi cung đường.'
      },
      {
        id: 'sd-cx5',
        name: 'XE CX5 2021',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        subcat: '5-cho',
        transmission: 'Số tự động (AT)',
        seats: '5 chỗ (SUV)',
        fuel: 'Xăng • Hệ thống an toàn i-Activsense',
        originalPrice: 1150000,
        salePrice: 950000,
        discount: 17,
        unit: '/ngày',
        driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
        desc: 'Mazda CX-5 2021 gầm cao sang trọng, cốp rộng để nhiều hành lý, rất được khách du lịch Đà Nẵng ưa chuộng.'
      },
      {
        id: 'sd-cx3',
        name: 'XE MAZDA CX-3 2023',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        subcat: '5-cho',
        transmission: 'Số tự động (AT)',
        seats: '5 chỗ (SUV đô thị)',
        fuel: 'Xăng • Đời mới 2023',
        originalPrice: 1000000,
        salePrice: 850000,
        discount: 15,
        unit: '/ngày',
        driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
        desc: 'Mazda CX-3 2023 nhỏ gọn linh hoạt trong phố, gầm cao thoáng tầm nhìn, nội thất mới tinh.'
      },
      {
        id: 'sd-sonet',
        name: 'XE KIA SONET 2023',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        subcat: '5-cho',
        transmission: 'Số tự động (AT)',
        seats: '5 chỗ (SUV cỡ nhỏ)',
        fuel: 'Xăng • Tiết kiệm nhiên liệu',
        originalPrice: 950000,
        salePrice: 800000,
        discount: 16,
        unit: '/ngày',
        driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
        desc: 'Kia Sonet 2023 gầm cao dễ lái, tiện nghi đầy đủ, chi phí hợp lý cho nhóm bạn hoặc gia đình nhỏ.'
      },

      // + Thuê xe 7 chỗ tự lái
      {
        id: 'sd-sedona',
        name: 'XE SEDONA 2019',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        subcat: '7-cho',
        transmission: 'Số tự động (AT)',
        seats: '7 chỗ (MPV cỡ lớn)',
        fuel: 'Dầu / Xăng • Cửa trượt điện tiện lợi',
        originalPrice: 1400000,
        salePrice: 1150000,
        discount: 18,
        unit: '/ngày',
        driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
        desc: 'Kia Sedona 2019 siêu rộng rãi 3 hàng ghế, cửa lùa điện tiện nghi, lý tưởng cho đại gia đình đi du lịch dài ngày.'
      },
      {
        id: 'sd-xpander',
        name: 'XE XPANDER 2022 AT',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        subcat: '7-cho',
        transmission: 'Số tự động (AT) / Có bản số sàn',
        seats: '7 chỗ (MPV)',
        fuel: 'Xăng • Cực kỳ tiết kiệm',
        originalPrice: 1050000,
        salePrice: 880000,
        discount: 16,
        unit: '/ngày',
        driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
        desc: 'Mitsubishi Xpander 2022 AT đời mới, thiết kế hiện đại, gầm cao, điều hòa 2 giàn lạnh mát nhanh.'
      },
      {
        id: 'sd-carnival',
        name: 'XE CARNIVAL 2022',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        subcat: '7-cho',
        transmission: 'Số tự động (AT)',
        seats: '7 chỗ (SUV đô thị cao cấp)',
        fuel: 'Dầu • Nội thất thương gia',
        originalPrice: 1800000,
        salePrice: 1500000,
        discount: 17,
        unit: '/ngày',
        driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
        desc: 'Kia Carnival 2022 đẳng cấp hạng thương gia, ghế ngồi êm ái, không gian hành lý cực lớn, công nghệ an toàn hàng đầu.'
      },
      {
        id: 'sd-sorento',
        name: 'XE KIA SORENTO 2021',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        subcat: '7-cho',
        transmission: 'Số tự động (AT)',
        seats: '7 chỗ (SUV)',
        fuel: 'Dầu • Mạnh mẽ, tiết kiệm',
        originalPrice: 1450000,
        salePrice: 1200000,
        discount: 17,
        unit: '/ngày',
        driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
        desc: 'Kia Sorento 2021 form mới sang trọng, camera 360 độ, vận hành mượt mà trên cả đường đèo và cao tốc.'
      },

      // + Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)
      {
        id: 'sd-vf5',
        name: 'Vinfast VF5',
        categoryLabel: 'Thuê xe điện VinFast',
        subcat: 'xe-dien',
        transmission: 'Số tự động (Xe điện)',
        seats: '5 chỗ (SUV điện đô thị)',
        fuel: 'Điện 100% • Siêu tiết kiệm chi phí',
        originalPrice: 800000,
        salePrice: 650000,
        discount: 19,
        unit: '/ngày',
        driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
        desc: 'VinFast VF5 chạy điện êm ái, không mùi xăng, giao xe đầy pin, mạng lưới trạm sạc phủ khắp Đà Nẵng – Hội An – Huế.'
      },
      {
        id: 'sd-vf6',
        name: 'Vinfast VF6',
        categoryLabel: 'Thuê xe điện VinFast',
        subcat: 'xe-dien',
        transmission: 'Số tự động (Xe điện)',
        seats: '5 chỗ (SUV điện hạng B)',
        fuel: 'Điện 100% • Tầm hoạt động ~400km',
        originalPrice: 1000000,
        salePrice: 850000,
        discount: 15,
        unit: '/ngày',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        desc: 'VinFast VF6 thiết kế hiện đại, màn hình trung tâm lớn, hỗ trợ lái thông minh, trải nghiệm di chuyển xanh đỉnh cao.'
      },
      {
        id: 'sd-vf7',
        name: 'Vinfast VF7',
        categoryLabel: 'Thuê xe điện VinFast',
        subcat: 'xe-dien',
        transmission: 'Số tự động (Xe điện)',
        seats: '5 chỗ (SUV điện hạng C)',
        fuel: 'Điện 100% • Tăng tốc ấn tượng',
        originalPrice: 1300000,
        salePrice: 1100000,
        discount: 15,
        unit: '/ngày',
        driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
        desc: 'VinFast VF7 ngoại hình thể thao nổi bật, khoang nội thất sang trọng rộng rãi. Hỗ trợ đặt thêm VinFast VF8 theo yêu cầu.'
      }
    ];

    const driverProducts = [
      {
        id: 'dr-4cho',
        name: 'Thuê xe 4 chỗ có tài',
        categoryLabel: 'Thuê xe có tài xế',
        subcat: '4-cho-tai',
        transmission: 'Bao gồm tài xế chuyên nghiệp',
        seats: '4 chỗ đời mới',
        fuel: 'Trọn gói xăng dầu & cầu đường',
        originalPrice: 1100000,
        salePrice: 900000,
        discount: 18,
        unit: '/ngày',
        driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
        desc: 'Dịch vụ xe 4 chỗ có tài xế (Vios, Cerato, Mazda 3, Elantra) phục vụ tham quan, công tác, đưa đón tận nơi đúng giờ.'
      },
      {
        id: 'dr-7cho',
        name: 'Thuê xe 7 chỗ có tài',
        categoryLabel: 'Thuê xe có tài xế',
        subcat: '7-cho-tai',
        transmission: 'Bao gồm tài xế chuyên nghiệp',
        seats: '7 chỗ rộng rãi',
        fuel: 'Xpander / Carnival / Sorento',
        originalPrice: 1350000,
        salePrice: 1100000,
        discount: 19,
        unit: '/ngày',
        driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
        desc: 'Xe 7 chỗ đời mới kèm tài xế lịch sự, rành mọi điểm ăn uống và tham quan tại Đà Nẵng, Hội An, Huế.'
      },
      {
        id: 'dr-16cho',
        name: 'Thuê xe 16 chỗ',
        categoryLabel: 'Thuê xe có tài xế',
        subcat: '16-cho',
        transmission: 'Bao gồm tài xế kinh nghiệm',
        seats: '16 chỗ (Ford Transit / Solati)',
        fuel: 'Điều hòa mát sâu, ghế ngả êm',
        originalPrice: 1850000,
        salePrice: 1550000,
        discount: 16,
        unit: '/ngày',
        driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
        desc: 'Xe 16 chỗ sạch sẽ, rộng rãi chuyên chở đoàn gia đình, công ty đi du lịch Bà Nà Hills, Hội An, Huế và đưa đón sân bay.'
      },
      {
        id: 'dr-29cho',
        name: 'Thuê xe 29 chỗ',
        categoryLabel: 'Thuê xe có tài xế',
        subcat: '29-cho',
        transmission: 'Bao gồm tài xế chuyên tuyến',
        seats: '29 chỗ (Thaco / Samco / Universe)',
        fuel: 'Hầm hành lý rộng, âm thanh micro',
        originalPrice: 2800000,
        salePrice: 2400000,
        discount: 14,
        unit: '/ngày',
        driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
        desc: 'Xe du lịch 29 chỗ đời mới phục vụ tour đoàn, hội nghị, team building, đưa rước đám cưới hỏi tại Đà Nẵng – Quảng Nam – Huế.'
      },
      {
        id: 'dr-limousine',
        name: 'Thuê xe Limousine cao cấp',
        categoryLabel: 'Thuê xe có tài xế',
        subcat: 'limousine',
        transmission: 'Tài xế chuẩn VIP',
        seats: '9 – 11 – 16 chỗ Limousine',
        fuel: 'Ghế massage, Wifi, TV, cổng sạc',
        originalPrice: 2900000,
        salePrice: 2450000,
        discount: 16,
        unit: '/ngày',
        driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
        desc: 'Dòng xe Limousine DCar hạng thương gia đẳng cấp dành cho khách VIP, đón tiếp đối tác, đánh golf, nghỉ dưỡng Resort 5 sao.'
      }
    ];

    const serviceProducts = [
      {
        id: 'sv-sanbay',
        name: 'Đưa đón sân bay Đà Nẵng',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        subcat: 'san-bay',
        transmission: 'Có tài xế đón tận sảnh',
        seats: 'Xe 4 – 7 – 16 – 29 chỗ',
        fuel: 'Trọn gói 24/7 kể cả chuyến bay đêm',
        originalPrice: 250000,
        salePrice: 180000,
        discount: 28,
        unit: '/chiều',
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        desc: 'Đội xe luôn túc trực tại Sân bay Quốc tế Đà Nẵng, hỗ trợ đón bảng tên, chờ chuyến bay delay miễn phí, đưa thẳng về khách sạn/Resort.'
      },
      {
        id: 'sv-hoian',
        name: 'Thuê xe đi Hội An – Cù Lao Chàm',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        subcat: 'hoi-an',
        transmission: '1 chiều hoặc 2 chiều trong ngày',
        seats: 'Xe 4 – 7 – 16 – 29 chỗ',
        fuel: 'Đón trả tận khách sạn Đà Nẵng',
        originalPrice: 650000,
        salePrice: 520000,
        discount: 20,
        unit: '/chuyến',
        driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
        desc: 'Tuyến Đà Nẵng – Phố cổ Hội An – Rừng dừa Bảy Mẫu – Cảng Cửa Đại đi Cù Lao Chàm. Tài xế chờ tham quan thoải mái.'
      },
      {
        id: 'sv-bana',
        name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        subcat: 'ba-na',
        transmission: '2 chiều trọn ngày không phát sinh',
        seats: 'Xe 4 – 7 – 16 – 29 chỗ',
        fuel: 'Hỗ trợ đặt vé cáp treo ưu đãi',
        originalPrice: 750000,
        salePrice: 600000,
        discount: 20,
        unit: '/2 chiều',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        desc: 'Xe đời mới đưa đón tận cổng khu du lịch Bà Nà Hills hoặc Công viên suối khoáng nóng Núi Thần Tài, chủ động thời gian vui chơi.'
      },
      {
        id: 'sv-hue',
        name: 'Thuê xe đi Huế – Lăng Cô',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        subcat: 'hue',
        transmission: 'Đi về trong ngày qua đèo Hải Vân',
        seats: 'Xe 4 – 7 – 16 – 29 chỗ / Limousine',
        fuel: 'Dừng check-in Đèo Hải Vân & Lập An',
        originalPrice: 1650000,
        salePrice: 1350000,
        discount: 18,
        unit: '/ngày',
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        desc: 'Hành trình Đà Nẵng – Vịnh Lăng Cô – Đại Nội Huế – Chùa Thiên Mụ – Lăng Khải Định. Xe êm, tài xế nhiệt tình.'
      },
      {
        id: 'sv-cuoihoi',
        name: 'Thuê xe cưới hỏi / Sự kiện',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        subcat: 'cuoi-hoi',
        transmission: 'Xe hoa + xe đưa đón hai họ',
        seats: 'Sedan sang trọng, 7 – 16 – 29 chỗ',
        fuel: 'Hỗ trợ trang trí hoa tươi theo yêu cầu',
        originalPrice: 1500000,
        salePrice: 1200000,
        discount: 20,
        unit: '/gói',
        driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
        desc: 'Cung cấp dàn xe hoa cưới hỏi đẹp đồng bộ, xe đưa rước đoàn nhà trai nhà gái đúng giờ lành, tài xế ăn mặc lịch sự.'
      },
      {
        id: 'sv-theothang',
        name: 'Thuê xe theo tháng',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        subcat: 'theo-thang',
        transmission: 'Tự lái hoặc có tài xế cố định',
        seats: 'Xe 4 – 7 – 16 chỗ / Xe điện VinFast',
        fuel: 'Hợp đồng linh hoạt, xuất VAT đầy đủ',
        originalPrice: 15000000,
        salePrice: 12500000,
        discount: 17,
        unit: '/tháng',
        driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
        desc: 'Giải pháp thuê xe theo tháng tiết kiệm cho doanh nghiệp, chuyên gia nước ngoài, văn phòng dự án làm việc tại Đà Nẵng & Quảng Nam.'
      }
    ];

    const allProducts = [...selfDriveProducts, ...driverProducts, ...serviceProducts];

    /* --------------------------------------------------------------------------
       3. DANH MỤC CÁC BÀI VIẾT TRANG CHỦ
       -------------------------------------------------------------------------- */
    const blogPosts = [
      {
        id: 'post-1',
        title: 'Kinh nghiệm thuê xe tự lái Đà Nẵng tiết kiệm & thủ tục nhanh nhất',
        date: '15/12/2026',
        category: 'Cẩm nang thuê xe',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        excerpt: 'Cần chuẩn bị giấy tờ gì khi thuê xe tự lái? Mẹo kiểm tra xe khi nhận và cách chọn dòng xe 4–7 chỗ phù hợp lịch trình.',
        content: 'Khi thuê xe tự lái tại Xe Du Lịch Phước Vân Đà Nẵng, quý khách chỉ cần CCCD gắn chip và Giấy phép lái xe hạng B1/B2 còn hiệu lực. Chúng tôi hỗ trợ giao xe tận sân bay Đà Nẵng hoặc khách sạn. Trước khi nhận xe, khách hàng cùng nhân viên kiểm tra ngoại thất, mức nhiên liệu và ký biên bản bàn giao minh bạch, không giữ giấy tờ phức tạp.'
      },
      {
        id: 'post-2',
        title: 'Trải nghiệm thuê xe điện VinFast VF5, VF6, VF7 vi vu Hội An – Huế',
        date: '10/12/2026',
        category: 'Xe điện VinFast',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        excerpt: 'Khám phá lý do xe điện VinFast ngày càng được khách du lịch Đà Nẵng yêu thích nhờ chi phí tiết kiệm và vận hành cực êm.',
        content: 'Các dòng xe điện VinFast VF5, VF6, VF7 tại Xe Du Lịch Phước Vân luôn được bàn giao đầy pin. Nhờ hệ thống trạm sạc VinFast phủ dày đặc từ Đà Nẵng đến Hội An, Bà Nà và Huế, quý khách có thể tự tin di chuyển suốt hành trình với chi phí năng lượng tiết kiệm hơn hẳn so với xe xăng truyền thống.'
      },
      {
        id: 'post-3',
        title: 'Gợi ý lịch trình du lịch Đà Nẵng – Bà Nà Hills – Hội An trọn vẹn 1 ngày',
        date: '04/12/2026',
        category: 'Tuyến điểm miền Trung',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        excerpt: 'Sáng check-in Cầu Vàng Bà Nà Hills, chiều tối dạo phố cổ Hội An thả đèn hoa đăng cực thuận tiện với xe riêng có tài xế.',
        content: '07:30 xe Phước Vân đón quý khách tại khách sạn khởi hành đi Bà Nà Hills. 15:30 xe đón chân núi di chuyển thẳng về Phố cổ Hội An thưởng thức Cao Lầu, dạo phố đèn lồng. 20:30 xe đưa đoàn trở về Đà Nẵng an toàn, không phải lo chờ taxi hay nắng mưa.'
      },
      {
        id: 'post-4',
        title: 'Bảng giá dịch vụ đưa đón sân bay Đà Nẵng 24/7 mới nhất tại Phước Vân',
        date: '28/11/2026',
        category: 'Tin tức dịch vụ',
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        excerpt: 'Đặt xe đưa đón sân bay Đà Nẵng chỉ từ 180.000đ, cam kết xe đời mới sạch sẽ, đón đúng giờ kể cả chuyến bay rạng sáng.',
        content: 'Dù chuyến bay của quý khách hạ cánh lúc 1 giờ sáng hay bị delay, đội ngũ tài xế của Xe Du Lịch Phước Vân vẫn luôn theo dõi mã chuyến bay để đón đúng giờ tại sảnh. Giá trọn gói báo trước qua Zalo/Hotline 0908.838.444, không phụ thu bất ngờ.'
      }
    ];

    /* --------------------------------------------------------------------------
       4. HÀM RENDER THẺ SẢN PHẨM CHUẨN FLATSOME (2 CỘT TRÊN ĐIỆN THOẠI)
       -------------------------------------------------------------------------- */
    function renderProductCard(item) {
      const safeName = item.name.replace(/'/g, "\\'");
      return `
        <article class="flatsome-card">
          <!-- % Giảm giá ở góc trái bên trên chuẩn Flatsome -->
          <span class="flatsome-sale-badge">-${item.discount}%</span>

          <!-- Hình ảnh sản phẩm -->
          <div class="flatsome-img-box cursor-pointer" onclick="openProductDetail('${item.id}')">
            <img
              src="${getDriveUrl(item.driveId, 700)}"
              data-drive-id="${item.driveId}"
              alt="${item.name}"
              loading="lazy"
              onerror="handleDriveFallback(this, '${safeName}')"
            />
          </div>

          <!-- Nội dung chữ nhỏ gọn chuẩn Flatsome, không tràn viền hay thiếu chữ -->
          <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
            <div>
              <div class="text-[10px] sm:text-[11px] uppercase tracking-wide text-slate-400 font-medium truncate">
                ${item.categoryLabel}
              </div>
              <h3
                class="flatsome-product-title cursor-pointer hover:text-[#0b3b69] transition"
                onclick="openProductDetail('${item.id}')"
              >
                ${item.name}
              </h3>
            </div>

            <div class="pt-1 space-y-2">
              <!-- Giá gốc gạch ngang & Giá giảm chuẩn Flatsome -->
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 leading-tight">
                <span class="text-[10.5px] sm:text-[11.5px] text-slate-400 line-through">
                  ${formatVND(item.originalPrice)}
                </span>
                <span class="text-[12.5px] sm:text-[14px] font-bold" style="color: var(--pv-price);">
                  ${formatVND(item.salePrice)}<span class="text-[10px] sm:text-[11px] font-normal text-slate-500">${item.unit}</span>
                </span>
              </div>

              <!-- Nút hành động gọn đẹp -->
              <div class="flex items-center gap-1.5">
                <button
                  type="button"
                  onclick="addToCart('${item.id}')"
                  class="flex-1 py-1.5 px-2 rounded text-[11px] sm:text-xs font-semibold text-white transition text-center"
                  style="background-color: var(--pv-primary);"
                >
                  Đặt xe
                </button>
                <button
                  type="button"
                  onclick="openProductDetail('${item.id}')"
                  aria-label="Xem chi tiết ${item.name}"
                  class="py-1.5 px-2 rounded border border-slate-200 hover:border-[#0b3b69] text-slate-600 hover:text-[#0b3b69] text-[11px] sm:text-xs transition"
                >
                  <i class="fa-regular fa-eye"></i>
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    function renderGrid(containerId, items) {
      const el = document.getElementById(containerId);
      if (!el) return;
      if (!items.length) {
        el.innerHTML = `<div class="col-span-full text-center py-8 text-xs sm:text-sm text-slate-500">Không tìm thấy dòng xe phù hợp.</div>`;
        return;
      }
      el.innerHTML = items.map(renderProductCard).join('');
    }

    /* --------------------------------------------------------------------------
       5. BỘ LỌC DANH MỤC CON (TỰ LÁI, CÓ TÀI, DỊCH VỤ)
       -------------------------------------------------------------------------- */
    function setActiveTab(tabsId, filterValue) {
      const wrap = document.getElementById(tabsId);
      if (!wrap) return;
      wrap.querySelectorAll('.subcat-btn').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.filter === filterValue);
      });
    }

    function filterSelfDrive(subcat) {
      setActiveTab('selfDriveTabs', subcat);
      let filtered = selfDriveProducts;
      if (subcat === 'hop-so') {
        // Hiển thị tất cả dòng xe có tùy chọn số tự động AT & số sàn MT
        filtered = selfDriveProducts.filter(p => p.transmission.includes('AT') || p.transmission.includes('số sàn'));
      } else if (subcat !== 'all') {
        filtered = selfDriveProducts.filter(p => p.subcat === subcat);
      }
      renderGrid('selfDriveGrid', filtered);
    }

    function filterDriver(subcat) {
      setActiveTab('driverTabs', subcat);
      const filtered = subcat === 'all'
        ? driverProducts
        : driverProducts.filter(p => p.subcat === subcat);
      renderGrid('driverGrid', filtered);
    }

    function filterService(subcat) {
      setActiveTab('serviceTabs', subcat);
      const filtered = subcat === 'all'
        ? serviceProducts
        : serviceProducts.filter(p => p.subcat === subcat);
      renderGrid('serviceGrid', filtered);
    }

    /* --------------------------------------------------------------------------
       6. RENDER DANH MỤC BÀI VIẾT TRANG CHỦ
       -------------------------------------------------------------------------- */
    function renderBlogPosts() {
      const container = document.getElementById('blogGrid');
      if (!container) return;
      container.innerHTML = blogPosts.map(post => `
        <article class="flatsome-card cursor-pointer" onclick="openBlogDetail('${post.id}')">
          <div class="flatsome-img-box">
            <img
              src="${getDriveUrl(post.driveId, 600)}"
              data-drive-id="${post.driveId}"
              alt="${post.title}"
              loading="lazy"
              onerror="handleDriveFallback(this, 'TIN TUC PHUOC VAN')"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between">
            <div>
              <div class="flex items-center justify-between text-[10px] sm:text-[11px] text-slate-400 mb-1">
                <span class="font-semibold" style="color: var(--pv-primary);">${post.category}</span>
                <span>${post.date}</span>
              </div>
              <h3 class="text-xs sm:text-[13.5px] font-bold text-slate-800 leading-snug hover:text-[#0b3b69] transition">
                ${post.title}
              </h3>
              <p class="hidden sm:block text-xs text-slate-500 mt-1.5 line-clamp-2 leading-relaxed">
                ${post.excerpt}
              </p>
            </div>
            <div class="pt-2 mt-1 text-[11px] sm:text-xs font-semibold" style="color: var(--pv-accent);">
              Đọc chi tiết <i class="fa-solid fa-angle-right ml-0.5"></i>
            </div>
          </div>
        </article>
      `).join('');
    }

    /* --------------------------------------------------------------------------
       7. BANNER SLIDER TỰ TRƯỢT 3 GIÂY (HỖ TRỢ VUỐT CẢM ỨNG TRÊN ĐIỆN THOẠI)
       -------------------------------------------------------------------------- */
    let currentSlide = 0;
    const totalSlides = 2;
    let bannerTimer = null;

    function updateSlideUI() {
      const track = document.getElementById('heroBannerTrack');
      if (track) {
        track.style.transform = `translateX(-${currentSlide * 100}%)`;
      }
      for (let i = 0; i < totalSlides; i++) {
        const dot = document.getElementById(`dot-${i}`);
        if (dot) {
          dot.className = i === currentSlide
            ? 'w-6 h-2 rounded-full bg-amber-400 transition-all'
            : 'w-2.5 h-2 rounded-full bg-white/55 hover:bg-white transition-all';
        }
      }
    }

    function moveSlide(step) {
      currentSlide = (currentSlide + step + totalSlides) % totalSlides;
      updateSlideUI();
      resetBannerTimer();
    }

    function goToSlide(index) {
      currentSlide = index;
      updateSlideUI();
      resetBannerTimer();
    }

    function resetBannerTimer() {
      if (bannerTimer) clearInterval(bannerTimer);
      bannerTimer = setInterval(() => {
        currentSlide = (currentSlide + 1) % totalSlides;
        updateSlideUI();
      }, 3000); // Tự trượt đúng 3 giây
    }

    // Vuốt chuyển banner trên điện thoại
    (function setupBannerTouch() {
      const viewport = document.getElementById('heroBannerViewport');
      if (!viewport) return;
      let startX = 0;
      viewport.addEventListener('touchstart', e => {
        startX = e.changedTouches[0].screenX;
      }, { passive: true });
      viewport.addEventListener('touchend', e => {
        const diff = e.changedTouches[0].screenX - startX;
        if (Math.abs(diff) > 40) {
          moveSlide(diff < 0 ? 1 : -1);
        }
      }, { passive: true });
    })();

    /* --------------------------------------------------------------------------
       8. TÌM KIẾM SẢN PHẨM & DỊCH VỤ
       -------------------------------------------------------------------------- */
    function handleSearchSubmit(e) {
      e.preventDefault();
      const q = document.getElementById('searchInput').value.trim().toLowerCase();
      const resultSec = document.getElementById('searchResultSection');
      const heading = document.getElementById('searchResultHeading');

      if (!q) {
        clearSearch();
        return;
      }

      const matches = allProducts.filter(p =>
        p.name.toLowerCase().includes(q) ||
        p.categoryLabel.toLowerCase().includes(q) ||
        p.desc.toLowerCase().includes(q)
      );

      heading.textContent = `Kết quả tìm kiếm cho "${q}" (${matches.length})`;
      renderGrid('searchResultGrid', matches);
      resultSec.classList.remove('hidden');
      resultSec.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    function clearSearch() {
      document.getElementById('searchInput').value = '';
      document.getElementById('searchResultSection').classList.add('hidden');
    }

    /* --------------------------------------------------------------------------
       9. GIỎ HÀNG / DANH SÁCH XE ĐẶT THUÊ (OFF-CANVAS FLATSOME)
       -------------------------------------------------------------------------- */
    let cart = [];

    function addToCart(productId) {
      const item = allProducts.find(p => p.id === productId);
      if (!item) return;
      const existing = cart.find(c => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...item, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${item.name}" vào giỏ đặt xe!`);
    }

    function updateCartQty(productId, delta) {
      const idx = cart.findIndex(c => c.id === productId);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const totalItems = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalPrice = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

      document.getElementById('cartCountBadge').textContent = totalItems;
      document.getElementById('cartTotalText').textContent = formatVND(totalPrice);

      const listEl = document.getElementById('cartItemsList');
      if (!cart.length) {
        listEl.innerHTML = `
          <div class="text-center py-10 text-xs sm:text-sm text-slate-400 space-y-2">
            <i class="fa-solid fa-car-side text-3xl text-slate-300"></i>
            <p>Chưa có xe nào trong danh sách chọn.</p>
          </div>
        `;
        return;
      }

      listEl.innerHTML = cart.map(item => `
        <div class="flex gap-2.5 p-2.5 rounded-lg border border-slate-200 bg-white">
          <img
            src="${getDriveUrl(item.driveId, 240)}"
            data-drive-id="${item.driveId}"
            alt="${item.name}"
            class="w-16 h-12 rounded object-cover shrink-0 bg-slate-100"
            onerror="handleDriveFallback(this, 'XE')"
          />
          <div class="flex-1 min-w-0">
            <div class="text-xs font-bold text-slate-800 truncate">${item.name}</div>
            <div class="text-xs font-bold mt-0.5" style="color: var(--pv-price);">${formatVND(item.salePrice)}${item.unit}</div>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
              <span class="text-xs font-semibold">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function toggleCartDrawer(open) {
      const drawer = document.getElementById('cartDrawer');
      const backdrop = document.getElementById('cartBackdrop');
      if (open) {
        backdrop.classList.remove('hidden');
        drawer.classList.remove('translate-x-full');
      } else {
        backdrop.classList.add('hidden');
        drawer.classList.add('translate-x-full');
      }
    }

    function checkoutToQuoteForm() {
      if (cart.length) {
        const summary = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
        document.getElementById('qNote').value = `Danh sách xe đặt thuê: ${summary}`;
      }
      toggleCartDrawer(false);
      document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
      showToast('Đã điền danh sách xe vào form đặt lịch bên dưới!');
    }

    /* --------------------------------------------------------------------------
       10. MODAL XEM CHI TIẾT XE & BÀI VIẾT
       -------------------------------------------------------------------------- */
    function openProductDetail(productId) {
      const item = allProducts.find(p => p.id === productId);
      if (!item) return;

      const html = `
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 items-start">
          <div class="relative rounded-lg overflow-hidden border border-slate-200 bg-slate-100 aspect-[4/3]">
            <span class="flatsome-sale-badge">-${item.discount}%</span>
            <img
              src="${getDriveUrl(item.driveId, 900)}"
              data-drive-id="${item.driveId}"
              alt="${item.name}"
              class="w-full h-full object-cover"
              onerror="handleDriveFallback(this, '${item.name.replace(/'/g, "\\'")}')"
            />
          </div>
          <div class="space-y-3">
            <div>
              <div class="text-[11px] uppercase font-semibold text-slate-400">${item.categoryLabel}</div>
              <h3 class="text-base sm:text-lg font-extrabold text-slate-900 mt-0.5">${item.name}</h3>
            </div>
            <div class="flex items-baseline gap-2">
              <span class="text-sm text-slate-400 line-through">${formatVND(item.originalPrice)}</span>
              <span class="text-xl font-extrabold" style="color: var(--pv-price);">${formatVND(item.salePrice)}<span class="text-xs font-normal text-slate-500">${item.unit}</span></span>
            </div>
            <ul class="text-xs sm:text-sm text-slate-600 space-y-1.5 border-y border-slate-100 py-2.5">
              <li><i class="fa-solid fa-users w-5 text-[#0b3b69]"></i><strong>Loại xe:</strong> ${item.seats}</li>
              <li><i class="fa-solid fa-gears w-5 text-[#0b3b69]"></i><strong>Vận hành:</strong> ${item.transmission}</li>
              <li><i class="fa-solid fa-gas-pump w-5 text-[#0b3b69]"></i><strong>Tiện ích:</strong> ${item.fuel}</li>
            </ul>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${item.desc}</p>
            <div class="grid grid-cols-2 gap-2 pt-1">
              <button
                type="button"
                onclick="addToCart('${item.id}'); closeDetailModal();"
                class="py-2.5 px-3 rounded-lg text-white text-xs sm:text-sm font-bold transition"
                style="background-color: var(--pv-primary);"
              >
                <i class="fa-solid fa-cart-plus mr-1"></i>Thêm vào giỏ
              </button>
              <a
                href="tel:0908838444"
                class="py-2.5 px-3 rounded-lg text-white text-xs sm:text-sm font-bold text-center transition"
                style="background-color: var(--pv-accent);"
              >
                <i class="fa-solid fa-phone mr-1"></i>0908.838.444
              </a>
            </div>
          </div>
        </div>
      `;
      document.getElementById('detailModalContent').innerHTML = html;
      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openBlogDetail(postId) {
      const post = blogPosts.find(p => p.id === postId);
      if (!post) return;
      const html = `
        <div class="space-y-3">
          <div class="text-xs font-semibold" style="color: var(--pv-primary);">${post.category} • ${post.date}</div>
          <h3 class="text-lg sm:text-xl font-extrabold text-slate-900 leading-snug">${post.title}</h3>
          <div class="rounded-lg overflow-hidden border border-slate-200 aspect-[16/9] bg-slate-100">
            <img
              src="${getDriveUrl(post.driveId, 900)}"
              data-drive-id="${post.driveId}"
              alt="${post.title}"
              class="w-full h-full object-cover"
              onerror="handleDriveFallback(this, 'XE DU LICH PHUOC VAN')"
            />
          </div>
          <p class="text-sm text-slate-700 leading-relaxed">${post.content}</p>
          <div class="pt-2 flex flex-wrap gap-2">
            <a href="tel:0908838444" class="px-4 py-2 rounded-lg text-white text-xs sm:text-sm font-bold" style="background-color: var(--pv-primary);">
              <i class="fa-solid fa-phone mr-1.5"></i>Gọi tư vấn: 0908.838.444
            </a>
            <a href="#form-bao-gia" onclick="closeDetailModal()" class="px-4 py-2 rounded-lg text-white text-xs sm:text-sm font-bold" style="background-color: var(--pv-accent);">
              Nhận báo giá ngay
            </a>
          </div>
        </div>
      `;
      document.getElementById('detailModalContent').innerHTML = html;
      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* --------------------------------------------------------------------------
       11. MENU MOBILE, FORM BÁO GIÁ & THÔNG BÁO TOAST
       -------------------------------------------------------------------------- */
    document.getElementById('mobileMenuBtn').addEventListener('click', () => toggleMobileMenu(true));

    function toggleMobileMenu(open) {
      const drawer = document.getElementById('mobileDrawer');
      const backdrop = document.getElementById('mobileDrawerBackdrop');
      if (open) {
        backdrop.classList.remove('hidden');
        drawer.classList.remove('-translate-x-full');
      } else {
        backdrop.classList.add('hidden');
        drawer.classList.add('-translate-x-full');
      }
    }

    function toggleAccordion(id) {
      const el = document.getElementById(id);
      if (el) el.classList.toggle('hidden');
    }

    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('qName').value.trim();
      const phone = document.getElementById('qPhone').value.trim();
      if (!name || !phone) return;
      showToast(`Cảm ơn ${name}! Phước Vân đã nhận yêu cầu và sẽ liên hệ SĐT ${phone} ngay.`);
      document.getElementById('quoteForm').reset();
    }

    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toastBox');
      document.getElementById('toastMessage').textContent = msg;
      box.classList.remove('hidden');
      box.classList.add('flex');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
        box.classList.remove('flex');
      }, 3600);
    }

    /* --------------------------------------------------------------------------
       12. KHỞI TẠO TRANG KHI TẢI XONG
       -------------------------------------------------------------------------- */
    window.addEventListener('DOMContentLoaded', () => {
      filterSelfDrive('all');
      filterDriver('all');
      filterService('all');
      renderBlogPosts();
      updateCartUI();
      updateSlideUI();
      resetBannerTimer();
    });
  </script>
</body>
</html>

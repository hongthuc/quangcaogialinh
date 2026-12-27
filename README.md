<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Quảng Cáo Gia Linh Đà Nẵng - Thiết Kế &amp; Thi Công Bảng Hiệu Chuyên Nghiệp | quangcaogialinh.com</title>
    <meta name="description" content="Quảng Cáo Gia Linh chuyên thiết kế, gia công và thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn LED, mặt dựng Alu tại Đà Nẵng. Hotline: 0966.876.443 - 223/84 Ông Ích Khiêm, Hải Châu, Đà Nẵng.">

    <!-- Ảnh thumbnail khi chia sẻ link trang web (sử dụng ảnh logo Quảng Cáo Gia Linh) -->
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1zlIdBrXDqOnnE7RLUcQh60vXh2spebOS&sz=w500">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://quangcaogialinh.com/">
    <meta property="og:site_name" content="Quảng Cáo Gia Linh">
    <meta property="og:title" content="Quảng Cáo Gia Linh - Thi Công Bảng Hiệu Quảng Cáo Uy Tín Đà Nẵng">
    <meta property="og:description" content="Chuyên bảng hiệu chữ nổi Mica, Inox, hộp đèn, đèn LED, mặt dựng Alu, vách CNC. Hotline: 0966.876.443 - 223/84 Ông Ích Khiêm, Hải Châu, Đà Nẵng.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1zlIdBrXDqOnnE7RLUcQh60vXh2spebOS&sz=w1000">
    <meta property="og:image:width" content="1000">
    <meta property="og:image:height" content="1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Quảng Cáo Gia Linh - quangcaogialinh.com">
    <meta name="twitter:description" content="Thiết kế &amp; Thi công bảng hiệu quảng cáo chuyên nghiệp tại Đà Nẵng - 0966.876.443">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1zlIdBrXDqOnnE7RLUcQh60vXh2spebOS&sz=w1000">

    <!-- Font Inter chuẩn giao diện hiện đại & Flatsome -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <style>
        /* ==========================================================================
           BIẾN MÀU THƯƠNG HIỆU THEO LOGO QUẢNG CÁO GIA LINH (DỄ CHỈNH TRONG FLATSOME)
           ========================================================================== */
        :root {
            --gl-primary: #C81E2B;       /* Đỏ thương hiệu nổi bật */
            --gl-primary-dark: #9E141F;  /* Đỏ đậm khi hover */
            --gl-navy: #0F2744;          /* Xanh Navy đậm sang trọng */
            --gl-navy-light: #1B3B63;    /* Xanh Navy trung tính */
            --gl-gold: #F59E0B;          /* Vàng ánh kim tạo điểm nhấn */
            --gl-bg: #F6F7F9;            /* Nền xám nhạt chuẩn Flatsome */
            --gl-text: #222222;          /* Màu chữ chính */
            --gl-muted: #666666;         /* Màu chữ phụ */
            --gl-border: #E5E7EB;        /* Viền mảnh gọn gàng */
        }

        /* Chống tràn viền ngang và lệch trang trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
            overflow-x: hidden;
            width: 100%;
            max-width: 100%;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: #FFFFFF;
            color: var(--gl-text);
            margin: 0;
            padding: 0;
            overflow-x: hidden;
            width: 100%;
            max-width: 100%;
            -webkit-font-smoothing: antialiased;
        }

        /* Chiều ngang giao diện trên máy tính = 98% màn hình, căn giữa chuẩn */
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
                padding-left: 10px;
                padding-right: 10px;
            }
        }

        /* ==========================================================================
           HEADER & NAVIGATION CHUẨN FLATSOME (2 HÀNG)
           ========================================================================== */
        .nav-link-item {
            white-space: nowrap;
            font-size: 12px;
            font-weight: 700;
            letter-spacing: 0.01em;
            color: #FFFFFF;
            padding: 10px 10px;
            display: inline-flex;
            align-items: center;
            gap: 4px;
            transition: background-color 0.2s ease, color 0.2s ease;
            border-radius: 4px;
        }

        @media (min-width: 1280px) {
            .nav-link-item {
                font-size: 13px;
                padding: 11px 14px;
            }
        }

        .nav-link-item:hover,
        .nav-link-item.active {
            background-color: var(--gl-primary);
            color: #FFFFFF;
        }

        /* Dropdown menu chuẩn Flatsome */
        .has-dropdown {
            position: relative;
        }

        .dropdown-panel {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 265px;
            background: #FFFFFF;
            border: 1px solid var(--gl-border);
            border-top: 3px solid var(--gl-primary);
            border-radius: 0 0 8px 8px;
            box-shadow: 0 12px 28px rgba(15, 39, 68, 0.14);
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
            z-index: 60;
            padding: 6px 0;
        }

        .has-dropdown:hover .dropdown-panel {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        .dropdown-panel a {
            display: block;
            padding: 9px 16px;
            font-size: 13px;
            font-weight: 500;
            color: #333333;
            white-space: nowrap;
            transition: all 0.15s ease;
        }

        .dropdown-panel a:hover {
            background-color: #FEF2F2;
            color: var(--gl-primary);
            padding-left: 20px;
        }

        /* ==========================================================================
           BANNER SLIDER TỰ TRƯỢT 3 GIÂY (PC: 1920x1000 | MOBILE: 300x250)
           ========================================================================== */
        .hero-slider-wrapper {
            position: relative;
            width: 100%;
            overflow: hidden;
            border-radius: 8px;
            background-color: var(--gl-navy);
            /* Tỷ lệ chuẩn 300x250 trên điện thoại */
            aspect-ratio: 300 / 250;
        }

        @media (min-width: 768px) {
            .hero-slider-wrapper {
                /* Tỷ lệ chuẩn 1920x1000 trên máy tính */
                aspect-ratio: 1920 / 1000;
                border-radius: 10px;
            }
        }

        .hero-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        .hero-slide {
            flex: 0 0 100%;
            width: 100%;
            height: 100%;
            position: relative;
            overflow: hidden;
        }

        /* ==========================================================================
           TIÊU ĐỀ MỤC & CARD SẢN PHẨM CHUẨN FLATSOME
           ========================================================================== */
        .flatsome-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #E5E7EB;
            padding-bottom: 10px;
            margin-bottom: 18px;
            gap: 10px;
        }

        .flatsome-section-title h2 {
            position: relative;
            font-size: 15px;
            font-weight: 800;
            text-transform: uppercase;
            color: var(--gl-navy);
            margin: 0;
            padding-bottom: 10px;
            margin-bottom: -12px;
            border-bottom: 2px solid var(--gl-primary);
            line-height: 1.3;
        }

        @media (min-width: 768px) {
            .flatsome-section-title h2 {
                font-size: 18px;
            }
        }

        /* Thẻ sản phẩm Flatsome */
        .product-card {
            background: #FFFFFF;
            border: 1px solid #EAECEF;
            border-radius: 8px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
            position: relative;
            height: 100%;
        }

        .product-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 24px rgba(15, 39, 68, 0.1);
            border-color: #D1D5DB;
        }

        .product-thumb-box {
            position: relative;
            width: 100%;
            aspect-ratio: 4 / 3;
            overflow: hidden;
            background-color: #F3F4F6;
        }

        .product-thumb-box img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.4s ease;
        }

        .product-card:hover .product-thumb-box img {
            transform: scale(1.06);
        }

        /* Badge % giảm giá chuẩn Flatsome nằm góc trái bên trên */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            width: 40px;
            height: 40px;
            border-radius: 9999px;
            background-color: var(--gl-primary);
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 3px 8px rgba(200, 30, 43, 0.35);
            letter-spacing: -0.02em;
        }

        @media (min-width: 768px) {
            .flatsome-sale-badge {
                top: 10px;
                left: 10px;
                width: 44px;
                height: 44px;
                font-size: 12px;
            }
        }

        /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn, không cắt mất chữ */
        .flatsome-product-title {
            font-size: 12.5px;
            line-height: 1.4;
            font-weight: 600;
            color: #1F2937;
            word-break: break-word;
            overflow-wrap: anywhere;
            margin-bottom: 6px;
        }

        @media (min-width: 768px) {
            .flatsome-product-title {
                font-size: 13.5px;
            }
        }

        .product-card:hover .flatsome-product-title {
            color: var(--gl-primary);
        }

        /* Nút liên hệ nổi (Zalo, Facebook, Hotline) */
        .floating-contact-wrap {
            position: fixed;
            right: 12px;
            bottom: 16px;
            z-index: 80;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        @media (min-width: 768px) {
            .floating-contact-wrap {
                right: 18px;
                bottom: 24px;
                gap: 12px;
            }
        }

        .float-btn {
            display: flex;
            align-items: center;
            gap: 8px;
            border-radius: 9999px;
            color: #FFFFFF;
            font-weight: 700;
            font-size: 13px;
            padding: 10px;
            box-shadow: 0 6px 18px rgba(0, 0, 0, 0.2);
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            text-decoration: none;
        }

        @media (min-width: 768px) {
            .float-btn {
                padding: 10px 16px 10px 12px;
            }
        }

        .float-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 8px 22px rgba(0, 0, 0, 0.28);
        }

        .float-btn-label {
            display: none;
            white-space: nowrap;
        }

        @media (min-width: 768px) {
            .float-btn-label {
                display: inline;
            }
        }

        @keyframes ringPulse {
            0% { box-shadow: 0 0 0 0 rgba(200, 30, 43, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(200, 30, 43, 0); }
            100% { box-shadow: 0 0 0 0 rgba(200, 30, 43, 0); }
        }

        .pulse-hotline {
            animation: ringPulse 2s infinite;
        }

        /* Ẩn thanh cuộn cho dải danh mục mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-white text-gray-800">

    <!-- ======================================================================
         HEADER CHUẨN FLATSOME: HÀNG TRÊN (LOGO, TÌM KIẾM, GIỎ HÀNG - KHÔNG NÚT GỌI)
         HÀNG DƯỚI: DANH MỤC 1 HÀNG GỌN ĐẸP
         ====================================================================== -->
    <header id="site-header" class="sticky top-0 z-50 bg-white shadow-sm w-full">

        <!-- HÀNG TRÊN: LOGO GỌN NHỎ + TÌM KIẾM + GIỎ HÀNG -->
        <div class="border-b border-gray-100 bg-white">
            <div class="site-container py-2.5 md:py-3">
                <div class="flex items-center justify-between gap-2 md:gap-6">

                    <!-- Nút Menu Mobile -->
                    <button id="mobile-menu-open" type="button" aria-label="Mở danh mục"
                        class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-gray-200 text-gray-700 hover:bg-gray-50 flex-shrink-0">
                        <i class="fa-solid fa-bars text-lg"></i>
                    </button>

                    <!-- Logo Quảng Cáo Gia Linh (Chỉnh gọn nhỏ lại) -->
                    <a href="#trang-chu" class="flex items-center gap-2.5 flex-shrink-0 min-w-0">
                        <img
                            src="https://drive.google.com/thumbnail?id=1zlIdBrXDqOnnE7RLUcQh60vXh2spebOS&sz=w400"
                            data-drive-id="1zlIdBrXDqOnnE7RLUcQh60vXh2spebOS"
                            alt="Logo Quảng Cáo Gia Linh"
                            class="h-9 sm:h-10 md:h-11 w-auto max-w-[130px] object-contain rounded"
                            onerror="handleDriveImageError(this, 'GIA LINH')"
                        >
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-sm md:text-base font-extrabold tracking-tight" style="color: var(--gl-navy);">QUẢNG CÁO GIA LINH</span>
                            <span class="text-[11px] font-medium text-gray-500">quangcaogialinh.com</span>
                        </div>
                    </a>

                    <!-- Thanh Tìm Kiếm (Giữa - chuẩn Flatsome) -->
                    <div class="flex-1 max-w-xl mx-1 md:mx-4">
                        <form id="search-form" class="relative w-full flex items-center" onsubmit="handleSearchSubmit(event)">
                            <input
                                id="search-input"
                                type="text"
                                placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn, Alu..."
                                class="w-full h-9 md:h-10 pl-3.5 pr-10 text-xs md:text-sm bg-gray-50 border border-gray-300 rounded-full focus:outline-none focus:bg-white focus:border-[#C81E2B] transition"
                            >
                            <button type="submit" aria-label="Tìm kiếm"
                                class="absolute right-1 top-1/2 -translate-y-1/2 w-8 h-8 rounded-full flex items-center justify-center text-white transition"
                                style="background-color: var(--gl-primary);">
                                <i class="fa-solid fa-magnifying-glass text-xs"></i>
                            </button>
                        </form>
                    </div>

                    <!-- Nút Giỏ Hàng (Báo giá) - KHÔNG đặt nút Gọi ngay để tránh tràn viền -->
                    <button id="cart-open-btn" type="button" onclick="openCartModal()"
                        class="flex items-center gap-2 px-3 py-2 rounded-full border border-gray-200 hover:border-[#C81E2B] bg-gray-50 hover:bg-red-50 transition flex-shrink-0">
                        <span class="relative inline-flex items-center justify-center">
                            <i class="fa-solid fa-cart-shopping text-base md:text-lg" style="color: var(--gl-navy);"></i>
                            <span id="cart-count-badge"
                                class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full text-[10px] font-bold text-white flex items-center justify-center"
                                style="background-color: var(--gl-primary);">0</span>
                        </span>
                        <span class="hidden md:inline text-xs font-bold uppercase tracking-tight" style="color: var(--gl-navy);">Giỏ hàng</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- HÀNG DƯỚI: THANH DANH MỤC TRÊN MÁY TÍNH (VIẾT LIỀN 1 HÀNG, CHỮ NHỎ GỌN, KHÔNG XUỐNG DÒNG TÊN) -->
        <nav aria-label="Danh mục chính" class="hidden lg:block w-full" style="background-color: var(--gl-navy);">
            <div class="site-container">
                <ul class="flex flex-wrap items-center justify-center gap-x-1 xl:gap-x-3 py-1 m-0 list-none">
                    <li>
                        <a href="#trang-chu" class="nav-link-item active">TRANG CHỦ</a>
                    </li>
                    <li>
                        <a href="#gioi-thieu" class="nav-link-item">GIỚI THIỆU</a>
                    </li>
                    <!-- Dropdown Dịch vụ / Loại bảng hiệu -->
                    <li class="has-dropdown">
                        <a href="#dich-vu" class="nav-link-item">
                            <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="dropdown-panel">
                            <a href="#cat-chu-noi"><i class="fa-solid fa-angle-right mr-2 text-xs text-red-600"></i>Bảng hiệu chữ nổi</a>
                            <a href="#cat-hop-den"><i class="fa-solid fa-angle-right mr-2 text-xs text-red-600"></i>Bảng hiệu hộp đèn</a>
                            <a href="#cat-led"><i class="fa-solid fa-angle-right mr-2 text-xs text-red-600"></i>Bảng hiệu đèn LED &amp; Điện tử</a>
                            <a href="#cat-mat-dung"><i class="fa-solid fa-angle-right mr-2 text-xs text-red-600"></i>Mặt dựng &amp; Trang trí nội ngoại thất</a>
                            <a href="#cat-nganh-nghe"><i class="fa-solid fa-angle-right mr-2 text-xs text-red-600"></i>Dịch vụ theo ngành nghề</a>
                        </div>
                    </li>
                    <!-- Dropdown Dự án đã làm -->
                    <li class="has-dropdown">
                        <a href="#du-an" class="nav-link-item">
                            <span>DỰ ÁN ĐÃ LÀM</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="dropdown-panel">
                            <a href="#du-an" onclick="filterProjectHighlight('Quán sữa chua cô Tây')"><i class="fa-solid fa-angle-right mr-2 text-xs text-red-600"></i>Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                            <a href="#du-an" onclick="filterProjectHighlight('văn phòng bảo hiểm nhân thọ Hàn Quốc')"><i class="fa-solid fa-angle-right mr-2 text-xs text-red-600"></i>Hộp đèn / LED vẫy</a>
                            <a href="#du-an" onclick="filterProjectHighlight('Backdrop Quầy Lễ Tân')"><i class="fa-solid fa-angle-right mr-2 text-xs text-red-600"></i>Backdrop lễ tân / Văn phòng</a>
                            <a href="#du-an" onclick="filterProjectHighlight('Chữ nổi nghệ thuật')"><i class="fa-solid fa-angle-right mr-2 text-xs text-red-600"></i>Chữ nổi nghệ thuật / Neon Sign</a>
                        </div>
                    </li>
                    <li>
                        <a href="#bang-gia" class="nav-link-item">BẢNG GIÁ</a>
                    </li>
                    <li>
                        <a href="#tin-tuc" class="nav-link-item">TIN TỨC</a>
                    </li>
                    <li>
                        <a href="#lien-he" class="nav-link-item">LIÊN HỆ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- DẢI DANH MỤC NHANH TRÊN ĐIỆN THOẠI (GỌN ĐẸP, KHÔNG TRÀN VIỀN) -->
        <div class="lg:hidden w-full border-b border-gray-200" style="background-color: var(--gl-navy);">
            <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-3 py-2">
                <a href="#trang-chu" class="whitespace-nowrap text-[11px] font-bold text-white px-2.5 py-1 rounded bg-[#C81E2B]">TRANG CHỦ</a>
                <a href="#cat-chu-noi" class="whitespace-nowrap text-[11px] font-semibold text-white/95 px-2.5 py-1 rounded bg-white/10">CHỮ NỔI</a>
                <a href="#cat-hop-den" class="whitespace-nowrap text-[11px] font-semibold text-white/95 px-2.5 py-1 rounded bg-white/10">HỘP ĐÈN</a>
                <a href="#cat-led" class="whitespace-nowrap text-[11px] font-semibold text-white/95 px-2.5 py-1 rounded bg-white/10">ĐÈN LED</a>
                <a href="#cat-mat-dung" class="whitespace-nowrap text-[11px] font-semibold text-white/95 px-2.5 py-1 rounded bg-white/10">MẶT DỰNG ALU</a>
                <a href="#cat-nganh-nghe" class="whitespace-nowrap text-[11px] font-semibold text-white/95 px-2.5 py-1 rounded bg-white/10">NGÀNH NGHỀ</a>
                <a href="#du-an" class="whitespace-nowrap text-[11px] font-semibold text-white/95 px-2.5 py-1 rounded bg-white/10">DỰ ÁN</a>
                <a href="#bang-gia" class="whitespace-nowrap text-[11px] font-semibold text-white/95 px-2.5 py-1 rounded bg-white/10">BẢNG GIÁ</a>
                <a href="#tin-tuc" class="whitespace-nowrap text-[11px] font-semibold text-white/95 px-2.5 py-1 rounded bg-white/10">TIN TỨC</a>
                <a href="#lien-he" class="whitespace-nowrap text-[11px] font-semibold text-white/95 px-2.5 py-1 rounded bg-white/10">LIÊN HỆ</a>
            </div>
        </div>
    </header>

    <!-- ======================================================================
         MENU DRAWER CHO ĐIỆN THOẠI (FLATSOME MOBILE SIDEBAR)
         ====================================================================== -->
    <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-[90] hidden" onclick="closeMobileMenu()"></div>
    <aside id="mobile-drawer" class="fixed top-0 left-0 bottom-0 w-[285px] max-w-[85vw] bg-white z-[95] -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3 border-b border-gray-200" style="background-color: var(--gl-navy);">
            <div class="flex items-center gap-2">
                <img src="https://drive.google.com/thumbnail?id=1zlIdBrXDqOnnE7RLUcQh60vXh2spebOS&sz=w300"
                     data-drive-id="1zlIdBrXDqOnnE7RLUcQh60vXh2spebOS"
                     alt="Quảng Cáo Gia Linh"
                     class="h-8 w-auto object-contain bg-white rounded p-0.5"
                     onerror="handleDriveImageError(this, 'GL')">
                <span class="text-white font-bold text-xs uppercase tracking-wide">Quảng Cáo Gia Linh</span>
            </div>
            <button type="button" onclick="closeMobileMenu()" class="text-white w-8 h-8 flex items-center justify-center rounded-full hover:bg-white/15">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto py-2">
            <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-4 py-3 text-xs font-bold uppercase text-gray-800 border-b border-gray-100 hover:bg-gray-50">TRANG CHỦ</a>
            <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-4 py-3 text-xs font-bold uppercase text-gray-800 border-b border-gray-100 hover:bg-gray-50">GIỚI THIỆU</a>

            <!-- Nhóm Dịch vụ mở rộng trên Mobile -->
            <div class="border-b border-gray-100">
                <button type="button" onclick="toggleMobileSub('sub-dichvu')" class="w-full flex items-center justify-between px-4 py-3 text-xs font-bold uppercase text-gray-800 hover:bg-gray-50">
                    <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                    <i class="fa-solid fa-chevron-down text-[10px] text-gray-500"></i>
                </button>
                <div id="sub-dichvu" class="bg-gray-50 pl-6 pr-4 py-1 space-y-1">
                    <a href="#cat-chu-noi" onclick="closeMobileMenu()" class="block py-2 text-xs text-gray-700 hover:text-[#C81E2B]">Bảng hiệu chữ nổi</a>
                    <a href="#cat-hop-den" onclick="closeMobileMenu()" class="block py-2 text-xs text-gray-700 hover:text-[#C81E2B]">Bảng hiệu hộp đèn</a>
                    <a href="#cat-led" onclick="closeMobileMenu()" class="block py-2 text-xs text-gray-700 hover:text-[#C81E2B]">Bảng hiệu đèn LED &amp; Điện tử</a>
                    <a href="#cat-mat-dung" onclick="closeMobileMenu()" class="block py-2 text-xs text-gray-700 hover:text-[#C81E2B]">Mặt dựng &amp; Trang trí nội ngoại thất</a>
                    <a href="#cat-nganh-nghe" onclick="closeMobileMenu()" class="block py-2 text-xs text-gray-700 hover:text-[#C81E2B]">Dịch vụ theo ngành nghề</a>
                </div>
            </div>

            <a href="#du-an" onclick="closeMobileMenu()" class="block px-4 py-3 text-xs font-bold uppercase text-gray-800 border-b border-gray-100 hover:bg-gray-50">DỰ ÁN ĐÃ LÀM</a>
            <a href="#bang-gia" onclick="closeMobileMenu()" class="block px-4 py-3 text-xs font-bold uppercase text-gray-800 border-b border-gray-100 hover:bg-gray-50">BẢNG GIÁ</a>
            <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-3 text-xs font-bold uppercase text-gray-800 border-b border-gray-100 hover:bg-gray-50">TIN TỨC</a>
            <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-3 text-xs font-bold uppercase text-gray-800 border-b border-gray-100 hover:bg-gray-50">LIÊN HỆ</a>
        </div>
        <div class="p-4 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1.5">
            <p class="font-bold text-gray-800">223/84 Ông Ích Khiêm, Hải Châu, Đà Nẵng</p>
            <p>Hotline / Zalo: <a href="tel:0966876443" class="font-bold text-[#C81E2B]">0966.876.443</a></p>
        </div>
    </aside>

    <!-- ======================================================================
         MAIN CONTENT (CHUẨN CẤU TRÚC SECTION FLATSOME UX BUILDER)
         ====================================================================== -->
    <main id="trang-chu" class="w-full overflow-x-hidden">

        <!-- ==================================================================
             SECTION 1: 2 BANNER TỰ TRƯỢT 3 GIÂY (PC: 1920x1000 | MOBILE: 300x250)
             CHỮ NỔI BẬT, CÁCH XA VIỀN BANNER, KHÔNG BỊ THIẾU CHỮ
             ================================================================== -->
        <section class="site-container pt-3 pb-4 md:pt-4 md:pb-6">
            <div id="hero-slider" class="hero-slider-wrapper shadow-md" onmouseenter="pauseSlider()" onmouseleave="resumeSlider()">
                <div id="hero-track" class="hero-track">

                    <!-- BANNER 1 -->
                    <div class="hero-slide" style="background: linear-gradient(125deg, #0A1D37 0%, #15365E 52%, #8F1520 100%);">
                        <!-- Ảnh nền trang trí nhẹ đã phủ tối để chữ luôn cực kỳ nổi bật -->
                        <img src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w1400"
                             data-drive-id="1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut"
                             alt="Thi công bảng hiệu chữ nổi Quảng Cáo Gia Linh"
                             class="absolute inset-0 w-full h-full object-cover opacity-20 md:opacity-25 pointer-events-none"
                             onerror="handleDriveImageError(this, 'QUANG CAO GIA LINH')">
                        <div class="absolute inset-0 bg-gradient-to-r from-[#0A1D37]/92 via-[#0A1D37]/78 to-[#0A1D37]/45"></div>

                        <!-- Vùng nội dung cách xa viền banner (Safe Zone trên cả 300x250 và 1920x1000) -->
                        <div class="relative z-10 w-full h-full flex items-center justify-between px-7 py-6 sm:px-12 sm:py-8 md:px-16 lg:px-24 xl:px-28">
                            <!-- Khối chữ nổi bật -->
                            <div class="w-full md:w-[58%] text-left space-y-2 sm:space-y-3 md:space-y-5">
                                <p class="text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-400 drop-shadow">
                                    QUẢNG CÁO GIA LINH ĐÀ NẴNG
                                </p>
                                <h1 class="text-[16px] sm:text-2xl md:text-3xl lg:text-5xl xl:text-[52px] font-extrabold text-white leading-[1.22] drop-shadow-md">
                                    THIẾT KẾ &amp; THI CÔNG<br>
                                    <span class="text-amber-300">BẢNG HIỆU QUẢNG CÁO</span>
                                </h1>
                                <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-gray-100 leading-relaxed max-w-xl font-medium">
                                    Chữ nổi Mica – Inox 304 – Hộp đèn hút nổi – Mặt dựng Alu – Đèn LED Neon Sign. Khảo sát &amp; thiết kế tận nơi tại Đà Nẵng.
                                </p>
                                <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2.5 md:gap-4">
                                    <a href="#bao-gia"
                                       class="inline-flex items-center gap-1.5 px-4 py-2 md:px-7 md:py-3.5 rounded-md text-[11px] md:text-sm font-bold uppercase text-white shadow-lg transition hover:brightness-110"
                                       style="background-color: var(--gl-primary);">
                                        <span>Nhận báo giá ngay</span>
                                        <i class="fa-solid fa-arrow-right text-[10px] md:text-xs"></i>
                                    </a>
                                    <a href="#dich-vu"
                                       class="inline-flex items-center px-3.5 py-2 md:px-6 md:py-3.5 rounded-md text-[11px] md:text-sm font-bold uppercase text-white border border-white/60 hover:bg-white hover:text-[#0F2744] transition">
                                        Xem mẫu bảng hiệu
                                    </a>
                                </div>
                            </div>

                            <!-- Khối ảnh sản phẩm thực tế hiển thị gọn gàng trên máy tính, nằm hoàn toàn trong banner -->
                            <div class="hidden md:grid md:w-[38%] grid-cols-2 gap-3.5 items-center">
                                <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-[4/3] bg-white/10">
                                    <img src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w800"
                                         data-drive-id="1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut"
                                         alt="Chữ nổi mica vàng viền inox"
                                         class="w-full h-full object-cover"
                                         onerror="handleDriveImageError(this, 'CHU NOI MICA')">
                                </div>
                                <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-[4/3] bg-white/10 translate-y-4">
                                    <img src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w800"
                                         data-drive-id="1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy"
                                         alt="Chữ nổi inox vàng đồng 304"
                                         class="w-full h-full object-cover"
                                         onerror="handleDriveImageError(this, 'CHU NOI INOX')">
                                </div>
                                <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-[4/3] bg-white/10">
                                    <img src="https://drive.google.com/thumbnail?id=1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN&sz=w800"
                                         data-drive-id="1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN"
                                         alt="Thi công tấm Alu"
                                         class="w-full h-full object-cover"
                                         onerror="handleDriveImageError(this, 'MAT DUNG ALU')">
                                </div>
                                <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-[4/3] bg-white/10 translate-y-4">
                                    <img src="https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w800"
                                         data-drive-id="1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z"
                                         alt="Thi công đèn Neon Sign LED"
                                         class="w-full h-full object-cover"
                                         onerror="handleDriveImageError(this, 'NEON SIGN')">
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2 -->
                    <div class="hero-slide" style="background: linear-gradient(125deg, #7C121B 0%, #102A43 58%, #091A2E 100%);">
                        <img src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w1400"
                             data-drive-id="1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc"
                             alt="Xưởng sản xuất Quảng Cáo Gia Linh"
                             class="absolute inset-0 w-full h-full object-cover opacity-20 md:opacity-25 pointer-events-none"
                             onerror="handleDriveImageError(this, 'GIA LINH')">
                        <div class="absolute inset-0 bg-gradient-to-r from-[#0C1E35]/94 via-[#0C1E35]/80 to-[#0C1E35]/45"></div>

                        <!-- Vùng nội dung cách xa viền banner -->
                        <div class="relative z-10 w-full h-full flex items-center justify-between px-7 py-6 sm:px-12 sm:py-8 md:px-16 lg:px-24 xl:px-28">
                            <div class="w-full md:w-[58%] text-left space-y-2 sm:space-y-3 md:space-y-5">
                                <p class="text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-400 drop-shadow">
                                    XƯỞNG GIA CÔNG TRỰC TIẾP – GIÁ TẬN GỐC
                                </p>
                                <h2 class="text-[16px] sm:text-2xl md:text-3xl lg:text-5xl xl:text-[52px] font-extrabold text-white leading-[1.22] drop-shadow-md">
                                    NÂNG TẦM THƯƠNG HIỆU<br>
                                    <span class="text-amber-300">THU HÚT MỌI ÁNH NHÌN</span>
                                </h2>
                                <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-gray-100 leading-relaxed max-w-xl font-medium">
                                    Thi công trọn gói Spa, Quán Cafe, Shop thời trang, Văn phòng, Công ty. Đúng tiến độ – Bền đẹp theo thời gian – Bảo hành chu đáo.
                                </p>
                                <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2.5 md:gap-4">
                                    <a href="#du-an"
                                       class="inline-flex items-center gap-1.5 px-4 py-2 md:px-7 md:py-3.5 rounded-md text-[11px] md:text-sm font-bold uppercase text-white shadow-lg transition hover:brightness-110"
                                       style="background-color: var(--gl-primary);">
                                        <span>Xem dự án đã làm</span>
                                        <i class="fa-solid fa-arrow-right text-[10px] md:text-xs"></i>
                                    </a>
                                    <a href="#bang-gia"
                                       class="inline-flex items-center px-3.5 py-2 md:px-6 md:py-3.5 rounded-md text-[11px] md:text-sm font-bold uppercase text-white border border-white/60 hover:bg-white hover:text-[#0F2744] transition">
                                        Tham khảo bảng giá
                                    </a>
                                </div>
                            </div>

                            <!-- Khối ảnh dự án thực tế nằm gọn trong banner trên máy tính -->
                            <div class="hidden md:grid md:w-[38%] grid-cols-2 gap-3.5 items-center">
                                <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-[4/3] bg-white/10">
                                    <img src="https://drive.google.com/thumbnail?id=1yrluJrYy9eBha9EyjVqXCHSfitifufGi&sz=w800"
                                         data-drive-id="1yrluJrYy9eBha9EyjVqXCHSfitifufGi"
                                         alt="Bảng Quảng Cáo Spa"
                                         class="w-full h-full object-cover"
                                         onerror="handleDriveImageError(this, 'BANG HIEU SPA')">
                                </div>
                                <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-[4/3] bg-white/10 translate-y-4">
                                    <img src="https://drive.google.com/thumbnail?id=1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC&sz=w800"
                                         data-drive-id="1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC"
                                         alt="Bảng hiệu Quán Cafe"
                                         class="w-full h-full object-cover"
                                         onerror="handleDriveImageError(this, 'BANG HIEU CAFE')">
                                </div>
                                <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-[4/3] bg-white/10">
                                    <img src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w800"
                                         data-drive-id="1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc"
                                         alt="Quán sữa chua cô Tây"
                                         class="w-full h-full object-cover"
                                         onerror="handleDriveImageError(this, 'DU AN ALU')">
                                </div>
                                <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-[4/3] bg-white/10 translate-y-4">
                                    <img src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w800"
                                         data-drive-id="1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6"
                                         alt="Backdrop Quầy Lễ Tân"
                                         class="w-full h-full object-cover"
                                         onerror="handleDriveImageError(this, 'BACKDROP LE TAN')">
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút điều hướng slider trái/phải -->
                <button type="button" onclick="prevSlide()" aria-label="Banner trước"
                    class="hidden sm:flex absolute left-3 top-1/2 -translate-y-1/2 z-20 w-9 h-9 md:w-11 md:h-11 rounded-full bg-black/35 hover:bg-[#C81E2B] text-white items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-sm"></i>
                </button>
                <button type="button" onclick="nextSlide()" aria-label="Banner tiếp theo"
                    class="hidden sm:flex absolute right-3 top-1/2 -translate-y-1/2 z-20 w-9 h-9 md:w-11 md:h-11 rounded-full bg-black/35 hover:bg-[#C81E2B] text-white items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-sm"></i>
                </button>

                <!-- Chấm tròn chỉ báo slide -->
                <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" onclick="goToSlide(0)" id="dot-0" aria-label="Slide 1"
                        class="w-6 h-2 rounded-full bg-white transition-all"></button>
                    <button type="button" onclick="goToSlide(1)" id="dot-1" aria-label="Slide 2"
                        class="w-2.5 h-2 rounded-full bg-white/45 transition-all"></button>
                </div>
            </div>
        </section>

        <!-- KẾT QUẢ TÌM KIẾM ĐỘNG (HIỂN THỊ KHI KHÁCH NHẬP TỪ KHÓA) -->
        <section id="search-results-section" class="site-container py-4 hidden">
            <div class="bg-gray-50 border border-gray-200 rounded-lg p-4 md:p-5">
                <div class="flex items-center justify-between mb-4">
                    <h2 class="text-sm md:text-base font-bold text-gray-800">
                        Kết quả tìm kiếm cho: <span id="search-keyword-label" style="color: var(--gl-primary);"></span>
                    </h2>
                    <button type="button" onclick="clearSearch()" class="text-xs font-semibold text-gray-500 hover:text-red-600">
                        <i class="fa-solid fa-xmark mr-1"></i>Đóng tìm kiếm
                    </button>
                </div>
                <div id="search-results-grid" class="grid grid-cols-2 md:grid-cols-4 gap-3 md:gap-5"></div>
            </div>
        </section>

        <!-- ==================================================================
             SECTION 2: GIỚI THIỆU NGẮN GỌN CHUẨN FLATSOME (KHÔNG NHÃN DÁN THỪA)
             ================================================================== -->
        <section id="gioi-thieu" class="w-full py-7 md:py-10" style="background-color: var(--gl-bg);">
            <div class="site-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center bg-white rounded-xl border border-gray-200 p-5 md:p-8 shadow-sm">
                    <div class="lg:col-span-7 space-y-3.5">
                        <h2 class="text-lg md:text-2xl font-extrabold uppercase tracking-tight" style="color: var(--gl-navy);">
                            Giới Thiệu Về Quảng Cáo Gia Linh
                        </h2>
                        <div class="w-16 h-1 rounded" style="background-color: var(--gl-primary);"></div>
                        <p class="text-xs md:text-sm text-gray-700 leading-relaxed">
                            <strong>Quảng Cáo Gia Linh</strong> (<strong>quangcaogialinh.com</strong>) có trụ sở tại <strong>223/84 Ông Ích Khiêm, Hải Châu, Đà Nẵng</strong>, là đơn vị chuyên tư vấn, thiết kế, gia công và thi công trọn gói các hạng mục bảng hiệu quảng cáo, chữ nổi, hộp đèn, màn hình LED, mặt dựng Alu và trang trí nội ngoại thất.
                        </p>
                        <p class="text-xs md:text-sm text-gray-700 leading-relaxed">
                            Với xưởng sản xuất trực tiếp, hệ thống máy cắt CNC – Laser hiện đại cùng đội ngũ kỹ thuật viên giàu kinh nghiệm, Quảng Cáo Gia Linh cam kết mang đến sản phẩm sắc nét, độ bền cao, thẩm mỹ chuẩn nhận diện thương hiệu với mức giá tối ưu nhất cho khách hàng tại Đà Nẵng và khu vực miền Trung.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
                            <div class="p-3 rounded-lg bg-gray-50 border border-gray-100 text-center">
                                <div class="text-base md:text-lg font-extrabold" style="color: var(--gl-primary);">100%</div>
                                <div class="text-[11px] text-gray-600 font-medium">Xưởng trực tiếp</div>
                            </div>
                            <div class="p-3 rounded-lg bg-gray-50 border border-gray-100 text-center">
                                <div class="text-base md:text-lg font-extrabold" style="color: var(--gl-primary);">Miễn phí</div>
                                <div class="text-[11px] text-gray-600 font-medium">Khảo sát &amp; tư vấn</div>
                            </div>
                            <div class="p-3 rounded-lg bg-gray-50 border border-gray-100 text-center">
                                <div class="text-base md:text-lg font-extrabold" style="color: var(--gl-primary);">Đúng hẹn</div>
                                <div class="text-[11px] text-gray-600 font-medium">Thi công nhanh gọn</div>
                            </div>
                            <div class="p-3 rounded-lg bg-gray-50 border border-gray-100 text-center">
                                <div class="text-base md:text-lg font-extrabold" style="color: var(--gl-primary);">12–36T</div>
                                <div class="text-[11px] text-gray-600 font-medium">Bảo hành dài hạn</div>
                            </div>
                        </div>
                    </div>
                    <div class="lg:col-span-5 grid grid-cols-2 gap-3">
                        <div class="rounded-lg overflow-hidden aspect-[4/3] border border-gray-200">
                            <img src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w800"
                                 data-drive-id="1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc"
                                 alt="Công trình thi công Quảng Cáo Gia Linh"
                                 class="w-full h-full object-cover"
                                 onerror="handleDriveImageError(this, 'GIA LINH')">
                        </div>
                        <div class="rounded-lg overflow-hidden aspect-[4/3] border border-gray-200">
                            <img src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w800"
                                 data-drive-id="1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6"
                                 alt="Thi công Backdrop văn phòng"
                                 class="w-full h-full object-cover"
                                 onerror="handleDriveImageError(this, 'BACKDROP')">
                        </div>
                        <div class="rounded-lg overflow-hidden aspect-[4/3] border border-gray-200">
                            <img src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w800"
                                 data-drive-id="1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy"
                                 alt="Gia công chữ nổi inox 304"
                                 class="w-full h-full object-cover"
                                 onerror="handleDriveImageError(this, 'INOX 304')">
                        </div>
                        <div class="rounded-lg overflow-hidden aspect-[4/3] border border-gray-200">
                            <img src="https://drive.google.com/thumbnail?id=1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u&sz=w800"
                                 data-drive-id="1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u"
                                 alt="Gia công cắt khắc CNC"
                                 class="w-full h-full object-cover"
                                 onerror="handleDriveImageError(this, 'VACH CNC')">
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================================================================
             SECTION 3: DỊCH VỤ / LOẠI BẢNG HIỆU (5 NHÓM CHUẨN FLATSOME)
             2 CỘT TRÊN ĐIỆN THOẠI | 4 CỘT TRÊN MÁY TÍNH | % GIẢM GIÁ GÓC TRÁI TRÊN
             ================================================================== -->
        <div id="dich-vu" class="w-full py-6 md:py-10 space-y-10 md:space-y-12">

            <!-- NHÓM 1: BẢNG HIỆU CHỮ NỔI -->
            <section id="cat-chu-noi" class="site-container">
                <div class="flatsome-section-title">
                    <h2>Bảng hiệu chữ nổi</h2>
                    <a href="#bao-gia" class="text-xs font-semibold text-gray-500 hover:text-[#C81E2B] whitespace-nowrap">
                        Tư vấn báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
                    </a>
                </div>
                <div id="grid-chu-noi" class="grid grid-cols-2 md:grid-cols-4 gap-3 md:gap-5"></div>
            </section>

            <!-- NHÓM 2: BẢNG HIỆU HỘP ĐÈN -->
            <section id="cat-hop-den" class="site-container">
                <div class="flatsome-section-title">
                    <h2>Bảng hiệu hộp đèn</h2>
                    <a href="#bao-gia" class="text-xs font-semibold text-gray-500 hover:text-[#C81E2B] whitespace-nowrap">
                        Tư vấn báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
                    </a>
                </div>
                <div id="grid-hop-den" class="grid grid-cols-2 md:grid-cols-4 gap-3 md:gap-5"></div>
            </section>

            <!-- NHÓM 3: BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ -->
            <section id="cat-led" class="site-container">
                <div class="flatsome-section-title">
                    <h2>Bảng hiệu đèn LED &amp; Điện tử</h2>
                    <a href="#bao-gia" class="text-xs font-semibold text-gray-500 hover:text-[#C81E2B] whitespace-nowrap">
                        Tư vấn báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
                    </a>
                </div>
                <div id="grid-led" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-3 gap-3 md:gap-5"></div>
            </section>

            <!-- NHÓM 4: MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT -->
            <section id="cat-mat-dung" class="site-container">
                <div class="flatsome-section-title">
                    <h2>Mặt dựng &amp; Trang trí nội ngoại thất</h2>
                    <a href="#bao-gia" class="text-xs font-semibold text-gray-500 hover:text-[#C81E2B] whitespace-nowrap">
                        Tư vấn báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
                    </a>
                </div>
                <div id="grid-mat-dung" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-3 gap-3 md:gap-5"></div>
            </section>

            <!-- NHÓM 5: DỊCH VỤ THEO NGÀNH NGHỀ -->
            <section id="cat-nganh-nghe" class="site-container">
                <div class="flatsome-section-title">
                    <h2>Dịch vụ theo ngành nghề</h2>
                    <a href="#bao-gia" class="text-xs font-semibold text-gray-500 hover:text-[#C81E2B] whitespace-nowrap">
                        Tư vấn báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
                    </a>
                </div>
                <div id="grid-nganh-nghe" class="grid grid-cols-2 md:grid-cols-4 gap-3 md:gap-5"></div>
            </section>

        </div>

        <!-- ==================================================================
             SECTION 4: DỰ ÁN ĐÃ LÀM (4 CÔNG TRÌNH TIÊU BIỂU)
             ================================================================== -->
        <section id="du-an" class="w-full py-8 md:py-12" style="background-color: var(--gl-bg);">
            <div class="site-container">
                <div class="flatsome-section-title">
                    <h2>Dự án đã làm</h2>
                    <a href="#bao-gia" class="text-xs font-semibold text-gray-500 hover:text-[#C81E2B] whitespace-nowrap">
                        Đặt thi công tương tự <i class="fa-solid fa-angle-right ml-0.5"></i>
                    </a>
                </div>
                <div id="grid-du-an" class="grid grid-cols-2 md:grid-cols-4 gap-3 md:gap-5"></div>
            </div>
        </section>

        <!-- ==================================================================
             SECTION 5: BẢNG GIÁ THAM KHẢO CHUẨN FLATSOME
             ================================================================== -->
        <section id="bang-gia" class="w-full py-8 md:py-12 bg-white">
            <div class="site-container">
                <div class="flatsome-section-title">
                    <h2>Bảng giá thi công bảng hiệu tham khảo</h2>
                    <span class="text-xs text-gray-500 hidden sm:inline">Đơn giá có thể thay đổi theo kích thước &amp; độ khó thi công</span>
                </div>

                <div class="overflow-x-auto rounded-lg border border-gray-200 shadow-sm">
                    <table class="w-full text-left border-collapse min-w-[540px]">
                        <thead>
                            <tr class="text-white text-xs md:text-sm" style="background-color: var(--gl-navy);">
                                <th class="py-3 px-4 font-bold">Hạng mục thi công</th>
                                <th class="py-3 px-4 font-bold">Quy cách tiêu chuẩn</th>
                                <th class="py-3 px-4 font-bold text-right">Đơn giá ưu đãi</th>
                                <th class="py-3 px-4 font-bold text-center">Báo giá</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-gray-200 text-xs md:text-sm bg-white">
                            <tr class="hover:bg-gray-50">
                                <td class="py-3 px-4 font-semibold text-gray-800">Chữ nổi Mica (có đèn / không đèn)</td>
                                <td class="py-3 px-4 text-gray-600">Mica Đài Loan 2–5mm, uốn nổi chân, LED Hàn Quốc</td>
                                <td class="py-3 px-4 text-right font-bold" style="color: var(--gl-primary);">750.000₫ – 1.250.000₫ / m²</td>
                                <td class="py-3 px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Bảng hiệu chữ nổi Mica')" class="px-3 py-1.5 rounded text-xs font-semibold text-white transition hover:opacity-90" style="background-color: var(--gl-navy);">Chọn</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-3 px-4 font-semibold text-gray-800">Chữ nổi Inox 304 (vàng gương, trắng xước)</td>
                                <td class="py-3 px-4 text-gray-600">Inox 304 chống gỉ, cắt Laser, hàn chân nổi</td>
                                <td class="py-3 px-4 text-right font-bold" style="color: var(--gl-primary);">1.850.000₫ – 2.900.000₫ / m²</td>
                                <td class="py-3 px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Chữ nổi Inox vàng đồng 304')" class="px-3 py-1.5 rounded text-xs font-semibold text-white transition hover:opacity-90" style="background-color: var(--gl-navy);">Chọn</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-3 px-4 font-semibold text-gray-800">Hộp đèn in bạt Hiflex / bạt 3M</td>
                                <td class="py-3 px-4 text-gray-600">Khung sắt mạ kẽm, viền V nhôm, đèn LED tuýp</td>
                                <td class="py-3 px-4 text-right font-bold" style="color: var(--gl-primary);">480.000₫ – 1.150.000₫ / m²</td>
                                <td class="py-3 px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Hộp đèn bạt Hiflex / bạt 3M')" class="px-3 py-1.5 rounded text-xs font-semibold text-white transition hover:opacity-90" style="background-color: var(--gl-navy);">Chọn</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-3 px-4 font-semibold text-gray-800">Hộp đèn Mica hút nổi (40x60cm, tròn, elip)</td>
                                <td class="py-3 px-4 text-gray-600">Mica hút nổi 2 mặt, khung nhôm định hình, đèn LED</td>
                                <td class="py-3 px-4 text-right font-bold" style="color: var(--gl-primary);">950.000₫ – 1.650.000₫ / bộ</td>
                                <td class="py-3 px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Hộp đèn Mica hút nổi')" class="px-3 py-1.5 rounded text-xs font-semibold text-white transition hover:opacity-90" style="background-color: var(--gl-navy);">Chọn</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-3 px-4 font-semibold text-gray-800">Ốp mặt dựng Alu (Aluminium)</td>
                                <td class="py-3 px-4 text-gray-600">Tấm Alu Alcorest / Triều Chen, khung sắt hộp kẽm</td>
                                <td class="py-3 px-4 text-right font-bold" style="color: var(--gl-primary);">520.000₫ – 880.000₫ / m²</td>
                                <td class="py-3 px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Ốp mặt dựng Alu')" class="px-3 py-1.5 rounded text-xs font-semibold text-white transition hover:opacity-90" style="background-color: var(--gl-navy);">Chọn</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-3 px-4 font-semibold text-gray-800">Đèn LED Neon Sign / Biển LED ma trận</td>
                                <td class="py-3 px-4 text-gray-600">LED Silicon 12V tiết kiệm điện / Module P10, P5</td>
                                <td class="py-3 px-4 text-right font-bold" style="color: var(--gl-primary);">850.000₫ – 2.200.000₫ / bộ</td>
                                <td class="py-3 px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Bảng hiệu đèn LED / Neon Sign')" class="px-3 py-1.5 rounded text-xs font-semibold text-white transition hover:opacity-90" style="background-color: var(--gl-navy);">Chọn</button>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- ==================================================================
             SECTION 6: FORM YÊU CẦU VÀ BÁO GIÁ NGAY TRÊN TRANG CHỦ
             ================================================================== -->
        <section id="bao-gia" class="w-full py-8 md:py-12" style="background: linear-gradient(135deg, #0F2744 0%, #1B3B63 100%);">
            <div class="site-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 md:gap-8 items-center">
                    <!-- Thông tin cam kết -->
                    <div class="lg:col-span-5 text-white space-y-4">
                        <h2 class="text-xl md:text-2xl font-extrabold uppercase leading-snug">
                            Yêu Cầu Khảo Sát &amp; Báo Giá Nhanh
                        </h2>
                        <div class="w-14 h-1 rounded" style="background-color: var(--gl-gold);"></div>
                        <p class="text-xs md:text-sm text-gray-200 leading-relaxed">
                            Quý khách vui lòng để lại thông tin kích thước dự kiến và loại bảng hiệu mong muốn. Kỹ thuật viên <strong>Quảng Cáo Gia Linh</strong> sẽ liên hệ tư vấn chất liệu tối ưu và gửi báo giá chi tiết trong vòng 15 phút.
                        </p>
                        <ul class="space-y-2.5 text-xs md:text-sm text-gray-100">
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-check-circle text-amber-400 mt-0.5"></i>
                                <span>Đo đạc khảo sát tận nơi miễn phí tại Hải Châu &amp; toàn TP. Đà Nẵng</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-check-circle text-amber-400 mt-0.5"></i>
                                <span>Lên bản vẽ thiết kế 2D / phối cảnh 3D duyệt trước khi thi công</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-check-circle text-amber-400 mt-0.5"></i>
                                <span>Hotline / Zalo trực tiếp: <a href="tel:0966876443" class="font-bold text-amber-300 underline">0966.876.443</a></span>
                            </li>
                        </ul>
                    </div>

                    <!-- Form báo giá chuẩn Flatsome Contact Form -->
                    <div class="lg:col-span-7 bg-white rounded-xl p-5 md:p-7 shadow-xl">
                        <form id="quote-form" onsubmit="handleQuoteSubmit(event)" class="space-y-3.5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="q-name" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                    <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn"
                                        class="w-full h-10 px-3.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#C81E2B]">
                                </div>
                                <div>
                                    <label for="q-phone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="q-phone" type="tel" required placeholder="VD: 0966.876.443"
                                        class="w-full h-10 px-3.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#C81E2B]">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="q-service" class="block text-xs font-semibold text-gray-700 mb-1">Loại bảng hiệu quan tâm</label>
                                    <select id="q-service" class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-[#C81E2B]">
                                        <option value="Bảng hiệu chữ nổi Mica">Bảng hiệu chữ nổi Mica</option>
                                        <option value="Chữ nổi Inox vàng đồng 304">Chữ nổi Inox (vàng gương, trắng xước, đồng)</option>
                                        <option value="Chữ nổi Tôn / Alu">Chữ nổi Tôn sơn tĩnh điện / Chữ nổi Alu</option>
                                        <option value="Hộp đèn bạt Hiflex / bạt 3M">Hộp đèn bạt Hiflex / bạt 3M</option>
                                        <option value="Hộp đèn Mica hút nổi">Hộp đèn Mica hút nổi / Siêu mỏng / LED vẫy</option>
                                        <option value="Bảng hiệu đèn LED / Neon Sign">Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED</option>
                                        <option value="Ốp mặt dựng Alu">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D</option>
                                        <option value="Thi công trọn gói Spa / Cafe / Shop / Công ty">Thi công trọn gói Spa / Cafe / Shop / Công ty</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="q-size" class="block text-xs font-semibold text-gray-700 mb-1">Kích thước dự kiến / Khu vực</label>
                                    <input id="q-size" type="text" placeholder="VD: Ngang 4m x Cao 1.2m - Hải Châu"
                                        class="w-full h-10 px-3.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#C81E2B]">
                                </div>
                            </div>

                            <div>
                                <label for="q-note" class="block text-xs font-semibold text-gray-700 mb-1">Nội dung yêu cầu chi tiết</label>
                                <textarea id="q-note" rows="3" placeholder="Mô tả yêu cầu màu sắc, đèn chiếu sáng, thời gian cần hoàn thiện..."
                                    class="w-full p-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#C81E2B]"></textarea>
                            </div>

                            <button type="submit"
                                class="w-full h-11 rounded-lg text-sm font-bold uppercase text-white shadow-md transition hover:brightness-110 flex items-center justify-center gap-2"
                                style="background-color: var(--gl-primary);">
                                <i class="fa-solid fa-paper-plane"></i>
                                <span>Gửi yêu cầu báo giá ngay</span>
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================================================================
             SECTION 7: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ (FLATSOME BLOG)
             ================================================================== -->
        <section id="tin-tuc" class="w-full py-8 md:py-12 bg-white">
            <div class="site-container">
                <div class="flatsome-section-title">
                    <h2>Tin tức &amp; Kiến thức làm bảng hiệu</h2>
                    <span class="text-xs text-gray-500 hidden sm:inline">Cập nhật kinh nghiệm thiết kế &amp; thi công</span>
                </div>

                <div id="grid-tin-tuc" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 md:gap-5"></div>
            </div>
        </section>

        <!-- ==================================================================
             SECTION 8: LIÊN HỆ – ĐƯA FANPAGE FACEBOOK & GOOGLE MAP RA TRANG CHỦ
             ================================================================== -->
        <section id="lien-he" class="w-full py-8 md:py-12" style="background-color: var(--gl-bg);">
            <div class="site-container">
                <div class="flatsome-section-title">
                    <h2>Kết nối Fanpage &amp; Bản đồ chỉ đường</h2>
                    <a href="tel:0966876443" class="text-xs font-bold" style="color: var(--gl-primary);">Hotline: 0966.876.443</a>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-2 gap-5 md:gap-6">
                    <!-- CỘT TRÁI: FANPAGE FACEBOOK QUẢNG CÁO GIA LINH -->
                    <div class="bg-white rounded-xl border border-gray-200 p-4 md:p-5 shadow-sm flex flex-col">
                        <div class="flex items-center justify-between gap-2 pb-3 mb-3 border-b border-gray-100">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <img src="https://drive.google.com/thumbnail?id=1zlIdBrXDqOnnE7RLUcQh60vXh2spebOS&sz=w200"
                                     data-drive-id="1zlIdBrXDqOnnE7RLUcQh60vXh2spebOS"
                                     alt="Logo Fanpage Quảng Cáo Gia Linh"
                                     class="w-10 h-10 rounded-full object-contain border border-gray-200 p-0.5 flex-shrink-0"
                                     onerror="handleDriveImageError(this, 'GL')">
                                <div class="min-w-0">
                                    <h3 class="text-sm font-bold text-gray-800 truncate">Fanpage Quảng Cáo Gia Linh</h3>
                                    <p class="text-[11px] text-gray-500 truncate">Cập nhật công trình thi công thực tế mỗi ngày</p>
                                </div>
                            </div>
                            <a href="https://www.facebook.com/profile.php?id=100057358902985" target="_blank" rel="noopener noreferrer"
                               class="px-3 py-1.5 rounded-md text-xs font-bold text-white bg-[#1877F2] hover:bg-[#145DBF] transition whitespace-nowrap flex-shrink-0">
                                <i class="fa-brands fa-facebook mr-1"></i>Theo dõi
                            </a>
                        </div>

                        <!-- Nhúng trực tiếp Facebook Page Plugin + giao diện tương thích mobile/PC -->
                        <div class="w-full overflow-hidden rounded-lg border border-gray-200 bg-gray-50 flex-1 min-h-[320px] flex flex-col justify-between">
                            <iframe
                                title="Fanpage Facebook Quảng Cáo Gia Linh"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100057358902985&tabs=timeline&width=500&height=320&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                class="w-full h-[320px] border-0"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                            </iframe>
                            <div class="p-3 bg-white border-t border-gray-100 flex flex-wrap items-center justify-between gap-2 text-xs">
                                <span class="text-gray-600"><i class="fa-brands fa-facebook text-[#1877F2] mr-1.5"></i>Quảng Cáo Gia Linh – Đà Nẵng</span>
                                <a href="https://www.facebook.com/profile.php?id=100057358902985" target="_blank" rel="noopener noreferrer" class="font-semibold text-[#1877F2] hover:underline">
                                    Mở trang Facebook <i class="fa-solid fa-arrow-up-right-from-square text-[10px] ml-1"></i>
                                </a>
                            </div>
                        </div>
                    </div>

                    <!-- CỘT PHẢI: GOOGLE MAP ĐỊA CHỈ 223/84 ÔNG ÍCH KHIÊM, HẢI CHÂU, ĐÀ NẴNG -->
                    <div class="bg-white rounded-xl border border-gray-200 p-4 md:p-5 shadow-sm flex flex-col">
                        <div class="flex items-center justify-between gap-2 pb-3 mb-3 border-b border-gray-100">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <div class="w-10 h-10 rounded-full flex items-center justify-center text-white flex-shrink-0" style="background-color: var(--gl-primary);">
                                    <i class="fa-solid fa-location-dot"></i>
                                </div>
                                <div class="min-w-0">
                                    <h3 class="text-sm font-bold text-gray-800 truncate">Bản đồ Google Maps</h3>
                                    <p class="text-[11px] text-gray-500 truncate">223/84 Ông Ích Khiêm, Hải Châu, Đà Nẵng</p>
                                </div>
                            </div>
                            <a href="https://www.google.com/maps/search/?api=1&query=223%2F84+%C3%94ng+%C3%8Dch+Khi%C3%AAm,+H%E1%BA%A3i+Ch%C3%A2u,+%C4%90%C3%A0+N%E1%BA%B5ng"
                               target="_blank" rel="noopener noreferrer"
                               class="px-3 py-1.5 rounded-md text-xs font-bold text-white transition whitespace-nowrap flex-shrink-0"
                               style="background-color: var(--gl-navy);">
                                <i class="fa-solid fa-diamond-turn-right mr-1"></i>Chỉ đường
                            </a>
                        </div>

                        <div class="w-full overflow-hidden rounded-lg border border-gray-200 flex-1 min-h-[320px] flex flex-col">
                            <iframe
                                title="Bản đồ Quảng Cáo Gia Linh - 223/84 Ông Ích Khiêm, Hải Châu, Đà Nẵng"
                                src="https://maps.google.com/maps?q=223%2F84%20%C3%94ng%20%C3%8Dch%20Khi%C3%AAm%2C%20H%E1%BA%A3i%20Ch%C3%A2u%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-[320px] border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade">
                            </iframe>
                            <div class="p-3 bg-white border-t border-gray-100 flex flex-wrap items-center justify-between gap-2 text-xs">
                                <span class="text-gray-600"><i class="fa-solid fa-map-pin text-red-600 mr-1.5"></i>223/84 Ông Ích Khiêm, Hải Châu, Đà Nẵng</span>
                                <a href="tel:0966876443" class="font-bold" style="color: var(--gl-primary);">0966.876.443</a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- ======================================================================
         FOOTER CHUẨN FLATSOME (GỌN GÀNG, RÕ RÀNG THÔNG TIN DOANH NGHIỆP)
         ====================================================================== -->
    <footer class="w-full text-gray-300" style="background-color: var(--gl-navy);">
        <div class="site-container py-9 md:py-12">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7">
                <!-- Cột 1: Thông tin thương hiệu -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img src="https://drive.google.com/thumbnail?id=1zlIdBrXDqOnnE7RLUcQh60vXh2spebOS&sz=w300"
                             data-drive-id="1zlIdBrXDqOnnE7RLUcQh60vXh2spebOS"
                             alt="Logo Quảng Cáo Gia Linh"
                             class="h-10 w-auto object-contain bg-white rounded p-1"
                             onerror="handleDriveImageError(this, 'GIA LINH')">
                        <div>
                            <div class="text-sm font-extrabold text-white uppercase">Quảng Cáo Gia Linh</div>
                            <div class="text-[11px] text-amber-300">quangcaogialinh.com</div>
                        </div>
                    </div>
                    <p class="text-xs text-gray-300 leading-relaxed">
                        Chuyên thiết kế, sản xuất và thi công bảng hiệu quảng cáo, chữ nổi Mica – Inox, hộp đèn LED, mặt dựng Alu, vách ngăn CNC uy tín tại Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Thông tin liên hệ -->
                <div class="space-y-2.5">
                    <h4 class="text-xs font-bold uppercase text-white tracking-wider border-b border-white/15 pb-2">Thông tin liên hệ</h4>
                    <ul class="space-y-2 text-xs text-gray-300">
                        <li class="flex items-start gap-2">
                            <i class="fa-solid fa-location-dot text-amber-400 mt-0.5"></i>
                            <span>223/84 Ông Ích Khiêm, Hải Châu, Đà Nẵng</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-phone text-amber-400"></i>
                            <a href="tel:0966876443" class="hover:text-white font-semibold">0966.876.443</a>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-globe text-amber-400"></i>
                            <span>quangcaogialinh.com</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-brands fa-facebook text-amber-400"></i>
                            <a href="https://www.facebook.com/profile.php?id=100057358902985" target="_blank" rel="noopener noreferrer" class="hover:text-white">Fanpage Quảng Cáo Gia Linh</a>
                        </li>
                    </ul>
                </div>

                <!-- Cột 3: Dịch vụ chính -->
                <div class="space-y-2.5">
                    <h4 class="text-xs font-bold uppercase text-white tracking-wider border-b border-white/15 pb-2">Danh mục dịch vụ</h4>
                    <ul class="space-y-1.5 text-xs">
                        <li><a href="#cat-chu-noi" class="hover:text-amber-300 transition">Bảng hiệu chữ nổi Mica, Inox, Tôn, Alu</a></li>
                        <li><a href="#cat-hop-den" class="hover:text-amber-300 transition">Bảng hiệu hộp đèn Hiflex, Mica hút nổi</a></li>
                        <li><a href="#cat-led" class="hover:text-amber-300 transition">Bảng hiệu đèn LED ma trận, Neon Sign</a></li>
                        <li><a href="#cat-mat-dung" class="hover:text-amber-300 transition">Ốp mặt dựng Alu, Vách ngăn CNC</a></li>
                        <li><a href="#cat-nganh-nghe" class="hover:text-amber-300 transition">Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Giờ làm việc -->
                <div class="space-y-2.5">
                    <h4 class="text-xs font-bold uppercase text-white tracking-wider border-b border-white/15 pb-2">Thời gian làm việc</h4>
                    <p class="text-xs text-gray-300">Thứ 2 – Thứ 7: 07:30 – 18:00</p>
                    <p class="text-xs text-gray-300">Chủ nhật &amp; Ngoài giờ: Hỗ trợ tư vấn qua Zalo / Hotline 0966.876.443</p>
                    <div class="pt-2 flex items-center gap-2.5">
                        <a href="https://zalo.me/0966876443" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded bg-[#0068FF] text-white text-xs font-bold hover:opacity-90">Zalo</a>
                        <a href="https://www.facebook.com/profile.php?id=100057358902985" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded bg-[#1877F2] text-white text-xs font-bold hover:opacity-90">Facebook</a>
                        <a href="tel:0966876443" class="px-3 py-1.5 rounded text-white text-xs font-bold hover:opacity-90" style="background-color: var(--gl-primary);">Hotline</a>
                    </div>
                </div>
            </div>
        </div>
        <div class="border-t border-white/10 py-3.5 text-center text-xs text-gray-400">
            <div class="site-container">
                © 2026 <strong>Quảng Cáo Gia Linh</strong> (quangcaogialinh.com) – 223/84 Ông Ích Khiêm, Hải Châu, Đà Nẵng.
            </div>
        </div>
    </footer>

    <!-- ======================================================================
         CỤM NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH PC & MOBILE)
         ====================================================================== -->
    <div class="floating-contact-wrap" aria-label="Liên hệ nhanh">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0966876443" target="_blank" rel="noopener noreferrer" class="float-btn bg-[#0068FF]" title="Chat Zalo Quảng Cáo Gia Linh">
            <span class="w-7 h-7 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center flex-shrink-0">Zalo</span>
            <span class="float-btn-label">Chat Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/profile.php?id=100057358902985" target="_blank" rel="noopener noreferrer" class="float-btn bg-[#1877F2]" title="Fanpage Facebook Quảng Cáo Gia Linh">
            <span class="w-7 h-7 rounded-full bg-white text-[#1877F2] flex items-center justify-center flex-shrink-0">
                <i class="fa-brands fa-facebook-f text-sm"></i>
            </span>
            <span class="float-btn-label">Facebook</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0966876443" class="float-btn pulse-hotline" style="background-color: var(--gl-primary);" title="Gọi Hotline 0966.876.443">
            <span class="w-7 h-7 rounded-full bg-white flex items-center justify-center flex-shrink-0" style="color: var(--gl-primary);">
                <i class="fa-solid fa-phone-volume text-sm"></i>
            </span>
            <span class="float-btn-label">0966.876.443</span>
        </a>
    </div>

    <!-- ======================================================================
         MODAL CHI TIẾT SẢN PHẨM (FLATSOME QUICK VIEW)
         ====================================================================== -->
    <div id="product-modal" class="fixed inset-0 bg-black/60 z-[100] hidden items-center justify-center p-3 md:p-6" onclick="closeProductModal(event)">
        <div class="bg-white rounded-xl max-w-2xl w-full overflow-hidden shadow-2xl relative" onclick="event.stopPropagation()">
            <button type="button" onclick="hideProductModal()" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-black/50 text-white hover:bg-[#C81E2B] flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="product-modal-body" class="grid grid-cols-1 md:grid-cols-2"></div>
        </div>
    </div>

    <!-- ======================================================================
         MODAL GIỎ HÀNG / DANH SÁCH BÁO GIÁ (FLATSOME CART DRAWER)
         ====================================================================== -->
    <div id="cart-modal" class="fixed inset-0 bg-black/60 z-[100] hidden items-center justify-end" onclick="closeCartModal(event)">
        <div class="bg-white w-full max-w-md h-full flex flex-col shadow-2xl" onclick="event.stopPropagation()">
            <div class="flex items-center justify-between px-5 py-4 border-b border-gray-200" style="background-color: var(--gl-navy);">
                <h3 class="text-sm font-bold uppercase text-white"><i class="fa-solid fa-cart-shopping mr-2"></i>Giỏ hàng báo giá</h3>
                <button type="button" onclick="hideCartModal()" class="text-white hover:text-amber-300">
                    <i class="fa-solid fa-xmark text-lg"></i>
                </button>
            </div>
            <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
            <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
                <div class="flex items-center justify-between text-sm font-bold">
                    <span>Tạm tính tham khảo:</span>
                    <span id="cart-total-price" style="color: var(--gl-primary);">0₫</span>
                </div>
                <button type="button" onclick="checkoutToQuoteForm()"
                    class="w-full py-2.5 rounded-lg text-xs font-bold uppercase text-white transition hover:brightness-110"
                    style="background-color: var(--gl-primary);">
                    Chuyển sang form gửi báo giá
                </button>
            </div>
        </div>
    </div>

    <!-- ======================================================================
         MODAL ĐỌC BÀI VIẾT TIN TỨC
         ====================================================================== -->
    <div id="article-modal" class="fixed inset-0 bg-black/60 z-[100] hidden items-center justify-center p-3 md:p-6" onclick="closeArticleModal(event)">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[88vh] flex flex-col overflow-hidden shadow-2xl" onclick="event.stopPropagation()">
            <div class="flex items-center justify-between px-5 py-3.5 border-b border-gray-200" style="background-color: var(--gl-navy);">
                <h3 class="text-xs md:text-sm font-bold text-white uppercase">Bài viết tư vấn</h3>
                <button type="button" onclick="hideArticleModal()" class="text-white hover:text-amber-300">
                    <i class="fa-solid fa-xmark text-lg"></i>
                </button>
            </div>
            <div id="article-modal-body" class="p-5 overflow-y-auto space-y-3 text-sm text-gray-700 leading-relaxed"></div>
        </div>
    </div>

    <!-- ======================================================================
         THÔNG BÁO TOAST THAY THẾ ALERT()
         ====================================================================== -->
    <div id="toast-box" class="fixed top-20 left-1/2 -translate-x-1/2 z-[120] hidden max-w-[92vw] px-5 py-3 rounded-lg shadow-xl text-white text-xs md:text-sm font-semibold text-center transition-all"
         style="background-color: var(--gl-navy);">
    </div>

    <!-- ======================================================================
         JAVASCRIPT: DỮ LIỆU SẢN PHẨM CHUẨN ẢNH GOOGLE DRIVE, SLIDER, GIỎ HÀNG
         ====================================================================== -->
    <script>
        /* ------------------------------------------------------------------
           1. HÀM XỬ LÝ LINK ẢNH GOOGLE DRIVE CÓ FALLBACK AN TOÀN
           ------------------------------------------------------------------ */
        function getDriveImageUrl(fileId) {
            return `https://drive.google.com/thumbnail?id=${fileId}&sz=w1000`;
        }

        function handleDriveImageError(imgEl, fallbackText) {
            const driveId = imgEl.getAttribute('data-drive-id');
            const retryStep = parseInt(imgEl.getAttribute('data-retry') || '0', 10);

            if (driveId && retryStep === 0) {
                imgEl.setAttribute('data-retry', '1');
                imgEl.src = `https://lh3.googleusercontent.com/d/${driveId}=w1000`;
            } else if (driveId && retryStep === 1) {
                imgEl.setAttribute('data-retry', '2');
                imgEl.src = `https://drive.google.com/uc?export=view&id=${driveId}`;
            } else {
                imgEl.onerror = null;
                const label = encodeURIComponent(fallbackText || 'Quảng Cáo Gia Linh');
                imgEl.src = `https://placehold.co/600x450/0F2744/FFFFFF?text=${label}`;
            }
        }

        /* ------------------------------------------------------------------
           2. DỮ LIỆU ĐẦY ĐỦ SẢN PHẨM & DỰ ÁN (ĐÚNG TÊN & ĐÚNG ID GOOGLE DRIVE)
           ------------------------------------------------------------------ */
        const PRODUCTS_DATA = [
            // === NHÓM 1: BẢNG HIỆU CHỮ NỔI ===
            {
                id: 'sp-1',
                category: 'chu-noi',
                subType: 'Chữ nổi Mica (có đèn / không đèn)',
                name: 'Chữ nổi mica vàng, viền inox vàng gương',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                oldPrice: 1350000,
                salePrice: 1150000,
                unit: '/m²',
                discount: 15,
                desc: 'Chữ nổi mặt Mica Đài Loan màu vàng xuyên sáng kết hợp viền Inox vàng gương sang trọng, có thể gắn đèn LED hắt sáng ban đêm cực nổi bật.'
            },
            {
                id: 'sp-2',
                category: 'chu-noi',
                subType: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                name: 'Chữ nổi inox vàng đồng 304',
                driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                oldPrice: 2600000,
                salePrice: 2200000,
                unit: '/m²',
                discount: 15,
                desc: 'Gia công từ Inox 304 cao cấp chống oxy hóa ngoài trời, bề mặt vàng đồng bóng sang trọng, phù hợp mặt tiền công ty, showroom, khách sạn.'
            },
            {
                id: 'sp-3',
                category: 'chu-noi',
                subType: 'Chữ nổi Tôn sơn tĩnh điện',
                name: 'Chữ Tôn Sơn Tĩnh Điện',
                driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                oldPrice: 1650000,
                salePrice: 1390000,
                unit: '/m²',
                discount: 16,
                desc: 'Chữ nổi tôn kẽm dày sơn tĩnh điện bền màu chịu nắng gió tốt, chuyên dùng cho bộ chữ kích thước lớn trên nóc tòa nhà, nhà xưởng.'
            },
            {
                id: 'sp-4',
                category: 'chu-noi',
                subType: 'Chữ nổi Alu',
                name: 'Chữ nổi Alu',
                driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                oldPrice: 1150000,
                salePrice: 950000,
                unit: '/m²',
                discount: 17,
                desc: 'Chữ nổi gia công từ tấm hợp kim nhôm Aluminium nhẹ, độ bền cao, đa dạng màu sắc, chi phí tối ưu cho cửa hàng và đại lý.'
            },

            // === NHÓM 2: BẢNG HIỆU HỘP ĐÈN ===
            {
                id: 'sp-5',
                category: 'hop-den',
                subType: 'Hộp đèn bạt Hiflex / bạt 3M',
                name: 'Hộp đèn in bạt Hiflex',
                driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                oldPrice: 680000,
                salePrice: 550000,
                unit: '/m²',
                discount: 19,
                desc: 'Hộp đèn khung sắt mạ kẽm căng bạt Hiflex in kỹ thuật số sắc nét, chiếu sáng đều bên trong, thi công nhanh và tiết kiệm.'
            },
            {
                id: 'sp-6',
                category: 'hop-den',
                subType: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                oldPrice: 1350000,
                salePrice: 1080000,
                unit: '/bộ',
                discount: 20,
                desc: 'Hộp đèn mica hút nổi 2 mặt kích thước 40cm x 60cm, khung nhôm định hình sơn tĩnh điện, in UV sắc nét, thu hút khách từ xa.'
            },
            {
                id: 'sp-7',
                category: 'hop-den',
                subType: 'Hộp đèn siêu mỏng (tranh điện)',
                name: 'Hộp đèn siêu mỏng',
                driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                oldPrice: 1450000,
                salePrice: 1200000,
                unit: '/bộ',
                discount: 17,
                desc: 'Tranh điện hộp đèn siêu mỏng nắp hít / nắp bật tinh tế, ánh sáng đều không chói, dễ dàng thay thế nội dung menu cho quán ăn, trà sữa, spa.'
            },
            {
                id: 'sp-8',
                category: 'hop-den',
                subType: 'Hộp đèn LED vẫy',
                name: 'Hộp Đèn LED Vẫy',
                driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                oldPrice: 1800000,
                salePrice: 1490000,
                unit: '/bộ',
                discount: 17,
                desc: 'Hộp đèn LED vẫy 2 mặt gắn vuông góc mặt tiền, hiệu ứng nhấp nháy nổi bật vào buổi tối, tiết kiệm điện năng và chống nước tốt.'
            },

            // === NHÓM 3: BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ ===
            {
                id: 'sp-9',
                category: 'led',
                subType: 'Bảng hiệu LED ma trận (chạy chữ)',
                name: 'Biển LED ma trận',
                driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                oldPrice: 2500000,
                salePrice: 2100000,
                unit: '/m²',
                discount: 16,
                desc: 'Biển LED ma trận chạy chữ 1 màu hoặc full color, thay đổi nội dung khuyến mãi linh hoạt qua điện thoại WiFi, độ sáng cao.'
            },
            {
                id: 'sp-10',
                category: 'led',
                subType: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                name: 'Thi công đèn Neon Sign LED',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                oldPrice: 1400000,
                salePrice: 1150000,
                unit: '/bộ',
                discount: 18,
                desc: 'Đèn LED Neon Sign dây silicon 12V uốn chữ nghệ thuật gắn nền mica trong, an toàn, không tỏa nhiệt, cực đẹp cho góc check-in.'
            },
            {
                id: 'sp-11',
                category: 'led',
                subType: 'Màn hình LED quảng cáo',
                name: 'Màn hình LED quảng cáo',
                driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                oldPrice: 14500000,
                salePrice: 12500000,
                unit: '/m²',
                discount: 14,
                desc: 'Thi công màn hình LED quảng cáo trong nhà và ngoài trời (P2.5, P3, P4, P5), trình chiếu video sắc nét, độ bền hoạt động liên tục.'
            },

            // === NHÓM 4: MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT ===
            {
                id: 'sp-12',
                category: 'mat-dung',
                subType: 'Ốp mặt dựng Alu (Aluminium)',
                name: 'Thi công tấm Alu',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                oldPrice: 750000,
                salePrice: 620000,
                unit: '/m²',
                discount: 17,
                desc: 'Ốp mặt dựng Aluminium phẳng đẹp, phay rãnh gấp góc sắc nét trên khung sắt hộp mạ kẽm chắc chắn, nâng tầm mặt tiền kinh doanh.'
            },
            {
                id: 'sp-13',
                category: 'mat-dung',
                subType: 'Vách ngăn CNC / Cắt khắc Laser',
                name: 'Vách ngăn CNC',
                driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                oldPrice: 1200000,
                salePrice: 980000,
                unit: '/m²',
                discount: 18,
                desc: 'Cắt CNC hoa văn trang trí trên chất liệu PVC Pima, MDF, Alu, Mica sắc nét cho văn phòng, nhà ở, spa, quán cafe.'
            },
            {
                id: 'sp-14',
                category: 'mat-dung',
                subType: 'Tranh dán tường, decal kính văn phòng',
                name: 'Tranh Dán Tường 3D',
                driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                oldPrice: 420000,
                salePrice: 350000,
                unit: '/m²',
                discount: 17,
                desc: 'In UV tranh dán tường 3D khổ lớn và decal mờ dán kính văn phòng, màu sắc sống động, chống ẩm mốc và dễ vệ sinh.'
            },

            // === NHÓM 5: DỊCH VỤ THEO NGÀNH NGHỀ ===
            {
                id: 'sp-15',
                category: 'nganh-nghe',
                subType: 'Bảng hiệu Spa / Thẩm mỹ viện',
                name: 'Bảng Quảng Cáo Spa',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                oldPrice: 6500000,
                salePrice: 5400000,
                unit: '/trọn gói',
                discount: 17,
                desc: 'Thiết kế thi công bảng hiệu Spa, Thẩm mỹ viện sang trọng với chữ nổi Inox vàng gương, nền Alu hoặc thanh lam sóng kết hợp đèn hắt chân.'
            },
            {
                id: 'sp-16',
                category: 'nganh-nghe',
                subType: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                name: 'Bảng hiệu Quán Cafe',
                driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                oldPrice: 5500000,
                salePrice: 4600000,
                unit: '/trọn gói',
                discount: 16,
                desc: 'Bảng hiệu Quán Cafe, Trà sữa, Nhà hàng phong cách hiện đại, kết hợp chữ nổi sáng đèn, hộp đèn hút nổi và đèn Neon Sign nổi bật.'
            },
            {
                id: 'sp-17',
                category: 'nganh-nghe',
                subType: 'Bảng hiệu Shop thời trang / Showroom',
                name: 'Bảng hiệu Shop thời trang',
                driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                oldPrice: 6000000,
                salePrice: 4950000,
                unit: '/trọn gói',
                discount: 18,
                desc: 'Thi công bảng hiệu Shop thời trang, Showroom tinh tế, chuẩn màu thương hiệu, tạo ấn tượng chuyên nghiệp ngay từ mặt tiền.'
            },
            {
                id: 'sp-18',
                category: 'nganh-nghe',
                subType: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                name: 'Bảng hiệu Công ty',
                driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                oldPrice: 4200000,
                salePrice: 3500000,
                unit: '/trọn gói',
                discount: 17,
                desc: 'Thiết kế thi công bảng hiệu Công ty, Văn phòng, Nhà xưởng, biển tên công ty Mica/Inox ăn mòn đúng quy chuẩn bền đẹp.'
            }
        ];

        const PROJECTS_DATA = [
            {
                id: 'da-1',
                category: 'du-an',
                subType: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                oldPrice: 9800000,
                salePrice: 8400000,
                unit: '/công trình',
                discount: 14,
                desc: 'Công trình hoàn thiện bảng hiệu mặt tiền kết hợp ốp mặt dựng Alu và chữ nổi sáng đèn cho Quán sữa chua cô Tây tại Đà Nẵng.'
            },
            {
                id: 'da-2',
                category: 'du-an',
                subType: 'Hộp đèn / LED vẫy',
                name: 'văn phòng bảo hiểm nhân thọ Hàn Quốc',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                oldPrice: 5200000,
                salePrice: 4400000,
                unit: '/công trình',
                discount: 15,
                desc: 'Thi công hệ thống hộp đèn quảng cáo và LED vẫy chuẩn nhận diện thương hiệu cho văn phòng bảo hiểm nhân thọ Hàn Quốc.'
            },
            {
                id: 'da-3',
                category: 'du-an',
                subType: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                oldPrice: 6800000,
                salePrice: 5750000,
                unit: '/công trình',
                discount: 15,
                desc: 'Thi công vách Backdrop quầy lễ tân văn phòng kết hợp logo chữ nổi sang trọng, nâng cao hình ảnh chuyên nghiệp khi đón khách.'
            },
            {
                id: 'da-4',
                category: 'du-an',
                subType: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                oldPrice: 4500000,
                salePrice: 3800000,
                unit: '/công trình',
                discount: 16,
                desc: 'Gia công lắp đặt bộ chữ nổi nghệ thuật và đèn Neon Sign tạo điểm nhấn ánh sáng độc đáo, sắc nét từng chi tiết.'
            }
        ];

        const ARTICLES_DATA = [
            {
                id: 'bv-1',
                title: 'Kinh nghiệm chọn chất liệu làm bảng hiệu quảng cáo bền đẹp tại Đà Nẵng',
                date: '20/12/2026',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                summary: 'Khí hậu biển Đà Nẵng có độ ẩm và gió cao, vì vậy chọn đúng chất liệu Alu, Inox 304 và Mica Đài Loan sẽ giúp bảng hiệu bền đẹp 5–10 năm.',
                content: 'Khi thi công bảng hiệu tại Đà Nẵng, yếu tố thời tiết nắng gió và hơi muối biển rất cần được tính toán kỹ. Quảng Cáo Gia Linh khuyến nghị sử dụng khung sắt mạ kẽm dày, tấm ốp Alu ngoài trời PVDF, chữ nổi Inox 304 chống gỉ hoặc Mica Đài Loan chính hãng kết hợp LED chống nước IP65. Nhờ đó bảng hiệu luôn giữ độ sáng bóng và ổn định lâu dài.'
            },
            {
                id: 'bv-2',
                title: 'So sánh chữ nổi Mica và chữ nổi Inox 304: Nên chọn loại nào?',
                date: '15/12/2026',
                driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                summary: 'Phân tích ưu nhược điểm về độ bền, hiệu ứng ánh sáng ban đêm và chi phí giữa chữ nổi Mica và Inox 304 để bạn dễ lựa chọn.',
                content: 'Chữ nổi Mica có ưu điểm đa dạng màu sắc, xuyên sáng mặt chữ rực rỡ vào ban đêm và chi phí rất hợp lý. Trong khi đó, chữ nổi Inox 304 vàng gương hoặc trắng xước mang lại vẻ đẳng cấp, độ bền vượt trội. Giải pháp được ưa chuộng nhất hiện nay là chữ nổi mặt Mica viền Inox vàng gương – vừa sang trọng ban ngày vừa sáng rực ban đêm.'
            },
            {
                id: 'bv-3',
                title: 'Xu hướng bảng hiệu Spa, Quán Cafe thu hút khách nhìn từ xa',
                date: '10/12/2026',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                summary: 'Kết hợp mặt dựng tối giản, hộp đèn mica hút nổi 40x60cm và đèn LED Neon Sign đang là lựa chọn hàng đầu của các chủ quán.',
                content: 'Để nổi bật giữa khu phố kinh doanh sầm uất, bảng hiệu Spa và Quán Cafe cần bố cục tinh gọn, phông chữ dễ đọc và ánh sáng ấm áp. Việc bổ sung thêm một chiếc hộp đèn hút nổi mica gắn vuông góc mặt tiền sẽ giúp khách đi đường dễ dàng nhận diện quán từ hai chiều.'
            },
            {
                id: 'bv-4',
                title: 'Quy trình khảo sát, thiết kế & thi công bảng hiệu tại Quảng Cáo Gia Linh',
                date: '05/12/2026',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                summary: '4 bước làm việc minh bạch từ khảo sát đo đạc, gửi thiết kế 3D, gia công tại xưởng đến lắp đặt nghiệm thu bảo hành.',
                content: 'Bước 1: Tiếp nhận yêu cầu và khảo sát đo đạc thực tế miễn phí. Bước 2: Tư vấn chất liệu, lên thiết kế phối cảnh và báo giá chi tiết không phát sinh. Bước 3: Gia công trực tiếp tại xưởng Quảng Cáo Gia Linh bằng máy CNC – Laser. Bước 4: Lắp đặt an toàn, bàn giao nghiệm thu và kích hoạt chế độ bảo hành.'
            }
        ];

        const ALL_ITEMS = [...PRODUCTS_DATA, ...PROJECTS_DATA];

        /* ------------------------------------------------------------------
           3. HÀM FORMAT TIỀN VNĐ & RENDER THẺ SẢN PHẨM CHUẨN FLATSOME
           ------------------------------------------------------------------ */
        function formatVND(num) {
            return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
        }

        function createFlatsomeCardHTML(item) {
            const safeName = item.name.replace(/'/g, "\\'");
            return `
                <article class="product-card" data-item-id="${item.id}">
                    <!-- Ảnh sản phẩm + % giảm giá chuẩn Flatsome góc trái bên trên -->
                    <div class="product-thumb-box cursor-pointer" onclick="openProductModal('${item.id}')">
                        <span class="flatsome-sale-badge">-${item.discount}%</span>
                        <img
                            src="${getDriveImageUrl(item.driveId)}"
                            data-drive-id="${item.driveId}"
                            alt="${item.name}"
                            loading="lazy"
                            onerror="handleDriveImageError(this, '${safeName}')"
                        >
                    </div>

                    <!-- Thông tin sản phẩm gọn gàng, tên nhỏ chuẩn Flatsome, không tràn/cắt chữ -->
                    <div class="p-2.5 md:p-3.5 flex flex-col flex-1 justify-between">
                        <div>
                            <p class="text-[10.5px] md:text-[11px] text-gray-500 mb-1 leading-snug break-words">${item.subType}</p>
                            <h3 class="flatsome-product-title cursor-pointer" onclick="openProductModal('${item.id}')">
                                ${item.name}
                            </h3>
                        </div>

                        <div class="pt-1.5 border-t border-gray-100 mt-2">
                            <!-- Giá gốc gạch ngang & giá giảm chuẩn Flatsome -->
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2">
                                <span class="text-[11px] text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
                                <span class="text-[13px] md:text-[14px] font-extrabold" style="color: var(--gl-primary);">
                                    ${formatVND(item.salePrice)}<span class="text-[10px] font-medium text-gray-500">${item.unit}</span>
                                </span>
                            </div>

                            <!-- Nút hành động gọn đẹp trên 2 cột mobile -->
                            <div class="flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${item.id}')"
                                    class="flex-1 py-1.5 px-2 rounded text-[11px] font-bold text-white transition hover:brightness-110 text-center"
                                    style="background-color: var(--gl-navy);">
                                    <i class="fa-solid fa-cart-plus mr-1"></i>Báo giá
                                </button>
                                <button type="button" onclick="openProductModal('${item.id}')"
                                    aria-label="Xem chi tiết ${item.name}"
                                    class="py-1.5 px-2.5 rounded text-[11px] font-semibold border border-gray-300 text-gray-700 hover:border-[#C81E2B] hover:text-[#C81E2B] transition">
                                    Xem
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        function renderAllSections() {
            const mapGroups = {
                'chu-noi': document.getElementById('grid-chu-noi'),
                'hop-den': document.getElementById('grid-hop-den'),
                'led': document.getElementById('grid-led'),
                'mat-dung': document.getElementById('grid-mat-dung'),
                'nganh-nghe': document.getElementById('grid-nganh-nghe')
            };

            Object.keys(mapGroups).forEach(catKey => {
                const list = PRODUCTS_DATA.filter(p => p.category === catKey);
                mapGroups[catKey].innerHTML = list.map(createFlatsomeCardHTML).join('');
            });

            // Render Dự án đã làm
            document.getElementById('grid-du-an').innerHTML = PROJECTS_DATA.map(createFlatsomeCardHTML).join('');

            // Render Tin tức trang chủ
            document.getElementById('grid-tin-tuc').innerHTML = ARTICLES_DATA.map(art => `
                <article class="bg-white rounded-lg border border-gray-200 overflow-hidden flex flex-col hover:shadow-md transition cursor-pointer" onclick="openArticleModal('${art.id}')">
                    <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
                        <img
                            src="${getDriveImageUrl(art.driveId)}"
                            data-drive-id="${art.driveId}"
                            alt="${art.title}"
                            loading="lazy"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            onerror="handleDriveImageError(this, 'TIN TUC')"
                        >
                    </div>
                    <div class="p-3.5 flex flex-col flex-1 justify-between">
                        <div>
                            <div class="text-[11px] text-gray-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${art.date}</div>
                            <h3 class="text-xs md:text-sm font-bold text-gray-800 leading-snug mb-1.5 hover:text-[#C81E2B] transition">${art.title}</h3>
                            <p class="text-xs text-gray-600 leading-relaxed">${art.summary}</p>
                        </div>
                        <div class="pt-3 mt-2 border-t border-gray-100 text-xs font-bold" style="color: var(--gl-primary);">
                            Đọc chi tiết <i class="fa-solid fa-arrow-right text-[10px] ml-1"></i>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        /* ------------------------------------------------------------------
           4. SLIDER BANNER TỰ TRƯỢT 3 GIÂY (3000ms) + HỖ TRỢ VUỐT MOBILE
           ------------------------------------------------------------------ */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderTimer = null;

        function updateSliderUI() {
            const track = document.getElementById('hero-track');
            track.style.transform = `translateX(-${currentSlide * 100}%)`;

            for (let i = 0; i < totalSlides; i++) {
                const dot = document.getElementById(`dot-${i}`);
                if (dot) {
                    if (i === currentSlide) {
                        dot.className = 'w-6 h-2 rounded-full bg-white transition-all';
                    } else {
                        dot.className = 'w-2.5 h-2 rounded-full bg-white/45 transition-all';
                    }
                }
            }
        }

        function nextSlide() {
            currentSlide = (currentSlide + 1) % totalSlides;
            updateSliderUI();
        }

        function prevSlide() {
            currentSlide = (currentSlide - 1 + totalSlides) % totalSlides;
            updateSliderUI();
        }

        function goToSlide(index) {
            currentSlide = index;
            updateSliderUI();
            restartSlider();
        }

        function startSlider() {
            if (sliderTimer) clearInterval(sliderTimer);
            sliderTimer = setInterval(nextSlide, 3000); // Tự trượt đúng 3 giây
        }

        function pauseSlider() {
            if (sliderTimer) clearInterval(sliderTimer);
        }

        function resumeSlider() {
            startSlider();
        }

        function restartSlider() {
            pauseSlider();
            startSlider();
        }

        // Hỗ trợ vuốt cảm ứng trên điện thoại
        (function initSliderTouch() {
            const sliderEl = document.getElementById('hero-slider');
            let touchStartX = 0;
            sliderEl.addEventListener('touchstart', (e) => {
                touchStartX = e.changedTouches[0].screenX;
                pauseSlider();
            }, { passive: true });

            sliderEl.addEventListener('touchend', (e) => {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (Math.abs(diff) > 40) {
                    if (diff < 0) nextSlide();
                    else prevSlide();
                }
                resumeSlider();
            }, { passive: true });
        })();

        /* ------------------------------------------------------------------
           5. TÌM KIẾM SẢN PHẨM NHANH TRÊN HEADER
           ------------------------------------------------------------------ */
        function handleSearchSubmit(e) {
            e.preventDefault();
            const keyword = document.getElementById('search-input').value.trim().toLowerCase();
            const section = document.getElementById('search-results-section');
            const grid = document.getElementById('search-results-grid');
            const label = document.getElementById('search-keyword-label');

            if (!keyword) {
                section.classList.add('hidden');
                return;
            }

            const matched = ALL_ITEMS.filter(item =>
                item.name.toLowerCase().includes(keyword) ||
                item.subType.toLowerCase().includes(keyword) ||
                item.desc.toLowerCase().includes(keyword)
            );

            label.textContent = `"${document.getElementById('search-input').value.trim()}" (${matched.length} sản phẩm)`;
            if (matched.length > 0) {
                grid.innerHTML = matched.map(createFlatsomeCardHTML).join('');
            } else {
                grid.innerHTML = `<div class="col-span-full text-center py-6 text-sm text-gray-500">Không tìm thấy mẫu bảng hiệu phù hợp. Quý khách vui lòng gọi Hotline <strong>0966.876.443</strong> để được tư vấn trực tiếp.</div>`;
            }

            section.classList.remove('hidden');
            section.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        function clearSearch() {
            document.getElementById('search-input').value = '';
            document.getElementById('search-results-section').classList.add('hidden');
        }

        /* ------------------------------------------------------------------
           6. GIỎ HÀNG BÁO GIÁ (CART) & QUICK VIEW MODAL
           ------------------------------------------------------------------ */
        let cart = [];

        function addToCart(itemId) {
            const item = ALL_ITEMS.find(x => x.id === itemId);
            if (!item) return;

            const existing = cart.find(c => c.id === itemId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...item, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${item.name}" vào giỏ hàng báo giá`);
        }

        function removeFromCart(itemId) {
            cart = cart.filter(c => c.id !== itemId);
            updateCartUI();
        }

        function changeCartQty(itemId, delta) {
            const found = cart.find(c => c.id === itemId);
            if (!found) return;
            found.qty += delta;
            if (found.qty <= 0) {
                removeFromCart(itemId);
            } else {
                updateCartUI();
            }
        }

        function updateCartUI() {
            const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
            const totalPrice = cart.reduce((sum, i) => sum + (i.salePrice * i.qty), 0);

            document.getElementById('cart-count-badge').textContent = totalQty;
            document.getElementById('cart-total-price').textContent = formatVND(totalPrice);

            const container = document.getElementById('cart-items-container');
            if (cart.length === 0) {
                container.innerHTML = `<div class="text-center py-12 text-xs text-gray-500">Chưa có sản phẩm nào trong giỏ hàng báo giá.</div>`;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-gray-200 bg-white">
                    <img src="${getDriveImageUrl(item.driveId)}" data-drive-id="${item.driveId}" alt="${item.name}"
                         class="w-16 h-16 rounded object-cover flex-shrink-0"
                         onerror="handleDriveImageError(this, 'SP')">
                    <div class="flex-1 min-w-0">
                        <h4 class="text-xs font-bold text-gray-800 leading-snug break-words">${item.name}</h4>
                        <div class="text-xs font-bold mt-1" style="color: var(--gl-primary);">${formatVND(item.salePrice)} <span class="text-[10px] text-gray-400 font-normal">${item.unit}</span></div>
                        <div class="flex items-center justify-between mt-2">
                            <div class="inline-flex items-center border border-gray-300 rounded overflow-hidden">
                                <button type="button" onclick="changeCartQty('${item.id}', -1)" class="px-2 py-0.5 text-xs hover:bg-gray-100">-</button>
                                <span class="px-2.5 py-0.5 text-xs font-semibold">${item.qty}</span>
                                <button type="button" onclick="changeCartQty('${item.id}', 1)" class="px-2 py-0.5 text-xs hover:bg-gray-100">+</button>
                            </div>
                            <button type="button" onclick="removeFromCart('${item.id}')" class="text-xs text-gray-400 hover:text-red-600">
                                <i class="fa-solid fa-trash-can"></i>
                            </button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCartModal() {
            updateCartUI();
            const modal = document.getElementById('cart-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function hideCartModal() {
            const modal = document.getElementById('cart-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function closeCartModal(e) {
            if (e.target.id === 'cart-modal') hideCartModal();
        }

        function checkoutToQuoteForm() {
            if (cart.length > 0) {
                const summaryText = cart.map(c => `${c.name} (SL: ${c.qty})`).join(', ');
                document.getElementById('q-note').value = `Yêu cầu báo giá các hạng mục: ${summaryText}`;
            }
            hideCartModal();
            document.getElementById('bao-gia').scrollIntoView({ behavior: 'smooth' });
        }

        // Modal Chi tiết sản phẩm
        function openProductModal(itemId) {
            const item = ALL_ITEMS.find(x => x.id === itemId);
            if (!item) return;

            document.getElementById('product-modal-body').innerHTML = `
                <div class="relative bg-gray-100 aspect-[4/3] md:aspect-auto">
                    <span class="flatsome-sale-badge">-${item.discount}%</span>
                    <img src="${getDriveImageUrl(item.driveId)}" data-drive-id="${item.driveId}" alt="${item.name}"
                         class="w-full h-full object-cover"
                         onerror="handleDriveImageError(this, 'GIA LINH')">
                </div>
                <div class="p-5 flex flex-col justify-between space-y-4">
                    <div class="space-y-2">
                        <p class="text-[11px] font-semibold uppercase tracking-wide text-gray-500">${item.subType}</p>
                        <h3 class="text-base md:text-lg font-extrabold text-gray-900 leading-snug">${item.name}</h3>
                        <div class="flex items-baseline gap-2 pt-1">
                            <span class="text-xs text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
                            <span class="text-lg font-extrabold" style="color: var(--gl-primary);">${formatVND(item.salePrice)}<span class="text-xs text-gray-500 font-medium">${item.unit}</span></span>
                        </div>
                        <p class="text-xs md:text-sm text-gray-600 leading-relaxed pt-1">${item.desc}</p>
                        <div class="text-xs text-gray-600 bg-gray-50 p-3 rounded-lg border border-gray-100 space-y-1">
                            <div><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Khảo sát đo đạc tận nơi tại Đà Nẵng</div>
                            <div><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Thiết kế duyệt mẫu trước khi sản xuất</div>
                            <div><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Hotline tư vấn: <strong>0966.876.443</strong></div>
                        </div>
                    </div>
                    <div class="flex gap-2">
                        <button type="button" onclick="addToCart('${item.id}'); hideProductModal();"
                            class="flex-1 py-2.5 rounded-lg text-xs font-bold uppercase text-white transition hover:brightness-110"
                            style="background-color: var(--gl-primary);">
                            <i class="fa-solid fa-cart-plus mr-1"></i>Thêm vào giỏ báo giá
                        </button>
                        <a href="https://zalo.me/0966876443" target="_blank" rel="noopener noreferrer"
                           class="py-2.5 px-4 rounded-lg text-xs font-bold uppercase text-white bg-[#0068FF] hover:opacity-90 flex items-center">
                            Zalo
                        </a>
                    </div>
                </div>
            `;

            const modal = document.getElementById('product-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function hideProductModal() {
            const modal = document.getElementById('product-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function closeProductModal(e) {
            if (e.target.id === 'product-modal') hideProductModal();
        }

        // Modal Bài viết Tin tức
        function openArticleModal(artId) {
            const art = ARTICLES_DATA.find(a => a.id === artId);
            if (!art) return;

            document.getElementById('article-modal-body').innerHTML = `
                <img src="${getDriveImageUrl(art.driveId)}" data-drive-id="${art.driveId}" alt="${art.title}"
                     class="w-full max-h-64 object-cover rounded-lg"
                     onerror="handleDriveImageError(this, 'TIN TUC')">
                <div class="text-xs text-gray-400"><i class="fa-regular fa-calendar mr-1"></i>${art.date} — Quảng Cáo Gia Linh</div>
                <h4 class="text-base md:text-lg font-extrabold text-gray-900 leading-snug">${art.title}</h4>
                <p class="font-medium text-gray-800">${art.summary}</p>
                <p>${art.content}</p>
                <div class="p-3.5 rounded-lg bg-gray-50 border border-gray-200 text-xs">
                    Cần tư vấn thiết kế &amp; thi công bảng hiệu tại Đà Nẵng? Liên hệ ngay <strong>Quảng Cáo Gia Linh</strong> – Hotline/Zalo: <a href="tel:0966876443" class="font-bold text-[#C81E2B]">0966.876.443</a> – Địa chỉ: 223/84 Ông Ích Khiêm, Hải Châu, Đà Nẵng.
                </div>
            `;

            const modal = document.getElementById('article-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function hideArticleModal() {
            const modal = document.getElementById('article-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function closeArticleModal(e) {
            if (e.target.id === 'article-modal') hideArticleModal();
        }

        /* ------------------------------------------------------------------
           7. FORM BÁO GIÁ, MENU MOBILE & TOAST THÔNG BÁO
           ------------------------------------------------------------------ */
        function selectQuoteService(serviceName) {
            const selectEl = document.getElementById('q-service');
            let matched = false;
            for (let i = 0; i < selectEl.options.length; i++) {
                if (selectEl.options[i].value.toLowerCase().includes(serviceName.toLowerCase().slice(0, 12))) {
                    selectEl.selectedIndex = i;
                    matched = true;
                    break;
                }
            }
            if (!matched) {
                document.getElementById('q-note').value = `Quan tâm hạng mục: ${serviceName}`;
            }
            document.getElementById('bao-gia').scrollIntoView({ behavior: 'smooth' });
        }

        function filterProjectHighlight(projectName) {
            setTimeout(() => {
                const cards = document.querySelectorAll('#grid-du-an .product-card');
                cards.forEach(c => {
                    c.style.boxShadow = '';
                    if (c.textContent.toLowerCase().includes(projectName.toLowerCase())) {
                        c.style.boxShadow = '0 0 0 3px #C81E2B';
                        setTimeout(() => { c.style.boxShadow = ''; }, 2400);
                    }
                });
            }, 400);
        }

        function handleQuoteSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('q-name').value.trim();
            const phone = document.getElementById('q-phone').value.trim();
            if (!name || !phone) {
                showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại.');
                return;
            }
            showToast(`Cảm ơn ${name}! Quảng Cáo Gia Linh đã nhận yêu cầu và sẽ gọi lại số ${phone} sớm nhất.`);
            document.getElementById('quote-form').reset();
        }

        let toastTimeout = null;
        function showToast(msg) {
            const box = document.getElementById('toast-box');
            box.textContent = msg;
            box.classList.remove('hidden');
            if (toastTimeout) clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                box.classList.add('hidden');
            }, 3400);
        }

        // Điều khiển Mobile Drawer
        document.getElementById('mobile-menu-open').addEventListener('click', () => {
            document.getElementById('mobile-drawer-overlay').classList.remove('hidden');
            document.getElementById('mobile-drawer').classList.remove('-translate-x-full');
        });

        function closeMobileMenu() {
            document.getElementById('mobile-drawer-overlay').classList.add('hidden');
            document.getElementById('mobile-drawer').classList.add('-translate-x-full');
        }

        function toggleMobileSub(id) {
            const el = document.getElementById(id);
            el.classList.toggle('hidden');
        }

        /* ------------------------------------------------------------------
           8. KHỞI TẠO KHI TẢI TRANG
           ------------------------------------------------------------------ */
        window.onload = function () {
            renderAllSections();
            updateSliderUI();
            startSlider();
        };
    </script>
</body>
</html>

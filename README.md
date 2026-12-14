<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="theme-color" content="#0f172a">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="İtfaiye Portal-A">
    <meta name="mobile-web-app-capable" content="yes">
    <title>Murat ORTAÇ İtfaiye Portal-A</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --sidebar-bg: #0f172a;
            --sidebar-accent: #1e293b;
            --fire-red: #dc2626;
            --fire-red-dark: #991b1b;
            --fire-amber: #f59e0b;
            --bg-main: #f1f5f9;
            --topbar-bg: #ffffff;
            --text-dark: #0f172a;
            --text-muted: #64748b;
            --border-light: #e2e8f0;
            --sidebar-width: 260px;
            --sidebar-collapsed-width: 74px;
            --safe-top: env(safe-area-inset-top, 0px);
            --safe-bottom: env(safe-area-inset-bottom, 0px);
            --safe-left: env(safe-area-inset-left, 0px);
            --safe-right: env(safe-area-inset-right, 0px);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }

        ::-webkit-scrollbar-track {
            background: transparent;
        }

        ::-webkit-scrollbar-thumb {
            background: rgba(100, 116, 139, 0.35);
            border-radius: 999px;
        }

        ::-webkit-scrollbar-thumb:hover {
            background: rgba(100, 116, 139, 0.6);
        }

        html, body {
            background-color: var(--bg-main);
            color: var(--text-dark);
            height: 100%;
            width: 100%;
            margin: 0 !important;
            padding: 0 !important;
            max-width: none !important;
            overflow: hidden;
            overscroll-behavior: none;
        }

        .app-shell {
            position: fixed;
            inset: 0;
            display: flex;
            flex-direction: row;
            width: 100vw !important;
            height: 100vh !important;
            height: 100dvh !important;
            max-width: none !important;
            overflow: hidden;
            z-index: 1;
        }

        button:active, .module-card:active, .ops-card:active, .call-btn:active {
            transform: scale(0.98);
        }

        /* PORTAL GİRİŞ KİLİDİ EKRANI */
        #portal-lock-screen {
            position: fixed;
            inset: 0;
            background: radial-gradient(circle at top right, #7f1d1d 0%, #0f172a 68%);
            z-index: 9999;
            display: none;
            align-items: center;
            justify-content: center;
            padding: calc(20px + var(--safe-top)) calc(20px + var(--safe-right)) calc(20px + var(--safe-bottom)) calc(20px + var(--safe-left));
        }

        .lock-box {
            background: #ffffff;
            border-top: 6px solid var(--fire-red);
            border-radius: 24px;
            padding: 32px 26px;
            width: 100%;
            max-width: 410px;
            text-align: center;
            box-shadow: 0 25px 60px rgba(0, 0, 0, 0.5);
        }

        .lock-icon {
            width: 66px;
            height: 66px;
            background: #fef2f2;
            color: var(--fire-red);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 30px;
            margin: 0 auto 14px;
            border: 2px solid #fecaca;
        }

        /* SOL MENÜ */
        .sidebar {
            width: var(--sidebar-width);
            min-width: var(--sidebar-width);
            background-color: var(--sidebar-bg);
            color: #fff;
            display: flex;
            flex-direction: column;
            height: 100%;
            transition: width 0.25s ease, min-width 0.25s ease, transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
            z-index: 1000;
            box-shadow: 4px 0 24px rgba(0, 0, 0, 0.2);
            padding-top: var(--safe-top);
            padding-left: var(--safe-left);
        }

        .sidebar.collapsed {
            width: var(--sidebar-collapsed-width);
            min-width: var(--sidebar-collapsed-width);
        }

        .sidebar.collapsed .brand-title,
        .sidebar.collapsed .nav-item span,
        .sidebar.collapsed .btn-text {
            display: none;
        }

        .sidebar.collapsed .brand-header {
            justify-content: center;
            padding: 18px 10px;
        }

        .sidebar.collapsed .nav-item {
            justify-content: center;
            padding: 14px 0;
        }

        .sidebar.collapsed .call-btn,
        .sidebar.collapsed .admin-btn {
            padding: 12px 0;
        }

        .brand-header {
            padding: 16px;
            background: linear-gradient(135deg, #dc2626 0%, #7f1d1d 100%);
            display: flex;
            align-items: center;
            gap: 12px;
            border-bottom: 2px solid rgba(251, 191, 36, 0.45);
        }

        .brand-logo {
            width: 44px;
            height: 44px;
            background: #ffffff;
            color: var(--fire-red);
            border-radius: 13px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 21px;
            flex-shrink: 0;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.22);
        }

        .brand-title h1 {
            font-size: 15px;
            font-weight: 900;
            color: #ffffff;
            line-height: 1.2;
            white-space: nowrap;
        }

        .brand-title span {
            font-size: 11px;
            color: #fde047;
            font-weight: 700;
            letter-spacing: 0.8px;
            text-transform: uppercase;
            display: block;
            margin-top: 2px;
        }

        .nav-menu {
            flex: 1;
            overflow-y: auto;
            -webkit-overflow-scrolling: touch;
            padding: 12px 10px;
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        .nav-item {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 13px 14px;
            border-radius: 13px;
            color: #cbd5e1;
            font-weight: 600;
            font-size: 13.5px;
            cursor: pointer;
            transition: all 0.18s ease;
            border: none;
            background: transparent;
            width: 100%;
            text-align: left;
            white-space: nowrap;
            min-height: 46px;
        }

        .nav-item i {
            width: 22px;
            text-align: center;
            font-size: 16px;
            color: var(--fire-amber);
            flex-shrink: 0;
        }

        .nav-item:hover {
            background-color: var(--sidebar-accent);
            color: #ffffff;
        }

        .nav-item.active {
            background: linear-gradient(90deg, var(--fire-red) 0%, #b91c1c 100%);
            color: #ffffff;
            box-shadow: 0 4px 14px rgba(220, 38, 38, 0.45);
        }

        .nav-item.active i {
            color: #ffffff;
        }

        .sidebar-footer {
            padding: 12px 10px calc(12px + var(--safe-bottom)) 10px;
            border-top: 1px solid #1e293b;
            display: flex;
            flex-direction: column;
            gap: 8px;
            background: #090d16;
        }

        .call-btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            background: linear-gradient(135deg, #16a34a 0%, #15803d 100%);
            color: white;
            text-decoration: none;
            padding: 12px;
            border-radius: 12px;
            font-weight: 700;
            font-size: 13.5px;
            min-height: 44px;
            box-shadow: 0 4px 12px rgba(22, 163, 74, 0.3);
        }

        .admin-btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            background-color: #1e293b;
            color: #fbbf24;
            border: 1px solid #334155;
            padding: 11px;
            border-radius: 12px;
            font-weight: 700;
            font-size: 13px;
            cursor: pointer;
            min-height: 44px;
        }

        .admin-btn:hover, .admin-btn.active {
            background-color: #fbbf24;
            color: #0f172a;
        }

        /* ANA İÇERİK ALANI */
        .main-content {
            flex: 1;
            display: flex;
            flex-direction: column;
            height: 100%;
            width: 100%;
            min-width: 0;
            background-color: var(--bg-main);
            position: relative;
        }

        .top-bar {
            min-height: calc(54px + var(--safe-top));
            padding: calc(8px + var(--safe-top)) calc(14px + var(--safe-right)) 8px calc(14px + var(--safe-left));
            background-color: var(--topbar-bg);
            border-bottom: 1px solid var(--border-light);
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            box-shadow: 0 2px 10px rgba(15, 23, 42, 0.04);
        }

        .top-left {
            display: flex;
            align-items: center;
            gap: 8px;
            min-width: 0;
        }

        .toggle-btn {
            background: #f1f5f9;
            color: var(--text-dark);
            border: 1px solid #cbd5e1;
            width: 38px;
            height: 38px;
            border-radius: 11px;
            font-size: 15px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .back-btn {
            background: #0f172a;
            color: #ffffff;
            border: 1px solid #0f172a;
            height: 38px;
            padding: 0 12px;
            border-radius: 11px;
            font-size: 12.5px;
            font-weight: 800;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            flex-shrink: 0;
            white-space: nowrap;
            transition: all 0.18s ease;
        }

        .back-btn:hover {
            background: var(--fire-red);
            border-color: var(--fire-red);
        }

        .active-tab-badge {
            display: flex;
            align-items: center;
            gap: 8px;
            background: #fef2f2;
            border: 1px solid #fecaca;
            padding: 6px 14px;
            border-radius: 999px;
            min-width: 0;
        }

        .pulse-dot {
            width: 9px;
            height: 9px;
            background-color: var(--fire-red);
            border-radius: 50%;
            flex-shrink: 0;
            animation: pulseGlow 1.8s infinite;
        }

        @keyframes pulseGlow {
            0% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.6); }
            70% { box-shadow: 0 0 0 7px rgba(220, 38, 38, 0); }
            100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0); }
        }

        #current-page-title {
            font-size: 13.5px;
            font-weight: 800;
            color: var(--fire-red-dark);
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .top-actions {
            display: flex;
            gap: 8px;
            flex-shrink: 0;
        }

        .action-btn {
            background: #ffffff;
            color: var(--text-dark);
            border: 1px solid #cbd5e1;
            padding: 7px 12px;
            border-radius: 10px;
            font-size: 12px;
            font-weight: 700;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            text-decoration: none;
            white-space: nowrap;
            min-height: 36px;
        }

        .action-btn.primary-action {
            background: var(--fire-red);
            color: #ffffff;
            border-color: var(--fire-red);
        }

        /* İÇERİK GÖRÜNTÜLEYİCİ */
        .content-viewer {
            flex: 1;
            position: relative;
            width: 100%;
            height: 100%;
            background: var(--bg-main);
            overflow: hidden;
        }

        iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100% !important;
            height: 100% !important;
            border: none !important;
            display: none;
            background: #ffffff;
        }

        /* ACİL DURUM TELEFONLARI EKRANI */
        #emergency-phones-view {
            display: none;
            position: absolute;
            inset: 0;
            overflow-y: auto;
            -webkit-overflow-scrolling: touch;
            padding: 22px 18px calc(30px + var(--safe-bottom)) 18px;
            background: var(--bg-main);
            z-index: 15;
        }

        .emergency-header-card {
            max-width: 500px;
            margin: 0 auto 14px auto;
            background: #ffffff;
            border: 1px solid var(--border-light);
            border-top: 4px solid var(--fire-red);
            border-radius: 14px;
            padding: 14px 16px;
            box-shadow: 0 2px 8px rgba(15, 23, 42, 0.05);
        }

        .emergency-header-card h2 {
            font-size: 16px;
            font-weight: 800;
            color: var(--text-dark);
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 4px;
        }

        .emergency-header-card h2 i {
            color: var(--fire-red);
        }

        .emergency-header-card p {
            font-size: 12.5px;
            color: var(--text-muted);
        }

        .sabit-hatlar {
            display: flex;
            flex-direction: column;
            gap: 10px;
            max-width: 500px;
            margin: 0 auto;
            font-family: sans-serif;
        }

        .hat-kart {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            padding: 12px 16px;
            border-radius: 8px;
            color: #ffffff;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }

        .hat-bilgi {
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: bold;
            font-size: 14px;
            line-height: 1.3;
        }

        .btn-ara {
            background-color: #ffffff;
            color: #333333;
            padding: 6px 16px;
            border-radius: 6px;
            text-decoration: none;
            font-weight: bold;
            font-size: 13px;
            transition: background-color 0.2s, color 0.2s;
            white-space: nowrap;
            flex-shrink: 0;
        }

        .btn-ara:hover {
            background-color: #222222;
            color: #ffffff;
        }

        /* Renk Tanımlamaları */
        .btn-ihbar { background-color: #d9534f; }
        .btn-itfaiye { background-color: #f0ad4e; }
        .btn-elektrik { background-color: #0275d8; }
        .btn-dogalgaz { background-color: #5cb85c; }
        .btn-aksa { background-color: #e67e22; }
        .btn-afad { background-color: #d35400; }
        .btn-altyapi { background-color: #17a2b8; }
        .btn-kepce { background-color: #6c757d; }
        .btn-fatih { background-color: #6f42c1; }
        .btn-Mrtortc { background-color: #77697d; }

        /* İTFAİYE ANA EKRAN TASARIMI */
        #home-dashboard {
            position: absolute;
            inset: 0;
            overflow-y: auto;
            -webkit-overflow-scrolling: touch;
            padding: 20px 20px calc(28px + var(--safe-bottom)) 20px;
            background:
                radial-gradient(circle at 95% 5%, rgba(220, 38, 38, 0.08) 0%, transparent 45%),
                radial-gradient(circle at 5% 95%, rgba(245, 158, 11, 0.08) 0%, transparent 45%),
                #f1f5f9;
        }

        .home-wrapper {
            max-width: 1280px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .fire-hero {
            position: relative;
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 48%, #7f1d1d 100%);
            border-radius: 24px;
            padding: 24px 26px;
            color: #ffffff;
            overflow: hidden;
            box-shadow: 0 18px 40px rgba(15, 23, 42, 0.22);
            border-bottom: 5px solid var(--fire-amber);
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 20px;
            flex-wrap: wrap;
        }

        .hero-stripe {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 6px;
            background: repeating-linear-gradient(
                -45deg,
                #dc2626,
                #dc2626 14px,
                #f59e0b 14px,
                #f59e0b 28px
            );
        }

        .hero-left {
            display: flex;
            align-items: center;
            gap: 18px;
            z-index: 1;
        }

        .fire-emblem {
            width: 68px;
            height: 68px;
            border-radius: 20px;
            background: linear-gradient(145deg, #ef4444 0%, #991b1b 100%);
            border: 3px solid #fbbf24;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 32px;
            color: #ffffff;
            flex-shrink: 0;
            box-shadow: 0 12px 26px rgba(220, 38, 38, 0.45);
        }

        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 7px;
            background: rgba(22, 163, 74, 0.24);
            border: 1px solid rgba(74, 222, 128, 0.55);
            color: #86efac;
            padding: 4px 12px;
            border-radius: 999px;
            font-size: 11px;
            font-weight: 800;
            letter-spacing: 0.6px;
            text-transform: uppercase;
            margin-bottom: 8px;
        }

        .hero-badge .dot {
            width: 8px;
            height: 8px;
            background: #22c55e;
            border-radius: 50%;
            box-shadow: 0 0 8px #22c55e;
        }

        .hero-title {
            font-size: 22px;
            font-weight: 900;
            letter-spacing: -0.3px;
            line-height: 1.2;
            margin-bottom: 5px;
        }

        .hero-sub {
            font-size: 13px;
            color: #cbd5e1;
            font-weight: 500;
        }

        .hero-right {
            display: flex;
            align-items: center;
            gap: 14px;
            z-index: 1;
            flex-wrap: wrap;
        }

        .clock-card {
            background: rgba(15, 23, 42, 0.72);
            border: 1px solid rgba(255, 255, 255, 0.16);
            backdrop-filter: blur(8px);
            padding: 13px 18px;
            border-radius: 18px;
            text-align: right;
            min-width: 175px;
        }

        .clock-time {
            font-size: 24px;
            font-weight: 900;
            color: #fbbf24;
            letter-spacing: 1px;
            line-height: 1.1;
        }

        .clock-date {
            font-size: 12px;
            color: #e2e8f0;
            margin-top: 4px;
            font-weight: 600;
        }

        .section-heading {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            flex-wrap: wrap;
        }

        .section-heading h3 {
            font-size: 14.5px;
            font-weight: 800;
            color: #0f172a;
            display: flex;
            align-items: center;
            gap: 8px;
            text-transform: uppercase;
            letter-spacing: 0.4px;
        }

        .section-heading h3 i {
            color: var(--fire-red);
        }

        .modules-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(235px, 1fr));
            gap: 15px;
        }

        .module-card {
            background: #ffffff;
            border: 1px solid var(--border-light);
            border-radius: 20px;
            padding: 18px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            gap: 14px;
            cursor: pointer;
            transition: all 0.2s ease;
            position: relative;
            overflow: hidden;
            text-align: left;
            box-shadow: 0 4px 14px rgba(15, 23, 42, 0.04);
        }

        .module-card::after {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            width: 5px;
            height: 100%;
            background: var(--card-accent, var(--fire-red));
        }

        .module-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 14px 28px rgba(15, 23, 42, 0.11);
            border-color: #cbd5e1;
        }

        .module-top {
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .module-icon {
            width: 48px;
            height: 48px;
            border-radius: 15px;
            background: var(--card-soft, #fef2f2);
            color: var(--card-accent, var(--fire-red));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 21px;
        }

        .module-arrow {
            width: 32px;
            height: 32px;
            border-radius: 999px;
            background: #f8fafc;
            color: #64748b;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 12px;
            transition: all 0.2s ease;
        }

        .module-card:hover .module-arrow {
            background: var(--card-accent, var(--fire-red));
            color: #ffffff;
        }

        .module-info h4 {
            font-size: 15.5px;
            font-weight: 800;
            color: #0f172a;
            margin-bottom: 4px;
        }

        .module-info p {
            font-size: 12.5px;
            color: #64748b;
            line-height: 1.4;
        }

        .bottom-ops-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 15px;
        }

        .ops-card {
            background: #ffffff;
            border: 1px solid var(--border-light);
            border-radius: 18px;
            padding: 16px 18px;
            display: flex;
            align-items: center;
            gap: 14px;
            text-decoration: none;
            color: var(--text-dark);
            transition: all 0.2s ease;
            box-shadow: 0 4px 12px rgba(15, 23, 42, 0.03);
            min-height: 76px;
        }

        .ops-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 22px rgba(15, 23, 42, 0.08);
        }

        .ops-card.emergency {
            background: linear-gradient(135deg, #16a34a 0%, #15803d 100%);
            color: #ffffff;
            border: none;
        }

        .ops-card.emergency small {
            color: #dcfce7;
        }

        .ops-icon {
            width: 46px;
            height: 46px;
            border-radius: 13px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            flex-shrink: 0;
        }

        .ops-text strong {
            display: block;
            font-size: 14px;
            font-weight: 800;
        }

        .ops-text small {
            display: block;
            font-size: 12px;
            color: #64748b;
            margin-top: 2px;
        }

        /* TAM EKRAN MODU */
        body.fullscreen-mode .sidebar,
        body.fullscreen-mode .top-bar {
            display: none !important;
        }

        body.fullscreen-mode .content-viewer {
            position: fixed;
            inset: 0;
            height: 100dvh !important;
            width: 100vw !important;
            z-index: 1500;
        }

        #exit-fullscreen-btn {
            display: none;
            position: fixed;
            bottom: calc(18px + var(--safe-bottom));
            right: calc(18px + var(--safe-right));
            z-index: 2000;
            background: var(--sidebar-bg);
            color: #fff;
            border: 2px solid var(--fire-amber);
            padding: 11px 17px;
            border-radius: 999px;
            font-size: 13px;
            font-weight: 700;
            cursor: pointer;
            align-items: center;
            gap: 8px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.4);
        }

        body.fullscreen-mode #exit-fullscreen-btn {
            display: flex;
        }

        /* ADMIN PANELİ */
        #admin-view {
            display: none;
            position: absolute;
            inset: 0;
            background-color: var(--bg-main);
            overflow-y: auto;
            -webkit-overflow-scrolling: touch;
            padding: 22px 18px calc(28px + var(--safe-bottom)) 18px;
            z-index: 20;
        }

        .admin-container {
            width: 100%;
            max-width: 1160px;
            margin: 0 auto;
        }

        .admin-card {
            background: #ffffff;
            border: 1px solid var(--border-light);
            border-top: 4px solid var(--fire-red);
            border-radius: 18px;
            padding: 22px;
            margin-bottom: 18px;
        }

        .admin-card h2 {
            font-size: 17px;
            color: var(--text-dark);
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            gap: 10px;
            border-bottom: 1px solid var(--border-light);
            padding-bottom: 12px;
        }

        .form-group {
            margin-bottom: 14px;
            text-align: left;
        }

        .form-group label {
            display: block;
            font-size: 13px;
            font-weight: 700;
            color: #334155;
            margin-bottom: 6px;
        }

        .form-control {
            width: 100%;
            padding: 12px 14px;
            background: #f8fafc;
            border: 1px solid #cbd5e1;
            border-radius: 12px;
            color: var(--text-dark);
            font-size: 15px;
            min-height: 44px;
        }

        .btn-primary {
            background: var(--fire-red);
            color: white;
            border: none;
            padding: 12px 20px;
            border-radius: 12px;
            font-weight: 700;
            font-size: 14px;
            cursor: pointer;
            width: 100%;
            min-height: 44px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .status-btn-group {
            display: flex;
            gap: 10px;
            margin-bottom: 14px;
            flex-wrap: wrap;
        }

        .status-btn {
            flex: 1;
            min-width: 150px;
            min-height: 46px;
            padding: 12px 16px;
            border-radius: 12px;
            border: 2px solid #cbd5e1;
            background: #f8fafc;
            color: #334155;
            font-weight: 800;
            font-size: 13.5px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            transition: all 0.2s ease;
        }

        .status-btn.active-mode.selected {
            background: #16a34a;
            border-color: #15803d;
            color: #ffffff;
        }

        .status-btn.passive-mode.selected {
            background: #dc2626;
            border-color: #991b1b;
            color: #ffffff;
        }

        .add-user-row {
            display: grid;
            grid-template-columns: 1fr 1fr auto;
            gap: 10px;
            margin-bottom: 14px;
        }

        @media (max-width: 700px) {
            .add-user-row {
                grid-template-columns: 1fr;
            }
        }

        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 12px;
        }

        .info-box {
            background: #f8fafc;
            padding: 14px;
            border-radius: 12px;
            border: 1px solid var(--border-light);
            border-left: 4px solid var(--fire-red);
        }

        .info-box small {
            color: var(--text-muted);
            font-size: 11.5px;
            display: block;
            margin-bottom: 2px;
        }

        .log-table-wrap {
            width: 100%;
            overflow-x: auto;
            -webkit-overflow-scrolling: touch;
            border: 1px solid var(--border-light);
            border-radius: 14px;
            margin-top: 12px;
        }

        table.log-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 13px;
            text-align: left;
        }

        table.log-table th {
            background: #f1f5f9;
            color: #0f172a;
            font-weight: 700;
            padding: 10px 12px;
            border-bottom: 1px solid var(--border-light);
            white-space: nowrap;
        }

        table.log-table td {
            padding: 10px 12px;
            border-bottom: 1px solid #f1f5f9;
            color: #334155;
            white-space: nowrap;
        }

        table.log-table tr:last-child td {
            border-bottom: none;
        }

        .badge-aktif {
            background: #dcfce7;
            color: #166534;
            padding: 4px 10px;
            border-radius: 999px;
            font-size: 11px;
            font-weight: 800;
        }

        .badge-pasif {
            background: #fee2e2;
            color: #991b1b;
            padding: 4px 10px;
            border-radius: 999px;
            font-size: 11px;
            font-weight: 800;
        }

        .mini-btn {
            padding: 7px 11px;
            border-radius: 9px;
            border: 1px solid #cbd5e1;
            background: #ffffff;
            font-size: 12px;
            font-weight: 700;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 5px;
            min-height: 34px;
        }

        .mini-btn.toggle-status {
            color: #0f172a;
        }

        .mini-btn.delete-user {
            color: #dc2626;
            border-color: #fecaca;
            background: #fef2f2;
        }

        .overlay {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(15, 23, 42, 0.62);
            backdrop-filter: blur(2px);
            z-index: 999;
        }

        /* MOBİL APP DÜZENİ (ANDROID & IPHONE) */
        @media (max-width: 768px) {
            .sidebar {
                position: fixed;
                left: 0;
                top: 0;
                bottom: 0;
                width: min(82vw, 290px) !important;
                min-width: min(82vw, 290px) !important;
                transform: translateX(-100%);
                border-top-right-radius: 22px;
                border-bottom-right-radius: 22px;
            }
            .sidebar.open {
                transform: translateX(0);
            }
            .sidebar.collapsed .brand-title,
            .sidebar.collapsed .nav-item span,
            .sidebar.collapsed .btn-text {
                display: inline-block;
            }
            .overlay.open {
                display: block;
            }
            .back-btn span {
                display: none;
            }
            .back-btn {
                width: 38px;
                padding: 0;
            }
            .action-btn span {
                display: none;
            }
            .action-btn {
                width: 36px;
                height: 36px;
                padding: 0;
                justify-content: center;
                border-radius: 10px;
            }
            #home-dashboard {
                padding: 14px 14px calc(24px + var(--safe-bottom)) 14px;
            }
            .fire-hero {
                padding: 20px 16px;
                border-radius: 20px;
            }
            .hero-title {
                font-size: 18.5px;
            }
            .fire-emblem {
                width: 58px;
                height: 58px;
                font-size: 27px;
                border-radius: 16px;
            }
            .clock-card {
                width: 100%;
                text-align: left;
                display: flex;
                align-items: center;
                justify-content: space-between;
                padding: 12px 16px;
            }
            .clock-time {
                font-size: 21px;
            }
            .modules-grid {
                grid-template-columns: repeat(2, 1fr);
                gap: 11px;
            }
            .module-card {
                padding: 14px;
                border-radius: 17px;
                gap: 10px;
            }
            .module-icon {
                width: 40px;
                height: 40px;
                font-size: 18px;
                border-radius: 12px;
            }
            .module-info h4 {
                font-size: 14px;
            }
            .module-info p {
                font-size: 11.5px;
                display: -webkit-box;
                -webkit-line-clamp: 2;
                -webkit-box-orient: vertical;
                overflow: hidden;
            }
            .hat-bilgi {
                font-size: 12.5px;
            }
        }

        @media (max-width: 360px) {
            .modules-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>

    <!-- PERSONEL GİRİŞ EKRANI -->
    <div id="portal-lock-screen">
        <div class="lock-box">
            <div class="lock-icon">
                <i class="fa-solid fa-fire-extinguisher"></i>
            </div>
            <h2 style="font-size: 20px; font-weight: 800; color: #0f172a; margin-bottom: 6px;">Murat ORTAÇ İtfaiye Portal-A</h2>
            <p style="font-size: 13px; color: #64748b; margin-bottom: 18px;">Sisteme giriş yapmak için kayıtlı T.C. Kimlik Numaranızı ve portal şifresini giriniz.</p>

            <div class="form-group">
                <label>T.C. Kimlik Numarası</label>
                <input type="text" id="portal-tc-input" class="form-control" maxlength="11" inputmode="numeric" pattern="[0-9]*" placeholder="11 haneli T.C. Kimlik No" onkeypress="if(event.key==='Enter') checkPortalPassword()">
            </div>

            <div class="form-group">
                <label>Portal Giriş Şifresi</label>
                <input type="password" id="portal-pass-input" class="form-control" placeholder="Giriş şifresi..." onkeypress="if(event.key==='Enter') checkPortalPassword()">
            </div>

            <button class="btn-primary" id="portal-login-btn" onclick="checkPortalPassword()">
                <i class="fa-solid fa-unlock-keyhole"></i> SİSTEME GİRİŞ YAP
            </button>
            <p id="portal-lock-error" style="color: #dc2626; font-size: 13px; font-weight: 600; margin-top: 12px; display: none;"></p>
        </div>
    </div>

    <button id="exit-fullscreen-btn" onclick="toggleFullscreenMode()">
        <i class="fa-solid fa-compress"></i> Menüyü Göster
    </button>

    <div class="overlay" id="sidebar-overlay" onclick="handleMenuToggle()"></div>

    <div class="app-shell">
        <aside class="sidebar" id="sidebar">
            <div class="brand-header">
                <div class="brand-logo">
                    <i class="fa-solid fa-fire-flame-curved"></i>
                </div>
                <div class="brand-title">
                    <h1>Murat ORTAÇ</h1>
                    <span>İtfaiye Portal-A</span>
                </div>
            </div>

            <nav class="nav-menu" id="nav-menu"></nav>

            <div class="sidebar-footer">
                <a href="tel:05323943946" class="call-btn" title="Murat Amiri Ara">
                    <i class="fa-solid fa-phone-volume"></i> <span class="btn-text">Murat Amiri Ara</span>
                </a>
                <button class="admin-btn" id="admin-nav-btn" onclick="openAdminSection()" title="Admin Paneli">
                    <i class="fa-solid fa-shield-halved"></i> <span class="btn-text">ADMIN PANELİ</span>
                </button>
            </div>
        </aside>

        <main class="main-content">
            <header class="top-bar">
                <div class="top-left">
                    <button class="toggle-btn" onclick="handleMenuToggle()" title="Sol Menüyü Daralt / Aç">
                        <i class="fa-solid fa-bars-staggered"></i>
                    </button>
                    <button type="button" class="back-btn" id="btn-back" onclick="goToPreviousPage()" title="Bir Önceki Sayfaya Geri Dön">
                        <i class="fa-solid fa-arrow-left"></i> <span>Geri Dön</span>
                    </button>
                    <div class="active-tab-badge">
                        <span class="pulse-dot"></span>
                        <span id="current-page-title">ANA EKRAN</span>
                    </div>
                </div>
                <div class="top-actions" id="iframe-controls">
                    <button class="action-btn" id="btn-reload" onclick="reloadIframe()" title="Sayfayı Yenile" style="display: none;">
                        <i class="fa-solid fa-rotate-right"></i> <span>Yenile</span>
                    </button>
                    <button class="action-btn primary-action" onclick="toggleFullscreenMode()" title="Tüm Ekrana Yay">
                        <i class="fa-solid fa-expand"></i> <span>Geniş Ekran</span>
                    </button>
                    <a href="#" id="external-link-btn" target="_blank" rel="noopener noreferrer" class="action-btn" title="Ayrı Sekmede Aç" style="display: none;">
                        <i class="fa-solid fa-up-right-from-square"></i> <span>Yeni Sekme</span>
                    </a>
                </div>
            </header>

            <div class="content-viewer">
                <!-- İTFAİYE ANA EKRAN TASARIMI -->
                <div id="home-dashboard">
                    <div class="home-wrapper">
                        <section class="fire-hero">
                            <div class="hero-stripe"></div>
                            <div class="hero-left">
                                <div class="fire-emblem">
                                    <i class="fa-solid fa-fire-flame-curved"></i>
                                </div>
                                <div>
                                    <div class="hero-badge">
                                        <span class="dot"></span> A VARDİYASI • GÖREVE HAZIR
                                    </div>
                                    <h2 class="hero-title">AOSB İtfaiye Komuta & Operasyon Portalı</h2>
                                    <p class="hero-sub">Vardiya Amiri <strong>Murat ORTAÇ</strong> • Saha Takip, Hidrant, YSC, Günlük Log ve Araç Yönetimi</p>
                                </div>
                            </div>
                            <div class="hero-right">
                                <div class="clock-card">
                                    <div class="clock-time" id="live-clock">--:--:--</div>
                                    <div class="clock-date" id="live-date">Yükleniyor...</div>
                                </div>
                            </div>
                        </section>

                        <div class="section-heading">
                            <h3><i class="fa-solid fa-grid-2"></i> Operasyon Modülleri (Hızlı Erişim)</h3>
                        </div>

                        <div class="modules-grid" id="home-modules-grid"></div>

                        <div class="section-heading">
                            <h3><i class="fa-solid fa-truck-fast"></i> Acil İletişim & Saha Yardımcıları</h3>
                        </div>

                        <div class="bottom-ops-grid">
                            <a href="tel:05323943946" class="ops-card emergency">
                                <div class="ops-icon" style="background: rgba(255,255,255,0.2); color: #fff;">
                                    <i class="fa-solid fa-phone-volume"></i>
                                </div>
                                <div class="ops-text">
                                    <strong>Murat Amiri Ara (Direkt Hat)</strong>
                                    <small>0532 394 39 46 • Vardiya Amiri</small>
                                </div>
                            </a>

                            <a href="https://www.mgm.gov.tr/Meteouyari/turkiye.aspx?Gun=1" target="_blank" rel="noopener noreferrer" class="ops-card">
                                <div class="ops-icon" style="background: #e0f2fe; color: #0284c7;">
                                    <i class="fa-solid fa-cloud-sun-rain"></i>
                                </div>
                                <div class="ops-text">
                                    <strong>MGM Meteorolojik Uyarılar</strong>
                                    <small>Türkiye Meteorolojik Uyarı Sayfası</small>
                                </div>
                            </a>
                        </div>
                    </div>
                </div>

                <!-- ACİL DURUM TELEFONLARI EKRANI -->
                <div id="emergency-phones-view">
                    <div class="emergency-header-card">
                        <h2><i class="fa-solid fa-phone-volume"></i> ACİL DURUM TELEFONLARI</h2>
                        <p>AOSB ve acil müdahale birimlerinin doğrudan arama hatları</p>
                    </div>

                    <div class="sabit-hatlar">
                        <div class="hat-kart btn-ihbar">
                            <div class="hat-bilgi">
                                <span class="hat-emoji">🚨</span>
                                <span class="hat-metin">AOSB İHBAR HATTI: 0322 394 39 46</span>
                            </div>
                            <a href="tel:03223943946" class="btn-ara">Ara</a>
                        </div>

                        <div class="hat-kart btn-itfaiye">
                            <div class="hat-bilgi">
                                <span class="hat-emoji">👨‍🚒</span>
                                <span class="hat-metin">İTFAİYE VARDİYA TEL: 0552 981 63 99</span>
                            </div>
                            <a href="tel:05529816399" class="btn-ara">Ara</a>
                        </div>

                        <div class="hat-kart btn-elektrik">
                            <div class="hat-bilgi">
                                <span class="hat-emoji">⚡</span>
                                <span class="hat-metin">ELEKTRİK VARDİYA TEL: 0533 418 14 02</span>
                            </div>
                            <a href="tel:05334181402" class="btn-ara">Ara</a>
                        </div>

                        <div class="hat-kart btn-dogalgaz">
                            <div class="hat-bilgi">
                                <span class="hat-emoji">🔥</span>
                                <span class="hat-metin">DOĞALGAZ VARDİYA TEL: 0501 745 11 69</span>
                            </div>
                            <a href="tel:05017451169" class="btn-ara">Ara</a>
                        </div>

                        <div class="hat-kart btn-aksa">
                            <div class="hat-bilgi">
                                <span class="hat-emoji">🔥</span>
                                <span class="hat-metin">AKSA DOĞALGAZ: 0322 394 48 28</span>
                            </div>
                            <a href="tel:03223944828" class="btn-ara">Ara</a>
                        </div>

                        <div class="hat-kart btn-afad">
                            <div class="hat-bilgi">
                                <span class="hat-emoji">🟧</span>
                                <span class="hat-metin">AFAD: 0322 394 36 74</span>
                            </div>
                            <a href="tel:03223943674" class="btn-ara">Ara</a>
                        </div>

                        <div class="hat-kart btn-altyapi">
                            <div class="hat-bilgi">
                                <span class="hat-emoji">🛠️</span>
                                <span class="hat-metin">AOSB ALT YAPI BİRİMİ ABDULLAH S.: 0530 475 90 41</span>
                            </div>
                            <a href="tel:05304759041" class="btn-ara">Ara</a>
                        </div>

                        <div class="hat-kart btn-kepce">
                            <div class="hat-bilgi">
                                <span class="hat-emoji">🚜</span>
                                <span class="hat-metin">AOSB KEPÇE RAMAZAN K.: 0530 487 14 33</span>
                            </div>
                            <a href="tel:05304871433" class="btn-ara">Ara</a>
                        </div>

                        <div class="hat-kart btn-fatih">
                            <div class="hat-bilgi">
                                <span class="hat-emoji">👤</span>
                                <span class="hat-metin">AOSB FATİH B.: 0552 776 58 84</span>
                            </div>
                            <a href="tel:05527765884" class="btn-ara">Ara</a>
                        </div>

                        <div class="hat-kart btn-Mrtortc">
                            <div class="hat-bilgi">
                                <span class="hat-emoji">👨‍🚒</span>
                                <span class="hat-metin">Murat Amir: 0532 394 39 46</span>
                            </div>
                            <a href="tel:05323943946" class="btn-ara">Ara</a>
                        </div>
                    </div>
                </div>

                <!-- ALT SAYFALAR IFRAME -->
                <iframe id="content-frame" src="" allowfullscreen loading="eager"></iframe>

                <!-- ADMIN PANELİ -->
                <div id="admin-view">
                    <div class="admin-container">
                        <div id="admin-login-box" class="admin-card" style="max-width: 420px; margin: 30px auto;">
                            <h2><i class="fa-solid fa-user-shield"></i> Yönetici Girişi</h2>
                            <div class="form-group">
                                <label>Admin Kullanıcı Adı (TC)</label>
                                <input type="text" id="admin-user" class="form-control" inputmode="numeric" placeholder="Kullanıcı adınız...">
                            </div>
                            <div class="form-group">
                                <label>Admin Şifresi</label>
                                <input type="password" id="admin-pass" class="form-control" placeholder="Şifreniz..." onkeypress="if(event.key==='Enter') loginAdmin()">
                            </div>
                            <button class="btn-primary" onclick="loginAdmin()">
                                <i class="fa-solid fa-right-to-bracket"></i> PANELİ AÇ
                            </button>
                            <p id="admin-login-error" style="color: #dc2626; font-size: 13px; font-weight: 600; margin-top: 10px; display: none;">Kullanıcı adı veya şifre hatalı!</p>
                        </div>

                        <div id="admin-dashboard" style="display: none;">
                            <div class="admin-card">
                                <div style="display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid var(--border-light); padding-bottom: 12px; margin-bottom: 16px;">
                                    <h2 style="border: none; margin: 0; padding: 0;"><i class="fa-solid fa-id-card-clip"></i> Yönetici Bilgileri</h2>
                                    <button onclick="logoutAdmin()" style="background: #111827; color: #fff; border: none; padding: 8px 14px; border-radius: 9px; cursor: pointer; font-size: 12px; font-weight: 600;">
                                        <i class="fa-solid fa-power-off"></i> Çıkış Yap
                                    </button>
                                </div>
                                <div class="info-grid">
                                    <div class="info-box">
                                        <small>Yönetici Adı / Ünvan</small>
                                        <strong>Murat ORTAÇ - Vardiya Amiri</strong>
                                    </div>
                                    <div class="info-box">
                                        <small>Admin Kullanıcı Kodu</small>
                                        <strong>12544424006</strong>
                                    </div>
                                    <div class="info-box">
                                        <small>İletişim Telefonu</small>
                                        <strong>0532 394 39 46</strong>
                                    </div>
                                    <div class="info-box">
                                        <small>E-Posta Adresi</small>
                                        <strong>personelegitmeni@gmail.com</strong>
                                    </div>
                                </div>
                            </div>

                            <!-- GİRİŞ DURUMU & ORTAK ŞİFRE -->
                            <div class="admin-card">
                                <h2><i class="fa-solid fa-lock"></i> Site Giriş Durumu & Ortak Kullanıcı Şifresi</h2>
                                <p style="font-size: 13px; color: #64748b; margin-bottom: 14px;">
                                    <strong>AKTİF</strong> olduğunda yalnızca aşağıda ekli ve durumu <strong>AKTİF</strong> olan T.C.'ler ortak şifre ile giriş yapabilir. <strong>PASİF</strong> olduğunda şifre ekranı kapanır.
                                </p>

                                <div class="status-btn-group">
                                    <button type="button" id="btn-set-active" class="status-btn active-mode" onclick="setPortalLockState(true)">
                                        <i class="fa-solid fa-shield-check"></i> AKTİF (Şifre & T.C. Zorunlu)
                                    </button>
                                    <button type="button" id="btn-set-passive" class="status-btn passive-mode" onclick="setPortalLockState(false)">
                                        <i class="fa-solid fa-door-open"></i> PASİF (Herkese Açık)
                                    </button>
                                </div>

                                <p id="lock-status-text" style="font-size: 13px; font-weight: 700; margin-bottom: 16px; color: #64748b;">
                                    Mevcut Durum: Yükleniyor...
                                </p>

                                <div class="form-group">
                                    <label>Ortak Kullanıcı Şifresi (Tüm Personelin Kullanacağı Şifre)</label>
                                    <div style="display: flex; gap: 10px; flex-wrap: wrap;">
                                        <input type="text" id="site-password-setting" class="form-control" style="flex: 1; min-width: 180px;" placeholder="Örn: 12345">
                                        <button type="button" class="btn-primary" style="width: auto; padding: 11px 20px;" onclick="saveSitePassword()">
                                            <i class="fa-solid fa-floppy-disk"></i> Şifreyi Kaydet
                                        </button>
                                    </div>
                                </div>

                                <p id="settings-saved-msg" style="color: #16a34a; font-size: 13px; font-weight: 700; display: none; margin-top: 8px;">
                                    <i class="fa-solid fa-circle-check"></i> Ayar başarıyla kaydedildi!
                                </p>
                            </div>

                            <!-- YETKİLİ T.C. KİMLİK YÖNETİMİ -->
                            <div class="admin-card">
                                <div style="display: flex; justify-content: space-between; align-items: center; gap: 10px; flex-wrap: wrap; border-bottom: 1px solid var(--border-light); padding-bottom: 12px; margin-bottom: 14px;">
                                    <h2 style="border: none; margin: 0; padding: 0;"><i class="fa-solid fa-users-gear"></i> Giriş Yetkisi Verilen T.C. Kimlikler ("Sifreler" Sayfası)</h2>
                                    <button type="button" class="action-btn" style="width: auto; padding: 6px 12px;" onclick="refreshAdminFromSheet()">
                                        <i class="fa-solid fa-rotate"></i> <span>Listeyi Yenile</span>
                                    </button>
                                </div>

                                <div class="add-user-row">
                                    <input type="text" id="new-user-tc" class="form-control" maxlength="11" inputmode="numeric" pattern="[0-9]*" placeholder="11 Haneli T.C. Kimlik No">
                                    <input type="text" id="new-user-name" class="form-control" placeholder="Personel Ad Soyad (İsteğe bağlı)">
                                    <button type="button" class="btn-primary" style="width: auto; padding: 11px 18px;" onclick="addAuthorizedUser()">
                                        <i class="fa-solid fa-user-plus"></i> Ekle
                                    </button>
                                </div>

                                <div class="log-table-wrap">
                                    <table class="log-table">
                                        <thead>
                                            <tr>
                                                <th>#</th>
                                                <th>T.C. Kimlik No</th>
                                                <th>Ad Soyad</th>
                                                <th>Durum</th>
                                                <th>Eklenme</th>
                                                <th>İşlemler</th>
                                            </tr>
                                        </thead>
                                        <tbody id="users-list-tbody">
                                            <tr>
                                                <td colspan="6" style="text-align: center; color: #64748b; padding: 18px;">Kayıtlar yükleniyor...</td>
                                            </tr>
                                        </tbody>
                                    </table>
                                </div>
                            </div>

                            <!-- GİRİŞ SAAT VE TC KAYITLARI -->
                            <div class="admin-card">
                                <div style="display: flex; justify-content: space-between; align-items: center; gap: 10px; flex-wrap: wrap; border-bottom: 1px solid var(--border-light); padding-bottom: 12px; margin-bottom: 12px;">
                                    <h2 style="border: none; margin: 0; padding: 0;"><i class="fa-solid fa-clock-rotate-left"></i> Sisteme Giriş Kayıtları ("Giris_Loglari")</h2>
                                    <div style="display: flex; gap: 8px; flex-wrap: wrap;">
                                        <button type="button" class="action-btn" style="width: auto; padding: 6px 12px;" onclick="exportLogsCSV()">
                                            <i class="fa-solid fa-file-csv"></i> <span>CSV İndir</span>
                                        </button>
                                        <button type="button" class="action-btn" style="width: auto; padding: 6px 12px; color: #dc2626; border-color: #fecaca;" onclick="clearLoginLogs()">
                                            <i class="fa-solid fa-trash"></i> <span>Kayıtları Temizle</span>
                                        </button>
                                    </div>
                                </div>

                                <div class="log-table-wrap">
                                    <table class="log-table">
                                        <thead>
                                            <tr>
                                                <th>#</th>
                                                <th>T.C. Kimlik No</th>
                                                <th>Ad Soyad</th>
                                                <th>Tarih</th>
                                                <th>Saat</th>
                                                <th>Sonuç</th>
                                                <th>Cihaz</th>
                                            </tr>
                                        </thead>
                                        <tbody id="login-logs-tbody">
                                            <tr>
                                                <td colspan="7" style="text-align: center; color: #64748b; padding: 18px;">Henüz giriş kaydı bulunmuyor.</td>
                                            </tr>
                                        </tbody>
                                    </table>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </main>
    </div>

    <script>
        const APPS_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbz79PS1VFkQZfIEDe81PO2vnt-BdfMBl9FuAyEDC2kThJvUTxR9TBpY6DtxpBcfnRwJTA/exec";

        const ADMIN_USER = "12544424006";
        const ADMIN_PASS = "394397";

        const menuItems = [
            { title: "ANA EKRAN", isHome: true, icon: "fa-fire-flame-curved" },
            {
                title: "ACİL DURUM TELEFONLARI",
                isEmergencyPhones: true,
                icon: "fa-phone-volume",
                desc: "AOSB ihbar, vardiya, doğalgaz, AFAD ve birim telefonları",
                accent: "#dc2626",
                soft: "#fef2f2"
            },
            {
                title: "FİRMALAR",
                url: "https://personelegitmeni-coder.github.io/firmalar/",
                icon: "fa-building",
                desc: "AOSB bölge firmaları, konumlar ve tesis bilgileri",
                accent: "#dc2626",
                soft: "#fef2f2"
            },
            {
                title: "GÜNLÜK LOG",
                url: "https://personelegitmeni-coder.github.io/log/",
                icon: "fa-clipboard-list",
                desc: "Günlük vardiya vukuat, olay ve görev kayıtları",
                accent: "#ea580c",
                soft: "#fff7ed"
            },
            {
                title: "HİDRANT",
                url: "https://personelegitmeni-coder.github.io/hidrant/",
                icon: "fa-faucet-drip",
                desc: "Saha yangın hidrantları basınç ve kontrol takibi",
                accent: "#0284c7",
                soft: "#f0f9ff"
            },
            {
                title: "YSC",
                url: "https://personelegitmeni-coder.github.io/ysc/",
                icon: "fa-fire-extinguisher",
                desc: "Yangın söndürme cihazları periyodik kontrolleri",
                accent: "#b91c1c",
                soft: "#fef2f2"
            },
            {
                title: "EĞİTİMLER",
                url: "https://personelegitmeni-coder.github.io/egitimpersonel/",
                icon: "fa-graduation-cap",
                desc: "Personel tatbikat ve yangın eğitim kayıtları",
                accent: "#16a34a",
                soft: "#f0fdf4"
            },
            {
                title: "SUNUMLAR",
                url: "https://personelegitmeni-coder.github.io/sunumlar/",
                icon: "fa-person-chalkboard",
                desc: "Eğitim sunumları ve teknik doküman arşivi",
                accent: "#7c3aed",
                soft: "#f5f3ff"
            },
            {
                title: "ARAÇ ARIZALARI",
                url: "https://personelegitmeni-coder.github.io/aracarizalari/",
                icon: "fa-truck-medical",
                desc: "İtfaiye araç filosu bakım ve arıza bildirimleri",
                accent: "#d97706",
                soft: "#fffbeb"
            }
        ];

        let cachedAdminData = {
            settings: { lockEnabled: false, lockStatus: "PASIF", sharedPassword: "12345" },
            users: [],
            logs: []
        };

        let navigationHistory = [{ type: "tab", index: 0 }];
        let isGoingBack = false;

        window.onload = async function() {
            renderMenu();
            renderHomeCards();
            startLiveClock();
            loadTab(0);
            await initSiteLock();
        };

        function startLiveClock() {
            function update() {
                const now = new Date();
                const clockEl = document.getElementById("live-clock");
                const dateEl = document.getElementById("live-date");
                if (clockEl) {
                    clockEl.innerText = now.toLocaleTimeString("tr-TR", {
                        hour: "2-digit",
                        minute: "2-digit",
                        second: "2-digit"
                    });
                }
                if (dateEl) {
                    dateEl.innerText = now.toLocaleDateString("tr-TR", {
                        weekday: "long",
                        day: "2-digit",
                        month: "long",
                        year: "numeric"
                    });
                }
            }
            update();
            setInterval(update, 1000);
        }

        function renderHomeCards() {
            const grid = document.getElementById("home-modules-grid");
            if (!grid) return;
            grid.innerHTML = "";

            menuItems.forEach((item, index) => {
                if (item.isHome) return;
                const card = document.createElement("button");
                card.type = "button";
                card.className = "module-card";
                card.style.setProperty("--card-accent", item.accent || "#dc2626");
                card.style.setProperty("--card-soft", item.soft || "#fef2f2");
                card.innerHTML = `
                    <div class="module-top">
                        <div class="module-icon">
                            <i class="fa-solid ${item.icon}"></i>
                        </div>
                        <div class="module-arrow">
                            <i class="fa-solid fa-arrow-right"></i>
                        </div>
                    </div>
                    <div class="module-info">
                        <h4>${item.title}</h4>
                        <p>${item.desc || ""}</p>
                    </div>
                `;
                card.onclick = () => loadTab(index);
                grid.appendChild(card);
            });
        }

        function hasBackend() {
            return typeof APPS_SCRIPT_URL === "string" && APPS_SCRIPT_URL.trim().startsWith("https://");
        }

        async function apiGet(params) {
            const query = new URLSearchParams(params).toString();
            const res = await fetch(`${APPS_SCRIPT_URL}?${query}`, { method: "GET" });
            return await res.json();
        }

        async function apiPost(payload) {
            const res = await fetch(APPS_SCRIPT_URL, {
                method: "POST",
                headers: { "Content-Type": "text/plain;charset=utf-8" },
                body: JSON.stringify(payload)
            });
            return await res.json();
        }

        function getShortDeviceInfo() {
            const ua = navigator.userAgent || "";
            if (/android/i.test(ua)) return "Android";
            if (/iphone|ipad|ipod/i.test(ua)) return "iPhone / iOS";
            if (/windows/i.test(ua)) return "Windows";
            if (/mac/i.test(ua)) return "Mac";
            return "Tarayıcı";
        }

        function renderMenu() {
            const navMenu = document.getElementById("nav-menu");
            if (!navMenu) return;
            navMenu.innerHTML = "";

            menuItems.forEach((item, index) => {
                const btn = document.createElement("button");
                btn.type = "button";
                btn.className = "nav-item";
                btn.id = "nav-btn-" + index;
                btn.title = item.title;
                btn.innerHTML = `<i class="fa-solid ${item.icon}"></i> <span>${item.title}</span>`;
                btn.onclick = () => {
                    loadTab(index);
                    if (window.innerWidth <= 768) {
                        document.getElementById("sidebar").classList.remove("open");
                        document.getElementById("sidebar-overlay").classList.remove("open");
                    }
                };
                navMenu.appendChild(btn);
            });
        }

        function recordHistory(entry) {
            if (isGoingBack) return;
            const last = navigationHistory[navigationHistory.length - 1];
            const isSame = last && last.type === entry.type && last.index === entry.index;
            if (!isSame) {
                navigationHistory.push(entry);
            }
        }

        function loadTab(index) {
            const selected = menuItems[index];
            if (!selected) return;

            recordHistory({ type: "tab", index: index });

            document.querySelectorAll(".nav-item").forEach(btn => btn.classList.remove("active"));
            document.getElementById("admin-nav-btn").classList.remove("active");
            const activeBtn = document.getElementById("nav-btn-" + index);
            if (activeBtn) activeBtn.classList.add("active");

            document.getElementById("admin-view").style.display = "none";
            document.getElementById("iframe-controls").style.display = "flex";
            document.getElementById("current-page-title").innerText = selected.title;

            const homeEl = document.getElementById("home-dashboard");
            const emergencyEl = document.getElementById("emergency-phones-view");
            const frame = document.getElementById("content-frame");
            const reloadBtn = document.getElementById("btn-reload");
            const extBtn = document.getElementById("external-link-btn");

            homeEl.style.display = "none";
            emergencyEl.style.display = "none";
            frame.style.display = "none";
            reloadBtn.style.display = "none";
            extBtn.style.display = "none";

            if (selected.isHome) {
                homeEl.style.display = "block";
            } else if (selected.isEmergencyPhones) {
                emergencyEl.style.display = "block";
            } else {
                frame.style.display = "block";
                reloadBtn.style.display = "inline-flex";
                extBtn.style.display = "inline-flex";
                extBtn.href = selected.url;
                frame.removeAttribute("srcdoc");
                if (frame.getAttribute("data-current-url") !== selected.url) {
                    frame.setAttribute("data-current-url", selected.url);
                    frame.src = selected.url;
                }
            }
        }

        function goToPreviousPage() {
            const frame = document.getElementById("content-frame");
            const isIframeVisible = frame && frame.style.display === "block";

            if (isIframeVisible && frame.contentWindow) {
                try {
                    const currentHref = frame.contentWindow.location.href;
                    const baseUrl = frame.getAttribute("data-current-url") || "";
                    if (currentHref && baseUrl && currentHref !== baseUrl && frame.contentWindow.history.length > 1) {
                        frame.contentWindow.history.back();
                        return;
                    }
                } catch (e) {}
            }

            if (navigationHistory.length > 1) {
                navigationHistory.pop();
                const prev = navigationHistory[navigationHistory.length - 1];
                isGoingBack = true;
                try {
                    if (prev.type === "admin") {
                        openAdminSection();
                    } else {
                        loadTab(prev.index);
                    }
                } finally {
                    isGoingBack = false;
                }
                return;
            }

            const currentTitle = document.getElementById("current-page-title").innerText;
            if (currentTitle !== "ANA EKRAN") {
                loadTab(0);
            }
        }

        function reloadIframe() {
            const iframe = document.getElementById("content-frame");
            iframe.src = iframe.src;
        }

        function handleMenuToggle() {
            const sidebar = document.getElementById("sidebar");
            const overlay = document.getElementById("sidebar-overlay");

            if (window.innerWidth <= 768) {
                sidebar.classList.toggle("open");
                overlay.classList.toggle("open");
            } else {
                sidebar.classList.toggle("collapsed");
            }
        }

        function toggleFullscreenMode() {
            const isFullscreen = document.body.classList.toggle("fullscreen-mode");
            if (isFullscreen && document.documentElement.requestFullscreen) {
                document.documentElement.requestFullscreen().catch(() => {});
            } else if (!isFullscreen && document.fullscreenElement && document.exitFullscreen) {
                document.exitFullscreen().catch(() => {});
            }
        }

        function openAdminSection() {
            recordHistory({ type: "admin", index: -1 });

            document.querySelectorAll(".nav-item").forEach(btn => btn.classList.remove("active"));
            document.getElementById("admin-nav-btn").classList.add("active");

            document.getElementById("current-page-title").innerText = "ADMIN YÖNETİM PANELİ";
            document.getElementById("iframe-controls").style.display = "none";
            document.getElementById("home-dashboard").style.display = "none";
            document.getElementById("emergency-phones-view").style.display = "none";
            document.getElementById("content-frame").style.display = "none";
            document.getElementById("admin-view").style.display = "block";

            if (window.innerWidth <= 768) {
                document.getElementById("sidebar").classList.remove("open");
                document.getElementById("sidebar-overlay").classList.remove("open");
            }
        }

        async function loginAdmin() {
            const user = document.getElementById("admin-user").value.trim();
            const pass = document.getElementById("admin-pass").value.trim();
            const errorMsg = document.getElementById("admin-login-error");

            if (user === ADMIN_USER && pass === ADMIN_PASS) {
                errorMsg.style.display = "none";
                document.getElementById("admin-login-box").style.display = "none";
                document.getElementById("admin-dashboard").style.display = "block";
                await refreshAdminFromSheet();
            } else {
                errorMsg.style.display = "block";
            }
        }

        function logoutAdmin() {
            document.getElementById("admin-user").value = "";
            document.getElementById("admin-pass").value = "";
            document.getElementById("admin-dashboard").style.display = "none";
            document.getElementById("admin-login-box").style.display = "block";
        }

        async function initSiteLock() {
            let lockEnabled = localStorage.getItem("portal_lock_enabled") === "true";
            const isUnlockedSession = sessionStorage.getItem("portal_unlocked") === "true";

            if (hasBackend()) {
                try {
                    const data = await apiGet({ action: "status" });
                    if (data && data.ok) {
                        lockEnabled = !!data.lockEnabled;
                        localStorage.setItem("portal_lock_enabled", lockEnabled ? "true" : "false");
                    }
                } catch (e) {}
            }

            if (lockEnabled && !isUnlockedSession) {
                document.getElementById("portal-lock-screen").style.display = "flex";
            } else {
                document.getElementById("portal-lock-screen").style.display = "none";
            }
        }

        async function checkPortalPassword() {
            const tc = document.getElementById("portal-tc-input").value.replace(/\D/g, "").trim();
            const password = document.getElementById("portal-pass-input").value.trim();
            const errorEl = document.getElementById("portal-lock-error");
            const btn = document.getElementById("portal-login-btn");

            if (tc.length !== 11) {
                errorEl.innerText = "Lütfen 11 haneli T.C. Kimlik Numaranızı giriniz!";
                errorEl.style.display = "block";
                return;
            }

            if (!password) {
                errorEl.innerText = "Lütfen portal giriş şifresini giriniz!";
                errorEl.style.display = "block";
                return;
            }

            if (hasBackend()) {
                btn.disabled = true;
                try {
                    const res = await apiPost({
                        action: "login",
                        tc: tc,
                        password: password,
                        device: getShortDeviceInfo()
                    });
                    if (res && res.ok && res.allowed) {
                        sessionStorage.setItem("portal_unlocked", "true");
                        document.getElementById("portal-lock-screen").style.display = "none";
                        errorEl.style.display = "none";
                    } else {
                        errorEl.innerText = (res && res.message) ? res.message : "Giriş reddedildi!";
                        errorEl.style.display = "block";
                    }
                } catch (err) {
                    errorEl.innerText = "Sunucu bağlantı hatası! İnternet veya Apps Script bağlantısını kontrol edin.";
                    errorEl.style.display = "block";
                } finally {
                    btn.disabled = false;
                }
                return;
            }

            const correctPass = localStorage.getItem("portal_access_password") || "12345";
            const localUsers = JSON.parse(localStorage.getItem("portal_users") || "[]");
            const found = localUsers.find(u => u.tc === tc);

            if (password !== correctPass) {
                errorEl.innerText = "Portal giriş şifresi hatalı!";
                errorEl.style.display = "block";
                return;
            }
            if (!found) {
                errorEl.innerText = "Bu T.C. Kimlik Numarası sisteme tanımlı değil!";
                errorEl.style.display = "block";
                return;
            }
            if (found.status === "PASIF") {
                errorEl.innerText = "Giriş yetkiniz şu an PASİF durumdadır.";
                errorEl.style.display = "block";
                return;
            }

            const now = new Date();
            const logs = JSON.parse(localStorage.getItem("portal_login_logs") || "[]");
            logs.unshift({
                tc: found.tc,
                name: found.name || "-",
                date: now.toLocaleDateString("tr-TR"),
                time: now.toLocaleTimeString("tr-TR", { hour: "2-digit", minute: "2-digit", second: "2-digit" }),
                result: "Başarılı Giriş",
                device: getShortDeviceInfo()
            });
            localStorage.setItem("portal_login_logs", JSON.stringify(logs.slice(0, 300)));

            sessionStorage.setItem("portal_unlocked", "true");
            document.getElementById("portal-lock-screen").style.display = "none";
            errorEl.style.display = "none";
        }

        async function refreshAdminFromSheet() {
            if (hasBackend()) {
                try {
                    const data = await apiGet({ action: "adminData" });
                    if (data && data.ok) {
                        cachedAdminData = {
                            settings: data.settings,
                            users: data.users || [],
                            logs: data.logs || []
                        };
                    }
                } catch (e) {}
            } else {
                const lockEnabled = localStorage.getItem("portal_lock_enabled") === "true";
                const sharedPassword = localStorage.getItem("portal_access_password") || "12345";
                const users = JSON.parse(localStorage.getItem("portal_users") || "[]");
                const logs = JSON.parse(localStorage.getItem("portal_login_logs") || "[]");
                cachedAdminData = {
                    settings: { lockEnabled, lockStatus: lockEnabled ? "AKTIF" : "PASIF", sharedPassword },
                    users,
                    logs
                };
            }

            updateLockButtonsAndText(!!cachedAdminData.settings.lockEnabled);
            document.getElementById("site-password-setting").value = cachedAdminData.settings.sharedPassword || "12345";
            renderUsersList(cachedAdminData.users);
            renderLoginLogs(cachedAdminData.logs);
        }

        function updateLockButtonsAndText(isLocked) {
            const btnActive = document.getElementById("btn-set-active");
            const btnPassive = document.getElementById("btn-set-passive");
            const statusText = document.getElementById("lock-status-text");

            btnActive.classList.toggle("selected", isLocked);
            btnPassive.classList.toggle("selected", !isLocked);

            if (isLocked) {
                statusText.innerText = "Mevcut Durum: AKTİF (Yalnızca Yetkili T.C. + Ortak Şifre)";
                statusText.style.color = "#15803d";
            } else {
                statusText.innerText = "Mevcut Durum: PASİF (Herkese Açık)";
                statusText.style.color = "#b91c1c";
            }
        }

        async function setPortalLockState(isLocked) {
            localStorage.setItem("portal_lock_enabled", isLocked ? "true" : "false");
            if (isLocked) sessionStorage.removeItem("portal_unlocked");
            updateLockButtonsAndText(isLocked);

            if (hasBackend()) {
                await apiPost({ action: "setLock", lockEnabled: isLocked });
                await refreshAdminFromSheet();
            }
            showSavedNotification();
        }

        async function saveSitePassword() {
            const newPass = document.getElementById("site-password-setting").value.trim();
            if (!newPass) {
                alert("Lütfen geçerli bir ortak şifre giriniz.");
                return;
            }
            localStorage.setItem("portal_access_password", newPass);
            if (hasBackend()) {
                await apiPost({ action: "setSharedPassword", password: newPass });
                await refreshAdminFromSheet();
            }
            showSavedNotification();
        }

        async function addAuthorizedUser() {
            const tc = document.getElementById("new-user-tc").value.replace(/\D/g, "").trim();
            const name = document.getElementById("new-user-name").value.trim();

            if (tc.length !== 11) {
                alert("Lütfen 11 haneli geçerli bir T.C. Kimlik Numarası giriniz.");
                return;
            }

            if (hasBackend()) {
                const res = await apiPost({ action: "addUser", tc, name, status: "AKTIF" });
                if (!res.ok) {
                    alert(res.error || "Kullanıcı eklenemedi.");
                    return;
                }
                document.getElementById("new-user-tc").value = "";
                document.getElementById("new-user-name").value = "";
                await refreshAdminFromSheet();
                showSavedNotification();
                return;
            }

            const users = JSON.parse(localStorage.getItem("portal_users") || "[]");
            if (users.some(u => u.tc === tc)) {
                alert("Bu T.C. Kimlik Numarası zaten kayıtlı.");
                return;
            }
            users.push({
                tc,
                name,
                status: "AKTIF",
                createdAt: new Date().toLocaleDateString("tr-TR")
            });
            localStorage.setItem("portal_users", JSON.stringify(users));
            document.getElementById("new-user-tc").value = "";
            document.getElementById("new-user-name").value = "";
            await refreshAdminFromSheet();
            showSavedNotification();
        }

        async function toggleUserStatus(tc) {
            if (hasBackend()) {
                await apiPost({ action: "toggleUserStatus", tc });
                await refreshAdminFromSheet();
                showSavedNotification();
                return;
            }

            const users = JSON.parse(localStorage.getItem("portal_users") || "[]");
            const idx = users.findIndex(u => u.tc === tc);
            if (idx > -1) {
                users[idx].status = users[idx].status === "AKTIF" ? "PASIF" : "AKTIF";
                localStorage.setItem("portal_users", JSON.stringify(users));
                await refreshAdminFromSheet();
                showSavedNotification();
            }
        }

        async function deleteUser(tc) {
            if (!confirm(`${tc} T.C. numaralı kullanıcıyı silmek istediğinize emin misiniz?`)) return;

            if (hasBackend()) {
                await apiPost({ action: "deleteUser", tc });
                await refreshAdminFromSheet();
                showSavedNotification();
                return;
            }

            const users = JSON.parse(localStorage.getItem("portal_users") || "[]").filter(u => u.tc !== tc);
            localStorage.setItem("portal_users", JSON.stringify(users));
            await refreshAdminFromSheet();
            showSavedNotification();
        }

        function renderUsersList(users) {
            const tbody = document.getElementById("users-list-tbody");
            if (!users || users.length === 0) {
                tbody.innerHTML = `<tr><td colspan="6" style="text-align: center; color: #64748b; padding: 18px;">Henüz yetkili T.C. Kimlik eklenmemiş.</td></tr>`;
                return;
            }

            tbody.innerHTML = users.map((u, idx) => {
                const isAktif = u.status === "AKTIF";
                return `
                    <tr>
                        <td>${idx + 1}</td>
                        <td><strong>${u.tc}</strong></td>
                        <td>${u.name || "-"}</td>
                        <td><span class="${isAktif ? "badge-aktif" : "badge-pasif"}">${u.status}</span></td>
                        <td>${u.createdAt || "-"}</td>
                        <td style="display: flex; gap: 6px;">
                            <button type="button" class="mini-btn toggle-status" onclick="toggleUserStatus('${u.tc}')">
                                <i class="fa-solid ${isAktif ? "fa-ban" : "fa-check"}"></i> ${isAktif ? "Pasif Yap" : "Aktif Yap"}
                            </button>
                            <button type="button" class="mini-btn delete-user" onclick="deleteUser('${u.tc}')">
                                <i class="fa-solid fa-trash"></i> Sil
                            </button>
                        </td>
                    </tr>
                `;
            }).join("");
        }

        function renderLoginLogs(logs) {
            const tbody = document.getElementById("login-logs-tbody");
            if (!logs || logs.length === 0) {
                tbody.innerHTML = `<tr><td colspan="7" style="text-align: center; color: #64748b; padding: 18px;">Henüz giriş kaydı bulunmuyor.</td></tr>`;
                return;
            }

            tbody.innerHTML = logs.map((item, idx) => `
                <tr>
                    <td>${idx + 1}</td>
                    <td><strong>${item.tc}</strong></td>
                    <td>${item.name || "-"}</td>
                    <td>${item.date}</td>
                    <td><strong>${item.time}</strong></td>
                    <td>${item.result}</td>
                    <td>${item.device}</td>
                </tr>
            `).join("");
        }

        async function clearLoginLogs() {
            if (!confirm("Tüm giriş kayıtlarını silmek istediğinize emin misiniz?")) return;
            if (hasBackend()) {
                await apiPost({ action: "clearLogs" });
                await refreshAdminFromSheet();
                return;
            }
            localStorage.removeItem("portal_login_logs");
            await refreshAdminFromSheet();
        }

        function exportLogsCSV() {
            const logs = cachedAdminData.logs || [];
            if (logs.length === 0) {
                alert("Dışa aktarılacak giriş kaydı bulunmuyor.");
                return;
            }

            const rows = [
                ["Sira", "TC Kimlik No", "Ad Soyad", "Tarih", "Saat", "Sonuc", "Cihaz"],
                ...logs.map((l, i) => [i + 1, l.tc, l.name || "-", l.date, l.time, l.result, l.device])
            ];

            const csvContent = "\uFEFF" + rows.map(r => r.map(v => `"${String(v).replace(/"/g, '""')}"`).join(";")).join("\n");
            const blob = new Blob([csvContent], { type: "text/csv;charset=utf-8;" });
            const url = URL.createObjectURL(blob);
            const a = document.createElement("a");
            a.href = url;
            a.download = `portal-giris-kayitlari-${new Date().toISOString().slice(0, 10)}.csv`;
            a.click();
            URL.revokeObjectURL(url);
        }

        function showSavedNotification() {
            const msg = document.getElementById("settings-saved-msg");
            msg.style.display = "block";
            setTimeout(() => { msg.style.display = "none"; }, 3000);
        }
    </script>
</body>
</html>

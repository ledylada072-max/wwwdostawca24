[Uploading gemini-code-1785967440571.html…]()
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DOSTAWCA24H - Panel i Sklep</title>
    
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        :root {
            --bg-main: #111315;
            --bg-card: #1c1e22;
            --bg-card-hover: #22252a;
            --border-color: #26292e;
            --text-main: #ffffff;
            --text-sub: #8b8e95;
            --accent-green: #65d129;
            --accent-green-hover: #54b220;
            --accent-red: #ff1744;
            --modal-bg: #1c1e22;
            --modal-text: #ffffff;
            --input-bg: #15171a;
            --input-border: #33363d;
        }

        body.light-theme {
            --bg-main: #f4f5f7;
            --bg-card: #ffffff;
            --bg-card-hover: #f0f1f5;
            --border-color: #e0e2e8;
            --text-main: #1a1b1e;
            --text-sub: #6c727f;
            --accent-green: #00b050;
            --accent-green-hover: #008a3e;
            --modal-bg: #ffffff;
            --modal-text: #121316;
            --input-bg: #f9f9f9;
            --input-border: #ddd;
        }

        body.orange-black-theme {
            --bg-main: #12100e;
            --bg-card: #1c1815;
            --bg-card-hover: #26211d;
            --border-color: #382e27;
            --text-main: #ffffff;
            --text-sub: #9e918a;
            --accent-green: #ff6600;
            --accent-green-hover: #e05a00;
            --accent-red: #ff1744;
            --modal-bg: #1c1815;
            --modal-text: #ffffff;
            --input-bg: #181412;
            --input-border: #42352d;
        }

        body.pink-black-theme {
            --bg-main: #131012;
            --bg-card: #1d171b;
            --bg-card-hover: #281f25;
            --border-color: #3b2a34;
            --text-main: #ffffff;
            --text-sub: #9e8e97;
            --accent-green: #ff2a85;
            --accent-green-hover: #e02075;
            --accent-red: #ff1744;
            --modal-bg: #1d171b;
            --modal-text: #ffffff;
            --input-bg: #181316;
            --input-border: #47323f;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Inter', sans-serif;
            transition: background-color 0.2s, color 0.2s, border-color 0.2s;
        }

        body {
            background-color: var(--bg-main);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            overflow-x: hidden;
            position: relative;
        }

        /* --- STYLES DLA SPADAJĄCYCH ELEMENTÓW --- */
        #falling-bg-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            overflow: hidden;
            z-index: 1; /* Za treścią, ale nad tłem */
        }

        .falling-item {
            position: absolute;
            top: -50px;
            color: var(--accent-green);
            opacity: 0.25;
            font-size: 20px;
            animation: fallAnimation linear infinite;
        }

        @keyframes fallAnimation {
            0% {
                transform: translateY(-50px) rotate(0deg);
                opacity: 0;
            }
            10% {
                opacity: 0.3;
            }
            90% {
                opacity: 0.3;
            }
            100% {
                transform: translateY(105vh) rotate(360deg);
                opacity: 0;
            }
        }
        /* ---------------------------------------- */

        header {
            background-color: var(--bg-main);
            height: 70px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 30px;
            border-bottom: 1px solid var(--border-color);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .logo-box {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 20px;
            font-weight: 800;
            color: var(--accent-green);
            text-transform: uppercase;
        }

        .top-nav-links {
            display: flex;
            gap: 25px;
            list-style: none;
        }

        .top-nav-links a {
            color: var(--text-sub);
            text-decoration: none;
            font-size: 14px;
            font-weight: 500;
            cursor: pointer;
        }

        .top-nav-links a:hover, .top-nav-links a.active {
            color: var(--accent-green);
        }

        .header-right-tools {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .cart-header-btn {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            padding: 8px 16px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            gap: 12px;
            cursor: pointer;
            color: var(--text-main);
            position: relative;
        }

        .cart-header-btn i { font-size: 18px; color: var(--text-sub); }

        .cart-info {
            display: flex;
            flex-direction: column;
            text-align: left;
        }

        .cart-label {
            font-size: 12px;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .cart-badge {
            background: var(--accent-green);
            color: #121316;
            font-size: 11px;
            font-weight: 700;
            padding: 1px 6px;
            border-radius: 10px;
        }

        .cart-value { font-size: 11px; color: var(--text-sub); }

        .cart-items-list {
            max-height: 150px;
            overflow-y: auto;
            margin-bottom: 15px;
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .cart-item-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 12px;
            background: var(--bg-main);
            padding: 6px 10px;
            border-radius: 6px;
            border: 1px solid var(--border-color);
        }

        .remove-cart-item {
            background: rgba(255, 23, 68, 0.15);
            color: var(--accent-red);
            border: none;
            width: 20px;
            height: 20px;
            border-radius: 4px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 11px;
        }
        .remove-cart-item:hover { background: var(--accent-red); color: #fff; }

        .btn {
            border: none;
            padding: 8px 16px;
            border-radius: 6px;
            font-weight: 700;
            font-size: 13px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .btn-green { background-color: var(--accent-green); color: #121316; }
        .btn-green:hover { background-color: var(--accent-green-hover); }
        .btn-red { background-color: var(--accent-red); color: #ffffff; }
        .btn-outline { background: transparent; color: var(--text-main); border: 1px solid var(--border-color); }

        .user-panel-info {
            display: none;
            align-items: center;
            gap: 12px;
            background: var(--bg-card);
            padding: 6px 15px;
            border-radius: 20px;
            border: 1px solid var(--accent-green);
        }

        .btn-logout {
            background: #ff5252;
            color: white;
            border: none;
            padding: 4px 10px;
            border-radius: 4px;
            font-size: 11px;
            font-weight: 700;
            cursor: pointer;
        }

        #landing-page {
            max-width: 1100px;
            margin: 0 auto;
            padding: 50px 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            width: 100%;
            position: relative;
            z-index: 2;
        }

        .hero-title { font-size: 42px; font-weight: 800; text-align: center; margin-bottom: 15px; }
        .hero-title span { color: var(--accent-green); }
        .hero-sub { color: var(--text-sub); font-size: 15px; text-align: center; max-width: 600px; margin-bottom: 30px; }

        .grid-cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
            width: 100%;
            margin-top: 40px;
        }

        .card {
            background-color: var(--bg-card);
            border: 1px solid var(--border-color);
            padding: 25px 20px;
            border-radius: 10px;
            text-align: center;
        }

        .stats-bar {
            width: 100%;
            background-color: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 10px;
            padding: 20px;
            margin-top: 30px;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
        }

        .stat-item { display: flex; align-items: center; gap: 15px; }
        .stat-num { font-size: 20px; font-weight: 800; color: var(--accent-green); }
        .stat-lbl { font-size: 12px; color: var(--text-sub); }

        #dashboard-page {
            display: none;
            flex: 1;
            width: 100%;
            flex-direction: row;
            height: calc(100vh - 70px);
            position: relative;
            z-index: 2;
        }

        .sidebar {
            width: 240px;
            background: var(--bg-card);
            border-right: 1px solid var(--border-color);
            padding-top: 15px;
            overflow-y: auto;
            flex-shrink: 0;
        }

        .menu-btn {
            padding: 12px 20px;
            display: flex;
            align-items: center;
            gap: 12px;
            color: var(--text-sub);
            font-weight: 500;
            font-size: 14px;
            cursor: pointer;
            border-radius: 6px;
            margin: 2px 10px;
        }

        .menu-btn.active {
            color: var(--accent-green);
            background: var(--bg-card-hover);
            font-weight: 600;
        }

        .main-content {
            flex: 1;
            padding: 30px;
            background: var(--bg-main);
            overflow-y: auto;
            height: 100%;
        }

        .dashboard-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            margin-bottom: 30px;
        }

        @media (max-width: 1200px) {
            .dashboard-grid { grid-template-columns: repeat(2, 1fr); }
        }

        .dash-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 10px;
            padding: 20px;
            position: relative;
        }

        .dash-card-title { font-size: 13px; color: var(--text-sub); font-weight: 600; margin-bottom: 10px; }
        .dash-card-value { font-size: 24px; font-weight: 800; color: var(--accent-green); }

        .payout-corner-box {
            position: absolute;
            bottom: 15px;
            right: 15px;
            display: flex;
            flex-direction: column;
            align-items: flex-end;
            gap: 4px;
        }
        .payout-btn-small {
            background: var(--accent-green);
            color: #121316;
            border: none;
            padding: 6px 12px;
            border-radius: 6px;
            font-size: 11px;
            font-weight: 800;
            cursor: pointer;
            box-shadow: 0 2px 6px rgba(0,0,0,0.2);
        }
        .payout-btn-small:hover {
            opacity: 0.9;
        }

        .category-filters {
            display: flex;
            gap: 10px;
            margin-bottom: 25px;
            flex-wrap: wrap;
        }

        .filter-tab-btn {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            color: var(--text-sub);
            padding: 8px 18px;
            border-radius: 20px;
            font-size: 13px;
            font-weight: 600;
            cursor: pointer;
        }

        .filter-tab-btn:hover, .filter-tab-btn.active {
            background: var(--accent-green);
            color: #121316;
            border-color: var(--accent-green);
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 16px;
            margin-bottom: 40px;
        }

        @media (max-width: 1300px) { .products-grid { grid-template-columns: repeat(2, 1fr); } }
        @media (max-width: 768px) { .products-grid { grid-template-columns: 1fr; } }

        .product-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 24px 16px 16px 16px;
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            position: relative;
            overflow: hidden;
            transition: transform 0.2s ease, background 0.3s ease, border-color 0.3s ease;
        }

        .product-card:hover {
            background: linear-gradient(135deg, var(--bg-card-hover) 0%, rgba(120, 125, 135, 0.12) 100%);
            border-color: rgba(150, 160, 175, 0.4);
            transform: translateY(-3px);
        }

        .product-icon {
            font-size: 42px;
            color: var(--accent-green);
            margin-bottom: 16px;
            height: 45px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .product-title { font-size: 15px; font-weight: 600; margin-bottom: 6px; }
        
        .product-desc { 
            font-size: 12px; 
            color: var(--text-sub); 
            line-height: 1.4; 
            min-height: 38px; 
            margin-bottom: 12px; 
            order: 3; 
        }

        .product-price { font-size: 18px; font-weight: 700; color: var(--accent-green); margin-bottom: 4px; order: 2; }
        .product-stock { font-size: 11px; color: var(--text-sub); margin-bottom: 16px; order: 4; }

        .card-actions { display: flex; gap: 8px; width: 100%; order: 6; margin-top: auto; }

        .card-quick-buy {
            width: 100%;
            margin-bottom: 10px;
            order: 5;
            display: flex;
        }

        .btn-quick-buy {
            width: 100%;
            background: linear-gradient(90deg, #ff9800, #ff5722);
            color: #fff;
            border: none;
            padding: 7px;
            border-radius: 6px;
            font-size: 11px;
            font-weight: 800;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            box-shadow: 0 3px 8px rgba(255, 87, 34, 0.3);
        }
        .btn-quick-buy:hover { opacity: 0.9; }

        .quantity-control {
            display: flex;
            align-items: center;
            background: var(--input-bg);
            border: 1px solid var(--border-color);
            border-radius: 6px;
            padding: 2px;
        }

        .qty-btn {
            background: transparent;
            border: none;
            color: var(--text-sub);
            width: 24px;
            height: 28px;
            cursor: pointer;
            font-size: 12px;
        }

        .qty-input {
            width: 24px;
            background: transparent;
            border: none;
            color: var(--text-main);
            text-align: center;
            font-size: 12px;
            font-weight: 600;
            outline: none;
        }

        .add-cart-btn {
            flex: 1;
            background: var(--accent-green);
            color: #000;
            border: none;
            border-radius: 6px;
            font-size: 12px;
            font-weight: 700;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
        }

        .reviews-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-top: 15px;
        }

        .review-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 15px;
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        .review-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 13px;
        }

        .review-author { font-weight: 700; color: var(--text-main); }
        .review-stars { color: #ffc107; font-size: 12px; }
        .review-text { font-size: 12px; color: var(--text-sub); }

        .order-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 10px;
            padding: 20px;
            margin-bottom: 20px;
        }

        .order-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 10px;
            margin-bottom: 15px;
        }

        .chat-container {
            background: var(--bg-main);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 15px;
            margin-top: 15px;
        }

        .chat-messages {
            max-height: 180px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 8px;
            margin-bottom: 10px;
        }

        .msg {
            padding: 8px 12px;
            border-radius: 6px;
            font-size: 12px;
            max-width: 80%;
            word-break: break-word;
        }

        .msg-system { background: rgba(101, 209, 41, 0.15); color: var(--accent-green); border: 1px solid var(--accent-green); align-self: flex-start; }
        .msg-user { background: var(--bg-card-hover); color: var(--text-main); align-self: flex-end; }
        .msg-admin { background: rgba(255, 102, 0, 0.2); color: #ff9800; border: 1px solid #ff9800; align-self: flex-start; }

        .chat-input-box { display: flex; gap: 8px; }
        .chat-input-box input {
            flex: 1;
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            color: var(--text-main);
            padding: 8px 12px;
            border-radius: 6px;
            outline: none;
            font-size: 12px;
        }

        .settings-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
        }
        @media (max-width: 1000px) { .settings-grid { grid-template-columns: 1fr; } }

        .settings-box {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            padding: 20px;
            border-radius: 8px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0, 0, 0, 0.85);
            z-index: 2000;
            justify-content: center;
            align-items: center;
        }

        .modal-content {
            background: var(--modal-bg);
            color: var(--modal-text);
            width: 420px;
            padding: 30px;
            border-radius: 12px;
            text-align: center;
            border: 1px solid var(--border-color);
        }

        .input-field {
            width: 100%;
            padding: 12px;
            margin-bottom: 10px;
            border: 1px solid var(--input-border);
            background: var(--input-bg);
            color: var(--text-main);
            border-radius: 6px;
            font-size: 14px;
            outline: none;
        }

        .error-text { color: var(--accent-red); font-size: 11px; font-weight: bold; margin-bottom: 10px; display: none; }

        .payment-methods {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
            margin: 15px 0;
        }

        .pay-method-card {
            background: var(--input-bg);
            border: 2px solid var(--border-color);
            border-radius: 8px;
            padding: 12px 8px;
            cursor: pointer;
            text-align: center;
            font-size: 12px;
            font-weight: 700;
            color: var(--text-sub);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 6px;
        }

        .pay-method-card i { font-size: 20px; }
        .pay-method-card.selected {
            border-color: var(--accent-green);
            color: var(--accent-green);
            background: rgba(101, 209, 41, 0.05);
        }

        .status-badge {
            background: rgba(101, 209, 41, 0.2);
            color: var(--accent-green);
            border: 1px solid var(--accent-green);
            font-size: 10px;
            font-weight: 800;
            padding: 2px 8px;
            border-radius: 12px;
        }

        #toast {
            display: none;
            position: fixed;
            top: 20px;
            right: 20px;
            background: var(--accent-green);
            color: #121316;
            padding: 12px 25px;
            border-radius: 8px;
            font-weight: 800;
            z-index: 3000;
        }

        #blik-animation-overlay {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0, 0, 0, 0.85);
            z-index: 4000;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            animation: fadeInOverlay 0.3s ease;
        }

        @keyframes fadeInOverlay {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .blik-center-box {
            background: var(--bg-card);
            border: 2px solid var(--accent-green);
            border-radius: 16px;
            padding: 35px 30px;
            text-align: center;
            width: 340px;
            box-shadow: 0 15px 40px rgba(0,0,0,0.6), 0 0 25px rgba(101, 209, 41, 0.25);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 12px;
            animation: popUpCenter 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        @keyframes popUpCenter {
            0% { transform: scale(0.6); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }

        .blik-center-icon {
            font-size: 40px;
            color: var(--accent-green);
            margin-bottom: 5px;
        }

        .blik-center-title {
            font-size: 16px;
            font-weight: 800;
            color: var(--text-main);
        }

        .blik-center-desc {
            font-size: 12px;
            color: var(--text-sub);
            line-height: 1.4;
            margin-bottom: 10px;
        }

        .blik-center-timer {
            font-size: 36px;
            font-weight: 800;
            color: var(--accent-green);
            letter-spacing: 2px;
            background: var(--input-bg);
            border: 1px solid var(--border-color);
            padding: 10px 20px;
            border-radius: 10px;
            width: 100%;
        }

        #success-popup-overlay {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0, 0, 0, 0.8);
            z-index: 5000;
            justify-content: center;
            align-items: center;
            animation: fadeInOverlay 0.3s ease;
        }

        .success-center-box {
            background: var(--bg-card);
            border: 2px solid var(--accent-green);
            border-radius: 16px;
            padding: 40px 30px;
            text-align: center;
            width: 380px;
            box-shadow: 0 15px 40px rgba(0,0,0,0.7), 0 0 30px rgba(101, 209, 41, 0.3);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 15px;
            animation: popUpCenter 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        .success-center-icon {
            font-size: 50px;
            color: var(--accent-green);
        }

        .success-center-title {
            font-size: 22px;
            font-weight: 850;
            color: var(--text-main);
            letter-spacing: 0.5px;
        }

        .success-center-desc {
            font-size: 13px;
            color: var(--text-sub);
            line-height: 1.5;
            margin-bottom: 5px;
        }

        .success-close-btn {
            background: var(--accent-green);
            color: #121316;
            border: none;
            padding: 10px 24px;
            border-radius: 8px;
            font-weight: 800;
            cursor: pointer;
            font-size: 13px;
            width: 100%;
            margin-top: 5px;
        }
        .success-close-btn:hover { background-color: var(--accent-green-hover); }

        .live-feed-container {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 10px;
            padding: 20px;
            margin-top: 25px;
        }
        .live-feed-list {
            max-height: 220px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 8px;
            margin-top: 10px;
        }
        .live-item {
            background: var(--bg-main);
            border: 1px solid var(--border-color);
            padding: 8px 12px;
            border-radius: 6px;
            font-size: 12px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .live-time {
            color: var(--accent-green);
            font-weight: 700;
            font-size: 11px;
        }

        #contact-overlay {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0, 0, 0, 0.7);
            z-index: 5000;
            justify-content: center;
            align-items: center;
        }
        .contact-box {
            width: 320px;
            height: 220px;
            background: var(--modal-bg);
            border: 1px solid var(--border-color);
            border-radius: 16px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 20px;
            text-align: center;
            position: relative;
        }
        .contact-box h3 { margin-bottom: 10px; color: var(--accent-green); }
        .contact-box p { font-size: 13px; color: var(--text-sub); margin-bottom: 15px; }
        .contact-close-btn {
            background: var(--accent-green);
            color: #121316;
            border: none;
            padding: 6px 16px;
            border-radius: 6px;
            font-weight: 700;
            cursor: pointer;
            font-size: 12px;
        }
    </style>
</head>
<body>

    <!-- Kontener na spadające elementy w tle -->
    <div id="falling-bg-container"></div>

    <div id="toast">POWIADOMIENIE</div>

    <!-- Modal Wypłaty Środków -->
    <div class="modal" id="payout-modal">
        <div class="modal-content" style="width: 400px; text-align: left;">
            <h3 style="margin-bottom: 5px; text-align: center;"><i class="fa-solid fa-money-bill-transfer" style="color: var(--accent-green);"></i> Wypłata zarobionych środków</h3>
            <p style="font-size: 12px; color: var(--text-sub); margin-bottom: 15px; text-align: center;">Wybierz metodę wypłaty i podaj dane do transferu.</p>
            
            <div style="margin-bottom: 15px;">
                <label style="font-size: 12px; font-weight: 600; display: block; margin-bottom: 6px;"><i class="fa-solid fa-wallet"></i> Wybierz metodę wypłaty</label>
                <div class="payment-methods">
                    <div class="pay-method-card selected" onclick="wybierzMetodeWypłaty('blik', this)">
                        <i class="fa-solid fa-mobile-screen-button"></i>
                        <span>BLIK</span>
                    </div>
                    <div class="pay-method-card" onclick="wybierzMetodeWypłaty('przelew', this)">
                        <i class="fa-solid fa-building-columns"></i>
                        <span>Przelew</span>
                    </div>
                    <div class="pay-method-card" onclick="wybierzMetodeWypłaty('paypal', this)">
                        <i class="fa-brands fa-paypal"></i>
                        <span>PayPal</span>
                    </div>
                </div>
            </div>

            <div style="margin-bottom: 15px;">
                <label id="payout-input-label" style="font-size: 12px; font-weight: 600; display: block; margin-bottom: 6px;">Numer telefonu (BLIK)</label>
                <input type="text" id="payout-target-input" class="input-field" placeholder="np. +48 123 456 789" style="margin-bottom: 0;">
            </div>

            <div style="background: var(--input-bg); padding: 10px; border-radius: 6px; font-size: 12px; margin-bottom: 20px; display: flex; justify-content: space-between; align-items: center;">
                <span style="color: var(--text-sub);">Dostępne do wypłaty:</span>
                <span id="payout-modal-total" style="font-weight: 800; font-size: 15px; color: var(--accent-green);">0,00 zł</span>
            </div>

            <button class="btn btn-green" style="width: 100%; justify-content: center; padding: 12px; font-size: 14px;" onclick="zrealizujWyplate()">WYPŁAĆ ŚRODKI</button>
            <button class="btn btn-outline" style="width: 100%; justify-content: center; margin-top: 8px;" onclick="zamknijModalWyplaty()">Anuluj</button>
        </div>
    </div>

    <div id="success-popup-overlay">
        <div class="success-center-box">
            <div class="success-center-icon"><i class="fa-solid fa-circle-check"></i></div>
            <div class="success-center-title">Transakcja udana!</div>
            <div class="success-center-desc">Dziękujemy za zakupy. Twoje zamówienie zostało zrealizowane, a dane wysłane na powiązany adres Gmail.</div>
            <button class="success-close-btn" onclick="zamknijSukcesPopup()">OK, zobacz zamówienia</button>
        </div>
    </div>

    <div id="contact-overlay">
        <div class="contact-box">
            <h3><i class="fa-solid fa-address-book"></i> Kontakt</h3>
            <p>Skontaktuj się z nami poprzez wsparcie w panelu zamówień lub pod adresem e-mail: support@dostawca24h.pl</p>
            <button class="contact-close-btn" onclick="zamknijKontakt()">Zamknij</button>
        </div>
    </div>

    <div id="blik-animation-overlay">
        <div class="blik-center-box">
            <div class="blik-center-icon"><i class="fa-solid fa-shield-halved"></i></div>
            <div class="blik-center-title">Oczekiwanie na potwierdzenie BLIK</div>
            <div class="blik-center-desc">Potwierdź transakcję w aplikacji swojego banku. Transakcja zostanie sfinalizowana automatycznie.</div>
            <div class="blik-center-timer" id="blik-timer-display">02:00</div>
            <div style="font-size: 10px; color: var(--text-sub); margin-top: 5px;">Zabezpieczone przez system płatności</div>
        </div>
    </div>

    <header>
        <div class="logo-box">
            <i class="fa-solid fa-cart-shopping"></i>
            DOSTAWCA24H
        </div>

        <ul class="top-nav-links">
            <li><a href="#" class="active" data-lang-key="nav_home" onclick="nawigacjaGorna('home', this)">Strona główna</a></li>
            <li><a href="#" data-lang-key="nav_offer" onclick="nawigacjaGorna('offer', this)">Oferta</a></li>
            <li><a href="#" data-lang-key="nav_about" onclick="nawigacjaGorna('about', this)">O nas</a></li>
            <li><a href="#" data-lang-key="nav_contact" onclick="nawigacjaGorna('contact', this)">Kontakt</a></li>
        </ul>

        <div class="header-right-tools">
            <div style="position: relative;">
                <div class="cart-header-btn" onclick="toggleCart()">
                    <i class="fa-solid fa-cart-shopping"></i>
                    <div class="cart-info">
                        <div class="cart-label">
                            <span data-lang-key="cart_title">Koszyk</span> <span class="cart-badge" id="cart-count">0</span>
                        </div>
                        <div class="cart-value" id="cart-total-val">0,00 zł</div>
                    </div>
                </div>
            </div>

            <div id="auth-buttons" style="display: flex; gap: 10px;">
                <button class="btn btn-green" onclick="pokazUserModal()"><i class="fas fa-sign-in-alt"></i> <span data-lang-key="btn_login">ZALOGUJ</span></button>
                <button class="btn btn-red" onclick="pokazAdminModal()"><i class="fas fa-user-shield"></i> ADMIN</button>
            </div>

            <div class="user-panel-info" id="user-info">
                <i class="fas fa-user-circle" style="color: var(--accent-green); font-size: 18px;"></i>
                <span id="user-display-name" style="font-size: 12px; font-weight: 700;">email@gmail.com</span>
                <button class="btn-logout" onclick="wyloguj()" data-lang-key="btn_logout">Wyloguj</button>
            </div>
        </div>
    </header>

    <div id="landing-page">
        <h1 class="hero-title"><span data-lang-key="hero_welcome">Witaj u</span> <span>Dostawcy24H</span></h1>
        <p class="hero-sub" data-lang-key="hero_sub">Nowoczesna platforma do zarządzania kontami, automatyzacją i zamówieniami.</p>

        <div style="display: flex; gap: 15px;">
            <button class="btn btn-green" onclick="pokazUserModal()" data-lang-key="hero_btn_login">Zaloguj się teraz</button>
            <button class="btn btn-outline" onclick="pokazUserModal()" data-lang-key="hero_btn_offer">Zobacz ofertę</button>
        </div>

        <div class="grid-cards" style="grid-template-columns: repeat(2, 1fr);">
            <div class="card"><i class="fas fa-shopping-cart" style="font-size:30px; color:var(--accent-green); margin-bottom:10px;"></i><br><b data-lang-key="card_shop">Sklep</b><br><small data-lang-key="card_shop_sub">Pełny asortyment kont i usług.</small></div>
            <div class="card"><i class="fas fa-shield-alt" style="font-size:30px; color:var(--accent-green); margin-bottom:10px;"></i><br><b data-lang-key="card_sec">Bezpieczeństwo</b><br><small data-lang-key="card_sec_sub">Ochrona transakcji i certyfikaty.</small></div>
        </div>

        <div class="stats-bar" style="grid-template-columns: repeat(2, 1fr);">
            <div class="stat-item"><i class="fas fa-chart-line" style="color:var(--accent-green); font-size:24px;"></i><div><div class="stat-num" id="stat-landing-orders">0</div><div class="stat-lbl" data-lang-key="stat_orders_today">Zamówienia dzisiaj</div></div></div>
            <div class="stat-item"><i class="fas fa-coins" style="color:var(--accent-green); font-size:24px;"></i><div><div class="stat-num" id="stat-monthly-turnover">0,00 zł</div><div class="stat-lbl" data-lang-key="stat_turnover">Obrót całkowity</div></div></div>
        </div>
    </div>

    <div id="dashboard-page">
        <div class="sidebar" id="sidebar-menu"></div>

        <div class="main-content">
            <h1 id="page-title" style="margin-bottom: 20px;">Dashboard</h1>

            <div id="view-dashboard">
                <div class="dashboard-grid">
                    <div class="dash-card">
                        <div class="dash-card-title" data-lang-key="dash_sales">Dzisiejsza sprzedaż (Zarobiłeś)</div>
                        <div class="dash-card-value" id="dash-val-sales">0,00 zł</div>
                        <div class="payout-corner-box">
                            <button class="payout-btn-small" onclick="otworzModalWyplaty()"><i class="fa-solid fa-wallet"></i> Wypłać środki</button>
                        </div>
                    </div>
                    <div class="dash-card">
                        <div class="dash-card-title" data-lang-key="dash_orders_done">Zrealizowane zamówienia</div>
                        <div class="dash-card-value" id="dash-val-orders">0</div>
                    </div>
                    <div class="dash-card">
                        <div class="dash-card-title" data-lang-key="dash_ip">Sprawdzone IP (Ostatnie)</div>
                        <div class="dash-card-value" id="dash-val-ip" style="font-size: 16px;">192.168.1.102</div>
                    </div>
                </div>

                <div style="background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 10px; padding: 25px; display: flex; justify-content: space-between; align-items: center;">
                    <div>
                        <h3 data-lang-key="stats_mgmt_title">Zarządzanie statystykami</h3>
                        <p style="color: var(--text-sub); margin-top: 5px; font-size: 13px;" data-lang-key="stats_mgmt_sub">Wyczyść dzisiejszy utarg oraz liczbę zamówień.</p>
                    </div>
                    <button class="btn btn-red" onclick="resetujStatystykiDzienne()"><i class="fas fa-trash-alt"></i> <span data-lang-key="btn_reset_stats">Resetuj statystyki</span></button>
                </div>

                <div class="live-feed-container">
                    <h3 style="display: flex; align-items: center; gap: 8px; font-size: 15px;">
                        <i class="fa-solid fa-satellite-dish" style="color: var(--accent-green);"></i> LIVE: Aktywność użytkowników w czasie rzeczywistym
                    </h3>
                    <p style="font-size: 12px; color: var(--text-sub); margin-top: 4px; margin-bottom: 12px;">Podgląd wejść, dodawania do koszyka oraz zakupów w systemie.</p>
                    <div class="live-feed-list" id="live-feed-list"></div>
                </div>
            </div>

            <div id="view-products" style="display: none;">
                <p style="color: var(--text-sub); font-size: 13px; margin-bottom: 15px;" data-lang-key="prod_sub">Wybierz interesujące Cię konta serwisowe i numery telefonów.</p>

                <div class="category-filters">
                    <button class="filter-tab-btn active" onclick="filtrKategorii('all', this)" data-lang-key="cat_all">Wszystkie</button>
                    <button class="filter-tab-btn" onclick="filtrKategorii('gry', this)" data-lang-key="cat_games">Gry i Platformy</button>
                    <button class="filter-tab-btn" onclick="filtrKategorii('finanse', this)" data-lang-key="cat_fin">Finanse i Płatności</button>
                    <button class="filter-tab-btn" onclick="filtrKategorii('społecznościowe', this)" data-lang-key="cat_social">Społecznościowe / Ogłoszenia</button>
                    <button class="filter-tab-btn" onclick="filtrKategorii('narzędzia', this)" data-lang-key="cat_tools">Narzędzia i Google</button>
                    <button class="filter-tab-btn" onclick="filtrKategorii('weryfikacje', this)" data-lang-key="cat_sms">Weryfikacje SMS</button>
                </div>

                <div class="products-grid">
                    <div class="product-card" data-category="gry" data-base-price="29.99">
                        <div class="product-icon"><i class="fa-brands fa-steam"></i></div>
                        <div class="product-title">Konto Steam</div>
                        <div class="product-price">29,99 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Konto Steam', 29.99)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Zweryfikowane konto Steam z dostępem do rynku i gier.</div>
                        <div class="product-stock">Na stanie: 120</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Konto Steam', 29.99, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="gry" data-base-price="15.00">
                        <div class="product-icon"><i class="fa-solid fa-dice"></i></div>
                        <div class="product-title">Steam Random Account</div>
                        <div class="product-price">15,00 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Steam Random Account', 15.00)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Losowe konto Steam z grami niespodziankami.</div>
                        <div class="product-stock">Na stanie: 210</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Steam Random Account', 15.00, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="gry" data-base-price="55.00">
                        <div class="product-icon"><i class="fa-solid fa-wallet"></i></div>
                        <div class="product-title">Steam Saldo 100 zł</div>
                        <div class="product-price">55,00 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Steam Saldo 100 zł', 55.00)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Karta lub doładowanie salda Steam o wartości 100 zł.</div>
                        <div class="product-stock">Na stanie: 50</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Steam Saldo 100 zł', 55.00, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="gry" data-base-price="110.00">
                        <div class="product-icon"><i class="fa-solid fa-wallet"></i></div>
                        <div class="product-title">Steam Saldo 250 zł</div>
                        <div class="product-price">110,00 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Steam Saldo 250 zł', 110.00)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Doładowanie salda Steam o wartości 250 zł.</div>
                        <div class="product-stock">Na stanie: 30</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Steam Saldo 250 zł', 110.00, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="gry" data-base-price="250.00">
                        <div class="product-icon"><i class="fa-solid fa-wallet"></i></div>
                        <div class="product-title">Steam Saldo 500 zł</div>
                        <div class="product-price">250,00 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Steam Saldo 500 zł', 250.00)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Doładowanie salda Steam o wartości 500 zł.</div>
                        <div class="product-stock">Na stanie: 15</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Steam Saldo 500 zł', 250.00, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="gry" data-base-price="59.99">
                        <div class="product-icon"><i class="fa-solid fa-gamepad"></i></div>
                        <div class="product-title">Roblox 25k Robux</div>
                        <div class="product-price">59,99 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Roblox 25k Robux', 59.99)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Paczka 25 000 Robux do wykorzystania w grze Roblox.</div>
                        <div class="product-stock">Na stanie: 85</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Roblox 25k Robux', 59.99, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="gry" data-base-price="109.99">
                        <div class="product-icon"><i class="fa-solid fa-gamepad"></i></div>
                        <div class="product-title">Roblox 50k Robux</div>
                        <div class="product-price">109,99 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Roblox 50k Robux', 109.99)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Paczka 50 000 Robux do wykorzystania w grze Roblox.</div>
                        <div class="product-stock">Na stanie: 40</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Roblox 50k Robux', 109.99, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="gry" data-base-price="199.99">
                        <div class="product-icon"><i class="fa-solid fa-gamepad"></i></div>
                        <div class="product-title">Roblox 100k Robux</div>
                        <div class="product-price">199,99 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Roblox 100k Robux', 199.99)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Paczka 100 000 Robux do wykorzystania w grze Roblox.</div>
                        <div class="product-stock">Na stanie: 20</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Roblox 100k Robux', 199.99, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="finanse" data-base-price="129.99">
                        <div class="product-icon"><i class="fa-solid fa-credit-card"></i></div>
                        <div class="product-title">Konto Revolut</div>
                        <div class="product-price">129,99 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Konto Revolut', 129.99)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">W pełni zweryfikowane konto Revolut gotowe do użycia.</div>
                        <div class="product-stock">Na stanie: 45</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Konto Revolut', 129.99, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="finanse" data-base-price="100.00">
                        <div class="product-icon"><i class="fa-solid fa-building-columns"></i></div>
                        <div class="product-title">Millennium Bank</div>
                        <div class="product-price">100,00 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Millennium Bank', 100.00)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Zweryfikowane konto bankowe Millennium z dostępem online.</div>
                        <div class="product-stock">Na stanie: 30</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Millennium Bank', 100.00, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="finanse" data-base-price="95.00">
                        <div class="product-icon"><i class="fa-solid fa-building-columns"></i></div>
                        <div class="product-title">mBank</div>
                        <div class="product-price">95,00 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('mBank', 95.00)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Gotowe konto mBank z pełną weryfikacją i dostępem.</div>
                        <div class="product-stock">Na stanie: 35</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('mBank', 95.00, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="finanse" data-base-price="50.00">
                        <div class="product-icon"><i class="fa-solid fa-credit-card"></i></div>
                        <div class="product-title">Karty Visa Jednorazowe</div>
                        <div class="product-price">50,00 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Karty Visa Jednorazowe', 50.00)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Wirtualna jednorazowa karta Visa z zadanym budżetem.</div>
                        <div class="product-stock">Na stanie: 150</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Karty Visa Jednorazowe', 50.00, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="społecznościowe" data-base-price="14.99">
                        <div class="product-icon"><i class="fa-brands fa-youtube"></i></div>
                        <div class="product-title">Konto YouTube</div>
                        <div class="product-price">14,99 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Konto YouTube', 14.99)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Konto YouTube z historią lub pod pakiety subskrypcyjne.</div>
                        <div class="product-stock">Na stanie: 90</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Konto YouTube', 14.99, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="społecznościowe" data-base-price="24.99">
                        <div class="product-icon"><i class="fa-solid fa-store"></i></div>
                        <div class="product-title">Konto OLX</div>
                        <div class="product-price">24,99 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Konto OLX', 24.99)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Zweryfikowane konto OLX z dobrą historią ogłoszeń.</div>
                        <div class="product-stock">Na stanie: 65</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Konto OLX', 24.99, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="społecznościowe" data-base-price="22.50">
                        <div class="product-icon"><i class="fa-solid fa-shirt"></i></div>
                        <div class="product-title">Konto Vinted</div>
                        <div class="product-price">22,50 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Konto Vinted', 22.50)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Gotowy profil Vinted do natychmiastowej sprzedaży i zakupów.</div>
                        <div class="product-stock">Na stanie: 80</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Konto Vinted', 22.50, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="narzędzia" data-base-price="9.99">
                        <div class="product-icon"><i class="fa-brands fa-google"></i></div>
                        <div class="product-title">Konto Google</div>
                        <div class="product-price">9,99 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Konto Google', 9.99)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Zweryfikowane konto Google do celów prywatnych i biznesowych.</div>
                        <div class="product-stock">Na stanie: 200</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Konto Google', 9.99, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="narzędzia" data-base-price="12.99">
                        <div class="product-icon"><i class="fa-brands fa-microsoft"></i></div>
                        <div class="product-title">Konto Microsoft</div>
                        <div class="product-price">12,99 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Konto Microsoft', 12.99)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Konto z pełnym dostępem do ekosystemu usług Microsoft.</div>
                        <div class="product-stock">Na stanie: 150</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Konto Microsoft', 12.99, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="narzędzia" data-base-price="7.99">
                        <div class="product-icon"><i class="fa-solid fa-envelope-open-text"></i></div>
                        <div class="product-title">Konto Gmail</div>
                        <div class="product-price">7,99 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Konto Gmail', 7.99)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Gotowa skrzynka e-mail Gmail ze wsparciem POP3/IMAP.</div>
                        <div class="product-stock">Na stanie: 340</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Konto Gmail', 7.99, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="weryfikacje" data-base-price="5.99">
                        <div class="product-icon"><i class="fa-solid fa-phone"></i></div>
                        <div class="product-title">Numer Tel. do SMS</div>
                        <div class="product-price">5,99 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Numer Tel. do SMS', 5.99)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Tymczasowy numer telefonu pod odbiór kodów weryfikacyjnych SMS.</div>
                        <div class="product-stock">Na stanie: 500+</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Numer Tel. do SMS', 5.99, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>

                    <div class="product-card" data-category="weryfikacje" data-base-price="15.00">
                        <div class="product-icon"><i class="fa-solid fa-globe"></i></div>
                        <div class="product-title">Telefon Zagraniczny do SMS</div>
                        <div class="product-price">15,00 zł</div>
                        <div class="card-quick-buy">
                            <button class="btn-quick-buy" onclick="szybkiZakup('Telefon Zagraniczny do SMS', 15.00)">
                                <i class="fa-solid fa-bolt"></i> KUP TERAZ
                            </button>
                        </div>
                        <div class="product-desc">Zagraniczny numer telefonu do odbioru kodów SMS i weryfikacji.</div>
                        <div class="product-stock">Na stanie: 180</div>
                        <div class="card-actions">
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="changeQty(this, -1)">-</button>
                                <input type="text" class="qty-input" value="1" readonly>
                                <button class="qty-btn" onclick="changeQty(this, 1)">+</button>
                            </div>
                            <button class="add-cart-btn" onclick="addToCart('Telefon Zagraniczny do SMS', 15.00, this)">
                                <i class="fa-solid fa-cart-shopping"></i> Dodaj
                            </button>
                        </div>
                    </div>
                </div>
            </div>

            <div id="view-reviews" style="display: none;">
                <h2 data-lang-key="rev_main_title">Opinie Klientów</h2>
                <p style="color: var(--text-sub); font-size:13px; margin-bottom: 20px;" data-lang-key="rev_main_sub">Zobacz co mówią o nas nasi zadowoleni klienci (zweryfikowane oceny 4-5 gwiazdek).</p>
                
                <div style="display: flex; gap: 30px; flex-wrap: wrap;">
                    <div style="flex: 1; min-width: 300px; max-width: 600px;">
                        <div class="reviews-list">
                            <div class="review-card">
                                <div class="review-header"><span class="review-author">Kacper99</span><div class="review-stars"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i></div></div>
                                <div class="review-text">Błyskawiczna dostawa konta Steam. Wszystko działa bez zarzutu, polecam w 100%!</div>
                            </div>
                            <div class="review-card">
                                <div class="review-header"><span class="review-author">Marta_s</span><div class="review-stars"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i></div></div>
                                <div class="review-text">Konto Revolut zweryfikowane, transakcja przebiegła pomyślnie. Super obsługa!</div>
                            </div>
                            <div class="review-card">
                                <div class="review-header"><span class="review-author">Paweł_Gamer</span><div class="review-stars"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star-half-alt"></i></div></div>
                                <div class="review-text">Wszystko ok, numer telefonu zadziałał idealnie do weryfikacji profilu.</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <div id="view-orders" style="display: none;">
                <h2 data-lang-key="ord_main_title">Moje Zamówienia i Czaty</h2>
                <p style="color: var(--text-sub); font-size:13px; margin-bottom: 20px;" data-lang-key="ord_main_sub">Lista Twoich zakupionych rzeczy przypisana wyłącznie do Twojego adresu Gmail.</p>
                <div id="orders-container-list"></div>
            </div>

            <!-- Zakładka: Zlecone Payout (widoczna tylko dla Administratora) -->
            <div id="view-payout" style="display: none;">
                <h2>Zlecone Wypłaty / Payout</h2>
                <p style="color: var(--text-sub); font-size:13px; margin-bottom: 20px;">Historia oraz status zleconych wypłat środków z panelu administracyjnego.</p>
                
                <div style="background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 10px; padding: 25px; margin-bottom: 20px;">
                    <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px;">
                        <h3 style="font-size: 15px;"><i class="fa-solid fa-list-check" style="color: var(--accent-green);"></i> Zlecenia wypłat administracji</h3>
                        <button class="payout-btn-small" onclick="otworzModalWyplaty()"><i class="fa-solid fa-wallet"></i> Nowa wypłata</button>
                    </div>
                    <div id="payout-history-list" style="display: flex; flex-direction: column; gap: 10px;"></div>
                </div>
            </div>

            <div id="view-normal" style="display:none; background: var(--bg-card); border: 1px solid var(--border-color); padding: 40px; border-radius: 12px; text-align: center;">
                <i class="fas fa-check-circle" style="font-size: 50px; color: var(--accent-green); margin-bottom: 15px;"></i>
                <h2><span data-lang-key="sec_label">Sekcja</span>: <span id="selected-tab-name"></span></h2>
                <p style="color: var(--text-sub); margin-top: 10px;" data-lang-key="sec_loaded">Moduł został załadowany pomyślnie.</p>
            </div>

            <div id="view-settings" style="display: none;">
                <div class="settings-grid">
                    <div class="settings-box">
                        <div>
                            <h3 data-lang-key="set_theme_title">Wygląd</h3>
                            <p style="font-size:12px; color:var(--text-sub); margin-top:5px; margin-bottom:15px;" data-lang-key="set_theme_sub">Wybierz motyw:</p>
                        </div>
                        <select id="theme-selector" onchange="zmienMotyw(this.value)" style="padding:8px; background:var(--input-bg); color:var(--text-main); border:1px solid var(--border-color); border-radius:6px; outline:none; width: 100%;">
                            <option value="dark" data-lang-key="theme_dark">Ciemny Matowy</option>
                            <option value="light" data-lang-key="theme_light">Biały Jasny</option>
                            <option value="orange-black" data-lang-key="theme_orange_black">Czarno-Pomarańczowy</option>
                            <option value="pink-black" data-lang-key="theme_pink_black">Czarno-Różowy</option>
                        </select>
                    </div>

                    <div class="settings-box">
                        <div>
                            <h3 data-lang-key="set_curr_title">Waluta</h3>
                            <p style="font-size:12px; color:var(--text-sub); margin-top:5px; margin-bottom:15px;" data-lang-key="set_curr_sub">Wybierz walutę:</p>
                        </div>
                        <select onchange="zmienWalute(this.value)" style="padding:8px; background:var(--input-bg); color:var(--text-main); border:1px solid var(--border-color); border-radius:6px; outline:none; width: 100%;">
                            <option value="PLN">Polski Złoty (PLN / zł)</option>
                            <option value="EUR">Euro (EUR / €)</option>
                            <option value="USD">Dolar (USD / $)</option>
                            <option value="GBP">Funt (GBP / £)</option>
                        </select>
                    </div>

                    <div class="settings-box">
                        <div>
                            <h3 data-lang-key="set_lang_title">Język</h3>
                            <p style="font-size:12px; color:var(--text-sub); margin-top:5px; margin-bottom:15px;" data-lang-key="set_lang_sub">Wybierz język interfejsu:</p>
                        </div>
                        <select id="language-selector" onchange="zmienJezyk(this.value)" style="padding:8px; background:var(--input-bg); color:var(--text-main); border:1px solid var(--border-color); border-radius:6px; outline:none; width: 100%;">
                            <option value="pl">Polski</option>
                            <option value="en">English (Angielski)</option>
                            <option value="de">Deutsch (Niemiecki)</option>
                            <option value="es">Español (Hiszpański)</option>
                            <option value="uk">Українська (Ukraiński)</option>
                        </select>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div class="modal" id="user-modal">
        <div class="modal-content">
            <h3 data-lang-key="modal_user_title">Logowanie Gmail</h3>
            <p style="font-size:12px; color:var(--text-sub); margin-bottom:15px;" data-lang-key="modal_user_sub">Podaj swój adres Gmail, aby zobaczyć swoje zakupy</p>
            <input type="email" id="user-email" class="input-field" placeholder="nazwa@gmail.com">
            <div class="error-text" id="user-email-error" style="display:none; color:var(--accent-red); margin-bottom:10px;">Musisz podać poprawny adres @gmail.com!</div>
            <button class="btn btn-green" style="width:100%; justify-content:center;" onclick="zalogujUzytkownika()" data-lang-key="modal_btn_login">ZALOGUJ SIĘ</button>
            <button class="btn btn-outline" style="width:100%; justify-content:center; margin-top:5px;" onclick="zamknijModale()" data-lang-key="modal_btn_cancel">Anuluj</button>
        </div>
    </div>

    <div class="modal" id="admin-modal">
        <div class="modal-content">
            <h3 style="color:var(--accent-red);" data-lang-key="modal_admin_title">Panel Administratora</h3>
            <p style="font-size:12px; color:var(--text-sub); margin-bottom:15px;" data-lang-key="modal_admin_sub">Wpisz dane administratora</p>
            <input type="text" id="admin-login" class="input-field" placeholder="Login">
            <input type="password" id="admin-pass" class="input-field" placeholder="Hasło">
            <div class="error-text" id="admin-error" data-lang-key="modal_admin_err">Błędny login lub hasło!</div>
            <button class="btn btn-red" style="width:100%; justify-content:center;" onclick="zalogujAdmina()" data-lang-key="modal_admin_btn">ZALOGUJ ADMINA</button>
            <button class="btn btn-outline" style="width:100%; justify-content:center; margin-top:5px;" onclick="zamknijModale()" data-lang-key="modal_btn_cancel">Anuluj</button>
        </div>
    </div>

    <div class="modal" id="cart-modal">
        <div class="modal-content" style="width: 440px; text-align: left;">
            <h3 style="margin-bottom: 5px; text-align: center;"><i class="fa-solid fa-cart-shopping" style="color: var(--accent-green);"></i> Twój Koszyk i Płatność</h3>
            <p style="font-size: 12px; color: var(--text-sub); margin-bottom: 15px; text-align: center;">Sprawdź zawartość koszyka, wybierz metodę płatności i opłać zamówienie.</p>
            
            <div class="cart-items-list" id="cart-items-list"></div>

            <div style="margin-bottom: 15px;">
                <label style="font-size: 12px; font-weight: 600; display: block; margin-bottom: 6px;"><i class="fa-solid fa-envelope"></i> Gmail do wysyłki danych *</label>
                <input type="email" id="checkout-gmail" class="input-field" placeholder="twojmail@gmail.com" style="margin-bottom: 0;">
            </div>

            <div style="margin-bottom: 15px;">
                <label style="font-size: 12px; font-weight: 600; display: block; margin-bottom: 6px;"><i class="fa-solid fa-wallet"></i> Wybierz metodę płatności</label>
                <div class="payment-methods">
                    <div class="pay-method-card selected" onclick="wybierzMetodePlatnosci('blik', this)">
                        <i class="fa-solid fa-mobile-screen-button"></i>
                        <span>BLIK</span>
                    </div>
                    <div class="pay-method-card" onclick="wybierzMetodePlatnosci('przelew', this)">
                        <i class="fa-solid fa-building-columns"></i>
                        <span>Przelew</span>
                    </div>
                    <div class="pay-method-card" onclick="wybierzMetodePlatnosci('googlepay', this)">
                        <i class="fa-brands fa-google-pay"></i>
                        <span>GooglePay</span>
                    </div>
                </div>
            </div>

            <div id="blik-code-box" style="margin-bottom: 15px;">
                <label style="font-size: 12px; font-weight: 600; display: block; margin-bottom: 6px;">Kod BLIK (6 cyfr)</label>
                <input type="text" id="blik-input" class="input-field" placeholder="np. 123 456" maxlength="6" style="margin-bottom: 0;">
            </div>

            <div style="background: var(--input-bg); padding: 10px; border-radius: 6px; font-size: 12px; margin-bottom: 20px; display: flex; justify-content: space-between; align-items: center;">
                <span style="color: var(--text-sub);">Do zapłaty:</span>
                <span id="checkout-total-display" style="font-weight: 800; font-size: 15px; color: var(--accent-green);">0,00 zł</span>
            </div>

            <button class="btn btn-green" style="width: 100%; justify-content: center; padding: 12px; font-size: 14px;" onclick="finalizujPlatnosc()">ZAPŁAĆ I ODBIERZ DANE</button>
            <button class="btn btn-outline" style="width: 100%; justify-content: center; margin-top: 8px;" onclick="zamknijKase()">Anuluj</button>
        </div>
    </div>

    <script>
        let rawCartValuePLN = parseFloat(localStorage.getItem('d24_cart_val')) || 0.00;
        let totalCartCount = parseInt(localStorage.getItem('d24_cart_count')) || 0;
        let currentCurrency = localStorage.getItem('d24_curr') || 'PLN';
        let currentLanguage = localStorage.getItem('d24_lang') || 'pl';
        let currentTheme = localStorage.getItem('d24_theme') || 'dark';
        let currentUserRole = localStorage.getItem('d24_role') || 'user';
        let currentEmail = localStorage.getItem('d24_email') || '';
        let cartItems = JSON.parse(localStorage.getItem('d24_cart_items')) || [];
        let allOrders = JSON.parse(localStorage.getItem('d24_orders')) || []; 
        let totalOrdersCompleted = parseInt(localStorage.getItem('d24_orders_done')) || 0;
        let totalSalesPLN = parseFloat(localStorage.getItem('d24_sales_pln')) || 0.00;
        let liveActivities = JSON.parse(localStorage.getItem('d24_live')) || [];
        let payoutHistory = JSON.parse(localStorage.getItem('d24_payouts')) || [];
        
        let selectedPaymentMethod = 'blik';
        let selectedPayoutMethod = 'blik'; 
        let blikTimerInterval = null;

        const currencyRates = {
            'PLN': { rate: 1.0, symbol: 'zł' },
            'EUR': { rate: 0.23, symbol: '€' },
            'USD': { rate: 0.25, symbol: '$' },
            'GBP': { rate: 0.20, symbol: '£' }
        };

        // --- SKRYPT GENERUJĄCY SPADAJĄCE IKONY W TLE ---
        function initFallingIcons() {
            const container = document.getElementById('falling-bg-container');
            if (!container) return;

            // Lista ikon FontAwesome, które będą "pływać" / spadać z góry na dół
            const icons = [
                'fa-shield-alt', 'fa-shopping-cart', 'fa-bolt', 'fa-coins', 
                'fa-gamepad', 'fa-credit-card', 'fa-store', 'fa-mobile-screen-button'
            ];

            const maxItems = 20; // Liczba jednocześnie spadających elementów

            function createFallingItem() {
                if (container.children.length >= maxItems) return;

                const item = document.createElement('div');
                item.className = 'falling-item';

                // Losowa ikona
                const randomIcon = icons[Math.floor(Math.random() * icons.length)];
                item.innerHTML = `<i class="fa-solid ${randomIcon}"></i>`;

                // Losowa pozycja pozioma (od 0% do 100% szerokości ekranu)
                const randomX = Math.random() * 100;
                // Losowy czas trwania animacji (od 6 do 14 sekund - im większa liczba, tym wolniej spadają)
                const randomDuration = Math.random() * 8 + 6;
                // Losowe opóźnienie startu
                const randomDelay = Math.random() * 5;
                // Losowa wielkość ikony
                const randomSize = Math.random() * 16 + 14;

                item.style.left = randomX + '%';
                item.style.fontSize = randomSize + 'px';
                item.style.animationDuration = randomDuration + 's';
                item.style.animationDelay = randomDelay + 's';

                container.appendChild(item);

                // Usuń element po zakończeniu animacji, aby nie obciążać pamięci
                setTimeout(() => {
                    item.remove();
                }, (randomDuration + randomDelay) * 1000);
            }

            // Twórz nowe elementy w odstępach czasu
            setInterval(createFallingItem, 600);
        }
        // ----------------------------------------------

        function zapiszDoStorage() {
            localStorage.setItem('d24_cart_val', rawCartValuePLN);
            localStorage.setItem('d24_cart_count', totalCartCount);
            localStorage.setItem('d24_curr', currentCurrency);
            localStorage.setItem('d24_lang', currentLanguage);
            localStorage.setItem('d24_theme', currentTheme);
            localStorage.setItem('d24_role', currentUserRole);
            localStorage.setItem('d24_email', currentEmail);
            localStorage.setItem('d24_cart_items', JSON.stringify(cartItems));
            localStorage.setItem('d24_orders', JSON.stringify(allOrders));
            localStorage.setItem('d24_orders_done', totalOrdersCompleted);
            localStorage.setItem('d24_sales_pln', totalSalesPLN);
            localStorage.setItem('d24_live', JSON.stringify(liveActivities));
            localStorage.setItem('d24_payouts', JSON.stringify(payoutHistory));
        }

        function dodajLiveLog(tekst) {
            let timeStr = new Date().toLocaleTimeString();
            liveActivities.unshift({ time: timeStr, text: tekst });
            if (liveActivities.length > 30) liveActivities.pop();
            zapiszDoStorage();
            renderujLiveFeed();
        }

        function renderujLiveFeed() {
            let container = document.getElementById('live-feed-list');
            if (!container) return;
            container.innerHTML = '';
            if (liveActivities.length === 0) {
                container.innerHTML = `<div style="font-size:12px; color:var(--text-sub); text-align:center; padding:10px;">Brak aktywności na żywo.</div>`;
                return;
            }
            liveActivities.forEach(item => {
                let div = document.createElement('div');
                div.className = 'live-item';
                div.innerHTML = `<span>${item.text}</span> <span class="live-time">${item.time}</span>`;
                container.appendChild(div);
            });
        }

        function formatPrice(plnAmount) {
            const curr = currencyRates[currentCurrency] || currencyRates['PLN'];
            const converted = plnAmount * curr.rate;
            if (currentCurrency === 'PLN') {
                return converted.toFixed(2).replace('.', ',') + ' ' + curr.symbol;
            } else {
                return curr.symbol + converted.toFixed(2);
            }
        }

        function updateAllPricesDisplay() {
            document.querySelectorAll('.product-card').forEach(card => {
                const basePLN = parseFloat(card.getAttribute('data-base-price'));
                card.querySelector('.product-price').innerText = formatPrice(basePLN);
            });

            document.getElementById('cart-total-val').innerText = formatPrice(rawCartValuePLN);
            document.getElementById('stat-monthly-turnover').innerText = formatPrice(totalSalesPLN);
            
            let elDashSales = document.getElementById('dash-val-sales');
            if(elDashSales) elDashSales.innerText = formatPrice(totalSalesPLN);
            
            let elDashOrders = document.getElementById('dash-val-orders');
            if(elDashOrders) elDashOrders.innerText = totalOrdersCompleted;
            
            let elLandOrders = document.getElementById('stat-landing-orders');
            if (elLandOrders) elLandOrders.innerText = totalOrdersCompleted;

            zapiszDoStorage();
        }

        function changeQty(btn, change) {
            const input = btn.parentNode.querySelector('.qty-input');
            let current = parseInt(input.value) || 1;
            current += change;
            if (current < 1) current = 1;
            input.value = current;
        }

        function addToCart(name, basePricePLN, btn) {
            const qtyInput = btn.parentNode.querySelector('.qty-input');
            const qty = parseInt(qtyInput.value) || 1;

            cartItems.push({ id: Date.now() + Math.random(), name: name, price: basePricePLN * qty, qty: qty });
            przeliczKoszyk();
            
            let who = currentEmail || 'Niezalogowany';
            dodajLiveLog(`🛒 [KOSZYK] ${who} dodał ${qty}x ${name}`);
            wyswietlToast(`Dodano ${qty}x ${name} do koszyka!`);
        }

        function szybkiZakup(name, basePricePLN) {
            cartItems.push({ id: Date.now() + Math.random(), name: name, price: basePricePLN, qty: 1 });
            przeliczKoszyk();
            toggleCart();
        }

        function usunZKoszyka(uniqueId) {
            cartItems = cartItems.filter(item => item.id !== uniqueId);
            przeliczKoszyk();
            wyswietlToast("Usunięto przedmiot z koszyka.");
        }

        function przeliczKoszyk() {
            totalCartCount = 0;
            rawCartValuePLN = 0;
            const list = document.getElementById('cart-items-list');
            if(list) {
                list.innerHTML = '';
                cartItems.forEach(item => {
                    totalCartCount += item.qty;
                    rawCartValuePLN += item.price;

                    const row = document.createElement('div');
                    row.className = 'cart-item-row';
                    row.innerHTML = `
                        <span>${item.name} (x${item.qty})</span>
                        <div style="display:flex; align-items:center; gap:8px;">
                            <b>${formatPrice(item.price)}</b>
                            <button class="remove-cart-item" onclick="usunZKoszyka(${item.id})">×</button>
                        </div>
                    `;
                    list.appendChild(row);
                });
            }

            document.getElementById('cart-count').innerText = totalCartCount;
            updateAllPricesDisplay();
        }

        function toggleCart() {
            if (cartItems.length === 0) {
                wyswietlToast("Koszyk jest pusty!");
                return;
            }
            przeliczKoszyk();
            document.getElementById('checkout-total-display').innerText = formatPrice(rawCartValuePLN);
            
            let checkoutEmailInput = document.getElementById('checkout-gmail');
            if(currentEmail) {
                checkoutEmailInput.value = currentEmail;
                checkoutEmailInput.readOnly = true;
            } else {
                checkoutEmailInput.readOnly = false;
                checkoutEmailInput.value = '';
            }
            
            document.getElementById('cart-modal').style.display = 'flex';
        }

        function zamknijKase() {
            document.getElementById('cart-modal').style.display = 'none';
        }

        function wybierzMetodePlatnosci(method, el) {
            selectedPaymentMethod = method;
            document.querySelectorAll('.pay-method-card').forEach(c => c.classList.remove('selected'));
            el.classList.add('selected');

            let blikBox = document.getElementById('blik-code-box');
            if (method === 'blik') {
                blikBox.style.display = 'block';
            } else {
                blikBox.style.display = 'none';
            }
        }

        function otworzModalWyplaty() {
            if (totalSalesPLN <= 0) {
                wyswietlToast("Brak środków do wypłaty!");
                return;
            }
            document.getElementById('payout-modal-total').innerText = formatPrice(totalSalesPLN);
            document.getElementById('payout-modal').style.display = 'flex';
        }

        function zamknijModalWyplaty() {
            document.getElementById('payout-modal').style.display = 'none';
        }

        function wybierzMetodeWypłaty(method, el) {
            selectedPayoutMethod = method;
            let parentModal = document.getElementById('payout-modal');
            parentModal.querySelectorAll('.pay-method-card').forEach(c => c.classList.remove('selected'));
            el.classList.add('selected');

            let label = document.getElementById('payout-input-label');
            let inputField = document.getElementById('payout-target-input');

            if (method === 'blik') {
                label.innerHTML = "Numer telefonu (BLIK)";
                inputField.placeholder = "np. +48 123 456 789";
            } else if (method === 'przelew') {
                label.innerHTML = "Numer konta bankowego (IBAN)";
                inputField.placeholder = "np. 12 3456 7890 ...";
            } else if (method === 'paypal') {
                label.innerHTML = "Adres E-mail PayPal";
                inputField.placeholder = "nazwa@mail.com";
            }
        }

        function zrealizujWyplate() {
            let val = document.getElementById('payout-target-input').value.trim();
            if (!val) {
                alert("Proszę uzupełnić dane odbiorcy wypłaty!");
                return;
            }

            let amountToPay = totalSalesPLN;
            
            payoutHistory.unshift({
                id: "#PAY-" + Math.floor(100000 + Math.random() * 900000),
                date: new Date().toLocaleString(),
                method: selectedPayoutMethod.toUpperCase(),
                target: val,
                amount: formatPrice(amountToPay),
                status: "Zrealizowano"
            });

            wyswietlToast(`Zlecono wypłatę kwoty ${formatPrice(amountToPay)} metodą: ${selectedPayoutMethod.toUpperCase()}`);
            totalSalesPLN = 0.00;
            updateAllPricesDisplay();
            zamknijModalWyplaty();
            document.getElementById('payout-target-input').value = '';
            
            renderujHistorieWyplat();
        }

        function renderujHistorieWyplat() {
            let container = document.getElementById('payout-history-list');
            if(!container) return;
            container.innerHTML = '';

            if(payoutHistory.length === 0) {
                container.innerHTML = `<p style="color:var(--text-sub); font-size:12px; text-align:center; padding:10px;">Brak zleconych wypłat w historii.</p>`;
                return;
            }

            payoutHistory.forEach(item => {
                let div = document.createElement('div');
                div.style.cssText = "background: var(--bg-main); border: 1px solid var(--border-color); padding: 12px; border-radius: 8px; display: flex; justify-content: space-between; align-items: center; font-size: 12px;";
                div.innerHTML = `
                    <div>
                        <b>${item.id}</b> <span class="status-badge">${item.status}</span>
                        <div style="color: var(--text-sub); margin-top: 3px;">Metoda: <b>${item.method}</b> (${item.target}) &bull; ${item.date}</div>
                    </div>
                    <div style="font-size: 14px; font-weight: 800; color: var(--accent-green);">${item.amount}</div>
                `;
                container.appendChild(div);
            });
        }

        function finalizujPlatnosc() {
            let gmailInput = document.getElementById('checkout-gmail').value.trim().toLowerCase();
            
            if (!gmailInput || !gmailInput.includes('@') || (!gmailInput.endsWith('@gmail.com') && !gmailInput.endsWith('@googlemail.com'))) {
                alert("Wymagany jest poprawny adres @gmail.com do sfinalizowania zakupów!");
                return;
            }

            if (currentEmail && currentEmail.toLowerCase() !== gmailInput && currentUserRole !== 'admin') {
                alert("Możesz kupować i widzieć rzeczy tylko z tego Gmaila, na którego się zalogowano (" + currentEmail + ")!");
                return;
            }

            if (selectedPaymentMethod === 'blik') {
                let blikCode = document.getElementById('blik-input').value.trim();
                if (blikCode.length !== 6) {
                    alert("Wpisz 6-cyfrowy kod BLIK!");
                    return;
                }
                zamknijKase();
                startBlikTimer(gmailInput);
                document.getElementById('blik-animation-overlay').style.display = 'flex';
                return;
            }

            zamknijKase();
            wykonajFinalizacjeZamowienia(gmailInput);
        }

        function startBlikTimer(gmailInput) {
            if (blikTimerInterval) clearInterval(blikTimerInterval);
            let timeLeft = 120;
            const timerDisplay = document.getElementById('blik-timer-display');
            
            updateTimerText(timeLeft, timerDisplay);

            blikTimerInterval = setInterval(() => {
                timeLeft--;
                updateTimerText(timeLeft, timerDisplay);

                if (timeLeft <= 116) { 
                    clearInterval(blikTimerInterval);
                    document.getElementById('blik-animation-overlay').style.display = 'none';
                    wykonajFinalizacjeZamowienia(gmailInput);
                }
            }, 1000);
        }

        function updateTimerText(seconds, el) {
            let m = Math.floor(seconds / 60);
            let s = seconds % 60;
            if(el) el.innerText = (m < 10 ? "0" + m : m) + ":" + (s < 10 ? "0" + s : s);
        }

        function wykonajFinalizacjeZamowienia(gmailInput) {
            totalOrdersCompleted++;
            totalSalesPLN += rawCartValuePLN;

            let orderIdClean = Math.floor(100000 + Math.random() * 900000);
            let orderId = "#ORD-" + orderIdClean;
            let itemsSummary = cartItems.map(i => `${i.name} (x${i.qty})`).join(', ');

            allOrders.unshift({
                id: orderId,
                date: new Date().toLocaleString(),
                items: itemsSummary,
                total: formatPrice(rawCartValuePLN),
                status: "Zrealizowano",
                email: gmailInput,
                messages: [
                    { sender: 'system', text: `Zamówienie ${orderId} zostało opłacone. Dane dostarczono na adres ${gmailInput}.` }
                ]
            });

            dodajLiveLog(`✅ [ZAKUP] Użytkownik ${gmailInput} opłacił zamówienie ${orderId}`);

            cartItems = [];
            przeliczKoszyk();
            zapiszDoStorage();

            document.getElementById('success-popup-overlay').style.display = 'flex';
        }

        function zamknijSukcesPopup() {
            document.getElementById('success-popup-overlay').style.display = 'none';
            let ordersBtn = document.querySelector('.sidebar .menu-btn:nth-child(3)');
            nawigacjaPanelu('orders', ordersBtn);
        }

        function wyswietlToast(tekst) {
            const t = document.getElementById('toast');
            t.innerText = tekst;
            t.style.display = 'block';
            setTimeout(() => { t.style.display = 'none'; }, 3000);
        }

        function zamknijModale() {
            document.querySelectorAll('.modal').forEach(m => m.style.display = 'none');
        }

        function pokazUserModal() { document.getElementById('user-modal').style.display = 'flex'; }
        function pokazAdminModal() { document.getElementById('admin-modal').style.display = 'flex'; }
        
        function zalogujUzytkownika() {
            let email = document.getElementById('user-email').value.trim().toLowerCase();
            let errBox = document.getElementById('user-email-error');
            
            if(!email.includes('@') || (!email.endsWith('@gmail.com') && !email.endsWith('@googlemail.com'))) {
                errBox.style.display = 'block';
                return;
            }
            errBox.style.display = 'none';
            
            currentEmail = email;
            currentUserRole = 'user';
            zapiszDoStorage();
            zamknijModale();
            przejdzDoPanelu();
            wyswietlToast("Zalogowano pomyślnie jako: " + email);
        }

        function zalogujAdmina() {
            let l = document.getElementById('admin-login').value;
            let p = document.getElementById('admin-pass').value;
            if(l === 'admin' && p === 'admin123') {
                currentUserRole = 'admin';
                currentEmail = 'admin@dostawca24h.pl';
                zapiszDoStorage();
                zamknijModale();
                przejdzDoPanelu();
                wyswietlToast("Zalogowano jako Administrator.");
            } else {
                document.getElementById('admin-error').style.display = 'block';
            }
        }

        function wyloguj() {
            currentUserRole = 'user';
            currentEmail = '';
            zapiszDoStorage();
            document.getElementById('dashboard-page').style.display = 'none';
            document.getElementById('landing-page').style.display = 'flex';
            document.getElementById('auth-buttons').style.display = 'flex';
            document.getElementById('user-info').style.display = 'none';
            wyswietlToast("Wylogowano pomyślnie.");
        }

        function przejdzDoPanelu() {
            document.getElementById('landing-page').style.display = 'none';
            document.getElementById('dashboard-page').style.display = 'flex';
            document.getElementById('auth-buttons').style.display = 'none';
            let uInfo = document.getElementById('user-info');
            uInfo.style.display = 'flex';
            document.getElementById('user-display-name').innerText = currentEmail;
            budujSidebar();
            
            if (currentUserRole === 'admin') {
                nawigacjaPanelu('dashboard');
            } else {
                nawigacjaPanelu('products');
            }
            renderujLiveFeed();
        }

        function budujSidebar() {
            let sb = document.getElementById('sidebar-menu');
            let htmlContent = '';
            
            if (currentUserRole === 'admin') {
                htmlContent += `<div class="menu-btn active" onclick="nawigacjaPanelu('dashboard', this)"><i class="fas fa-chart-pie"></i> Dashboard</div>`;
            }
            
            htmlContent += `
                <div class="menu-btn ${currentUserRole !== 'admin' ? 'active' : ''}" onclick="nawigacjaPanelu('products', this)"><i class="fas fa-shopping-bag"></i> Konta Serwisowe</div>
                <div class="menu-btn" onclick="nawigacjaPanelu('reviews', this)"><i class="fas fa-star"></i> Opinie</div>
                <div class="menu-btn" onclick="nawigacjaPanelu('orders', this)"><i class="fas fa-box"></i> ${currentUserRole === 'admin' ? 'Wszystkie Zamówienia (Admin)' : 'Moje Zamówienia'}</div>
            `;

            if (currentUserRole === 'admin') {
                htmlContent += `<div class="menu-btn" onclick="nawigacjaPanelu('payout', this)"><i class="fas fa-money-bill-transfer"></i> Zlecone Payout</div>`;
            }

            htmlContent += `
                <div class="menu-btn" onclick="nawigacjaPanelu('settings', this)"><i class="fas fa-cog"></i> Ustawienia</div>
                <div class="menu-btn" onclick="wyloguj()" style="color:var(--accent-red)"><i class="fas fa-sign-out-alt"></i> Wyloguj się</div>
            `;
            sb.innerHTML = htmlContent;
        }

        function nawigacjaPanelu(viewId, el) {
            if (viewId === 'dashboard' && currentUserRole !== 'admin') {
                return;
            }
            if (viewId === 'payout' && currentUserRole !== 'admin') {
                return;
            }

            if(el) {
                document.querySelectorAll('.sidebar .menu-btn').forEach(b => b.classList.remove('active'));
                el.classList.add('active');
            }
            ['dashboard', 'products', 'reviews', 'orders', 'payout', 'settings'].forEach(v => {
                let elem = document.getElementById('view-' + v);
                if(elem) {
                    if ((v === 'dashboard' || v === 'payout') && currentUserRole !== 'admin') {
                        elem.style.display = 'none';
                    } else {
                        elem.style.display = (v === viewId) ? 'block' : 'none';
                    }
                }
            });
            if(viewId === 'orders') renderujZamowienia();
            if(viewId === 'payout' && currentUserRole === 'admin') renderujHistorieWyplat();
        }

        function renderujZamowienia() {
            let container = document.getElementById('orders-container-list');
            if(!container) return;
            container.innerHTML = '';

            let filteredOrders = allOrders;
            if (currentUserRole !== 'admin') {
                filteredOrders = allOrders.filter(ord => ord.email.toLowerCase() === currentEmail.toLowerCase());
            }

            if(filteredOrders.length === 0) {
                container.innerHTML = `<p style="color:var(--text-sub); font-size:13px;">Brak zamówień do wyświetlenia.</p>`;
                return;
            }

            filteredOrders.forEach((ord) => {
                let idx = allOrders.findIndex(o => o.id === ord.id);

                let card = document.createElement('div');
                card.className = 'order-card';
                card.innerHTML = `
                    <div class="order-header">
                        <div>
                            <b>${ord.id}</b> <span class="status-badge">${ord.status}</span>
                            <div style="font-size:11px; color:var(--text-sub); margin-top:2px;">${ord.date} | Gmail klienta: <b>${ord.email}</b></div>
                        </div>
                        <div style="font-size:14px; font-weight:800; color:var(--accent-green);">${ord.total}</div>
                    </div>
                    <div style="font-size:12px; margin-bottom:10px;"><b>Zakupione:</b> ${ord.items}</div>
                    <div class="chat-container">
                        <div style="font-size:11px; font-weight:700; color:var(--accent-green); margin-bottom:6px;">
                            <i class="fa-solid fa-comments"></i> Czaty: Klient (${ord.email}) &harr; Administrator
                        </div>
                        <div class="chat-messages" id="chat-msgs-${idx}"></div>
                        <div class="chat-input-box">
                            <input type="text" id="chat-input-${idx}" placeholder="${currentUserRole === 'admin' ? 'Napisz odpowiedź jako Administrator...' : 'Napisz wiadomość do administratora...'}">
                            <button class="btn btn-green" style="padding:6px 12px; font-size:11px;" onclick="wyslijWiadomosc(${idx})">Wyślij</button>
                        </div>
                    </div>
                `;
                container.appendChild(card);
                renderujWiadomosciCztu(idx);
            });
        }

        function renderujWiadomosciCztu(idx) {
            let box = document.getElementById(`chat-msgs-${idx}`);
            if(!box) return;
            box.innerHTML = '';
            
            allOrders[idx].messages.forEach(m => {
                let mDiv = document.createElement('div');
                let senderClass = 'msg-system';
                let senderPrefix = '';

                if (m.sender === 'user') {
                    senderClass = 'msg-user';
                    senderPrefix = 'Klient: ';
                } else if (m.sender === 'admin') {
                    senderClass = 'msg-admin';
                    senderPrefix = 'Admin: ';
                } else {
                    senderPrefix = 'System: ';
                }

                mDiv.className = `msg ${senderClass}`;
                mDiv.innerHTML = `<b>${senderPrefix}</b>${m.text}`;
                box.appendChild(mDiv);
            });
            box.scrollTop = box.scrollHeight;
        }

        function wyslijWiadomosc(idx) {
            let input = document.getElementById(`chat-input-${idx}`);
            let text = input.value.trim();
            if(!text) return;

            let senderType = (currentUserRole === 'admin') ? 'admin' : 'user';

            allOrders[idx].messages.push({ sender: senderType, text: text });
            input.value = '';
            zapiszDoStorage();
            renderujWiadomosciCztu(idx);
            wyswietlToast("Wiadomość została wysłana!");
        }

        function filtrKategorii(cat, btn) {
            document.querySelectorAll('.category-filters .filter-tab-btn').forEach(b => b.classList.remove('active'));
            btn.classList.add('active');
            document.querySelectorAll('.products-grid .product-card').forEach(card => {
                let cardCat = card.getAttribute('data-category');
                if(cat === 'all' || cardCat === cat) {
                    card.style.display = 'flex';
                } else {
                    card.style.display = 'none';
                }
            });
        }

        function zmienMotyw(theme) {
            currentTheme = theme;
            document.body.className = '';
            if(theme === 'light') document.body.classList.add('light-theme');
            else if(theme === 'orange-black') document.body.classList.add('orange-black-theme');
            else if(theme === 'pink-black') document.body.classList.add('pink-black-theme');
            zapiszDoStorage();
        }

        function zmienWalute(curr) {
            currentCurrency = curr;
            updateAllPricesDisplay();
        }

        function zmienJezyk(lang) {
            currentLanguage = lang;
            zapiszDoStorage();
        }

        function resetujStatystykiDzienne() {
            totalSalesPLN = 0.00;
            totalOrdersCompleted = 0;
            updateAllPricesDisplay();
            wyswietlToast("Zresetowano statystyki dzienne.");
        }

        function nawigacjaGorna(tab, el) {
            document.querySelectorAll('.top-nav-links a').forEach(a => a.classList.remove('active'));
            if(el) el.classList.add('active');
            if(tab === 'contact') {
                document.getElementById('contact-overlay').style.display = 'flex';
            }
        }

        function zamknijKontakt() {
            document.getElementById('contact-overlay').style.display = 'none';
        }

        window.onload = function() {
            zmienMotyw(currentTheme);
            document.getElementById('theme-selector').value = currentTheme;
            document.getElementById('language-selector').value = currentLanguage;
            przeliczKoszyk();
            
            // Uruchomienie efektu spadających elementów
            initFallingIcons();

            if(currentUserRole === 'admin' || currentEmail) {
                if(currentUserRole === 'admin' && !currentEmail) currentEmail = 'admin@dostawca24h.pl';
                przejdzDoPanelu();
            }
        };
    </script>
</body>
</html>

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>متجر الكل - كل الميزات في مكان واحد</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-dark: #0a0a2a;
            --secondary-dark: #1a1a3a;
            --accent: #ff6b35;
            --accent-light: #ff8e53;
            --text: #ffffff;
            --text-secondary: #b0b0c0;
            --card-bg: rgba(30, 30, 60, 0.95);
            --gradient: linear-gradient(135deg, #0a0a2a 0%, #1a1a3a 50%, #2a2a5a 100%);
            --glow: 0 0 30px rgba(255, 107, 53, 0.4);
            --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: var(--gradient);
            color: var(--text);
            line-height: 1.6;
            overflow-x: hidden;
        }

        .container {
            width: 90%;
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* الهيدر المتقدم */
        .main-header {
            background: rgba(10, 10, 42, 0.95);
            backdrop-filter: blur(20px);
            padding: 15px 0;
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 1000;
            border-bottom: 2px solid var(--accent);
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 30px;
        }

        .logo-section {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .logo-img {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            border: 3px solid var(--accent);
            box-shadow: var(--glow);
        }

        .logo-text h1 {
            font-size: 28px;
            background: linear-gradient(135deg, var(--accent), var(--accent-light));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        /* شريط البحث المتقدم مع الذكاء الاصطناعي */
        .ai-search-container {
            flex: 1;
            max-width: 600px;
            position: relative;
        }

        .ai-search-box {
            width: 100%;
            padding: 15px 50px 15px 20px;
            background: var(--card-bg);
            border: 2px solid rgba(255, 107, 53, 0.3);
            border-radius: 30px;
            color: var(--text);
            font-size: 16px;
            transition: var(--transition);
        }

        .ai-search-box:focus {
            outline: none;
            border-color: var(--accent);
            box-shadow: var(--glow);
        }

        .search-features {
            position: absolute;
            left: 15px;
            top: 50%;
            transform: translateY(-50%);
            display: flex;
            gap: 10px;
        }

        .search-feature-btn {
            background: none;
            border: none;
            color: var(--text-secondary);
            cursor: pointer;
            transition: var(--transition);
            font-size: 14px;
        }

        .search-feature-btn:hover {
            color: var(--accent);
        }

        /* التنقل المتقدم */
        .advanced-nav {
            display: flex;
            gap: 20px;
            align-items: center;
        }

        .nav-btn {
            background: rgba(255, 107, 53, 0.1);
            border: 1px solid var(--accent);
            color: var(--text);
            padding: 10px 20px;
            border-radius: 25px;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .nav-btn:hover {
            background: var(--accent);
            transform: translateY(-2px);
        }

        /* القسم الرئيسي مع الواقع المعزز */
        .hero-ar-section {
            background: linear-gradient(rgba(10, 10, 42, 0.9), rgba(26, 26, 58, 0.9)), url('https://images.unsplash.com/photo-1556228453-efd6c1ff04f6?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            padding: 180px 0 100px;
            text-align: center;
            position: relative;
        }

        .ar-feature-badge {
            background: var(--accent);
            color: white;
            padding: 10px 20px;
            border-radius: 25px;
            display: inline-block;
            margin-bottom: 20px;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        /* نظام التصنيفات الذكي */
        .smart-categories {
            display: flex;
            gap: 15px;
            margin: 40px 0;
            flex-wrap: wrap;
            justify-content: center;
        }

        .smart-category {
            background: var(--card-bg);
            padding: 15px 25px;
            border-radius: 30px;
            cursor: pointer;
            transition: var(--transition);
            border: 2px solid transparent;
            position: relative;
            overflow: hidden;
        }

        .smart-category::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 107, 53, 0.2), transparent);
            transition: var(--transition);
        }

        .smart-category:hover::before {
            left: 100%;
        }

        .smart-category.active {
            background: var(--accent);
            transform: translateY(-5px);
            box-shadow: var(--glow);
        }

        /* منتجات الواقع المعزز */
        .ar-products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }

        .ar-product-card {
            background: var(--card-bg);
            border-radius: 20px;
            overflow: hidden;
            transition: var(--transition);
            border: 1px solid rgba(255, 255, 255, 0.1);
            position: relative;
        }

        .ar-product-card:hover {
            transform: translateY(-10px) scale(1.02);
            border-color: var(--accent);
            box-shadow: var(--glow);
        }

        .ar-badge {
            position: absolute;
            top: 15px;
            right: 15px;
            background: var(--accent);
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 12px;
            z-index: 2;
        }

        .ar-preview {
            height: 200px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
        }

        .ar-icon {
            font-size: 60px;
            color: white;
            animation: float 3s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }

        .product-actions {
            display: flex;
            gap: 10px;
            padding: 20px;
        }

        .action-btn {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            font-weight: 600;
        }

        .buy-now {
            background: var(--accent);
            color: white;
        }

        .buy-now:hover {
            background: var(--accent-light);
            transform: translateY(-2px);
        }

        .ar-view {
            background: rgba(255, 107, 53, 0.1);
            color: var(--accent);
            border: 1px solid var(--accent);
        }

        .ar-view:hover {
            background: var(--accent);
            color: white;
        }

        /* قسم الدفع البيومتري */
        .biometric-section {
            background: var(--card-bg);
            padding: 60px 0;
            margin: 50px 0;
            border-radius: 30px;
            text-align: center;
        }

        .biometric-options {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin-top: 40px;
            flex-wrap: wrap;
        }

        .biometric-option {
            background: rgba(255, 255, 255, 0.1);
            padding: 30px;
            border-radius: 20px;
            transition: var(--transition);
            cursor: pointer;
            border: 2px solid transparent;
        }

        .biometric-option:hover {
            border-color: var(--accent);
            transform: translateY(-5px);
        }

        .biometric-icon {
            font-size: 40px;
            margin-bottom: 15px;
            color: var(--accent);
        }

        /* التتبع الحي للشحن */
        .live-tracking {
            background: linear-gradient(135deg, var(--primary-dark), var(--secondary-dark));
            padding: 60px 0;
            border-radius: 30px;
            margin: 50px 0;
        }

        .tracking-map {
            height: 300px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            margin: 30px 0;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
        }

        .delivery-truck {
            position: absolute;
            font-size: 40px;
            color: var(--accent);
            animation: drive 10s linear infinite;
        }

        @keyframes drive {
            0% { left:

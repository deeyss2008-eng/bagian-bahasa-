<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bagian Bahasa - Bahasa Arab</title>
    
    <!-- Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #00b09b;
            --secondary: #1e90ff;
            --dark: #0b4d3a;
            --light: #00ffcc;
            --gradient: linear-gradient(135deg, #00b09b, #1e90ff);
            --shadow: 0 5px 20px rgba(0,0,0,0.2);
            --transition: all 0.3s ease;
            --glow: 0 0 15px rgba(0,255,204,0.3);
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #0b4d3a, #1a4d8c);
            color: #fff;
            min-height: 100vh;
            line-height: 1.6;
            position: relative;
        }

        /* Background Pattern Halus */
        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: 
                radial-gradient(circle at 20% 30%, rgba(0, 255, 204, 0.03) 0%, transparent 30%),
                radial-gradient(circle at 80% 70%, rgba(30, 144, 255, 0.03) 0%, transparent 30%);
            pointer-events: none;
            z-index: -1;
            animation: backgroundShift 20s ease-in-out infinite;
        }

        @keyframes backgroundShift {
            0%, 100% { opacity: 0.5; }
            50% { opacity: 1; }
        }

        /* Simple Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }

        ::-webkit-scrollbar-track {
            background: rgba(255,255,255,0.1);
        }

        ::-webkit-scrollbar-thumb {
            background: var(--gradient);
            border-radius: 4px;
            transition: var(--transition);
        }

        ::-webkit-scrollbar-thumb:hover {
            filter: brightness(1.2);
        }

        /* Navigation dengan Efek Glass */
        .navbar {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 1rem 5%;
            background: rgba(11, 77, 58, 0.9);
            backdrop-filter: blur(10px);
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            border-bottom: 2px solid rgba(0,255,204,0.2);
            transform: translateY(0);
            transition: var(--transition);
            animation: slideDown 0.5s;
        }

        @keyframes slideDown {
            from {
                transform: translateY(-100%);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        .navbar.scrolled {
            padding: 0.7rem 5%;
            background: rgba(11, 77, 58, 0.95);
            box-shadow: 0 5px 20px rgba(0,0,0,0.3);
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            background: var(--gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            position: relative;
            animation: glowPulse 2s ease-in-out infinite;
        }

        @keyframes glowPulse {
            0%, 100% { filter: drop-shadow(0 0 5px rgba(0,255,204,0.3)); }
            50% { filter: drop-shadow(0 0 15px rgba(0,255,204,0.6)); }
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        .nav-links a {
            color: #fff;
            text-decoration: none;
            font-weight: 500;
            padding: 0.5rem 1rem;
            border-radius: 50px;
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }

        .nav-links a::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            border-radius: 50%;
            background: rgba(255,255,255,0.3);
            transform: translate(-50%, -50%);
            transition: width 0.3s, height 0.3s;
            z-index: -1;
        }

        .nav-links a:hover::before {
            width: 200px;
            height: 200px;
        }

        .nav-links a:hover,
        .nav-links a.active {
            background: var(--gradient);
            color: var(--dark);
            transform: translateY(-2px);
            box-shadow: var(--glow);
        }

        .admin-btn {
            background: var(--gradient);
            color: var(--dark) !important;
            animation: pulse 2s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        /* Hero Section dengan Efek */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 0 5%;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: 'اللغة العربية';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 15vw;
            font-family: 'Amiri', serif;
            color: rgba(255,255,255,0.02);
            white-space: nowrap;
            pointer-events: none;
            z-index: 0;
            animation: rotate 30s linear infinite;
        }

        @keyframes rotate {
            from { transform: translate(-50%, -50%) rotate(0deg); }
            to { transform: translate(-50%, -50%) rotate(360deg); }
        }

        .hero-content {
            max-width: 800px;
            position: relative;
            z-index: 1;
            animation: fadeInUp 1s ease;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .hero-subtitle {
            font-size: 1.1rem;
            color: var(--light);
            letter-spacing: 3px;
            margin-bottom: 1rem;
            position: relative;
            display: inline-block;
        }

        .hero-subtitle::before,
        .hero-subtitle::after {
            content: '✦';
            margin: 0 10px;
            opacity: 0.5;
            animation: twinkle 1.5s ease-in-out infinite;
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0.3; }
            50% { opacity: 1; }
        }

        .hero-title {
            font-size: 3.5rem;
            font-family: 'Amiri', serif;
            margin-bottom: 2rem;
            line-height: 1.3;
            animation: slideInRight 1s ease 0.2s both;
        }

        @keyframes slideInRight {
            from {
                opacity: 0;
                transform: translateX(-30px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .hero-title span {
            background: var(--gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-size: 4rem;
            position: relative;
            display: inline-block;
        }

        .hero-title span::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 100%;
            height: 3px;
            background: var(--gradient);
            transform: scaleX(0);
            animation: underline 1s ease 1s forwards;
        }

        @keyframes underline {
            to { transform: scaleX(1); }
        }

        /* Arabic Quote dengan Efek */
        .arabic-quote {
            background: rgba(255,255,255,0.05);
            backdrop-filter: blur(5px);
            border-radius: 30px;
            padding: 2rem;
            margin: 2rem 0;
            border: 2px solid rgba(0,255,204,0.2);
            position: relative;
            overflow: hidden;
            animation: fadeInScale 1s ease 0.4s both;
        }

        @keyframes fadeInScale {
            from {
                opacity: 0;
                transform: scale(0.9);
            }
            to {
                opacity: 1;
                transform: scale(1);
            }
        }

        .arabic-quote::before {
            content: '❝';
            position: absolute;
            top: -20px;
            left: 10px;
            font-size: 8rem;
            color: rgba(0,255,204,0.1);
            font-family: serif;
            animation: float 3s ease-in-out infinite;
        }

        .arabic-quote::after {
            content: '❞';
            position: absolute;
            bottom: -60px;
            right: 10px;
            font-size: 8rem;
            color: rgba(30,144,255,0.1);
            font-family: serif;
            animation: float 3s ease-in-out infinite reverse;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        .arabic-text {
            font-family: 'Amiri', serif;
            font-size: 2rem;
            line-height: 1.8;
            margin-bottom: 1rem;
            direction: rtl;
            position: relative;
            z-index: 1;
            animation: textGlow 3s ease-in-out infinite;
        }

        @keyframes textGlow {
            0%, 100% { text-shadow: 0 0 10px rgba(0,255,204,0.3); }
            50% { text-shadow: 0 0 20px rgba(0,255,204,0.6); }
        }

        .arabic-translation {
            font-size: 1.1rem;
            color: rgba(255,255,255,0.9);
            font-style: italic;
            padding-top: 1rem;
            border-top: 2px solid rgba(0,255,204,0.3);
            position: relative;
            z-index: 1;
        }

        /* Buttons dengan Efek */
        .btn {
            padding: 1rem 2rem;
            border-radius: 50px;
            font-weight: 600;
            text-decoration: none;
            transition: var(--transition);
            border: none;
            cursor: pointer;
            font-size: 1rem;
            display: inline-block;
            position: relative;
            overflow: hidden;
            animation: fadeInUp 1s ease 0.6s both;
        }

        .btn::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            border-radius: 50%;
            background: rgba(255,255,255,0.3);
            transform: translate(-50%, -50%);
            transition: width 0.5s, height 0.5s;
        }

        .btn:hover::before {
            width: 300px;
            height: 300px;
        }

        .btn-primary {
            background: var(--gradient);
            color: var(--dark);
            box-shadow: 0 5px 15px rgba(0,255,204,0.3);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(0,255,204,0.5);
        }

        .btn-outline {
            border: 2px solid var(--light);
            color: #fff;
            background: transparent;
        }

        .btn-outline:hover {
            background: rgba(0,255,204,0.1);
            border-color: var(--secondary);
        }

        /* Sections */
        section {
            padding: 80px 5%;
            position: relative;
        }

        section:nth-child(even) {
            background: rgba(255,255,255,0.02);
        }

        .section-header {
            text-align: center;
            margin-bottom: 50px;
            animation: fadeInDown 0.8s ease;
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .section-subtitle {
            color: var(--light);
            font-size: 1rem;
            letter-spacing: 3px;
            margin-bottom: 0.5rem;
            position: relative;
            display: inline-block;
        }

        .section-subtitle::before,
        .section-subtitle::after {
            content: '';
            position: absolute;
            top: 50%;
            width: 30px;
            height: 2px;
            background: var(--gradient);
            animation: lineExpand 1s ease;
        }

        @keyframes lineExpand {
            from { width: 0; }
            to { width: 30px; }
        }

        .section-subtitle::before {
            right: -40px;
        }

        .section-subtitle::after {
            left: -40px;
        }

        .section-title {
            font-size: 2.5rem;
            font-family: 'Amiri', serif;
            animation: fadeIn 1s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .section-title span {
            color: var(--secondary);
            position: relative;
            display: inline-block;
        }

        .section-title span::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 100%;
            height: 2px;
            background: var(--gradient);
            transform: scaleX(0);
            transform-origin: left;
            animation: slideIn 0.8s ease 0.5s forwards;
        }

        @keyframes slideIn {
            to { transform: scaleX(1); }
        }

        /* Stats Cards dengan Efek */
        .stats-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1.5rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .stat-card {
            background: rgba(255,255,255,0.05);
            backdrop-filter: blur(5px);
            border-radius: 20px;
            padding: 2rem;
            text-align: center;
            transition: var(--transition);
            border: 2px solid transparent;
            animation: fadeInScale 0.8s ease;
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .stat-card::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(0,255,204,0.1), transparent 70%);
            opacity: 0;
            transition: opacity 0.5s;
            transform: rotate(45deg);
        }

        .stat-card:hover {
            transform: translateY(-10px) scale(1.02);
            background: rgba(255,255,255,0.1);
            border-color: var(--light);
            box-shadow: var(--glow);
        }

        .stat-card:hover::before {
            opacity: 1;
        }

        .stat-card:active {
            transform: scale(0.95);
        }

        .stat-icon {
            font-size: 2.5rem;
            color: var(--light);
            margin-bottom: 1rem;
            transition: var(--transition);
        }

        .stat-card:hover .stat-icon {
            transform: scale(1.2) rotate(360deg);
        }

        .stat-number {
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--light);
            transition: var(--transition);
        }

        .stat-card:hover .stat-number {
            transform: scale(1.1);
        }

        /* Motivation Grid dengan Efek */
        .motivation-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 1.5rem;
            max-width: 1400px;
            margin: 0 auto;
        }

        .motivation-card {
            background: rgba(255,255,255,0.05);
            backdrop-filter: blur(5px);
            border-radius: 20px;
            padding: 2rem;
            transition: var(--transition);
            border: 2px solid transparent;
            animation: slideInLeft 0.8s ease;
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        @keyframes slideInLeft {
            from {
                opacity: 0;
                transform: translateX(-30px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .motivation-card::before {
            content: '';
            position: absolute;
            left: 0;
            top: 0;
            bottom: 0;
            width: 4px;
            background: var(--gradient);
            transform: scaleY(0);
            transition: transform 0.3s;
            transform-origin: top;
        }

        .motivation-card:hover {
            transform: translateY(-5px) translateX(5px);
            background: rgba(255,255,255,0.1);
            border-color: var(--light);
            box-shadow: var(--glow);
        }

        .motivation-card:hover::before {
            transform: scaleY(1);
        }

        .card-icon {
            font-size: 2rem;
            color: var(--light);
            margin-bottom: 1rem;
            transition: var(--transition);
        }

        .motivation-card:hover .card-icon {
            transform: rotate(10deg) scale(1.2);
        }

        .motivation-arabic {
            font-family: 'Amiri', serif;
            font-size: 1.8rem;
            text-align: right;
            margin-bottom: 1rem;
            line-height: 1.6;
            transition: var(--transition);
        }

        .motivation-card:hover .motivation-arabic {
            color: var(--light);
        }

        .motivation-translation {
            color: rgba(255,255,255,0.9);
            margin-bottom: 1rem;
            font-style: italic;
            transition: var(--transition);
        }

        .motivation-author {
            color: var(--secondary);
            text-align: right;
            transition: var(--transition);
        }

        .motivation-card:hover .motivation-author {
            color: var(--light);
        }

        /* Gallery dengan Efek */
        .gallery-filter {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-bottom: 2rem;
            flex-wrap: wrap;
            animation: fadeInUp 0.8s ease;
        }

        .filter-btn {
            padding: 0.8rem 2rem;
            border: 2px solid rgba(0,255,204,0.3);
            background: transparent;
            color: #fff;
            border-radius: 50px;
            cursor: pointer;
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }

        .filter-btn::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            border-radius: 50%;
            background: rgba(255,255,255,0.3);
            transform: translate(-50%, -50%);
            transition: width 0.3s, height 0.3s;
            z-index: -1;
        }

        .filter-btn:hover::before {
            width: 200px;
            height: 200px;
        }

        .filter-btn.active,
        .filter-btn:hover {
            background: var(--gradient);
            color: var(--dark);
            border-color: transparent;
            transform: translateY(-2px);
            box-shadow: var(--glow);
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 1.5rem;
            max-width: 1400px;
            margin: 0 auto;
        }

        .gallery-item {
            position: relative;
            border-radius: 15px;
            overflow: hidden;
            aspect-ratio: 1;
            cursor: pointer;
            border: 3px solid transparent;
            transition: var(--transition);
            animation: fadeInScale 0.8s ease;
        }

        .gallery-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(135deg, rgba(0,255,204,0.3), rgba(30,144,255,0.3));
            opacity: 0;
            transition: opacity 0.3s;
            z-index: 1;
        }

        .gallery-item:hover::before {
            opacity: 1;
        }

        .gallery-item:hover {
            transform: scale(1.05) rotate(2deg);
            border-color: var(--light);
            box-shadow: var(--glow);
            z-index: 10;
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: var(--transition);
        }

        .gallery-item:hover img {
            transform: scale(1.2);
        }

        .gallery-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(transparent, rgba(0,0,0,0.9));
            color: #fff;
            padding: 1rem;
            transform: translateY(100%);
            transition: var(--transition);
            z-index: 2;
        }

        .gallery-item:hover .gallery-overlay {
            transform: translateY(0);
        }

        /* Admin Modal dengan Efek */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(11, 77, 58, 0.95);
            backdrop-filter: blur(10px);
            z-index: 2000;
            overflow-y: auto;
            animation: fadeIn 0.3s ease;
        }

        .modal-content {
            background: rgba(255,255,255,0.05);
            width: 90%;
            max-width: 1000px;
            margin: 50px auto;
            border-radius: 30px;
            border: 2px solid rgba(0,255,204,0.2);
            transform: scale(0.9);
            animation: modalScale 0.3s ease forwards;
        }

        @keyframes modalScale {
            to {
                transform: scale(1);
            }
        }

        .modal-header {
            background: var(--gradient);
            color: var(--dark);
            padding: 1.5rem;
            border-radius: 30px 30px 0 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: relative;
            overflow: hidden;
        }

        .modal-header::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.2), transparent 70%);
            animation: rotate 20s linear infinite;
        }

        .modal-header h2 {
            font-size: 1.8rem;
            position: relative;
            z-index: 1;
        }

        .close {
            font-size: 2.5rem;
            cursor: pointer;
            transition: var(--transition);
            position: relative;
            z-index: 1;
        }

        .close:hover {
            transform: rotate(90deg) scale(1.2);
            color: var(--dark);
        }

        .modal-body {
            padding: 2rem;
        }

        /* Admin Tabs */
        .admin-tabs {
            display: flex;
            gap: 1rem;
            margin-bottom: 2rem;
            border-bottom: 2px solid rgba(0,255,204,0.2);
            padding-bottom: 1rem;
        }

        .tab-btn {
            padding: 0.8rem 2rem;
            background: transparent;
            border: 2px solid rgba(0,255,204,0.3);
            color: #fff;
            border-radius: 50px;
            cursor: pointer;
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }

        .tab-btn::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            border-radius: 50%;
            background: rgba(255,255,255,0.3);
            transform: translate(-50%, -50%);
            transition: width 0.3s, height 0.3s;
            z-index: -1;
        }

        .tab-btn:hover::before {
            width: 200px;
            height: 200px;
        }

        .tab-btn.active {
            background: var(--gradient);
            color: var(--dark);
            border-color: transparent;
            transform: translateY(-2px);
            box-shadow: var(--glow);
        }

        /* Forms dengan Efek */
        .form-group {
            margin-bottom: 1.5rem;
            animation: slideInRight 0.5s ease;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: var(--light);
            font-weight: 500;
            transition: var(--transition);
        }

        .form-group input,
        .form-group textarea,
        .form-group select {
            width: 100%;
            padding: 0.8rem;
            background: rgba(255,255,255,0.1);
            border: 2px solid rgba(0,255,204,0.2);
            border-radius: 10px;
            color: #fff;
            font-size: 1rem;
            transition: var(--transition);
        }

        .form-group input:focus,
        .form-group textarea:focus,
        .form-group select:focus {
            outline: none;
            border-color: var(--light);
            box-shadow: 0 0 20px rgba(0,255,204,0.2);
            transform: scale(1.02);
            background: rgba(0,255,204,0.1);
        }

        .form-group textarea {
            min-height: 100px;
            resize: vertical;
        }

        .file-upload {
            border: 3px dashed rgba(0,255,204,0.3);
            border-radius: 20px;
            padding: 2rem;
            text-align: center;
            cursor: pointer;
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }

        .file-upload::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(0,255,204,0.1), transparent 70%);
            opacity: 0;
            transition: opacity 0.3s;
        }

        .file-upload:hover::before {
            opacity: 1;
        }

        .file-upload:hover {
            border-color: var(--light);
            transform: scale(1.02);
        }

        .file-upload i {
            font-size: 2.5rem;
            color: var(--light);
            margin-bottom: 1rem;
            animation: bounce 2s ease-in-out infinite;
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        .preview-image {
            max-width: 100%;
            max-height: 200px;
            margin-top: 1rem;
            border-radius: 10px;
            border: 3px solid var(--light);
            animation: fadeInScale 0.3s ease;
        }

        /* Items List */
        .items-list {
            margin-top: 2rem;
            max-height: 400px;
            overflow-y: auto;
        }

        .list-item {
            background: rgba(255,255,255,0.05);
            border-radius: 10px;
            padding: 1rem;
            margin-bottom: 1rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: var(--transition);
            animation: slideInLeft 0.3s ease;
            border: 2px solid transparent;
        }

        .list-item:hover {
            background: rgba(255,255,255,0.1);
            border-color: var(--light);
            transform: translateX(5px);
            box-shadow: var(--glow);
        }

        .list-item-actions {
            display: flex;
            gap: 0.5rem;
        }

        .btn-icon {
            width: 35px;
            height: 35px;
            border-radius: 50%;
            border: none;
            cursor: pointer;
            transition: var(--transition);
            font-size: 1rem;
        }

        .btn-edit {
            background: var(--primary);
            color: #fff;
        }

        .btn-delete {
            background: #ff6b6b;
            color: #fff;
        }

        .btn-icon:hover {
            transform: scale(1.2) rotate(360deg);
            box-shadow: var(--glow);
        }

        /* Footer dengan Efek */
        footer {
            background: rgba(8, 59, 45, 0.9);
            backdrop-filter: blur(5px);
            padding: 3rem 5% 1rem;
            margin-top: 2rem;
            position: relative;
            overflow: hidden;
        }

        footer::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(0,255,204,0.05), transparent 70%);
            animation: rotate 30s linear infinite;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto 2rem;
            position: relative;
            z-index: 1;
        }

        .footer-logo {
            font-size: 1.8rem;
            font-weight: 700;
            background: var(--gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 1rem;
            animation: glowPulse 2s ease-in-out infinite;
        }

        .footer-links h4 {
            color: var(--light);
            margin-bottom: 1rem;
            position: relative;
            padding-bottom: 0.5rem;
        }

        .footer-links h4::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 50px;
            height: 2px;
            background: var(--gradient);
            animation: lineExpand 1s ease;
        }

        .footer-links ul {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 0.5rem;
            transition: var(--transition);
        }

        .footer-links li:hover {
            transform: translateX(5px);
        }

        .footer-links a {
            color: rgba(255,255,255,0.7);
            text-decoration: none;
            transition: var(--transition);
        }

        .footer-links a:hover {
            color: var(--light);
        }

        .social-links {
            display: flex;
            gap: 1rem;
        }

        .social-links a {
            width: 40px;
            height: 40px;
            background: rgba(255,255,255,0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #fff;
            text-decoration: none;
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }

        .social-links a::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            border-radius: 50%;
            background: rgba(255,255,255,0.3);
            transform: translate(-50%, -50%);
            transition: width 0.3s, height 0.3s;
        }

        .social-links a:hover::before {
            width: 80px;
            height: 80px;
        }

        .social-links a:hover {
            background: var(--gradient);
            color: var(--dark);
            transform: translateY(-5px) rotate(360deg);
            box-shadow: var(--glow);
        }

        .footer-bottom {
            text-align: center;
            padding-top: 2rem;
            border-top: 2px solid rgba(255,255,255,0.1);
            color: rgba(255,255,255,0.5);
            position: relative;
            z-index: 1;
            font-size: 0.95rem;
        }

        .footer-bottom .year-highlight {
            background: var(--gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-weight: 700;
            padding: 0 5px;
        }

        /* Floating Button */
        .fab {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: var(--gradient);
            color: var(--dark);
            border: none;
            cursor: pointer;
            font-size: 1.5rem;
            box-shadow: 0 5px 15px rgba(0,255,204,0.3);
            transition: var(--transition);
            z-index: 1000;
            animation: fadeInScale 0.5s ease;
        }

        .fab:hover {
            transform: translateY(-5px) rotate(360deg);
            box-shadow: 0 10px 25px rgba(0,255,204,0.5);
        }

        .fab:active {
            transform: scale(0.9);
        }

        /* Toast */
        .toast {
            position: fixed;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%) translateY(100px);
            background: var(--gradient);
            color: var(--dark);
            padding: 1rem 2rem;
            border-radius: 50px;
            box-shadow: var(--shadow);
            transition: transform 0.3s;
            z-index: 2000;
            font-weight: 500;
            animation: fadeInScale 0.3s ease;
        }

        .toast.show {
            transform: translateX(-50%) translateY(0);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }
            
            .hero-title {
                font-size: 2.5rem;
            }
            
            .hero-title span {
                font-size: 3rem;
            }
            
            .arabic-text {
                font-size: 1.5rem;
            }
            
            .section-title {
                font-size: 2rem;
            }
            
            .stats-container {
                grid-template-columns: 1fr 1fr;
            }

            .section-subtitle::before,
            .section-subtitle::after {
                width: 20px;
            }

            .section-subtitle::before {
                right: -30px;
            }

            .section-subtitle::after {
                left: -30px;
            }
        }

        @media (max-width: 480px) {
            .stats-container {
                grid-template-columns: 1fr;
            }
        }

        /* Loading Animation */
        .loading {
            text-align: center;
            padding: 2rem;
        }

        .loading::after {
            content: '';
            display: inline-block;
            width: 30px;
            height: 30px;
            border: 3px solid rgba(0,255,204,0.3);
            border-top-color: var(--light);
            border-radius: 50%;
            animation: spinner 0.8s linear infinite;
        }

        @keyframes spinner {
            to { transform: rotate(360deg); }
        }

        /* Ripple Effect Ringan */
        .ripple {
            position: relative;
            overflow: hidden;
        }

        .ripple::after {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            border-radius: 50%;
            background: rgba(255,255,255,0.5);
            transform: translate(-50%, -50%);
            transition: width 0.3s, height 0.3s;
            opacity: 0;
        }

        .ripple:active::after {
            width: 200px;
            height: 200px;
            opacity: 1;
            transition: 0s;
        }

        /* Tahun Styles */
        .current-year {
            display: inline-block;
            background: var(--gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-weight: 700;
        }

        .year-badge {
            background: rgba(0,255,204,0.1);
            border: 1px solid var(--light);
            border-radius: 50px;
            padding: 0.3rem 1rem;
            font-size: 0.9rem;
            display: inline-flex;
            align-items: center;
            gap: 5px;
            margin-left: 10px;
        }

        .year-badge i {
            color: var(--light);
            font-size: 0.8rem;
        }

        .stat-year {
            font-size: 1rem;
            color: var(--light);
            margin-top: 0.5rem;
            opacity: 0.8;
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav class="navbar" id="navbar">
        <div class="logo">
            <i class="fas fa-book-open"></i> bagian bahasa
            <span class="year-badge">
                <i class="fas fa-calendar-alt"></i> 2025/2026
            </span>
        </div>
        <ul class="nav-links">
            <li><a href="#home" class="active">Beranda</a></li>
            <li><a href="#motivation">Motivasi</a></li>
            <li><a href="#gallery">Galeri</a></li>
            <li><a href="#stats">Statistik</a></li>
            <li><a href="#" class="admin-btn" onclick="openAdminModal()">
                <i class="fas fa-cog"></i> Kelola
            </a></li>
        </ul>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <div class="hero-subtitle">اللغة العربية</div>
            <h1 class="hero-title">
                Selamat Datang di <br><span>Bagian Bahasa</span>
            </h1>
            
            <div class="arabic-quote">
                <div class="arabic-text" dir="rtl">
                    اللُّغَةُ العَرَبِيَّةُ لَيْسَتْ مُجَرَّدَ لُغَةٍ، بَلْ هِيَ مِفْتَاحٌ لِفَهْمِ العِلْمِ وَالحَضَارَةِ.
                </div>
                <div class="arabic-translation">
                    "Bahasa Arab bukan sekadar bahasa, tetapi ia adalah kunci untuk memahami ilmu dan peradaban."
                </div>
            </div>

            <div class="hero-buttons">
                <a href="#motivation" class="btn btn-primary">
                    <i class="fas fa-quote-right"></i> Lihat Motivasi
                </a>
                <a href="#gallery" class="btn btn-outline">
                    <i class="fas fa-images"></i> Galeri Foto
                </a>
            </div>
            <div style="margin-top: 1rem; font-size: 0.9rem; opacity: 0.7;">
                <i class="fas fa-star"></i> Tahun Ajaran 2025/2026 <i class="fas fa-star"></i>
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <section id="stats">
        <div class="section-header">
            <div class="section-subtitle">Statistik</div>
            <h2 class="section-title">Dalam <span>Angka</span></h2>
        </div>
        
        <div class="stats-container">
            <div class="stat-card">
                <div class="stat-icon"><i class="fas fa-quote-right"></i></div>
                <div class="stat-number" id="totalMotivations">0</div>
                <div class="stat-label">Kata Motivasi</div>
                <div class="stat-year">2025</div>
            </div>
            <div class="stat-card">
                <div class="stat-icon"><i class="fas fa-images"></i></div>
                <div class="stat-number" id="totalPhotos">0</div>
                <div class="stat-label">Foto Tersimpan</div>
                <div class="stat-year">2026</div>
            </div>
            <div class="stat-card">
                <div class="stat-icon"><i class="fas fa-users"></i></div>
                <div class="stat-number" id="totalVisitors">0</div>
                <div class="stat-label">Pengunjung</div>
                <div class="stat-year">2025/26</div>
            </div>
            <div class="stat-card">
                <div class="stat-icon"><i class="fas fa-calendar"></i></div>
                <div class="stat-number">2025</div>
                <div class="stat-label">Tahun Berdiri</div>
                <div class="stat-year">Edisi 2026</div>
            </div>
        </div>
    </section>

    <!-- Motivation Section -->
    <section id="motivation">
        <div class="section-header">
            <div class="section-subtitle">Kata Mutiara</div>
            <h2 class="section-title">Motivasi <span>Bahasa Arab</span></h2>
            <p style="color: var(--light); margin-top: 0.5rem; font-size: 0.9rem;">
                <i class="fas fa-book-open"></i> Edisi Khusus 2025/2026
            </p>
        </div>

        <div class="motivation-grid" id="motivationGrid"></div>
    </section>

    <!-- Gallery Section -->
    <section id="gallery">
        <div class="section-header">
            <div class="section-subtitle">Kenangan Indah</div>
            <h2 class="section-title">Galeri <span>Foto</span></h2>
            <p style="color: var(--light); margin-top: 0.5rem; font-size: 0.9rem;">
                <i class="fas fa-camera"></i> Dokumentasi 2025-2026
            </p>
        </div>

        <div class="gallery-filter">
            <button class="filter-btn active" onclick="filterGallery('all')">Semua</button>
            <button class="filter-btn" onclick="filterGallery('recent')">Terbaru</button>
            <button class="filter-btn" onclick="filterGallery('favorite')">Favorit</button>
        </div>

        <div class="gallery-grid" id="galleryGrid"></div>
    </section>

    <!-- Admin Modal -->
    <div id="adminModal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2><i class="fas fa-cog"></i> Panel Kontrol 2025/2026</h2>
                <span class="close" onclick="closeAdminModal()">&times;</span>
            </div>
            <div class="modal-body">
                <div class="admin-tabs">
                    <button class="tab-btn active" onclick="showAdminTab('motivation')">
                        <i class="fas fa-quote-right"></i> Motivasi
                    </button>
                    <button class="tab-btn" onclick="showAdminTab('gallery')">
                        <i class="fas fa-images"></i> Galeri
                    </button>
                </div>

                <!-- Motivation Tab -->
                <div id="adminMotivationTab">
                    <h3 style="color: #00ffcc; margin-bottom: 1.5rem;">➕ Tambah Motivasi Baru 2026</h3>
                    <form id="motivationForm">
                        <div class="form-group">
                            <label>Teks Arab</label>
                            <textarea id="arabicText" required dir="rtl" placeholder="اكتب النص العربي هنا"></textarea>
                        </div>
                        <div class="form-group">
                            <label>Terjemahan</label>
                            <input type="text" id="translation" required placeholder="Masukkan terjemahan">
                        </div>
                        <div class="form-group">
                            <label>Penulis</label>
                            <input type="text" id="author" placeholder="Nama penulis atau sumber">
                        </div>
                        <button type="submit" class="btn btn-primary" style="width: 100%;">
                            <i class="fas fa-save"></i> Simpan (2025/2026)
                        </button>
                    </form>

                    <h3 style="color: #00ffcc; margin: 2rem 0 1rem;">📋 Daftar Motivasi 2025/2026</h3>
                    <div class="items-list" id="motivationList"></div>
                </div>

                <!-- Gallery Tab -->
                <div id="adminGalleryTab" style="display: none;">
                    <h3 style="color: #00ffcc; margin-bottom: 1.5rem;">📸 Tambah Foto Baru 2026</h3>
                    <form id="galleryForm">
                        <div class="form-group">
                            <label>Pilih Foto</label>
                            <div class="file-upload" onclick="document.getElementById('photoFile').click()">
                                <i class="fas fa-cloud-upload-alt"></i>
                                <p>Klik untuk upload foto (max 5MB)</p>
                                <input type="file" id="photoFile" accept="image/*" style="display: none;">
                            </div>
                            <img id="photoPreview" class="preview-image" style="display: none;">
                        </div>
                        <div class="form-group">
                            <label>Keterangan</label>
                            <input type="text" id="photoCaption" placeholder="Contoh: Kajian Bahasa Arab 2025">
                        </div>
                        <button type="submit" class="btn btn-primary" style="width: 100%;">
                            <i class="fas fa-upload"></i> Upload (2025/2026)
                        </button>
                    </form>

                    <h3 style="color: #00ffcc; margin: 2rem 0 1rem;">🖼️ Daftar Foto 2025/2026</h3>
                    <div class="items-list" id="galleryList"></div>
                </div>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div>
                <div class="footer-logo">
                    <i class="fas fa-book-open"></i> bagian bahasa
                </div>
                <p style="color: rgba(255,255,255,0.7);">Mempelajari bahasa Arab adalah membuka pintu peradaban.</p>
                <p style="color: var(--light); margin-top: 0.5rem; font-size: 0.9rem;">
                    <i class="fas fa-calendar-check"></i> Tahun Akademik 2025/2026
                </p>
            </div>
            <div class="footer-links">
                <h4>Navigasi 2026</h4>
                <ul>
                    <li><a href="#home">Beranda</a></li>
                    <li><a href="#motivation">Motivasi</a></li>
                    <li><a href="#gallery">Galeri</a></li>
                </ul>
            </div>
            <div class="footer-links">
                <h4>Kontak</h4>
                <ul>
                    <li><i class="fas fa-envelope"></i> info@bagianbahasa.com</li>
                    <li><i class="fas fa-phone"></i> +62 812-3456-7890</li>
                </ul>
            </div>
            <div class="footer-links">
                <h4>Sosial Media</h4>
                <div class="social-links">
                    <a href="#"><i class="fab fa-facebook-f"></i></a>
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-youtube"></i></a>
                </div>
            </div>
        </div>
        <div class="footer-bottom">
            <p>
                &copy; <span class="year-highlight">2025/2026</span> bagian bahasa. 
                All rights reserved. | 
                <i class="fas fa-heart" style="color: #ff6b6b;"></i> 
                <span class="current-year">Edisi Spesial 2025-2026</span>
            </p>
        </div>
    </footer>

    <!-- Floating Button -->
    <button class="fab" onclick="scrollToTop()">
        <i class="fas fa-arrow-up"></i>
    </button>

    <!-- Toast -->
    <div class="toast" id="toast">Berhasil disimpan!</div>

    <script>
        // Simple Data Store
        let motivations = [
            {
                id: 1,
                arabic: "مَنْ جَدَّ وَجَدَ",
                translation: "Barangsiapa bersungguh-sungguh, pasti ia akan berhasil",
                author: "Ali bin Abi Thalib",
                year: "2025"
            },
            {
                id: 2,
                arabic: "إِنَّ مَعَ الْعُسْرِ يُسْرًا",
                translation: "Sesungguhnya bersama kesulitan ada kemudahan",
                author: "QS. Al-Insyirah: 6",
                year: "2026"
            },
            {
                id: 3,
                arabic: "خَيْرُ النَّاسِ أَنْفَعُهُمْ لِلنَّاسِ",
                translation: "Sebaik-baik manusia adalah yang bermanfaat bagi manusia lain",
                author: "HR. Thabrani",
                year: "2025"
            }
        ];

        let photos = [];

        // Load data
        function loadData() {
            const savedMotivations = localStorage.getItem('motivations_2025');
            const savedPhotos = localStorage.getItem('photos_2026');
            
            if (savedMotivations) motivations = JSON.parse(savedMotivations);
            if (savedPhotos) photos = JSON.parse(savedPhotos);
            
            updateStats();
            displayMotivations();
            displayGallery();
        }

        // Save data with year
        function saveData() {
            localStorage.setItem('motivations_2025', JSON.stringify(motivations));
            localStorage.setItem('photos_2026', JSON.stringify(photos));
            updateStats();
        }

        // Update stats
        function updateStats() {
            document.getElementById('totalMotivations').textContent = motivations.length;
            document.getElementById('totalPhotos').textContent = photos.length;
            document.getElementById('totalVisitors').textContent = Math.floor(Math.random() * 1000) + 500;
        }

        // Display motivations
        function displayMotivations() {
            const grid = document.getElementById('motivationGrid');
            if (!grid) return;
            
            grid.innerHTML = motivations.map(m => `
                <div class="motivation-card">
                    <div class="card-icon"><i class="fas fa-quote-right"></i></div>
                    <div class="motivation-arabic" dir="rtl">${m.arabic}</div>
                    <div class="motivation-translation">"${m.translation}"</div>
                    ${m.author ? `<div class="motivation-author">- ${m.author} (${m.year || '2025'})</div>` : ''}
                </div>
            `).join('');
        }

        // Display gallery
        function displayGallery(filter = 'all') {
            const grid = document.getElementById('galleryGrid');
            if (!grid) return;
            
            let filtered = filter === 'all' ? photos : photos.slice(0, 6);
            
            if (filtered.length === 0) {
                grid.innerHTML = '<div style="grid-column:1/-1; text-align:center; padding:3rem;">Belum ada foto untuk tahun 2025/2026</div>';
                return;
            }
            
            grid.innerHTML = filtered.map(photo => `
                <div class="gallery-item" onclick="viewPhoto('${photo.data}')">
                    <img src="${photo.data}" alt="${photo.caption || 'Foto'}">
                    <div class="gallery-overlay">
                        <div>${photo.caption || 'Foto 2025/2026'}</div>
                        <small style="font-size:0.8rem;">${new Date(photo.date || Date.now()).getFullYear()}</small>
                    </div>
                </div>
            `).join('');
        }

        // Filter gallery
        function filterGallery(filter) {
            document.querySelectorAll('.filter-btn').forEach(btn => btn.classList.remove('active'));
            event.target.classList.add('active');
            displayGallery(filter);
        }

        // View photo
        function viewPhoto(src) {
            const modal = document.createElement('div');
            modal.style.cssText = `
                position:fixed; top:0; left:0; width:100%; height:100%; 
                background:rgba(0,0,0,0.9); display:flex; justify-content:center; 
                align-items:center; z-index:3000; cursor:pointer;
                animation: fadeIn 0.3s ease;
            `;
            modal.innerHTML = `<img src="${src}" style="max-width:90%; max-height:90%; border-radius:10px; border:3px solid #00ffcc; box-shadow:0 0 30px rgba(0,255,204,0.3);">`;
            modal.onclick = () => modal.remove();
            document.body.appendChild(modal);
        }

        // Admin functions
        function displayMotivationList() {
            const list = document.getElementById('motivationList');
            if (!list) return;
            
            list.innerHTML = motivations.map(m => `
                <div class="list-item">
                    <div style="flex:1;">
                        <div style="color:#00ffcc;">${m.arabic}</div>
                        <small>${m.translation} (${m.year || '2025'})</small>
                    </div>
                    <div class="list-item-actions">
                        <button class="btn-icon btn-edit" onclick="editMotivation(${m.id})">✏️</button>
                        <button class="btn-icon btn-delete" onclick="deleteMotivation(${m.id})">🗑️</button>
                    </div>
                </div>
            `).join('');
        }

        function displayPhotoList() {
            const list = document.getElementById('galleryList');
            if (!list) return;
            
            list.innerHTML = photos.map((p, i) => `
                <div class="list-item">
                    <div style="display:flex; align-items:center; gap:1rem;">
                        <img src="${p.data}" style="width:50px; height:50px; border-radius:5px; object-fit:cover;">
                        <span>${p.caption || 'Foto 2025/2026'}</span>
                    </div>
                    <button class="btn-icon btn-delete" onclick="deletePhoto(${i})">🗑️</button>
                </div>
            `).join('');
        }

        // Add motivation
        document.getElementById('motivationForm')?.addEventListener('submit', function(e) {
            e.preventDefault();
            
            motivations.push({
                id: Date.now(),
                arabic: document.getElementById('arabicText').value,
                translation: document.getElementById('translation').value,
                author: document.getElementById('author').value,
                year: "2026"
            });
            
            saveData();
            displayMotivations();
            displayMotivationList();
            this.reset();
            showToast('Motivasi 2026 ditambahkan!');
        });

        // Add photo
        document.getElementById('galleryForm')?.addEventListener('submit', function(e) {
            e.preventDefault();
            
            const file = document.getElementById('photoFile').files[0];
            if (!file) return;
            
            if (file.size > 5 * 1024 * 1024) {
                showToast('File terlalu besar!', 'error');
                return;
            }
            
            const reader = new FileReader();
            reader.onload = function(e) {
                photos.push({
                    data: e.target.result,
                    caption: document.getElementById('photoCaption').value + " (2025/2026)",
                    date: new Date().toISOString()
                });
                
                saveData();
                displayGallery();
                displayPhotoList();
                document.getElementById('galleryForm').reset();
                document.getElementById('photoPreview').style.display = 'none';
                showToast('Foto 2026 ditambahkan!');
            };
            reader.readAsDataURL(file);
        });

        // Preview photo
        document.getElementById('photoFile')?.addEventListener('change', function(e) {
            if (e.target.files[0]) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    const preview = document.getElementById('photoPreview');
                    preview.src = e.target.result;
                    preview.style.display = 'block';
                };
                reader.readAsDataURL(e.target.files[0]);
            }
        });

        // Delete motivation
        function deleteMotivation(id) {
            if (confirm('Hapus motivasi ini?')) {
                motivations = motivations.filter(m => m.id !== id);
                saveData();
                displayMotivations();
                displayMotivationList();
                showToast('Motivasi dihapus!');
            }
        }

        // Edit motivation
        function editMotivation(id) {
            const m = motivations.find(m => m.id === id);
            if (!m) return;
            
            const newArabic = prompt('Edit teks Arab:', m.arabic);
            if (newArabic) m.arabic = newArabic;
            
            const newTrans = prompt('Edit terjemahan:', m.translation);
            if (newTrans) m.translation = newTrans;
            
            const newAuthor = prompt('Edit penulis:', m.author);
            if (newAuthor !== null) m.author = newAuthor;
            
            const newYear = prompt('Tahun (2025/2026):', m.year || '2025');
            if (newYear) m.year = newYear;
            
            saveData();
            displayMotivations();
            displayMotivationList();
            showToast('Motivasi diupdate!');
        }

        // Delete photo
        function deletePhoto(index) {
            if (confirm('Hapus foto ini?')) {
                photos.splice(index, 1);
                saveData();
                displayGallery();
                displayPhotoList();
                showToast('Foto dihapus!');
            }
        }

        // Modal functions
        function openAdminModal() {
            document.getElementById('adminModal').style.display = 'block';
            displayMotivationList();
            displayPhotoList();
            document.body.style.overflow = 'hidden';
        }

        function closeAdminModal() {
            document.getElementById('adminModal').style.display = 'none';
            document.body.style.overflow = 'auto';
        }

        function showAdminTab(tab) {
            document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
            event.target.classList.add('active');
            
            document.getElementById('adminMotivationTab').style.display = tab === 'motivation' ? 'block' : 'none';
            document.getElementById('adminGalleryTab').style.display = tab === 'gallery' ? 'block' : 'none';
        }

        // Toast
        function showToast(message, type = 'success') {
            const toast = document.getElementById('toast');
            toast.textContent = message;
            toast.style.background = type === 'success' ? 'var(--gradient)' : '#ff6b6b';
            toast.classList.add('show');
            setTimeout(() => toast.classList.remove('show'), 2000);
        }

        // Scroll to top
        function scrollToTop() {
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // Navbar scroll effect
        window.addEventListener('scroll', () => {
            const navbar = document.getElementById('navbar');
            if (window.scrollY > 100) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }
        });

        // Close modal on outside click
        window.onclick = function(e) {
            if (e.target.classList.contains('modal')) {
                closeAdminModal();
            }
        }

        // Escape key to close modal
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                closeAdminModal();
            }
        });

        // Add ripple effect
        document.querySelectorAll('.btn, .filter-btn, .tab-btn').forEach(btn => {
            btn.classList.add('ripple');
        });

        // Initialize
        document.addEventListener('DOMContentLoaded', loadData);
    </script>
</body>
</html>

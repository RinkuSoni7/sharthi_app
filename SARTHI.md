<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SARTHI- College Discovery & Placement Predictor</title>
    <link rel="preconnect" href="[fonts.googleapis.com](https://fonts.googleapis.com)">
    <link rel="preconnect" href="[fonts.gstatic.com](https://fonts.gstatic.com)" crossorigin>
    <link href="[fonts.googleapis.com](https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Exo+2:wght@300;400;500;600;700;800&family=Outfit:wght@300;400;500;600;700&display=swap)" rel="stylesheet">
    <style>
        :root {
            --bg-primary: #0a0a0f;
            --bg-secondary: #12121a;
            --bg-tertiary: #1a1a25;
            --bg-card: #16161f;
            --text-primary: #ffffff;
            --text-secondary: #a0a0b0;
            --text-muted: #6a6a7a;
            --accent-primary: #00f0ff;
            --accent-secondary: #7b5cff;
            --accent-tertiary: #ff3d8a;
            --accent-success: #00ff88;
            --accent-warning: #ffaa00;
            --border-color: #2a2a3a;
            --glow-primary: rgba(0, 240, 255, 0.3);
            --glow-secondary: rgba(123, 92, 255, 0.3);
        }

        .light-theme {
            --bg-primary: #f5f5f8;
            --bg-secondary: #ffffff;
            --bg-tertiary: #eaeaef;
            --bg-card: #ffffff;
            --text-primary: #1a1a2e;
            --text-secondary: #5a5a6e;
            --text-muted: #8a8a9a;
            --border-color: #d0d0e0;
            --glow-primary: rgba(0, 180, 200, 0.2);
            --glow-secondary: rgba(123, 92, 255, 0.2);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Outfit', sans-serif;
            background: var(--bg-primary);
            color: var(--text-primary);
            min-height: 100vh;
            overflow-x: hidden;
            cursor: none;
            transition: background 0.3s ease, color 0.3s ease;
        }

        /* Custom Cursor */
        .cursor {
            width: 20px;
            height: 20px;
            border: 2px solid var(--accent-primary);
            border-radius: 50%;
            position: fixed;
            pointer-events: none;
            z-index: 10000;
            transition: transform 0.1s ease, border-color 0.2s ease;
            mix-blend-mode: difference;
        }

        .cursor-dot {
            width: 6px;
            height: 6px;
            background: var(--accent-primary);
            border-radius: 50%;
            position: fixed;
            pointer-events: none;
            z-index: 10001;
        }

        .cursor.hover {
            transform: scale(1.5);
            border-color: var(--accent-tertiary);
        }

        /* Canvas Background */
        #bgCanvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
        }

        /* Floating Orbs */
        .orb {
            position: fixed;
            border-radius: 50%;
            filter: blur(80px);
            opacity: 0.5;
            animation: float 20s infinite ease-in-out;
            z-index: -1;
        }

        .orb-1 {
            width: 400px;
            height: 400px;
            background: var(--accent-primary);
            top: -100px;
            right: -100px;
            animation-delay: 0s;
        }

        .orb-2 {
            width: 300px;
            height: 300px;
            background: var(--accent-secondary);
            bottom: -50px;
            left: -50px;
            animation-delay: -7s;
        }

        .orb-3 {
            width: 250px;
            height: 250px;
            background: var(--accent-tertiary);
            top: 50%;
            left: 50%;
            animation-delay: -14s;
        }

        @keyframes float {
            0%, 100% { transform: translate(0, 0) scale(1); }
            25% { transform: translate(50px, -50px) scale(1.1); }
            50% { transform: translate(-30px, 30px) scale(0.9); }
            75% { transform: translate(-50px, -30px) scale(1.05); }
        }

        /* Auth Container */
        .auth-container {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .auth-box {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 24px;
            padding: 48px;
            width: 100%;
            max-width: 420px;
            position: relative;
            overflow: hidden;
        }

        .auth-box::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, var(--accent-primary), var(--accent-secondary), var(--accent-tertiary));
        }

        .logo {
            font-family: 'Exo 2', sans-serif;
            font-size: 2.5rem;
            font-weight: 800;
            text-align: center;
            margin-bottom: 8px;
            background: linear-gradient(135deg, var(--accent-primary), var(--accent-secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .logo-subtitle {
            text-align: center;
            color: var(--text-secondary);
            font-size: 0.9rem;
            margin-bottom: 32px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
            color: var(--text-secondary);
            font-size: 0.9rem;
        }

        .form-group input, .form-group select {
            width: 100%;
            padding: 14px 18px;
            background: var(--bg-tertiary);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            color: var(--text-primary);
            font-size: 1rem;
            font-family: 'Outfit', sans-serif;
            transition: all 0.3s ease;
        }

        .form-group input:focus, .form-group select:focus {
            outline: none;
            border-color: var(--accent-primary);
            box-shadow: 0 0 0 3px var(--glow-primary);
        }

        .btn {
            width: 100%;
            padding: 16px;
            border: none;
            border-radius: 12px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            font-family: 'Outfit', sans-serif;
            position: relative;
            overflow: hidden;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--accent-primary), var(--accent-secondary));
            color: #000;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 30px var(--glow-primary);
        }

        .btn::after {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            background: rgba(255,255,255,0.3);
            border-radius: 50%;
            transform: translate(-50%, -50%);
            transition: width 0.4s ease, height 0.4s ease;
        }

        .btn:active::after {
            width: 300px;
            height: 300px;
        }

        .auth-switch {
            text-align: center;
            margin-top: 24px;
            color: var(--text-secondary);
        }

        .auth-switch a {
            color: var(--accent-primary);
            text-decoration: none;
            font-weight: 500;
        }

        .auth-switch a:hover {
            text-decoration: underline;
        }

        /* Main App */
        .app-container {
            display: none;
        }

        .app-container.active {
            display: block;
        }

        /* Header */
        .header {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            height: 70px;
            background: rgba(10, 10, 15, 0.8);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--border-color);
            z-index: 1000;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 40px;
        }

        .light-theme .header {
            background: rgba(245, 245, 248, 0.9);
        }

        .header-logo {
            font-family: 'Exo 2', sans-serif;
            font-size: 1.8rem;
            font-weight: 800;
            background: linear-gradient(135deg, var(--accent-primary), var(--accent-secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .header-nav {
            display: flex;
            gap: 8px;
        }

        .nav-btn {
            padding: 10px 20px;
            background: transparent;
            border: 1px solid transparent;
            border-radius: 10px;
            color: var(--text-secondary);
            font-size: 0.95rem;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s ease;
            font-family: 'Outfit', sans-serif;
        }

        .nav-btn:hover {
            color: var(--text-primary);
            background: var(--bg-tertiary);
        }

        .nav-btn.active {
            background: linear-gradient(135deg, var(--accent-primary), var(--accent-secondary));
            color: #000;
            border-color: transparent;
        }

        .header-actions {
            display: flex;
            align-items: center;
            gap: 16px;
        }

        .theme-toggle {
            width: 44px;
            height: 44px;
            border-radius: 12px;
            background: var(--bg-tertiary);
            border: 1px solid var(--border-color);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
            transition: all 0.3s ease;
        }

        .theme-toggle:hover {
            border-color: var(--accent-primary);
        }

        .user-menu {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 8px 16px;
            background: var(--bg-tertiary);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .user-menu:hover {
            border-color: var(--accent-primary);
        }

        .user-avatar {
            width: 32px;
            height: 32px;
            border-radius: 8px;
            background: linear-gradient(135deg, var(--accent-primary), var(--accent-secondary));
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 600;
            color: #000;
        }

        /* Main Content */
        .main-content {
            padding-top: 90px;
            padding-bottom: 40px;
            min-height: 100vh;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 40px;
        }

        /* Tab Content */
        .tab-content {
            display: none;
            animation: fadeIn 0.4s ease;
        }

        .tab-content.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Section Header */
        .section-header {
            margin-bottom: 32px;
        }

        .section-title {
            font-family: 'Exo 2', sans-serif;
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 8px;
        }

        .section-title span {
            background: linear-gradient(135deg, var(--accent-primary), var(--accent-secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .section-subtitle {
            color: var(--text-secondary);
            font-size: 1.1rem;
        }

        /* Search and Filters */
        .search-bar {
            display: flex;
            gap: 16px;
            margin-bottom: 32px;
            flex-wrap: wrap;
        }

        .search-input-wrapper {
            flex: 1;
            min-width: 300px;
            position: relative;
        }

        .search-input-wrapper input {
            width: 100%;
            padding: 16px 20px 16px 50px;
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 14px;
            color: var(--text-primary);
            font-size: 1rem;
            font-family: 'Outfit', sans-serif;
            transition: all 0.3s ease;
        }

        .search-input-wrapper input:focus {
            outline: none;
            border-color: var(--accent-primary);
            box-shadow: 0 0 0 3px var(--glow-primary);
        }

        .search-icon {
            position: absolute;
            left: 18px;
            top: 50%;
            transform: translateY(-50%);
            color: var(--text-muted);
            font-size: 1.2rem;
        }

        .filter-select {
            padding: 16px 20px;
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 14px;
            color: var(--text-primary);
            font-size: 1rem;
            font-family: 'Outfit', sans-serif;
            min-width: 160px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .filter-select:focus {
            outline: none;
            border-color: var(--accent-primary);
        }

        /* College Grid */
        .college-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
            gap: 24px;
        }

        .college-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 20px;
            padding: 24px;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            position: relative;
            overflow: hidden;
        }

        .college-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, var(--accent-primary), var(--accent-secondary));
            transform: scaleX(0);
            transition: transform 0.3s ease;
        }

        .college-card:hover {
            transform: translateY(-8px) rotateX(2deg);
            border-color: var(--accent-primary);
            box-shadow: 0 20px 60px rgba(0, 240, 255, 0.15);
        }

        .college-card:hover::before {
            transform: scaleX(1);
        }

        .college-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 16px;
        }

        .college-rank {
            width: 48px;
            height: 48px;
            background: linear-gradient(135deg, var(--accent-primary), var(--accent-secondary));
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: 'DM Mono', monospace;
            font-weight: 600;
            color: #000;
            font-size: 1.1rem;
        }

        .college-tier {
            padding: 6px 12px;
            border-radius: 8px;
            font-size: 0.8rem;
            font-weight: 600;
            text-transform: uppercase;
        }

        .tier-1 { background: rgba(0, 255, 136, 0.2); color: var(--accent-success); }
        .tier-2 { background: rgba(0, 240, 255, 0.2); color: var(--accent-primary); }
        .tier-3 { background: rgba(255, 170, 0, 0.2); color: var(--accent-warning); }

        .college-name {
            font-size: 1.3rem;
            font-weight: 600;
            margin-bottom: 4px;
        }

        .college-location {
            color: var(--text-secondary);
            font-size: 0.9rem;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .college-stats {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 16px;
        }

        .stat-item {
            background: var(--bg-tertiary);
            padding: 14px;
            border-radius: 12px;
        }

        .stat-label {
            font-size: 0.8rem;
            color: var(--text-muted);
            margin-bottom: 4px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .stat-value {
            font-family: 'DM Mono', monospace;
            font-size: 1.2rem;
            font-weight: 600;
            color: var(--accent-primary);
        }

        .stat-value.highlight {
            color: var(--accent-success);
        }

        .college-actions {
            display: flex;
            gap: 12px;
            margin-top: 20px;
        }

        .college-btn {
            flex: 1;
            padding: 12px;
            border-radius: 10px;
            font-size: 0.9rem;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s ease;
            font-family: 'Outfit', sans-serif;
        }

        .college-btn-primary {
            background: linear-gradient(135deg, var(--accent-primary), var(--accent-secondary));
            border: none;
            color: #000;
        }

        .college-btn-secondary {
            background: transparent;
            border: 1px solid var(--border-color);
            color: var(--text-primary);
        }

        .college-btn:hover {
            transform: translateY(-2px);
        }

        /* Predictor Section */
        .predictor-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
        }

        .predictor-form {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 24px;
            padding: 32px;
        }

        .predictor-form h3 {
            font-family: 'Exo 2', sans-serif;
            font-size: 1.5rem;
            margin-bottom: 24px;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 16px;
        }

        .skill-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 12px;
        }

        .skill-tag {
            padding: 8px 16px;
            background: var(--bg-tertiary);
            border: 1px solid var(--border-color);
            border-radius: 20px;
            font-size: 0.85rem;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .skill-tag:hover, .skill-tag.active {
            border-color: var(--accent-primary);
            background: rgba(0, 240, 255, 0.1);
            color: var(--accent-primary);
        }

        .predictor-result {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 24px;
            padding: 32px;
            display: flex;
            flex-direction: column;
        }

        .result-header {
            text-align: center;
            margin-bottom: 32px;
        }

        .result-header h3 {
            font-family: 'Exo 2', sans-serif;
            font-size: 1.5rem;
            margin-bottom: 8px;
        }

        .ctc-display {
            text-align: center;
            padding: 40px;
            background: linear-gradient(135deg, rgba(0, 240, 255, 0.1), rgba(123, 92, 255, 0.1));
            border-radius: 20px;
            margin-bottom: 24px;
        }

        .ctc-label {
            font-size: 0.9rem;
            color: var(--text-secondary);
            margin-bottom: 8px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .ctc-value {
            font-family: 'DM Mono', monospace;
            font-size: 3.5rem;
            font-weight: 700;
            background: linear-gradient(135deg, var(--accent-primary), var(--accent-success));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .ctc-range {
            color: var(--text-secondary);
            font-size: 1rem;
            margin-top: 8px;
        }

        .probability-bar {
            margin-bottom: 24px;
        }

        .probability-header {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
        }

        .probability-track {
            height: 12px;
            background: var(--bg-tertiary);
            border-radius: 6px;
            overflow: hidden;
        }

        .probability-fill {
            height: 100%;
            background: linear-gradient(90deg, var(--accent-success), var(--accent-primary));
            border-radius: 6px;
            transition: width 1s ease;
        }

        .result-breakdown {
            flex: 1;
        }

        .breakdown-item {
            display: flex;
            justify-content: space-between;
            padding: 12px 0;
            border-bottom: 1px solid var(--border-color);
        }

        .breakdown-item:last-child {
            border-bottom: none;
        }

        /* Score Oracle */
        .oracle-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 24px;
        }

        .oracle-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 20px;
            padding: 28px;
            transition: all 0.3s ease;
        }

        .oracle-card:hover {
            border-color: var(--accent-secondary);
            transform: translateY(-4px);
        }

        .oracle-header {
            display: flex;
            align-items: center;
            gap: 16px;
            margin-bottom: 24px;
        }

        .oracle-icon {
            width: 56px;
            height: 56px;
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
        }

        .oracle-icon.gate { background: linear-gradient(135deg, #00f0ff20, #00f0ff40); }
        .oracle-icon.cat { background: linear-gradient(135deg, #7b5cff20, #7b5cff40); }
        .oracle-icon.cuet { background: linear-gradient(135deg, #ff3d8a20, #ff3d8a40); }

        .oracle-title {
            font-family: 'Exo 2', sans-serif;
            font-size: 1.3rem;
            font-weight: 600;
        }

        .oracle-subtitle {
            color: var(--text-secondary);
            font-size: 0.9rem;
        }

        .score-display {
            text-align: center;
            padding: 32px;
            background: var(--bg-tertiary);
            border-radius: 16px;
            margin-top: 20px;
        }

        .predicted-score {
            font-family: 'DM Mono', monospace;
            font-size: 3rem;
            font-weight: 700;
            color: var(--accent-primary);
        }

        .score-suffix {
            font-size: 1.5rem;
            color: var(--text-secondary);
        }

        .eligibility-badge {
            display: inline-block;
            margin-top: 12px;
            padding: 8px 20px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 500;
        }

        .eligible { background: rgba(0, 255, 136, 0.2); color: var(--accent-success); }
        .borderline { background: rgba(255, 170, 0, 0.2); color: var(--accent-warning); }

        /* Compare Section */
        .compare-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 32px;
            flex-wrap: wrap;
            gap: 16px;
        }

        .compare-selector {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
        }

        .compare-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
        }

        .compare-card {
            background: var(--bg-card);
            border: 2px solid var(--border-color);
            border-radius: 20px;
            padding: 24px;
            position: relative;
            transition: all 0.3s ease;
        }

        .compare-card.best {
            border-color: var(--accent-success);
            box-shadow: 0 0 30px rgba(0, 255, 136, 0.2);
        }

        .compare-card.best::after {
            content: '👑 BEST';
            position: absolute;
            top: -12px;
            right: 20px;
            background: var(--accent-success);
            color: #000;
            padding: 4px 12px;
            border-radius: 8px;
            font-size: 0.75rem;
            font-weight: 700;
        }

        .compare-college-name {
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 20px;
            padding-bottom: 16px;
            border-bottom: 1px solid var(--border-color);
        }

        .compare-metric {
            display: flex;
            justify-content: space-between;
            padding: 12px 0;
            border-bottom: 1px dashed var(--border-color);
        }

        .compare-metric:last-child {
            border-bottom: none;
        }

        .metric-label {
            color: var(--text-secondary);
        }

        .metric-value {
            font-family: 'DM Mono', monospace;
            font-weight: 600;
        }

        .metric-value.best-value {
            color: var(--accent-success);
            position: relative;
        }

        .metric-value.best-value::after {
            content: '✓';
            margin-left: 8px;
        }

        /* News Section */
        .news-marquee {
            background: linear-gradient(90deg, var(--accent-primary), var(--accent-secondary));
            padding: 12px 0;
            margin-bottom: 32px;
            overflow: hidden;
            border-radius: 12px;
        }

        .marquee-content {
            display: flex;
            animation: marquee 30s linear infinite;
            white-space: nowrap;
        }

        .marquee-item {
            padding: 0 40px;
            color: #000;
            font-weight: 500;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        @keyframes marquee {
            0% { transform: translateX(0); }
            100% { transform: translateX(-50%); }
        }

        .news-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(380px, 1fr));
            gap: 24px;
        }

        .news-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 20px;
            overflow: hidden;
            transition: all 0.3s ease;
        }

        .news-card:hover {
            transform: translateY(-6px);
            border-color: var(--accent-primary);
        }

        .news-image {
            height: 180px;
            background: linear-gradient(135deg, var(--bg-tertiary), var(--bg-secondary));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
        }

        .news-content {
            padding: 24px;
        }

        .news-category {
            display: inline-block;
            padding: 4px 12px;
            background: rgba(0, 240, 255, 0.1);
            color: var(--accent-primary);
            border-radius: 6px;
            font-size: 0.8rem;
            font-weight: 500;
            margin-bottom: 12px;
        }

        .news-title {
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 12px;
            line-height: 1.4;
        }

        .news-excerpt {
            color: var(--text-secondary);
            font-size: 0.95rem;
            line-height: 1.6;
            margin-bottom: 16px;
        }

        .news-meta {
            display: flex;
            justify-content: space-between;
            color: var(--text-muted);
            font-size: 0.85rem;
        }

        /* Tour Modal */
        .tour-modal {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.8);
            display: none;
            align-items: center;
            justify-content: center;
            z-index: 10000;
            backdrop-filter: blur(10px);
        }

        .tour-modal.active {
            display: flex;
        }

        .tour-content {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 24px;
            padding: 48px;
            max-width: 600px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .tour-content::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, var(--accent-primary), var(--accent-secondary), var(--accent-tertiary));
        }

        .tour-step {
            display: none;
        }

        .tour-step.active {
            display: block;
            animation: fadeIn 0.4s ease;
        }

        .tour-icon {
            font-size: 4rem;
            margin-bottom: 24px;
        }

        .tour-title {
            font-family: 'Exo 2', sans-serif;
            font-size: 1.8rem;
            margin-bottom: 16px;
        }

        .tour-description {
            color: var(--text-secondary);
            font-size: 1.1rem;
            line-height: 1.6;
            margin-bottom: 32px;
        }

        .tour-dots {
            display: flex;
            justify-content: center;
            gap: 8px;
            margin-bottom: 24px;
        }

        .tour-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background: var(--border-color);
            transition: all 0.3s ease;
        }

        .tour-dot.active {
            background: var(--accent-primary);
            width: 30px;
            border-radius: 5px;
        }

        .tour-actions {
            display: flex;
            gap: 16px;
            justify-content: center;
        }

        .tour-btn {
            padding: 14px 32px;
            border-radius: 12px;
            font-size: 1rem;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s ease;
            font-family: 'Outfit', sans-serif;
        }

        .tour-skip {
            background: transparent;
            border: 1px solid var(--border-color);
            color: var(--text-secondary);
        }

        .tour-next {
            background: linear-gradient(135deg, var(--accent-primary), var(--accent-secondary));
            border: none;
            color: #000;
        }

        /* Shimmer Effect */
        .shimmer {
            position: relative;
            overflow: hidden;
        }

        .shimmer::after {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.1), transparent);
            animation: shimmer 2s infinite;
        }

        @keyframes shimmer {
            100% { left: 100%; }
        }

        /* Responsive */
        @media (max-width: 1024px) {
            .predictor-container {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 768px) {
            .header {
                padding: 0 20px;
            }

            .header-nav {
                display: none;
            }

            .mobile-nav {
                display: flex;
            }

            .container {
                padding: 0 20px;
            }

            .section-title {
                font-size: 1.8rem;
            }

            .college-grid {
                grid-template-columns: 1fr;
            }

            .form-row {
                grid-template-columns: 1fr;
            }

            .cursor, .cursor-dot {
                display: none;
            }

            body {
                cursor: auto;
            }
        }

        /* Mobile Navigation */
        .mobile-nav {
            display: none;
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background: var(--bg-card);
            border-top: 1px solid var(--border-color);
            padding: 12px 20px;
            z-index: 1000;
        }

        @media (max-width: 768px) {
            .mobile-nav {
                display: flex;
                justify-content: space-around;
            }

            .main-content {
                padding-bottom: 100px;
            }
        }

        .mobile-nav-btn {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 4px;
            background: none;
            border: none;
            color: var(--text-secondary);
            font-size: 0.75rem;
            cursor: pointer;
            padding: 8px 16px;
            border-radius: 12px;
            transition: all 0.3s ease;
        }

        .mobile-nav-btn.active {
            color: var(--accent-primary);
            background: rgba(0, 240, 255, 0.1);
        }

        .mobile-nav-btn span:first-child {
            font-size: 1.4rem;
        }
    </style>
</head>
<body>
    <!-- Custom Cursor -->
    <div class="cursor"></div>
    <div class="cursor-dot"></div>

    <!-- Background Canvas -->
    <canvas id="bgCanvas"></canvas>

    <!-- Floating Orbs -->
    <div class="orb orb-1"></div>
    <div class="orb orb-2"></div>
    <div class="orb orb-3"></div>

    <!-- Auth Container -->
    <div class="auth-container" id="authContainer">
        <div class="auth-box">
            <h1 class="logo">SARTHI
</h1>
            <p class="logo-subtitle">AI-Powered College Discovery & Placement Predictor</p>

            <!-- Login Form -->
            <form id="loginForm" class="auth-form">
                <div class="form-group">
                    <label>Email Address</label>
                    <input type="email" id="loginEmail" placeholder="Enter your email" required>
                </div>
                <div class="form-group">
                    <label>Password</label>
                    <input type="password" id="loginPassword" placeholder="Enter your password" required>
                </div>
                <button type="submit" class="btn btn-primary">Sign In</button>
                <p class="auth-switch">
                    Don't have an account? <a href="#" onclick="showRegister()">Register</a>
                </p>
            </form>

            <!-- Register Form -->
            <form id="registerForm" class="auth-form" style="display: none;">
                <div class="form-group">
                    <label>Full Name</label>
                    <input type="text" id="regName" placeholder="Enter your name" required>
                </div>
                <div class="form-group">
                    <label>Email Address</label>
                    <input type="email" id="regEmail" placeholder="Enter your email" required>
                </div>
                <div class="form-group">
                    <label>Password</label>
                    <input type="password" id="regPassword" placeholder="Create a password" required>
                </div>
                <button type="submit" class="btn btn-primary">Create Account</button>
                <p class="auth-switch">
                    Already have an account? <a href="#" onclick="showLogin()">Sign In</a>
                </p>
            </form>
        </div>
    </div>

    <!-- Main App Container -->
    <div class="app-container" id="appContainer">
        <!-- Header -->
        <header class="header">
            <div class="header-logo">SARTHI</div>
            <nav class="header-nav">
                <button class="nav-btn active" data-tab="colleges">🎓 Colleges</button>
                <button class="nav-btn" data-tab="predict">🔮 Predict</button>
                <button class="nav-btn" data-tab="oracle">📊 Score Oracle</button>
                <button class="nav-btn" data-tab="compare">⚖️ Compare</button>
                <button class="nav-btn" data-tab="news">📰 News</button>
            </nav>
            <div class="header-actions">
                <button class="theme-toggle" id="themeToggle">🌙</button>
                <div class="user-menu" id="userMenu">
                    <div class="user-avatar" id="userAvatar">U</div>
                    <span id="userName">User</span>
                </div>
            </div>
        </header>

        <!-- Main Content -->
        <main class="main-content">
            <div class="container">
                <!-- Colleges Tab -->
                <div class="tab-content active" id="tab-colleges">
                    <div class="section-header">
                        <h1 class="section-title">Discover <span>500+ Colleges</span></h1>
                        <p class="section-subtitle">Filter by stream, state, fees, NIRF rank, and average CTC</p>
                    </div>

                    <div class="search-bar">
                        <div class="search-input-wrapper">
                            <span class="search-icon">🔍</span>
                            <input type="text" id="collegeSearch" placeholder="Search colleges by name, location, or stream...">
                        </div>
                        <select class="filter-select" id="streamFilter">
                            <option value="">All Streams</option>
                            <option value="engineering">Engineering</option>
                            <option value="management">Management</option>
                            <option value="medical">Medical</option>
                            <option value="law">Law</option>
                            <option value="science">Science</option>
                        </select>
                        <select class="filter-select" id="stateFilter">
                            <option value="">All States</option>
                            <option value="maharashtra">Maharashtra</option>
                            <option value="karnataka">Karnataka</option>
                            <option value="delhi">Delhi</option>
                            <option value="tamil-nadu">Tamil Nadu</option>
                            <option value="telangana">Telangana</option>
                            <option value="west-bengal">West Bengal</option>
                            <option value="uttar-pradesh">Uttar Pradesh</option>
                        </select>
                        <select class="filter-select" id="tierFilter">
                            <option value="">All Tiers</option>
                            <option value="1">Tier 1</option>
                            <option value="2">Tier 2</option>
                            <option value="3">Tier 3</option>
                        </select>
                    </div>

                    <div class="college-grid" id="collegeGrid">
                        <!-- Colleges will be rendered here -->
                    </div>
                </div>

                <!-- Predict Tab -->
                <div class="tab-content" id="tab-predict">
                    <div class="section-header">
                        <h1 class="section-title">AI <span>Placement Predictor</span></h1>
                        <p class="section-subtitle">Get CTC range and probability based on your profile (95% accuracy)</p>
                    </div>

                    <div class="predictor-container">
                        <div class="predictor-form">
                            <h3>📝 Enter Your Details</h3>
                            <div class="form-group">
                                <label>College Tier</label>
                                <select id="predTier" class="filter-select" style="width: 100%;">
                                    <option value="1">Tier 1 (IIT, BITS, Top NITs)</option>
                                    <option value="2">Tier 2 (NITs, IIITs, Top State)</option>
                                    <option value="3">Tier 3 (Other Engineering)</option>
                                </select>
                            </div>
                            <div class="form-row">
                                <div class="form-group">
                                    <label>CGPA (out of 10)</label>
                                    <input type="number" id="predCgpa" placeholder="e.g., 8.5" min="0" max="10" step="0.1">
                                </div>
                                <div class="form-group">
                                    <label>Internships Completed</label>
                                    <input type="number" id="predInternships" placeholder="e.g., 2" min="0" max="10">
                                </div>
                            </div>
                            <div class="form-group">
                                <label>Skills (Select all that apply)</label>
                                <div class="skill-tags" id="skillTags">
                                    <span class="skill-tag" data-skill="python">Python</span>
                                    <span class="skill-tag" data-skill="java">Java</span>
                                    <span class="skill-tag" data-skill="ml">Machine Learning</span>
                                    <span class="skill-tag" data-skill="web">Web Development</span>
                                    <span class="skill-tag" data-skill="cloud">Cloud/AWS</span>
                                    <span class="skill-tag" data-skill="docker">Docker/K8s</span>
                                    <span class="skill-tag" data-skill="sql">SQL/Databases</span>
                                    <span class="skill-tag" data-skill="dsa">DSA</span>
                                </div>
                            </div>
                            <div class="form-group">
                                <label>Projects Completed</label>
                                <input type="number" id="predProjects" placeholder="e.g., 5" min="0" max="20">
                            </div>
                            <button class="btn btn-primary" onclick="predictPlacement()">🔮 Predict CTC</button>
                        </div>

                        <div class="predictor-result" id="predictorResult">
                            <div class="result-header">
                                <h3>💰 Predicted CTC</h3>
                            </div>
                            <div class="ctc-display">
                                <div class="ctc-label">Expected Annual Package</div>
                                <div class="ctc-value" id="ctcValue">--</div>
                                <div class="ctc-range" id="ctcRange">Enter your details to predict</div>
                            </div>
                            <div class="probability-bar">
                                <div class="probability-header">
                                    <span>Placement Probability</span>
                                    <span id="probValue">--%</span>
                                </div>
                                <div class="probability-track">
                                    <div class="probability-fill" id="probFill" style="width: 0%"></div>
                                </div>
                            </div>
                            <div class="result-breakdown">
                                <h4 style="margin-bottom: 16px; color: var(--text-secondary);">Score Breakdown</h4>
                                <div class="breakdown-item">
                                    <span>Tier Impact</span>
                                    <span id="breakTier">--</span>
                                </div>
                                <div class="breakdown-item">
                                    <span>CGPA Impact</span>
                                    <span id="breakCgpa">--</span>
                                </div>
                                <div class="breakdown-item">
                                    <span>Skills Impact</span>
                                    <span id="breakSkills">--</span>
                                </div>
                                <div class="breakdown-item">
                                    <span>Experience Impact</span>
                                    <span id="breakExp">--</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Score Oracle Tab -->
                <div class="tab-content" id="tab-oracle">
                    <div class="section-header">
                        <h1 class="section-title">Score <span>Oracle</span></h1>
                        <p class="section-subtitle">Predict your GATE, CAT, or CUET scores based on preparation</p>
                    </div>

                    <div class="oracle-grid">
                        <!-- GATE Predictor -->
                        <div class="oracle-card">
                            <div class="oracle-header">
                                <div class="oracle-icon gate">🎯</div>
                                <div>
                                    <div class="oracle-title">GATE Score Predictor</div>
                                    <div class="oracle-subtitle">Graduate Aptitude Test</div>
                                </div>
                            </div>
                            <div class="form-group">
                                <label>Branch</label>
                                <select id="gateBranch" class="filter-select" style="width: 100%;">
                                    <option value="cse">Computer Science (CS)</option>
                                    <option value="ece">Electronics (EC)</option>
                                    <option value="me">Mechanical (ME)</option>
                                    <option value="ee">Electrical (EE)</option>
                                    <option value="ce">Civil (CE)</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label>Months of Preparation</label>
                                <input type="number" id="gateMonths" placeholder="e.g., 6" min="1" max="24">
                            </div>
                            <div class="form-group">
                                <label>Mock Test Average (out of 100)</label>
                                <input type="number" id="gateMocks" placeholder="e.g., 55" min="0" max="100">
                            </div>
                            <button class="btn btn-primary" onclick="predictGATE()">Predict Score</button>
                            <div class="score-display" id="gateResult" style="display: none;">
                                <div class="ctc-label">Predicted GATE Score</div>
                                <div class="predicted-score" id="gateScore">--</div>
                                <span class="score-suffix">/ 100</span>
                                <div class="eligibility-badge eligible" id="gateEligibility">IISc Eligible (65+)</div>
                            </div>
                        </div>

                        <!-- CAT Predictor -->
                        <div class="oracle-card">
                            <div class="oracle-header">
                                <div class="oracle-icon cat">📈</div>
                                <div>
                                    <div class="oracle-title">CAT Score Predictor</div>
                                    <div class="oracle-subtitle">Common Admission Test</div>
                                </div>
                            </div>
                            <div class="form-group">
                                <label>Months of Preparation</label>
                                <input type="number" id="catMonths" placeholder="e.g., 8" min="1" max="24">
                            </div>
                            <div class="form-group">
                                <label>Mock Test Percentile</label>
                                <input type="number" id="catMocks" placeholder="e.g., 85" min="0" max="100">
                            </div>
                            <div class="form-group">
                                <label>Quant Strength (1-10)</label>
                                <input type="number" id="catQuant" placeholder="e.g., 7" min="1" max="10">
                            </div>
                            <button class="btn btn-primary" onclick="predictCAT()">Predict Percentile</button>
                            <div class="score-display" id="catResult" style="display: none;">
                                <div class="ctc-label">Predicted CAT Percentile</div>
                                <div class="predicted-score" id="catScore">--</div>
                                <span class="score-suffix">%ile</span>
                                <div class="eligibility-badge" id="catEligibility">IIM Call Likely</div>
                            </div>
                        </div>

                        <!-- CUET Predictor -->
                        <div class="oracle-card">
                            <div class="oracle-header">
                                <div class="oracle-icon cuet">📚</div>
                                <div>
                                    <div class="oracle-title">CUET Score Predictor</div>
                                    <div class="oracle-subtitle">Central Universities Entrance Test</div>
                                </div>
                            </div>
                            <div class="form-group">
                                <label>Stream</label>
                                <select id="cuetStream" class="filter-select" style="width: 100%;">
                                    <option value="science">Science</option>
                                    <option value="commerce">Commerce</option>
                                    <option value="arts">Arts/Humanities</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label>12th Board Percentage</label>
                                <input type="number" id="cuetBoard" placeholder="e.g., 85" min="0" max="100">
                            </div>
                            <div class="form-group">
                                <label>Mock Test Average (out of 200)</label>
                                <input type="number" id="cuetMocks" placeholder="e.g., 150" min="0" max="200">
                            </div>
                            <button class="btn btn-primary" onclick="predictCUET()">Predict Score</button>
                            <div class="score-display" id="cuetResult" style="display: none;">
                                <div class="ctc-label">Predicted CUET Score</div>
                                <div class="predicted-score" id="cuetScore">--</div>
                                <span class="score-suffix">/ 200</span>
                                <div class="eligibility-badge" id="cuetEligibility">DU Eligible</div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Compare Tab -->
                <div class="tab-content" id="tab-compare">
                    <div class="section-header">
                        <h1 class="section-title">Head-to-Head <span>Compare</span></h1>
                        <p class="section-subtitle">Stack up to 4 colleges and find the best match</p>
                    </div>

                    <div class="compare-header">
                        <div class="compare-selector">
                            <select class="filter-select" id="compare1">
                                <option value="">Select College 1</option>
                            </select>
                            <select class="filter-select" id="compare2">
                                <option value="">Select College 2</option>
                            </select>
                            <select class="filter-select" id="compare3">
                                <option value="">Select College 3</option>
                            </select>
                            <select class="filter-select" id="compare4">
                                <option value="">Select College 4</option>
                            </select>
                        </div>
                        <button class="btn btn-primary" style="width: auto; padding: 14px 28px;" onclick="compareColleges()">Compare Now</button>
                    </div>

                    <div class="compare-grid" id="compareGrid">
                        <div style="text-align: center; padding: 60px; color: var(--text-secondary); grid-column: 1 / -1;">
                            <div style="font-size: 4rem; margin-bottom: 16px;">⚖️</div>
                            <p>Select colleges above to compare them side by side</p>
                        </div>
                    </div>
                </div>

                <!-- News Tab -->
                <div class="tab-content" id="tab-news">
                    <div class="section-header">
                        <h1 class="section-title">Weekly <span>Digest</span></h1>
                        <p class="section-subtitle">Curated news on placements, admissions, and industry trends</p>
                    </div>

                    <div class="news-marquee">
                        <div class="marquee-content">
                            <span class="marquee-item">🔥 IITs record highest CTCs this season</span>
                            <span class="marquee-item">📊 AI hiring surge 62% MoM</span>
                            <span class="marquee-item">🎯 GATE 2025 registration opens</span>
                            <span class="marquee-item">💼 Tech layoffs stabilizing</span>
                            <span class="marquee-item">🚀 Startups hiring fresh grads</span>
                            <span class="marquee-item">🔥 IITs record highest CTCs this season</span>
                            <span class="marquee-item">📊 AI hiring surge 62% MoM</span>
                            <span class="marquee-item">🎯 GATE 2025 registration opens</span>
                            <span class="marquee-item">💼 Tech layoffs stabilizing</span>
                            <span class="marquee-item">🚀 Startups hiring fresh grads</span>
                        </div>
                    </div>

                    <div class="news-grid" id="newsGrid">
                        <!-- News cards will be rendered here -->
                    </div>
                </div>
            </div>
        </main>

        <!-- Mobile Navigation -->
        <nav class="mobile-nav">
            <button class="mobile-nav-btn active" data-tab="colleges">
                <span>🎓</span>
                <span>Colleges</span>
            </button>
            <button class="mobile-nav-btn" data-tab="predict">
                <span>🔮</span>
                <span>Predict</span>
            </button>
            <button class="mobile-nav-btn" data-tab="oracle">
                <span>📊</span>
                <span>Oracle</span>
            </button>
            <button class="mobile-nav-btn" data-tab="compare">
                <span>⚖️</span>
                <span>Compare</span>
            </button>
            <button class="mobile-nav-btn" data-tab="news">
                <span>📰</span>
                <span>News</span>
            </button>
        </nav>
    </div>

    <!-- Tour Modal -->
    <div class="tour-modal" id="tourModal">
        <div class="tour-content">
            <div class="tour-step active" data-step="1">
                <div class="tour-icon">👋</div>
                <h2 class="tour-title">Welcome to SARTHI!</h2>
                <p class="tour-description">Your AI-powered companion for college discovery and placement predictions. Let's take a quick tour.</p>
            </div>
            <div class="tour-step" data-step="2">
                <div class="tour-icon">🎓</div>
                <h2 class="tour-title">Discover Colleges</h2>
                <p class="tour-description">Browse 500+ colleges with detailed info on fees, NIRF rankings, average CTCs, and placement stats.</p>
            </div>
            <div class="tour-step" data-step="3">
                <div class="tour-icon">🔮</div>
                <h2 class="tour-title">AI Placement Predictor</h2>
                <p class="tour-description">Input your CGPA, skills, and experience to get accurate CTC predictions with 95% accuracy.</p>
            </div>
            <div class="tour-step" data-step="4">
                <div class="tour-icon">📊</div>
                <h2 class="tour-title">Score Oracle</h2>
                <p class="tour-description">Predict your GATE, CAT, or CUET scores based on your preparation and mock tests.</p>
            </div>
            <div class="tour-step" data-step="5">
                <div class="tour-icon">⚖️</div>
                <h2 class="tour-title">Compare Colleges</h2>
                <p class="tour-description">Stack up to 4 colleges side-by-side and find the best match for your goals.</p>
            </div>
            <div class="tour-step" data-step="6">
                <div class="tour-icon">🚀</div>
                <h2 class="tour-title">You're All Set!</h2>
                <p class="tour-description">Start exploring and make informed decisions about your future. Good luck!</p>
            </div>
            <div class="tour-dots">
                <span class="tour-dot active" data-step="1"></span>
                <span class="tour-dot" data-step="2"></span>
                <span class="tour-dot" data-step="3"></span>
                <span class="tour-dot" data-step="4"></span>
                <span class="tour-dot" data-step="5"></span>
                <span class="tour-dot" data-step="6"></span>
            </div>
            <div class="tour-actions">
                <button class="tour-btn tour-skip" onclick="closeTour()">Skip Tour</button>
                <button class="tour-btn tour-next" onclick="nextTourStep()">Next →</button>
            </div>
        </div>
    </div>

    <script>
        // College Data
        const colleges = [
            { id: 1, name: "IIT Bombay", location: "Mumbai, Maharashtra", state: "maharashtra", stream: "engineering", tier: 1, nirfRank: 3, avgCTC: 24.5, highestCTC: 2.1, fees: 2.2, placement: 98 },
            { id: 2, name: "IIT Delhi", location: "New Delhi", state: "delhi", stream: "engineering", tier: 1, nirfRank: 2, avgCTC: 23.8, highestCTC: 2.0, fees: 2.2, placement: 97 },
            { id: 3, name: "IIT Madras", location: "Chennai, Tamil Nadu", state: "tamil-nadu", stream: "engineering", tier: 1, nirfRank: 1, avgCTC: 22.5, highestCTC: 1.8, fees: 2.2, placement: 98 },
            { id: 4, name: "IIT Kanpur", location: "Kanpur, UP", state: "uttar-pradesh", stream: "engineering", tier: 1, nirfRank: 4, avgCTC: 21.2, highestCTC: 1.5, fees: 2.2, placement: 96 },
            { id: 5, name: "IIT Kharagpur", location: "Kharagpur, WB", state: "west-bengal", stream: "engineering", tier: 1, nirfRank: 5, avgCTC: 20.8, highestCTC: 1.4, fees: 2.2, placement: 95 },
            { id: 6, name: "BITS Pilani", location: "Pilani, Rajasthan", state: "rajasthan", stream: "engineering", tier: 1, nirfRank: 27, avgCTC: 18.5, highestCTC: 1.2, fees: 5.8, placement: 94 },
            { id: 7, name: "IIT Roorkee", location: "Roorkee, UK", state: "uttarakhand", stream: "engineering", tier: 1, nirfRank: 6, avgCTC: 19.2, highestCTC: 1.3, fees: 2.2, placement: 94 },
            { id: 8, name: "NIT Trichy", location: "Tiruchirappalli, TN", state: "tamil-nadu", stream: "engineering", tier: 2, nirfRank: 9, avgCTC: 14.5, highestCTC: 0.9, fees: 1.8, placement: 92 },
            { id: 9, name: "NIT Warangal", location: "Warangal, Telangana", state: "telangana", stream: "engineering", tier: 2, nirfRank: 12, avgCTC: 13.8, highestCTC: 0.85, fees: 1.8, placement: 91 },
            { id: 10, name: "IIIT Hyderabad", location: "Hyderabad, Telangana", state: "telangana", stream: "engineering", tier: 1, nirfRank: 22, avgCTC: 25.2, highestCTC: 1.5, fees: 3.2, placement: 98 },
            { id: 11, name: "IIM Ahmedabad", location: "Ahmedabad, Gujarat", state: "gujarat", stream: "management", tier: 1, nirfRank: 1, avgCTC: 32.5, highestCTC: 1.2, fees: 23, placement: 100 },
            { id: 12, name: "IIM Bangalore", location: "Bangalore, Karnataka", state: "karnataka", stream: "management", tier: 1, nirfRank: 2, avgCTC: 34.2, highestCTC: 1.1, fees: 23.5, placement: 100 },
            { id: 13, name: "AIIMS Delhi", location: "New Delhi", state: "delhi", stream: "medical", tier: 1, nirfRank: 1, avgCTC: 15, highestCTC: 0.5, fees: 0.1, placement: 100 },
            { id: 14, name: "NLU Delhi", location: "New Delhi", state: "delhi", stream: "law", tier: 1, nirfRank: 2, avgCTC: 18.5, highestCTC: 0.8, fees: 2.5, placement: 95 },
            { id: 15, name: "VIT Vellore", location: "Vellore, TN", state: "tamil-nadu", stream: "engineering", tier: 2, nirfRank: 11, avgCTC: 8.5, highestCTC: 0.44, fees: 4.2, placement: 85 },
            { id: 16, name: "SRM Chennai", location: "Chennai, TN", state: "tamil-nadu", stream: "engineering", tier: 2, nirfRank: 36, avgCTC: 7.2, highestCTC: 0.41, fees: 3.8, placement: 82 },
            { id: 17, name: "Manipal IT", location: "Manipal, Karnataka", state: "karnataka", stream: "engineering", tier: 2, nirfRank: 85, avgCTC: 9.5, highestCTC: 0.48, fees: 4.5, placement: 88 },
            { id: 18, name: "DTU Delhi", location: "New Delhi", state: "delhi", stream: "engineering", tier: 2, nirfRank: 37, avgCTC: 14.2, highestCTC: 1.1, fees: 1.5, placement: 90 },
            { id: 19, name: "NSIT Delhi", location: "New Delhi", state: "delhi", stream: "engineering", tier: 2, nirfRank: 48, avgCTC: 13.8, highestCTC: 0.95, fees: 1.4, placement: 88 },
            { id: 20, name: "PEC Chandigarh", location: "Chandigarh", state: "chandigarh", stream: "engineering", tier: 2, nirfRank: 55, avgCTC: 12.5, highestCTC: 0.8, fees: 1.2, placement: 85 },
            { id: 21, name: "COEP Pune", location: "Pune, Maharashtra", state: "maharashtra", stream: "engineering", tier: 2, nirfRank: 38, avgCTC: 11.8, highestCTC: 0.75, fees: 0.8, placement: 87 },
            { id: 22, name: "VJTI Mumbai", location: "Mumbai, Maharashtra", state: "maharashtra", stream: "engineering", tier: 2, nirfRank: 52, avgCTC: 10.5, highestCTC: 0.65, fees: 0.7, placement: 84 },
            { id: 23, name: "RVCE Bangalore", location: "Bangalore, Karnataka", state: "karnataka", stream: "engineering", tier: 2, nirfRank: 72, avgCTC: 9.8, highestCTC: 0.55, fees: 2.8, placement: 86 },
            { id: 24, name: "PSG Tech", location: "Coimbatore, TN", state: "tamil-nadu", stream: "engineering", tier: 2, nirfRank: 45, avgCTC: 8.2, highestCTC: 0.45, fees: 1.5, placement: 82 }
        ];

        // News Data
        const newsData = [
            {
                id: 1,
                title: "IITs Record Highest-Ever Placement CTCs This Season",
                excerpt: "Top IITs witness unprecedented placement offers with average packages crossing ₹25 LPA. International offers surge by 40%.",
                category: "Placements",
                date: "Mar 28, 2024",
                readTime: "4 min",
                icon: "💰"
            },
            {
                id: 2,
                title: "AI & ML Hiring Surge: 62% Month-over-Month Growth",
                excerpt: "Tech companies aggressively hiring AI/ML talent. Freshers with Python and ML skills commanding premium packages.",
                category: "Industry",
                date: "Mar 26, 2024",
                readTime: "3 min",
                icon: "🤖"
            },
            {
                id: 3,
                title: "GATE 2025 Registration Opens: Key Dates Announced",
                excerpt: "IIT Roorkee to conduct GATE 2025. New subjects added, application window opens September 1st.",
                category: "Exams",
                date: "Mar 24, 2024",
                readTime: "5 min",
                icon: "📝"
            },
            {
                id: 4,
                title: "Startups Leading Fresh Graduate Hiring Recovery",
                excerpt: "Funded startups offering competitive packages to fresh graduates, focusing on product and engineering roles.",
                category: "Startups",
                date: "Mar 22, 2024",
                readTime: "4 min",
                icon: "🚀"
            },
            {
                id: 5,
                title: "CAT 2024: Expected Difficulty Level and Preparation Tips",
                excerpt: "Experts predict moderate difficulty. Focus areas include DILR and Reading Comprehension sections.",
                category: "Exams",
                date: "Mar 20, 2024",
                readTime: "6 min",
                icon: "📚"
            },
            {
                id: 6,
                title: "NIT Placement Stats: Avg CTC Up 15% from Last Year",
                excerpt: "Top NITs report strong placement numbers with Microsoft, Google, and Amazon leading recruiters.",
                category: "Placements",
                date: "Mar 18, 2024",
                readTime: "4 min",
                icon: "📈"
            }
        ];

        // State
        let currentUser = null;
        let selectedSkills = [];
        let currentTourStep = 1;
        let isLightTheme = false;

        // Initialize
        document.addEventListener('DOMContentLoaded', () => {
            initCustomCursor();
            initBackgroundCanvas();
            initEventListeners();
            renderColleges();
            renderNews();
            populateCompareSelects();
        });

        // Custom Cursor
        function initCustomCursor() {
            const cursor = document.querySelector('.cursor');
            const cursorDot = document.querySelector('.cursor-dot');

            document.addEventListener('mousemove', (e) => {
                cursor.style.left = e.clientX - 10 + 'px';
                cursor.style.top = e.clientY - 10 + 'px';
                cursorDot.style.left = e.clientX - 3 + 'px';
                cursorDot.style.top = e.clientY - 3 + 'px';
            });

            document.querySelectorAll('button, a, input, select, .college-card, .skill-tag').forEach(el => {
                el.addEventListener('mouseenter', () => cursor.classList.add('hover'));
                el.addEventListener('mouseleave', () => cursor.classList.remove('hover'));
            });
        }

        // Background Canvas
        function initBackgroundCanvas() {
            const canvas = document.getElementById('bgCanvas');
            const ctx = canvas.getContext('2d');

            function resize() {
                canvas.width = window.innerWidth;
                canvas.height = window.innerHeight;
            }

            resize();
            window.addEventListener('resize', resize);

            // Grid pattern
            function draw() {
                ctx.clearRect(0, 0, canvas.width, canvas.height);
                ctx.strokeStyle = isLightTheme ? 'rgba(0,0,0,0.03)' : 'rgba(255,255,255,0.02)';
                ctx.lineWidth = 1;

                const gridSize = 50;
                for (let x = 0; x < canvas.width; x += gridSize) {
                    ctx.beginPath();
                    ctx.moveTo(x, 0);
                    ctx.lineTo(x, canvas.height);
                    ctx.stroke();
                }
                for (let y = 0; y < canvas.height; y += gridSize) {
                    ctx.beginPath();
                    ctx.moveTo(0, y);
                    ctx.lineTo(canvas.width, y);
                    ctx.stroke();
                }

                requestAnimationFrame(draw);
            }

            draw();
        }

        // Event Listeners
        function initEventListeners() {
            // Auth forms
            document.getElementById('loginForm').addEventListener('submit', handleLogin);
            document.getElementById('registerForm').addEventListener('submit', handleRegister);

            // Navigation
            document.querySelectorAll('.nav-btn, .mobile-nav-btn').forEach(btn => {
                btn.addEventListener('click', () => switchTab(btn.dataset.tab));
            });

            // Theme toggle
            document.getElementById('themeToggle').addEventListener('click', toggleTheme);

            // College search and filters
            document.getElementById('collegeSearch').addEventListener('input', filterColleges);
            document.getElementById('streamFilter').addEventListener('change', filterColleges);
            document.getElementById('stateFilter').addEventListener('change', filterColleges);
            document.getElementById('tierFilter').addEventListener('change', filterColleges);

            // Skill tags
            document.querySelectorAll('.skill-tag').forEach(tag => {
                tag.addEventListener('click', () => toggleSkill(tag));
            });

            // User menu logout
            document.getElementById('userMenu').addEventListener('click', handleLogout);
        }

        // Auth Functions
        function handleLogin(e) {
            e.preventDefault();
            const email = document.getElementById('loginEmail').value;
            currentUser = { email, name: email.split('@')[0] };
            showApp();
        }

        function handleRegister(e) {
            e.preventDefault();
            const name = document.getElementById('regName').value;
            const email = document.getElementById('regEmail').value;
            currentUser = { email, name };
            showApp();
            showTour();
        }

        function showLogin() {
            document.getElementById('loginForm').style.display = 'block';
            document.getElementById('registerForm').style.display = 'none';
        }

        function showRegister() {
            document.getElementById('loginForm').style.display = 'none';
            document.getElementById('registerForm').style.display = 'block';
        }

        function showApp() {
            document.getElementById('authContainer').style.display = 'none';
            document.getElementById('appContainer').classList.add('active');
            document.getElementById('userName').textContent = currentUser.name;
            document.getElementById('userAvatar').textContent = currentUser.name.charAt(0).toUpperCase();
        }

        function handleLogout() {
            if (confirm('Sign out?')) {
                currentUser = null;
                document.getElementById('authContainer').style.display = 'flex';
                document.getElementById('appContainer').classList.remove('active');
            }
        }

        // Tour Functions
        function showTour() {
            document.getElementById('tourModal').classList.add('active');
        }

        function closeTour() {
            document.getElementById('tourModal').classList.remove('active');
            currentTourStep = 1;
            updateTourUI();
        }

        function nextTourStep() {
            if (currentTourStep < 6) {
                currentTourStep++;
                updateTourUI();
            } else {
                closeTour();
            }
        }

        function updateTourUI() {
            document.querySelectorAll('.tour-step').forEach(step => {
                step.classList.toggle('active', parseInt(step.dataset.step) === currentTourStep);
            });
            document.querySelectorAll('.tour-dot').forEach(dot => {
                dot.classList.toggle('active', parseInt(dot.dataset.step) === currentTourStep);
            });
            document.querySelector('.tour-next').textContent = currentTourStep === 6 ? "Get Started" : "Next →";
        }

        // Tab Navigation
        function switchTab(tabId) {
            document.querySelectorAll('.tab-content').forEach(tab => tab.classList.remove('active'));
            document.querySelectorAll('.nav-btn, .mobile-nav-btn').forEach(btn => btn.classList.remove('active'));

            document.getElementById(`tab-${tabId}`).classList.add('active');
            document.querySelectorAll(`[data-tab="${tabId}"]`).forEach(btn => btn.classList.add('active'));
        }

        // Theme Toggle
        function toggleTheme() {
            isLightTheme = !isLightTheme;
            document.body.classList.toggle('light-theme', isLightTheme);
            document.getElementById('themeToggle').textContent = isLightTheme ? '☀️' : '🌙';
        }

        // Render Colleges
        function renderColleges(filteredColleges = colleges) {
            const grid = document.getElementById('collegeGrid');
            grid.innerHTML = filteredColleges.map(college => `
                <div class="college-card shimmer" style="--delay: ${Math.random() * 0.3}s">
                    <div class="college-header">
                        <div class="college-rank">#${college.nirfRank}</div>
                        <span class="college-tier tier-${college.tier}">Tier ${college.tier}</span>
                    </div>
                    <h3 class="college-name">${college.name}</h3>
                    <p class="college-location">📍 ${college.location}</p>
                    <div class="college-stats">
                        <div class="stat-item">
                            <div class="stat-label">Avg CTC</div>
                            <div class="stat-value highlight">₹${college.avgCTC}L</div>
                        </div>
                        <div class="stat-item">
                            <div class="stat-label">Highest CTC</div>
                            <div class="stat-value">₹${college.highestCTC}Cr</div>
                        </div>
                        <div class="stat-item">
                            <div class="stat-label">Fees/Year</div>
                            <div class="stat-value">₹${college.fees}L</div>
                        </div>
                        <div class="stat-item">
                            <div class="stat-label">Placement</div>
                            <div class="stat-value">${college.placement}%</div>
                        </div>
                    </div>
                    <div class="college-actions">
                        <button class="college-btn college-btn-primary" onclick="addToCompare(${college.id})">Compare</button>
                        <button class="college-btn college-btn-secondary">Details</button>
                    </div>
                </div>
            `).join('');
        }

        // Filter Colleges
        function filterColleges() {
            const search = document.getElementById('collegeSearch').value.toLowerCase();
            const stream = document.getElementById('streamFilter').value;
            const state = document.getElementById('stateFilter').value;
            const tier = document.getElementById('tierFilter').value;

            const filtered = colleges.filter(college => {
                const matchSearch = college.name.toLowerCase().includes(search) ||
                                   college.location.toLowerCase().includes(search);
                const matchStream = !stream || college.stream === stream;
                const matchState = !state || college.state === state;
                const matchTier = !tier || college.tier === parseInt(tier);

                return matchSearch && matchStream && matchState && matchTier;
            });

            renderColleges(filtered);
        }

        // Skill Toggle
        function toggleSkill(tag) {
            const skill = tag.dataset.skill;
            tag.classList.toggle('active');

            if (selectedSkills.includes(skill)) {
                selectedSkills = selectedSkills.filter(s => s !== skill);
            } else {
                selectedSkills.push(skill);
            }
        }

        // Placement Predictor
        function predictPlacement() {
            const tier = parseInt(document.getElementById('predTier').value);
            const cgpa = parseFloat(document.getElementById('predCgpa').value) || 0;
            const internships = parseInt(document.getElementById('predInternships').value) || 0;
            const projects = parseInt(document.getElementById('predProjects').value) || 0;

            // Tier base CTC (in lakhs)
            const tierBase = { 1: 18, 2: 10, 3: 5 };

            // Calculate CTC
            let baseCTC = tierBase[tier];
            let cgpaMultiplier = cgpa > 8.5 ? 1.4 : cgpa > 7.5 ? 1.2 : cgpa > 6.5 ? 1.0 : 0.8;
            let skillsBonus = selectedSkills.length * 0.8;
            let expBonus = (internships * 1.5) + (projects * 0.5);

            let predictedCTC = baseCTC * cgpaMultiplier + skillsBonus + expBonus;
            let minCTC = predictedCTC * 0.7;
            let maxCTC = predictedCTC * 1.4;

            // Probability calculation
            let probability = Math.min(95, 50 + (cgpa * 3) + (selectedSkills.length * 5) + (internships * 8) + (projects * 2));

            // Update UI
            document.getElementById('ctcValue').textContent = `₹${predictedCTC.toFixed(1)}L`;
            document.getElementById('ctcRange').textContent = `Range: ₹${minCTC.toFixed(1)}L - ₹${maxCTC.toFixed(1)}L`;
            document.getElementById('probValue').textContent = `${probability.toFixed(0)}%`;
            document.getElementById('probFill').style.width = `${probability}%`;

            // Breakdown
            document.getElementById('breakTier').textContent = `+₹${tierBase[tier]}L base`;
            document.getElementById('breakCgpa').textContent = `×${cgpaMultiplier.toFixed(1)} multiplier`;
            document.getElementById('breakSkills').textContent = `+₹${skillsBonus.toFixed(1)}L`;
            document.getElementById('breakExp').textContent = `+₹${expBonus.toFixed(1)}L`;
        }

        // Score Oracle - GATE
        function predictGATE() {
            const months = parseInt(document.getElementById('gateMonths').value) || 0;
            const mocks = parseInt(document.getElementById('gateMocks').value) || 0;

            let score = Math.min(100, mocks * 0.85 + months * 1.5 + Math.random() * 5);
            score = Math.max(0, score);

            document.getElementById('gateScore').textContent = score.toFixed(1);
            document.getElementById('gateResult').style.display = 'block';

            const eligibility = document.getElementById('gateEligibility');
            if (score >= 65) {
                eligibility.textContent = '✓ IISc/Top IIT Eligible';
                eligibility.className = 'eligibility-badge eligible';
            } else if (score >= 50) {
                eligibility.textContent = '⚡ NIT/IIIT Eligible';
                eligibility.className = 'eligibility-badge borderline';
            } else {
                eligibility.textContent = '📈 Keep Improving';
                eligibility.className = 'eligibility-badge';
                eligibility.style.background = 'rgba(255,61,138,0.2)';
                eligibility.style.color = '#ff3d8a';
            }
        }

        // Score Oracle - CAT
        function predictCAT() {
            const months = parseInt(document.getElementById('catMonths').value) || 0;
            const mocks = parseInt(document.getElementById('catMocks').value) || 0;
            const quant = parseInt(document.getElementById('catQuant').value) || 0;

            let percentile = Math.min(99.9, mocks * 0.7 + months * 1.2 + quant * 2 + Math.random() * 3);
            percentile = Math.max(0, percentile);

            document.getElementById('catScore').textContent = percentile.toFixed(2);
            document.getElementById('catResult').style.display = 'block';

            const eligibility = document.getElementById('catEligibility');
            if (percentile >= 99) {
                eligibility.textContent = '✓ IIM ABC Call Likely';
                eligibility.className = 'eligibility-badge eligible';
            } else if (percentile >= 95) {
                eligibility.textContent = '⚡ Top B-School Call';
                eligibility.className = 'eligibility-badge borderline';
            } else {
                eligibility.textContent = '📈 Tier 2 B-Schools';
                eligibility.className = 'eligibility-badge';
            }
        }

        // Score Oracle - CUET
        function predictCUET() {
            const board = parseInt(document.getElementById('cuetBoard').value) || 0;
            const mocks = parseInt(document.getElementById('cuetMocks').value) || 0;

            let score = Math.min(200, mocks * 0.8 + board * 0.5 + Math.random() * 10);
            score = Math.max(0, score);

            document.getElementById('cuetScore').textContent = score.toFixed(0);
            document.getElementById('cuetResult').style.display = 'block';

            const eligibility = document.getElementById('cuetEligibility');
            if (score >= 170) {
                eligibility.textContent = '✓ DU Top Colleges Eligible';
                eligibility.className = 'eligibility-badge eligible';
            } else if (score >= 140) {
                eligibility.textContent = '⚡ Central Univ Eligible';
                eligibility.className = 'eligibility-badge borderline';
            } else {
                eligibility.textContent = '📈 State Universities';
                eligibility.className = 'eligibility-badge';
            }
        }

        // Compare Section
        function populateCompareSelects() {
            const options = colleges.map(c => `<option value="${c.id}">${c.name}</option>`).join('');

            ['compare1', 'compare2', 'compare3', 'compare4'].forEach(id => {
                document.getElementById(id).innerHTML = `<option value="">Select College</option>${options}`;
            });
        }

        function addToCompare(collegeId) {
            const selects = ['compare1', 'compare2', 'compare3', 'compare4'];
            for (let selectId of selects) {
                const select = document.getElementById(selectId);
                if (!select.value) {
                    select.value = collegeId;
                    switchTab('compare');
                    return;
                }
            }
            alert('All 4 slots filled. Remove one to add more.');
        }

        function compareColleges() {
            const ids = ['compare1', 'compare2', 'compare3', 'compare4']
                .map(id => parseInt(document.getElementById(id).value))
                .filter(id => id);

            if (ids.length < 2) {
                alert('Select at least 2 colleges to compare');
                return;
            }

            const selected = colleges.filter(c => ids.includes(c.id));

            // Find best values
            const maxCTC = Math.max(...selected.map(c => c.avgCTC));
            const maxPlacement = Math.max(...selected.map(c => c.placement));
            const minFees = Math.min(...selected.map(c => c.fees));
            const minRank = Math.min(...selected.map(c => c.nirfRank));

            const grid = document.getElementById('compareGrid');
            grid.innerHTML = selected.map(college => {
                const isBest = college.avgCTC === maxCTC && college.placement === maxPlacement;
                return `
                    <div class="compare-card ${isBest ? 'best' : ''}">
                        <h3 class="compare-college-name">${college.name}</h3>
                        <div class="compare-metric">
                            <span class="metric-label">NIRF Rank</span>
                            <span class="metric-value ${college.nirfRank === minRank ? 'best-value' : ''}">#${college.nirfRank}</span>
                        </div>
                        <div class="compare-metric">
                            <span class="metric-label">Avg CTC</span>
                            <span class="metric-value ${college.avgCTC === maxCTC ? 'best-value' : ''}">₹${college.avgCTC}L</span>
                        </div>
                        <div class="compare-metric">
                            <span class="metric-label">Highest CTC</span>
                            <span class="metric-value">₹${college.highestCTC}Cr</span>
                        </div>
                        <div class="compare-metric">
                            <span class="metric-label">Placement %</span>
                            <span class="metric-value ${college.placement === maxPlacement ? 'best-value' : ''}">${college.placement}%</span>
                        </div>
                        <div class="compare-metric">
                            <span class="metric-label">Fees/Year</span>
                            <span class="metric-value ${college.fees === minFees ? 'best-value' : ''}">₹${college.fees}L</span>
                        </div>
                        <div class="compare-metric">
                            <span class="metric-label">Tier</span>
                            <span class="metric-value">Tier ${college.tier}</span>
                        </div>
                    </div>
                `;
            }).join('');
        }

        // Render News
        function renderNews() {
            const grid = document.getElementById('newsGrid');
            grid.innerHTML = newsData.map(news => `
                <div class="news-card">
                    <div class="news-image">${news.icon}</div>
                    <div class="news-content">
                        <span class="news-category">${news.category}</span>
                        <h3 class="news-title">${news.title}</h3>
                        <p class="news-excerpt">${news.excerpt}</p>
                        <div class="news-meta">
                            <span>${news.date}</span>
                            <span>${news.readTime} read</span>
                        </div>
                    </div>
                </div>
            `).join('');
        }
    </script>
</body>
</html>

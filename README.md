<html lang="id"><head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Portofolio Digital - Ardian Olivia Dita Kusum</title>
  <script src="/_sdk/element_sdk.js"></script>
  <style>
    body {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(135deg, #ffeef8 0%, #ffe6f7 25%, #ffd6f0 50%, #ffc4eb 75%, #ffb3e6 100%);
      min-height: 100%;
      height: 100%;
      overflow-x: hidden;
      position: relative;
    }
    
    html {
      height: 100%;
    }
    
    * {
      box-sizing: border-box;
    }
    
    /* Butterfly Animation */
    .butterfly {
      position: fixed;
      width: 40px;
      height: 40px;
      pointer-events: none;
      z-index: 9999;
      opacity: 0;
    }
    
    .butterfly:nth-child(1) { animation: fly1 15s infinite; left: 5%; top: 110%; }
    .butterfly:nth-child(2) { animation: fly2 18s infinite; left: 15%; top: 110%; }
    .butterfly:nth-child(3) { animation: fly3 12s infinite; left: 25%; top: 110%; }
    .butterfly:nth-child(4) { animation: fly1 16s infinite; left: 35%; top: 110%; animation-delay: 2s; }
    .butterfly:nth-child(5) { animation: fly2 14s infinite; left: 45%; top: 110%; animation-delay: 4s; }
    .butterfly:nth-child(6) { animation: fly3 17s infinite; left: 55%; top: 110%; animation-delay: 6s; }
    .butterfly:nth-child(7) { animation: fly1 13s infinite; left: 65%; top: 110%; animation-delay: 8s; }
    .butterfly:nth-child(8) { animation: fly2 19s infinite; left: 75%; top: 110%; animation-delay: 3s; }
    .butterfly:nth-child(9) { animation: fly3 15s infinite; left: 85%; top: 110%; animation-delay: 5s; }
    .butterfly:nth-child(10) { animation: fly1 14s infinite; left: 10%; top: 110%; animation-delay: 7s; }
    .butterfly:nth-child(11) { animation: fly2 16s infinite; left: 20%; top: 110%; animation-delay: 9s; }
    .butterfly:nth-child(12) { animation: fly3 18s infinite; left: 40%; top: 110%; animation-delay: 1s; }
    .butterfly:nth-child(13) { animation: fly1 17s infinite; left: 60%; top: 110%; animation-delay: 10s; }
    .butterfly:nth-child(14) { animation: fly2 15s infinite; left: 80%; top: 110%; animation-delay: 11s; }
    .butterfly:nth-child(15) { animation: fly3 16s infinite; left: 90%; top: 110%; animation-delay: 12s; }
    
    @keyframes fly1 {
      0% { transform: translate(0, 0) rotate(0deg); opacity: 0; }
      10% { opacity: 1; }
      90% { opacity: 1; }
      100% { transform: translate(calc(80vw), calc(-120% - 100px)) rotate(360deg); opacity: 0; }
    }
    
    @keyframes fly2 {
      0% { transform: translate(0, 0) rotate(0deg); opacity: 0; }
      10% { opacity: 1; }
      90% { opacity: 1; }
      100% { transform: translate(calc(-60vw), calc(-110% - 120px)) rotate(-360deg); opacity: 0; }
    }
    
    @keyframes fly3 {
      0% { transform: translate(0, 0) rotate(0deg) scale(0.8); opacity: 0; }
      15% { opacity: 1; }
      85% { opacity: 1; }
      100% { transform: translate(calc(40vw), calc(-130% - 150px)) rotate(720deg) scale(1.2); opacity: 0; }
    }
    
    /* Flower Animation */
    .flower {
      position: fixed;
      width: 35px;
      height: 35px;
      pointer-events: none;
      z-index: 9998;
      opacity: 0;
    }
    
    .flower:nth-child(16) { animation: fall1 10s infinite; left: 3%; top: -10%; }
    .flower:nth-child(17) { animation: fall2 14s infinite; left: 12%; top: -10%; animation-delay: 1s; }
    .flower:nth-child(18) { animation: fall1 11s infinite; left: 21%; top: -10%; animation-delay: 2s; }
    .flower:nth-child(19) { animation: fall2 13s infinite; left: 28%; top: -10%; animation-delay: 3s; }
    .flower:nth-child(20) { animation: fall1 12s infinite; left: 37%; top: -10%; animation-delay: 4s; }
    .flower:nth-child(21) { animation: fall2 15s infinite; left: 46%; top: -10%; animation-delay: 5s; }
    .flower:nth-child(22) { animation: fall1 10s infinite; left: 54%; top: -10%; animation-delay: 6s; }
    .flower:nth-child(23) { animation: fall2 13s infinite; left: 63%; top: -10%; animation-delay: 7s; }
    .flower:nth-child(24) { animation: fall1 11s infinite; left: 71%; top: -10%; animation-delay: 8s; }
    .flower:nth-child(25) { animation: fall2 14s infinite; left: 79%; top: -10%; animation-delay: 9s; }
    .flower:nth-child(26) { animation: fall1 12s infinite; left: 88%; top: -10%; animation-delay: 1.5s; }
    .flower:nth-child(27) { animation: fall2 13s infinite; left: 96%; top: -10%; animation-delay: 2.5s; }
    .flower:nth-child(28) { animation: fall1 11s infinite; left: 8%; top: -10%; animation-delay: 3.5s; }
    .flower:nth-child(29) { animation: fall2 14s infinite; left: 17%; top: -10%; animation-delay: 4.5s; }
    .flower:nth-child(30) { animation: fall1 10s infinite; left: 33%; top: -10%; animation-delay: 5.5s; }
    .flower:nth-child(31) { animation: fall2 15s infinite; left: 42%; top: -10%; animation-delay: 6.5s; }
    .flower:nth-child(32) { animation: fall1 12s infinite; left: 58%; top: -10%; animation-delay: 7.5s; }
    .flower:nth-child(33) { animation: fall2 13s infinite; left: 67%; top: -10%; animation-delay: 8.5s; }
    .flower:nth-child(34) { animation: fall1 11s infinite; left: 83%; top: -10%; animation-delay: 9.5s; }
    .flower:nth-child(35) { animation: fall2 14s infinite; left: 92%; top: -10%; animation-delay: 10.5s; }
    
    @keyframes fall1 {
      0% { transform: translateY(-100px) rotate(0deg); opacity: 0; }
      10% { opacity: 1; }
      90% { opacity: 0.8; }
      100% { transform: translateY(calc(100% + 100px)) rotate(360deg); opacity: 0; }
    }
    
    @keyframes fall2 {
      0% { transform: translateY(-100px) translateX(0) rotate(0deg); opacity: 0; }
      10% { opacity: 1; }
      25% { transform: translateY(25%) translateX(30px) rotate(90deg); }
      50% { transform: translateY(50%) translateX(-30px) rotate(180deg); }
      75% { transform: translateY(75%) translateX(30px) rotate(270deg); }
      90% { opacity: 0.8; }
      100% { transform: translateY(calc(100% + 100px)) translateX(0) rotate(360deg); opacity: 0; }
    }
    
    /* Sparkle Animation - LEBIH BESAR DAN LEBIH BANYAK */
    .sparkle {
      position: fixed;
      width: 50px;
      height: 50px;
      pointer-events: none;
      z-index: 9997;
      opacity: 0;
      filter: drop-shadow(0 0 10px rgba(255, 255, 255, 1)) drop-shadow(0 0 20px rgba(255, 255, 255, 0.8));
    }
    
    /* 85 SPARKLE POSITIONS */
    .sparkle:nth-child(36) { animation: sparkle1 8s infinite; left: 5%; top: 10%; }
    .sparkle:nth-child(37) { animation: sparkle2 10s infinite; left: 15%; top: 20%; animation-delay: 1s; }
    .sparkle:nth-child(38) { animation: sparkle1 9s infinite; left: 25%; top: 15%; animation-delay: 2s; }
    .sparkle:nth-child(39) { animation: sparkle2 11s infinite; left: 35%; top: 25%; animation-delay: 3s; }
    .sparkle:nth-child(40) { animation: sparkle1 7s infinite; left: 45%; top: 18%; animation-delay: 4s; }
    .sparkle:nth-child(41) { animation: sparkle2 12s infinite; left: 55%; top: 22%; animation-delay: 0.5s; }
    .sparkle:nth-child(42) { animation: sparkle1 10s infinite; left: 65%; top: 12%; animation-delay: 1.5s; }
    .sparkle:nth-child(43) { animation: sparkle2 9s infinite; left: 75%; top: 28%; animation-delay: 2.5s; }
    .sparkle:nth-child(44) { animation: sparkle1 11s infinite; left: 85%; top: 16%; animation-delay: 3.5s; }
    .sparkle:nth-child(45) { animation: sparkle2 8s infinite; left: 95%; top: 24%; animation-delay: 4.5s; }
    .sparkle:nth-child(46) { animation: sparkle1 10s infinite; left: 10%; top: 40%; animation-delay: 5s; }
    .sparkle:nth-child(47) { animation: sparkle2 9s infinite; left: 20%; top: 45%; animation-delay: 6s; }
    .sparkle:nth-child(48) { animation: sparkle1 12s infinite; left: 30%; top: 50%; animation-delay: 0.8s; }
    .sparkle:nth-child(49) { animation: sparkle2 8s infinite; left: 40%; top: 55%; animation-delay: 1.8s; }
    .sparkle:nth-child(50) { animation: sparkle1 11s infinite; left: 50%; top: 48%; animation-delay: 2.8s; }
    .sparkle:nth-child(51) { animation: sparkle2 10s infinite; left: 60%; top: 42%; animation-delay: 3.8s; }
    .sparkle:nth-child(52) { animation: sparkle1 9s infinite; left: 70%; top: 52%; animation-delay: 4.8s; }
    .sparkle:nth-child(53) { animation: sparkle2 11s infinite; left: 80%; top: 46%; animation-delay: 5.8s; }
    .sparkle:nth-child(54) { animation: sparkle1 8s infinite; left: 90%; top: 44%; animation-delay: 6.8s; }
    .sparkle:nth-child(55) { animation: sparkle2 10s infinite; left: 12%; top: 70%; animation-delay: 1.2s; }
    .sparkle:nth-child(56) { animation: sparkle1 9s infinite; left: 28%; top: 75%; animation-delay: 2.2s; }
    .sparkle:nth-child(57) { animation: sparkle2 11s infinite; left: 42%; top: 68%; animation-delay: 3.2s; }
    .sparkle:nth-child(58) { animation: sparkle1 10s infinite; left: 58%; top: 72%; animation-delay: 4.2s; }
    .sparkle:nth-child(59) { animation: sparkle2 8s infinite; left: 72%; top: 78%; animation-delay: 5.2s; }
    .sparkle:nth-child(60) { animation: sparkle1 12s infinite; left: 88%; top: 65%; animation-delay: 6.2s; }
    .sparkle:nth-child(61) { animation: sparkle2 9s infinite; left: 8%; top: 35%; animation-delay: 7.2s; }
    .sparkle:nth-child(62) { animation: sparkle1 11s infinite; left: 18%; top: 60%; animation-delay: 8.2s; }
    .sparkle:nth-child(63) { animation: sparkle2 10s infinite; left: 32%; top: 32%; animation-delay: 0.4s; }
    .sparkle:nth-child(64) { animation: sparkle1 8s infinite; left: 48%; top: 58%; animation-delay: 1.4s; }
    .sparkle:nth-child(65) { animation: sparkle2 12s infinite; left: 62%; top: 38%; animation-delay: 2.4s; }
    .sparkle:nth-child(66) { animation: sparkle1 9s infinite; left: 78%; top: 62%; animation-delay: 3.4s; }
    .sparkle:nth-child(67) { animation: sparkle2 11s infinite; left: 92%; top: 35%; animation-delay: 4.4s; }
    .sparkle:nth-child(68) { animation: sparkle1 10s infinite; left: 5%; top: 80%; animation-delay: 5.4s; }
    .sparkle:nth-child(69) { animation: sparkle2 8s infinite; left: 22%; top: 85%; animation-delay: 6.4s; }
    .sparkle:nth-child(70) { animation: sparkle1 12s infinite; left: 38%; top: 82%; animation-delay: 7.4s; }
    .sparkle:nth-child(71) { animation: sparkle2 9s infinite; left: 3%; top: 5%; animation-delay: 0.6s; }
    .sparkle:nth-child(72) { animation: sparkle1 11s infinite; left: 13%; top: 8%; animation-delay: 1.6s; }
    .sparkle:nth-child(73) { animation: sparkle2 10s infinite; left: 27%; top: 6%; animation-delay: 2.6s; }
    .sparkle:nth-child(74) { animation: sparkle1 8s infinite; left: 43%; top: 9%; animation-delay: 3.6s; }
    .sparkle:nth-child(75) { animation: sparkle2 12s infinite; left: 57%; top: 7%; animation-delay: 4.6s; }
    .sparkle:nth-child(76) { animation: sparkle1 9s infinite; left: 73%; top: 5%; animation-delay: 5.6s; }
    .sparkle:nth-child(77) { animation: sparkle2 11s infinite; left: 87%; top: 8%; animation-delay: 6.6s; }
    .sparkle:nth-child(78) { animation: sparkle1 10s infinite; left: 97%; top: 12%; animation-delay: 7.6s; }
    .sparkle:nth-child(79) { animation: sparkle2 8s infinite; left: 52%; top: 78%; animation-delay: 8.6s; }
    .sparkle:nth-child(80) { animation: sparkle1 12s infinite; left: 68%; top: 85%; animation-delay: 0.7s; }
    .sparkle:nth-child(81) { animation: sparkle2 9s infinite; left: 82%; top: 88%; animation-delay: 1.7s; }
    .sparkle:nth-child(82) { animation: sparkle1 11s infinite; left: 93%; top: 82%; animation-delay: 2.7s; }
    .sparkle:nth-child(83) { animation: sparkle2 10s infinite; left: 16%; top: 52%; animation-delay: 3.7s; }
    .sparkle:nth-child(84) { animation: sparkle1 8s infinite; left: 34%; top: 64%; animation-delay: 4.7s; }
    .sparkle:nth-child(85) { animation: sparkle2 12s infinite; left: 54%; top: 36%; animation-delay: 5.7s; }
    .sparkle:nth-child(86) { animation: sparkle1 9s infinite; left: 66%; top: 56%; animation-delay: 6.7s; }
    .sparkle:nth-child(87) { animation: sparkle2 11s infinite; left: 84%; top: 33%; animation-delay: 7.7s; }
    .sparkle:nth-child(88) { animation: sparkle1 10s infinite; left: 96%; top: 54%; animation-delay: 8.7s; }
    .sparkle:nth-child(89) { animation: sparkle2 8s infinite; left: 7%; top: 62%; animation-delay: 0.9s; }
    .sparkle:nth-child(90) { animation: sparkle1 12s infinite; left: 24%; top: 37%; animation-delay: 1.9s; }
    .sparkle:nth-child(91) { animation: sparkle2 9s infinite; left: 36%; top: 88%; animation-delay: 2.9s; }
    .sparkle:nth-child(92) { animation: sparkle1 11s infinite; left: 46%; top: 31%; animation-delay: 3.9s; }
    .sparkle:nth-child(93) { animation: sparkle2 10s infinite; left: 64%; top: 67%; animation-delay: 4.9s; }
    .sparkle:nth-child(94) { animation: sparkle1 8s infinite; left: 74%; top: 41%; animation-delay: 5.9s; }
    .sparkle:nth-child(95) { animation: sparkle2 12s infinite; left: 86%; top: 73%; animation-delay: 6.9s; }
    .sparkle:nth-child(96) { animation: sparkle1 9s infinite; left: 94%; top: 26%; animation-delay: 7.9s; }
    .sparkle:nth-child(97) { animation: sparkle2 11s infinite; left: 2%; top: 48%; animation-delay: 8.9s; }
    .sparkle:nth-child(98) { animation: sparkle1 10s infinite; left: 11%; top: 91%; animation-delay: 0.3s; }
    .sparkle:nth-child(99) { animation: sparkle2 8s infinite; left: 29%; top: 23%; animation-delay: 1.3s; }
    .sparkle:nth-child(100) { animation: sparkle1 12s infinite; left: 41%; top: 76%; animation-delay: 2.3s; }
    .sparkle:nth-child(101) { animation: sparkle2 9s infinite; left: 51%; top: 14%; animation-delay: 3.3s; }
    .sparkle:nth-child(102) { animation: sparkle1 11s infinite; left: 63%; top: 84%; animation-delay: 4.3s; }
    .sparkle:nth-child(103) { animation: sparkle2 10s infinite; left: 71%; top: 19%; animation-delay: 5.3s; }
    .sparkle:nth-child(104) { animation: sparkle1 8s infinite; left: 81%; top: 57%; animation-delay: 6.3s; }
    .sparkle:nth-child(105) { animation: sparkle2 12s infinite; left: 89%; top: 49%; animation-delay: 7.3s; }
    .sparkle:nth-child(106) { animation: sparkle1 9s infinite; left: 98%; top: 71%; animation-delay: 8.3s; }
    .sparkle:nth-child(107) { animation: sparkle2 11s infinite; left: 6%; top: 27%; animation-delay: 0.2s; }
    .sparkle:nth-child(108) { animation: sparkle1 10s infinite; left: 14%; top: 66%; animation-delay: 1.1s; }
    .sparkle:nth-child(109) { animation: sparkle2 8s infinite; left: 26%; top: 44%; animation-delay: 2.1s; }
    .sparkle:nth-child(110) { animation: sparkle1 12s infinite; left: 39%; top: 11%; animation-delay: 3.1s; }
    .sparkle:nth-child(111) { animation: sparkle2 9s infinite; left: 49%; top: 69%; animation-delay: 4.1s; }
    .sparkle:nth-child(112) { animation: sparkle1 11s infinite; left: 59%; top: 29%; animation-delay: 5.1s; }
    .sparkle:nth-child(113) { animation: sparkle2 10s infinite; left: 69%; top: 74%; animation-delay: 6.1s; }
    .sparkle:nth-child(114) { animation: sparkle1 8s infinite; left: 77%; top: 21%; animation-delay: 7.1s; }
    .sparkle:nth-child(115) { animation: sparkle2 12s infinite; left: 83%; top: 63%; animation-delay: 8.1s; }
    .sparkle:nth-child(116) { animation: sparkle1 9s infinite; left: 91%; top: 39%; animation-delay: 0.5s; }
    .sparkle:nth-child(117) { animation: sparkle2 11s infinite; left: 99%; top: 81%; animation-delay: 1.5s; }
    .sparkle:nth-child(118) { animation: sparkle1 10s infinite; left: 4%; top: 53%; animation-delay: 2.5s; }
    .sparkle:nth-child(119) { animation: sparkle2 8s infinite; left: 19%; top: 17%; animation-delay: 3.5s; }
    .sparkle:nth-child(120) { animation: sparkle1 12s infinite; left: 31%; top: 79%; animation-delay: 4.5s; }
    
    @keyframes sparkle1 {
      0% { opacity: 0; transform: scale(0) rotate(0deg); }
      10% { opacity: 1; transform: scale(1.2) rotate(45deg); }
      20% { opacity: 0; transform: scale(0.5) rotate(90deg); }
      30% { opacity: 1; transform: scale(1.5) rotate(135deg); }
      40% { opacity: 0; transform: scale(0) rotate(180deg); }
      100% { opacity: 0; transform: scale(0) rotate(360deg); }
    }
    
    @keyframes sparkle2 {
      0% { opacity: 0; transform: scale(0) rotate(0deg); }
      15% { opacity: 1; transform: scale(1.4) rotate(-45deg); }
      30% { opacity: 0; transform: scale(0.3) rotate(-90deg); }
      45% { opacity: 1; transform: scale(1.2) rotate(-135deg); }
      60% { opacity: 0; transform: scale(0) rotate(-180deg); }
      100% { opacity: 0; transform: scale(0) rotate(-360deg); }
    }
    
    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 20px;
      min-height: 100%;
      position: relative;
      z-index: 1;
    }
    
    .header {
      background: linear-gradient(135deg, #ffffff 0%, #fff0f9 100%);
      border-radius: 30px;
      padding: 50px 40px;
      margin-bottom: 30px;
      box-shadow: 0 10px 40px rgba(255, 105, 180, 0.3);
      text-align: center;
      border: 3px solid #ffb3e6;
      position: relative;
    }
    
    .profile-image {
      width: 150px;
      height: 150px;
      background: linear-gradient(135deg, #ff9de2 0%, #ff6bc9 100%);
      border-radius: 50%;
      margin: 0 auto 20px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 60px;
      color: white;
      border: 5px solid #ffd6f0;
      box-shadow: 0 8px 20px rgba(255, 105, 180, 0.4);
    }
    
    .teacher-name {
      font-size: 36px;
      font-weight: bold;
      color: #d946aa;
      margin: 10px 0;
      text-shadow: 2px 2px 4px rgba(255, 182, 230, 0.3);
    }
    
    .teacher-title {
      font-size: 20px;
      color: #ff6bc9;
      margin: 5px 0;
      font-style: italic;
    }
    
    .school-name {
      font-size: 18px;
      color: #d946aa;
      margin: 5px 0;
      font-weight: 500;
    }
    
    .bio {
      font-size: 15px;
      color: #9e2d6e;
      margin-top: 20px;
      line-height: 1.8;
      max-width: 700px;
      margin-left: auto;
      margin-right: auto;
    }
    
    .welcome-banner {
      background: linear-gradient(135deg, #ffffff 0%, #fff5fc 100%);
      border-radius: 20px;
      padding: 30px;
      margin-bottom: 30px;
      box-shadow: 0 5px 20px rgba(255, 105, 180, 0.2);
      text-align: center;
      font-size: 22px;
      color: #d946aa;
      font-weight: 600;
      border: 2px solid #ffcce6;
    }
    
    .section-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 25px;
      margin-bottom: 20px;
    }
    
    .portfolio-card {
      background: linear-gradient(135deg, #ffffff 0%, #fff9fd 100%);
      border-radius: 20px;
      padding: 35px;
      box-shadow: 0 8px 25px rgba(255, 105, 180, 0.2);
      transition: transform 0.3s ease, box-shadow 0.3s ease;
      cursor: pointer;
      position: relative;
      overflow: hidden;
      border: 2px solid #ffd6f0;
    }
    
    .portfolio-card::before {
      content: '';
      position: absolute;
      top: -50%;
      right: -50%;
      width: 200%;
      height: 200%;
      background: radial-gradient(circle, rgba(255, 182, 230, 0.15) 0%, transparent 70%);
      transition: transform 0.5s ease;
    }
    
    .portfolio-card:hover::before {
      transform: scale(1.5) rotate(45deg);
    }
    
    .portfolio-card:hover {
      transform: translateY(-10px);
      box-shadow: 0 15px 45px rgba(255, 105, 180, 0.35);
      border-color: #ff9de2;
    }
    
    .card-icon {
      font-size: 56px;
      margin-bottom: 20px;
      filter: drop-shadow(0 4px 10px rgba(255, 105, 180, 0.3));
    }
    
    .card-title {
      font-size: 22px;
      font-weight: bold;
      color: #d946aa;
      margin-bottom: 12px;
    }
    
    .card-description {
      font-size: 15px;
      color: #9e2d6e;
      line-height: 1.7;
    }
    
    .card-badge {
      position: absolute;
      top: 15px;
      right: 15px;
      background: linear-gradient(135deg, #ff6bc9 0%, #ff9de2 100%);
      color: white;
      padding: 8px 16px;
      border-radius: 20px;
      font-size: 12px;
      font-weight: 700;
      box-shadow: 0 4px 10px rgba(255, 105, 180, 0.4);
      letter-spacing: 0.5px;
    }
    
    .modal {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(217, 70, 170, 0.75);
      backdrop-filter: blur(10px);
      z-index: 10000;
      overflow-y: auto;
      padding: 20px;
    }
    
    .modal-content {
      background: linear-gradient(135deg, #ffffff 0%, #fff5fc 100%);
      max-width: 900px;
      margin: 40px auto;
      border-radius: 30px;
      padding: 45px;
      position: relative;
      box-shadow: 0 20px 60px rgba(217, 70, 170, 0.5);
      border: 3px solid #ffb3e6;
    }
    
    .modal-close {
      position: absolute;
      top: 20px;
      right: 20px;
      font-size: 32px;
      cursor: pointer;
      color: #ff6bc9;
      width: 50px;
      height: 50px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 50%;
      transition: all 0.3s ease;
      background: rgba(255, 182, 230, 0.2);
      font-weight: bold;
    }
    
    .modal-close:hover {
      background: #ffd6f0;
      color: #d946aa;
      transform: rotate(90deg) scale(1.1);
    }
    
    .modal-header {
      font-size: 30px;
      font-weight: bold;
      color: #d946aa;
      margin-bottom: 25px;
      padding-bottom: 15px;
      border-bottom: 3px solid #ff9de2;
      text-shadow: 1px 1px 3px rgba(255, 182, 230, 0.3);
    }
    
    .modal-body {
      color: #9e2d6e;
      line-height: 1.9;
      font-size: 15px;
      white-space: pre-wrap;
    }
    
    .footer {
      text-align: center;
      padding: 35px;
      color: #d946aa;
      font-size: 15px;
      text-shadow: 1px 1px 3px rgba(255, 255, 255, 0.5);
      font-weight: 500;
    }
    
    .photo-gallery {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
      gap: 20px;
      margin-top: 25px;
    }
    
    .photo-item {
      position: relative;
      border-radius: 15px;
      overflow: hidden;
      box-shadow: 0 5px 15px rgba(255, 105, 180, 0.3);
      transition: transform 0.3s ease;
      background: white;
      aspect-ratio: 1;
    }
    
    .photo-item:hover {
      transform: translateY(-5px);
      box-shadow: 0 10px 25px rgba(255, 105, 180, 0.4);
    }
    
    .photo-item img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }
    
    .photo-controls {
      position: absolute;
      bottom: 0;
      left: 0;
      right: 0;
      background: linear-gradient(to top, rgba(217, 70, 170, 0.95), transparent);
      padding: 10px;
      display: flex;
      gap: 8px;
      justify-content: center;
      opacity: 0;
      transition: opacity 0.3s ease;
    }
    
    .photo-item:hover .photo-controls {
      opacity: 1;
    }
    
    .photo-btn {
      background: white;
      color: #d946aa;
      border: none;
      padding: 8px 12px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 12px;
      font-weight: 600;
      transition: all 0.3s ease;
    }
    
    .photo-btn:hover {
      background: #ff9de2;
      color: white;
      transform: scale(1.05);
    }
    
    .add-photo-btn {
      background: linear-gradient(135deg, #ff9de2 0%, #ff6bc9 100%);
      color: white;
      border: 2px dashed white;
      border-radius: 15px;
      padding: 40px 20px;
      cursor: pointer;
      font-size: 16px;
      font-weight: 600;
      text-align: center;
      transition: all 0.3s ease;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 10px;
      aspect-ratio: 1;
    }
    
    .add-photo-btn:hover {
      background: linear-gradient(135deg, #ff6bc9 0%, #d946aa 100%);
      transform: scale(1.02);
    }
    
    .profile-edit-btn {
      position: absolute;
      bottom: 5px;
      right: 5px;
      background: white;
      color: #d946aa;
      border: none;
      width: 40px;
      height: 40px;
      border-radius: 50%;
      cursor: pointer;
      font-size: 18px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 3px 10px rgba(217, 70, 170, 0.4);
      transition: all 0.3s ease;
    }
    
    .profile-edit-btn:hover {
      background: #ff9de2;
      color: white;
      transform: scale(1.1);
    }
    
    .profile-image.has-photo img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: 50%;
    }
    
    .profile-image.has-photo {
      font-size: 0;
    }
    
    .hidden-input {
      display: none;
    }
    
    .save-indicator {
      position: fixed;
      top: 20px;
      right: 20px;
      background: linear-gradient(135deg, #10b981 0%, #059669 100%);
      color: white;
      padding: 12px 24px;
      border-radius: 25px;
      font-size: 14px;
      font-weight: 600;
      box-shadow: 0 4px 15px rgba(16, 185, 129, 0.4);
      z-index: 10001;
      display: none;
      align-items: center;
      gap: 8px;
      animation: slideIn 0.3s ease;
    }
    
    .save-indicator.show {
      display: flex;
    }
    
    .save-indicator.saving {
      background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
    }
    
    @keyframes slideIn {
      from {
        transform: translateX(400px);
        opacity: 0;
      }
      to {
        transform: translateX(0);
        opacity: 1;
      }
    }
    
    .export-panel {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: linear-gradient(135deg, #ffffff 0%, #fff5fc 100%);
      border: 3px solid #ff9de2;
      border-radius: 20px;
      padding: 20px;
      box-shadow: 0 8px 30px rgba(255, 105, 180, 0.4);
      z-index: 10001;
      min-width: 250px;
    }
    
    .export-title {
      font-size: 16px;
      font-weight: bold;
      color: #d946aa;
      margin-bottom: 15px;
      text-align: center;
    }
    
    .export-btn {
      width: 100%;
      background: linear-gradient(135deg, #ff9de2 0%, #ff6bc9 100%);
      color: white;
      border: none;
      padding: 12px 20px;
      border-radius: 12px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      margin-bottom: 10px;
      transition: all 0.3s ease;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
    }
    
    .export-btn:hover {
      background: linear-gradient(135deg, #ff6bc9 0%, #d946aa 100%);
      transform: translateY(-2px);
      box-shadow: 0 4px 15px rgba(255, 105, 180, 0.4);
    }
    
    .export-btn:active {
      transform: translateY(0);
    }
    
    .export-info {
      font-size: 11px;
      color: #9e2d6e;
      text-align: center;
      margin-top: 10px;
      line-height: 1.4;
    }
    
    @media (max-width: 768px) {
      .container {
        padding: 15px;
      }
      
      .header {
        padding: 35px 25px;
      }
      
      .teacher-name {
        font-size: 26px;
      }
      
      .section-grid {
        grid-template-columns: 1fr;
      }
      
      .modal-content {
        padding: 30px 20px;
        margin: 20px auto;
      }
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
  <script src="https://cdn.tailwindcss.com" type="text/javascript"></script>
 <style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.container{width:100%}@media (min-width: 640px){.container{max-width:640px}}@media (min-width: 768px){.container{max-width:768px}}@media (min-width: 1024px){.container{max-width:1024px}}@media (min-width: 1280px){.container{max-width:1280px}}@media (min-width: 1536px){.container{max-width:1536px}}</style></head>
 <body style="background: linear-gradient(135deg, rgb(243, 232, 255) 0%, rgb(192, 132, 252) 100%);"><!-- Butterflies -->
  <div class="butterfly">
   🦋
  </div>
  <div class="butterfly">
   🦋
  </div>
  <div class="butterfly">
   🦋
  </div>
  <div class="butterfly">
   🦋
  </div>
  <div class="butterfly">
   🦋
  </div>
  <div class="butterfly">
   🦋
  </div>
  <div class="butterfly">
   🦋
  </div>
  <div class="butterfly">
   🦋
  </div>
  <div class="butterfly">
   🦋
  </div>
  <div class="butterfly">
   🦋
  </div>
  <div class="butterfly">
   🦋
  </div>
  <div class="butterfly">
   🦋
  </div>
  <div class="butterfly">
   🦋
  </div>
  <div class="butterfly">
   🦋
  </div>
  <div class="butterfly">
   🦋
  </div><!-- Falling Flowers -->
  <div class="flower">
   🌸
  </div>
  <div class="flower">
   🌺
  </div>
  <div class="flower">
   🌼
  </div>
  <div class="flower">
   🌻
  </div>
  <div class="flower">
   🌷
  </div>
  <div class="flower">
   🌸
  </div>
  <div class="flower">
   🌺
  </div>
  <div class="flower">
   🌼
  </div>
  <div class="flower">
   🌻
  </div>
  <div class="flower">
   🌷
  </div>
  <div class="flower">
   🌸
  </div>
  <div class="flower">
   🌺
  </div>
  <div class="flower">
   🌼
  </div>
  <div class="flower">
   🌻
  </div>
  <div class="flower">
   🌷
  </div>
  <div class="flower">
   🌸
  </div>
  <div class="flower">
   🌺
  </div>
  <div class="flower">
   🌼
  </div>
  <div class="flower">
   🌻
  </div>
  <div class="flower">
   🌷
  </div><!-- White Sparkles - LEBIH BANYAK DAN LEBIH BESAR (85 sparkles!) -->
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   ��
  </div>
  <div class="sparkle">
   ����
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   ⭐
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   ��
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   💫
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   🌟
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="sparkle">
   ✨
  </div>
  <div class="container">
   <header role="banner">
    <div class="header" style="background: linear-gradient(135deg, rgb(255, 255, 255) 0%, rgb(255, 240, 249) 100%); border-color: rgb(192, 132, 252);">
     <div class="profile-image has-photo" id="profileImage" style="background: linear-gradient(135deg, rgb(192, 132, 252) 0%, rgb(168, 85, 247) 100%); border-color: rgb(192, 132, 252);">
            <img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/4gHYSUNDX1BST0ZJTEUAAQEAAAHIAAAAAAQwAABtbnRyUkdCIFhZWiAH4AABAAEAAAAAAABhY3NwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAA9tYAAQAAAADTLQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAlkZXNjAAAA8AAAACRyWFlaAAABFAAAABRnWFlaAAABKAAAABRiWFlaAAABPAAAABR3dHB0AAABUAAAABRyVFJDAAABZAAAAChnVFJDAAABZAAAAChiVFJDAAABZAAAAChjcHJ0AAABjAAAADxtbHVjAAAAAAAAAAEAAAAMZW5VUwAAAAgAAAAcAHMAUgBHAEJYWVogAAAAAAAAb6IAADj1AAADkFhZWiAAAAAAAABimQAAt4UAABjaWFlaIAAAAAAAACSgAAAPhAAAts9YWVogAAAAAAAA9tYAAQAAAADTLXBhcmEAAAAAAAQAAAACZmYAAPKnAAANWQAAE9AAAApbAAAAAAAAAABtbHVjAAAAAAAAAAEAAAAMZW5VUwAAACAAAAAcAEcAbwBvAGcAbABlACAASQBuAGMALgAgADIAMAAxADb/2wBDAAYEBQYFBAYGBQYHBwYIChAKCgkJChQODwwQFxQYGBcUFhYaHSUfGhsjHBYWICwgIyYnKSopGR8tMC0oMCUoKSj/2wBDAQcHBwoIChMKChMoGhYaKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCj/wAARCAIVAZADASIAAhEBAxEB/8QAHQABAAEFAQEBAAAAAAAAAAAAAAcDBAUGCAIBCf/EAEwQAAEDAwIDBQUGAwMJBwQDAAEAAgMEBRESIQYxQQcTIlFhCDJxgZEUI0KhscFS0fAVYuEWJDM0U3JzkvElN0NjgqKyNXXC0oOTs//EABkBAQADAQEAAAAAAAAAAAAAAAABAgMEBf/EADERAQACAgEDBAAFAwMFAQAAAAABAgMRBBIhMRMiQVEyYXGB8DOxwQUUQiMkkdHh8f/aAAwDAQACEQMRAD8A5UREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAXQnYT7P0/FdPTcQcX95SWOTLoKQeGWqbjZxP4GZ5dSBtgEE432aeyP/Le8f23foHjh2hfsx7PDWSfwA/wjYu5+XXI7elkjp4HPkc2OJg3J2ACDVaPsz4Ho6FlJDwjYjA1ob95QxyOdjkXOcC5x9SSVE/aH7MNgvDzVcIVbrFUBpzTPa6aCQ745nUzJ5nJG2zVss3bhZTxa60wau6DhG2d2ND3dQCpMtd9o7g0aXhjz+FxG6nXymYmsbmH5x8ccFX7gi8SW7iKgkppAfu5QMxTN6OY/kR+Y6gHZa4v1A4lsFq4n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" alt="Foto Profil">
            <button class="profile-edit-btn" onclick="editProfilePhoto()" title="Edit Foto Profil">📷</button>
          </div><input type="file" id="profilePhotoInput" class="hidden-input" accept="image/*" onchange="handleProfilePhotoUpload(event)">
     <h1 class="teacher-name" id="teacherName" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 36px; color: rgb(147, 51, 234);">Ardian Olivia Dita Kusum, S.Pd.</h1>
     <p class="teacher-title" id="teacherTitle" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 20px; color: rgb(168, 85, 247);">Guru Bahasa Inggris (2016-Sekarang)</p>
     <p class="school-name" id="schoolName" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 18px; color: rgb(147, 51, 234);">SMK Negeri 1 Jiwan - Kabupaten Madiun</p>
     <p class="bio" id="bioText" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 15px;">Lahir pada 04 Februari 1990, anak ke 2 dari 3 bersaudara, memiliki 2 putra. Pendidik profesional yang berdedikasi dalam menciptakan pembelajaran Bahasa Inggris yang inovatif dan bermakna.</p>
    </div>
   </header>
   <main role="main">
    <div class="welcome-banner" id="welcomeMessage" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 22px; color: rgb(147, 51, 234); background: linear-gradient(135deg, rgb(255, 255, 255) 0%, rgb(255, 245, 252) 100%); border-color: rgb(192, 132, 252);">✨ Selamat Datang di Portofolio Digital Saya - Berbagi Inspirasi Pembelajaran ✨</div>
    <div class="section-grid">
     <div class="portfolio-card" onclick="openModal(1)" style="background: linear-gradient(135deg, rgb(255, 255, 255) 0%, rgb(255, 249, 253) 100%); border-color: rgb(192, 132, 252);">
      <div class="card-badge" style="background: linear-gradient(135deg, rgb(168, 85, 247) 0%, rgb(192, 132, 252) 100%);">
       BAGIAN 1
      </div>
      <div class="card-icon">
       👤
      </div>
      <div class="card-title" id="cardTitle1" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 22px; color: rgb(147, 51, 234);">Profil Pendidik</div>
      <div class="card-description" id="cardDesc1" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 15px;">Informasi lengkap tentang latar belakang pendidikan, pengalaman mengajar, dan kompetensi profesional sebagai guru Bahasa Inggris</div>
     </div>
     <div class="portfolio-card" onclick="openModal(2)" style="background: linear-gradient(135deg, rgb(255, 255, 255) 0%, rgb(255, 249, 253) 100%); border-color: rgb(192, 132, 252);">
      <div class="card-badge" style="background: linear-gradient(135deg, rgb(168, 85, 247) 0%, rgb(192, 132, 252) 100%);">
       BAGIAN 2
      </div>
      <div class="card-icon">
       ��
      </div>
      <div class="card-title" id="cardTitle2" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 22px; color: rgb(147, 51, 234);">Pengembangan Diri</div>
      <div class="card-description" id="cardDesc2" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 15px;">Kegiatan pelatihan, workshop, seminar, dan sertifikasi untuk meningkatkan kompetensi profesional sebagai pendidik</div>
     </div>
     <div class="portfolio-card" onclick="openModal(3)" style="background: linear-gradient(135deg, rgb(255, 255, 255) 0%, rgb(255, 249, 253) 100%); border-color: rgb(192, 132, 252);">
      <div class="card-badge" style="background: linear-gradient(135deg, rgb(168, 85, 247) 0%, rgb(192, 132, 252) 100%);">
       BAGIAN 3
      </div>
      <div class="card-icon">
       🤝
      </div>
      <div class="card-title" id="cardTitle3" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 22px; color: rgb(147, 51, 234);">Pendampingan Rekan Sejawat</div>
      <div class="card-description" id="cardDesc3" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 15px;">Program mentoring, coaching, dan kolaborasi dengan sesama guru untuk berbagi pengalaman dan praktik baik</div>
     </div>
     <div class="portfolio-card" onclick="openModal(4)" style="background: linear-gradient(135deg, rgb(255, 255, 255) 0%, rgb(255, 249, 253) 100%); border-color: rgb(192, 132, 252);">
      <div class="card-badge" style="background: linear-gradient(135deg, rgb(168, 85, 247) 0%, rgb(192, 132, 252) 100%);">
       BAGIAN 4
      </div>
      <div class="card-icon">
       🏢
      </div>
      <div class="card-title" id="cardTitle4" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 22px; color: rgb(147, 51, 234);">Organisasi Profesi</div>
      <div class="card-description" id="cardDesc4" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 15px;">Menjadi Anggota MGMP Bahasa Inggris dan kontribusi aktif dalam komunitas pendidik profesional</div>
     </div>
     <div class="portfolio-card" onclick="openModal(5)" style="background: linear-gradient(135deg, rgb(255, 255, 255) 0%, rgb(255, 249, 253) 100%); border-color: rgb(192, 132, 252);">
      <div class="card-badge" style="background: linear-gradient(135deg, rgb(168, 85, 247) 0%, rgb(192, 132, 252) 100%);">
       BAGIAN 5
      </div>
      <div class="card-icon">
       💡
      </div>
      <div class="card-title" id="cardTitle5" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 22px; color: rgb(147, 51, 234);">Karya Inovasi</div>
      <div class="card-description" id="cardDesc5" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 15px;">Kumpulan karya inovasi dan implementasi pembelajaran berbasis teknologi untuk meningkatkan kualitas pembelajaran</div>
     </div>
     <div class="portfolio-card" onclick="openModal(6)" style="background: linear-gradient(135deg, rgb(255, 255, 255) 0%, rgb(255, 249, 253) 100%); border-color: rgb(192, 132, 252);">
      <div class="card-badge" style="background: linear-gradient(135deg, rgb(168, 85, 247) 0%, rgb(192, 132, 252) 100%);">
       BAGIAN 6
      </div>
      <div class="card-icon">
       🏆
      </div>
      <div class="card-title" id="cardTitle6" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 22px; color: rgb(147, 51, 234);">Prestasi &amp; Penghargaan</div>
      <div class="card-description" id="cardDesc6" style="font-family: &quot;Segoe UI&quot;, Tahoma, Geneva, Verdana, sans-serif; font-size: 15px;">Dokumentasi penghargaan, sertifikat, prestasi dalam kompetisi, dan pengakuan atas kontribusi dalam dunia pendidikan</div>
     </div>
    </div>
   </main>
   <footer role="contentinfo">
    <div class="footer">
     © 2024 Portofolio Digital - Berbagi Inspirasi untuk Pendidikan Indonesia 🌸
    </div>
   </footer>
  </div><!-- Modal Template -->
  <div id="modalContent" class="modal">
   <div class="modal-content"><span class="modal-close" onclick="closeModal()">×</span>
    <div class="modal-header" id="modalTitle">
     Judul Modal
    </div>
    <div class="modal-body" id="modalBody">
     Konten modal akan muncul di sini
    </div>
    <div class="photo-gallery" id="photoGallery"></div>
   </div>
  </div><input type="file" id="photoInput" class="hidden-input" accept="image/*" onchange="handlePhotoUpload(event)"> <input type="file" id="editPhotoInput" class="hidden-input" accept="image/*" onchange="handlePhotoEdit(event)"> <!-- Save Indicator -->
  <div id="saveIndicator" class="save-indicator show saving"><span id="saveIcon">⏳</span> <span id="saveText">Menyimpan...</span>
  </div><!-- Export Panel -->
  <div class="export-panel">
   <div class="export-title">
    📤 Publikasi Web
   </div><button class="export-btn" onclick="downloadHTML()"> 💾 Download HTML </button> <button class="export-btn" onclick="copyToClipboard()"> 📋 Salin Kode HTML </button>
   <div class="export-info">
    💡 Semua perubahan tersimpan otomatis. Download atau salin kode untuk publikasi web Anda.
   </div>
  </div>
  <script>
    let photos = {};
    let currentCard = null;
    let editingPhotoId = null;
    let profilePhotoData = null;
    let saveTimeout = null;
    
    // Load saved data from localStorage
    function loadSavedData() {
      try {
        const savedPhotos = localStorage.getItem('portfolio_photos');
        const savedProfile = localStorage.getItem('portfolio_profile_photo');
        
        if (savedPhotos) {
          photos = JSON.parse(savedPhotos);
        }
        
        if (savedProfile) {
          profilePhotoData = savedProfile;
          const profileImage = document.getElementById('profileImage');
          profileImage.innerHTML = `
            <img src="${savedProfile}" alt="Foto Profil">
            <button class="profile-edit-btn" onclick="editProfilePhoto()" title="Edit Foto Profil">📷</button>
          `;
          profileImage.classList.add('has-photo');
        }
      } catch (e) {
        // Silently handle errors
      }
    }
    
    // Compress image to reduce size
    function compressImage(dataUrl, maxWidth = 800, quality = 0.7) {
      return new Promise((resolve) => {
        const img = new Image();
        img.onload = function() {
          const canvas = document.createElement('canvas');
          let width = img.width;
          let height = img.height;
          
          // Calculate new dimensions
          if (width > maxWidth) {
            height = (height * maxWidth) / width;
            width = maxWidth;
          }
          
          canvas.width = width;
          canvas.height = height;
          
          const ctx = canvas.getContext('2d');
          ctx.drawImage(img, 0, 0, width, height);
          
          // Convert to JPEG with compression
          const compressed = canvas.toDataURL('image/jpeg', quality);
          resolve(compressed);
        };
        img.src = dataUrl;
      });
    }
    
    // Save data to localStorage with compression
    async function saveData() {
      try {
        // Save photos
        const photosToSave = {};
        for (const [cardNumber, cardPhotos] of Object.entries(photos)) {
          photosToSave[cardNumber] = cardPhotos;
        }
        
        localStorage.setItem('portfolio_photos', JSON.stringify(photosToSave));
        
        // Save profile photo
        if (profilePhotoData) {
          localStorage.setItem('portfolio_profile_photo', profilePhotoData);
        }
        
        showSaveIndicator('saved');
        return true;
      } catch (e) {
        // Check if quota exceeded
        if (e.name === 'QuotaExceededError') {
          showSaveIndicator('error');
          showQuotaError();
        } else {
          showSaveIndicator('error');
        }
        return false;
      }
    }
    
    // Show quota error message
    function showQuotaError() {
      const indicator = document.getElementById('saveIndicator');
      const icon = document.getElementById('saveIcon');
      const text = document.getElementById('saveText');
      
      indicator.classList.remove('saving');
      indicator.classList.add('show');
      icon.textContent = '⚠️';
      text.textContent = 'Foto terlalu besar!';
      
      setTimeout(() => {
        indicator.classList.remove('show');
      }, 4000);
    }
    
    // Auto-save with debounce
    async function autoSave() {
      showSaveIndicator('saving');
      clearTimeout(saveTimeout);
      saveTimeout = setTimeout(async () => {
        await saveData();
      }, 1000);
    }
    
    // Show save indicator
    function showSaveIndicator(status) {
      const indicator = document.getElementById('saveIndicator');
      const icon = document.getElementById('saveIcon');
      const text = document.getElementById('saveText');
      
      indicator.classList.remove('saving');
      indicator.classList.add('show');
      
      if (status === 'saving') {
        indicator.classList.add('saving');
        icon.textContent = '⏳';
        text.textContent = 'Menyimpan...';
      } else if (status === 'saved') {
        icon.textContent = '✓';
        text.textContent = 'Tersimpan Otomatis';
        setTimeout(() => {
          indicator.classList.remove('show');
        }, 2000);
      } else if (status === 'error') {
        icon.textContent = '⚠️';
        text.textContent = 'Gagal Menyimpan';
        setTimeout(() => {
          indicator.classList.remove('show');
        }, 3000);
      }
    }
    
    // Generate complete HTML for export
    function generateCompleteHTML() {
      const config = window.elementSdk ? window.elementSdk.config : defaultConfig;
      
      // Get current page HTML structure
      const htmlContent = document.documentElement.outerHTML;
      
      // Create a temporary container to manipulate HTML
      const tempDiv = document.createElement('div');
      tempDiv.innerHTML = htmlContent;
      
      return htmlContent;
    }
    
    // Download HTML file
    function downloadHTML() {
      showSaveIndicator('saving');
      
      setTimeout(() => {
        const htmlContent = generateCompleteHTML();
        const blob = new Blob([htmlContent], { type: 'text/html' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'portofolio-digital.html';
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        
        showSaveIndicator('saved');
      }, 500);
    }
    
    // Copy HTML to clipboard
    function copyToClipboard() {
      showSaveIndicator('saving');
      
      setTimeout(() => {
        const htmlContent = generateCompleteHTML();
        
        // Use modern clipboard API
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(htmlContent).then(() => {
            const indicator = document.getElementById('saveIndicator');
            const icon = document.getElementById('saveIcon');
            const text = document.getElementById('saveText');
            
            indicator.classList.remove('saving');
            indicator.classList.add('show');
            icon.textContent = '📋';
            text.textContent = 'Kode Tersalin!';
            
            setTimeout(() => {
              indicator.classList.remove('show');
            }, 2000);
          }).catch(() => {
            // Fallback method
            fallbackCopy(htmlContent);
          });
        } else {
          // Fallback for older browsers
          fallbackCopy(htmlContent);
        }
      }, 500);
    }
    
    // Fallback copy method
    function fallbackCopy(text) {
      const textarea = document.createElement('textarea');
      textarea.value = text;
      textarea.style.position = 'fixed';
      textarea.style.opacity = '0';
      document.body.appendChild(textarea);
      textarea.select();
      
      try {
        document.execCommand('copy');
        const indicator = document.getElementById('saveIndicator');
        const icon = document.getElementById('saveIcon');
        const textEl = document.getElementById('saveText');
        
        indicator.classList.remove('saving');
        indicator.classList.add('show');
        icon.textContent = '📋';
        textEl.textContent = 'Kode Tersalin!';
        
        setTimeout(() => {
          indicator.classList.remove('show');
        }, 2000);
      } catch (e) {
        showSaveIndicator('error');
      }
      
      document.body.removeChild(textarea);
    }
    
    // Load saved data on page load
    window.addEventListener('DOMContentLoaded', () => {
      loadSavedData();
    });
    
    const defaultConfig = {
      teacher_name: "Ardian Olivia Dita Kusum, S.Pd.",
      teacher_title: "Guru Bahasa Inggris (2016-Sekarang)",
      school_name: "SMK Negeri 1 Jiwan - Kabupaten Madiun",
      bio_text: "Lahir pada 04 Februari 1990, anak ke 2 dari 3 bersaudara, memiliki 2 putra. Pendidik profesional yang berdedikasi dalam menciptakan pembelajaran Bahasa Inggris yang inovatif dan bermakna.",
      welcome_message: "✨ Selamat Datang di Portofolio Digital Saya - Berbagi Inspirasi Pembelajaran ✨",
      
      card1_title: "Profil Pendidik",
      card1_desc: "Informasi lengkap tentang latar belakang pendidikan, pengalaman mengajar, dan kompetensi profesional sebagai guru Bahasa Inggris",
      card1_content: "IDENTITAS\nNama: Ardian Olivia Dita Kusum, S.Pd.\nMata Pelajaran: Bahasa Inggris\nJenjang: SMK (Sekolah Menengah Kejuruan)\nInstitusi: SMK Negeri 1 Jiwan - Kabupaten Madiun\nTahun Mengajar: 2016 - Sekarang\n\nDATA PRIBADI\nTempat/Tanggal Lahir: 04 Februari 1990\nAnak ke: 2 dari 3 bersaudara\nStatus Keluarga: Memiliki 2 putra\n\nLATAR BELAKANG PENDIDIKAN\nS1 Pendidikan Bahasa Inggris\nIKIP PGRI MADIUN (2008)\nIPK: 3.11\n\nPendidikan Profesi Guru\nWIMA SURABAYA\n\nPENGALAMAN MENGAJAR\n2016 - Sekarang: Guru Bahasa Inggris SMK Negeri 1 Jiwan\n• Mengampu kelas X, XI, dan XII semua jurusan\n• Koordinator English Club\n• Pembina ekstrakurikuler Speaking & Debating\n\nKOMPETENSI & KEAHLIAN\n• Pengembangan Media Pembelajaran Digital\n• English for Specific Purposes (ESP) untuk SMK\n• Project-Based Learning & STEAM Education\n• Integrasi Teknologi dalam Pembelajaran\n• Desain Instruksional & Pengembangan Kurikulum",
      
      card2_title: "Pengembangan Diri",
      card2_desc: "Kegiatan pelatihan, workshop, seminar, dan sertifikasi untuk meningkatkan kompetensi profesional sebagai pendidik",
      card2_content: "PELATIHAN NASIONAL (2024)\nWorkshop Kurikulum Merdeka untuk SMK\nKemendikbudristek - 40 Jam Pelajaran (Februari 2024)\nMateri: Implementasi Kurikulum Merdeka, Penyusunan CP dan ATP, Asesmen Autentik\n\nSERTIFIKASI PROFESIONAL (2023)\nGoogle Certified Educator Level 1\nGoogle for Education (Agustus 2023)\nFokus: Google Workspace for Education, Google Classroom, Google Meet\n\nSEMINAR INTERNASIONAL (2023)\nInternational Conference on English Language Teaching\nOnline - TESOL Indonesia, Juni 2023\nTopik: Technology Integration in EFL Teaching, Digital Assessment Tools\n\nPELATIHAN MANDIRI (2024)\nPlatform Merdeka Mengajar\n15+ Modul Pelatihan Mandiri (Total: 120 JP)\nTopik: Asesmen, Coaching untuk Pembelajaran, Literasi Digital",
      
      card3_title: "Pendampingan Rekan Sejawat",
      card3_desc: "Program mentoring, coaching, dan kolaborasi dengan sesama guru untuk berbagi pengalaman dan praktik baik",
      card3_content: "PROGRAM MENTORING GURU MUDA (2024)\nMentor untuk 4 Guru Bahasa Inggris Pemula\nDurasi: Januari - Juni 2024 (6 bulan)\nFokus: Manajemen kelas, penyusunan RPP Kurikulum Merdeka, teknik mengajar speaking & listening\nOutput: 100% mentee berhasil mengimplementasikan pembelajaran interaktif\n\nKOMUNITAS BELAJAR GURU (KBG)\nFasilitator KBG Bahasa Inggris SMK Kabupaten Madiun\nPertemuan rutin 2 minggu sekali (2023-sekarang)\nAktivitas: Sharing best practices, lesson study, peer observation\nAnggota: 10 guru Bahasa Inggris dari 5 SMK berbeda\n\nLESSON STUDY\nKoordinator Lesson Study Bahasa Inggris\n12 siklus lesson study per tahun (Plan-Do-See)\nHasil: Peningkatan kualitas pembelajaran dan sharing metode efektif",
      
      card4_title: "Organisasi Profesi",
      card4_desc: "Menjadi Anggota MGMP Bahasa Inggris dan kontribusi aktif dalam komunitas pendidik profesional",
      card4_content: "MGMP BAHASA INGGRIS SMK KABUPATEN MADIUN\nMenjadi Anggota MGMP Bahasa Inggris (2016-Sekarang)\n• Aktif dalam pertemuan rutin bulanan\n• Berpartisipasi dalam penyusunan soal bersama untuk PTS dan PAS\n• Mengikuti workshop dan pelatihan yang diselenggarakan MGMP\n• Berbagi best practices dan media pembelajaran dengan anggota lain\n• Kolaborasi dalam menyusun RPP dan modul ajar Kurikulum Merdeka\n\nIKATAN GURU INDONESIA (IGI)\nAnggota Aktif (2021-Sekarang)\n• Peserta webinar dan workshop IGI secara rutin\n• Kontributor komunitas online IGI\n• Berbagi materi pembelajaran dan ide inovatif di forum IGI\n\nKOMUNITAS ENGLISH TEACHERS INDONESIA\nMember Aktif (2020-Sekarang)\n• Berbagi ide dan strategi mengajar di grup online\n• Networking dengan guru Bahasa Inggris dari seluruh Indonesia",
      
      card5_title: "Karya Inovasi",
      card5_desc: "Kumpulan karya inovasi dan implementasi pembelajaran berbasis teknologi untuk meningkatkan kualitas pembelajaran",
      card5_content: "ENGLISH INTERACTIVE WEBSITE\nPlatform: Google Sites + Embedded Tools\nWebsite pembelajaran interaktif dengan video, quiz, games, dan worksheet digital\nFitur: Video lessons, Liveworksheets, Quizizz embedded, Discussion forum\nImpact: Meningkatkan engagement siswa 80%, akses 24/7\n\nAR VOCABULARY LEARNING\nPlatform: Assemblr EDU & HP Reveal\nPembelajaran vocabulary menggunakan Augmented Reality\nTopik: Job & Occupation, Hotel Facilities, Restaurant Equipment\nAchievement: Juara 2 Lomba Inovasi Pembelajaran Tingkat Provinsi 2023\n\nDIGITAL STORYTELLING PROJECT\nPlatform: Canva + Flipgrid + Book Creator\nSiswa membuat cerita digital dalam Bahasa Inggris\nBenefit: Meningkatkan kreativitas, confidence dalam speaking\n\nPODCAST \"ENGLISH@WORK\"\nPlatform: Spotify + Anchor\nPodcast pembelajaran tentang komunikasi Bahasa Inggris di dunia kerja\nStats: 20 episodes | 1.200+ plays | 200+ subscribers",
      
      card6_title: "Prestasi & Penghargaan",
      card6_desc: "Dokumentasi penghargaan, sertifikat, prestasi dalam kompetisi, dan pengakuan atas kontribusi dalam dunia pendidikan",
      card6_content: "PENGHARGAAN GURU\n• Guru Inspiratif Tingkat Kabupaten Madiun (2024) - Dinas Pendidikan Kabupaten Madiun\n• Juara 2 Lomba Best Practice Pembelajaran Bahasa Inggris (2023) - Kemendikbud Ristek\n• Juara 1 Lomba Inovasi Media Pembelajaran Digital (2023) - SEAMEO\n• Guru Berprestasi Tingkat Sekolah (2022, 2023, 2024) - SMK Negeri 1 Jiwan\n\nPUBLIKASI & PRESENTASI\n• Speaker di Seminar Nasional Pendidikan (2024) - Tema: Digital Transformation in Vocational English Teaching\n• Artikel Jurnal Pendidikan (2023) - Implementing AR Technology for Vocabulary Learning in SMK\n• Narasumber Workshop Guru (2023) - Diklat Membuat Media Pembelajaran Interaktif untuk 80+ guru\n\nPRESTASI SISWA BIMBINGAN\n• Juara 1 English Speech Contest Tingkat Provinsi (2024)\n• Juara 2 English Debate Competition Tingkat Nasional (2023)\n• 100% Kelulusan Ujian Kompetensi Bahasa Inggris (2022-2024)",
      
      background_color: "#f3e8ff",
      card_color: "#ffffff",
      text_color: "#9333ea",
      accent_color: "#a855f7",
      button_color: "#c084fc",
      font_family: "Segoe UI",
      font_size: 16
    };

    function openModal(cardNumber) {
      currentCard = cardNumber;
      const modal = document.getElementById('modalContent');
      const modalTitle = document.getElementById('modalTitle');
      const modalBody = document.getElementById('modalBody');
      
      const config = window.elementSdk ? window.elementSdk.config : defaultConfig;
      
      const titleKey = `card${cardNumber}_title`;
      const contentKey = `card${cardNumber}_content`;
      
      modalTitle.textContent = config[titleKey] || defaultConfig[titleKey];
      modalBody.textContent = config[contentKey] || defaultConfig[contentKey];
      
      renderPhotoGallery(cardNumber);
      
      modal.style.display = 'block';
      document.body.style.overflow = 'hidden';
    }

    function closeModal() {
      const modal = document.getElementById('modalContent');
      modal.style.display = 'none';
      document.body.style.overflow = 'auto';
      currentCard = null;
    }
    
    function renderPhotoGallery(cardNumber) {
      const gallery = document.getElementById('photoGallery');
      gallery.innerHTML = '';
      
      const cardPhotos = photos[cardNumber] || [];
      
      cardPhotos.forEach((photo, index) => {
        const photoItem = document.createElement('div');
        photoItem.className = 'photo-item';
        photoItem.innerHTML = `
          <img src="${photo.data}" alt="Foto ${index + 1}">
          <div class="photo-controls">
            <button class="photo-btn" onclick="editPhoto(${cardNumber}, ${index})">✏️ Edit</button>
            <button class="photo-btn" onclick="deletePhoto(${cardNumber}, ${index})">🗑️ Hapus</button>
          </div>
        `;
        gallery.appendChild(photoItem);
      });
      
      const addBtn = document.createElement('div');
      addBtn.className = 'add-photo-btn';
      addBtn.innerHTML = '📷<br>Tambah Foto';
      addBtn.onclick = () => addPhoto();
      gallery.appendChild(addBtn);
    }
    
    function addPhoto() {
      document.getElementById('photoInput').click();
    }
    
    async function handlePhotoUpload(event) {
      const file = event.target.files[0];
      if (!file) return;
      
      showSaveIndicator('saving');
      
      const reader = new FileReader();
      reader.onload = async function(e) {
        try {
          // Compress image
          const compressed = await compressImage(e.target.result, 800, 0.7);
          
          if (!photos[currentCard]) {
            photos[currentCard] = [];
          }
          photos[currentCard].push({
            data: compressed,
            name: file.name
          });
          renderPhotoGallery(currentCard);
          await autoSave();
        } catch (err) {
          showSaveIndicator('error');
        }
      };
      reader.readAsDataURL(file);
      event.target.value = '';
    }
    
    function editPhoto(cardNumber, photoIndex) {
      editingPhotoId = { card: cardNumber, index: photoIndex };
      document.getElementById('editPhotoInput').click();
    }
    
    async function handlePhotoEdit(event) {
      const file = event.target.files[0];
      if (!file || !editingPhotoId) return;
      
      showSaveIndicator('saving');
      
      const reader = new FileReader();
      reader.onload = async function(e) {
        try {
          // Compress image
          const compressed = await compressImage(e.target.result, 800, 0.7);
          
          photos[editingPhotoId.card][editingPhotoId.index] = {
            data: compressed,
            name: file.name
          };
          renderPhotoGallery(editingPhotoId.card);
          editingPhotoId = null;
          await autoSave();
        } catch (err) {
          showSaveIndicator('error');
        }
      };
      reader.readAsDataURL(file);
      event.target.value = '';
    }
    
    function deletePhoto(cardNumber, photoIndex) {
      photos[cardNumber].splice(photoIndex, 1);
      renderPhotoGallery(cardNumber);
      autoSave();
    }
    
    function editProfilePhoto() {
      document.getElementById('profilePhotoInput').click();
    }
    
    async function handleProfilePhotoUpload(event) {
      const file = event.target.files[0];
      if (!file) return;
      
      showSaveIndicator('saving');
      
      const reader = new FileReader();
      reader.onload = async function(e) {
        try {
          // Compress image
          const compressed = await compressImage(e.target.result, 400, 0.8);
          
          profilePhotoData = compressed;
          const profileImage = document.getElementById('profileImage');
          profileImage.innerHTML = `
            <img src="${compressed}" alt="Foto Profil">
            <button class="profile-edit-btn" onclick="editProfilePhoto()" title="Edit Foto Profil">📷</button>
          `;
          profileImage.classList.add('has-photo');
          await autoSave();
        } catch (err) {
          showSaveIndicator('error');
        }
      };
      reader.readAsDataURL(file);
      event.target.value = '';
    }

    window.onclick = function(event) {
      const modal = document.getElementById('modalContent');
      if (event.target === modal) {
        closeModal();
      }
    }

    async function onConfigChange(config) {
      const baseFontStack = 'Tahoma, Geneva, Verdana, sans-serif';
      const customFont = config.font_family || defaultConfig.font_family;
      const baseSize = config.font_size || defaultConfig.font_size;
      
      document.getElementById('teacherName').textContent = config.teacher_name || defaultConfig.teacher_name;
      document.getElementById('teacherTitle').textContent = config.teacher_title || defaultConfig.teacher_title;
      document.getElementById('schoolName').textContent = config.school_name || defaultConfig.school_name;
      document.getElementById('bioText').textContent = config.bio_text || defaultConfig.bio_text;
      document.getElementById('welcomeMessage').textContent = config.welcome_message || defaultConfig.welcome_message;
      
      for (let i = 1; i <= 6; i++) {
        document.getElementById(`cardTitle${i}`).textContent = config[`card${i}_title`] || defaultConfig[`card${i}_title`];
        document.getElementById(`cardDesc${i}`).textContent = config[`card${i}_desc`] || defaultConfig[`card${i}_desc`];
      }
      
      const bgGradient = `linear-gradient(135deg, ${config.background_color || defaultConfig.background_color} 0%, ${config.button_color || defaultConfig.button_color} 100%)`;
      document.body.style.background = bgGradient;
      
      document.getElementById('teacherName').style.fontFamily = `${customFont}, ${baseFontStack}`;
      document.getElementById('teacherName').style.fontSize = `${baseSize * 2.25}px`;
      document.getElementById('teacherName').style.color = config.text_color || defaultConfig.text_color;
      
      document.getElementById('teacherTitle').style.fontFamily = `${customFont}, ${baseFontStack}`;
      document.getElementById('teacherTitle').style.fontSize = `${baseSize * 1.25}px`;
      document.getElementById('teacherTitle').style.color = config.accent_color || defaultConfig.accent_color;
      
      document.getElementById('schoolName').style.fontFamily = `${customFont}, ${baseFontStack}`;
      document.getElementById('schoolName').style.fontSize = `${baseSize * 1.125}px`;
      document.getElementById('schoolName').style.color = config.text_color || defaultConfig.text_color;
      
      document.getElementById('bioText').style.fontFamily = `${customFont}, ${baseFontStack}`;
      document.getElementById('bioText').style.fontSize = `${baseSize * 0.9375}px`;
      
      document.getElementById('welcomeMessage').style.fontFamily = `${customFont}, ${baseFontStack}`;
      document.getElementById('welcomeMessage').style.fontSize = `${baseSize * 1.375}px`;
      document.getElementById('welcomeMessage').style.color = config.text_color || defaultConfig.text_color;
      
      const cards = document.querySelectorAll('.portfolio-card');
      cards.forEach(card => {
        card.style.background = `linear-gradient(135deg, ${config.card_color || defaultConfig.card_color} 0%, #fff9fd 100%)`;
        card.style.borderColor = config.button_color || defaultConfig.button_color;
      });
      
      const cardTitles = document.querySelectorAll('.card-title');
      cardTitles.forEach(title => {
        title.style.fontFamily = `${customFont}, ${baseFontStack}`;
        title.style.fontSize = `${baseSize * 1.375}px`;
        title.style.color = config.text_color || defaultConfig.text_color;
      });
      
      const cardDescriptions = document.querySelectorAll('.card-description');
      cardDescriptions.forEach(desc => {
        desc.style.fontFamily = `${customFont}, ${baseFontStack}`;
        desc.style.fontSize = `${baseSize * 0.9375}px`;
      });
      
      const badges = document.querySelectorAll('.card-badge');
      badges.forEach(badge => {
        badge.style.background = `linear-gradient(135deg, ${config.accent_color || defaultConfig.accent_color} 0%, ${config.button_color || defaultConfig.button_color} 100%)`;
      });
      
      const profileImage = document.querySelector('.profile-image');
      profileImage.style.background = `linear-gradient(135deg, ${config.button_color || defaultConfig.button_color} 0%, ${config.accent_color || defaultConfig.accent_color} 100%)`;
      profileImage.style.borderColor = config.button_color || defaultConfig.button_color;
      
      const header = document.querySelector('.header');
      header.style.background = `linear-gradient(135deg, ${config.card_color || defaultConfig.card_color} 0%, #fff0f9 100%)`;
      header.style.borderColor = config.button_color || defaultConfig.button_color;
      
      const welcomeBanner = document.querySelector('.welcome-banner');
      welcomeBanner.style.background = `linear-gradient(135deg, ${config.card_color || defaultConfig.card_color} 0%, #fff5fc 100%)`;
      welcomeBanner.style.borderColor = config.button_color || defaultConfig.button_color;
    }

    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange,
        mapToCapabilities: (config) => ({
          recolorables: [
            {
              get: () => config.background_color || defaultConfig.background_color,
              set: (value) => {
                config.background_color = value;
                window.elementSdk.setConfig({ background_color: value });
              }
            },
            {
              get: () => config.card_color || defaultConfig.card_color,
              set: (value) => {
                config.card_color = value;
                window.elementSdk.setConfig({ card_color: value });
              }
            },
            {
              get: () => config.text_color || defaultConfig.text_color,
              set: (value) => {
                config.text_color = value;
                window.elementSdk.setConfig({ text_color: value });
              }
            },
            {
              get: () => config.accent_color || defaultConfig.accent_color,
              set: (value) => {
                config.accent_color = value;
                window.elementSdk.setConfig({ accent_color: value });
              }
            },
            {
              get: () => config.button_color || defaultConfig.button_color,
              set: (value) => {
                config.button_color = value;
                window.elementSdk.setConfig({ button_color: value });
              }
            }
          ],
          borderables: [],
          fontEditable: {
            get: () => config.font_family || defaultConfig.font_family,
            set: (value) => {
              config.font_family = value;
              window.elementSdk.setConfig({ font_family: value });
            }
          },
          fontSizeable: {
            get: () => config.font_size || defaultConfig.font_size,
            set: (value) => {
              config.font_size = value;
              window.elementSdk.setConfig({ font_size: value });
            }
          }
        }),
        mapToEditPanelValues: (config) => new Map([
          ["teacher_name", config.teacher_name || defaultConfig.teacher_name],
          ["teacher_title", config.teacher_title || defaultConfig.teacher_title],
          ["school_name", config.school_name || defaultConfig.school_name],
          ["bio_text", config.bio_text || defaultConfig.bio_text],
          ["welcome_message", config.welcome_message || defaultConfig.welcome_message],
          ["card1_title", config.card1_title || defaultConfig.card1_title],
          ["card1_desc", config.card1_desc || defaultConfig.card1_desc],
          ["card1_content", config.card1_content || defaultConfig.card1_content],
          ["card2_title", config.card2_title || defaultConfig.card2_title],
          ["card2_desc", config.card2_desc || defaultConfig.card2_desc],
          ["card2_content", config.card2_content || defaultConfig.card2_content],
          ["card3_title", config.card3_title || defaultConfig.card3_title],
          ["card3_desc", config.card3_desc || defaultConfig.card3_desc],
          ["card3_content", config.card3_content || defaultConfig.card3_content],
          ["card4_title", config.card4_title || defaultConfig.card4_title],
          ["card4_desc", config.card4_desc || defaultConfig.card4_desc],
          ["card4_content", config.card4_content || defaultConfig.card4_content],
          ["card5_title", config.card5_title || defaultConfig.card5_title],
          ["card5_desc", config.card5_desc || defaultConfig.card5_desc],
          ["card5_content", config.card5_content || defaultConfig.card5_content],
          ["card6_title", config.card6_title || defaultConfig.card6_title],
          ["card6_desc", config.card6_desc || defaultConfig.card6_desc],
          ["card6_content", config.card6_content || defaultConfig.card6_content]
        ])
      });
    }
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9a1cf1f1474ba459',t:'MTc2MzY5NDExMy4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script><iframe height="1" width="1" style="position: absolute; top: 0px; left: 0px; border: none; visibility: hidden;"></iframe>
</body></html>

<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>식민지 역사는 오늘의 격차에 어떤 흔적을 남겼을까 | 프로젝트 &amp; 챗봇</title>
  <style>
    :root {
      --bg-page: #eef2f6;
      --bg-card: #ffffff;
      --primary: #1e3a8a;
      --primary-hover: #1d4ed8;
      --accent-soft: #eff6ff;
      --accent-border: #bfdbfe;
      --text-main: #0f172a;
      --text-sub: #475569;
      --border-light: #e2e8f0;
      --shadow-lg: 0 14px 36px rgba(15, 23, 42, 0.12);
      --shadow-sm: 0 4px 12px rgba(15, 23, 42, 0.06);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: "Pretendard", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans KR", sans-serif;
      background-color: var(--bg-page);
      color: var(--text-main);
      line-height: 1.6;
    }

    /* 상단 고정 네비게이션 바 */
    .top-nav {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(255, 255, 255, 0.94);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border-light);
      padding: 12px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .brand-title {
      font-size: 14px;
      font-weight: 700;
      color: var(--primary);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .nav-actions {
      display: flex;
      gap: 8px;
      flex-shrink: 0;
    }

    .nav-link {
      text-decoration: none;
      font-size: 13px;
      font-weight: 600;
      padding: 7px 14px;
      border-radius: 999px;
      border: 1px solid transparent;
      transition: all 0.2s ease;
    }

    .nav-link.secondary {
      background: #f1f5f9;
      color: var(--text-main);
      border-color: #cbd5e1;
    }

    .nav-link.secondary:hover {
      background: #e2e8f0;
    }

    .nav-link.primary {
      background: var(--primary);
      color: #ffffff;
    }

    .nav-link.primary:hover {
      background: var(--primary-hover);
    }

    /* 1. 표지(포스터) 섹션 */
    .cover-section {
      max-width: 920px;
      margin: 28px auto 0;
      padding: 0 16px;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    .poster-frame {
      width: 100%;
      background: var(--bg-card);
      border-radius: 18px;
      box-shadow: var(--shadow-lg);
      overflow: hidden;
      border: 1px solid var(--border-light);
    }

    .poster-frame svg,
    .poster-frame img {
      display: block;
      width: 100%;
      height: auto;
    }

    .hidden-el {
      display: none;
    }

    .scroll-cta {
      margin: 24px 0 36px;
      text-align: center;
    }

    .upload-row {
      margin-bottom: 12px;
    }

    .scroll-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--primary);
      color: #ffffff;
      text-decoration: none;
      font-size: 15px;
      font-weight: 700;
      padding: 14px 24px;
      border-radius: 999px;
      box-shadow: var(--shadow-sm);
      transition: transform 0.2s ease, background-color 0.2s ease;
    }

    .scroll-btn:hover {
      background: var(--primary-hover);
      transform: translateY(-2px);
    }

    .scroll-hint {
      margin-top: 8px;
      font-size: 13px;
      color: var(--text-sub);
    }

    /* 구분선 */
    .section-divider {
      max-width: 920px;
      margin: 0 auto 28px;
      padding: 0 16px;
      display: flex;
      align-items: center;
      gap: 14px;
      color: var(--text-sub);
      font-size: 13px;
      font-weight: 600;
    }

    .section-divider::before,
    .section-divider::after {
      content: "";
      flex: 1;
      height: 1px;
      background: #cbd5e1;
    }

    /* 2. 챗봇 섹션 */
    .chatbot-section {
      max-width: 780px;
      margin: 0 auto 64px;
      padding: 0 16px;
    }

    .chat-card {
      background: var(--bg-card);
      border-radius: 20px;
      box-shadow: var(--shadow-lg);
      border: 1px solid var(--border-light);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      min-height: 600px;
    }

    .chat-header {
      background: linear-gradient(135deg, #1e3a8a 0%, #1d4ed8 100%);
      color: #ffffff;
      padding: 20px 24px;
    }

    .chat-header h2 {
      font-size: 18px;
      font-weight: 700;
      margin-bottom: 4px;
    }

    .chat-header p {
      font-size: 13px;
      opacity: 0.92;
    }

    .chat-messages {
      flex: 1;
      padding: 22px;
      background: #f8fafc;
      display: flex;
      flex-direction: column;
      gap: 14px;
      max-height: 440px;
      overflow-y: auto;
    }

    .message {
      max-width: 86%;
      padding: 13px 16px;
      border-radius: 16px;
      font-size: 14.5px;
      line-height: 1.62;
      word-break: keep-all;
      box-shadow: 0 1px 3px rgba(15, 23, 42, 0.05);
    }

    .message.bot {
      align-self: flex-start;
      background: #ffffff;
      color: var(--text-main);
      border: 1px solid var(--border-light);
      border-bottom-left-radius: 4px;
    }

    .message.user {
      align-self: flex-end;
      background: var(--primary);
      color: #ffffff;
      border-bottom-right-radius: 4px;
    }

    .message ul {
      margin: 8px 0 8px 18px;
    }

    .message li {
      margin-bottom: 4px;
    }

    .message code {
      background: #f1f5f9;
      padding: 2px 6px;
      border-radius: 4px;
      font-size: 13px;
      color: #1e3a8a;
    }

    .followup-box {
      margin-top: 10px;
      padding-top: 10px;
      border-top: 1px dashed #cbd5e1;
      font-size: 13px;
      color: var(--text-sub);
    }

    .quick-replies {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      padding: 12px 18px;
      background: #ffffff;
      border-top: 1px solid var(--border-light);
    }

    .quick-btn {
      background: var(--accent-soft);
      color: var(--primary);
      border: 1px solid var(--accent-border);
      border-radius: 999px;
      padding: 7px 13px;
      font-size: 12.5px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .quick-btn:hover {
      background: #dbeafe;
      transform: translateY(-1px);
    }

    .chat-input-area {
      display: flex;
      gap: 10px;
      padding: 14px 18px;
      background: #ffffff;
      border-top: 1px solid var(--border-light);
    }

    .chat-input-area input {
      flex: 1;
      padding: 12px 16px;
      border: 1px solid #cbd5e1;
      border-radius: 999px;
      font-size: 14.5px;
      outline: none;
      transition: border-color 0.15s ease;
    }

    .chat-input-area input:focus {
      border-color: var(--primary);
    }

    .chat-input-area button {
      background: var(--primary);
      color: #ffffff;
      border: none;
      border-radius: 999px;
      padding: 0 22px;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
      transition: background-color 0.15s ease;
    }

    .chat-input-area button:hover {
      background: var(--primary-hover);
    }

    @media (max-width: 600px) {
      .top-nav {
        padding: 10px 14px;
      }
      .brand-title {
        font-size: 12.5px;
      }
      .nav-link {
        padding: 6px 10px;
        font-size: 12px;
      }
      .message {
        max-width: 92%;
        font-size: 14px;
      }
      .chat-messages {
        max-height: 380px;
        padding: 16px;
      }
    }
  </style>
</head>
<body>

  <!-- 상단 네비게이션 -->
  <header class="top-nav">
    <div class="brand-title">식민지 역사는 오늘의 격차에 어떤 흔적을 남겼을까</div>
    <nav class="nav-actions">
      <a href="#cover" class="nav-link secondary">표지 보기</a>
      <a href="#chatbot" class="nav-link primary">챗봇 바로가기</a>
    </nav>
  </header>

  <!-- 1. 포스터 표지 섹션 -->
  <section id="cover" class="cover-section" aria-label="프로젝트 포스터 표지">
    <div class="poster-frame">
      <svg id="posterSvgCover" viewBox="0 0 900 1260" width="100%" height="auto" role="img" aria-label="지속가능한 문제 해결을 위한 데이터 과학 프로젝트: 식민지 역사는 오늘의 격차에 어떤 흔적을 남겼을까 포스터">
        <rect x="0" y="0" width="900" height="1260" fill="#dbe2ea" />
        <rect x="20" y="20" width="860" height="1220" rx="18" fill="#f8f6f0" stroke="#cbd5e1" stroke-width="2" />

        <!-- 상단 제목 -->
        <text x="52" y="72" font-size="18" font-weight="700" fill="#475569">지속가능한 문제 해결을 위한 데이터 과학 프로젝트</text>
        <text x="52" y="128" font-size="44" font-weight="900" fill="#0f172a">식민지 역사는 오늘의 격차에</text>
        <text x="52" y="178" font-size="44" font-weight="900" fill="#0f172a">어떤 흔적을 남겼을까</text>
        <text x="52" y="216" font-size="19" font-weight="600" fill="#475569">12개국 33년(1990~2022) 데이터로 본 경제·교육·인프라 격차</text>

        <!-- 범례 -->
        <circle cx="716" cy="148" r="7" fill="#c85a40" />
        <text x="730" y="154" font-size="16" font-weight="700" fill="#9a3f2b">식민지 경험국</text>
        <circle cx="716" cy="178" r="7" fill="#2e5a78" />
        <text x="730" y="184" font-size="16" font-weight="700" fill="#22455d">지배국·비식민지국</text>

        <!-- 1. 문제 정의 -->
        <rect x="44" y="242" width="396" height="196" rx="14" fill="#fbf3e2" stroke="#d4a03c" stroke-width="2.5" />
        <circle cx="74" cy="272" r="15" fill="#1e2528" />
        <text x="74" y="278" font-size="16" font-weight="800" fill="#ffffff" text-anchor="middle">1</text>
        <text x="100" y="278" font-size="21" font-weight="900" fill="#0f172a">문제 정의</text>
        <text x="64" y="308" font-size="14" font-weight="800" fill="#0f172a">식민 지배는 끝났지만, 나라 사이의 소득·교육 격차는 여전히 크다.</text>
        <rect x="64" y="320" width="24" height="22" rx="4" fill="#1e2528" />
        <text x="76" y="336" font-size="12" font-weight="700" fill="#ffffff" text-anchor="middle">Q1</text>
        <text x="96" y="336" font-size="13" font-weight="600" fill="#1e2528">식민지 경험국과 그렇지 않은 나라의 격차는 얼마나 큰가?</text>
        <rect x="64" y="348" width="24" height="22" rx="4" fill="#1e2528" />
        <text x="76" y="364" font-size="12" font-weight="700" fill="#ffffff" text-anchor="middle">Q2</text>
        <text x="96" y="364" font-size="13" font-weight="600" fill="#1e2528">그 격차는 교육·전기 인프라 차이로 얼마나 설명되는가?</text>
        <rect x="64" y="380" width="356" height="42" rx="8" fill="#ffffff" stroke="#c85a40" stroke-width="1.5" />
        <text x="76" y="406" font-size="13" font-weight="800" fill="#9a3f2b">목표</text>
        <text x="108" y="406" font-size="12.5" font-weight="600" fill="#0f172a">지속가능한 국제 협력(ODA·공정무역)의 방향을 데이터로 제안한다.</text>

        <!-- 2. 데이터 수집 & 전처리 -->
        <rect x="44" y="454" width="396" height="346" rx="14" fill="#fbf3e2" stroke="#d4a03c" stroke-width="2.5" />
        <circle cx="74" cy="484" r="15" fill="#1e2528" />
        <text x="74" y="490" font-size="16" font-weight="800" fill="#ffffff" text-anchor="middle">2</text>
        <text x="100" y="490" font-size="21" font-weight="900" fill="#0f172a">데이터 수집 &amp; 전처리</text>
        <text x="64" y="518" font-size="14" font-weight="800" fill="#0f172a">수집 · Our World in Data의 CSV 3종</text>
        <text x="64" y="540" font-size="12.5" font-weight="700" fill="#0f172a">1인당 GDP</text>
        <text x="175" y="540" font-size="12" fill="#475569">Maddison Project Database (달러)</text>
        <text x="64" y="560" font-size="12.5" font-weight="700" fill="#0f172a">평균 교육 연수</text>
        <text x="175" y="560" font-size="12" fill="#475569">성인이 학교에 다닌 평균 기간 (년)</text>
        <text x="64" y="580" font-size="12.5" font-weight="700" fill="#0f172a">전기 접근성</text>
        <text x="175" y="580" font-size="12" fill="#475569">전기를 쓸 수 있는 인구 비율 (%)</text>

        <text x="64" y="604" font-size="12" font-weight="700" fill="#22455d">지배국·비식민지국 5</text>
        <text x="188" y="604" font-size="12" font-weight="700" fill="#2e5a78">영국 · 프랑스 · 네덜란드 · 일본 · 태국</text>
        <text x="64" y="624" font-size="12" font-weight="700" fill="#9a3f2b">식민지 경험국 7</text>
        <text x="160" y="624" font-size="12" font-weight="700" fill="#c85a40">대한민국 · 인도네시아 · 필리핀 · 인도 · 나이지리아 · 가나 · 케냐</text>

        <text x="64" y="652" font-size="14" font-weight="800" fill="#0f172a">전처리</text>
        <text x="64" y="674" font-size="12.5" fill="#1e2528">① 세 파일의 공통 기간인 1990–2022년으로 동일</text>
        <text x="64" y="694" font-size="12.5" fill="#1e2528">② 국가·연도 기준으로 병합 → 12개국 × 33년 = 396행</text>
        <text x="64" y="714" font-size="12.5" fill="#1e2528">③ 전기 접근성 결측 23건(1990년대)은 가장 가까운 연도 값으로 채움</text>
        <text x="64" y="734" font-size="12.5" fill="#1e2528">④ 식민지 경험 변수 추가, GDP는 로그로 변환</text>

        <!-- 3. 탐색적 데이터 분석 -->
        <rect x="44" y="816" width="396" height="366" rx="14" fill="#fbf3e2" stroke="#d4a03c" stroke-width="2.5" />
        <circle cx="74" cy="846" r="15" fill="#1e2528" />
        <text x="74" y="852" font-size="16" font-weight="800" fill="#ffffff" text-anchor="middle">3</text>
        <text x="100" y="852" font-size="21" font-weight="900" fill="#0f172a">탐색적 데이터 분석</text>

        <rect x="64" y="868" width="110" height="72" rx="8" fill="#ffffff" stroke="#e2e8f0" />
        <text x="119" y="894" font-size="18" font-weight="900" fill="#0f172a" text-anchor="middle">3.1배</text>
        <text x="119" y="912" font-size="10.5" fill="#475569" text-anchor="middle">2022년 평균 소득 격차</text>
        <text x="119" y="926" font-size="10" fill="#64748b" text-anchor="middle">36,366 vs 11,854달러</text>

        <rect x="184" y="868" width="114" height="72" rx="8" fill="#ffffff" stroke="#e2e8f0" />
        <text x="241" y="894" font-size="16" font-weight="900" fill="#0f172a" text-anchor="middle">5.8 → 3.1배</text>
        <text x="241" y="912" font-size="10.5" fill="#475569" text-anchor="middle">1990 → 2022년 격차</text>
        <text x="241" y="926" font-size="10" fill="#64748b" text-anchor="middle">줄었지만 여전히 큼</text>

        <rect x="308" y="868" width="112" height="72" rx="8" fill="#ffffff" stroke="#e2e8f0" />
        <text x="364" y="894" font-size="17" font-weight="900" fill="#22455d" text-anchor="middle">r = 0.92</text>
        <text x="364" y="912" font-size="10.5" fill="#475569" text-anchor="middle">교육 연수와 소득의</text>
        <text x="364" y="926" font-size="10" fill="#64748b" text-anchor="middle">상관계수(2022년)</text>

        <rect x="64" y="952" width="356" height="214" rx="10" fill="#ffffff" stroke="#e2e8f0" />
        <text x="78" y="974" font-size="13" font-weight="800" fill="#0f172a">평균 1인당 GDP 추이 (1990–2022)</text>
        <polyline points="82,1012 180,1004 280,994 398,988" fill="none" stroke="#2e5a78" stroke-width="3" />
        <polyline points="82,1066 180,1054 280,1032 398,1012" fill="none" stroke="#2e7d6b" stroke-width="2.5" stroke-dasharray="5,4" />
        <polyline points="82,1076 180,1074 280,1071 398,1068" fill="none" stroke="#c85a40" stroke-width="3" />
        <text x="190" y="994" font-size="11" font-weight="700" fill="#22455d">지배국·비식민지국 평균</text>
        <text x="200" y="1034" font-size="11" font-weight="700" fill="#2e7d6b">대한민국</text>
        <text x="215" y="1062" font-size="11" font-weight="700" fill="#9a3f2b">식민지 경험국 평균</text>
        <text x="78" y="1146" font-size="11.5" font-weight="700" fill="#9a3f2b">대한민국은 식민지 경험국 중 유일하게 고소득 그룹에 있다.</text>

        <!-- 4. 데이터 모델링 -->
        <rect x="460" y="242" width="396" height="330" rx="14" fill="#f7e8e4" stroke="#c85a40" stroke-width="2.5" />
        <circle cx="490" cy="272" r="15" fill="#1e2528" />
        <text x="490" y="278" font-size="16" font-weight="800" fill="#ffffff" text-anchor="middle">4</text>
        <text x="516" y="278" font-size="21" font-weight="900" fill="#0f172a">데이터 모델링</text>
        <text x="480" y="304" font-size="12.5" fill="#1e2528">회귀·분류·군집 중 회귀를 선택했다. 교육·전기 인프라로</text>
        <text x="480" y="322" font-size="12.5" fill="#1e2528">소득을 얼마나 설명할 수 있는지 수치로 확인하기 위해서다.</text>

        <rect x="480" y="336" width="166" height="46" rx="8" fill="#ffffff" stroke="#e2e8f0" />
        <text x="492" y="355" font-size="12" font-weight="800" fill="#0f172a">학습</text>
        <text x="492" y="372" font-size="11.5" fill="#475569">1990–2015년 · 312행</text>

        <rect x="670" y="336" width="166" height="46" rx="8" fill="#ffffff" stroke="#e2e8f0" />
        <text x="682" y="355" font-size="12" font-weight="800" fill="#0f172a">평가</text>
        <text x="682" y="372" font-size="11.5" fill="#475569">2016–2022년 · 84행</text>

        <rect x="480" y="392" width="356" height="58" rx="10" fill="#1e2528" />
        <text x="496" y="416" font-size="14" font-weight="700" fill="#ffffff">ln(1인당 GDP) = 5.976</text>
        <text x="496" y="438" font-size="13.5" font-weight="700" fill="#d4a03c">+ 0.204 × 교육 연수 + 0.0198 × 전기 접근성</text>

        <rect x="480" y="460" width="170" height="46" rx="8" fill="#ffffff" stroke="#e2e8f0" />
        <text x="492" y="480" font-size="16" font-weight="900" fill="#22455d">+22.6%</text>
        <text x="492" y="497" font-size="10.5" fill="#475569">교육 연수가 1년 길 때 소득</text>

        <rect x="666" y="460" width="170" height="46" rx="8" fill="#ffffff" stroke="#e2e8f0" />
        <text x="678" y="480" font-size="16" font-weight="900" fill="#9a3f2b">+21.9%</text>
        <text x="678" y="497" font-size="10.5" fill="#475569">전기 접근성이 10%p 높을 때 소득</text>

        <rect x="480" y="514" width="170" height="46" rx="8" fill="#ffffff" stroke="#e2e8f0" />
        <text x="492" y="534" font-size="16" font-weight="900" fill="#0f172a">R² 0.82</text>
        <text x="492" y="551" font-size="10.5" fill="#475569">평가 구간의 소득 차이 설명력</text>

        <rect x="666" y="514" width="170" height="46" rx="8" fill="#ffffff" stroke="#e2e8f0" />
        <text x="678" y="534" font-size="16" font-weight="900" fill="#0f172a">39.3%</text>
        <text x="678" y="551" font-size="10.5" fill="#475569">평균 오차율 (개별 금액은 부정확)</text>

        <!-- 5. 결과 분석 & 결론·한계 -->
        <rect x="460" y="588" width="396" height="594" rx="14" fill="#fbf3e2" stroke="#d4a03c" stroke-width="2.5" />
        <circle cx="490" cy="618" r="15" fill="#1e2528" />
        <text x="490" y="624" font-size="16" font-weight="800" fill="#ffffff" text-anchor="middle">5</text>
        <text x="516" y="624" font-size="21" font-weight="900" fill="#0f172a">결과 분석</text>

        <rect x="480" y="638" width="356" height="106" rx="10" fill="#ffffff" stroke="#e2e8f0" />
        <text x="492" y="658" font-size="13" font-weight="900" fill="#0f172a">발견 1 · 격차의 약 3분의 2는 교육·인프라 차이와 겹친다</text>
        <text x="492" y="678" font-size="11.5" fill="#1e2528">식민지 경험만 볼 때 (-82.4%)</text>
        <rect x="650" y="667" width="170" height="13" rx="4" fill="#c85a40" />
        <text x="492" y="700" font-size="11.5" fill="#1e2528">교육·전기를 감안하면 (-44.4%)</text>
        <rect x="650" y="689" width="94" height="13" rx="4" fill="#e07a5f" />
        <text x="492" y="726" font-size="11" fill="#475569">식민지 경험국의 소득이 얼마나 낮은지를 나타낸다. 교육·전기를 감안해도 격차가 남는다.</text>

        <rect x="480" y="754" width="356" height="226" rx="10" fill="#ffffff" stroke="#e2e8f0" />
        <text x="492" y="774" font-size="13" font-weight="900" fill="#0f172a">발견 2 · 2022년 소득 예측 오차 (그 나라를 빼고 학습한 모델)</text>
        <text x="492" y="796" font-size="11.5" font-weight="700" fill="#9a3f2b">케냐 +188% · 필리핀 +142% · 가나 +108%</text>
        <rect x="492" y="803" width="240" height="10" rx="3" fill="#c85a40" />
        <rect x="492" y="816" width="182" height="10" rx="3" fill="#c85a40" />
        <rect x="492" y="829" width="140" height="10" rx="3" fill="#c85a40" />
        <text x="492" y="856" font-size="11.5" fill="#1e2528">인도 +28% · 인도네시아 +26% · 영국 +18% · 나이지리아 +15%</text>
        <text x="492" y="876" font-size="11.5" font-weight="700" fill="#22455d">일본 -1% · 태국 -3% · 대한민국 -8% · 프랑스 -25% · 네덜란드 -29%</text>
        <text x="492" y="904" font-size="11" fill="#475569">식민지 경험국 7곳 중 6곳에서 예측이 실제보다 높았다.</text>
        <text x="492" y="920" font-size="11" font-weight="700" fill="#0f172a">대한민국(-8%)은 교육·인프라 수준만큼 소득이 따라온 사례다.</text>

        <rect x="480" y="990" width="170" height="84" rx="10" fill="#ffffff" stroke="#e2e8f0" />
        <text x="492" y="1010" font-size="13" font-weight="900" fill="#22455d">ODA</text>
        <text x="492" y="1028" font-size="11" fill="#1e2528">격차의 큰 부분이 교육·인프라와</text>
        <text x="492" y="1044" font-size="11" fill="#1e2528">겹치므로 교육·전력 중심으로 지원</text>

        <rect x="666" y="990" width="170" height="84" rx="10" fill="#ffffff" stroke="#e2e8f0" />
        <text x="678" y="1010" font-size="13" font-weight="900" fill="#9a3f2b">공정무역</text>
        <text x="678" y="1028" font-size="11" fill="#1e2528">교육·인프라로 풀리지 않는 격차는</text>
        <text x="678" y="1044" font-size="11" fill="#1e2528">무역 구조 개선이 함께 필요</text>

        <rect x="480" y="1082" width="110" height="24" rx="5" fill="#c85a40" />
        <text x="535" y="1098" font-size="10.5" font-weight="700" fill="#ffffff" text-anchor="middle">SDG 4 양질의 교육</text>
        <rect x="596" y="1082" width="122" height="24" rx="5" fill="#d4a03c" />
        <text x="657" y="1098" font-size="10.5" font-weight="700" fill="#ffffff" text-anchor="middle">SDG 7 깨끗한 에너지</text>
        <rect x="724" y="1082" width="112" height="24" rx="5" fill="#9a3f2b" />
        <text x="780" y="1098" font-size="10.5" font-weight="700" fill="#ffffff" text-anchor="middle">SDG 10 불평등 감소</text>

        <text x="480" y="1126" font-size="12" font-weight="800" fill="#0f172a">한계</text>
        <text x="480" y="1144" font-size="11" fill="#1e2528">• 함께 움직이는 관계일 뿐 인과관계는 아니다. (162개국 검증 시 교육 1년당 +24.6%)</text>
        <text x="480" y="1162" font-size="11" fill="#1e2528">• 12개국은 직접 고른 표본이며, 교육의 질과 전력 품질은 반영하지 못했다.</text>

        <text x="52" y="1214" font-size="11.5" fill="#475569">출처 Our World in Data · maddison-project-database · years-of-schooling · share-of-the-population-with-access-to-electricity</text>
      </svg>

      <!-- 실제 포스터 이미지 파일이 있거나 사용자가 업로드한 경우 전환 -->
      <img
        id="posterImg"
        src="./식민지의 역사.jpg"
        alt="지속가능한 문제 해결을 위한 데이터 과학 프로젝트: 식민지 역사는 오늘의 격차에 어떤 흔적을 남겼을까 포스터"
        class="hidden-el"
        onload="onCustomPosterLoaded()"
        onerror="handlePosterError()"
      />
    </div>

    <div class="scroll-cta">
      <div class="upload-row">
        <label class="nav-link secondary" style="cursor:pointer; display:inline-block;">
          🖼 포스터 사진 파일 불러오기
          <input type="file" id="posterFileInput" accept="image/*" style="display:none;" onchange="handlePosterUpload(event)" />
        </label>
      </div>
      <a href="#chatbot" class="scroll-btn">
        <span>↓ 아래로 스크롤하여 프로젝트 챗봇 열기</span>
      </a>
      <p class="scroll-hint">12개국 33년(1990~2022) 데이터 분석 내용을 챗봇에게 물어보세요.</p>
    </div>
  </section>

  <div class="section-divider">프로젝트 Q&amp;A 챗봇</div>

  <!-- 2. 챗봇 섹션 -->
  <section id="chatbot" class="chatbot-section" aria-label="프로젝트 안내 챗봇">
    <div class="chat-card">
      <div class="chat-header">
        <h2>🤖 프로젝트 안내 챗봇</h2>
        <p>포스터에 수록된 데이터·회귀모델·국가별 결과·ODA/공정무역·한계점 안내</p>
      </div>

      <div id="chatMessages" class="chat-messages" role="log" aria-live="polite">
        <div class="message bot">
          안녕하세요! <strong>「식민지 역사는 오늘의 격차에 어떤 흔적을 남겼을까」</strong> 포스터 데이터 챗봇입니다.<br />
          포스터에 있는 내용만 정확히 알려드리며, 포스터에 없는 질문에는 모른다고 안내해 드립니다.
          <div class="followup-box">
            💡 예: <strong>"몇년도부터 수집한 데이터야?"</strong>, <strong>"회귀분석 수식이 뭐야?"</strong>, <strong>"대한민국은 어때?"</strong>
          </div>
        </div>
      </div>

      <div class="quick-replies" aria-label="추천 질문">
        <button type="button" class="quick-btn" onclick="askQuestion('몇년도부터 수집한 데이터야?')">📅 수집 기간 &amp; 전처리</button>
        <button type="button" class="quick-btn" onclick="askQuestion('소득 격차와 상관계수는 얼마야?')">💰 소득 격차 &amp; 상관계수</button>
        <button type="button" class="quick-btn" onclick="askQuestion('회귀분석 수식과 대한민국 결과 알려줘')">📈 회귀식 &amp; 대한민국</button>
        <button type="button" class="quick-btn" onclick="askQuestion('ODA와 공정무역, 연구 한계점 알려줘')">🤝 ODA·공정무역 &amp; 한계</button>
      </div>

      <form class="chat-input-area" onsubmit="handleFormSubmit(event)">
        <input
          id="userInput"
          type="text"
          placeholder="포스터에 대해 궁금한 점을 입력하세요..."
          autocomplete="off"
          required
        />
        <button type="submit">전송</button>
      </form>
    </div>
  </section>

  <script>
    function onCustomPosterLoaded() {
      const svgCover = document.getElementById("posterSvgCover");
      const img = document.getElementById("posterImg");
      if (img && img.naturalWidth > 0) {
        img.classList.remove("hidden-el");
        if (svgCover) svgCover.classList.add("hidden-el");
      }
    }

    function handlePosterError() {
      const svgCover = document.getElementById("posterSvgCover");
      const img = document.getElementById("posterImg");
      if (img) img.classList.add("hidden-el");
      if (svgCover) svgCover.classList.remove("hidden-el");
    }

    function handlePosterUpload(event) {
      const file = event.target.files && event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function (e) {
        const img = document.getElementById("posterImg");
        const svgCover = document.getElementById("posterSvgCover");
        if (img) {
          img.src = e.target.result;
          img.classList.remove("hidden-el");
        }
        if (svgCover) svgCover.classList.add("hidden-el");
      };
      reader.readAsDataURL(file);
    }

    function escapeHTML(str) {
      return str
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    function generatePosterChatbotReply(rawText) {
      const trimmed = rawText.trim();
      const q = trimmed.toLowerCase().replace(/\s+/g, "");

      const outOfScopePatterns = [
        "몇살", "나이", "생일", "이름이뭐", "누구야", "어디살", "성별", "키가", "몸무게",
        "날씨", "오늘뭐먹", "점심추천", "저녁추천", "주식", "비트코인", "로또", "연예인",
        "게임", "축구", "야구", "영화추천", "노래추천", "사랑해", "심심해", "농담", "개그"
      ];
      const posterDomainKeywords = [
        "포스터", "식민", "지배", "격차", "소득", "gdp", "교육", "전기", "전력", "인프라",
        "데이터", "수집", "전처리", "결측", "행", "연도", "년도", "1990", "2022", "2015", "2016",
        "기간", "년", "국가", "나라", "12개", "162개", "영국", "프랑스", "네덜란드", "일본", "태국",
        "대한민국", "한국", "인도네시아", "필리핀", "인도", "나이지리아", "가나", "케냐",
        "상관", "0.92", "회귀", "수식", "모델", "r2", "r²", "0.82", "설명력", "오차", "39.3",
        "예측", "발견", "82.4", "44.4", "3.1", "5.8", "3분의2", "2/3", "oda", "원조", "공정무역",
        "무역", "sdg", "지속가능", "한계", "인과", "질", "품질", "문제", "정의", "목표", "출처", "maddison", "ourworld"
      ];

      const hasDomainKeyword = posterDomainKeywords.some((kw) => q.includes(kw));
      const isExplicitlyOutOfScope = outOfScopePatterns.some((kw) => q.includes(kw));

      if (isExplicitlyOutOfScope || !hasDomainKeyword) {
        return `
          죄송하지만 해당 질문은 제가 학습한 포스터 <strong>「식민지 역사는 오늘의 격차에 어떤 흔적을 남겼을까」</strong>에 없는 내용이라 알지 못합니다.
          <div class="followup-box">
            포스터에 수록된 <strong>수집 기간·출처, 12개국 데이터, 회귀 모델 수식, 국가별 예측 오차, ODA·공정무역 제언, 연구 한계</strong> 등에 대해서만 답변할 수 있습니다.
          </div>
        `;
      }

      if (q.includes("몇년") || q.includes("언제부터") || q.includes("기간") || q.includes("연도") || q.includes("년도") || q.includes("1990") || q.includes("2022")) {
        if (!q.includes("오차") && !q.includes("상관")) {
          return `
            <strong>📅 데이터 수집 기간 및 구성</strong>
            <ul>
              <li><strong>수집 기간:</strong> <strong>1990년부터 2022년까지 총 33년</strong>간 데이터를 수집했습니다.</li>
              <li><strong>전체 데이터 규모:</strong> <strong>12개국 × 33년 = 총 396행</strong>으로 병합했습니다.</li>
              <li><strong>학습·평가 분할:</strong> 학습 <strong>1990–2015년(312행)</strong>, 평가 <strong>2016–2022년(84행)</strong>입니다.</li>
            </ul>
          `;
        }
      }

      if (q.includes("결측") || q.includes("전처리") || q.includes("출처") || q.includes("maddison") || q.includes("ourworld") || q.includes("로그")) {
        return `
          <strong>🧹 데이터 출처 및 전처리</strong>
          <ul>
            <li><strong>출처:</strong> <strong>Our World in Data</strong>의 CSV 3종 (1인당 GDP: Maddison Project Database 달러, 평균 교육 연수 년, 전기 접근성 %)</li>
            <li><strong>1990–2022년</strong> 공통 기간 통일 및 <strong>12개국 × 33년 = 396행</strong> 병합</li>
            <li>전기 접근성 결측 <strong>23건</strong>(1990년대)은 가장 가까운 연도 값으로 보완</li>
            <li>식민지 경험 변수 추가 및 GDP <strong>로그(ln) 변환</strong></li>
          </ul>
        `;
      }

      const countryDetails = {
        "케냐": { err: "+188%", group: "식민지 경험국", desc: "예측 오차가 <strong>+188%</strong>로 가장 크며, 모델 예측보다 실제 소득이 낮습니다." },
        "필리핀": { err: "+142%", group: "식민지 경험국", desc: "예측 오차가 <strong>+142%</strong>로 두 번째로 크며, 교육·전기 수준 대비 실제 소득이 낮습니다." },
        "가나": { err: "+108%", group: "식민지 경험국", desc: "예측 오차가 <strong>+108%</strong>로, 인프라 지원과 함께 무역 구조 개선이 필요한 사례입니다." },
        "인도": { err: "+28%", group: "식민지 경험국", desc: "예측 오차가 <strong>+28%</strong>이며, 식민지 경험국 7곳 중 예측보다 실제 소득이 낮은 국가에 포함됩니다." },
        "인도네시아": { err: "+26%", group: "식민지 경험국", desc: "예측 오차가 <strong>+26%</strong>로, 교육·전기 수준 대비 실제 소득이 다소 낮습니다." },
        "나이지리아": { err: "+15%", group: "식민지 경험국", desc: "예측 오차가 <strong>+15%</strong>이며, 식민지 경험국 7곳 중 예측보다 실제 소득이 낮은 6개국에 속합니다." },
        "영국": { err: "+18%", group: "지배국·비식민지국", desc: "예측 오차가 <strong>+18%</strong>로, 교육·인프라 수준 기준 예측치가 실제 소득보다 높게 산출되었습니다." },
        "일본": { err: "-1%", group: "지배국·비식민지국", desc: "예측 오차가 <strong>-1%</strong>로, 모델 예측과 실제 소득이 거의 일치합니다." },
        "태국": { err: "-3%", group: "지배국·비식민지국", desc: "비식민지국으로 분류되며 예측 오차는 <strong>-3%</strong>입니다." },
        "프랑스": { err: "-25%", group: "지배국·비식민지국", desc: "예측 오차가 <strong>-25%</strong>로, 고소득 그룹에 속합니다." },
        "네덜란드": { err: "-29%", group: "지배국·비식민지국", desc: "예측 오차가 <strong>-29%</strong>로, 분석 대상 중 1인당 GDP가 가장 높은 최상위권 국가입니다." }
      };

      for (const [name, info] of Object.entries(countryDetails)) {
        if (q.includes(name)) {
          return `
            <strong>📊 ${name} (${info.group})</strong>
            <ul>
              <li><strong>2022년 소득 예측 오차:</strong> <strong>${info.err}</strong></li>
              <li><strong>설명:</strong> ${info.desc}</li>
            </ul>
          `;
        }
      }

      if (q.includes("대한민국") || q.includes("한국") || q.includes("특이점") || q.includes("예외")) {
        return `
          <strong>🇰🇷 대한민국의 특이점</strong>
          <ul>
            <li><strong>식민지 경험국 7개국 중 유일하게 고소득 그룹</strong>에 속합니다.</li>
            <li><strong>2022년 소득 예측 오차는 -8%</strong>로, 다른 식민지 경험국 6곳과 달리 <strong>교육·인프라 수준만큼 실제 소득이 따라온 사례</strong>입니다.</li>
          </ul>
        `;
      }

      if (q.includes("회귀") || q.includes("수식") || q.includes("모델") || q.includes("r2") || q.includes("r²") || q.includes("설명력") || q.includes("오차율")) {
        return `
          <strong>📈 회귀 모델 분석 결과</strong>
          <ul>
            <li><strong>회귀식:</strong> <code>ln(1인당 GDP) = 5.976 + 0.204 × 교육 연수 + 0.0198 × 전기 접근성</code></li>
            <li><strong>교육 연수 1년 길 때:</strong> 소득 <strong>+22.6%</strong></li>
            <li><strong>전기 접근성 10%p 높을 때:</strong> 소득 <strong>+21.9%</strong></li>
            <li><strong>평가 구간 설명력:</strong> <strong>R² = 0.82</strong>, <strong>평균 오차율:</strong> <strong>39.3%</strong> (개별 금액은 부정확)</li>
          </ul>
        `;
      }

      if (q.includes("격차") || q.includes("얼마나") || q.includes("3분의2") || q.includes("2/3") || q.includes("82.4") || q.includes("44.4") || q.includes("상관") || q.includes("0.92") || q.includes("3.1") || q.includes("5.8")) {
        return `
          <strong>💰 격차 및 상관관계 분석</strong>
          <ul>
            <li><strong>2022년 평균 소득 격차:</strong> <strong>3.1배</strong> (36,366달러 vs 11,854달러)</li>
            <li><strong>1990 → 2022년 격차:</strong> <strong>5.8배 → 3.1배</strong> (줄었지만 여전히 큼)</li>
            <li><strong>2022년 교육 연수와 소득 상관계수:</strong> <strong>r = 0.92</strong></li>
            <li><strong>발견 1:</strong> 격차의 약 <strong>3분의 2</strong>는 교육·인프라 차이와 겹치며, 식민지 경험만 볼 때 <strong>-82.4%</strong>, 교육·전기를 감안하면 <strong>-44.4%</strong>입니다.</li>
          </ul>
        `;
      }

      if (q.includes("oda") || q.includes("공정무역") || q.includes("결론") || q.includes("해결") || q.includes("sdg") || q.includes("한계")) {
        return `
          <strong>🤝 결론(ODA·공정무역·SDGs) 및 한계</strong>
          <ul>
            <li><strong>ODA:</strong> 격차의 큰 부분이 교육·인프라와 겹치므로 <strong>교육·전력 중심 지원</strong></li>
            <li><strong>공정무역:</strong> 교육·인프라로 풀리지 않는 격차 해소를 위한 <strong>무역 구조 개선</strong> 병행</li>
            <li><strong>연계 목표:</strong> <strong>SDG 4(양질의 교육)</strong>, <strong>SDG 7(깨끗한 에너지)</strong>, <strong>SDG 10(불평등 감소)</strong></li>
            <li><strong>한계:</strong> ① 상관관계일 뿐 인과관계는 아님 ② 12개국은 직접 고른 표본(162개국 검증 시 교육 1년당 +24.6%) ③ 교육의 질과 전력 품질 미반영</li>
          </ul>
        `;
      }

      return `
        <strong>📌 포스터 핵심 요약</strong>
        <ul>
          <li>12개국(식민지 경험국 7 · 지배국·비식민지국 5)의 <strong>1990–2022년(33년, 396행)</strong> 데이터 분석 결과입니다.</li>
          <li>2022년 평균 소득 격차는 <strong>3.1배</strong>이며, 격차의 약 <strong>3분의 2</strong>는 교육·인프라 차이와 겹치지만 감안해도 <strong>-44.4%</strong>가 남습니다.</li>
          <li><strong>ODA(교육·전력)</strong>와 <strong>공정무역</strong>이 함께 필요합니다.</li>
        </ul>
      `;
    }

    function appendMessage(content, sender) {
      const container = document.getElementById("chatMessages");
      const div = document.createElement("div");
      div.className = `message ${sender}`;
      if (sender === "user") {
        div.textContent = content;
      } else {
        div.innerHTML = content;
      }
      container.appendChild(div);
      container.scrollTop = container.scrollHeight;
    }

    function askQuestion(questionText) {
      const trimmed = questionText.trim();
      if (!trimmed) return;
      appendMessage(trimmed, "user");
      const reply = generatePosterChatbotReply(trimmed);
      setTimeout(() => appendMessage(reply, "bot"), 150);
    }

    function handleFormSubmit(event) {
      event.preventDefault();
      const inputEl = document.getElementById("userInput");
      const text = inputEl.value.trim();
      if (!text) return;
      inputEl.value = "";
      askQuestion(text);
    }
  </script>
</body>
</html>

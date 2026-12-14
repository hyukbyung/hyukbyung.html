<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>식민지 역사는 오늘의 격차에 어떤 흔적을 남겼을까 | AI 프로젝트 안내</title>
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

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }

    body {
      font-family: "Pretendard", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans KR", sans-serif;
      background-color: var(--bg-page);
      color: var(--text-main);
      line-height: 1.65;
    }

    /* 상단 고정 네비게이션 */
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
      font-size: 14.5px;
      font-weight: 700;
      color: var(--primary);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .nav-actions { display: flex; gap: 8px; flex-shrink: 0; }

    .nav-link {
      text-decoration: none;
      font-size: 13px;
      font-weight: 600;
      padding: 7px 14px;
      border-radius: 999px;
      transition: all 0.2s ease;
    }

    .nav-link.secondary { background: #f1f5f9; color: var(--text-main); }
    .nav-link.secondary:hover { background: #e2e8f0; }
    .nav-link.primary { background: var(--primary); color: #ffffff; }
    .nav-link.primary:hover { background: var(--primary-hover); }

    /* 1. 표지 섹션 */
    .cover-section {
      max-width: 900px;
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

    .poster-frame img { display: block; width: 100%; height: auto; }

    .poster-fallback {
      display: none;
      padding: 48px 24px;
      text-align: center;
      color: var(--text-sub);
      background: #f8fafc;
    }

    .scroll-cta { margin: 24px 0 36px; text-align: center; }

    .scroll-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--primary);
      color: #ffffff;
      text-decoration: none;
      font-size: 15px;
      font-weight: 700;
      padding: 14px 26px;
      border-radius: 999px;
      box-shadow: var(--shadow-sm);
      transition: transform 0.2s ease, background-color 0.2s ease;
    }

    .scroll-btn:hover { background: var(--primary-hover); transform: translateY(-2px); }
    .scroll-hint { margin-top: 8px; font-size: 13px; color: var(--text-sub); }

    .section-divider {
      max-width: 900px;
      margin: 0 auto 28px;
      padding: 0 16px;
      display: flex;
      align-items: center;
      gap: 14px;
      color: var(--text-sub);
      font-size: 13px;
      font-weight: 600;
    }

    .section-divider::before, .section-divider::after {
      content: "";
      flex: 1;
      height: 1px;
      background: #cbd5e1;
    }

    /* 2. AI 챗봇 섹션 */
    .chatbot-section {
      max-width: 800px;
      margin: 0 auto 72px;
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
    }

    .chat-header {
      background: linear-gradient(135deg, #1e3a8a 0%, #1d4ed8 100%);
      color: #ffffff;
      padding: 18px 22px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    .chat-header-info h2 { font-size: 17.5px; font-weight: 700; margin-bottom: 3px; }
    .chat-header-info p { font-size: 12.5px; opacity: 0.9; }

    .ai-mode-btn {
      background: rgba(255, 255, 255, 0.18);
      color: #ffffff;
      border: 1px solid rgba(255, 255, 255, 0.35);
      border-radius: 999px;
      padding: 6px 13px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s;
    }

    .ai-mode-btn:hover { background: rgba(255, 255, 255, 0.28); }

    /* API 키 설정 패널 */
    .api-panel {
      display: none;
      background: #f1f5f9;
      padding: 14px 20px;
      border-bottom: 1px solid var(--border-light);
      font-size: 13px;
    }

    .api-panel.open { display: block; }
    .api-panel p { margin-bottom: 8px; color: var(--text-sub); }
    .api-input-row { display: flex; gap: 8px; }
    .api-input-row input {
      flex: 1;
      padding: 8px 12px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 13px;
    }
    .api-input-row button {
      background: var(--primary);
      color: white;
      border: none;
      border-radius: 8px;
      padding: 8px 14px;
      font-weight: 600;
      cursor: pointer;
    }

    .chat-messages {
      padding: 22px;
      background: #f8fafc;
      display: flex;
      flex-direction: column;
      gap: 14px;
      height: 450px;
      overflow-y: auto;
    }

    .message {
      max-width: 86%;
      padding: 13px 16px;
      border-radius: 16px;
      font-size: 14.5px;
      line-height: 1.65;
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

    .message ul { margin: 8px 0 8px 18px; }
    .message li { margin-bottom: 4px; }

    .followup-box {
      margin-top: 10px;
      padding-top: 9px;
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
      padding: 6px 12px;
      font-size: 12.5px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .quick-btn:hover { background: #dbeafe; transform: translateY(-1px); }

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
    }

    .chat-input-area input:focus { border-color: var(--primary); }

    .chat-input-area button {
      background: var(--primary);
      color: #ffffff;
      border: none;
      border-radius: 999px;
      padding: 0 22px;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
    }

    .chat-input-area button:hover { background: var(--primary-hover); }

    @media (max-width: 600px) {
      .brand-title { font-size: 12.5px; }
      .nav-link { padding: 6px 10px; font-size: 12px; }
      .message { max-width: 92%; font-size: 14px; }
      .chat-messages { height: 390px; padding: 16px; }
    }
  </style>
</head>
<body>

  <!-- 상단 네비게이션 -->
  <header class="top-nav">
    <div class="brand-title">식민지 역사는 오늘의 격차에 어떤 흔적을 남겼을까</div>
    <nav class="nav-actions">
      <a href="#cover" class="nav-link secondary">표지 보기</a>
      <a href="#chatbot" class="nav-link primary">AI 챗봇</a>
    </nav>
  </header>

  <!-- 1. 표지(포스터) 섹션 -->
  <section id="cover" class="cover-section" aria-label="프로젝트 포스터 표지">
    <div class="poster-frame">
      <img
        id="posterImg"
        src="./식민지의 역사.jpg"
        alt="지속가능한 문제 해결을 위한 데이터 과학 프로젝트: 식민지 역사는 오늘의 격차에 어떤 흔적을 남겼을까"
        onerror="handlePosterError()"
      />
      <div id="posterFallback" class="poster-fallback">
        <p><strong>포스터 이미지를 불러오지 못했습니다.</strong></p>
        <p>GitHub 저장소에 <code>index.html</code>과 같은 폴더에 <code>식민지의 역사.jpg</code> 파일을 올려 주세요.</p>
      </div>
    </div>

    <div class="scroll-cta">
      <a href="#chatbot" class="scroll-btn">↓ 아래로 스크롤하여 AI 챗봇에게 질문하기</a>
      <p class="scroll-hint">12개국 33년(1990~2022) 데이터 분석 결과를 자유롭게 물어보세요.</p>
    </div>
  </section>

  <div class="section-divider">프로젝트 안내 AI 챗봇</div>

  <!-- 2. AI 챗봇 섹션 -->
  <section id="chatbot" class="chatbot-section" aria-label="프로젝트 안내 AI 챗봇">
    <div class="chat-card">
      <div class="chat-header">
        <div class="chat-header-info">
          <h2>🤖 프로젝트 안내 AI 챗봇</h2>
          <p id="modeStatus">현재 모드: 스마트 프로젝트 지식 엔진 (API 키 없이 바로 작동)</p>
        </div>
        <button type="button" class="ai-mode-btn" onclick="toggleApiPanel()">🔑 Gemini AI 연결</button>
      </div>

      <!-- 선택사항: 진짜 Gemini API 키 연결 패널 -->
      <div id="apiPanel" class="api-panel">
        <p>
          <strong>실시간 생성형 AI 연결 (선택):</strong> Google AI Studio에서 발급받은 Gemini API 키를 입력하면 모든 자유 질문에 생성형 AI가 직접 대답합니다. (키는 현재 브라우저에만 임시 저장됩니다)
        </p>
        <div class="api-input-row">
          <input type="password" id="apiKeyInput" placeholder="AIzaSy... 형태의 Gemini API 키 입력" />
          <button type="button" onclick="saveApiKey()">연결하기</button>
        </div>
      </div>

      <div id="chatMessages" class="chat-messages" role="log" aria-live="polite">
        <div class="message bot">
          안녕하세요! <strong>「식민지 역사는 오늘의 격차에 어떤 흔적을 남겼을까」</strong> 데이터 과학 프로젝트 안내 챗봇입니다.<br />
          12개국 33년(1990~2022) 데이터를 바탕으로 경제(1인당 GDP), 교육(평균 교육 연수), 인프라(전기 접근성) 격차와 식민지 경험의 관계를 알기 쉽게 설명해 드릴게요.
          <div class="followup-box">
            💡 궁금한 내용을 자유롭게 입력하거나 아래 추천 질문 버튼을 눌러 보세요!
          </div>
        </div>
      </div>

      <div class="quick-replies" aria-label="추천 질문">
        <button type="button" class="quick-btn" onclick="askQuestion('이 프로젝트의 연구 질문과 목표가 뭐야?')">🎯 연구 질문 &amp; 목표</button>
        <button type="button" class="quick-btn" onclick="askQuestion('분석한 12개국과 데이터 전처리 과정을 알려줘')">📊 12개국 &amp; 데이터 전처리</button>
        <button type="button" class="quick-btn" onclick="askQuestion('소득 격차와 상관계수 r=0.92는 무슨 뜻이야?')">💰 소득 격차 &amp; 상관계수</button>
        <button type="button" class="quick-btn" onclick="askQuestion('회귀분석 결과와 대한민국 예측 오차가 왜 중요한지 설명해줘')">📈 회귀분석 &amp; 한국 사례</button>
        <button type="button" class="quick-btn" onclick="askQuestion('ODA와 공정무역 제안 이유, 그리고 연구 한계점을 알려줘')">🤝 ODA·공정무역 &amp; 한계</button>
      </div>

      <form class="chat-input-area" onsubmit="handleFormSubmit(event)">
        <input
          id="userInput"
          type="text"
          placeholder="예: 케냐의 예측 오차는 왜 +188%야? / 로그 변환이 뭐야?"
          autocomplete="off"
          required
        />
        <button type="submit">전송</button>
      </form>
    </div>
  </section>

  <script>
    // 1. 이미지 로드 실패 처리
    function handlePosterError() {
      document.getElementById("posterImg").style.display = "none";
      document.getElementById("posterFallback").style.display = "block";
    }

    // 2. Gemini API 연결 관리
    let geminiApiKey = sessionStorage.getItem("gemini_api_key") || "";
    if (geminiApiKey) {
      document.getElementById("modeStatus").textContent = "현재 모드: ✨ Gemini 실시간 생성형 AI 연결됨";
    }

    function toggleApiPanel() {
      document.getElementById("apiPanel").classList.toggle("open");
    }

    function saveApiKey() {
      const val = document.getElementById("apiKeyInput").value.trim();
      if (!val) {
        sessionStorage.removeItem("gemini_api_key");
        geminiApiKey = "";
        document.getElementById("modeStatus").textContent = "현재 모드: 스마트 프로젝트 지식 엔진 (API 키 없이 바로 작동)";
        toggleApiPanel();
        return;
      }
      geminiApiKey = val;
      sessionStorage.setItem("gemini_api_key", val);
      document.getElementById("modeStatus").textContent = "현재 모드: ✨ Gemini 실시간 생성형 AI 연결됨";
      document.getElementById("apiKeyInput").value = "";
      toggleApiPanel();
      appendMessage("✨ Gemini 생성형 AI가 연결되었습니다! 이제 어떤 자유로운 질문이든 편하게 물어보세요.", "bot");
    }

    // 3. 프로젝트 시스템 프롬프트 (Gemini API 호출용)
    const SYSTEM_PROMPT = `너는 「식민지 역사는 오늘의 격차에 어떤 흔적을 남겼을까」 데이터 과학 프로젝트를 설명하고 질문에 답하는 친절하고 명료한 프로젝트 안내 챗봇이야.
반드시 아래 핵심 사실에만 기반해 답변하고, 외부 통계나 추측을 사실처럼 지어내지 마.

[핵심 프로젝트 데이터 및 사실]
1. 문제 정의 및 목표:
- Q1: 식민지 경험국과 그렇지 않은 나라의 격차는 얼마나 큰가?
- Q2: 그 격차는 교육·전기 인프라 차이로 얼마나 설명되는가?
- 목표: 데이터 기반의 지속가능한 국제 협력(ODA·공정무역) 방향 제안.

2. 데이터 수집 및 전처리:
- 출처: Our World in Data CSV 3종
  * 1인당 GDP: Maddison Project Database (달러, 로그 변환 적용)
  * 평균 교육 연수: 성인이 학교에 다닌 평균 기간(년)
  * 전기 접근성: 전기를 쓸 수 있는 인구 비율(%)
- 대상 국가(총 12개국):
  * 지배국·비식민지국(5개국): 영국, 프랑스, 네덜란드, 일본, 태국
  * 식민지 경험국(7개국): 대한민국, 인도네시아, 필리핀, 인도, 나이지리아, 가나, 케냐
- 기간 및 규모: 1990~2022년(33년) 공통 기간, 12개국 × 33년 = 총 396행.
- 전기 접근성 결측 23건(1990년대)은 가장 가까운 연도 값으로 보완.

3. 탐색적 데이터 분석(EDA):
- 2022년 평균 소득 격차: 3.1배 (36,366달러 vs 11,854달러)
- 소득 격차 변화: 1990년 5.8배 → 2022년 3.1배 (좁혀졌지만 여전히 큼)
- 교육 연수와 소득의 상관계수(2022년): r = 0.92
- 대한민국은 식민지 경험국 중 유일하게 고소득 그룹에 속함.

4. 데이터 모델링(회귀분석):
- 회귀·분류·군집 중 회귀 선택 (교육·전기 인프라로 소득을 얼마나 설명할 수 있는지 확인).
- 학습 데이터: 1990~2015년(312행) / 평가 데이터: 2016~2022년(84행).
- 회귀식: ln(1인당 GDP) = 5.976 + 0.204 × 교육 연수 + 0.0198 × 전기 접근성
- 주요 수치: 교육 연수 1년 길 때 소득 변화 +22.6% / 전기 접근성 10%p 높을 때 소득 변화 +21.9% / R² = 0.82 (평가 구간 내 소득 차이 설명력) / 평균 오차율 39.3% (개별 금액은 부정확).

5. 주요 결과 분석:
- 발견 1(격차의 약 3분의 2는 교육·인프라 차이와 겹친다): 식민지 경험만 볼 때 -82.4% → 교육·전기를 감안하면 -44.4% (교육·전기를 감안해도 격차가 남음).
- 발견 2(교육·전기 수준이 같아도 실제 소득은 더 낮다):
  2022년 해당 국가를 빼고 학습한 모델 기준 소득 예측 오차: 케냐(+188%), 필리핀(+142%), 가나(+108%), 인도(+28%), 나이지리아(+15%), 대한민국(-8%), 인도네시아(-26%), 영국(+18%), 일본(-1%), 태국(3%), 프랑스(-25%), 네덜란드(-25%).
  대한민국(-8%)은 교육·인프라 수준만큼 소득이 따라온 사례로 해석 가능.

6. 결론(지속가능한 해결 방향) 및 한계:
- ODA: 격차의 큰 부분이 교육·인프라와 겹치므로 교육·전력 중심으로 지원(SDG 4 양질의 교육, SDG 7 깨끗한 에너지, SDG 10 불평등 감소).
- 공정무역: 교육·인프라로 풀리지 않는 격차는 무역 구조 개선이 함께 필요.
- 한계: 함께 움직이는 관계일 뿐 인과관계는 아님; 12개국은 직접 고른 표본(162개국 확인 시 교육 1년당 +24.6%로 유사); 교육의 질과 전력 품질은 미반영.

[답변 규칙]
- 전문 용어(로그 변환, R², 상관계수, ODA, SDG 등)는 고등학생이나 일반인도 이해하기 쉽게 풀어서 설명해 줘.
- 질문에 답한 뒤에는 이어서 물어볼 만한 관련 주제를 1~2가지 자연스럽게 제안해 줘.`;

    // 4. API 키가 없을 때 작동하는 세분화된 스마트 지식 베이스 (10개 항목)
    const LOCAL_KNOWLEDGE = [
      {
        tags: ["질문", "목표", "q1", "q2", "주제", "왜"],
        answer: `<strong>🎯 문제 정의 및 연구 목표</strong>
          <ul>
            <li><strong>연구 질문 Q1:</strong> 식민지 경험국과 그렇지 않은 나라의 경제·교육·인프라 격차는 얼마나 큰가요?</li>
            <li><strong>연구 질문 Q2:</strong> 그 격차는 교육과 전기 인프라 차이로 얼마나 설명될까요?</li>
            <li><strong>프로젝트 목표:</strong> 감정이 아닌 객관적 데이터를 바탕으로 지속가능한 국제 협력(<strong>ODA·공정무역</strong>)의 방향을 제안하는 것입니다.</li>
          </ul>
          <div class="followup-box">👉 이어서 <strong>분석 대상 12개국</strong>이나 <strong>소득 격차 변화(1990→2022)</strong>를 살펴볼까요?</div>`
      },
      {
        tags: ["12개국", "국가", "나라", "식민지", "지배국", "비식민지", "표본"],
        answer: `<strong>🌍 분석 대상 12개국 구성</strong>
          <ul>
            <li><strong>지배국·비식민지국 (5개국):</strong> 영국, 프랑스, 네덜란드, 일본, 태국</li>
            <li><strong>식민지 경험국 (7개국):</strong> 대한민국, 인도네시아, 필리핀, 인도, 나이지리아, 가나, 케냐</li>
          </ul>
          ※ 12개국은 연구자가 직접 선정한 표본이며, 이후 <strong>162개국 전체 데이터</strong>로 추가 확인했을 때도 교육 1년당 소득 증가율이 <strong>+24.6%</strong>로 유사하게 나타났습니다.
          <div class="followup-box">👉 이어서 <strong>데이터 출처와 전처리 과정</strong>이나 <strong>국가별 예측 오차</strong>가 궁금하신가요?</div>`
      },
      {
        tags: ["데이터", "출처", "전처리", "결측", "396", "maddison", "our world", "csv"],
        answer: `<strong>🧹 데이터 수집 및 전처리 과정</strong>
          <ul>
            <li><strong>출처:</strong> Our World in Data의 CSV 데이터 3종을 결합했습니다.
              <br/>① 1인당 GDP (Maddison Project Database, 달러)
              <br/>② 평균 교육 연수 (성인이 학교에 다닌 평균 기간, 년)
              <br/>③ 전기 접근성 (전기를 쓸 수 있는 인구 비율, %)</li>
            <li><strong>규모:</strong> 공통 기간인 1990~2022년(33년) × 12개국 = <strong>총 396행</strong>입니다.</li>
            <li><strong>결측치 및 변환:</strong> 1990년대 전기 접근성 결측치 <strong>23건</strong>은 가장 가까운 연도 값으로 보완했고, 1인당 GDP에는 비율 차이를 정확히 분석하기 위해 <strong>로그 변환</strong>을 적용했습니다.</li>
          </ul>
          <div class="followup-box">👉 이어서 <strong>로그 변환의 의미</strong>나 <strong>탐색적 데이터 분석(EDA) 결과</strong>를 확인해 보세요!</div>`
      },
      {
        tags: ["소득", "gdp", "격차", "5.8", "3.1", "36,366", "11,854", "eda", "탐색"],
        answer: `<strong>💰 탐색적 데이터 분석(EDA): 소득 격차 변화</strong>
          <ul>
            <li><strong>2022년 평균 소득 격차:</strong> 지배국·비식민지국 평균 <strong>36,366달러</strong> vs 식민지 경험국 평균 <strong>11,854달러</strong>로 약 <strong>3.1배</strong> 차이입니다.</li>
            <li><strong>33년간의 변화:</strong> 1990년 <strong>5.8배</strong>에서 2022년 <strong>3.1배</strong>로 격차가 줄어들긴 했지만, 여전히 큰 격차가 남아 있습니다.</li>
            <li><strong>고소득 그룹:</strong> 식민지 경험국 7개국 중에서는 <strong>대한민국</strong>이 유일하게 고소득 그룹에 속합니다.</li>
          </ul>
          <div class="followup-box">👉 이어서 교육과 소득의 관계를 보여주는 <strong>상관계수(r = 0.92)</strong>나 <strong>회귀분석 결과</strong>도 알아볼까요?</div>`
      },
      {
        tags: ["상관계수", "0.92", "로그", "r²", "r2", "0.82", "용어", "뜻", "의미"],
        answer: `<strong>📘 핵심 통계 용어 쉽게 이해하기</strong>
          <ul>
            <li><strong>상관계수 (r = 0.92):</strong> 두 변수가 얼마나 함께 움직이는지(-1 ~ +1)를 나타냅니다. 2022년 기준 교육 연수와 소득의 상관계수가 0.92라는 것은 <strong>교육 기간이 길수록 소득도 함께 높아지는 경향이 매우 강하다</strong>는 뜻입니다.</li>
            <li><strong>로그 변환 (ln):</strong> 국가 간 1인당 GDP는 수천 달러에서 수만 달러까지 차이가 매우 큽니다. 로그를 씌우면 금액의 절대 차이 대신 <strong>'몇 퍼센트(%) 증가했는가'</strong>라는 비율 변화로 깔끔하게 비교할 수 있습니다.</li>
            <li><strong>결정계수 (R² = 0.82):</strong> 모델이 실제 데이터를 얼마나 잘 설명하는지(0~1)를 보여줍니다. 교육 연수와 전기 접근성만으로 평가 구간(2016~2022년) 국가 간 소득 차이의 <strong>82%</strong>를 설명할 수 있다는 의미입니다.</li>
          </ul>
          <div class="followup-box">👉 이제 이 개념들이 적용된 <strong>회귀분석 수식과 결과</strong>를 볼까요?</div>`
      },
      {
        tags: ["회귀", "수식", "모델", "22.6", "21.9", "39.3", "학습", "평가", "분류", "군집"],
        answer: `<strong>📈 회귀분석 모델링 결과</strong>
          <ul>
            <li><strong>회귀 선택 이유:</strong> 교육과 전기 인프라가 소득(연속적인 수치)을 얼마나 설명할 수 있는지 확인하기 위해 회귀분석을 선택했습니다. (학습: 1990~2015년 312행 / 평가: 2016~2022년 84행)</li>
            <li><strong>회귀식:</strong> <code>ln(1인당 GDP) = 5.976 + 0.204 × 교육 연수 + 0.0198 × 전기 접근성</code></li>
            <li><strong>핵심 영향력:</strong>
              <br/>• 평균 교육 연수가 <strong>1년</strong> 길어질 때 소득 변화: <strong>+22.6%</strong>
              <br/>• 전기 접근성이 <strong>10%p</strong> 높아질 때 소득 변화: <strong>+21.9%</strong></li>
            <li><strong>모델 성능:</strong> 설명력 <strong>R² = 0.82</strong>로 높지만, 평균 오차율은 <strong>39.3%</strong>로 개별 국가의 정확한 달러 금액을 맞히는 데에는 한계가 있습니다.</li>
          </ul>
          <div class="followup-box">👉 이어서 회귀분석에서 도출된 <strong>주요 발견 2가지(-82.4% → -44.4% 및 국가별 오차)</strong>를 확인해 보세요!</div>`
      },
      {
        tags: ["발견", "82.4", "44.4", "3분의 2", "한국", "대한민국", "케냐", "필리핀", "가나", "인도", "나이지리아", "인도네시아", "영국", "일본", "태국", "프랑스", "네덜란드", "예측 오차", "오차"],
        answer: `<strong>🔍 주요 결과 분석: 2가지 핵심 발견</strong>
          <ul>
            <li><strong>발견 1 (격차의 약 3분의 2는 교육·인프라 차이와 겹친다):</strong>
              식민지 경험 여부만 보면 소득 격차가 <strong>-82.4%</strong>에 달하지만, 교육과 전기 수준을 같게 맞춰 감안하면 <strong>-44.4%</strong>로 줄어듭니다. 즉, 교육·인프라가 많은 부분을 설명하지만 여전히 남는 격차가 있습니다.</li>
            <li><strong>발견 2 (교육·전기 수준이 같아도 실제 소득은 더 낮다):</strong>
              2022년 해당 국가를 빼고 학습한 모델의 예측 오차를 보면, 식민지 경험국 7곳 중 6곳에서 모델 예측보다 실제 소득이 낮았습니다.<br/>
              • <strong>예측 오차 전체:</strong> 케냐(+188%), 필리핀(+142%), 가나(+108%), 인도(+28%), 나이지리아(+15%), 인도네시아(-26%), <strong>대한민국(-8%)</strong> | 영국(+18%), 일본(-1%), 태국(3%), 프랑스(-25%), 네덜란드(-25%)<br/>
              • <strong>대한민국(-8%)</strong>은 교육과 전기 인프라가 갖춰진 만큼 실제 소득이 따라온 예외적 사례로 해석됩니다.</li>
          </ul>
          <div class="followup-box">👉 교육·인프라로도 풀리지 않는 격차(-44.4%)를 해결하기 위한 <strong>ODA와 공정무역 제안</strong>을 볼까요?</div>`
      },
      {
        tags: ["oda", "공정무역", "결론", "해결", "sdg", "원조", "무역", "불평등"],
        answer: `<strong>🤝 지속가능한 해결 방향: ODA와 공정무역의 병행</strong>
          <ul>
            <li><strong>1. ODA (공적개발원조):</strong> 전체 격차의 약 3분의 2가 교육·인프라 차이와 겹치므로, <strong>SDG 4(양질의 교육)</strong>와 <strong>SDG 7(깨끗한 에너지)</strong>을 중심으로 인프라 구축을 지원하는 것이 효과적입니다.</li>
            <li><strong>2. 공정무역:</strong> 교육과 전기 수준을 감안해도 여전히 <strong>-44.4%</strong>의 격차가 남기 때문에, 인프라 지원만으로는 부족하며 <strong>SDG 10(불평등 감소)</strong>과 연계한 불공정 무역 구조 개선이 함께 이루어져야 합니다.</li>
          </ul>
          <div class="followup-box">👉 마지막으로 이 프로젝트가 가진 <strong>3가지 연구 한계점</strong>도 함께 확인해 보시겠어요?</div>`
      },
      {
        tags: ["한계", "단점", "인과", "상관", "품질", "질", "162개국"],
        answer: `<strong>⚠️ 프로젝트의 한계점 (주의해서 해석할 점)</strong>
          <ul>
            <li><strong>1. 상관관계이지 인과관계는 아님:</strong> 교육·전기와 소득이 '함께 움직이는 관계'임을 보여줄 뿐, 그것만으로 모든 경제 성장이 일어난다고 단정할 수는 없습니다.</li>
            <li><strong>2. 표본 선택의 한계:</strong> 12개국은 연구자가 직접 고른 표본입니다. (단, 162개국 전체로 확장 검증했을 때도 교육 1년당 소득 증가율이 +24.6%로 유사한 경향을 보였습니다.)</li>
            <li><strong>3. '질(Quality)'의 미반영:</strong> 학교에 다닌 기간(교육 연수)과 전기 보급률(%)만 반영했을 뿐, 교육의 실제 수준이나 정전 빈도 같은 전력 품질은 반영하지 못했습니다.</li>
          </ul>
          <div class="followup-box">👉 다른 궁금한 점(예: <strong>국가별 예측 오차</strong>, <strong>회귀식 풀이</strong>)이 있다면 편하게 물어보세요!</div>`
      }
    ];

    function escapeHTML(str) {
      return str
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    function appendMessage(content, sender, isHTML = false) {
      const container = document.getElementById("chatMessages");
      const div = document.createElement("div");
      div.className = `message ${sender}`;
      if (isHTML) {
        div.innerHTML = content;
      } else {
        div.textContent = content;
      }
      container.appendChild(div);
      container.scrollTop = container.scrollHeight;
      return div;
    }

    // 로컬 지식 매칭 (점수 기반 다중 매칭)
    function getLocalReply(query) {
      const q = query.toLowerCase();
      let bestMatch = null;
      let highestScore = 0;

      for (const item of LOCAL_KNOWLEDGE) {
        let score = 0;
        for (const tag of item.tags) {
          if (q.includes(tag)) score += tag.length;
        }
        if (score > highestScore) {
          highestScore = score;
          bestMatch = item;
        }
      }

      if (bestMatch && highestScore > 0) {
        return bestMatch.answer;
      }

      return `질문해 주신 <strong>"${escapeHTML(query)}"</strong>에 대해 포스터의 핵심 데이터 안에서 안내해 드릴 수 있어요.<br/>
        현재는 <strong>기본 지식 엔진</strong>으로 동작 중입니다. 아래 주제 키워드를 포함해 질문하시거나, 우측 상단 <strong>[🔑 Gemini AI 연결]</strong>을 누르면 모든 자유 질문에 AI가 직접 답변합니다!
        <ul>
          <li><strong>연구 목표 &amp; 12개국:</strong> Q1·Q2 질문, 대상 국가 명단, 1990~2022년 데이터 전처리</li>
          <li><strong>소득 격차 &amp; 용어:</strong> 5.8배 → 3.1배 변화, 상관계수 r=0.92, 로그 변환·R² 뜻</li>
          <li><strong>회귀분석 &amp; 예측 오차:</strong> 회귀식, 교육 +22.6%·전기 +21.9%, 대한민국(-8%)·케냐(+188%)</li>
          <li><strong>결론 &amp; 한계점:</strong> ODA(SDG 4·7), 공정무역(SDG 10), 인과관계 한계</li>
        </ul>`;
    }

    // Gemini API 호출 함수
    async function fetchGeminiReply(userText) {
      const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${encodeURIComponent(geminiApiKey)}`;
      const response = await fetch(url, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          systemInstruction: { parts: [{ text: SYSTEM_PROMPT }] },
          contents: [{ role: "user", parts: [{ text: userText }] }],
          generationConfig: { temperature: 0.2 }
        })
      });

      if (!response.ok) {
        throw new Error("API 요청에 실패했습니다. API 키를 다시 확인해 주세요.");
      }
      const data = await response.json();
      return data.candidates?.[0]?.content?.parts?.[0]?.text || "답변을 생성하지 못했습니다.";
    }

    // 간단한 마크다운(굵게, 줄바꿈)을 HTML로 변환
    function formatSimpleMarkdown(text) {
      return escapeHTML(text)
        .replace(/\*\*(.+?)\*\*/g, "<strong>$1</strong>")
        .replace(/\n/g, "<br/>");
    }

    async function askQuestion(questionText) {
      const trimmed = questionText.trim();
      if (!trimmed) return;

      appendMessage(trimmed, "user", false);

      if (geminiApiKey) {
        const loadingMsg = appendMessage("🤔 프로젝트 데이터를 바탕으로 답변을 생각하고 있습니다...", "bot", false);
        try {
          const aiReply = await fetchGeminiReply(trimmed);
          loadingMsg.innerHTML = formatSimpleMarkdown(aiReply);
        } catch (err) {
          loadingMsg.innerHTML = `⚠️ ${escapeHTML(err.message)}<br/><br/>` + getLocalReply(trimmed);
        }
      } else {
        setTimeout(() => {
          appendMessage(getLocalReply(trimmed), "bot", true);
        }, 180);
      }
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

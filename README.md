<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>우노 슈퍼 카카오스 카드 게임</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* 기본 세팅 */
        html, body {
            background-color: #120904 !important;
            margin: 0 !important;
            padding: 0 !important;
            width: 100vw;
            height: 100vh;
            overflow: hidden;
            user-select: none;
            -webkit-user-select: none;
            font-family: 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif;
        }

        /* 🪵 나무 탁자 필드 배경 */
        .wood-table-bg {
            background: 
                radial-gradient(circle at 50% 50%, rgba(0, 0, 0, 0.3) 0%, rgba(0, 0, 0, 0.95) 100%),
                repeating-linear-gradient(0deg, rgba(255, 255, 255, 0.02) 0px, rgba(255, 255, 255, 0.02) 1px, transparent 1px, transparent 18px),
                linear-gradient(135deg, #42210b 0%, #291406 50%, #170b03 100%);
            box-shadow: inset 0 0 100px rgba(0, 0, 0, 0.9);
        }

        /* 🎴 카드 비주얼 */
        .card-wrapper {
            perspective: 1000px;
            width: 76px;
            height: 114px;
            transition: transform 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            flex-shrink: 0;
        }
        .card-inner {
            width: 100%;
            height: 100%;
            border-radius: 10px;
            box-shadow: 0 6px 16px rgba(0, 0, 0, 0.7), inset 0 0 0 3px #ffffff;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            padding: 5px;
            position: relative;
            box-sizing: border-box;
            background-color: #ffffff;
            overflow: hidden;
        }

        /* 카드 색상 */
        .card-red { background: linear-gradient(145deg, #f02d29 0%, #c91814 100%); }
        .card-blue { background: linear-gradient(145deg, #0066eb 0%, #003e91 100%); }
        .card-green { background: linear-gradient(145deg, #00b847 0%, #007d2f 100%); }
        .card-yellow { background: linear-gradient(145deg, #ffd41f 0%, #e6b400 100%); }
        .card-wild { background: radial-gradient(circle, #2b2b2b 0%, #0a0a0a 100%); }
        .card-swap { background: linear-gradient(135deg, #00b09b 0%, #96c93d 100%); }
        .card-bomb { background: linear-gradient(135deg, #59000f 0%, #0a0002 100%); }
        .card-speed { background: linear-gradient(135deg, #ff0844 0%, #ffb199 100%); }
        .card-gift { background: linear-gradient(135deg, #30cfd0 0%, #330867 100%); }
        .card-draw1000 { background: radial-gradient(circle, #9d3be8 0%, #1a0033 100%); }

        .card-inner-oval {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%) rotate(-28deg);
            width: 78%;
            height: 84%;
            background: #ffffff;
            border-radius: 50% / 42%;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: inset 0 2px 5px rgba(0,0,0,0.2), 0 3px 6px rgba(0,0,0,0.35);
            border: 2px solid rgba(255,255,255,0.9);
        }
        .oval-wild-4color {
            background: conic-gradient(#e52521 0deg 90deg, #0051ba 90deg 180deg, #fecb00 180deg 270deg, #00a03e 270deg 360deg) !important;
            border: 3px solid #ffffff !important;
        }
        .card-number-text {
            font-family: 'Impact', 'Arial Black', sans-serif;
            font-style: italic;
            font-weight: 900;
            color: #ffffff;
            text-shadow: 2.5px 2.5px 0px #000, -1px -1px 0 #000, 1px -1px 0 #000, -1px 1px 0 #000;
            line-height: 1;
            transform: rotate(28deg);
        }
        .card-red .card-number-text { color: #e52521; text-shadow: 2px 2px 0px #000; }
        .card-blue .card-number-text { color: #0051ba; text-shadow: 2px 2px 0px #000; }
        .card-green .card-number-text { color: #00a03e; text-shadow: 2px 2px 0px #000; }
        .card-yellow .card-number-text { color: #fecb00; text-shadow: 2px 2px 0px #000, -1px -1px 0 #000; }
        .card-corner-text {
            font-family: 'Impact', 'Arial Black', sans-serif;
            font-size: 11px;
            font-weight: 900;
            color: #ffffff;
            text-shadow: 1.5px 1.5px 0 #000;
            z-index: 2;
        }
        .card-player:hover {
            transform: translateY(-26px) scale(1.15);
            z-index: 50;
            box-shadow: 0 12px 24px rgba(254, 203, 0, 0.5);
        }

        /* ✈️ 카드 날리기 애니메이션 */
        .flying-card {
            position: fixed;
            z-index: 100;
            pointer-events: none;
            transition: all 0.38s cubic-bezier(0.22, 1, 0.36, 1);
        }
        @keyframes cardLandBounce {
            0% { transform: scale(1.25) rotate(12deg); }
            60% { transform: scale(0.95) rotate(-4deg); }
            100% { transform: scale(1) rotate(0deg); }
        }
        .animate-card-land { animation: cardLandBounce 0.35s ease-out; }
        .glow-red { box-shadow: 0 0 25px 6px rgba(229, 37, 33, 0.85); border-radius: 12px; }
        .glow-blue { box-shadow: 0 0 25px 6px rgba(0, 81, 186, 0.85); border-radius: 12px; }
        .glow-green { box-shadow: 0 0 25px 6px rgba(0, 160, 62, 0.85); border-radius: 12px; }
        .glow-yellow { box-shadow: 0 0 25px 6px rgba(254, 203, 0, 0.85); border-radius: 12px; }

        .card-back {
            background: #111111;
            border: 3px solid #ffffff;
            border-radius: 10px;
            box-shadow: 0 6px 14px rgba(0,0,0,0.6);
            display: flex;
            align-items: center;
            justify-content: center;
            height: 100%;
            width: 100%;
        }
        .card-back-inner {
            width: 80%;
            height: 80%;
            background: #e52521;
            border-radius: 50% / 40%;
            transform: rotate(-28deg);
            display: flex;
            align-items: center;
            justify-content: center;
            border: 2px solid #fecb00;
        }
        .card-back-text {
            font-family: 'Impact', sans-serif;
            font-style: italic;
            color: #fecb00;
            font-size: 20px;
            font-weight: 900;
            text-shadow: 2px 2px 0 #000;
        }

        @keyframes introCardFlip {
            0% { transform: perspective(800px) rotateY(90deg) scale(0.3); opacity: 0; }
            50% { transform: perspective(800px) rotateY(-15deg) scale(1.1); opacity: 1; }
            100% { transform: perspective(800px) rotateY(0deg) scale(1); opacity: 1; }
        }
        .animate-intro-card { animation: introCardFlip 1.2s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards; }
        @keyframes sirenFlash {
            0%, 100% { background-color: rgba(239, 68, 68, 0.35); }
            50% { background-color: rgba(59, 130, 246, 0.35); }
        }
        .siren-active { animation: sirenFlash 0.5s infinite; }

        @media (max-width: 640px) {
            .card-wrapper { width: 60px; height: 90px; }
        }
    </style>
</head>
<body class="font-sans text-white h-screen w-screen overflow-hidden flex flex-col justify-between relative">

    <!-- 사이렌 반짝임 -->
    <div id="overlay-siren" class="fixed inset-0 pointer-events-none z-40 hidden"></div>

    <!-- 🎬 인트로 오버레이 -->
    <div id="intro-overlay" class="fixed inset-0 z-50 bg-gradient-to-br from-amber-950 via-slate-900 to-black flex flex-col items-center justify-center p-6 text-center">
        <div id="intro-step1" class="flex flex-col items-center justify-center h-full w-full">
            <button id="btn-play-intro" class="bg-gradient-to-r from-yellow-400 to-yellow-600 text-red-950 font-black text-5xl md:text-6xl px-16 py-8 rounded-full shadow-[0_0_60px_rgba(254,203,0,0.8)] hover:scale-110 hover:shadow-[0_0_80px_rgba(254,203,0,1)] transition-all duration-300 animate-pulse border-4 border-white mb-8">
                ▶ 시작하기
            </button>
        </div>
        <div id="intro-step2" class="hidden flex-col items-center justify-center w-full h-full">
            <div class="relative mb-6 animate-intro-card">
                <div class="flex gap-2 justify-center mb-4">
                    <div class="card-wrapper transform -rotate-12 card-red"><div class="card-inner flex items-center justify-center font-black text-2xl">U</div></div>
                    <div class="card-wrapper transform rotate-6 card-yellow"><div class="card-inner flex items-center justify-center font-black text-2xl text-slate-900">N</div></div>
                    <div class="card-wrapper transform -rotate-6 card-blue"><div class="card-inner flex items-center justify-center font-black text-2xl">O</div></div>
                </div>
                <div class="bg-yellow-400 text-red-950 font-black text-3xl md:text-5xl px-8 py-3 rounded-3xl shadow-2xl tracking-widest border-4 border-white inline-block">
                    SUPER CHAOS UNO
                </div>
            </div>
        </div>
    </div>

    <!-- 2. 컷씬 모달 -->
    <div id="modal-cutscene" class="fixed inset-0 z-[60] bg-black/85 flex items-center justify-center flex-col transition-opacity duration-300 hidden">
        <div id="cutscene-icon" class="text-8xl mb-4 animate-bounce">💥</div>
        <h2 id="cutscene-title" class="text-4xl font-extrabold text-yellow-400 mb-2 drop-shadow-lg text-center">특수 효과 발동!</h2>
        <p id="cutscene-desc" class="text-lg text-gray-200 text-center">이벤트가 일어났습니다.</p>
    </div>

    <!-- 커스텀 메시지(Alert 대체) 모달 -->
    <div id="modal-message" class="fixed inset-0 z-[70] bg-black/80 flex items-center justify-center p-4 hidden">
        <div class="bg-slate-800 p-6 rounded-3xl border-2 border-yellow-400 text-center max-w-sm w-full shadow-2xl">
            <h3 class="text-lg font-bold text-white mb-5 leading-relaxed" id="message-text">메시지</h3>
            <button id="btn-close-message" class="w-full bg-yellow-400 hover:bg-yellow-500 text-slate-900 font-bold py-3 rounded-xl shadow-lg">확인</button>
        </div>
    </div>

    <!-- 3. 메인 홈 화면 -->
    <div id="view-home" class="fixed inset-0 z-20 bg-gradient-to-br from-slate-900 via-amber-950 to-slate-900 flex flex-col items-center justify-center p-6 text-center overflow-y-auto">
        <div class="max-w-md w-full bg-slate-800/90 backdrop-blur-md p-8 rounded-3xl border-2 border-yellow-400/50 shadow-2xl flex flex-col items-center">
            <h1 class="text-3xl font-black text-yellow-400 mb-2 drop-shadow-md">우노 슈퍼 카카오스</h1>
            <p class="text-gray-300 text-sm mb-8">로컬 1기기 & 실시간 멀티플레이 지원</p>

            <div class="w-full space-y-3">
                <button id="btn-resume-game" class="hidden w-full bg-green-500 hover:bg-green-400 text-slate-900 font-extrabold py-3.5 rounded-2xl shadow-lg transition transform hover:-translate-y-0.5 text-lg flex items-center justify-center gap-2 mb-4">
                    <i class="fa-solid fa-play"></i> ▶ 진행중인 게임 이어서 하기
                </button>
                <button id="btn-local-play" class="w-full bg-yellow-400 hover:bg-yellow-300 text-slate-900 font-bold py-3.5 rounded-2xl shadow-md transition flex items-center justify-center gap-2">
                    <i class="fa-solid fa-mobile-screen"></i> 1기기 로컬 플레이 (AI/친구)
                </button>
                <button id="btn-online-play" class="w-full bg-blue-500 hover:bg-blue-400 text-white font-bold py-3.5 rounded-2xl shadow-md transition flex items-center justify-center gap-2">
                    <i class="fa-solid fa-globe"></i> 여러 기기 온라인 멀티플레이
                </button>
                <button id="btn-open-rules" class="w-full bg-slate-700 hover:bg-slate-600 text-white font-bold py-3 rounded-2xl transition flex items-center justify-center gap-2 mt-4">
                    <i class="fa-solid fa-book-open"></i> 게임 규칙 보기
                </button>
                <button id="btn-share-qr" class="w-full bg-pink-500 hover:bg-pink-400 text-white font-bold py-3 rounded-2xl transition flex items-center justify-center gap-2 mt-2">
                    <i class="fa-solid fa-link"></i> 링크 및 QR 공유하기 (Padlet 등)
                </button>
            </div>
        </div>
    </div>

    <!-- 📜 게임 규칙 모달 -->
    <div id="modal-rules" class="fixed inset-0 z-30 bg-black/85 flex items-center justify-center p-4 hidden">
        <div class="bg-slate-800 rounded-3xl p-6 border-2 border-yellow-400 w-full max-w-md shadow-2xl max-h-[85vh] flex flex-col">
            <h2 class="text-2xl font-black text-yellow-400 mb-4 text-center">📜 우노 슈퍼 카카오스 규칙</h2>
            <div class="overflow-y-auto space-y-3 text-sm text-gray-200 pr-2 mb-5 leading-relaxed">
                <div class="bg-slate-900/80 p-3 rounded-xl border border-slate-700">
                    <span class="font-bold text-yellow-400">1. 기본 & 콤보 다중 제출:</span><br>
                    바닥 카드와 같은 색이나 같은 숫자/기호를 낼 수 있습니다. 내 손에 <strong>같은 숫자(기호)의 카드가 여러 장 있으면 한 번에 모두 제출</strong>됩니다!
                </div>
                <div class="bg-slate-900/80 p-3 rounded-xl border border-slate-700">
                    <span class="font-bold text-red-400">2. 무한 공격 중첩:</span><br>
                    <code>+2</code>, <code>+4</code>, <code>+5 ~ +1000</code> 공격 카드는 다른 <code>+</code> 공격 카드로 방어하며 중첩시킬 수 있습니다!
                </div>
                <div class="bg-slate-900/80 p-3 rounded-xl border border-slate-700">
                    <span class="font-bold text-pink-400">3. 특수 모드 카드:</span><br>
                    • <strong>💣 시한폭탄:</strong> 즉시 +10장 폭탄 공격이 발동합니다.<br>
                    • <strong>🔄 손체인지:</strong> 다음 사람과 내 카드 전체를 바꿉니다.<br>
                    • <strong>⚡ 스피드 백어택:</strong> 진행 방향이 즉시 반전됩니다.<br>
                    • <strong>🎁 럭키 선물상자:</strong> 전체 드로우 / 내 드로우 / 카드 뺏기 중 무작위 발동!
                </div>
                <div class="bg-slate-900/80 p-3 rounded-xl border border-slate-700">
                    <span class="font-bold text-blue-400">4. 온라인 멀티플레이 방법:</span><br>
                    방장이 <strong>[새로운 방 만들기]</strong>로 4자리 방 번호를 생성하면, 친구들이 각자 기기에서 해당 4자리 방 번호를 입력해 입장합니다.
                </div>
            </div>
            <button class="btn-cancel-modal w-full bg-yellow-400 text-slate-900 font-extrabold py-3 rounded-xl" data-target="modal-rules">닫기</button>
        </div>
    </div>

    <!-- 4. 로컬 게임 설정 모달 -->
    <div id="modal-setup-local" class="fixed inset-0 z-30 bg-black/85 flex items-center justify-center p-4 hidden">
        <div class="bg-slate-800 rounded-3xl p-6 border-2 border-slate-600 w-full max-w-md shadow-2xl">
            <h2 class="text-2xl font-black text-yellow-400 mb-5 text-center">🎮 로컬 게임 설정</h2>
            
            <div class="mb-4">
                <select id="select-mode-local" class="w-full bg-slate-700 text-white font-bold p-3 rounded-xl border border-slate-500 outline-none">
                    <option value="plus100">💥 +100 카카오스 (+2 ~ +1000 폭탄)</option>
                    <option value="classic">🔥 클래식 오리지널</option>
                    <option value="bomb">💣 시한폭탄 모드</option>
                    <option value="swap">🔄 손체인지 모드</option>
                    <option value="speed">⚡ 스피드 백어택 모드</option>
                    <option value="gift">🎁 럭키 선물상자 모드</option>
                </select>
            </div>

            <div class="mb-4">
                <div class="flex gap-2">
                    <button id="btn-type-bot" class="btn-opponent-local flex-1 bg-yellow-500 text-slate-900 font-bold py-2.5 rounded-xl border border-slate-500" data-type="bot">🤖 AI 봇</button>
                    <button id="btn-type-human" class="btn-opponent-local flex-1 bg-slate-700 text-white font-bold py-2.5 rounded-xl border border-slate-500" data-type="human">👥 1기기 패스</button>
                    <button id="btn-type-auto" class="btn-opponent-local flex-1 bg-slate-700 text-white font-bold py-2.5 rounded-xl border border-slate-500" data-type="auto">📺 자동관전</button>
                </div>
            </div>

            <div class="mb-4">
                <label class="block text-sm font-bold text-gray-300 mb-2">인원 (2~6명)</label>
                <div class="grid grid-cols-5 gap-1.5" id="local-player-counts">
                    <button class="btn-pcount-local bg-yellow-500 text-slate-900 font-bold py-2 rounded-xl" data-count="2">2명</button>
                    <button class="btn-pcount-local bg-slate-700 text-white font-bold py-2 rounded-xl" data-count="3">3명</button>
                    <button class="btn-pcount-local bg-slate-700 text-white font-bold py-2 rounded-xl" data-count="4">4명</button>
                    <button class="btn-pcount-local bg-slate-700 text-white font-bold py-2 rounded-xl" data-count="5">5명</button>
                    <button class="btn-pcount-local bg-slate-700 text-white font-bold py-2 rounded-xl" data-count="6">6명</button>
                </div>
            </div>

            <div class="mb-6">
                <label class="block text-sm font-bold text-gray-300 mb-2">닉네임 및 화면잠금 PIN (선택)</label>
                <div id="local-names-container" class="space-y-2 max-h-36 overflow-y-auto pr-1"></div>
            </div>

            <div class="flex gap-3">
                <button class="btn-cancel-modal flex-1 bg-gray-600 text-white font-bold py-3 rounded-xl" data-target="modal-setup-local">취소</button>
                <button id="btn-launch-local" class="flex-1 bg-yellow-500 text-slate-900 font-extrabold py-3 rounded-xl shadow-lg">게임 시작!</button>
            </div>
        </div>
    </div>

    <!-- 🌐 온라인 멀티플레이 로비 (무설정 P2P 서버) -->
    <div id="modal-online-lobby" class="fixed inset-0 z-30 bg-black/85 flex items-center justify-center p-4 hidden">
        <div class="bg-slate-800 rounded-3xl p-6 border-2 border-blue-400 w-full max-w-md shadow-2xl flex flex-col">
            <h2 class="text-2xl font-black text-blue-400 mb-2 text-center"><i class="fa-solid fa-globe"></i> 온라인 멀티플레이</h2>
            <p class="text-xs text-gray-300 text-center mb-5">별도 등록 없이 방 번호만으로 친구와 즉시 연결됩니다!</p>
            
            <div class="mb-5">
                <label class="block text-sm font-bold text-gray-300 mb-1">내 닉네임</label>
                <input type="text" id="input-online-name" value="플레이어" maxlength="10" class="w-full bg-slate-700 text-white font-bold p-3 rounded-xl border border-slate-500 outline-none focus:border-blue-400">
            </div>

            <!-- 방 번호로 입장하기 -->
            <div class="bg-slate-900/90 p-4 rounded-2xl border border-slate-600 mb-5">
                <label class="block text-sm font-bold text-yellow-400 mb-2"><i class="fa-solid fa-right-to-bracket"></i> 친구 방에 참여하기</label>
                <div class="flex gap-2">
                    <input type="tel" id="input-join-room-id" maxlength="4" placeholder="방 번호 4자리" class="flex-1 bg-slate-800 text-center text-white font-black text-xl tracking-widest p-3 rounded-xl border border-slate-500 outline-none focus:border-yellow-400">
                    <button id="btn-join-room-by-code" class="bg-green-500 hover:bg-green-400 text-slate-900 font-black px-5 py-3 rounded-xl shadow-lg whitespace-nowrap">
                        참여하기
                    </button>
                </div>
                <p id="online-connect-status" class="text-xs text-blue-300 mt-2 hidden text-center animate-pulse">서버에 연결 중입니다...</p>
            </div>

            <div class="flex gap-3">
                <button class="btn-cancel-modal flex-1 bg-gray-600 hover:bg-gray-500 text-white font-bold py-3.5 rounded-xl" data-target="modal-online-lobby">나가기</button>
                <button id="btn-open-create-room" class="flex-1 bg-blue-500 hover:bg-blue-400 text-white font-extrabold py-3.5 rounded-xl shadow-lg">새로운 방 만들기</button>
            </div>
        </div>
    </div>

    <!-- 🌐 방 만들기 설정 -->
    <div id="modal-create-room" class="fixed inset-0 z-40 bg-black/90 flex items-center justify-center p-4 hidden">
        <div class="bg-slate-800 rounded-3xl p-6 border-2 border-blue-400 w-full max-w-sm shadow-2xl">
            <h2 class="text-xl font-black text-white mb-5 text-center">온라인 방 생성 설정</h2>
            <div class="mb-4">
                <label class="block text-sm font-bold text-gray-300 mb-1">게임 모드</label>
                <select id="select-mode-online" class="w-full bg-slate-700 text-white font-bold p-3 rounded-xl border border-slate-500 outline-none">
                    <option value="plus100">💥 +100 카카오스 (+2 ~ +1000 폭탄)</option>
                    <option value="classic">🔥 클래식 오리지널</option>
                    <option value="bomb">💣 시한폭탄 모드</option>
                    <option value="swap">🔄 손체인지 모드</option>
                    <option value="speed">⚡ 스피드 백어택 모드</option>
                    <option value="gift">🎁 럭키 선물상자 모드</option>
                </select>
            </div>
            <div class="mb-6">
                <label class="block text-sm font-bold text-gray-300 mb-2">최대 인원 (2~6명)</label>
                <div class="grid grid-cols-5 gap-1.5" id="online-max-players">
                    <button class="btn-pcount-online bg-slate-700 text-white font-bold py-2 rounded-xl" data-count="2">2</button>
                    <button class="btn-pcount-online bg-slate-700 text-white font-bold py-2 rounded-xl" data-count="3">3</button>
                    <button class="btn-pcount-online bg-yellow-500 text-slate-900 font-bold py-2 rounded-xl" data-count="4">4</button>
                    <button class="btn-pcount-online bg-slate-700 text-white font-bold py-2 rounded-xl" data-count="5">5</button>
                    <button class="btn-pcount-online bg-slate-700 text-white font-bold py-2 rounded-xl" data-count="6">6</button>
                </div>
            </div>
            <div class="flex gap-3">
                <button class="btn-cancel-modal flex-1 bg-gray-600 text-white font-bold py-3 rounded-xl" data-target="modal-create-room">취소</button>
                <button id="btn-confirm-create-room" class="flex-1 bg-blue-500 hover:bg-blue-400 text-white font-extrabold py-3 rounded-xl">방 생성 완료</button>
            </div>
        </div>
    </div>

    <!-- 🌐 대기방 화면 -->
    <div id="modal-waiting-room" class="fixed inset-0 z-40 bg-black/95 flex items-center justify-center p-4 hidden">
        <div class="bg-slate-800 rounded-3xl p-6 border-2 border-blue-400 w-full max-w-sm shadow-2xl flex flex-col items-center">
            <span id="waiting-mode-badge" class="text-xs font-bold bg-blue-900 text-blue-200 px-3 py-1 rounded-full mb-2">모드</span>
            <h2 class="text-2xl font-black text-white mb-1">온라인 대기실</h2>
            <p class="text-3xl text-yellow-400 font-black tracking-widest my-2 bg-slate-900 px-6 py-2 rounded-2xl border border-yellow-400/50" id="waiting-room-info">----</p>
            
            <div class="flex gap-2 mb-5 w-full">
                <button id="btn-copy-room-id" class="flex-1 text-xs bg-slate-700 text-white py-2.5 rounded-xl hover:bg-slate-600 transition font-bold shadow"><i class="fa-solid fa-copy"></i> 방 번호 복사</button>
                <button id="btn-copy-invite-link" class="flex-1 text-xs bg-pink-600 text-white py-2.5 rounded-xl hover:bg-pink-500 transition font-bold shadow"><i class="fa-solid fa-link"></i> 초대 링크 복사</button>
            </div>
            
            <div class="w-full bg-slate-900 p-4 rounded-xl border border-slate-600 min-h-[150px] mb-6">
                <h3 class="text-yellow-400 font-bold mb-3 border-b border-slate-700 pb-1 flex justify-between">
                    <span>참가자 목록</span>
                    <span id="waiting-count"></span>
                </h3>
                <ul id="waiting-player-list" class="space-y-2 text-white font-semibold"></ul>
            </div>

            <div class="flex gap-3 w-full">
                <button id="btn-leave-room" class="flex-1 bg-gray-600 hover:bg-gray-500 text-white font-bold py-3 rounded-xl">방 나가기</button>
                <button id="btn-start-online" class="flex-1 bg-blue-500 hover:bg-blue-400 text-white font-extrabold py-3 rounded-xl hidden shadow-lg">게임 시작!</button>
            </div>
            <p id="waiting-guest-hint" class="text-xs text-gray-400 mt-3 hidden">방장이 게임을 시작할 때까지 기다려주세요...</p>
        </div>
    </div>

    <!-- 🔒 로컬 1기기 턴 패스 잠금 화면 (보안) -->
    <div id="overlay-lock-screen" class="fixed inset-0 z-[45] bg-black/95 flex flex-col items-center justify-center hidden p-6 text-center">
        <i class="fa-solid fa-lock text-6xl text-gray-500 mb-6"></i>
        <h2 id="lock-screen-title" class="text-3xl font-black text-yellow-400 mb-2">플레이어 차례</h2>
        <p class="text-gray-300 mb-6">기기를 넘겨받으셨다면 화면을 잠금 해제하세요.</p>
        
        <input type="password" id="input-unlock-pin" placeholder="PIN 번호 (설정 안했다면 빈칸)" class="w-full max-w-xs bg-slate-800 text-center text-white font-bold p-4 rounded-2xl border-2 border-slate-600 mb-6 text-xl tracking-[0.5em] outline-none focus:border-yellow-400">
        
        <button id="btn-unlock-turn" class="bg-yellow-500 hover:bg-yellow-400 text-slate-900 font-black py-4 px-12 rounded-2xl shadow-[0_0_20px_rgba(254,203,0,0.4)] text-xl w-full max-w-xs">
            확인 및 잠금 해제
        </button>
    </div>

    <!-- 5. 원목 게임 필드 -->
    <div id="view-game" class="wood-table-bg flex-1 flex flex-col justify-between p-3 relative hidden">
        <div class="flex justify-between items-center bg-black/60 backdrop-blur-md px-4 py-2 rounded-2xl border border-amber-900/60 shadow-lg relative z-10">
            <button id="btn-go-home" class="bg-amber-900/80 hover:bg-amber-800 text-amber-100 px-3 py-1.5 rounded-lg text-xs font-bold flex items-center gap-1 border border-amber-600/50">
                <i class="fa-solid fa-house"></i> 게임 숨기고 홈으로
            </button>
            <div id="game-mode-badge" class="text-xs font-black bg-yellow-400 text-slate-900 px-3 py-1 rounded-full shadow-md">
                +100 카카오스
            </div>
        </div>

        <!-- 상대방 덱 (상단) -->
        <div id="opponents-container" class="flex justify-around my-2 relative z-10"></div>

        <!-- 중앙 필드 (버림 더미) -->
        <div class="flex flex-col items-center justify-center my-auto relative z-10">
            <div class="flex items-center gap-3 mb-4">
                <div id="active-color-indicator" class="px-3 py-1 rounded-full text-xs font-black border-2 border-white shadow-lg bg-red-600 text-white">현재 색상: 빨강</div>
                <div id="stack-counter-badge" class="hidden px-4 py-1 rounded-full text-xs md:text-sm font-black bg-gradient-to-r from-red-600 to-orange-500 text-white border-2 border-yellow-300 shadow-xl animate-bounce">
                    🔥 +0장 중첩 중!
                </div>
            </div>

            <div class="flex items-center justify-center gap-10 relative">
                <div id="deck-pile" class="card-wrapper cursor-pointer transform hover:scale-105 transition active:scale-95" title="클릭하여 카드 뽑기">
                    <div class="card-back"><div class="card-back-inner"><span class="card-back-text">UNO</span></div></div>
                </div>
                <div id="discard-pile-wrapper" class="p-1 transition-all duration-300">
                    <div id="discard-pile" class="card-wrapper"></div>
                </div>
            </div>
        </div>

        <!-- 내 패 -->
        <div class="flex flex-col items-center relative z-10">
            <div id="status-message" class="text-center text-xs md:text-sm font-bold text-yellow-300 mb-2 min-h-[1.25rem] drop-shadow-md">
                카드를 제출하세요.
            </div>
            <div id="player-hand" class="flex justify-center items-center -space-x-7 hover:-space-x-3 transition-all duration-300 max-w-full overflow-x-auto p-3 h-[140px]"></div>
        </div>
    </div>

    <!-- 색상 선택 모달 -->
    <div id="modal-color-picker" class="fixed inset-0 z-50 bg-black/80 flex items-center justify-center p-4 hidden">
        <div class="bg-slate-800 p-6 rounded-3xl border-2 border-slate-600 text-center max-w-xs w-full">
            <h3 class="text-xl font-bold text-white mb-4">변경할 색상을 선택하세요</h3>
            <div class="grid grid-cols-2 gap-4">
                <button class="btn-select-color bg-red-500 text-white font-bold py-4 rounded-2xl shadow" data-color="red">빨강</button>
                <button class="btn-select-color bg-blue-500 text-white font-bold py-4 rounded-2xl shadow" data-color="blue">파랑</button>
                <button class="btn-select-color bg-green-500 text-white font-bold py-4 rounded-2xl shadow" data-color="green">초록</button>
                <button class="btn-select-color bg-yellow-400 text-slate-900 font-bold py-4 rounded-2xl shadow" data-color="yellow">노랑</button>
            </div>
        </div>
    </div>

    <!-- 승리/패배 모달 -->
    <div id="modal-game-over" class="fixed inset-0 z-50 bg-black/90 flex items-center justify-center p-4 hidden">
        <div class="bg-slate-800 p-8 rounded-3xl border-2 border-yellow-400 text-center max-w-sm w-full shadow-2xl">
            <div id="winner-icon" class="text-7xl mb-3">🏆</div>
            <h2 id="winner-title" class="text-3xl font-black text-yellow-400 mb-2">승리!</h2>
            <p id="winner-desc" class="text-gray-300 mb-6">우승하셨습니다.</p>
            <button id="btn-modal-restart" class="w-full bg-yellow-400 text-slate-900 font-black py-3 rounded-xl shadow-lg text-lg">
                홈으로 돌아가기
            </button>
        </div>
    </div>

    <!-- QR 코드 및 링크 공유 모달 -->
    <div id="modal-qr-share" class="fixed inset-0 z-50 bg-black/85 flex items-center justify-center p-4 hidden">
        <div class="bg-slate-800 rounded-3xl p-6 border-2 border-pink-400 w-full max-w-sm shadow-2xl flex flex-col items-center">
            <h2 class="text-2xl font-black text-pink-400 mb-2"><i class="fa-solid fa-link"></i> 게임 링크 공유</h2>
            <p class="text-gray-300 text-sm mb-4 text-center font-bold">아래 주소나 QR코드를 패들렛 등에 공유하세요!</p>
            <div class="w-full mb-3">
                <input type="text" id="input-share-url" readonly class="w-full bg-slate-900 text-yellow-400 font-bold text-sm p-3 rounded-xl border border-slate-600 outline-none text-center cursor-pointer" onclick="this.select()" title="클릭하여 전체 선택">
            </div>
            <div class="bg-white p-2 rounded-xl mb-4 flex items-center justify-center min-h-[160px] min-w-[160px] hidden" id="qr-container">
                <img id="qr-code-img" src="" alt="QR Code" class="w-36 h-36">
            </div>
            <div class="flex gap-3 w-full">
                <button class="btn-cancel-modal flex-1 bg-gray-600 hover:bg-gray-500 text-white font-bold py-3 rounded-xl" data-target="modal-qr-share">닫기</button>
                <button id="btn-copy-url" class="flex-2 bg-pink-500 hover:bg-pink-400 text-white font-bold py-3 px-6 rounded-xl shadow-lg">주소 복사</button>
            </div>
        </div>
    </div>

    <script>
        // --- 전역 변수 ---
        let playMode = 'local'; // 'local' or 'online'
        let isGameActive = false;
        
        // 로컬 상태
        let players = [];
        let playerNames = [];
        let playerPINs = [];
        let customNamesList = ['플레이어 1', '플레이어 2', '플레이어 3', '플레이어 4', '플레이어 5', '플레이어 6'];
        let customPINsList = ['', '', '', '', '', ''];
        let deck = [];
        let discardPile = [];
        let currentPlayer = 0;
        let direction = 1;
        let numPlayers = 2;
        let selectedMode = 'plus100';
        let opponentType = 'bot'; // bot, human(1pad), auto, online
        let activeColor = 'red';
        let accumulatedDrawPenalty = 0;
        let isProcessingBotTurn = false;
        let pendingWildCard = null;
        let isTurnLocked = false;
        
        // 온라인 상태 (PeerJS WebRTC P2P 무설정 서버)
        const PEER_PREFIX = 'uno-super-chaos-room-v2-';
        let peer = null;
        let isOnlineHost = false;
        let hostConn = null;
        let guestConns = {};
        let myPeerId = null;
        let currentRoomId = null;
        let onlinePlayersList = [];
        let myOnlineName = '플레이어';
        let onlineMaxPCount = 4;

        const modeLabels = {
            plus100: '💥 +100 카카오스',
            classic: '🔥 클래식 오리지널',
            bomb: '💣 시한폭탄 모드',
            swap: '🔄 손체인지 모드',
            speed: '⚡ 스피드 백어택',
            gift: '🎁 럭키 선물상자'
        };
        
        // --- 유틸리티 및 오디오 ---
        function speakText(text) {
            if ('speechSynthesis' in window) {
                window.speechSynthesis.cancel();
                const u = new SpeechSynthesisUtterance(text);
                u.lang = 'ko-KR'; u.pitch = 0.7; u.rate = 1.05;
                window.speechSynthesis.speak(u);
            }
        }
        function playCardSound() {
            try {
                const ctx = new (window.AudioContext || window.webkitAudioContext)();
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();
                osc.type = 'sine'; osc.frequency.setValueAtTime(420, ctx.currentTime);
                osc.frequency.exponentialRampToValueAtTime(840, ctx.currentTime + 0.08);
                gain.gain.setValueAtTime(0.3, ctx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.08);
                osc.connect(gain); gain.connect(ctx.destination);
                osc.start(); osc.stop(ctx.currentTime + 0.08);
            } catch(e) {}
        }
        function showMessage(msg) {
            document.getElementById('message-text').textContent = msg;
            document.getElementById('modal-message').classList.remove('hidden');
        }
        document.getElementById('btn-close-message').onclick = () => document.getElementById('modal-message').classList.add('hidden');

        function playCutscene(icon, title, desc, duration = 1800) {
            const cutModal = document.getElementById('modal-cutscene');
            document.getElementById('cutscene-icon').textContent = icon;
            document.getElementById('cutscene-title').textContent = title;
            document.getElementById('cutscene-desc').textContent = desc;
            cutModal.classList.remove('hidden');
            setTimeout(() => cutModal.classList.add('hidden'), duration);
        }

        function triggerSirenEffect() {
            const siren = document.getElementById('overlay-siren');
            siren.classList.remove('hidden');
            siren.classList.add('siren-active');
            setTimeout(() => {
                siren.classList.remove('siren-active');
                siren.classList.add('hidden');
            }, 2000);
        }

        function copyTextSafely(text, btnElement, originalHtml) {
            const tempInput = document.createElement('input');
            tempInput.value = text;
            document.body.appendChild(tempInput);
            tempInput.select();
            tempInput.setSelectionRange(0, 99999);
            try {
                if (navigator.clipboard && window.isSecureContext) {
                    navigator.clipboard.writeText(text);
                } else {
                    document.execCommand('copy');
                }
                if (btnElement) {
                    btnElement.innerHTML = '<i class="fa-solid fa-check"></i> 복사 완료!';
                    setTimeout(() => { btnElement.innerHTML = originalHtml; }, 2000);
                }
            } catch (e) {
                showMessage("복사된 내용: " + text);
            }
            document.body.removeChild(tempInput);
        }

        // --- 모달 닫기 공통 ---
        document.querySelectorAll('.btn-cancel-modal').forEach(btn => {
            btn.onclick = (e) => {
                const target = e.currentTarget.dataset.target;
                document.getElementById(target).classList.add('hidden');
            }
        });

        // --- 홈 화면 버튼 ---
        document.getElementById('btn-local-play').onclick = () => {
            document.getElementById('modal-setup-local').classList.remove('hidden');
        };
        document.getElementById('btn-online-play').onclick = () => {
            if (typeof Peer === 'undefined') {
                showMessage("네트워크 연결 상태를 확인해주세요. (PeerJS 로드 실패)");
                return;
            }
            document.getElementById('online-connect-status').classList.add('hidden');
            document.getElementById('modal-online-lobby').classList.remove('hidden');
        };
        document.getElementById('btn-open-rules').onclick = () => {
            document.getElementById('modal-rules').classList.remove('hidden');
        };
        document.getElementById('btn-resume-game').onclick = () => {
            document.getElementById('view-home').classList.add('hidden');
            document.getElementById('view-game').classList.remove('hidden');
            if(playMode === 'local' && opponentType === 'human') {
                showTurnLockScreen(currentPlayer);
            }
        };

        // --- 링크 및 QR 공유 ---
        function getShareableUrl() {
            let baseUrl = window.location.href.split('?')[0];
            if (baseUrl.includes('sandbox') || baseUrl.includes('about:blank') || baseUrl.includes('blob:')) {
                baseUrl = "https://내아이디.github.io/uno-game/";
            }
            if (currentRoomId) {
                return `${baseUrl}?room=${currentRoomId}`;
            }
            return baseUrl;
        }

        document.getElementById('btn-share-qr').onclick = () => {
            try {
                const shareUrl = getShareableUrl();
                const encodedData = encodeURIComponent(shareUrl);
                document.getElementById('qr-code-img').src = `https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=${encodedData}`;
                document.getElementById('qr-container').classList.remove('hidden');

                const urlInput = document.getElementById('input-share-url');
                urlInput.value = shareUrl;
                document.getElementById('modal-qr-share').classList.remove('hidden');
            } catch (err) {
                showMessage("공유 창을 여는 중 오류가 발생했습니다.");
            }
        };

        document.getElementById('btn-copy-url').onclick = () => {
            const urlInput = document.getElementById('input-share-url');
            const btn = document.getElementById('btn-copy-url');
            copyTextSafely(urlInput.value, btn, '주소 복사');
        };

        // URL에 ?room=1234 파라미터가 있으면 자동으로 온라인 로비 열기
        window.addEventListener('DOMContentLoaded', () => {
            const params = new URLSearchParams(window.location.search);
            const roomParam = params.get('room');
            if (roomParam && /^\d{4}$/.test(roomParam)) {
                document.getElementById('input-join-room-id').value = roomParam;
                document.getElementById('modal-online-lobby').classList.remove('hidden');
            }
        });

        // --- 로컬 게임 설정 UI ---
        document.querySelectorAll('.btn-opponent-local').forEach(btn => {
            btn.onclick = (e) => {
                document.querySelectorAll('.btn-opponent-local').forEach(b => {
                    b.classList.replace('bg-yellow-500', 'bg-slate-700'); b.classList.replace('text-slate-900', 'text-white');
                });
                e.currentTarget.classList.replace('bg-slate-700', 'bg-yellow-500'); e.currentTarget.classList.replace('text-white', 'text-slate-900');
                opponentType = e.currentTarget.dataset.type;
                updateLocalSetupUI();
            };
        });
        document.querySelectorAll('.btn-pcount-local').forEach(btn => {
            btn.onclick = (e) => {
                document.querySelectorAll('.btn-pcount-local').forEach(b => {
                    b.classList.replace('bg-yellow-500', 'bg-slate-700'); b.classList.replace('text-slate-900', 'text-white');
                });
                e.currentTarget.classList.replace('bg-slate-700', 'bg-yellow-500'); e.currentTarget.classList.replace('text-white', 'text-slate-900');
                numPlayers = parseInt(e.currentTarget.dataset.count);
                updateLocalSetupUI();
            };
        });

        function updateLocalSetupUI() {
            const container = document.getElementById('local-names-container');
            container.innerHTML = '';
            for (let i = 0; i < numPlayers; i++) {
                const isBot = (opponentType === 'bot' && i > 0) || opponentType === 'auto';
                const div = document.createElement('div');
                div.className = 'flex items-center gap-2 mb-2';
                
                let nameInput = `<input type="text" data-idx="${i}" value="${isBot ? (opponentType==='auto'?`🤖 AI ${i+1}`:`봇 ${i}`) : customNamesList[i]}" ${isBot?'disabled':''} class="inp-lname flex-1 bg-slate-700 text-white p-2 rounded-lg border border-slate-500 outline-none text-sm" placeholder="이름">`;
                
                let pinInput = '';
                if (opponentType === 'human') {
                    pinInput = `<input type="password" data-idx="${i}" value="${customPINsList[i]}" class="inp-lpin w-20 bg-slate-700 text-white p-2 rounded-lg border border-slate-500 text-sm outline-none" placeholder="PIN(선택)" maxlength="4">`;
                }
                
                div.innerHTML = `<span class="text-xs text-gray-400 w-12">${isBot ? '로봇' : `P${i+1}`}</span> ${nameInput} ${pinInput}`;
                container.appendChild(div);
            }
            document.querySelectorAll('.inp-lname').forEach(inp => inp.oninput = (e) => customNamesList[parseInt(e.target.dataset.idx)] = e.target.value);
            document.querySelectorAll('.inp-lpin').forEach(inp => inp.oninput = (e) => customPINsList[parseInt(e.target.dataset.idx)] = e.target.value);
        }
        updateLocalSetupUI();

        document.getElementById('btn-launch-local').onclick = () => {
            selectedMode = document.getElementById('select-mode-local').value;
            document.getElementById('modal-setup-local').classList.add('hidden');
            document.getElementById('view-home').classList.add('hidden');
            playMode = 'local';
            initLocalGame();
        };

        // ==========================================
        // 🌐 온라인 멀티플레이 (PeerJS P2P 무설정 서버)
        // ==========================================
        function cleanupPeer() {
            if (peer) {
                try { peer.destroy(); } catch(e) {}
                peer = null;
            }
            hostConn = null;
            guestConns = {};
            isOnlineHost = false;
            currentRoomId = null;
            onlinePlayersList = [];
        }

        document.getElementById('btn-open-create-room').onclick = () => {
            document.getElementById('modal-create-room').classList.remove('hidden');
        };

        document.querySelectorAll('.btn-pcount-online').forEach(btn => {
            btn.onclick = (e) => {
                document.querySelectorAll('.btn-pcount-online').forEach(b => { b.classList.replace('bg-yellow-500','bg-slate-700'); b.classList.replace('text-slate-900','text-white'); });
                e.currentTarget.classList.replace('bg-slate-700','bg-yellow-500'); e.currentTarget.classList.replace('text-white','text-slate-900');
                onlineMaxPCount = parseInt(e.currentTarget.dataset.count);
            }
        });

        // 1. 방장: 방 생성하기
        document.getElementById('btn-confirm-create-room').onclick = () => {
            myOnlineName = document.getElementById('input-online-name').value.trim() || '방장';
            selectedMode = document.getElementById('select-mode-online').value;
            document.getElementById('modal-create-room').classList.add('hidden');
            
            const statusEl = document.getElementById('online-connect-status');
            statusEl.textContent = "온라인 방을 생성하는 중입니다...";
            statusEl.classList.remove('hidden');

            createHostPeerWithRetry(0);
        };

        function createHostPeerWithRetry(attempt) {
            if (attempt > 5) {
                document.getElementById('online-connect-status').classList.add('hidden');
                showMessage("서버 연결에 실패했습니다. 잠시 후 다시 시도해주세요.");
                return;
            }
            cleanupPeer();
            const roomCode = Math.floor(1000 + Math.random() * 9000).toString();
            const fullPeerId = PEER_PREFIX + roomCode;
            isOnlineHost = true;
            currentRoomId = roomCode;

            peer = new Peer(fullPeerId);

            peer.on('open', (id) => {
                myPeerId = id;
                onlinePlayersList = [{ id: myPeerId, name: myOnlineName }];
                document.getElementById('online-connect-status').classList.add('hidden');
                document.getElementById('modal-online-lobby').classList.add('hidden');
                renderOnlineWaitingRoom();
            });

            peer.on('connection', (conn) => {
                conn.on('data', (data) => handleHostReceiveData(conn, data));
                conn.on('close', () => handleGuestDisconnect(conn.peer));
            });

            peer.on('error', (err) => {
                if (err.type === 'unavailable-id') {
                    // 방 번호 중복 시 자동 재시도
                    createHostPeerWithRetry(attempt + 1);
                } else {
                    document.getElementById('online-connect-status').classList.add('hidden');
                    showMessage("연결 오류: " + err.type);
                }
            });
        }

        // 2. 게스트: 4자리 방 번호로 참여하기
        document.getElementById('btn-join-room-by-code').onclick = () => {
            const code = document.getElementById('input-join-room-id').value.trim();
            if (!/^\d{4}$/.test(code)) {
                showMessage("4자리 숫자 방 번호를 정확히 입력해주세요!");
                return;
            }
            myOnlineName = document.getElementById('input-online-name').value.trim() || '플레이어';
            
            const statusEl = document.getElementById('online-connect-status');
            statusEl.textContent = `[${code}]번 방에 접속 중입니다...`;
            statusEl.classList.remove('hidden');

            cleanupPeer();
            isOnlineHost = false;
            currentRoomId = code;

            peer = new Peer();

            peer.on('open', (id) => {
                myPeerId = id;
                hostConn = peer.connect(PEER_PREFIX + code, { reliable: true });

                const connectTimeout = setTimeout(() => {
                    if (!hostConn || !hostConn.open) {
                        statusEl.classList.add('hidden');
                        showMessage("방을 찾을 수 없습니다. 방 번호를 다시 확인해주세요!");
                        cleanupPeer();
                    }
                }, 7000);

                hostConn.on('open', () => {
                    clearTimeout(connectTimeout);
                    statusEl.classList.add('hidden');
                    hostConn.send({ type: 'JOIN', name: myOnlineName });
                });

                hostConn.on('data', (data) => handleGuestReceiveData(data));

                hostConn.on('close', () => {
                    showMessage("방장과의 연결이 종료되었습니다.");
                    document.getElementById('modal-waiting-room').classList.add('hidden');
                    document.getElementById('view-game').classList.add('hidden');
                    document.getElementById('view-home').classList.remove('hidden');
                    cleanupPeer();
                });
            });

            peer.on('error', (err) => {
                statusEl.classList.add('hidden');
                showMessage("방을 찾을 수 없거나 접속에 실패했습니다.");
                cleanupPeer();
            });
        };

        function broadcastToGuests(payload) {
            Object.values(guestConns).forEach(conn => {
                if (conn && conn.open) {
                    conn.send(payload);
                }
            });
        }

        function handleGuestDisconnect(guestPeerId) {
            delete guestConns[guestPeerId];
            if (!isGameActive) {
                onlinePlayersList = onlinePlayersList.filter(p => p.id !== guestPeerId);
                broadcastToGuests({
                    type: 'LOBBY_UPDATE',
                    roomId: currentRoomId,
                    mode: selectedMode,
                    maxPlayers: onlineMaxPCount,
                    players: onlinePlayersList
                });
                renderOnlineWaitingRoom();
            } else {
                showMessage("참가자 중 한 명의 연결이 끊어졌습니다.");
            }
        }

        function renderOnlineWaitingRoom() {
            document.getElementById('modal-waiting-room').classList.remove('hidden');
            document.getElementById('waiting-mode-badge').textContent = modeLabels[selectedMode] || selectedMode;
            document.getElementById('waiting-room-info').textContent = currentRoomId;
            document.getElementById('waiting-count').textContent = `(${onlinePlayersList.length}/${onlineMaxPCount}명)`;

            const list = document.getElementById('waiting-player-list');
            list.innerHTML = '';
            onlinePlayersList.forEach((p, idx) => {
                const isMe = (p.id === myPeerId) ? ' <span class="text-xs text-green-400">(나)</span>' : '';
                list.innerHTML += `<li class="flex items-center justify-between bg-slate-800 px-3 py-2 rounded-lg"><span>${idx === 0 ? '👑 ' : '👤 '}${p.name}${isMe}</span></li>`;
            });

            document.getElementById('btn-copy-room-id').onclick = () => {
                copyTextSafely(currentRoomId, document.getElementById('btn-copy-room-id'), '<i class="fa-solid fa-copy"></i> 방 번호 복사');
            };
            document.getElementById('btn-copy-invite-link').onclick = () => {
                copyTextSafely(getShareableUrl(), document.getElementById('btn-copy-invite-link'), '<i class="fa-solid fa-link"></i> 초대 링크 복사');
            };

            const btnStart = document.getElementById('btn-start-online');
            const guestHint = document.getElementById('waiting-guest-hint');
            if (isOnlineHost) {
                btnStart.classList.remove('hidden');
                guestHint.classList.add('hidden');
                btnStart.onclick = () => {
                    if (onlinePlayersList.length < 2) {
                        showMessage("최소 2명 이상 모여야 게임을 시작할 수 있습니다!");
                        return;
                    }
                    startOnlineGameAsHost();
                };
            } else {
                btnStart.classList.add('hidden');
                guestHint.classList.remove('hidden');
            }
        }

        document.getElementById('btn-leave-room').onclick = () => {
            cleanupPeer();
            document.getElementById('modal-waiting-room').classList.add('hidden');
            document.getElementById('modal-online-lobby').classList.remove('hidden');
        };

        // --- 방장: 온라인 게임 시작 및 상태 방송 ---
        function startOnlineGameAsHost() {
            playMode = 'online';
            opponentType = 'online';
            numPlayers = onlinePlayersList.length;
            deck = createDeckBase();
            discardPile = [];
            players = Array.from({ length: numPlayers }, () => []);
            playerNames = onlinePlayersList.map(p => p.name);

            for (let i = 0; i < 7; i++) {
                for (let p = 0; p < numPlayers; p++) {
                    players[p].push(deck.pop());
                }
            }
            let topCard = deck.pop();
            while (topCard.color === 'wild') {
                deck.unshift(topCard);
                topCard = deck.pop();
            }
            discardPile.push(topCard);
            activeColor = topCard.color;
            currentPlayer = 0;
            direction = 1;
            accumulatedDrawPenalty = 0;
            isGameActive = true;

            document.getElementById('modal-waiting-room').classList.add('hidden');
            document.getElementById('view-home').classList.add('hidden');
            document.getElementById('view-game').classList.remove('hidden');
            document.getElementById('btn-resume-game').classList.remove('hidden');
            document.getElementById('game-mode-badge').textContent = `온라인 ${modeLabels[selectedMode]}`;

            updateUI();
            speakText(`게임을 시작합니다. ${playerNames[0]}님 차례입니다.`);
            syncGameStateToGuests({ sound: true, speech: `게임을 시작합니다. ${playerNames[0]}님 차례입니다.` });
        }

        function syncGameStateToGuests(extras = {}) {
            if (!isOnlineHost || playMode !== 'online') return;
            const payload = {
                type: 'GAME_STATE',
                mode: selectedMode,
                onlinePlayersList,
                players,
                discardPile,
                currentPlayer,
                direction,
                activeColor,
                accumulatedDrawPenalty,
                sound: extras.sound || false,
                speech: extras.speech || null,
                cutscene: extras.cutscene || null,
                siren: extras.siren || false,
                winner: extras.winner !== undefined ? extras.winner : null
            };
            broadcastToGuests(payload);
        }

        // --- 방장: 게스트 메시지 처리 ---
        function handleHostReceiveData(conn, data) {
            if (data.type === 'JOIN') {
                if (isGameActive || onlinePlayersList.length >= onlineMaxPCount) {
                    conn.send({ type: 'ERROR', msg: '방이 가득 찼거나 이미 게임이 진행 중입니다.' });
                    return;
                }
                guestConns[conn.peer] = conn;
                onlinePlayersList.push({ id: conn.peer, name: data.name });
                broadcastToGuests({
                    type: 'LOBBY_UPDATE',
                    roomId: currentRoomId,
                    mode: selectedMode,
                    maxPlayers: onlineMaxPCount,
                    players: onlinePlayersList
                });
                renderOnlineWaitingRoom();
            } else if (data.type === 'ACTION') {
                const pIdx = onlinePlayersList.findIndex(p => p.id === conn.peer);
                if (pIdx === -1 || pIdx !== currentPlayer) return;

                if (data.action === 'PLAY') {
                    executePlayCard(pIdx, data.cardIdx);
                } else if (data.action === 'DRAW') {
                    executeDrawTurn(pIdx);
                } else if (data.action === 'COLOR') {
                    if (pendingWildCard && pendingWildCard.playerIdx === pIdx) {
                        activeColor = data.color;
                        const { card, count } = pendingWildCard;
                        pendingWildCard = null;
                        processEffectAndNext(card, count);
                    }
                }
            }
        }

        // --- 게스트: 방장으로부터 상태 수신 ---
        function handleGuestReceiveData(data) {
            if (data.type === 'ERROR') {
                showMessage(data.msg);
                cleanupPeer();
            } else if (data.type === 'LOBBY_UPDATE') {
                document.getElementById('modal-online-lobby').classList.add('hidden');
                onlinePlayersList = data.players;
                selectedMode = data.mode;
                onlineMaxPCount = data.maxPlayers;
                renderOnlineWaitingRoom();
            } else if (data.type === 'ASK_COLOR') {
                document.getElementById('modal-color-picker').classList.remove('hidden');
            } else if (data.type === 'GAME_STATE') {
                playMode = 'online';
                opponentType = 'online';
                isGameActive = true;
                selectedMode = data.mode;
                onlinePlayersList = data.onlinePlayersList;
                numPlayers = onlinePlayersList.length;
                playerNames = onlinePlayersList.map(p => p.name);
                players = data.players;
                discardPile = data.discardPile;
                currentPlayer = data.currentPlayer;
                direction = data.direction;
                activeColor = data.activeColor;
                accumulatedDrawPenalty = data.accumulatedDrawPenalty;

                document.getElementById('modal-waiting-room').classList.add('hidden');
                document.getElementById('view-home').classList.add('hidden');
                document.getElementById('view-game').classList.remove('hidden');
                document.getElementById('btn-resume-game').classList.remove('hidden');
                document.getElementById('game-mode-badge').textContent = `온라인 ${modeLabels[selectedMode]}`;

                if (data.sound) playCardSound();
                if (data.speech) speakText(data.speech);
                if (data.cutscene) playCutscene(data.cutscene.icon, data.cutscene.title, data.cutscene.desc, 1800);
                if (data.siren) triggerSirenEffect();

                updateUI();

                if (data.winner !== null && data.winner !== undefined) {
                    triggerGameOver(data.winner);
                }
            }
        }

        // --- 공통 카드 생성 ---
        function createDeckBase() {
            const colors = ['red', 'blue', 'green', 'yellow'];
            let newDeck = [];
            colors.forEach(color => {
                newDeck.push({ color, value: '0' });
                for(let i=1; i<=9; i++){ newDeck.push({color, value: i.toString()}); newDeck.push({color, value: i.toString()}); }
                for(let i=0; i<2; i++){ newDeck.push({color, value: 'skip'}); newDeck.push({color, value: 'reverse'}); newDeck.push({color, value: 'draw2'}); }
            });
            for(let i=0; i<4; i++){ newDeck.push({color: 'wild', value: 'wild'}); newDeck.push({color: 'wild', value: 'draw4'}); }
            if(selectedMode === 'plus100') {
                ['draw5','draw10','draw50','draw100','draw500','draw1000'].forEach(v => {
                    newDeck.push({color:'wild', value:v}); newDeck.push({color:'wild', value:v});
                });
            }
            if(selectedMode === 'bomb') for(let i=0; i<4; i++) newDeck.push({color:'wild', value:'bomb'});
            if(selectedMode === 'swap') for(let i=0; i<4; i++) newDeck.push({color:'wild', value:'swap'});
            if(selectedMode === 'speed') for(let i=0; i<4; i++) newDeck.push({color:'wild', value:'speed_boost'});
            if(selectedMode === 'gift') for(let i=0; i<4; i++) newDeck.push({color:'wild', value:'gift_box'});
            return newDeck.sort(()=>Math.random()-0.5);
        }

        // --- 로컬 게임 시작 로직 ---
        function initLocalGame() {
            deck = createDeckBase();
            discardPile = [];
            players = Array.from({length: numPlayers}, () => []);
            playerNames = []; playerPINs = [];
            for (let i=0; i<numPlayers; i++) {
                if(opponentType === 'auto') playerNames.push(`🤖 AI ${i+1}`);
                else if(opponentType === 'bot' && i>0) playerNames.push(`🤖 봇 ${i}`);
                else {
                    playerNames.push(customNamesList[i] || `플레이어 ${i+1}`);
                    if(opponentType === 'human') playerPINs.push(customPINsList[i] || '');
                }
            }
            for(let i=0; i<7; i++) for(let p=0; p<numPlayers; p++) players[p].push(deck.pop());
            let t = deck.pop(); while(t.color==='wild'){ deck.unshift(t); t=deck.pop(); }
            discardPile.push(t); activeColor = t.color;
            currentPlayer = 0; direction = 1; accumulatedDrawPenalty = 0;
            
            isGameActive = true;
            document.getElementById('btn-resume-game').classList.remove('hidden');
            document.getElementById('view-game').classList.remove('hidden');
            document.getElementById('game-mode-badge').textContent = `로컬 ${modeLabels[selectedMode]}`;
            
            if(opponentType === 'human') showTurnLockScreen(0);
            else { updateUI(); speakText(`${playerNames[0]} 차례입니다`); }
            
            if(opponentType === 'auto') setTimeout(botPlay, 1800);
        }

        // --- 잠금 화면 및 보안 처리 (1기기 패스) ---
        function showTurnLockScreen(pIdx) {
            isTurnLocked = true;
            updateUI();
            const lockModal = document.getElementById('overlay-lock-screen');
            document.getElementById('lock-screen-title').textContent = `${playerNames[pIdx]}님의 차례입니다`;
            const pinInp = document.getElementById('input-unlock-pin');
            pinInp.value = '';
            
            if(playerPINs[pIdx] === '') {
                pinInp.placeholder = '비밀번호 없음 (확인 클릭)';
                pinInp.disabled = true;
            } else {
                pinInp.placeholder = '4자리 PIN 입력';
                pinInp.disabled = false;
            }
            lockModal.classList.remove('hidden');
        }

        document.getElementById('btn-unlock-turn').onclick = () => {
            const reqPin = playerPINs[currentPlayer];
            const inpPin = document.getElementById('input-unlock-pin').value;
            if(reqPin !== '' && inpPin !== reqPin) {
                showMessage("비밀번호가 틀렸습니다!"); return;
            }
            isTurnLocked = false;
            document.getElementById('overlay-lock-screen').classList.add('hidden');
            updateUI();
            speakText(`${playerNames[currentPlayer]} 차례입니다`);
        };

        // 게임 숨기기 (홈으로)
        document.getElementById('btn-go-home').onclick = () => {
            document.getElementById('view-game').classList.add('hidden');
            document.getElementById('view-home').classList.remove('hidden');
        };

        // --- 핵심 UI 렌더링 ---
        function getCardIcon(v) {
            if(v==='skip') return '<i class="fa-solid fa-ban"></i>';
            if(v==='reverse') return '<i class="fa-solid fa-rotate-right"></i>';
            if(v==='wild') return '<span class="text-sm tracking-tighter">WILD</span>';
            if(v==='swap') return '<i class="fa-solid fa-right-left"></i>';
            if(v==='speed_boost') return '<i class="fa-solid fa-bolt"></i>';
            if(v==='gift_box') return '<i class="fa-solid fa-gift"></i>';
            if(v==='bomb') return '<i class="fa-solid fa-bomb"></i>';
            if(v && v.startsWith('draw')) return '+' + v.replace('draw','');
            return v;
        }
        function getCornerLabel(v) {
            if(v==='skip') return '⊘'; if(v==='reverse') return '⇄'; if(v==='wild') return 'W';
            if(v==='swap') return 'SWAP'; if(v==='speed_boost') return 'SPD'; if(v==='gift_box') return 'GIFT'; if(v==='bomb') return 'BOMB';
            if(v && v.startsWith('draw')) return '+' + v.replace('draw','');
            return v;
        }
        function renderCardHTML(card, isPlayable = false) {
            let cls = `card-${card.color}`;
            if(card.value==='swap') cls='card-swap'; if(card.value==='speed_boost') cls='card-speed';
            if(card.value==='gift_box') cls='card-gift'; if(card.value==='draw1000') cls='card-draw1000'; if(card.value==='bomb') cls='card-bomb';
            const pCls = isPlayable ? 'card-player cursor-pointer ring-2 ring-yellow-300/80' : 'opacity-90';
            const oCls = (card.color==='wild' && (card.value==='wild'||card.value==='draw4')) ? 'card-inner-oval oval-wild-4color' : 'card-inner-oval';
            return `<div class="card-wrapper ${pCls}"><div class="card-inner ${cls}"><div class="card-corner-text text-left">${getCornerLabel(card.value)}</div><div class="${oCls}"><span class="card-number-text text-2xl">${getCardIcon(card.value)}</span></div><div class="card-corner-text text-right transform rotate-180">${getCornerLabel(card.value)}</div></div></div>`;
        }

        function isCardPlayable(card) {
            const top = discardPile[discardPile.length-1];
            if(!top) return true;
            if(accumulatedDrawPenalty > 0) return (card.value && card.value.startsWith('draw')) || card.value === 'bomb';
            if(card.color === 'wild' || card.color === activeColor) return true;
            if(card.value === top.value) return true;
            return false;
        }

        function updateUI() {
            if(discardPile.length > 0) {
                const discEl = document.getElementById('discard-pile');
                discEl.innerHTML = renderCardHTML(discardPile[discardPile.length-1]);
                discEl.classList.remove('animate-card-land');
                void discEl.offsetWidth;
                discEl.classList.add('animate-card-land');
            }
            document.getElementById('discard-pile-wrapper').className = `p-1 transition-all duration-300 glow-${activeColor}`;
            const cm = { red:'빨강(RED)', blue:'파랑(BLUE)', green:'초록(GREEN)', yellow:'노랑(YELLOW)' };
            document.getElementById('active-color-indicator').textContent = `현재 색상: ${cm[activeColor]||'알수없음'}`;
            document.getElementById('active-color-indicator').className = `px-3 py-1 rounded-full text-xs font-black border-2 border-white shadow-lg bg-${activeColor}-600 ${activeColor==='yellow'?'text-slate-900':'text-white'}`;
            
            const bdg = document.getElementById('stack-counter-badge');
            if(accumulatedDrawPenalty > 0) { bdg.classList.remove('hidden'); bdg.textContent = `🔥 +${accumulatedDrawPenalty}장 중첩 방어 필요!`; }
            else bdg.classList.add('hidden');

            const handEl = document.getElementById('player-hand');
            handEl.innerHTML = '';
            
            let activeRenderIdx = currentPlayer; 
            if(playMode === 'local' && opponentType !== 'human') activeRenderIdx = 0;
            if(playMode === 'online') {
                const myIdx = onlinePlayersList.findIndex(p => p.id === myPeerId);
                activeRenderIdx = myIdx >= 0 ? myIdx : 0;
            }

            let isMyInteractiveTurn = false;
            if(playMode === 'local') {
                isMyInteractiveTurn = (opponentType === 'human' || (opponentType === 'bot' && currentPlayer === 0));
            } else {
                isMyInteractiveTurn = (onlinePlayersList[currentPlayer] && onlinePlayersList[currentPlayer].id === myPeerId);
            }

            const statusMsg = document.getElementById('status-message');
            if (isMyInteractiveTurn) {
                statusMsg.textContent = "✨ 내 차례입니다! 낼 수 있는 카드를 클릭하거나 덱에서 뽑으세요.";
                statusMsg.className = "text-center text-xs md:text-sm font-black text-yellow-300 mb-2 min-h-[1.25rem] drop-shadow-md animate-pulse";
            } else {
                statusMsg.textContent = `⏳ ${playerNames[currentPlayer]}님이 생각 중입니다...`;
                statusMsg.className = "text-center text-xs md:text-sm font-bold text-gray-300 mb-2 min-h-[1.25rem]";
            }

            if(isTurnLocked) {
                handEl.innerHTML = '<div class="text-gray-400 font-bold">🔒 잠금 상태입니다...</div>';
            } else if (players[activeRenderIdx]) {
                players[activeRenderIdx].forEach((card, idx) => {
                    const playable = isMyInteractiveTurn && isCardPlayable(card);
                    const div = document.createElement('div');
                    div.innerHTML = renderCardHTML(card, playable);
                    if(playable) div.onclick = (e) => handlePlayerClickCard(idx, e.currentTarget);
                    handEl.appendChild(div);
                });
            }

            const oppEl = document.getElementById('opponents-container');
            oppEl.innerHTML = '';
            for(let i=0; i<numPlayers; i++) {
                if(i === activeRenderIdx) continue;
                const actBorder = (currentPlayer === i) ? 'border-2 border-yellow-400 bg-yellow-950/70 scale-105 shadow-lg' : 'border border-slate-700';
                const count = players[i] ? players[i].length : 0;
                oppEl.innerHTML += `<div class="flex flex-col items-center bg-slate-800/85 px-3 py-2 rounded-xl transition-all ${actBorder}"><span class="text-xs font-bold">${playerNames[i]}</span><div class="text-base font-black my-0.5 text-yellow-300">🃏 x${count}</div></div>`;
            }
        }

        // --- ✈️ 카드 날리기 시각 효과 ---
        function animateCardFly(card, startEl) {
            if (!startEl) return;
            const rect = startEl.getBoundingClientRect();
            const targetRect = document.getElementById('discard-pile').getBoundingClientRect();
            const clone = document.createElement('div');
            clone.className = 'flying-card';
            clone.innerHTML = renderCardHTML(card, false);
            clone.style.left = rect.left + 'px';
            clone.style.top = rect.top + 'px';
            document.body.appendChild(clone);

            requestAnimationFrame(() => {
                clone.style.left = targetRect.left + 'px';
                clone.style.top = targetRect.top + 'px';
                clone.style.transform = 'rotate(360deg) scale(1.05)';
            });
            setTimeout(() => clone.remove(), 400);
        }

        // --- 동작 로직 (로컬 & 온라인 통합) ---
        document.getElementById('deck-pile').onclick = () => {
            if(isProcessingBotTurn || isTurnLocked) return;
            if(playMode === 'local') {
                if(opponentType === 'bot' && currentPlayer !== 0) return;
                if(opponentType === 'auto') return;
                executeDrawTurn(currentPlayer);
            } else if(playMode === 'online') {
                if(onlinePlayersList[currentPlayer].id !== myPeerId) return;
                if(isOnlineHost) {
                    executeDrawTurn(currentPlayer);
                } else {
                    hostConn.send({ type: 'ACTION', action: 'DRAW' });
                }
            }
        };

        function executeDrawTurn(pIdx) {
            if(accumulatedDrawPenalty > 0) {
                const p = accumulatedDrawPenalty; accumulatedDrawPenalty = 0;
                drawCards(pIdx, p);
            } else {
                drawCards(pIdx, 1);
            }
            nextTurnLogic(0, { sound: true, speech: `${playerNames[currentPlayer]} 차례입니다` });
        }

        function drawCards(pIdx, count) {
            playCardSound();
            for(let i=0; i<count; i++) {
                if(deck.length === 0 && discardPile.length > 1) {
                    const top = discardPile.pop(); deck = discardPile.sort(()=>Math.random()-0.5); discardPile = [top];
                }
                if(deck.length > 0) players[pIdx].push(deck.pop());
            }
            if(playMode === 'local') updateUI();
        }

        function handlePlayerClickCard(idx, cardDomEl) {
            if(isProcessingBotTurn || isTurnLocked) return;
            if(playMode === 'online') {
                if(onlinePlayersList[currentPlayer].id !== myPeerId) return;
                const card = players[currentPlayer][idx];
                if(!card || !isCardPlayable(card)) return;
                animateCardFly(card, cardDomEl);
                if(isOnlineHost) {
                    executePlayCard(currentPlayer, idx);
                } else {
                    hostConn.send({ type: 'ACTION', action: 'PLAY', cardIdx: idx });
                }
            } else {
                const card = players[currentPlayer][idx];
                if(!card || !isCardPlayable(card)) return;
                animateCardFly(card, cardDomEl);
                executePlayCard(currentPlayer, idx);
            }
        }

        function executePlayCard(pIdx, idx) {
            const hand = players[pIdx];
            const selCard = hand[idx];
            if(!selCard || !isCardPlayable(selCard)) return;

            // 같은 숫자/기호 다중 제출
            const matchCards = hand.filter(c => c.value === selCard.value);
            players[pIdx] = hand.filter(c => c.value !== selCard.value);
            playCardSound();
            matchCards.forEach(c => discardPile.push(c));
            updateUI();

            const lastCard = matchCards[matchCards.length-1];
            if(lastCard.color === 'wild') {
                pendingWildCard = { card: lastCard, count: matchCards.length, playerIdx: pIdx };
                if (playMode === 'online' && isOnlineHost && pIdx !== 0) {
                    // 게스트가 와일드 카드를 냈을 때 해당 게스트에게 색상 선택 요청
                    const guestId = onlinePlayersList[pIdx].id;
                    if (guestConns[guestId]) {
                        guestConns[guestId].send({ type: 'ASK_COLOR' });
                    }
                    syncGameStateToGuests({ sound: true });
                } else {
                    document.getElementById('modal-color-picker').classList.remove('hidden');
                }
                return;
            }
            activeColor = lastCard.color;
            processEffectAndNext(lastCard, matchCards.length);
        }

        document.querySelectorAll('.btn-select-color').forEach(btn => {
            btn.onclick = (e) => {
                const chosenColor = e.currentTarget.dataset.color;
                document.getElementById('modal-color-picker').classList.add('hidden');
                
                if (playMode === 'online' && !isOnlineHost) {
                    hostConn.send({ type: 'ACTION', action: 'COLOR', color: chosenColor });
                    return;
                }

                activeColor = chosenColor;
                if(pendingWildCard) {
                    const { card, count } = pendingWildCard;
                    pendingWildCard = null;
                    processEffectAndNext(card, count);
                }
            }
        });

        function getDrawVal(v) { return (v && v.startsWith('draw')) ? parseInt(v.replace('draw',''),10)||0 : 0; }

        function processEffectAndNext(card, multiplier) {
            if(players[currentPlayer].length === 0) {
                const winIdx = currentPlayer;
                if(playMode === 'online' && isOnlineHost) {
                    syncGameStateToGuests({ sound: true, speech: `${playerNames[winIdx]} 우승!`, winner: winIdx });
                }
                triggerGameOver(winIdx);
                return;
            }

            let skip = 0;
            let speechMsg = null;
            let cutsceneData = null;
            let sirenTrigger = false;

            if(card.value === 'speed_boost') {
                if(multiplier%2!==0) direction *= -1;
                speechMsg = "백어택! 방향 전환!";
            }
            if(card.value === 'bomb') {
                speechMsg = "폭탄모드가 시작되었습니다";
                cutsceneData = { icon: '💣', title: '시한폭탄 작동!', desc: `+${10 * multiplier}장 폭탄이 투하되었습니다!` };
                sirenTrigger = true;
                playCutscene(cutsceneData.icon, cutsceneData.title, cutsceneData.desc, 2000);
                triggerSirenEffect();
                accumulatedDrawPenalty += (10 * multiplier);
            }
            if(card.value === 'gift_box') {
                const e = Math.floor(Math.random()*3);
                speechMsg = "행운의 선물상자가 열렸습니다!";
                cutsceneData = { icon: '🎁', title: '럭키 선물상자!', desc: '무작위 선물 효과가 발동합니다!' };
                playCutscene(cutsceneData.icon, cutsceneData.title, cutsceneData.desc, 1600);
                if(e===0) { for(let p=0; p<numPlayers; p++) if(p!==currentPlayer) drawCards(p,1*multiplier); }
                else if(e===1) drawCards(currentPlayer,2*multiplier);
                else {
                    const ops = []; for(let p=0; p<numPlayers; p++) if(p!==currentPlayer && players[p].length>0) ops.push(p);
                    if(ops.length>0) for(let m=0; m<multiplier; m++) { const t = ops[Math.floor(Math.random()*ops.length)]; if(players[t].length>0) players[currentPlayer].push(players[t].pop()); }
                }
            }
            if(card.value === 'skip') { skip = multiplier; speechMsg = "점프!"; }
            else if(card.value === 'reverse') { if(numPlayers===2) skip = multiplier; else if(multiplier%2!==0) direction *= -1; speechMsg = "방향 전환!"; }
            else if(getDrawVal(card.value)>0) { accumulatedDrawPenalty += (getDrawVal(card.value)*multiplier); speechMsg = `중첩 ${accumulatedDrawPenalty}장!`; }
            else if(card.value === 'swap') {
                const t = (currentPlayer+1)%numPlayers;
                const tp = players[currentPlayer]; players[currentPlayer] = players[t]; players[t] = tp;
                speechMsg = `${playerNames[currentPlayer]}님과 ${playerNames[t]}님의 카드가 교환되었습니다`;
                cutsceneData = { icon: '🔄', title: '손체인지!', desc: speechMsg };
                playCutscene(cutsceneData.icon, cutsceneData.title, cutsceneData.desc, 1800);
            }

            if (speechMsg) speakText(speechMsg);
            nextTurnLogic(skip, { sound: true, speech: speechMsg, cutscene: cutsceneData, siren: sirenTrigger });
        }

        function nextTurnLogic(skip = 0, extras = {}) {
            currentPlayer = (currentPlayer + direction*(1+skip) + numPlayers*100) % numPlayers;
            
            if(playMode === 'online' && isOnlineHost) {
                updateUI();
                const turnSpeech = extras.speech || `${playerNames[currentPlayer]} 차례입니다`;
                syncGameStateToGuests({ ...extras, speech: turnSpeech });
            } else if(playMode === 'local') {
                if(opponentType === 'human') showTurnLockScreen(currentPlayer);
                else {
                    updateUI();
                    if (!extras.speech) announceTurnSpeech();
                    if(opponentType === 'auto' || (opponentType === 'bot' && currentPlayer !== 0)) {
                        isProcessingBotTurn = true; setTimeout(botPlay, 1000);
                    }
                }
            }
        }

        function botPlay() {
            if(playMode === 'online') return;
            isProcessingBotTurn = false;
            const hand = players[currentPlayer];
            let playableIndices = [];
            hand.forEach((c, idx) => { if(isCardPlayable(c)) playableIndices.push(idx); });

            if(playableIndices.length > 0) {
                const sel = hand[playableIndices[Math.floor(Math.random()*playableIndices.length)]];
                const match = hand.filter(c => c.value === sel.value);
                players[currentPlayer] = hand.filter(c => c.value !== sel.value);
                playCardSound();
                match.forEach(c => discardPile.push(c));
                const lc = match[match.length-1];
                if(lc.color === 'wild') activeColor = ['red','blue','green','yellow'][Math.floor(Math.random()*4)];
                else activeColor = lc.color;
                processEffectAndNext(lc, match.length);
            } else {
                if(accumulatedDrawPenalty > 0) { const p = accumulatedDrawPenalty; accumulatedDrawPenalty = 0; drawCards(currentPlayer, p); }
                else drawCards(currentPlayer, 1);
                nextTurnLogic();
            }
        }

        function announceTurnSpeech() { speakText(`${playerNames[currentPlayer]} 차례입니다`); }
        
        function triggerGameOver(wIdx) {
            document.getElementById('modal-game-over').classList.remove('hidden');
            document.getElementById('winner-desc').textContent = `${playerNames[wIdx]} 우승!`;
            speakText(`${playerNames[wIdx]} 우승!`);
        }
        
        document.getElementById('btn-modal-restart').onclick = () => {
            document.getElementById('modal-game-over').classList.add('hidden');
            document.getElementById('view-game').classList.add('hidden');
            document.getElementById('view-home').classList.remove('hidden');
            isGameActive = false; document.getElementById('btn-resume-game').classList.add('hidden');
            if (playMode === 'online') cleanupPeer();
        };

        // --- 인트로 ---
        document.getElementById('btn-play-intro').onclick = () => {
            document.getElementById('intro-step1').classList.add('hidden');
            const s2 = document.getElementById('intro-step2'); s2.classList.remove('hidden'); s2.classList.add('flex');
            playCardSound(); speakText("원 카드 게임에 오신 것을 환영합니다.");
            setTimeout(() => { document.getElementById('intro-overlay').classList.add('hidden'); }, 1500);
        };
    </script>
</body>
</html>

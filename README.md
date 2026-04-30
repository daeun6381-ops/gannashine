<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>빈나리 캠 - Sunlit Turtle Studio</title>
    <!-- 라이브러리 로드 -->
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/drawing_utils/drawing_utils.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Pretendard:wght@400;600;800&family=Do+Hyeon&display=swap');
        
        body {
            font-family: 'Pretendard', sans-serif;
            background: linear-gradient(135deg, #f7fee7 0%, #ecfdf5 50%, #f0fdf4 100%);
            color: #064e3b;
            margin: 0;
            overflow: hidden;
            height: 100vh;
        }

        body::before {
            content: "";
            position: fixed;
            top: -10%; right: -10%; width: 60%; height: 60%;
            background: radial-gradient(circle, rgba(255,255,255,0.8) 0%, transparent 70%);
            z-index: -1;
            pointer-events: none;
            filter: blur(40px);
        }

        .mist-overlay {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: url('https://www.transparenttextures.com/patterns/pinstriped-suit.png');
            opacity: 0.02;
            pointer-events: none;
        }

        .garden-panel {
            background: rgba(255, 255, 255, 0.4);
            backdrop-filter: blur(15px);
            border: 1px solid rgba(255, 255, 255, 0.6);
            box-shadow: 0 10px 40px rgba(6, 78, 59, 0.05);
        }

        .mirror-view {
            transform: scaleX(-1) !important;
        }

        #recording-status {
            animation: pulse-green 2s infinite;
        }

        @keyframes pulse-green {
            0% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.6; transform: scale(1.05); }
            100% { opacity: 1; transform: scale(1); }
        }

        .rec-active-border {
            border: 4px solid rgba(16, 185, 129, 0.5);
            box-shadow: 0 0 30px rgba(16, 185, 129, 0.1) inset;
        }

        .leaf-silhouette {
            position: absolute;
            z-index: 0;
            opacity: 0.2;
            pointer-events: none;
            filter: blur(1px);
            animation: sway 10s ease-in-out infinite;
        }

        @keyframes sway {
            0%, 100% { transform: rotate(-2deg) translate(0, 0); }
            50% { transform: rotate(3deg) translate(10px, 5px); }
        }

        .turtle-btn {
            background: rgba(255, 255, 255, 0.7);
            border: 2px solid #bef264;
            border-radius: 50%;
            width: 180px;
            height: 180px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            box-shadow: 0 15px 30px rgba(6, 78, 59, 0.1);
        }

        .turtle-btn:hover {
            transform: scale(1.1) rotate(5deg);
            background: #f7fee7;
            border-color: #4ade80;
        }

        .brand-title {
            font-family: 'Do Hyeon', sans-serif;
        }

        #gallery-overlay, #viewer-overlay {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(255, 255, 255, 0.2);
            backdrop-filter: blur(25px);
            z-index: 200;
            display: none;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 2rem;
            animation: fadeIn 0.3s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: scale(1.05); }
            to { opacity: 1; transform: scale(1); }
        }

        .gallery-container {
            width: 100%;
            max-width: 1000px;
            max-height: 85vh;
            background: rgba(255, 255, 255, 0.6);
            border-radius: 3rem;
            border: 2px solid rgba(255, 255, 255, 0.8);
            padding: 3rem;
            box-shadow: 0 30px 60px rgba(0, 0, 0, 0.1);
            position: relative;
            overflow: hidden;
        }

        .gallery-item {
            position: relative;
            cursor: pointer;
            border-radius: 1.5rem;
            overflow: hidden;
            border: 4px solid transparent;
            transition: all 0.3s;
            background: rgba(255, 255, 255, 0.4);
        }
        
        .gallery-item.selected {
            border-color: #10b981;
            transform: scale(0.98);
            box-shadow: 0 0 20px rgba(16, 185, 129, 0.3);
        }

        .selection-number {
            position: absolute;
            top: 0.75rem; left: 0.75rem;
            background: #10b981;
            color: white;
            width: 28px; height: 28px;
            border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            font-size: 14px; font-weight: bold;
            z-index: 10;
        }

        .item-actions {
            position: absolute;
            bottom: 0; left: 0; right: 0;
            background: linear-gradient(to top, rgba(0,0,0,0.6), transparent);
            display: flex; justify-content: center; gap: 1rem; padding: 1rem;
            opacity: 0; transition: opacity 0.3s;
        }

        .gallery-item:hover .item-actions { opacity: 1; }

        .action-btn-circle {
            width: 36px; height: 36px;
            border-radius: 50%;
            background: white;
            display: flex; align-items: center; justify-content: center;
            color: #064e3b; transition: all 0.2s;
        }

        .action-btn-circle:hover { transform: scale(1.2); }
        .action-btn-circle.delete:hover { background: #ef4444; color: white; }

        .header-btn {
            background: rgba(255, 255, 255, 0.6);
            color: #064e3b;
            padding: 0.6rem 1.4rem;
            border-radius: 9999px;
            font-weight: 800; font-size: 0.85rem;
            border: 1px solid rgba(255, 255, 255, 0.8);
            transition: all 0.2s;
            display: flex; align-items: center; gap: 0.5rem;
        }

        .header-btn:hover { background: #bef264; transform: translateY(-2px); }

        .merge-btn {
            background: #10b981; color: white;
            padding: 0.8rem 2rem; border-radius: 9999px;
            font-weight: bold; transition: all 0.3s;
            display: none; box-shadow: 0 10px 20px rgba(16, 185, 129, 0.3);
        }

        .merge-btn.active { display: block; }

        .close-btn {
            position: absolute;
            top: 2rem; right: 2rem;
            background: rgba(255, 255, 255, 0.8);
            width: 44px; height: 44px;
            border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            cursor: pointer; transition: all 0.2s;
            border: 1px solid rgba(0,0,0,0.05);
            z-index: 250;
        }

        .close-btn:hover { background: #ef4444; color: white; transform: rotate(90deg); }

        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    </style>
</head>
<body class="flex flex-col h-screen">
    <div class="mist-overlay"></div>

    <!-- 나뭇잎 실루엣 -->
    <svg class="leaf-silhouette top-0 right-0 w-96 h-96" viewBox="0 0 100 100">
        <path fill="#4ade80" d="M10,50 Q30,10 50,50 T90,50 Q70,90 50,50 T10,50" />
    </svg>
    <svg class="leaf-silhouette -bottom-20 -left-20 w-80 h-80" viewBox="0 0 100 100" style="animation-delay: -3s;">
        <path fill="#10b981" d="M10,50 Q30,10 50,50 T90,50 Q70,90 50,50 T10,50" />
    </svg>

    <header class="p-4 flex justify-between items-center garden-panel z-[150] border-b border-white/40">
        <div class="flex items-center gap-3">
            <div class="w-10 h-10 bg-white/60 rounded-xl flex items-center justify-center shadow-sm border border-emerald-100">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-emerald-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z" />
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z" />
                </svg>
            </div>
            <h1 class="brand-title text-2xl tracking-wide text-emerald-900/90">빈나리 캠</h1>
        </div>
        
        <div class="flex items-center gap-4">
            <button id="open-gallery-btn" class="header-btn brand-title">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
                </svg>
                갤러리 <span id="gallery-count-badge">(0)</span>
            </button>
            <div id="rec-indicator" class="hidden items-center gap-3 px-4 py-1.5 rounded-full bg-emerald-100/50 border border-emerald-200/60 text-emerald-700 font-bold text-[10px] uppercase tracking-widest shadow-sm">
                <div id="recording-status" class="w-2 h-2 bg-emerald-500 rounded-full"></div>
                Recording
            </div>
        </div>
    </header>

    <main class="flex-1 relative flex flex-col p-6 overflow-hidden">
        <div id="main-container" class="w-full h-full rounded-[3.5rem] garden-panel border border-white/60 relative overflow-hidden transition-all duration-700 shadow-xl flex flex-col items-center justify-center">
            
            <div id="setup-ui" class="z-20 flex items-center justify-center">
                <button id="activate-btn" class="turtle-btn">
                    <span class="turtle-icon">🐢</span>
                    <span class="text-xs font-bold text-emerald-800 uppercase tracking-widest">카메라 깨우기</span>
                </button>
            </div>

            <div id="active-ui" class="hidden w-full h-full relative group">
                <video id="input-video" class="hidden"></video>
                <!-- 메인 미리보기 (거울) -->
                <video id="recording-preview" autoplay muted class="w-full h-full object-cover mirror-view z-0"></video>
                <canvas id="output-canvas" class="absolute inset-0 w-full h-full mirror-view z-10 pointer-events-none"></canvas>
                
                <div class="absolute bottom-10 left-1/2 -translate-x-1/2 z-20 flex flex-col items-center">
                    <p id="system-msg" class="text-[10px] font-black text-emerald-900/60 uppercase tracking-[0.4em] mb-3 bg-white/60 px-6 py-2 rounded-full backdrop-blur-md border border-white/80">Ready for Gesture</p>
                    <div id="progress-container" class="h-1 w-48 bg-emerald-100 rounded-full overflow-hidden border border-emerald-50 opacity-0 transition-opacity">
                        <div id="processing-bar" class="h-full bg-emerald-400 w-0 transition-all duration-300"></div>
                    </div>
                </div>

                <div id="rec-flash" class="absolute inset-0 pointer-events-none transition-opacity duration-500 opacity-0 bg-white/30 z-10"></div>
            </div>
        </div>
    </main>

    <!-- 갤러리 오버레이 -->
    <div id="gallery-overlay">
        <div class="gallery-container flex flex-col">
            <div class="close-btn" id="close-gallery-btn">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" /></svg>
            </div>
            
            <div class="flex justify-between items-end mb-8 border-b border-emerald-900/10 pb-6">
                <div>
                    <h2 class="brand-title text-4xl text-emerald-800 mb-2">나의 연못 갤러리</h2>
                    <p class="text-sm text-emerald-600/60">Firebase와 실시간 동기화되는 당신의 추억입니다.</p>
                </div>
                <button id="merge-btn" class="merge-btn brand-title">영상 합치기</button>
            </div>

            <div id="gallery-grid" class="grid grid-cols-2 md:grid-cols-3 gap-6 overflow-y-auto no-scrollbar pr-2 min-h-[300px]">
                <div id="empty-gallery" class="col-span-full flex flex-col items-center justify-center py-20 text-emerald-600/30">
                    <p class="italic font-bold">영상을 기록하면 여기에 나타납니다.</p>
                </div>
            </div>
        </div>
    </div>

    <!-- 영상 뷰어 -->
    <div id="viewer-overlay">
        <div class="close-btn" id="close-viewer-btn">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" /></svg>
        </div>
        <div class="w-full max-w-4xl aspect-video rounded-[2rem] overflow-hidden shadow-2xl bg-black">
            <video id="full-viewer" controls class="w-full h-full"></video>
        </div>
    </div>

    <!-- 병합용 숨겨진 비디오 -->
    <video id="merge-player" class="hidden"></video>

    <footer class="p-4 garden-panel border-t border-white/40 flex justify-center items-center">
        <p class="text-[8px] text-emerald-800/40 font-bold uppercase tracking-[0.4em]">Sunlight & Leaves • AI Mirror Studio</p>
    </footer>

    <!-- 메인 로직 스크립트 -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, collection, onSnapshot, addDoc, deleteDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // 사용자가 입력한 설정값
        const firebaseConfig = {
            apiKey: "AIzaSyA30iujeXRiP1iJW1db_2WIttKJ3sO4SAI",
            authDomain: "space1-b521a.firebaseapp.com",
            projectId: "space1-b521a",
            storageBucket: "space1-b521a.firebasestorage.app",
            messagingSenderId: "235223237323",
            appId: "1:235223237323:web:c1ec50ff6530fd8d65514e",
            measurementId: "G-S369L8RB1G"
        };

        // 환경 변수 우선 적용
        const finalConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : firebaseConfig;
        const app_id = typeof __app_id !== 'undefined' ? __app_id : 'binnari-cam-default';

        const app = initializeApp(finalConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);

        // UI 요소 참조
        const videoElement = document.getElementById('input-video');
        const canvasElement = document.getElementById('output-canvas');
        const canvasCtx = canvasElement.getContext('2d');
        const recordingPreview = document.getElementById('recording-preview');
        const activateBtn = document.getElementById('activate-btn');
        const setupUi = document.getElementById('setup-ui');
        const activeUi = document.getElementById('active-ui');
        const recIndicator = document.getElementById('rec-indicator');
        const mainContainer = document.getElementById('main-container');
        const systemMsg = document.getElementById('system-msg');
        const processingBar = document.getElementById('processing-bar');
        const progressContainer = document.getElementById('progress-container');
        const recFlash = document.getElementById('rec-flash');
        const galleryOverlay = document.getElementById('gallery-overlay');
        const openGalleryBtn = document.getElementById('open-gallery-btn');
        const closeGalleryBtn = document.getElementById('close-gallery-btn');
        const galleryGrid = document.getElementById('gallery-grid');
        const galleryCountBadge = document.getElementById('gallery-count-badge');
        const emptyGallery = document.getElementById('empty-gallery');
        const mergeBtn = document.getElementById('merge-btn');
        const mergePlayer = document.getElementById('merge-player');
        const viewerOverlay = document.getElementById('viewer-overlay');
        const closeViewerBtn = document.getElementById('close-viewer-btn');
        const fullViewer = document.getElementById('full-viewer');

        // 상태 변수
        let cameraStream = null;
        let mediaRecorder = null;
        let recordedChunks = [];
        let isRecording = false;
        let stopPending = false;
        let gestureHistory = [];
        const HISTORY_SIZE = 12;
        let videos = [];
        let selectedIndices = [];
        let currentUser = null;

        // --- Firebase 인증 및 실시간 동기화 (Rule 3 준수) ---
        async function initApp() {
            try {
                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    await signInWithCustomToken(auth, __initial_auth_token);
                } else {
                    await signInAnonymously(auth);
                }

                auth.onAuthStateChanged((user) => {
                    currentUser = user;
                    if (user) syncGallery();
                });
            } catch (err) {
                console.error("Auth Error:", err);
            }
        }

        function syncGallery() {
            if (!currentUser) return;
            // Rule 1 준수: artifacts/appId/public/data/videos
            const videosRef = collection(db, 'artifacts', app_id, 'public', 'data', 'videos');
            
            onSnapshot(videosRef, (snapshot) => {
                videos = snapshot.docs.map(doc => ({ docId: doc.id, ...doc.data() }));
                // 로컬 메모리 소팅 (Rule 2: 클라이언트 측 정렬)
                videos.sort((a, b) => b.createdAt - a.createdAt);
                renderGallery();
                galleryCountBadge.innerText = `(${videos.length})`;
            }, (error) => {
                console.error("Sync Error:", error);
            });
        }

        // --- 카메라 및 녹화 제어 ---
        async function startCamera() {
            try {
                cameraStream = await navigator.mediaDevices.getUserMedia({ video: { width: 1280, height: 720 }, audio: true });
                recordingPreview.srcObject = cameraStream;
                setupUi.classList.add('hidden');
                activeUi.classList.remove('hidden');
                canvasElement.width = 1280;
                canvasElement.height = 720;
                camera.start();
            } catch (err) {
                console.error(err);
            }
        }

        function startRecording() {
            if (isRecording || !cameraStream) return;
            recordedChunks = [];
            const mimeType = MediaRecorder.isTypeSupported('video/webm; codecs=vp9') ? 'video/webm; codecs=vp9' : 'video/webm';
            mediaRecorder = new MediaRecorder(cameraStream, { mimeType });
            mediaRecorder.ondataavailable = (e) => { if (e.data.size > 0) recordedChunks.push(e.data); };
            mediaRecorder.onstop = saveVideo;
            mediaRecorder.start();
            isRecording = true;
            recIndicator.classList.remove('hidden');
            mainContainer.classList.add('rec-active-border');
            recFlash.classList.add('opacity-100');
            systemMsg.innerText = "Recording...";
        }

        function stopRecording() {
            if (!isRecording || stopPending) return;
            stopPending = true;
            systemMsg.innerText = "Saving to Garden...";
            progressContainer.style.opacity = '1';
            processingBar.style.width = '100%';
            setTimeout(() => {
                if (mediaRecorder && mediaRecorder.state !== "inactive") mediaRecorder.stop();
                stopPending = false;
                processingBar.style.width = '0%';
            }, 500);
        }

        async function saveVideo() {
            if (!currentUser) return;
            const blob = new Blob(recordedChunks, { type: 'video/webm' });
            
            const reader = new FileReader();
            reader.readAsDataURL(blob);
            reader.onloadend = async () => {
                const base64data = reader.result;
                const thumbnail = await generateThumbnail(base64data);
                
                try {
                    const videosRef = collection(db, 'artifacts', app_id, 'public', 'data', 'videos');
                    await addDoc(videosRef, {
                        videoUrl: base64data,
                        thumbnail: thumbnail,
                        createdAt: Date.now(),
                        uid: currentUser.uid
                    });
                    systemMsg.innerText = "Captured!";
                    progressContainer.style.opacity = '0';
                } catch (e) {
                    console.error("Save error:", e);
                }
            };
        }

        async function generateThumbnail(src) {
            return new Promise(resolve => {
                const v = document.createElement('video');
                v.src = src; v.muted = true;
                v.onloadeddata = () => v.currentTime = 0.5;
                v.onseeked = () => {
                    const c = document.createElement('canvas');
                    c.width = 320; c.height = 180;
                    c.getContext('2d').drawImage(v, 0, 0, 320, 180);
                    resolve(c.toDataURL());
                };
            });
        }

        // --- 갤러리 렌더링 및 편집 ---
        function renderGallery() {
            if (videos.length > 0) emptyGallery.style.display = 'none';
            else emptyGallery.style.display = 'flex';
            
            galleryGrid.innerHTML = '';
            videos.forEach((video, index) => {
                const isSelected = selectedIndices.includes(index);
                const item = document.createElement('div');
                item.className = `gallery-item group aspect-video ${isSelected ? 'selected' : ''}`;
                const selIdx = selectedIndices.indexOf(index);
                item.innerHTML = `
                    <img src="${video.thumbnail}" class="w-full h-full object-cover">
                    ${selIdx !== -1 ? `<div class="selection-number">${selIdx + 1}</div>` : ''}
                    <div class="item-actions">
                        <button class="action-btn-circle play"><svg class="h-5 w-5" viewBox="0 0 20 20" fill="currentColor"><path d="M10 12a2 2 0 100-4 2 2 0 000 4z" /><path fill-rule="evenodd" d="M.458 10C1.732 5.943 5.522 3 10 3s8.268 2.943 9.542 7c-1.274 4.057-5.064 7-9.542 7S1.732 14.057.458 10zM14 10a4 4 0 11-8 0 4 4 0 018 0z" clip-rule="evenodd" /></svg></button>
                        <button class="action-btn-circle delete"><svg class="h-5 w-5" viewBox="0 0 20 20" fill="currentColor"><path fill-rule="evenodd" d="M9 2a1 1 0 00-.894.553L7.382 4H4a1 1 0 000 2v10a2 2 0 002 2h8a2 2 0 002-2V6a1 1 0 100-2h-3.382l-.724-1.447A1 1 0 0011 2H9zM7 8a1 1 0 012 0v6a1 1 0 11-2 0V8zm5-1a1 1 0 00-1 1v6a1 1 0 102 0V8a1 1 0 00-1-1z" clip-rule="evenodd" /></svg></button>
                    </div>
                `;
                item.onclick = (e) => { if(!e.target.closest('.action-btn-circle')) toggleSelect(index); };
                item.querySelector('.play').onclick = () => { fullViewer.src = video.videoUrl; viewerOverlay.style.display = 'flex'; fullViewer.play(); };
                item.querySelector('.delete').onclick = async () => {
                    if (confirm("이 추억을 삭제할까요?")) {
                        await deleteDoc(doc(db, 'artifacts', app_id, 'public', 'data', 'videos', video.docId));
                        selectedIndices = selectedIndices.filter(i => i !== index).map(i => i > index ? i - 1 : i);
                    }
                };
                galleryGrid.appendChild(item);
            });
            mergeBtn.className = selectedIndices.length > 1 ? "merge-btn active brand-title" : "merge-btn brand-title";
        }

        function toggleSelect(index) {
            const pos = selectedIndices.indexOf(index);
            if (pos === -1) selectedIndices.push(index);
            else selectedIndices.splice(pos, 1);
            renderGallery();
        }

        async function mergeVideos() {
            if (selectedIndices.length < 2) return;
            mergeBtn.innerText = "Blooming...";
            const blobDatas = selectedIndices.map(i => videos[i].videoUrl);
            const stream = canvasElement.captureStream(30);
            const recorder = new MediaRecorder(stream, { mimeType: 'video/webm' });
            const chunks = [];
            recorder.ondataavailable = e => chunks.push(e.data);
            recorder.onstop = () => {
                const b = new Blob(chunks, { type: 'video/webm' });
                const a = document.createElement('a'); a.href = URL.createObjectURL(b); a.download = `merged-garden-${Date.now()}.webm`; a.click();
                mergeBtn.innerText = "영상 합치기"; selectedIndices = []; renderGallery(); galleryOverlay.style.display = 'none';
            };
            recorder.start();
            for (const src of blobDatas) { await new Promise(res => {
                mergePlayer.src = src;
                mergePlayer.onplay = () => { const f = () => { if(mergePlayer.paused || mergePlayer.ended) return; canvasCtx.drawImage(mergePlayer,0,0,1280,720); requestAnimationFrame(f); }; f(); };
                mergePlayer.onended = res;
                mergePlayer.play();
            });}
            recorder.stop();
        }

        // --- 제스처 인식 ---
        function detect(lm) {
            const w = lm[0];
            const dist = (p1, p2) => Math.sqrt((p1.x-p2.x)**2 + (p1.y-p2.y)**2);
            let ext = 0;
            [8, 12, 16, 20].forEach((t, i) => { if(dist(lm[t], w) > dist(lm[[5,9,13,17][i]], w) * 1.3) ext++; });
            if(dist(lm[4], lm[2]) > dist(lm[3], lm[2]) * 1.2) ext++;
            return ext >= 4 ? "Paper" : (ext <= 1 ? "Fist" : "None");
        }

        const hands = new Hands({ locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${file}` });
        hands.setOptions({ maxNumHands: 1, modelComplexity: 1, minDetectionConfidence: 0.8, minTrackingConfidence: 0.8 });
        hands.onResults((res) => {
            canvasCtx.save(); canvasCtx.clearRect(0, 0, 1280, 720);
            if (res.multiHandLandmarks && res.multiHandLandmarks[0]) {
                const lm = res.multiHandLandmarks[0];
                drawConnectors(canvasCtx, lm, HAND_CONNECTIONS, {color: '#ffffffaa', lineWidth: 3});
                drawLandmarks(canvasCtx, lm, {color: '#10b981', lineWidth: 1, radius: 2});
                const g = detect(lm);
                gestureHistory.push(g); if(gestureHistory.length > HISTORY_SIZE) gestureHistory.shift();
                const counts = {}; gestureHistory.forEach(x => counts[x] = (counts[x]||0)+1);
                const top = Object.keys(counts).reduce((a, b) => counts[a] > counts[b] ? a : b);
                if (counts[top] >= HISTORY_SIZE * 0.8) {
                    if (top === "Fist" && !isRecording && !stopPending) startRecording();
                    else if (top === "Paper" && isRecording && !stopPending) stopRecording();
                }
            }
            canvasCtx.restore();
        });

        const camera = new Camera(videoElement, { onFrame: async () => await hands.send({image: videoElement}), width: 1280, height: 720 });

        // 이벤트 연결
        activateBtn.onclick = startCamera;
        openGalleryBtn.onclick = () => galleryOverlay.style.display = 'flex';
        closeGalleryBtn.onclick = () => galleryOverlay.style.display = 'none';
        closeViewerBtn.onclick = () => { fullViewer.pause(); fullViewer.src = ""; viewerOverlay.style.display = 'none'; };
        mergeBtn.onclick = mergeVideos;

        window.onload = initApp;
    </script>
</body>
</html>

<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Hircle Service</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Google Sans', 'Roboto', 'Segoe UI', system-ui, -apple-system, 'Helvetica Neue', sans-serif;
        }

        body {
            background-color: #ffffff;
            min-height: 100vh;
        }

        /* Маска ввода имени - сначала только имя, потом весь интерфейс */
        .name-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #ffffff;
            z-index: 2000;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: opacity 0.3s ease, visibility 0.3s ease;
        }

        .name-overlay.hidden {
            opacity: 0;
            visibility: hidden;
            pointer-events: none;
        }

        .name-card {
            max-width: 420px;
            width: 90%;
            padding: 32px 28px;
            background: #ffffff;
            border-radius: 28px;
            box-shadow: 0 1px 2px rgba(0,0,0,0.05), 0 4px 12px rgba(0,0,0,0.05);
            text-align: center;
        }

        .name-card h2 {
            font-size: 28px;
            font-weight: 400;
            color: #202124;
            margin-bottom: 28px;
            letter-spacing: -0.3px;
        }

        .name-card input {
            width: 100%;
            padding: 14px 18px;
            font-size: 16px;
            border: 1px solid #dadce0;
            border-radius: 28px;
            outline: none;
            transition: all 0.2s;
            background: #fff;
            color: #202124;
        }

        .name-card input:focus {
            border-color: #1a73e8;
            box-shadow: 0 1px 2px rgba(0,0,0,0.05), 0 0 0 2px rgba(26,115,232,0.2);
        }

        .name-card button {
            margin-top: 24px;
            background: #1a73e8;
            color: white;
            border: none;
            padding: 12px 28px;
            border-radius: 28px;
            font-size: 15px;
            font-weight: 500;
            cursor: pointer;
            width: 100%;
            transition: background 0.2s;
        }

        .name-card button:hover {
            background: #1557b0;
        }

        .main-app {
            opacity: 0;
            transition: opacity 0.4s ease;
        }

        .main-app.visible {
            opacity: 1;
        }

        /* Основной контейнер */
        .app-container {
            max-width: 1440px;
            margin: 0 auto;
            background: #ffffff;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        /* Шапка Google-style */
        .header {
            padding: 12px 24px;
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #e8eaed;
            background: #ffffff;
        }

        .logo h1 {
            font-size: 24px;
            font-weight: 500;
            color: #1a73e8;
            letter-spacing: -0.3px;
        }

        .profile-info {
            display: flex;
            align-items: center;
            gap: 20px;
            background: #f8f9fa;
            padding: 6px 18px;
            border-radius: 40px;
        }

        .user-name-display {
            font-weight: 500;
            color: #202124;
            font-size: 14px;
        }

        .user-id-display {
            font-family: 'Roboto Mono', monospace;
            font-size: 13px;
            color: #5f6368;
            background: #e8eaed;
            padding: 4px 12px;
            border-radius: 30px;
            letter-spacing: 0.5px;
        }

        /* Навигация */
        .tabs {
            display: flex;
            gap: 8px;
            padding: 8px 24px 0 24px;
            background: #ffffff;
            border-bottom: 1px solid #e8eaed;
        }

        .tab-btn {
            background: transparent;
            border: none;
            padding: 12px 20px;
            font-size: 15px;
            font-weight: 500;
            color: #5f6368;
            cursor: pointer;
            border-radius: 30px;
            transition: all 0.2s;
        }

        .tab-btn.active {
            color: #1a73e8;
            background: #e8f0fe;
        }

        .tab-btn:hover:not(.active) {
            background: #f1f3f4;
        }

        /* Контент */
        .tab-content {
            display: none;
            padding: 32px 24px;
            background: #ffffff;
            animation: fadeIn 0.2s ease;
        }

        .tab-content.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(4px);}
            to { opacity: 1; transform: translateY(0);}
        }

        /* Новости */
        .news-card {
            background: #f8f9fa;
            border-radius: 24px;
            padding: 48px 24px;
            text-align: center;
            color: #5f6368;
            font-size: 16px;
            border: 1px solid #e8eaed;
        }

        /* Облако */
        .cloud-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            margin-bottom: 24px;
            gap: 16px;
        }

        .cloud-header h2 {
            font-size: 22px;
            font-weight: 500;
            color: #202124;
        }

        .cloud-actions {
            display: flex;
            gap: 12px;
        }

        .cloud-actions button, .upload-label {
            background: #f8f9fa;
            border: 1px solid #dadce0;
            padding: 8px 20px;
            border-radius: 28px;
            font-size: 14px;
            font-weight: 500;
            color: #1a73e8;
            cursor: pointer;
            transition: 0.2s;
        }

        .cloud-actions button:hover, .upload-label:hover {
            background: #f1f3f4;
            border-color: #1a73e8;
        }

        .file-list {
            background: #ffffff;
            border: 1px solid #e8eaed;
            border-radius: 24px;
            overflow: hidden;
            min-height: 320px;
        }

        .file-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 14px 20px;
            border-bottom: 1px solid #e8eaed;
        }

        .file-item:last-child {
            border-bottom: none;
        }

        .file-name {
            font-family: 'Roboto Mono', monospace;
            font-size: 14px;
            color: #202124;
        }

        .file-actions button {
            background: none;
            border: none;
            color: #5f6368;
            font-size: 14px;
            cursor: pointer;
            padding: 6px 12px;
            border-radius: 20px;
            margin-left: 8px;
        }

        .file-actions button.download {
            color: #1a73e8;
        }

        .file-actions button.delete {
            color: #d93025;
        }

        .file-actions button:hover {
            background: #f1f3f4;
        }

        .empty-cloud {
            text-align: center;
            padding: 56px 20px;
            color: #5f6368;
            font-size: 14px;
        }

        /* Python */
        .python-editor {
            display: flex;
            flex-direction: column;
            gap: 24px;
        }

        .code-area {
            background: #f8f9fa;
            border-radius: 24px;
            border: 1px solid #e8eaed;
            overflow: hidden;
        }

        textarea {
            width: 100%;
            background: #ffffff;
            border: none;
            padding: 20px;
            font-family: 'Roboto Mono', monospace;
            font-size: 14px;
            line-height: 1.5;
            resize: vertical;
            outline: none;
        }

        .run-btn {
            background: #1a73e8;
            color: white;
            border: none;
            padding: 10px 24px;
            border-radius: 28px;
            font-size: 14px;
            font-weight: 500;
            width: fit-content;
            cursor: pointer;
            transition: 0.2s;
        }

        .run-btn:hover {
            background: #1557b0;
        }

        .python-output {
            background: #f8f9fa;
            border: 1px solid #e8eaed;
            border-radius: 24px;
            padding: 20px;
            font-family: 'Roboto Mono', monospace;
            font-size: 14px;
            color: #202124;
            white-space: pre-wrap;
            min-height: 150px;
        }

        /* AI */
        .ai-frame {
            width: 100%;
            height: 70vh;
            min-height: 550px;
            border: 1px solid #e8eaed;
            border-radius: 24px;
            background: #ffffff;
        }

        footer {
            text-align: center;
            padding: 20px;
            font-size: 13px;
            color: #5f6368;
            border-top: 1px solid #e8eaed;
            margin-top: auto;
        }

        @media (max-width: 680px) {
            .header {
                flex-direction: column;
                align-items: stretch;
                gap: 12px;
            }
            .tabs {
                overflow-x: auto;
                padding: 8px 16px 0;
            }
            .tab-content {
                padding: 24px 16px;
            }
        }
    </style>
</head>
<body>

<!-- Оверлей ввода имени -->
<div id="nameOverlay" class="name-overlay">
    <div class="name-card">
        <h2>Hircle service</h2>
        <input type="text" id="initialNameInput" placeholder="Введите ваше имя" autocomplete="off">
        <button id="confirmNameBtn">Продолжить</button>
    </div>
</div>

<div id="mainApp" class="main-app">
    <div class="app-container">
        <div class="header">
            <div class="logo">
                <h1>Hircle service</h1>
            </div>
            <div class="profile-info">
                <span class="user-name-display" id="globalUserName">—</span>
                <span class="user-id-display" id="globalUserId">—</span>
            </div>
        </div>

        <div class="tabs">
            <button class="tab-btn active" data-tab="news">Новости</button>
            <button class="tab-btn" data-tab="cloud">Облако</button>
            <button class="tab-btn" data-tab="python">Python</button>
            <button class="tab-btn" data-tab="ai">AI асистент</button>
        </div>

        <div id="news" class="tab-content active">
            <div class="news-card">
                Пока что ничего нет...
            </div>
        </div>

        <div id="cloud" class="tab-content">
            <div class="cloud-header">
                <h2>Облачное хранилище</h2>
                <div class="cloud-actions">
                    <input type="file" id="fileUploadInput" style="display: none;" multiple>
                    <label for="fileUploadInput" class="upload-label">Загрузить файл</label>
                    <button id="clearCloudBtn">Очистить всё</button>
                </div>
            </div>
            <div class="file-list" id="cloudFileList">
                <div class="empty-cloud">Загрузка...</div>
            </div>
        </div>

        <div id="python" class="tab-content">
            <div class="python-editor">
                <h2 style="font-size: 22px; font-weight: 500;">Python скриптинг</h2>
                <div class="code-area">
                    <textarea id="pythonCode" rows="10" placeholder='Напишите код Python...&#10;print("Привет, Hircle")&#10;for i in range(3):&#10;    print(f"Строка {i}")'></textarea>
                </div>
                <button class="run-btn" id="runPythonBtn">Выполнить код</button>
                <div>
                    <div style="font-size: 14px; margin-bottom: 8px; font-weight: 500;">Вывод:</div>
                    <div class="python-output" id="pythonOutput">Результат появится здесь...</div>
                </div>
            </div>
        </div>

        <div id="ai" class="tab-content">
            <h2 style="font-size: 22px; font-weight: 500; margin-bottom: 20px;">AI асистент</h2>
            <iframe class="ai-frame" src="https://www.deepseek.com/" title="DeepSeek AI"></iframe>
        </div>

        <footer>
            Hircle Service
        </footer>
    </div>
</div>

<script>
    // -------------------- ГЛОБАЛЬНЫЕ ДАННЫЕ --------------------
    // Функция генерации 9-символьного ID
    function generateUniqueId() {
        const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ0123456789';
        let id = '';
        for (let i = 0; i < 9; i++) {
            id += chars.charAt(Math.floor(Math.random() * chars.length));
        }
        return id;
    }

    // Получение или создание ID
    let userId = localStorage.getItem('hircle_user_id');
    if (!userId) {
        userId = generateUniqueId();
        localStorage.setItem('hircle_user_id', userId);
    }

    // Элементы
    const nameOverlay = document.getElementById('nameOverlay');
    const mainApp = document.getElementById('mainApp');
    const initialNameInput = document.getElementById('initialNameInput');
    const confirmBtn = document.getElementById('confirmNameBtn');
    const globalUserNameSpan = document.getElementById('globalUserName');
    const globalUserIdSpan = document.getElementById('globalUserId');

    // Отображение ID в шапке
    globalUserIdSpan.textContent = userId;

    // Проверка, есть ли уже имя в localStorage
    let storedName = localStorage.getItem('hircle_username');
    
    function initializeAppWithName(userName) {
        // установить имя в localStorage и интерфейс
        if (userName && userName.trim() !== "") {
            localStorage.setItem('hircle_username', userName.trim());
            globalUserNameSpan.textContent = userName.trim();
        } else {
            // если имя пустое, ставим "Пользователь"
            const fallback = "Пользователь";
            localStorage.setItem('hircle_username', fallback);
            globalUserNameSpan.textContent = fallback;
        }
        // Показать основной интерфейс
        mainApp.classList.add('visible');
        // Скрыть оверлей
        nameOverlay.classList.add('hidden');
        // после скрытия можно удалить из потока, но оставим для анимации
        setTimeout(() => {
            if(nameOverlay.style) nameOverlay.style.display = 'none';
        }, 400);
    }

    // Если имя уже есть - сразу показываем приложение без оверлея
    if (storedName && storedName.trim() !== "") {
        globalUserNameSpan.textContent = storedName;
        mainApp.classList.add('visible');
        nameOverlay.style.display = 'none';
    } else {
        // оверлей активен, ждем ввод
        mainApp.classList.remove('visible');
        nameOverlay.classList.remove('hidden');
        nameOverlay.style.display = 'flex';
    }

    // Обработчик кнопки подтверждения имени
    confirmBtn.addEventListener('click', () => {
        let nameValue = initialNameInput.value.trim();
        if (nameValue === "") {
            nameValue = "Пользователь";
        }
        initializeAppWithName(nameValue);
    });

    // Разрешить Enter в поле ввода
    initialNameInput.addEventListener('keypress', (e) => {
        if (e.key === 'Enter') {
            e.preventDefault();
            confirmBtn.click();
        }
    });

    // -------------------- ОБЛАКО (LocalStorage) --------------------
    const CLOUD_STORAGE_KEY = 'hircle_cloud_files';

    function loadCloudFiles() {
        const raw = localStorage.getItem(CLOUD_STORAGE_KEY);
        if (!raw) return [];
        try {
            return JSON.parse(raw);
        } catch(e) { return []; }
    }

    function saveCloudFiles(files) {
        localStorage.setItem(CLOUD_STORAGE_KEY, JSON.stringify(files));
        renderCloudFiles();
    }

    function renderCloudFiles() {
        const container = document.getElementById('cloudFileList');
        const files = loadCloudFiles();
        if (!files.length) {
            container.innerHTML = `<div class="empty-cloud">Облако пусто. Загрузите файлы.</div>`;
            return;
        }
        let html = `<div>`;
        files.forEach((file, idx) => {
            const fileSize = (file.size / 1024).toFixed(1) + ' KB';
            html += `
                <div class="file-item">
                    <div class="file-name">${escapeHtml(file.name)} (${fileSize})</div>
                    <div class="file-actions">
                        <button class="download" data-index="${idx}">Скачать</button>
                        <button class="delete" data-index="${idx}">Удалить</button>
                    </div>
                </div>
            `;
        });
        html += `</div>`;
        container.innerHTML = html;

        document.querySelectorAll('.file-actions .download').forEach(btn => {
            btn.addEventListener('click', (e) => {
                const idx = parseInt(btn.getAttribute('data-index'));
                downloadFileByIdx(idx);
            });
        });
        document.querySelectorAll('.file-actions .delete').forEach(btn => {
            btn.addEventListener('click', (e) => {
                const idx = parseInt(btn.getAttribute('data-index'));
                deleteFileByIdx(idx);
            });
        });
    }

    function downloadFileByIdx(idx) {
        const files = loadCloudFiles();
        if (!files[idx]) return;
        const file = files[idx];
        const byteCharacters = atob(file.content);
        const byteNumbers = new Array(byteCharacters.length);
        for (let i = 0; i < byteCharacters.length; i++) {
            byteNumbers[i] = byteCharacters.charCodeAt(i);
        }
        const byteArray = new Uint8Array(byteNumbers);
        const blob = new Blob([byteArray], { type: file.type || 'application/octet-stream' });
        const link = document.createElement('a');
        const url = URL.createObjectURL(blob);
        link.href = url;
        link.download = file.name;
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
        URL.revokeObjectURL(url);
    }

    function deleteFileByIdx(idx) {
        let files = loadCloudFiles();
        files.splice(idx, 1);
        saveCloudFiles(files);
    }

    function addFileToCloud(fileObj) {
        return new Promise((resolve, reject) => {
            const reader = new FileReader();
            reader.onload = (e) => {
                const base64 = e.target.result.split(',')[1];
                if (!base64) reject();
                const fileRecord = {
                    name: fileObj.name,
                    content: base64,
                    type: fileObj.type,
                    size: fileObj.size,
                    lastModified: fileObj.lastModified
                };
                let files = loadCloudFiles();
                files.push(fileRecord);
                saveCloudFiles(files);
                resolve();
            };
            reader.onerror = reject;
            reader.readAsDataURL(fileObj);
        });
    }

    const fileUploadInput = document.getElementById('fileUploadInput');
    if (fileUploadInput) {
        fileUploadInput.addEventListener('change', async (e) => {
            const files = Array.from(e.target.files);
            for (const f of files) {
                await addFileToCloud(f);
            }
            fileUploadInput.value = '';
            renderCloudFiles();
        });
    }

    const clearCloudBtn = document.getElementById('clearCloudBtn');
    if (clearCloudBtn) {
        clearCloudBtn.addEventListener('click', () => {
            if (confirm('Удалить все файлы из облака?')) {
                localStorage.setItem(CLOUD_STORAGE_KEY, JSON.stringify([]));
                renderCloudFiles();
            }
        });
    }

    renderCloudFiles();

    // -------------------- PYTHON ЭМУЛЯТОР --------------------
    function runPythonSimulator(code) {
        let outputLines = [];
        const printFunc = (...args) => {
            outputLines.push(args.map(arg => String(arg)).join(' '));
        };
        const sandbox = { print: printFunc };
        try {
            const funcBody = `with (__sandbox) {\n${code}\n}`;
            const dynamicFunc = new Function('__sandbox', funcBody);
            dynamicFunc(sandbox);
            return { output: outputLines.join('\n'), error: null };
        } catch (err) {
            return { output: '', error: err.message };
        }
    }

    const pythonCodeArea = document.getElementById('pythonCode');
    const pythonOutputDiv = document.getElementById('pythonOutput');
    const runPythonBtn = document.getElementById('runPythonBtn');

    if (runPythonBtn) {
        runPythonBtn.addEventListener('click', () => {
            const userCode = pythonCodeArea.value;
            if (!userCode.trim()) {
                pythonOutputDiv.innerText = 'Введите код Python.';
                return;
            }
            const { output, error } = runPythonSimulator(userCode);
            if (error) {
                pythonOutputDiv.innerHTML = `Ошибка выполнения:\n${escapeHtml(error)}`;
            } else {
                pythonOutputDiv.innerHTML = output || '(Нет вывода)';
            }
        });
    }

    if (pythonCodeArea && !pythonCodeArea.value) {
        pythonCodeArea.value = `# Пример кода\nprint("Привет, Hircle")\n\nfor i in range(5):\n    print(f"Квадрат числа {i} = {i*i}")\n\nx = 10\ny = 5\nprint("Сумма:", x + y)`;
    }

    // -------------------- ТАБЫ --------------------
    const tabs = document.querySelectorAll('.tab-btn');
    const contents = document.querySelectorAll('.tab-content');

    function switchTab(tabId) {
        contents.forEach(content => content.classList.remove('active'));
        const activeContent = document.getElementById(tabId);
        if (activeContent) activeContent.classList.add('active');
        tabs.forEach(btn => {
            const btnTab = btn.getAttribute('data-tab');
            if (btnTab === tabId) {
                btn.classList.add('active');
            } else {
                btn.classList.remove('active');
            }
        });
    }

    tabs.forEach(btn => {
        btn.addEventListener('click', () => {
            const tabId = btn.getAttribute('data-tab');
            if (tabId) switchTab(tabId);
        });
    });

    function escapeHtml(str) {
        if (!str) return '';
        return str.replace(/[&<>]/g, function(m) {
            if (m === '&') return '&amp;';
            if (m === '<') return '&lt;';
            if (m === '>') return '&gt;';
            return m;
        });
    }

    // Если имя было в localStorage, но основной интерфейс не показывается - форсируем
    if (storedName && storedName.trim() !== "") {
        if (!mainApp.classList.contains('visible')) {
            mainApp.classList.add('visible');
        }
        if (globalUserNameSpan) globalUserNameSpan.textContent = storedName;
        if (nameOverlay.style.display !== 'none') nameOverlay.style.display = 'none';
    }
</script>
</body>
</html>

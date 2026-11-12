<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tzuy Hub | Work.ink Automated Key System</title>
    <style>
        :root {
            --bg-dark: #070709;
            --card-bg: rgba(18, 18, 24, 0.72);
            --primary-red: #e50914;
            --primary-red-glow: rgba(229, 9, 20, 0.45);
            --text-main: #ffffff;
            --text-muted: #9ca3af;
            --border-glass: rgba(255, 255, 255, 0.08);
            --success-green: #10b981;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--bg-dark);
            background-image: 
                radial-gradient(circle at 15% 20%, rgba(229, 9, 20, 0.16) 0%, transparent 45%),
                radial-gradient(circle at 85% 80%, rgba(139, 0, 0, 0.18) 0%, transparent 45%);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .container {
            width: 100%;
            max-width: 460px;
            background: var(--card-bg);
            backdrop-filter: blur(18px);
            -webkit-backdrop-filter: blur(18px);
            border: 1px solid var(--border-glass);
            border-radius: 18px;
            padding: 32px 28px;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.8), 0 0 25px rgba(229, 9, 20, 0.12);
            text-align: center;
        }

        .brand-title {
            font-size: 28px;
            font-weight: 900;
            letter-spacing: 2px;
            text-transform: uppercase;
            color: var(--primary-red);
            text-shadow: 0 0 18px var(--primary-red-glow);
            margin-bottom: 6px;
        }

        .subtitle {
            font-size: 13px;
            color: var(--text-muted);
            margin-bottom: 24px;
        }

        .info-box {
            background: rgba(0, 0, 0, 0.45);
            border: 1px solid var(--border-glass);
            border-radius: 10px;
            padding: 12px 14px;
            margin-bottom: 20px;
            text-align: left;
            font-size: 12px;
        }

        .info-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 6px;
        }

        .info-row:last-child {
            margin-bottom: 0;
        }

        .info-label {
            color: var(--text-muted);
        }

        .info-value {
            font-family: monospace;
            color: #f3f4f6;
            max-width: 240px;
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
        }

        .status-badge {
            display: inline-block;
            padding: 6px 14px;
            border-radius: 999px;
            font-size: 12px;
            font-weight: 600;
            margin-bottom: 20px;
            background: rgba(255, 255, 255, 0.06);
            color: var(--text-muted);
            border: 1px solid var(--border-glass);
        }

        .status-badge.verifying {
            color: #fbbf24;
            border-color: rgba(251, 191, 36, 0.3);
            background: rgba(251, 191, 36, 0.1);
        }

        .status-badge.success {
            color: var(--success-green);
            border-color: rgba(16, 185, 129, 0.3);
            background: rgba(16, 185, 129, 0.1);
        }

        .status-badge.error {
            color: #f87171;
            border-color: rgba(248, 113, 113, 0.3);
            background: rgba(248, 113, 113, 0.1);
        }

        .btn {
            width: 100%;
            padding: 14px 20px;
            border: none;
            border-radius: 10px;
            font-size: 15px;
            font-weight: 700;
            letter-spacing: 0.8px;
            cursor: pointer;
            transition: all 0.2s ease;
            text-transform: uppercase;
        }

        .btn-primary {
            background: linear-gradient(135deg, #e50914 0%, #990000 100%);
            color: #fff;
            box-shadow: 0 6px 20px var(--primary-red-glow);
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(229, 9, 20, 0.65);
        }

        .btn-primary:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none;
        }

        .key-box {
            display: none;
            margin-top: 10px;
        }

        .key-display {
            background: rgba(0, 0, 0, 0.65);
            border: 1px dashed var(--primary-red);
            border-radius: 10px;
            padding: 15px;
            font-family: monospace;
            font-size: 17px;
            font-weight: 700;
            color: #fff;
            letter-spacing: 1px;
            margin-bottom: 14px;
            word-break: break-all;
            user-select: all;
        }

        .btn-copy {
            background: rgba(255, 255, 255, 0.1);
            color: #fff;
            border: 1px solid var(--border-glass);
        }

        .btn-copy:hover {
            background: rgba(255, 255, 255, 0.18);
        }

        .timer-text {
            margin-top: 12px;
            font-size: 12px;
            color: var(--text-muted);
        }

        .loader {
            display: inline-block;
            width: 14px;
            height: 14px;
            border: 2px solid rgba(255,255,255,0.3);
            border-radius: 50%;
            border-top-color: #fff;
            animation: spin 0.8s linear infinite;
            margin-right: 8px;
            vertical-align: middle;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }
    </style>
</head>
<body>

<div class="container">
    <div class="brand-title">TZUY HUB</div>
    <div class="subtitle">Hệ thống cấp Key tự động • Work.ink Anti-Bypass</div>

    <div class="info-box">
        <div class="info-row">
            <span class="info-label">Device HWID:</span>
            <span class="info-value" id="hwid-text">Đang tải...</span>
        </div>
        <div class="info-row">
            <span class="info-label">Bảo mật:</span>
            <span class="info-value" style="color: #10b981;">Work.ink Token v2</span>
        </div>
    </div>

    <div id="status-badge" class="status-badge">Sẵn sàng khởi tạo phiên</div>

    <!-- Khu vực nút Get Key -->
    <div id="action-section">
        <button id="get-key-btn" class="btn btn-primary" onclick="startGetKey()">
            Vượt Link Work.ink
        </button>
    </div>

    <!-- Khu vực hiển thị Key sau khi xác thực thành công -->
    <div id="key-section" class="key-box">
        <div id="key-value" class="key-display">TZUY_LOADING...</div>
        <button id="copy-btn" class="btn btn-copy" onclick="copyKey()">Sao chép Key</button>
        <div id="timer-display" class="timer-text">Thời hạn sử dụng: 24:00:00</div>
    </div>
</div>

<script>
    // =========================================================================
    // CẤU HÌNH HỆ THỐNG (THAY LINK WORK.INK CỦA BẠN VÀO ĐÂY)
    // =========================================================================
    const CONFIG = {
        // Thay bằng link Work.ink của bạn (Đã bật tính năng Key System trong dashboard Work.ink)
        WORKINK_URL: "https://work.ink/YOUR_ID/tzuy-hub-key",
        KEY_PREFIX: "TZUY_",
        KEY_DURATION_HOURS: 24
    };

    // Lấy tham số từ URL
    const urlParams = new URLSearchParams(window.location.search);
    const workinkToken = urlParams.get("token"); // Work.ink tự động gắn ?token=... khi chuyển hướng về
    let userHwid = urlParams.get("hwid");

    // Khởi tạo HWID (Ưu tiên từ URL do Script truyền vào, nếu không có thì lấy/tạo trong localStorage)
    function initHWID() {
        if (userHwid) {
            localStorage.setItem("tzuy_hwid", userHwid);
        } else {
            userHwid = localStorage.getItem("tzuy_hwid");
            if (!userHwid) {
                userHwid = "WEB-" + Math.random().toString(36).substring(2, 12).toUpperCase();
                localStorage.setItem("tzuy_hwid", userHwid);
            }
        }
        document.getElementById("hwid-text").innerText = userHwid;
    }

    // Cập nhật trạng thái giao diện
    function setStatus(text, type = "") {
        const badge = document.getElementById("status-badge");
        badge.className = "status-badge " + type;
        badge.innerHTML = text;
    }

    // Tạo chuỗi Key deterministic theo HWID + Ngày hiện tại (Giúp Script Lua dễ dàng đồng bộ kiểm tra)
    function generateKey(hwid) {
        const daySeed = Math.floor(Date.now() / (1000 * 60 * 60 * CONFIG.KEY_DURATION_HOURS));
        const rawString = `${hwid}_TZUY_SECRET_${daySeed}`;
        
        // Tạo mã hash đơn giản 16 ký tự in hoa
        let hash = 0;
        for (let i = 0; i < rawString.length; i++) {
            const char = rawString.charCodeAt(i);
            hash = ((hash << 5) - hash) + char;
            hash = hash & hash;
        }
        const hexPart = Math.abs(hash).toString(16).toUpperCase().padStart(8, "0");
        const b64Part = btoa(hwid).replace(/[^A-Z0-9]/gi, "").substring(0, 8).toUpperCase();
        
        return `${CONFIG.KEY_PREFIX}${hexPart}-${b64Part}`;
    }

    // Chuyển hướng sang Work.ink để vượt link
    function startGetKey() {
        const btn = document.getElementById("get-key-btn");
        btn.disabled = true;
        btn.innerHTML = '<span class="loader"></span> Đang chuyển hướng...';
        
        // Lưu lại HWID trước khi rời trang để khi Work.ink redirect về không bị mất
        localStorage.setItem("tzuy_hwid", userHwid);
        window.location.href = CONFIG.WORKINK_URL;
    }

    // Gọi API v2 của Work.ink để xác thực token chống bypass
    async function verifyWorkinkToken(token) {
        setStatus('<span class="loader"></span> Đang xác thực Token với Work.ink...', "verifying");
        document.getElementById("action-section").style.display = "none";

        try {
            // deleteToken=1 sẽ xóa token ngay lập tức trên hệ thống Work.ink sau khi kiểm tra
            // Ngăn chặn người dùng F5 hoặc gửi lại URL chứa token cho người khác
            const apiUrl = `https://work.ink/_api/v2/token/isValid/${encodeURIComponent(token)}?deleteToken=1`;
            const response = await fetch(apiUrl);
            
            if (!response.ok) {
                throw new Error("Lỗi kết nối máy chủ Work.ink");
            }

            const data = await response.json();

            if (data && data.valid === true) {
                // Token hợp lệ -> Cấp Key
                const newKey = generateKey(userHwid);
                const expireTime = Date.now() + (CONFIG.KEY_DURATION_HOURS * 60 * 60 * 1000);

                localStorage.setItem("tzuy_saved_key", JSON.stringify({
                    key: newKey,
                    hwid: userHwid,
                    expiresAt: expireTime
                }));

                // Xóa tham số ?token=... trên thanh địa chỉ cho sạch
                window.history.replaceState({}, document.title, window.location.pathname);

                showKeyUI(newKey, expireTime);
            } else {
                // Token giả, đã hết hạn hoặc người dùng dùng tool bypass
                setStatus("❌ Token không hợp lệ hoặc đã bị dùng! Vui lòng vượt lại.", "error");
                document.getElementById("action-section").style.display = "block";
            }
        } catch (err) {
            console.error(err);
            setStatus("⚠️ Lỗi xác thực API Work.ink. Vui lòng thử lại!", "error");
            document.getElementById("action-section").style.display = "block";
        }
    }

    // Hiển thị giao diện nhận Key và chạy đồng hồ đếm ngược
    function showKeyUI(key, expiresAt) {
        setStatus("✅ Xác thực thành công! Key đã sẵn sàng", "success");
        document.getElementById("action-section").style.display = "none";
        document.getElementById("key-section").style.display = "block";
        document.getElementById("key-value").innerText = key;

        updateCountdown(expiresAt);
        setInterval(() => updateCountdown(expiresAt), 1000);
    }

    function updateCountdown(expiresAt) {
        const remaining = expiresAt - Date.now();
        if (remaining <= 0) {
            localStorage.removeItem("tzuy_saved_key");
            location.reload();
            return;
        }
        const hours = Math.floor(remaining / (1000 * 60 * 60));
        const minutes = Math.floor((remaining % (1000 * 60 * 60)) / (1000 * 60));
        const seconds = Math.floor((remaining % (1000 * 60)) / 1000);
        document.getElementById("timer-display").innerText = 
            `Key hết hạn sau: ${String(hours).padStart(2, '0')}:${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`;
    }

    // Sao chép Key vào bộ nhớ tạm
    function copyKey() {
        const keyText = document.getElementById("key-value").innerText;
        navigator.clipboard.writeText(keyText).then(() => {
            const copyBtn = document.getElementById("copy-btn");
            copyBtn.innerText = "ĐÃ SAO CHÉP KEY!";
            copyBtn.style.background = "var(--success-green)";
            setTimeout(() => {
                copyBtn.innerText = "SAO CHÉP KEY";
                copyBtn.style.background = "";
            }, 2000);
        });
    }

    // Luồng khởi chạy chính khi tải trang
    window.onload = function() {
        initHWID();

        // 1. Nếu URL có ?token= từ Work.ink trả về -> Xác thực ngay
        if (workinkToken) {
            verifyWorkinkToken(workinkToken);
            return;
        }

        // 2. Kiểm tra xem người dùng đã có Key còn hạn trong trình duyệt chưa
        const savedData = localStorage.getItem("tzuy_saved_key");
        if (savedData) {
            try {
                const parsed = JSON.parse(savedData);
                if (parsed.hwid === userHwid && parsed.expiresAt > Date.now()) {
                    showKeyUI(parsed.key, parsed.expiresAt);
                    return;
                }
            } catch (e) {
                localStorage.removeItem("tzuy_saved_key");
            }
        }
    };
</script>

</body>
</html>

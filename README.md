# G
J
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>DIZX - Demo Lokasi & Perangkat (IP-based)</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            background: linear-gradient(135deg, #0a0f1e, #0a0a1a);
            font-family: 'Segoe UI', system-ui, 'Inter', sans-serif;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        .card {
            background: rgba(10, 15, 30, 0.85);
            backdrop-filter: blur(12px);
            border-radius: 2rem;
            border: 1px solid rgba(255, 45, 117, 0.4);
            max-width: 700px;
            width: 100%;
            padding: 2rem;
            box-shadow: 0 20px 35px -12px black;
            transition: 0.2s;
        }
        .title {
            font-size: 1.8rem;
            font-weight: 800;
            background: linear-gradient(135deg, #ff2d75, #ff98bb);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            text-align: center;
            margin-bottom: 0.5rem;
        }
        .sub {
            text-align: center;
            color: #aaafdd;
            font-size: 0.8rem;
            margin-bottom: 2rem;
            border-bottom: 1px solid rgba(255,45,117,0.3);
            display: inline-block;
            width: 100%;
            padding-bottom: 0.8rem;
        }
        .info-box {
            background: #01010f;
            border-radius: 1.2rem;
            padding: 1rem;
            margin: 1rem 0;
            border-left: 4px solid #ff2d75;
            font-family: monospace;
            word-break: break-word;
        }
        .info-label {
            color: #ff98bb;
            font-weight: 700;
            letter-spacing: 1px;
            margin-bottom: 6px;
            display: block;
        }
        .warning {
            background: rgba(255, 45, 117, 0.1);
            border-radius: 1rem;
            padding: 0.8rem;
            font-size: 0.7rem;
            color: #ff98bb;
            text-align: center;
            margin-top: 1.8rem;
        }
        button {
            background: linear-gradient(95deg, #ff2d75, #ff5e9e);
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 2rem;
            font-weight: bold;
            color: white;
            width: 100%;
            cursor: pointer;
            font-size: 1rem;
            transition: all 0.2s;
            margin: 1rem 0 0.5rem;
        }
        button:hover {
            transform: scale(0.98);
            box-shadow: 0 0 12px #ff2d75;
        }
        .status {
            font-size: 0.75rem;
            color: #6effb0;
            text-align: center;
            margin-top: 0.5rem;
        }
        hr {
            border-color: rgba(255,45,117,0.3);
            margin: 1rem 0;
        }
        @media (max-width: 500px) {
            .card { padding: 1.2rem; }
            .title { font-size: 1.3rem; }
        }
    </style>
</head>
<body>
<div class="card">
    <div class="title">📍 DIZX · IP GEOLOCATION & DEVICE INFO</div>
    <div class="sub">DEMO TEKNIS — Hanya informasi publik (IP & User-Agent)</div>

    <div class="info-box" id="ipInfo">
        <span class="info-label">🌐 ALAMAT IP PUBLIK</span>
        <span id="ipAddress">Memuat...</span>
    </div>

    <div class="info-box" id="locationInfo">
        <span class="info-label">🗺️ PERKIRAAN LOKASI (IP-BASED)</span>
        <span id="locationData">Memuat...</span>
    </div>

    <div class="info-box" id="deviceInfo">
        <span class="info-label">📱 PERANGKAT & BROWSER (User-Agent)</span>
        <span id="uaDetails">Memuat...</span>
    </div>

    <button id="refreshBtn">🔄 Refresh Data (IP & Lokasi)</button>
    <div class="status" id="statusMsg"></div>

    <hr>
    <div class="warning">
        ⚠️ PERINGATAN PENTING:<br>
        1. Lokasi yang ditampilkan adalah PERKIRAAN dari alamat IP publik (bisa berbeda jauh dari lokasi sebenarnya, misal server ISP).<br>
        2. Informasi merk HP/device diambil dari User-Agent browser (tidak 100% akurat, hanya identifikasi publik).<br>
        3. Melacak orang TANPA IZIN adalah tindakan MELANGGAR HUKUM (UU ITE Pasal 27-30).<br>
        4. Kode ini hanya untuk EDUKASI dan pengujian pada data Anda sendiri. Saya tidak bertanggung jawab atas penyalahgunaan.
    </div>
</div>

<script>
    const ipSpan = document.getElementById('ipAddress');
    const locationSpan = document.getElementById('locationData');
    const uaSpan = document.getElementById('uaDetails');
    const statusSpan = document.getElementById('statusMsg');
    const refreshBtn = document.getElementById('refreshBtn');

    // Fungsi mendapatkan user-agent dan parse perkiraan merk/device
    function getUserAgentInfo() {
        const ua = navigator.userAgent;
        let deviceType = "Unknown";
        let brandHint = "Tidak terdeteksi";

        if (/iPhone/i.test(ua)) brandHint = "Apple iPhone";
        else if (/iPad/i.test(ua)) brandHint = "Apple iPad";
        else if (/Android/i.test(ua)) {
            brandHint = "Android Device";
            const match = ua.match(/Android [\d\.]+; (.+?) Build/);
            if (match && match[1]) brandHint = match[1];
        } else if (/Windows/i.test(ua)) brandHint = "Windows PC";
        else if (/Mac/i.test(ua)) brandHint = "Apple Mac";
        else if (/Linux/i.test(ua)) brandHint = "Linux Device";
        
        let browser = "Unknown";
        if (/Edg/i.test(ua)) browser = "Microsoft Edge";
        else if (/Chrome/i.test(ua) && !/Edg/i.test(ua)) browser = "Google Chrome";
        else if (/Firefox/i.test(ua)) browser = "Mozilla Firefox";
        else if (/Safari/i.test(ua) && !/Chrome/i.test(ua)) browser = "Safari";
        
        return { raw: ua, device: brandHint, browser: browser };
    }

    // Tampilkan info user-agent
    function displayUA() {
        const info = getUserAgentInfo();
        uaSpan.innerHTML = `<strong>📱 Perkiraan Merk/Model:</strong> ${info.device}<br>
                            <strong>🌐 Browser:</strong> ${info.browser}<br>
                            <strong>🔧 User Agent mentah:</strong><br><span style="font-size:0.7rem; word-break:break-all;">${info.raw}</span>`;
    }

    // Fetch IP publik dan geolokasi dari ip-api.com (gak butuh API key)
    async function fetchIpAndLocation() {
        statusSpan.innerText = "Mengambil data IP & lokasi...";
        try {
            // Langkah 1: dapatkan IP
            const ipRes = await fetch('https://api.ipify.org?format=json');
            const ipData = await ipRes.json();
            const userIp = ipData.ip;
            ipSpan.innerText = userIp;

            // Langkah 2: dapatkan lokasi berdasarkan IP (free, non-auth)
            const geoRes = await fetch(`https://ip-api.io/json/${userIp}?fields=status,country,city,region,lat,lon,isp,org,timezone`);
            if (!geoRes.ok) throw new Error('Gagal mengambil lokasi');
            const geo = await geoRes.json();
            
            let locationText = '';
            if (geo.status === 'success') {
                locationText = `📍 ${geo.city ? geo.city + ', ' : ''}${geo.region_name ? geo.region_name + ', ' : ''}${geo.country ? geo.country : ''}<br>
                               🛰️ Koordinat (perkiraan): ${geo.lat ? geo.lat.toFixed(2) : '?'}, ${geo.lon ? geo.lon.toFixed(2) : '?'}<br>
                               📡 ISP: ${geo.org ? geo.org : geo.isp ? geo.isp : 'Tidak diketahui'}<br>
                               ⏱️ Zona waktu: ${geo.timezone || '-'}`;
            } else {
                locationText = 'Tidak dapat menentukan lokasi berdasarkan IP publik (mungkin terblokir atau VPN).';
            }
            locationSpan.innerHTML = locationText;
            statusSpan.innerText = "✅ Data terakhir diperbarui.";
        } catch (err) {
            console.error(err);
            locationSpan.innerHTML = 'Gagal mengambil data lokasi. Pastikan koneksi internet aktif.';
            statusSpan.innerText = "❌ Error saat mengambil lokasi.";
            ipSpan.innerText = 'Tidak tersedia';
        }
    }

    // init
    displayUA();
    fetchIpAndLocation();

    // refresh button
    refreshBtn.addEventListener('click', () => {
        fetchIpAndLocation();
        displayUA(); // user-agent bisa berubah jika header diubah (tapi biasanya tetap)
        statusSpan.innerText = "Memperbarui data...";
    });
</script>
</body>
</html>

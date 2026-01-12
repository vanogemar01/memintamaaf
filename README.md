[memintamaaf.html](https://github.com/user-attachments/files/24561657/memintamaaf.html)
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Permintaan Maaf dengan Gift Kado</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            text-align: center;
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 50%, #fecfef 100%); /* Gradien background yang tidak monotoon */
            padding: 50px;
            margin: 0;
            overflow-x: hidden;
        }
        .message {
            font-size: 24px;
            margin-bottom: 30px;
            color: #333;
            background: rgba(255, 255, 255, 0.8);
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
        }
        .gift-box {
            width: 200px;
            height: 200px;
            background: linear-gradient(45deg, #ff6b6b, #feca57); /* Warna kado */
            border-radius: 10px;
            position: relative;
            margin: 0 auto;
            cursor: pointer;![sedih](https://github.com/user-attachments/assets/3a20d660-d8de-4171-a663-873f06904057)

            box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
            transition: transform 0.3s;
        }
        .gift-box:hover {
            transform: scale(1.05);
        }<img width="512" height="512" alt="sadblue" src="https://git<img width="4![bunga](https://github.com/user-attachments/assets/c0f87b43-59f7-4ea0-ba7e-d040edfb6fcb)
98" height="413" alt="sad" src="https://github.com/user-attachments/assets/ec0b5250-123b-4c3d-9c59-9efd48949541" />
hub.com/user-attachments/assets/c647aae0-1b3b-4422-b7d4-91e294234359" />

        .gift-box::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 100%;
            height: 20px;
            background: #fff;
            transform: translate(-50%, -50%);
            border-radius: 5px;
        }
        .gift-box::after {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 20px;
            height: 100%;
            background: #fff;
            transform: translate(-50%, -50%);
            border-radius: 5px;
        }
        .ribbon {
            position: absolute;
            top: -10px;
            left: 50%;
            width: 0;
            height: 0;
            border-left: 10px solid transparent;
            border-right: 10px solid transparent;
            border-bottom: 20px solid #e74c3c;
            transform: translateX(-50%);
        }
        .flowers {
            display: none;
            margin-top: 30px;
        }
        .flower {
            width: 80px;
            height: 80px;
            margin: 10px;
            animation: bloom 2s ease-in-out;
            display: inline-block;
        }
        @keyframes bloom {
            0% { transform: scale(0) rotate(0deg); opacity: 0; }
            100% { transform: scale(1) rotate(360deg); opacity: 1; }
        }
        button {
            display: none; /* Sembunyikan tombol, gunakan klik pada kado */
        }
        .extra-flowers {
            position: absolute;
            top: 10%;
            left: 10%;
            width: 50px;
            height: 50px;
            opacity: 0.7;
            animation: float 3s ease-in-out infinite;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }
    </style>
</head>
<body>
    <h1>Permintaan Maaf</h1>
    <div class="message">
        <p>Hai teman</p>
        <p>Aku sangat menyesal telah membuatmu marah. Sebagai teman, aku tidak bermaksud menyakitimu. Aku minta maaf dari lubuk hati yang paling dalam.</p>
        <p>Aku berjanji tidak akan mengulanginya lagi. Plss maafkan aku yang sangat tidak jelas inih</p>
    </div>
    
    <!-- Gift Kado yang Berbentuk Kotak -->
    <div class="gift-box" onclick="openGift()">
        <div class="ribbon"></div>
    </div>
    
    <!-- Bunga Tambahan di Background -->
    <img src="sad.png" alt="Bunga Latar" class="extra-flowers">
    <img src="sad.png" alt="Bunga Latar" class="extra-flowers" style="top: 20%; left: 80%;">
    <img src="sadblue.png" alt="Bunga Latar" class="extra-flowers" style="top: 70%; left: 20%;">
    
    <div class="flowers" id="flowers">
        <img src="bunga.jpg" alt="Karangan Bunga" class="flower">
        <p>Semoga aku dimaafkan hiks! Maaf karena sudah membuatmu marah ya, teman.</p>
    </div>

    <script>
        function openGift() {
            document.querySelector('.gift-box').style.display = 'none'; // Sembunyikan kado setelah diklik
            document.getElementById('flowers').style.display = 'block';
        }
    </script>
</body>
</html>

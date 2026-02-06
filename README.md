<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Surat Cinta Digital</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="card">
    <h2>💌 Surat Cinta</h2>

    <p class="info">
        Untuk: <b id="nama">Lilis Karlina Awaliahh</b><br>
        Jadian sejak: <b id="tanggal">17 Agustus 2025</b><br>
        Lama jadian: <b id="lamaJadian">0 hari</b><br>
        <span id="countdown"></span>
    </p>

    <input type="password" id="password" placeholder="Masukkan password">
    <button class="btn" onclick="bukaSurat()">Buka Surat</button>

    <div class="surat" id="surat">
        <p id="isiSurat"></p>
        <div class="btn-group">
            <button onclick="gantiSurat()">💬 Ganti Pesan</button>
            <button onclick="playMusic()">🎶 Musik</button>
        </div>
    </div>
</div>

<audio id="music" src="music.mp3"></audio>

<script src="script.js"></script>
</body>
</html>

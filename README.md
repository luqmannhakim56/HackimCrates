# HackimCrates
<!doctype html>
<html lang="ms">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>@HackimCrates — Link Page</title>

  <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">

  <!-- Font Awesome (ikon) -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" integrity="sha512-..." crossorigin="anonymous" referrerpolicy="no-referrer" />

  <style>
    :root{
      --bg:#efecec;
      --card:#ffffff;
      --muted:#666;
      --accent:#111;
      --radius:14px;
      --shadow: 0 8px 20px rgba(15,15,15,0.08);
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family:Inter,system-ui,Segoe UI,Roboto,"Helvetica Neue",Arial;
      background: linear-gradient(180deg, #f6f5f7 0%, #efecec 100%);
      color:var(--accent);
      display:flex;
      align-items:flex-start;
      justify-content:center;
      min-height:100vh;
      padding:36px 16px;
    }
    .container{
      width:100%;
      max-width:420px;
    }

    .profile {
      text-align:center;
      margin-bottom:18px;
    }
    .avatar{
      width:120px;
      height:120px;
      margin:0 auto 12px;
      border-radius:50%;
      overflow:hidden;
      border:6px solid rgba(255,255,255,0.9);
      box-shadow:0 6px 18px rgba(15,15,15,0.08);
      background:#ddd;
      display:flex;
      align-items:center;
      justify-content:center;
    }
    .avatar img{width:100%;height:100%;object-fit:cover;display:block}

    .handle{
      font-weight:700;
      font-size:20px;
      letter-spacing:0.2px;
    }
    .sub{color:var(--muted); font-size:14px; margin-top:6px}

    .links {
      margin-top:18px;
      display:flex;
      flex-direction:column;
      gap:12px;
    }
    .link-card{
      background:var(--card);
      padding:14px;
      border-radius:12px;
      box-shadow:var(--shadow);
      display:flex;
      align-items:center;
      gap:12px;
      text-decoration:none;
      color:var(--accent);
      transition:transform .12s ease, box-shadow .12s ease;
    }
    .link-card:hover{ transform:translateY(-4px) }
    .link-thumb{
      width:56px;
      height:56px;
      border-radius:10px;
      background:#f3f3f5;
      display:flex;
      align-items:center;
      justify-content:center;
      font-size:20px;
      flex-shrink:0;
      overflow:hidden;
    }
    .link-meta{
      flex:1;
      display:flex;
      flex-direction:column;
    }
    .link-title{font-weight:600}
    .link-desc{font-size:13px;color:var(--muted); margin-top:4px}

    /* small footer */
    .footer{
      text-align:center;
      color:var(--muted);
      font-size:13px;
      margin-top:18px;
    }

    /* responsive tweaks */
    @media (max-width:420px){
      body{padding:24px 12px}
      .avatar{width:100px;height:100px}
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- CONFIG: tukar sini -->
    <div class="profile">
      <div class="avatar">
        <!-- letak link gambar profile di bawah -->
        <img src="https://i.pravatar.cc/300?img=12" alt="avatar">
      </div>
      <div class="handle">@hanifloid</div>
      <div class="sub">Personal trainer & content creator</div>
    </div>

    <div class="links">
      <!-- contoh link: website -->
      <a class="link-card" href="https://contohblog.com" target="_blank" rel="noopener noreferrer">
        <div class="link-thumb"><i class="fa-solid fa-globe"></i></div>
        <div class="link-meta">
          <div class="link-title">Website / Shop</div>
          <div class="link-desc">Dapatkan MRP Chocolate di Shopee</div>
        </div>
        <div class="icon"><i class="fa-solid fa-chevron-right"></i></div>
      </a>

      <!-- WhatsApp (click-to-chat with prefilled text) -->
      <a class="link-card" href="https://wa.me/60123456789?text=Hai%2C%20saya%20nak%20tanya%20pasal%20produk." target="_blank" rel="noopener noreferrer">
        <div class="link-thumb" style="background:#e6f9ef"><i class="fa-brands fa-whatsapp" style="font-size:20px;color:#089b4b"></i></div>
        <div class="link-meta">
          <div class="link-title">WhatsApp</div>
          <div class="link-desc">Chat terus — mesej siap ditulis</div>
        </div>
        <div class="icon"><i class="fa-solid fa-chevron-right"></i></div>
      </a>

      <!-- Telegram -->
      <a class="link-card" href="https://t.me/username" target="_blank" rel="noopener noreferrer">
        <div class="link-thumb"><i class="fa-brands fa-telegram"></i></div>
        <div class="link-meta">
          <div class="link-title">Telegram</div>
          <div class="link-desc">Buka channel / DM</div>
        </div>
        <div class="icon"><i class="fa-solid fa-chevron-right"></i></div>
      </a>

      <!-- Instagram -->
      <a class="link-card" href="https://instagram.com/username" target="_blank" rel="noopener noreferrer">
        <div class="link-thumb"><i class="fa-brands fa-instagram"></i></div>
        <div class="link-meta">
          <div class="link-title">Instagram</div>
          <div class="link-desc">Lihat feed & stories</div>
        </div>
        <div class="icon"><i class="fa-solid fa-chevron-right"></i></div>
      </a>

      <!-- Example: TikTok / Facebook -->
      <a class="link-card" href="https://facebook.com/username" target="_blank" rel="noopener noreferrer">
        <div class="link-thumb"><i class="fa-brands fa-facebook"></i></div>
        <div class="link-meta">
          <div class="link-title">Facebook Page</div>
          <div class="link-desc">Hanif Loid</div>
        </div>
        <div class="icon"><i class="fa-solid fa-chevron-right"></i></div>
      </a>
    </div>

    <div class="footer">Made with ❤️ — edit the links in the code</div>
  </div>
</body>
</html>

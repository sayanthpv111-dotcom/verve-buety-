<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Verve — Your beauty, our passion</title>
  <meta name="description" content="Verve salon — Facial, Manicure, Haircut, Steam Bath. Book via WhatsApp." />
  <style>
    :root{
      --accent:#ff7fb0; /* soft pink */
      --accent-2:#ffd6e6;
      --bg:#fff8fb;
      --text:#2b2b2b;
      --muted:#6b6b6b;
      --card:#ffffff;
      font-family: Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    *{box-sizing:border-box}
    body{margin:0;background:var(--bg);color:var(--text);line-height:1.45}
    header{background:linear-gradient(180deg,var(--accent),var(--accent-2));padding:36px 18px;text-align:center;color:#fff}
    header h1{margin:0;font-size:28px;letter-spacing:0.6px}
    header p{margin:8px 0 0;font-weight:500;opacity:0.95}
    .wrap{max-width:980px;margin:22px auto;padding:0 18px}
    .card{background:var(--card);border-radius:14px;padding:18px;margin-bottom:18px;box-shadow:0 6px 20px rgba(0,0,0,0.06)}
    .services{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:12px}
    .service{padding:14px;border-radius:10px;background:linear-gradient(180deg,#fff,#fff9fb);text-align:center}
    .service h3{margin:6px 0;font-size:16px}
    .service p{margin:0;color:var(--muted);font-size:14px}
    .cta{display:flex;gap:12px;flex-wrap:wrap;align-items:center}
    .whatsapp-btn{display:inline-flex;gap:10px;align-items:center;background:#25D366;color:white;padding:12px 16px;border-radius:10px;text-decoration:none;font-weight:600}
    .call-btn{display:inline-flex;gap:10px;align-items:center;background:transparent;color:var(--accent);padding:10px 14px;border-radius:10px;border:2px solid var(--accent);text-decoration:none;font-weight:600}
    .contact-list{display:flex;flex-direction:column;gap:8px}
    footer{margin-top:6px;padding:18px;text-align:center;color:var(--muted);font-size:14px}
    .hero-row{display:flex;gap:18px;align-items:center;flex-wrap:wrap}
    .hero-img{flex:1 1 260px;min-height:160px;background:linear-gradient(135deg,var(--accent-2),#fff);border-radius:12px;display:flex;align-items:center;justify-content:center}
    .hero-img img{max-width:100%;height:auto;border-radius:10px}
    @media (max-width:640px){header{padding:28px 12px}header h1{font-size:22px}}
    .address{font-weight:600;color:var(--text)}
    .small{font-size:13px;color:var(--muted)}
  </style>
</head>
<body>
  <header>
    <h1>Verve</h1>
    <p>Your beauty, our passion</p>
  </header>  <main class="wrap">
    <section class="card hero-row">
      <div style="flex:1 1 320px">
        <h2 style="margin:0 0 8px">Welcome to Verve</h2>
        <p class="small" style="margin:0 0 14px">Professional facial, manicure, haircut and steam bath services in Thallassery — Naragapuram, Kannur, Kerala.</p><div class="cta">
      <a class="whatsapp-btn" id="waButton" href="#" target="_blank" rel="noopener">💬 Book on WhatsApp</a>
      <a class="call-btn" href="tel:+918921668552">📞 Call: +91 89216 68552</a>
    </div>

    <div style="margin-top:14px" class="contact-list">
      <div><span class="address">Address:</span> Thallassery, Naragapuram, Kannur, Kerala</div>
      <div class="small">Open: Mon–Sat • 09:00 AM – 07:00 PM</div>
      <div class="small">Follow-up reminders & custom packages available on request.</div>
    </div>
  </div>

  <div class="hero-img">
    <!-- decorative image placeholder -->
    <img alt="beauty" src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='600' height='400'><rect rx='12' width='100%' height='100%' fill='%23ffeff6'/><text x='50%' y='50%' dominant-baseline='middle' text-anchor='middle' font-family='Arial' font-size='28' fill='%23ff7fb0'>Verve</text></svg>" />
  </div>
</section>

<section class="card">
  <h3 style="margin-top:0">Our Services</h3>
  <div class="services">
    <div class="service">
      <h3>Facial</h3>
      <p>Deep cleansing, brightening & glow treatments</p>
    </div>
    <div class="service">
      <h3>Manicure</h3>
      <p>Grooming, polish, and nail art options</p>
    </div>
    <div class="service">
      <h3>Haircut</h3>
      <p>Professional styling for men & women</p>
    </div>
    <div class="service">
      <h3>Steam Bath</h3>
      <p>Relaxing steam therapy and detox</p>
    </div>
  </div>
</section>

<section class="card">
  <h3 style="margin-top:0">How to Book</h3>
  <ol style="padding-left:18px;margin:8px 0 0">
    <li>Tap the <strong>Book on WhatsApp</strong> button.</li>
    <li>Send us a message with your preferred service, date and time.</li>
    <li>We'll confirm availability and reply with a booking update.</li>
  </ol>
  <p class="small" style="margin-top:10px">Pro tip: include your name and phone number in the WhatsApp message for faster confirmation.</p>
</section>

<section class="card">
  <h3 style="margin-top:0">Location</h3>
  <p class="small">Find us on Google Maps:</p>
  <p style="margin:8px 0"><a href="https://www.google.com/maps/search/?api=1&query=Thallassery+Naragapuram+Kannur+Kerala" target="_blank" rel="noopener">Open map — Thallassery, Naragapuram, Kannur, Kerala</a></p>
</section>

  </main>  <footer>
    © Verve — Your beauty, our passion • <span class="small">Phone: +91 89216 68552</span>
  </footer>  <script>
    // WhatsApp link with pre-filled message
    (function(){
      var phone = '+918921668552';
      var message = encodeURIComponent('Hi Verve, I would like to book an appointment for [service]. My preferred date & time is: [dd-mm-yyyy hh:mm]. My name: ');
      var waLink = 'https://wa.me/' + phone.replace('+','') + '?text=' + message;
      var btn = document.getElementById('waButton');
      btn.href = waLink;
    })();
  </script></body>
</html>

<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>आपकी फार्मेसी - विश्वसनीय मेडिकल स्टोर</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: Arial, sans-serif; }
    body { background: #f4f7f6; color: #333; line-height: 1.6; }
    header { background: #0a7e5c; color: #fff; padding: 16px 20px; text-align: center; }
    header h1 { font-size: 26px; }
    header p { font-size: 14px; opacity: 0.9; }
    nav { background: #065c43; padding: 10px; text-align: center; }
    nav a { color: #fff; text-decoration: none; margin: 0 12px; font-weight: bold; font-size: 14px; }
    .hero { background: #e6f4f0; padding: 40px 20px; text-align: center; }
    .hero h2 { color: #065c43; margin-bottom: 10px; }
    .btn { display: inline-block; background: #25D366; color: #fff; padding: 12px 24px; border-radius: 6px; text-decoration: none; font-weight: bold; margin-top: 15px; }
    .container { max-width: 1000px; margin: 30px auto; padding: 0 20px; }
    .search-box { width: 100%; padding: 12px; margin-bottom: 20px; border: 1px solid #ccc; border-radius: 6px; font-size: 16px; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 20px; }
    .card { background: #fff; padding: 20px; border-radius: 8px; box-shadow: 0 2px 6px rgba(0,0,0,0.08); text-align: center; }
    .card h3 { color: #0a7e5c; margin-bottom: 8px; font-size: 18px; }
    .card .price { font-weight: bold; color: #333; margin: 8px 0; }
    .order-btn { display: inline-block; background: #0a7e5c; color: #fff; padding: 8px 16px; border-radius: 4px; text-decoration: none; font-size: 14px; margin-top: 8px; }
    .info-section { background: #fff; padding: 25px; border-radius: 8px; margin-top: 30px; box-shadow: 0 2px 6px rgba(0,0,0,0.08); }
    footer { background: #065c43; color: #fff; text-align: center; padding: 15px; margin-top: 40px; font-size: 14px; }
  </style>
</head>
<body>

  <header>
    <h1>शर्मा मेडिकल & फार्मेसी</h1>
    <p>100% असली दवाइयाँ | होम डिलीवरी उपलब्ध | सुबह 8 से रात 10 बजे तक</p>
  </header>

  <nav>
    <a href="#medicines">दवाइयाँ</a>
    <a href="#about">हमारे बारे में</a>
    <a href="#contact">संपर्क करें</a>
  </nav>

  <section class="hero">
    <h2>घर बैठे दवाइयाँ मंगवाएँ</h2>
    <p>डॉक्टर के पर्चे (Prescription) की फोटो WhatsApp पर भेजें और तेज़ डिलीवरी पाएँ।</p>
    <a class="btn" href="https://wa.me/919876543210?text=नमस्ते,%20मुझे%20दवाई%20ऑर्डर%20करनी%20है।" target="_blank">WhatsApp पर पर्चा भेजें</a>
  </section>

  <div class="container" id="medicines">
    <h2 style="margin-bottom: 15px; color: #065c43;">लोकप्रिय दवाइयाँ और हेल्थ प्रोडक्ट्स</h2>
    <input type="text" id="searchInput" class="search-box" onkeyup="searchMedicines()" placeholder="दवाई या प्रोडक्ट का नाम खोजें...">
    
    <div class="grid" id="medicineList">
      <div class="card">
        <h3>Paracetamol 500mg</h3>
        <p>बुखार और हल्के दर्द के लिए</p>
        <p class="price">₹20 / स्ट्रिप</p>
        <a class="order-btn" href="https://wa.me/919876543210?text=मुझे%20Paracetamol%20500mg%20ऑर्डर%20करना%20है।" target="_blank">ऑर्डर करें</a>
      </div>
      <div class="card">
        <h3>Digital Thermometer</h3>
        <p>सटीक तापमान मापने के लिए</p>
        <p class="price">₹180</p>
        <a class="order-btn" href="https://wa.me/919876543210?text=मुझे%20Digital%20Thermometer%20ऑर्डर%20करना%20है।" target="_blank">ऑर्डर करें</a>
      </div>
      <div class="card">
        <h3>ORS Packet</h3>
        <p>कमजोरी और डिहाइड्रेशन में</p>
        <p class="price">₹22 / पैकेट</p>
        <a class="order-btn" href="https://wa.me/919876543210?text=मुझे%20ORS%20Packet%20ऑर्डर%20करना%20है।" target="_blank">ऑर्डर करें</a>
      </div>
      <div class="card">
        <h3>Hand Sanitizer (100ml)</h3>
        <p>कीटाणुओं से सुरक्षा के लिए</p>
        <p class="price">₹50</p>
        <a class="order-btn" href="https://wa.me/919876543210?text=मुझे%20Hand%20Sanitizer%20ऑर्डर%20करना%20है।" target="_blank">ऑर्डर करें</a>
      </div>
    </div>

    <div class="info-section" id="about">
      <h2 style="color: #065c43; margin-bottom: 10px;">हमारे बारे में</h2>
      <p>हम आपके क्षेत्र में विश्वसनीय और प्रमाणित दवाइयाँ उपलब्ध कराते हैं। सभी प्रकार की अंग्रेजी दवाइयाँ, बेबी केयर, और सर्जिकल सामान उचित दाम पर मिलते हैं।</p>
    </div>

    <div class="info-section" id="contact">
      <h2 style="color: #065c43; margin-bottom: 10px;">संपर्क करें</h2>
      <p><strong>पता:</strong> मेन रोड, बस स्टैंड के पास (अपना पूरा पता लिखें)</p>
      <p><strong>फोन / WhatsApp:</strong> +91 98765 43210</p>
      <p><strong>समय:</strong> सोमवार - रविवार, सुबह 8:00 AM से रात 10:00 PM</p>
    </div>
  </div>

  <footer>
    <p>© 2026 शर्मा मेडिकल & फार्मेसी | सभी अधिकार सुरक्षित</p>
  </footer>

  <script>
    function searchMedicines() {
      let input = document.getElementById('searchInput').value.toLowerCase();
      let cards = document.querySelectorAll('#medicineList .card');
      cards.forEach(card => {
        let text = card.innerText.toLowerCase();
        card.style.display = text.includes(input) ? '' : 'none';
      });
    }
  </script>

</body>
</html>

<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>ซีฟู้ดถังแตก | บุฟเฟ่ต์ซีฟู้ด เริ่มต้น 399 บาท</title>

  <style>
    /* =========================
       ตั้งค่าสีและรูปแบบเว็บไซต์
    ========================== */
    :root {
      --red: #b71c1c;
      --dark-red: #6d1010;
      --orange: #f57c00;
      --light-orange: #ffb347;
      --brown: #4e342e;
      --dark: #121212;
      --black: #080808;
      --cream: #fff4e6;
      --white: #ffffff;
      --gray: #dddddd;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
    }

    body {
      font-family: Arial, "Tahoma", sans-serif;
      background-color: var(--cream);
      color: var(--dark);
      line-height: 1.6;
    }

    /* =========================
       เมนูด้านบน
    ========================== */
    header {
      position: sticky;
      top: 0;
      z-index: 1000;
      background: rgba(8, 8, 8, 0.96);
      border-bottom: 3px solid var(--orange);
    }

    nav {
      width: 90%;
      max-width: 1200px;
      margin: auto;
      min-height: 75px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      color: var(--orange);
      font-size: 28px;
      font-weight: bold;
      text-decoration: none;
    }

    .logo span {
      color: #ff3d00;
    }

    .nav-links {
      display: flex;
      list-style: none;
      gap: 22px;
    }

    .nav-links a {
      color: white;
      text-decoration: none;
      font-size: 16px;
      transition: 0.3s;
    }

    .nav-links a:hover {
      color: var(--orange);
    }

    /* =========================
       ส่วนหน้าหลัก
    ========================== */
    .hero {
      min-height: 650px;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      color: white;

      background:
        linear-gradient(
          rgba(0, 0, 0, 0.72),
          rgba(80, 20, 0, 0.8)
        ),
        url("https://images.unsplash.com/photo-1559339352-11d035aa65de?auto=format&fit=crop&w=1600&q=80");

      background-size: cover;
      background-position: center;
    }

    .hero-content {
      width: 90%;
      max-width: 900px;
    }

    .hero h1 {
      font-size: clamp(45px, 8vw, 90px);
      color: var(--orange);
      text-shadow: 4px 4px 0 var(--dark-red);
      margin-bottom: 10px;
    }

    .hero h2 {
      font-size: clamp(25px, 4vw, 45px);
      margin-bottom: 20px;
    }

    .hero p {
      font-size: 20px;
      margin-bottom: 30px;
    }

    .price-box {
      display: inline-block;
      background: var(--red);
      border: 4px solid var(--orange);
      border-radius: 20px;
      padding: 15px 35px;
      margin-bottom: 30px;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.5);
    }

    .price-box small {
      display: block;
      font-size: 18px;
    }

    .price-box strong {
      color: #ffd180;
      font-size: 55px;
    }

    .button {
      display: inline-block;
      padding: 14px 30px;
      margin: 5px;
      border-radius: 30px;
      text-decoration: none;
      font-size: 18px;
      font-weight: bold;
      transition: 0.3s;
    }

    .button-primary {
      background: var(--orange);
      color: var(--black);
    }

    .button-primary:hover {
      background: #ffb300;
      transform: translateY(-4px);
    }

    .button-outline {
      border: 2px solid white;
      color: white;
    }

    .button-outline:hover {
      background: white;
      color: var(--dark);
    }

    /* =========================
       ส่วนเนื้อหา
    ========================== */
    section {
      padding: 80px 8%;
    }

    .section-title {
      text-align: center;
      margin-bottom: 45px;
    }

    .section-title h2 {
      font-size: 40px;
      color: var(--red);
    }

    .section-title p {
      color: #666;
      margin-top: 8px;
      font-size: 18px;
    }

    .section-title .line {
      width: 100px;
      height: 5px;
      background: var(--orange);
      margin: 12px auto;
      border-radius: 10px;
    }

    /* =========================
       จุดเด่น
    ========================== */
    .features {
      background: var(--dark);
      color: white;
    }

    .features .section-title h2 {
      color: var(--orange);
    }

    .features .section-title p {
      color: #ddd;
    }

    .feature-grid {
      max-width: 1200px;
      margin: auto;
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 20px;
    }

    .feature-card {
      text-align: center;
      padding: 30px 20px;
      background: #242424;
      border-bottom: 5px solid var(--orange);
      border-radius: 15px;
      transition: 0.3s;
    }

    .feature-card:hover {
      transform: translateY(-8px);
      background: var(--brown);
    }

    .feature-card .icon {
      font-size: 50px;
      margin-bottom: 15px;
    }

    .feature-card h3 {
      color: var(--light-orange);
      margin-bottom: 10px;
    }

    /* =========================
       เมนูอาหาร
    ========================== */
    .menu-grid {
      max-width: 1200px;
      margin: auto;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 25px;
    }

    .menu-card {
      background: white;
      border-radius: 18px;
      overflow: hidden;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.12);
      transition: 0.3s;
    }

    .menu-card:hover {
      transform: translateY(-8px);
    }

    .menu-image {
      height: 190px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 80px;
      background: linear-gradient(
        135deg,
        var(--red),
        var(--orange)
      );
    }

    .menu-content {
      padding: 22px;
    }

    .menu-content h3 {
      color: var(--brown);
      margin-bottom: 10px;
      font-size: 23px;
    }

    .menu-content p {
      color: #666;
    }

    /* =========================
       ราคา
    ========================== */
    .pricing {
      background:
        linear-gradient(
          rgba(40, 10, 0, 0.92),
          rgba(10, 10, 10, 0.95)
        );
      color: white;
    }

    .pricing .section-title h2 {
      color: var(--orange);
    }

    .pricing .section-title p {
      color: #ddd;
    }

    .price-grid {
      max-width: 1100px;
      margin: auto;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 25px;
    }

    .price-card {
      background: white;
      color: var(--dark);
      text-align: center;
      padding: 35px 25px;
      border-radius: 20px;
      position: relative;
    }

    .price-card.popular {
      border: 5px solid var(--orange);
      transform: scale(1.05);
    }

    .popular-label {
      position: absolute;
      top: -18px;
      left: 50%;
      transform: translateX(-50%);
      background: var(--red);
      color: white;
      padding: 7px 25px;
      border-radius: 30px;
      font-weight: bold;
    }

    .price-card h3 {
      color: var(--red);
      font-size: 28px;
    }

    .price {
      font-size: 55px;
      color: var(--orange);
      font-weight: bold;
      margin: 15px 0;
    }

    .price-card ul {
      list-style: none;
      text-align: left;
      margin: 20px 0;
    }

    .price-card li {
      padding: 8px 0;
      border-bottom: 1px solid #ddd;
    }

    /* =========================
       โปรโมชั่น
    ========================== */
    .promotion-grid {
      max-width: 1100px;
      margin: auto;
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 25px;
    }

    .promotion-card {
      padding: 35px;
      border-radius: 20px;
      color: white;
      background: linear-gradient(
        135deg,
        var(--red),
        var(--dark-red)
      );
      box-shadow: 0 10px 25px rgba(100, 0, 0, 0.25);
    }

    .promotion-card.orange {
      background: linear-gradient(
        135deg,
        var(--orange),
        #d84315
      );
    }

    .promotion-card h3 {
      font-size: 30px;
      margin-bottom: 12px;
    }

    .promotion-card .big {
      font-size: 45px;
      font-weight: bold;
      color: #ffe0b2;
    }

    /* =========================
       รีวิว
    ========================== */
    .reviews {
      background: #2a1b18;
      color: white;
    }

    .reviews .section-title h2 {
      color: var(--orange);
    }

    .reviews .section-title p {
      color: #ddd;
    }

    .review-grid {
      max-width: 1200px;
      margin: auto;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 25px;
    }

    .review-card {
      background: white;
      color: var(--dark);
      padding: 28px;
      border-radius: 18px;
      border-top: 6px solid var(--orange);
    }

    .stars {
      color: var(--orange);
      font-size: 22px;
      margin-bottom: 15px;
    }

    .review-card p {
      font-style: italic;
      margin-bottom: 18px;
    }

    .customer {
      color: var(--red);
      font-weight: bold;
    }

    /* =========================
       การเดินทาง
    ========================== */
    .location-grid {
      max-width: 1100px;
      margin: auto;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 35px;
      align-items: center;
    }

    .location-info {
      background: white;
      padding: 35px;
      border-radius: 18px;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
    }

    .location-info h3 {
      color: var(--red);
      font-size: 28px;
      margin-bottom: 15px;
    }

    .location-info p {
      margin: 12px 0;
      font-size: 17px;
    }

    .map-box {
      min-height: 380px;
      border-radius: 18px;
      background:
        linear-gradient(
          rgba(0, 0, 0, 0.45),
          rgba(0, 0, 0, 0.45)
        ),
        url("https://images.unsplash.com/photo-1524666041070-9d87656c25bb?auto=format&fit=crop&w=1000&q=80");

      background-size: cover;
      background-position: center;
      display: flex;
      justify-content: center;
      align-items: center;
      color: white;
      text-align: center;
      padding: 20px;
    }

    .map-box h3 {
      font-size: 30px;
    }

    /* =========================
       ติดต่อ
    ========================== */
    .contact {
      background: var(--black);
      color: white;
    }

    .contact .section-title h2 {
      color: var(--orange);
    }

    .contact .section-title p {
      color: #ddd;
    }

    .contact-grid {
      max-width: 1000px;
      margin: auto;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    .contact-card {
      background: #242424;
      padding: 30px 20px;
      text-align: center;
      border-radius: 15px;
    }

    .contact-card .icon {
      font-size: 42px;
      margin-bottom: 10px;
    }

    .contact-card h3 {
      color: var(--orange);
      margin-bottom: 8px;
    }

    .contact-card a {
      color: white;
      text-decoration: none;
    }

    /* =========================
       ส่วนท้าย
    ========================== */
    footer {
      background: #050505;
      color: #aaa;
      text-align: center;
      padding: 25px;
      border-top: 2px solid var(--red);
    }

    /* =========================
       ปุ่มกลับด้านบน
    ========================== */
    .top-button {
      position: fixed;
      right: 25px;
      bottom: 25px;
      width: 50px;
      height: 50px;
      border-radius: 50%;
      background: var(--red);
      color: white;
      display: flex;
      align-items: center;
      justify-content: center;
      text-decoration: none;
      font-size: 24px;
      border: 2px solid var(--orange);
    }

    /* =========================
       รองรับโทรศัพท์
    ========================== */
    @media (max-width: 900px) {

      .nav-links {
        display: none;
      }

      .feature-grid,
      .menu-grid,
      .price-grid,
      .review-grid,
      .contact-grid {
        grid-template-columns: repeat(2, 1fr);
      }

      .location-grid {
        grid-template-columns: 1fr;
      }

      .price-card.popular {
        transform: none;
      }
    }

    @media (max-width: 600px) {

      section {
        padding: 60px 5%;
      }

      .feature-grid,
      .menu-grid,
      .price-grid,
      .promotion-grid,
      .review-grid,
      .contact-grid {
        grid-template-columns: 1fr;
      }

      .hero {
        min-height: 600px;
      }

      .hero h1 {
        font-size: 52px;
      }

      .price-box strong {
        font-size: 45px;
      }
    }

  </style>
</head>

<body>

  <!-- เมนูด้านบน -->
  <header>
    <nav>

      <a href="#home" class="logo">
        ซีฟู้ด<span>ถังแตก</span>
      </a>

      <ul class="nav-links">
        <li><a href="#home">หน้าแรก</a></li>
        <li><a href="#menu">เมนูอาหาร</a></li>
        <li><a href="#price">ราคา</a></li>
        <li><a href="#promotion">โปรโมชั่น</a></li>
        <li><a href="#location">การเดินทาง</a></li>
        <li><a href="#contact">ติดต่อเรา</a></li>
      </ul>

    </nav>
  </header>


  <!-- หน้าแรก -->
  <section class="hero" id="home">

    <div class="hero-content">

      <h1>🦐 ซีฟู้ดถังแตก 🦀</h1>

      <h2>
        อิ่มไม่อั้น จัดเต็มทั้งทะเล
      </h2>

      <p>
        กุ้ง หอย ปู ปลา และอาหารทะเลสดใหม่
        พร้อมน้ำจิ้มซีฟู้ดรสเด็ด
      </p>

      <div class="price-box">

        <small>บุฟเฟ่ต์เริ่มต้นเพียง</small>

        <strong>399 บาท</strong>

        <small>ต่อท่าน</small>

      </div>

      <br>

      <a href="#price" class="button button-primary">
        ดูราคาแพ็กเกจ
      </a>

      <a href="#location" class="button button-outline">
        ดูเส้นทางร้าน
      </a>

    </div>

  </section>


  <!-- จุดเด่น -->
  <section class="features">

    <div class="section-title">

      <h2>ทำไมต้องซีฟู้ดถังแตก?</h2>

      <div class="line"></div>

      <p>
        สด คุ้ม อร่อย จัดเต็มทุกมื้อ
      </p>

    </div>

    <div class="feature-grid">

      <div class="feature-card">

        <div class="icon">🦐</div>

        <h3>ซีฟู้ดสด</h3>

        <p>
          คัดวัตถุดิบสดใหม่
          พร้อมเสิร์ฟทุกวัน
        </p>

      </div>

      <div class="feature-card">

        <div class="icon">🍲</div>

        <h3>น้ำจิ้มเด็ด</h3>

        <p>
          น้ำจิ้มซีฟู้ดสูตรพิเศษ
          เปรี้ยว เผ็ด แซ่บ
        </p>

      </div>

      <div class="feature-card">

        <div class="icon">🔥</div>

        <h3>ปรุงสด</h3>

        <p>
          อาหารปรุงร้อน
          หอมอร่อยทุกจาน
        </p>

      </div>

      <div class="feature-card">

        <div class="icon">💰</div>

        <h3>คุ้มราคา</h3>

        <p>
          เริ่มต้นเพียง 399 บาท
          อิ่มได้แบบไม่จำกัด
        </p>

      </div>

    </div>

  </section>


  <!-- เมนูอาหาร -->
  <section id="menu">

    <div class="section-title">

      <h2>เมนูอาหาร</h2>

      <div class="line"></div>

      <p>
        ซีฟู้ดหลากหลาย พร้อมอาหารทานเล่น
      </p>

    </div>

    <div class="menu-grid">

      <div class="menu-card">

        <div class="menu-image">🦐</div>

        <div class="menu-content">

          <h3>กุ้งสด</h3>

          <p>
            กุ้งสดตัวใหญ่
            ย่างหรือเผาร้อน ๆ
          </p>

        </div>

      </div>


      <div class="menu-card">

        <div class="menu-image">🦀</div>

        <div class="menu-content">

          <h3>ปูม้า</h3>

          <p>
            ปูม้าสด เนื้อหวาน
            ทานคู่กับน้ำจิ้มซีฟู้ด
          </p>

        </div>

      </div>


      <div class="menu-card">

        <div class="menu-image">🦪</div>

        <div class="menu-content">

          <h3>หอยนางรม</h3>

          <p>
            หอยสด เสิร์ฟพร้อม
            เครื่องเคียงรสเด็ด
          </p>

        </div>

      </div>


      <div class="menu-card">

        <div class="menu-image">🐙</div>

        <div class="menu-content">

          <h3>ปลาหมึก</h3>

          <p>
            ปลาหมึกสด เนื้อเด้ง
            ย่างหอม ๆ
          </p>

        </div>

      </div>


      <div class="menu-card">

        <div class="menu-image">🐟</div>

        <div class="menu-content">

          <h3>ปลาย่าง</h3>

          <p>
            ปลาสด ย่างร้อน
            พร้อมน้ำจิ้มรสแซ่บ
          </p>

        </div>

      </div>


      <div class="menu-card">

        <div class="menu-image">🍤</div>

        <div class="menu-content">

          <h3>ของทอด</h3>

          <p>
            กุ้งทอด เฟรนช์ฟรายส์
            และของทานเล่น
          </p>

        </div>

      </div>

    </div>

  </section>


  <!-- ราคา -->
  <section class="pricing" id="price">

    <div class="section-title">

      <h2>ราคาแพ็กเกจบุฟเฟ่ต์</h2>

      <div class="line"></div>

      <p>
        เลือกความอร่อยที่เหมาะกับคุณ
      </p>

    </div>

    <div class="price-grid">


      <!-- ราคา 399 -->
      <div class="price-card">

        <h3>แพ็กเกจคุ้มสุด</h3>

        <div class="price">
          399
        </div>

        <p>บาท / ท่าน</p>

        <ul>

          <li>✓ กุ้งสด</li>

          <li>✓ หอยหลากหลายชนิด</li>

          <li>✓ ปลาหมึก</li>

          <li>✓ ของทอด</li>

          <li>✓ เครื่องดื่มรีฟิล</li>

        </ul>

        <a href="#contact"
           class="button button-primary">

          จองโต๊ะ

        </a>

      </div>


      <!-- ราคา 499 -->
      <div class="price-card popular">

        <div class="popular-label">
          ยอดนิยม
        </div>

        <h3>แพ็กเกจจัดเต็ม</h3>

        <div class="price">
          499
        </div>

        <p>บาท / ท่าน</p>

        <ul>

          <li>✓ ทุกเมนูในแพ็กเกจ 399</li>

          <li>✓ ปูม้า</li>

          <li>✓ กุ้งแม่น้ำ</li>

          <li>✓ หอยนางรม</li>

          <li>✓ เมนูพิเศษประจำวัน</li>

        </ul>

        <a href="#contact"
           class="button button-primary">

          จองโต๊ะ

        </a>

      </div>


      <!-- ราคา 699 -->
      <div class="price-card">

        <h3>แพ็กเกจพรีเมียม</h3>

        <div class="price">
          699
        </div>

        <p>บาท / ท่าน</p>

        <ul>

          <li>✓ ทุกเมนูในแพ็กเกจ 499</li>

          <li>✓ กุ้งเผาพรีเมียม</li>

          <li>✓ ปูทะเล</li>

          <li>✓ หอยเชลล์</li>

          <li>✓ เมนูซีฟู้ดพิเศษ</li>

        </ul>

        <a href="#contact"
           class="button button-primary">

          จองโต๊ะ

        </a>

      </div>

    </div>

  </section>


  <!-- โปรโมชั่น -->
  <section id="promotion">

    <div class="section-title">

      <h2>โปรโมชั่นสุดคุ้ม</h2>

      <div class="line"></div>

      <p>
        อิ่มอร่อยในราคาพิเศษ
      </p>

    </div>

    <div class="promotion-grid">

      <div class="promotion-card">

        <h3>
          🎉 มา 4 จ่าย 3
        </h3>

        <div class="big">
          ฟรี 1 ท่าน
        </div>

        <p>
          เฉพาะวันจันทร์–พฤหัสบดี
          กรุณาจองโต๊ะล่วงหน้า
        </p>

      </div>


      <div class="promotion-card orange">

        <h3>
          🎂 โปรวันเกิด
        </h3>

        <div class="big">
          รับฟรี!
        </div>

        <p>
          รับของหวานพิเศษ
          เมื่อแสดงบัตรประชาชน
        </p>

      </div>

    </div>

  </section>


  <!-- รีวิว -->
  <section class="reviews">

    <div class="section-title">

      <h2>ลูกค้าพูดถึงเรา</h2>

      <div class="line"></div>

      <p>
        ความอร่อยที่ลูกค้ากลับมาซ้ำ
      </p>

    </div>

    <div class="review-grid">

      <div class="review-card">

        <div class="stars">
          ★★★★★
        </div>

        <p>
          “กุ้งสดมาก ตัวใหญ่
          น้ำจิ้มซีฟู้ดแซ่บสุด ๆ
          ราคาคุ้มเกินคาด”
        </p>

        <div class="customer">
          — คุณมิ้น
        </div>

      </div>


      <div class="review-card">

        <div class="stars">
          ★★★★★
        </div>

        <p>
          “อาหารเติมเร็ว
          พนักงานบริการดี
          มาเป็นครั้งที่สองแล้ว”
        </p>

        <div class="customer">
          — คุณต้น
        </div>

      </div>


      <div class="review-card">

        <div class="stars">
          ★★★★★
        </div>

        <p>
          “มากับครอบครัว
          ทุกคนชอบมาก
          ซีฟู้ดสดและมีให้เลือกเยอะ”
        </p>

        <div class="customer">
          — คุณแอน
        </div>

      </div>

    </div>

  </section>


  <!-- การเดินทาง -->
  <section id="location">

    <div class="section-title">

      <h2>การเดินทางมาร้าน</h2>

      <div class="line"></div>

      <p>
        เดินทางสะดวก มีที่จอดรถ
      </p>

    </div>

    <div class="location-grid">

      <div class="location-info">

        <h3>
          📍 ซีฟู้ดถังแตก
        </h3>

        <p>
          <strong>ที่อยู่:</strong>
          ถนนตัวอย่าง แขวงตัวอย่าง
          เขตตัวอย่าง กรุงเทพมหานคร
        </p>

        <p>
          <strong>🚗 รถยนต์:</strong>
          มีที่จอดรถฟรี
          รองรับลูกค้าได้จำนวนมาก
        </p>

        <p>
          <strong>🚆 รถไฟฟ้า:</strong>
          ลงสถานีตัวอย่าง
          แล้วต่อรถประมาณ 5 นาที
        </p>

        <p>
          <strong>🚌 รถโดยสาร:</strong>
          สาย 10, 20, 35
          ลงป้ายหน้าร้าน
        </p>

        <p>
          <strong>🕐 เวลาเปิด:</strong>
          ทุกวัน 11.00–22.00 น.
        </p>

        <a
          href="https://maps.google.com"
          target="_blank"
          class="button button-primary">

          เปิด Google Maps

        </a>

      </div>


      <div class="map-box">

        <div>

          <h3>
            📍 แผนที่ร้าน
          </h3>

          <p>
            เปลี่ยนลิงก์เป็นตำแหน่งจริง
            ของร้านได้ภายหลัง
          </p>

        </div>

      </div>

    </div>

  </section>


  <!-- ติดต่อ -->
  <section class="contact" id="contact">

    <div class="section-title">

      <h2>ติดต่อและจองโต๊ะ</h2>

      <div class="line"></div>

      <p>
        จองล่วงหน้าเพื่อรับสิทธิพิเศษ
      </p>

    </div>

    <div class="contact-grid">

      <div class="contact-card">

        <div class="icon">
          📞
        </div>

        <h3>โทรศัพท์</h3>

        <a href="tel:0812345678">

          081-234-5678

        </a>

      </div>


      <div class="contact-card">

        <div class="icon">
          💬
        </div>

        <h3>LINE</h3>

        <a href="#">

          @seafoodtangtaek

        </a>

      </div>


      <div class="contact-card">

        <div class="icon">
          📘
        </div>

        <h3>Facebook</h3>

        <a href="#">

          ซีฟู้ดถังแตก

        </a>

      </div>

    </div>

  </section>


  <!-- ส่วนท้าย -->
  <footer>

    <p>
      © 2026 ซีฟู้ดถังแตก
      | บุฟเฟ่ต์ซีฟู้ด อิ่มไม่อั้น
      เริ่มต้นเพียง 399 บาท
    </p>

  </footer>


  <!-- ปุ่มกลับขึ้นด้านบน -->
  <a href="#home"
     class="top-button">

    ↑

  </a>

</body>
</html>

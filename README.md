<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>متجر خدمات سوشيال ميديا</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    body {
      font-family: 'Cairo', sans-serif;
      background: linear-gradient(to bottom, #f0f4f8, #ffffff);
      direction: rtl;
    }

    header {
      background: linear-gradient(to left, #00c6ff, #0072ff);
      color: white;
      padding: 40px 20px;
      text-align: center;
    }

    header h1 {
      font-size: 32px;
      margin-bottom: 10px;
    }

    header p {
      font-size: 18px;
      color: #e0f7ff;
    }

    .services {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      padding: 40px 20px;
      gap: 20px;
    }

    .service-card {
      background-color: white;
      border-radius: 12px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
      width: 300px;
      padding: 25px;
      text-align: center;
      transition: transform 0.2s;
    }

    .service-card:hover {
      transform: scale(1.03);
    }

    .service-card h3 {
      color: #0072ff;
      margin-bottom: 10px;
    }

    .service-card p {
      color: #333;
      margin-bottom: 20px;
    }

    .btn {
      background-color: #0072ff;
      color: white;
      padding: 10px 20px;
      text-decoration: none;
      border-radius: 6px;
      display: inline-block;
      transition: background-color 0.3s;
    }

    .btn:hover {
      background-color: #005ccc;
    }

    footer {
      background-color: #222;
      color: #ccc;
      text-align: center;
      padding: 20px;
      font-size: 14px;
    }

    @media (max-width: 768px) {
      .services {
        flex-direction: column;
        align-items: center;
      }
    }
  </style>
</head>
<body>

<header>
  <h1>خدمات سوشيال ميديا احترافية</h1>
  <p>احصل على متابعين، لايكات، تصميمات ومنشورات بجودة عالية وسعر منافس</p>
</header>

<section class="services">
  <div class="service-card">
    <h3>1000 متابع إنستغرام</h3>
    <p>توصيل سريع وآمن فقط بـ 5 دولار</p>
    <a class="btn" href="https://wa.me/123456789" target="_blank">اطلب الآن</a>
  </div>

  <div class="service-card">
    <h3>500 لايك تيك توك</h3>
    <p>زيادة تفاعل حقيقي بـ 3 دولار</p>
    <a class="btn" href="https://wa.me/123456789" target="_blank">اطلب الآن</a>
  </div>

  <div class="service-card">
    <h3>تصميم 5 منشورات</h3>
    <p>تصاميم جذابة ومتناسقة بـ 12 دولار</p>
    <a class="btn" href="https://wa.me/123456789" target="_blank">اطلب الآن</a>
  </div>
</section>

<footer>
  <p>© 2025 جميع الحقوق محفوظة - متجر خدمات سوشيال ميديا</p>
  <p>تواصل معنا عبر واتساب: 123456789 | إنستغرام: @yourpage</p>
</footer>

</body>
</html>

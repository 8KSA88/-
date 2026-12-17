# -index.html
<!DOCTYPE html>
<html dir="rtl" lang="ar">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>اكتشف السعودية</title>
  <style>
    html { scroll-behavior: smooth; }
    body { font-family: Tahoma, Arial, sans-serif; background-color: #F4EFE6; color: #2E352B; margin: 0; padding: 0; line-height: 1.7; }
    nav { background-color: #4A5D4E; padding: 14px; text-align: center; position: sticky; top: 0; z-index: 100; }
    nav a { color: #FFFFFF; text-decoration: none; margin: 0 12px; font-weight: bold; font-size: 15px; }
    nav a:hover { color: #DFD3C3; }
    .container { max-width: 720px; margin: 30px auto; padding: 0 20px; }
    .card { background-color: #FFFFFF; padding: 25px; border-radius: 14px; margin-bottom: 22px; box-shadow: 0 6px 18px rgba(74, 93, 78, 0.08); border-right: 5px solid #4A5D4E; transition: transform 0.3s, box-shadow 0.3s; }
    .card:hover { transform: translateY(-5px); box-shadow: 0 10px 24px rgba(74, 93, 78, 0.16); }
    h1 { color: #4A5D4E; text-align: center; margin-top: 0; }
    h2 { color: #6B7B6E; margin-top: 0; border-bottom: 2px solid #EDE6D9; padding-bottom: 8px; }
    ol, ul { padding-right: 22px; }
    li { margin-bottom: 10px; }
    .btn { display: inline-block; background-color: #4A5D4E; color: #FFFFFF; text-decoration: none; padding: 10px 24px; border-radius: 25px; font-weight: bold; margin-top: 10px; transition: background-color 0.3s; }
    .btn:hover { background-color: #364539; }
    .center { text-align: center; }
    footer { text-align: center; padding: 20px; font-size: 14px; color: #6B7268; margin-top: 20px; }
  </style>
</head>
<body>

  <nav>
    <a href="#about">عن الموقع</a>
    <a href="#features">المميزات</a>
    <a href="#regions">المناطق السياحية</a>
  </nav>

  <div class="container">
    <div id="about" class="card center">
      <h1>اكتشف السعودية</h1>
      <p>موقع سياحي يعرّف الزوار بجمال المملكة العربية السعودية ومناطقها ومعالمها، بهدف تشجيع السياحة الداخلية واكتشاف تنوعها الثقافي والطبيعي.</p>
      <a href="https://www.visitsaudi.com" target="_blank" class="btn">زيارة موقع روح السعودية</a>
    </div>

    <div id="features" class="card">
      <h2>مميزات الموقع</h2>
      <ol>
        <li>شريط تنقل واضح بين الأقسام.</li>
        <li>أزرار جميلة وسهلة الاستخدام.</li>
        <li>تأثيرات بسيطة عند تمرير المؤشر على البطاقات.</li>
      </ol>
    </div>

    <div id="regions" class="card">
      <h2>المناطق السياحية</h2>
      <ul>
        <li><strong>الرياض:</strong> التعريف ببرج المملكة والدرعية التاريخية وأبرز المعالم.</li>
        <li><strong>العلا:</strong> التعريف بجبل الفيل والحِجر والمناظر الطبيعية.</li>
        <li><strong>جدة:</strong> التعريف بجدة التاريخية والكورنيش والواجهة البحرية.</li>
        <li><strong>أبها:</strong> التعريف بالجبال الخضراء والأجواء الجميلة.</li>
      </ul>
    </div>
  </div>

  <footer>
    تصميم الطالبة: ساره فالح الحقباني وإشراف المعلمة: هدى العتيبي.
  </footer>

</body>
</html>


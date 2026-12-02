# Elmurodova Umida — Tibbiy psixologiya va şaxslararo muloqot (RTR)

“Tibbiy psixologiya va şaxslararo muloqot” fani — raqamli taʼlim resursi (RTR).

- **Muallif:** Elmurodova Umida, Şahrisabz Abu Ali ibn Sino nomidagi jamoat salomatligi texnikumi
- **Yönaliş:** `50910208` – Hamşiralik işi (I semestr, 60 soat: nazariy 30, amaliy 10, mustaqil 20; 20 mavzu)
- **Tarkibi:** 20 + 20 mavzu (KMR böyiça), 26 ta mavzu matni, 355 ta izohli test, 25 ta infografika-plakat, GAD-7/PHQ-9/PSS-10 şkalalari, temperament testi, kvadrat nafas va SPIKES protokoli
- **Sozlamalar bölimi:** Yangi (`ş, ç, ö, ğ`) ↔ anʼanaviy (`sh, ch, oʻ, gʻ`) lotin alifbosini jonli almaştiriş, yoruğ/qoronği rejim, matn ölçami, test izohlari, JSON zaxira/tiklaş va **Kompyuter uçun ZIP yuklab oliş**
- **Dizayn:** Mobil qurilmalarda iOS pastki panel, kompyuterda (`≥ 960px`) alohida çap sidebar va 2 ustunli iş maydoni; internetsiz işlaydi

## Işga tuşiriş
`index.html` faylini brauzerda oçing. Server yoki internet talab qilinmaydi.

## Vercel
Statik sayt: Framework Preset — **Other**, Build Command — böş, Output Directory — `.` (ildiz papka).

## Tarkibi
```
index.html            dasturiy qobiq
assets/app.css        dizayn
assets/app.js         dastur
assets/data.js        fan va yönalişlar (KMR)
assets/topics/        mavzular kontenti (t01 … t26)
assets/plakatlar/     infografika-plakatlar
```

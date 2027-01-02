# Ceyling · Oyun Geliştirme Skilleri Arşivi (`oyun-skilleri`)

Bu depo, **Ceyling İngilizce öğretim oyunlarını** (ilkokul 2–4. sınıf, MEB müfredatına uyumlu) geliştirirken kullandığımız yapay zeka (AI Agent) oyun, görsel stil ve ses skillerini unutmamak, yedeklemek ve istediğimiz bilgisayara tek tıkla indirebilmek için oluşturulmuş kişisel arşivdir.

> Oyun deposunu (`Fharujk/papercraft-oyunlar`) öğrenciler ve veliler için hafif ve sade tutmak amacıyla, geliştirme skilleri bu ayrı depoda arşivlenmektedir.

---

## 1. Bu Depoda Kurulu ve Arşivlenmiş Ana Skiller (`skills/`)

### A. Görsel Stil ve Oyun Dünyası Skilleri

| Klasör | Stil / Motor | Ceyling'de Hangi Konulara Uygun? | Orijinal Kaynak |
| :--- | :--- | :--- | :--- |
| **[`skills/papercraft/`](skills/papercraft/)** | **3D/2D Açılır Masal Kitabı** (Three.js / Canvas) | Hikaye ve köy/kasaba keşif dünyaları (*My Town, Village, Schoolyard*). | [xikhar/papercraft](https://github.com/xikhar/papercraft) |
| **[`skills/pixelcore/`](skills/pixelcore/)** | **2D Işıklı Pixel Art** (WebGL2 motoru dahil) | Yandan veya üstten görünümlü 2D kelime avı ve platform keşif oyunları. | [xikhar/pixelcore](https://github.com/xikhar/pixelcore) |
| **[`skills/claymation/`](skills/claymation/)** | **3D Oyun Hamuru / Stop-Motion** (Three.js) | Sevimli, hacimli nesne ve karakterler (*Animals, Fruits, Toys, Body Parts*). | [fournarin/claymation](https://github.com/fournarin/claymation) |
| **[`skills/diorama/`](skills/diorama/)** | **İzometrik Vektör (SVG) Minyatür** | Sıfır bağımlılıklı, tıklanabilir hafif sahneler (*Classroom, My Room*). | [educlopez/diorama](https://github.com/educlopez/diorama) |
| **[`skills/diorama-worlds/`](skills/diorama-worlds/)** | **3D Hikayeli Minyatür Dünyalar** (Three.js) | Hareketli karakterli küçük mekanlar (*At the Bakery, Garden, Park*). | [educlopez/diorama](https://github.com/educlopez/diorama) |
| **[`skills/diorama-pixel/`](skills/diorama-pixel/)** | **50 KB İzometrik Piksel Minyatür** (2D Canvas) | Çok hızlı açılan tek dosyalık retro/piksel oda ve bahçe sahneleri. | [educlopez/diorama](https://github.com/educlopez/diorama) |
| **[`skills/diorama-dither/`](skills/diorama-dither/)** | **Dither Dokulu Piksel Minyatür** (2D Canvas) | Baskı/kitap dokulu küçük piksel avlu ve mekanlar. | [educlopez/diorama](https://github.com/educlopez/diorama) |
| **[`skills/line-art-animation/`](skills/line-art-animation/)** | **Canlı Mürekkep Çizimi & Gece/Gündüz** (SVG + TS) | Eylem fiilleri, saatler ve hava durumu (*Daily Routines, Actions, Weather*). | [JDhruv14/line-art-animation](https://github.com/JDhruv14/line-art-animation) |
| **[`skills/img2threejs/`](skills/img2threejs/)** | **Prosedürel Three.js 3D Modelleme** (Kod Tabanlı) | Tek bir referans görselden harici `.glb` olmadan, animasyona hazır `THREE.Group` 3D nesne/karakter modelleme. | [img2threejs/img2threejs](https://github.com/img2threejs/img2threejs) |
| **[`skills/needle-felt/`](skills/needle-felt/)** | **Keçe (Yün) / Stop-Motion** (Three.js) | Yumuşacık keçe hayvanlar ve sahneler. Denendi: *Woolly Workshop* (hayvan tamirhanesi). Tablette canlı 3D değil, önceden çekilmiş fotoğraf kullanılmalı. | [nishida-s-08/needle-felt](https://github.com/nishida-s-08/needle-felt) |
| **[`skills/shadow-puppetry/`](skills/shadow-puppetry/)** | **Gölge Tiyatrosu** (2D Canvas) | Gölgeden tahmin oyunları (*Who is it? Animals, Jobs*). | [costacx/shadow-puppetry](https://github.com/costacx/shadow-puppetry) |
| **[`skills/chalkboard/`](skills/chalkboard/)** | **Tebeşir & Kara Tahta** (2D Canvas) | Çizgi çizgi beliren resimden kelime tahmini (*What is it?*). | [costacx/chalkboard](https://github.com/costacx/chalkboard) |

### B. Ses, Telaffuz ve Oyun Mekaniği Skilleri

| Klasör | Kategori | Ceyling'de Ne İşe Yarar? | Orijinal Kaynak |
| :--- | :--- | :--- | :--- |
| **[`skills/audiogen/`](skills/audiogen/)** | **İngilizce Telaffuz & Ses** (ElevenLabs) | Doğal İngilizce kelime/diyalog seslendirmesi, karakter sesi, müzik ve SFX üretimi. | [zeveck/audiogen](https://github.com/zeveck/audiogen) |
| **[`skills/designing-mini-games/`](skills/designing-mini-games/)** | **Mini Oyun Tasarımı** | 7–10 yaş için tek tuşlu / basit kurallı kelime pekiştirme mini oyunları kurgulama. | [abagames/agentic-gamedev-skills](https://github.com/abagames/agentic-gamedev-skills) |
| **[`skills/maximizing-game-feel/`](skills/maximizing-game-feel/)** | **Oyun Hissi (Game Juice)** | Doğru cevap ve etkileşimlerde tatmin edici animasyon/parçacık geri bildirimi. | [abagames/agentic-gamedev-skills](https://github.com/abagames/agentic-gamedev-skills) |
| **[`skills/directing-game-visuals/`](skills/directing-game-visuals/)** | **Görsel Hiyerarşi** | Çocukların ekrandaki hedef nesneyi ve oyuncuyu anında seçebilmesi için renk/kompozisyon. | [abagames/agentic-gamedev-skills](https://github.com/abagames/agentic-gamedev-skills) |
| **[`skills/auditing-game-screen-readability/`](skills/auditing-game-screen-readability/)** | **Ekran Okunabilirliği** | Yazı, buton ve oyun alanı okunabilirliğini otomatik denetleme. | [abagames/agentic-gamedev-skills](https://github.com/abagames/agentic-gamedev-skills) |
| **[`skills/developing-with-crisp-game-lib/`](skills/developing-with-crisp-game-lib/)** | **Hızlı Web Mini-Oyunları** | Tek tuşlu küçük tarayıcı arcade/kelime yakalama oyunları. | [abagames/agentic-gamedev-skills](https://github.com/abagames/agentic-gamedev-skills) |
| **[`skills/building-era-authentic-game-audio/`](skills/building-era-authentic-game-audio/)** | **Prosedürel Oyun Müziği** | Kodla üretilen hafif oyun müzikleri ve ödül jingle'ları. | [abagames/agentic-gamedev-skills](https://github.com/abagames/agentic-gamedev-skills) |

> **Tam Koleksiyon Yedeği:** `abagames/agentic-gamedev-skills` deposundaki diğer tüm 37 alt skill eksiksiz olarak [`collections/abagames-agentic-gamedev-skills/`](collections/abagames-agentic-gamedev-skills/) altında arşivlenmiştir.

> **Oyun Geliştirme Koleksiyonu (82 skill):** [`gamedev-skills/awesome-gamedev-agent-skills`](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) deposu (Apache-2.0) [`collections/awesome-gamedev-agent-skills/`](collections/awesome-gamedev-agent-skills/) altında arşivlenmiştir. Ceyling için en işe yarayanlar: `skills/web-engines/` (Phaser, PixiJS, three.js, web-game-playtest) ve `skills/disciplines/` (game-feel, game-ui-ux, audio-design, create-game-assets). Önce `router` skilli yüklenir; proje türüne göre doğru skilli o seçer.

---

## 2. Bilgisayara veya AI Editöre Nasıl Kurulur?

### Yöntem A — Tek Komutla (Antigravity, Claude Code, Cursor, Codex vb.)
Bu depodaki arşivlenmiş herhangi bir skilli doğrudan AI kodlama aracına eklemek için:
```bash
npx skills add Fharujk/oyun-skilleri --skill papercraft
npx skills add Fharujk/oyun-skilleri --skill pixelcore
npx skills add Fharujk/oyun-skilleri --skill claymation
npx skills add Fharujk/oyun-skilleri --skill diorama
npx skills add Fharujk/oyun-skilleri --skill diorama-worlds
npx skills add Fharujk/oyun-skilleri --skill diorama-pixel
npx skills add Fharujk/oyun-skilleri --skill line-art-animation
npx skills add Fharujk/oyun-skilleri --skill img2threejs
npx skills add Fharujk/oyun-skilleri --skill needle-felt
npx skills add Fharujk/oyun-skilleri --skill shadow-puppetry
npx skills add Fharujk/oyun-skilleri --skill chalkboard
npx skills add Fharujk/oyun-skilleri --skill audiogen
npx skills add Fharujk/oyun-skilleri --skill designing-mini-games
npx skills add Fharujk/oyun-skilleri --skill maximizing-game-feel
```

### Yöntem B — Klasör Kopyalayarak (Manuel / Çevrimdışı)
1. Sağ üstteki **Code → Download ZIP** butonuna basıp arşivi bilgisayarına indir.
2. İstediğin skill klasörünü (`skills/<isim>`):
   - **Tüm projelerde geçerli olması için:** `~/.gemini/skills/` (veya kullandığın aracın global `skills/` klasörüne),
   - **Sadece tek bir projede geçerli olması için:** proje klasöründeki `.agents/skills/` içine kopyala.

---

## 3. İleride Bakabileceğimiz Ek Referans Skiller

- **[CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills)** & **[emiliodominguez/threejs-skills](https://github.com/emiliodominguez/threejs-skills)** — Three.js geometri, materyal, ışık temelleri ve `.glb` model denetimi / optimizasyonu.
- **[Nyxera0x/cutaway](https://github.com/Nyxera0x/cutaway)** — Bir görseli Three.js koduyla modelleyip etkileşimli parçalarına ayrılan (*exploded-view*) 3D nesneye çevirme.
- **[vinhhien112/img2obj](https://github.com/vinhhien112/img2obj)** — Görselden eklemleri ayrılmış kod tabanlı Three.js nesne modelleme.
- **[maximilianfeix/plinkfx](https://github.com/maximilianfeix/plinkfx)** — Hiç ses dosyası olmadan 2.9 KB Web Audio koduyla 300 adet CC0 oyun ses efekti.
- **[StarKnightt/world-taste](https://github.com/StarKnightt/world-taste)** — Three.js / WebGPU 3D dünyalar için sanat yönetimi ve otomatik ekran görüntüsü kalite kontrolü.
- **[gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)** — `phaser-core`, `visual-novel` (seçimli İngilizce diyalog hikayeleri), `game-ui-ux`.
- **[isatimur/artifacts-timurisa](https://github.com/isatimur/artifacts-timurisa)** — Yazdırılabilir sınıf/ev etkinlikleri (`flashcard-md`, `bingo-md`, `wordsearch-md`, `crossword-md`, `cardgame-md`, `hunt-md`).

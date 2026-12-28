# Ceyling · Oyun Geliştirme Skilleri Arşivi (`oyun-skilleri`)

Bu depo, **Ceyling İngilizce öğretim oyunlarını** geliştirirken kullandığımız yapay zeka (AI Agent) oyun, görsel stil ve ses skillerini unutmamak, yedeklemek ve istediğimiz bilgisayara tek tıkla indirebilmek için oluşturulmuş kişisel arşivdir.

> Oyun deposunu (`Fharujk/papercraft-oyunlar`) öğrenciler ve veliler için hafif ve sade tutmak amacıyla, geliştirme skilleri bu ayrı depoda arşivlenmektedir.

---

## 1. Bu Depoda Arşivlenen Skiller (`skills/`)

| Klasör | Stil / Motor | Açıklama | Orijinal Kaynak |
| :--- | :--- | :--- | :--- |
| **[`skills/pixelcore/`](skills/pixelcore/)** | **2D Işıklı Pixel Art (WebGL2)** | Sprite sheet veya hazır görsel gerektirmeden, katmanlı derinlik (*sky/far/mid/play*), gerçek zamanlı 2D ışık/gölge, su yansıması, rüzgârda eğilen çimenler ve tek HTML çıktısı (`build-single.mjs`) üreten piksel oyun motoru ve skilli. | [xikhar/pixelcore](https://github.com/xikhar/pixelcore) (MIT) |
| **[`skills/papercraft/`](skills/papercraft/)** | **3D/2D Açılır Masal Kitabı (Three.js / Canvas)** | Kesme karton dokusu, menteşe (*hinge*) katlanma animasyonları, renkli yumuşak gölgeler ve tilt-shift makro kamera ile *pop-up book* tarzı 3D/2D keşif dünyaları kuran tam paket skill. | [xikhar/papercraft](https://github.com/xikhar/papercraft) (MIT) |

---

## 2. Bilgisayara veya AI Editöre Nasıl Kurulur?

### Yöntem A — Tek Komutla (Antigravity, Claude Code, Cursor, Codex vb.)
Bu depodaki arşivlenmiş bir skilli doğrudan herhangi bir AI kodlama aracına eklemek için:
```bash
npx skills add Fharujk/oyun-skilleri --skill pixelcore
npx skills add Fharujk/oyun-skilleri --skill papercraft
```

### Yöntem B — Klasör Kopyalayarak (Manuel / Çevrimdışı)
1. Bu sayfada sağ üstteki **Code → Download ZIP** butonuna basıp arşivi bilgisayarına indir.
2. İstediğin skill klasörünü (`skills/pixelcore` veya `skills/papercraft`):
   - **Tüm projelerde geçerli olması için:** `~/.gemini/skills/` (veya kullandığın aracın global `skills/` klasörüne),
   - **Sadece tek bir projede geçerli olması için:** proje klasöründeki `.agents/skills/` içine kopyala.

---

## 3. İleride Deneyebileceğimiz Diğer Oyun Skilleri (Araştırma Listesi)

Yeni oyun tarzları denemek istediğimizde indirip bu arşive ekleyebileceğimiz seçilmiş açık kaynak skiller:

### Görsel Stil & Dünya Skilleri
- **[fournarin/claymation](https://github.com/fournarin/claymation)** — Three.js üzerinde parmak izi dokulu, 12 fps **stop-motion oyun hamuru (kil)** karakterler ve oyunlar.
- **[educlopez/diorama](https://github.com/educlopez/diorama)** — Tek repoda 4 hafif minyatür dünya skilli (`diorama` SVG, `diorama-worlds` 3D Three.js, `diorama-pixel` ~50 KB izometrik piksel, `diorama-dither`). Hepsi tek çevrimdışı HTML üretir.
- **[JDhruv14/line-art-animation](https://github.com/JDhruv14/line-art-animation)** — Canlı SVG mürekkep çizimi karakterler, tıklama tepkileri ve sürüklenebilir gece-gündüz döngüsü (*Daily Routines / Weather* üniteleri için ideal).
- **[StarKnightt/world-taste](https://github.com/StarKnightt/world-taste)** — Three.js / WebGPU 3D dünyalar için sanat yönetimi ve otomatik ekran görüntüsü kalite kontrolü (LEGO/tuğla dünyası veya doğa sahneleri).
- **[scpedicini/agi-stylist](https://github.com/scpedicini/agi-stylist)** — Klasik 16 renkli retro *point-and-click* macera sahneleri.
- **[amirmushichge/anime-game-builder](https://github.com/amirmushichge/anime-game-builder)** — 3D anime mahalle keşif ve gizem oyunları.

### Oyun Mekaniği & Mini Oyun Skilleri
- **[abagames/agentic-gamedev-skills](https://github.com/abagames/agentic-gamedev-skills)** — Tek tuşlu / basit kontrollü mini oyun tasarımı, görsel geri bildirim (*game juice*) ve oyun dengesi skilleri.
- **[gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)** — `phaser-core` (2D oyun), `visual-novel` (seçimli İngilizce hikaye/diyalog oyunu), `game-ui-ux` ve `web-game-playtest`.
- **[majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills)** — Three.js oynanış sistemleri, kamera ve oyun arayüzü paketi.
- **[ndragun92/gamedev-craft](https://github.com/ndragun92/gamedev-craft)** — Mevcut oyunları test edip kamera/akış hatalarını yakalayan 20 oyun geliştirme skilli.

### Ses Efekti & İngilizce Telaffuz Skilleri
- **[maximilianfeix/plinkfx](https://github.com/maximilianfeix/plinkfx)** — Hiç ses dosyası olmadan 2.9 KB Web Audio koduyla 300 adet CC0 oyun ses efekti.
- **[zeveck/audiogen](https://github.com/zeveck/audiogen)** — ElevenLabs API ile doğal İngilizce karakter seslendirmesi, müzik ve ses efekti üretimi.

### Yazdırılabilir Sınıf / Ev Etkinlikleri
- **[isatimur/artifacts-timurisa](https://github.com/isatimur/artifacts-timurisa)** — `flashcard-md` (kelime kartı), `bingo-md` (kelime tombala), `wordsearch-md`, `crossword-md`, `cardgame-md`, `gameboard-md`, `hunt-md` (hazine avı).

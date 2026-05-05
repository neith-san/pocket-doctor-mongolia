# Munkhaid (Мөнхайд)

AI-аар хөтлөгдсөн Монгол хэлтэй **анхны тусламжийн туслах** аппликейшн. Гар утсаараа нөхцөл байдлыг бичиж аваад илгээхэд VLM + RAG + LLM-ээр шинжилж, **алхам алхмаар зааварчилгаа**, **инфографик зураг**, болон **Монгол хэлтэй дуун заавар** буцааж өгнө. CPR (зүрхний массаж)-ийн үед камерын pose estimation ашиглан **бодит цагийн тусламж** үзүүлнэ.

> ⚠️ Энэ апп нь **тусламжийн зориулалттай** бөгөөд эмчийн оношлогоо/эмчилгээг орлохгүй. Ноцтой тохиолдолд **103** руу нэн даруй залгана уу.

---

## Үндсэн боломжууд

- **Scan** — 30 секунд хүртэлх дуу + видео бичиж аваад нөхцөл байдлыг таних, алхам бүрийн зааварчилгаа авах.
- **CPR coach** — Камераар гар, биеийн хөдөлгөөнийг хянаж, шахалтын хурд, гүн, гарын байрлалын талаар **бодит цагт** дуун болон AR санал өгөх.
- **Chat** — Текст эсвэл зургаар асуултаа илгээж, анхны тусламжийн зөвлөгөө авах.
- **Education** — 116 бэлэн жишээ нөхцөл (түлэгдэлт, цус алдалт, чангалуур г.м.) бүрд зориулсан зураг, заавар.
- **AR overlay** — Үүсгэсэн инфографикыг бодит орчинд бэхэлж, хоёр гарыг чөлөөтэй ашиглан өвчтөнтэй ажиллах боломж.

## Системийн архитектур

```
Flutter App (Android/iOS)
   │
   ├─ /scan   → видео + аудио → STT → VLM → RAG → LLM → TTS + зураг
   ├─ /cpr    → зураг → Pose VLM → засах зөвлөгөөтэй бол TTS
   └─ /chat   → текст/зураг → VLM → хариу
              │
              ▼
     FastAPI Backend (munkhaid.duckdns.org)
```

- **Backend:** FastAPI + Chimege STT/TTS + Gemini 2.5 Flash (OpenRouter дамжуулан)
- **Frontend:** Flutter (Android: ARCore/EasyAR, iOS: ARKit), MediaPipe pose estimation
- **Контент:** 116 анхны тусламжийн нөхцөл, өмнө боловсруулсан зураг + Монгол/Англи текст

Дэлгэрэнгүйг [CLAUDE.md](CLAUDE.md), [GOAL.md](GOAL.md), [SOP_MUNKHAID.md](SOP_MUNKHAID.md), [ERD.md](ERD.md) файлуудаас үзнэ үү.

---

## Суулгах заавар (Android APK)

### 1. APK файлыг татах

GitHub release хуудаснаас (эсвэл репогийн `Releases` хэсгээс) **`app-release.apk`** файлыг утсан дээрээ татаж аваарай.

> APK хэмжээ: ~260 MB (CameraX, MediaPipe, AR pluginүүд багтсан тул том).

### 2. "Үл мэдэгдэх эх сурвалжаас суулгах"-ыг зөвшөөрөх

Android-ийн анхдагч тохиргоогоор Google Play-ээс гадуурх APK-уудыг суулгах эрх хаалттай. Нээх:

1. **Тохиргоо (Settings)** → **Аюулгүй байдал (Security & privacy)** → **Бусад сурвалжаас суулгах (Install unknown apps)**
2. APK татсан хөтөч (жишээ нь Chrome) эсвэл файл менежерийг сонгож, **Зөвшөөрөх** болго.

### 3. APK-г суулгах

1. Татсан **`app-release.apk`** файл дээр дарна.
2. **Install (Суулгах)** товч дарна.
3. Хэрэв Google Play Protect анхааруулга гарвал **Install anyway / Илүү дэлгэрэнгүй → Зөвшөөрөх**.

### 4. Эрхүүдийг олгох

Аппыг анх удаа нээхэд дараах эрхүүдийг асуух тул **бүгдэд зөвшөөрөл** өгнө үү:

- 📷 **Камер** — Scan, CPR, AR функцэд шаардлагатай
- 🎤 **Микрофон** — Scan-ийн дуу бичих хэсэгт
- 📍 **Байршил** (заавал биш) — Ойролцоох эмнэлэг харуулах функцэд

### 5. Бүртгүүлэх ба токен идэвхжүүлэх

1. Аппыг нээгээд бүртгэл үүсгэнэ (имэйл + нууц үг).
2. App нь автоматаар таны төхөөрөмжид зориулсан **token** үүсгэнэ.
3. Backend дээр AI функц ашиглахын тулд тухайн token-ыг **админ** идэвхжүүлэх шаардлагатай. Идэвхжүүлэх хүсэлтийг [admin@munkhaid.mn](mailto:admin@munkhaid.mn) рүү (эсвэл repo-ийн issue хэсэгт) илгээнэ үү.

---

## iOS-ийн хувьд

iOS дээр Apple Developer бүртгэлгүйгээр TestFlight/App Store-оор тарааж болдоггүй тул одоогоор iOS suuлгац олгогдоогүй. Source-оос өөрөө build хийх боломжтой:

```bash
cd workspace/frontend/flutter_app
flutter pub get
flutter build ios --release
# Дараа нь Xcode-оор device дээр deploy
```

---

## Source-оос build хийх

### Шаардлага

- Flutter SDK ≥ 3.0
- Android Studio + Android SDK (API 24+)
- JDK 17

### Build алхмууд

```bash
git clone <this-repo-url> munkhaid
cd munkhaid/workspace/frontend/flutter_app
flutter pub get
flutter build apk --release
```

Үүссэн файл: [workspace/frontend/flutter_app/build/app/outputs/flutter-apk/app-release.apk](workspace/frontend/flutter_app/build/app/outputs/flutter-apk/app-release.apk)

### Backend URL-г өөрчлөх

Анхдагчаар app нь `https://munkhaid.duckdns.org`-той холбогдоно. Build хийхдээ өөр URL зааж өгөх:

```bash
flutter build apk --release \
  --dart-define=BACKEND_BASE_URL=http://10.0.2.2:8000
```

Эсвэл аппын **Profile → Backend URL** цэснээс ажиллах үед солих боломжтой ([SharedPreferences-д хадгалагдана](workspace/frontend/flutter_app/lib/core/config/backend_config.dart)).

---

## Backend ажиллуулах (хувийн server-т)

```bash
pip install -r backend/requirements.txt   # ffmpeg PATH дээр байх ёстой
cp backend/.env.example backend/.env       # ADMIN_PASSWORD-аа бөглөнө
uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
```

Эсвэл Docker:

```bash
docker build -f backend/Dockerfile -t munkhaid-backend .
docker run -d --restart=always --env-file backend/.env \
  -v $(pwd)/backend/data:/app/backend/data -p 8000:8000 \
  --name munkhaid-api munkhaid-backend
```

Шаардагдах environment хувьсагчдын жагсаалтыг [CLAUDE.md](CLAUDE.md#environment-variables)-аас үзнэ үү.

---

## APK файлын байршил

Локал build-ийн дараа APK дараах замд үүснэ:

```
workspace/frontend/flutter_app/build/app/outputs/flutter-apk/app-release.apk
```

GitHub Releases-т байршуулах үед `app-release.apk` нэрээр байршуулахыг зөвлөж байна.

---

## Лиценз ба анхааруулга

Энэхүү апп нь **боловсрол, тусламжийн зориулалттай** бөгөөд:

- Эмчийн оношлогоо/эмчилгээг **орлохгүй**.
- AI-ийн хариу буруу эсвэл бүрэн бус байж болно.
- Ноцтой тохиолдолд **103** (яаралтай тусламж) руу залгаарай.

Хувь нэмэр оруулах, алдаа мэдээлэх — Issues / Pull Requests тавтай морилно уу.

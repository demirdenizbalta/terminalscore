# terminalscore

Mackolik tarzı, terminalde Trendyol Süper Lig takibi. Hedef platform Linux; geliştirme Windows'ta yapılıyor.
Öncelik Süper Lig'in eksiksiz ve doğru çıkması.

## Kullanıcı hakkında
- Türkçe konuşuyor; cevaplar ve kod yorumları Türkçe.
- Go'yu bu projeyle öğreniyor: Go'ya özgü kavramları kısaca açıkla.

## Yapı
- `main.go` — giriş noktası, saat dilimi Europe/Istanbul (`time/tzdata` gömülü)
- `internal/espn/` — veri katmanı. Uygulamanın geri kalanı yalnızca buradaki sade tipleri (`Match`, `Event`, `Standing`) kullanır; ileride ikinci bir veri kaynağı eklenebilsin diye ESPN'e özgü şeyler burada kalmalı.
- `internal/ui/` — Bubble Tea (v1) + lipgloss (v1) arayüzü, Elm mimarisi: `model.go` (durum, tuşlar, veri çekme), `view.go` (çizim), `format.go` (Türkçe tarih, İY/MS kısaltmaları), `styles.go`

## ESPN API notları (denenerek bulundu)
- Anahtarsız. Lig kodu `tur.1`.
  - Maçlar: `site.api.espn.com/apis/site/v2/sports/soccer/tur.1/scoreboard?dates=YYYYMMDD`
  - Olaylar: `.../tur.1/summary?event=<id>` → `keyEvents`
  - Puan durumu: `site.api.espn.com/apis/v2/sports/soccer/tur.1/standings`
- `dates=A-B` aralık sorgusu 400 döndürüyor; günler tek tek çekilmeli.
- Takım adları Türkçe karaktersiz geliyor ("Besiktas") → `internal/espn/names.go` eşlemesi.
- Oyuncu değişikliğinde `participants[0]` giren, `[1]` çıkan oyuncu (kadrodaki `subbedIn/subbedOut` ile doğrulandı).
- Olay türleri `type.type` alanında: `goal`, `penalty---scored`, `yellow-card`, `substitution` vb.
- Tarihler bazen saniyesiz geliyor (`2026-10-09T17:00Z`).

## Komutlar
- Derle: `go build -o terminalscore.exe .`
- Linux için (PowerShell): `$env:GOOS="linux"; $env:GOARCH="amd64"; go build -o terminalscore-linux-amd64 .`
- Kontrol: `go vet ./...`
- Arayüzü etkileşimsiz denemek için geçici bir `_test.go` içinde `Model` kurup `View()` çıktısını yazdırmak işe yarıyor; ağa bağlandığı için testi işi bitince sil.

## Ortam
- Windows'ta Go `C:\Program Files\Go\bin`, git `C:\Program Files\Git\cmd`, gh `C:\Program Files\GitHub CLI` altında; eski kabuklarda PATH'te olmayabilir.
- GitHub: `demirdenizargun/terminalscore` (private). Satır sonları LF (`.gitattributes`); derlenen dosyalar git'e girmez.

## Yol haritası (henüz yapılmadı)
- Önceki/sonraki maç gününe atlama (milli arada gün gün gezmek zahmetli)
- Gol olunca `notify-send` bildirimi
- Puan durumunda Avrupa / küme düşme hattı renkleri
- Maç istatistikleri ve kadrolar (`summary` cevabında `boxscore`, `rosters` var)
- Favori takım vurgusu
- GitHub Releases ile hazır Linux binary

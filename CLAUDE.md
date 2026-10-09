# terminalscore

Mackolik tarzı, terminalde futbol takibi: bütün ligler, büyüklüğe göre sıralı; ilk açılışta sorulan
favori takımın turnuvası/ligi en üstte. Hedef platform Linux; geliştirme Windows'ta yapılıyor.
Süper Lig'in eksiksiz ve doğru çıkması hâlâ öncelikli.

## Kullanıcı hakkında
- Türkçe konuşuyor; cevaplar ve kod yorumları Türkçe.
- Go'yu bu projeyle öğreniyor: Go'ya özgü kavramları kısaca açıkla.

## Yapı
- `main.go` — giriş noktası, saat dilimi Europe/Istanbul (`time/tzdata` gömülü), ayarları yükler
- `internal/espn/` — veri katmanı. Uygulamanın geri kalanı yalnızca buradaki sade tipleri (`Match`, `Event`, `StandingGroup`, `Team`, `League`) kullanır; ileride ikinci bir veri kaynağı eklenebilsin diye ESPN'e özgü şeyler burada kalmalı.
  - `leagues.go` — büyükten küçüğe sıralı lig tablosu (kod, ESPN sayı kimliği, Türkçe ad, tür). Sıra = maç listesindeki lig sırası.
- `internal/config/` — favori takım; `os.UserConfigDir()/terminalscore/config.json`
- `internal/ui/` — Bubble Tea (v1) + lipgloss (v1) arayüzü, Elm mimarisi: `model.go` (durum, tuşlar, veri çekme, maç sıralama), `view.go` (çizim), `setup.go` (favori takım arama ekranı, Türkçe karakterden bağımsız arama), `format.go` (Türkçe tarih, İY/MS kısaltmaları), `styles.go`

## ESPN API notları (denenerek bulundu)
- Anahtarsız.
  - Bütün liglerin maçları tek istekte: `site.api.espn.com/apis/site/v2/sports/soccer/all/scoreboard?dates=YYYYMMDD&limit=1000` (limit verilmezse 100'de kesiyor; hafta sonu ~280 maç)
  - Maçın ligi: `uid` alanındaki `l:<id>` (ör. `s:600~l:3946~e:...`), adı `competitions[0].altGameNote`
  - Olaylar: `.../soccer/all/summary?event=<id>` → `keyEvents` (lig kodu gerekmez)
  - Puan durumu (lig kodu gerekir): `site.api.espn.com/apis/v2/sports/soccer/<kod>/standings` → `children[]` her biri bir tablo/grup
  - Takımlar: `.../site/v2/sports/soccer/<kod>/teams` → `sports[0].leagues[0].teams[].team`
- Takım kimlikleri ligler arası ortak (Galatasaray hem `tur.1` hem `uefa.champions`'ta 432).
- ESPN'de olmayan/boş kodlar: `tur.2` (boş), `cro.1`, `ukr.1`, `pol.1`, `srb.1`, `qat.1`, `uae.1`, `egy.1`, `mar.1`, `kor.1`, `por.2`, `bel.2`, `tur.cup`.
- `dates=A-B` aralık sorgusu 400 döndürüyor; günler tek tek çekilmeli.
- Takım adları Türkçe karaktersiz geliyor ("Besiktas") → `internal/espn/names.go` eşlemesi.
- Oyuncu değişikliğinde `participants[0]` giren, `[1]` çıkan oyuncu (kadrodaki `subbedIn/subbedOut` ile doğrulandı).
- Olay türleri `type.type` alanında: `goal`, `penalty---scored`, `yellow-card`, `substitution` vb. Takımsız olaylar (`Kickoff`, `Halftime`, `Start Delay`...) `type.text` ile `view.go`'daki `periodLabels`'ta Türkçeleşir/gizlenir; gecikmeler bazen takım kimliğiyle gelir.
- Tarihler bazen saniyesiz geliyor (`2026-10-09T17:00Z`).
- Önbellek süreleri (`Cache-Control: max-age`): `all/scoreboard` 10 sn, tek lig scoreboard 7 sn, `summary` 1 sn. Push/websocket yok; yenileme aralıkları (`model.go` başı) buna göre. Cevaplar gzip'li (`all/scoreboard` ~83 KB, açılmış ~1 MB); Go'nun http istemcisi otomatik açar.
- Yenileme saniyelik `tickMsg` ile: her saniye ekran çizilir, `matchesAsked`/`eventsAsked`/`standingsAsked` süresi dolanlar yeniden istenir. Gol, iki çekim arasındaki skor artışından (`detectGoals`) anlaşılır.

## Komutlar
- Derle: `go build -o terminalscore.exe .`
- Linux için (PowerShell): `$env:GOOS="linux"; $env:GOARCH="amd64"; go build -o terminalscore-linux-amd64 .`
- Kontrol: `gofmt -l .` ve `go vet ./...`
- Arayüzü etkileşimsiz denemek için geçici bir `_test.go` içinde `Model` kurup tuş mesajlarını `Update`'e verip `View()` çıktısını yazdırmak işe yarıyor. Testte `t.Setenv("AppData", t.TempDir())` ile gerçek ayar dosyasını korumak gerekir. Ağa bağlandığı için testi işi bitince sil.

## Dağıtım
- Modül adı `github.com/demirdenizargun/terminalscore`. Sürüm numarası `main.version`'a derlemede yazılır (`terminalscore --version`).
- `.goreleaser.yaml` + `.github/workflows/release.yml`: `v*` etiketi gönderilince linux/darwin/windows × amd64/arm64 arşivleri, `.deb`/`.rpm` ve `checksums.txt` yayınlanır. Arşiv adı `terminalscore_<sürüm>_<os>_<arch>.tar.gz` (Windows'ta `.zip`); `install.sh` ve `install.ps1` bu adı bekler — biri değişirse diğerleri de değişmeli.
- Yerelde deneme: `goreleaser release --snapshot --clean` (goreleaser winget ile kurulu, `%LOCALAPPDATA%\Microsoft\WinGet\Packages\goreleaser.goreleaser_*` altında). `install.sh` testinde `TERMINALSCORE_BASE_URL=file:///C:/.../dist` ve sahte `uname` (PATH'e `/c/...` biçiminde) kullanılabilir.
- Repo private olduğu sürece kurulum betikleri başkaları için çalışmaz (sürüm dosyaları ve raw.githubusercontent erişimi kimlik ister).

## Ortam
- Windows'ta Go `C:\Program Files\Go\bin`, git `C:\Program Files\Git\cmd`, gh `C:\Program Files\GitHub CLI` altında; eski kabuklarda PATH'te olmayabilir.
- GitHub: `demirdenizargun/terminalscore` (private). Satır sonları LF (`.gitattributes`); derlenen dosyalar git'e girmez.

## Yol haritası (henüz yapılmadı)
- Önceki/sonraki maç gününe atlama
- Lig filtresi (ör. yalnızca büyük ligler / yalnızca favoriler) — bir günde 280+ maç olabiliyor
- Gol olunca `notify-send` bildirimi (özellikle favori takım)
- Puan durumunda Avrupa / küme düşme hattı renkleri
- Maç istatistikleri ve kadrolar (`summary` cevabında `boxscore`, `rosters` var)
- İlk sürümü yayınlamak (`v0.1.0` etiketi) — kullanıcının onayıyla

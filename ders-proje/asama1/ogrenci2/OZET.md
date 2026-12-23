# Aşama 1 kanıt özeti — Öğrenci 2

- Tarih: 23 Aralık 2026
- İşletim sistemi: Microsoft Windows 11 Home Single Language, 10.0.26300, x64
- Node: v24.19.0
- Git: 2.55.0.windows.3 (D:\Git\cmd\git.exe)
- Git Bash: D:\Git\bin\bash.exe, GNU bash 5.3.15
- Yarn: 4.19.0 (`.yarn/releases/yarn-4.19.0.cjs`)
- Fork: https://github.com/burakozby/actual
- Dal: `asama1-dogrulama`
- Commit: `079d936af60b3eb696c945b2979de41e2694444a`
- Uygulama adresi: http://localhost:3001
- Bütçe: Issue 1331 Test, Local only

## Görev sonuçları

| Görev | Sonuç | Kanıt |
|---|---|---|
| 1. Ortam | Başarılı. Node 22 ve üzeri. | Bu dosya |
| 2. Klon ve commit | Başarılı. `git -c core.longpaths=true clone` çıkış kodu 0. HEAD `079d936af60b3eb696c945b2979de41e2694444a`. | Bu dosya |
| 3. Yarn install | Başarılı. Çıkış kodu 0. `Done with warnings in 4m 30s`. sharp zaman aşımı olmadı. | `01-yarn-install.txt` |
| 4. Hipotez testi | Başarılı. Çıkış kodu 0. `Tests 2 passed \| 1 expected fail (3)`. `#1331 SONUC`: count 4, balanceA 5000, balanceB -5000. | `02-hipotez-testi-ciktisim.txt` |
| 4. Transfer testleri | Başarılı. Çıkış kodu 0. `Tests 3 passed (3)`. | `03-transfer-testleri.txt` |
| 5. Arayüz | Başarılı. Kural uygulandıktan sonra 4 işlem, A = 50.00, B = -50.00. | `04-arayuz-once.png`, `05-kural-duzenleyici.png`, `06-arayuz-sonra-hata.png` |
| 6. Özet ve zip | Bu dosya ve `Ogrenci2_Kanitlar.zip`. | `OZET.md` |

Kaynak kodda yapılan tek değişiklik, `kanitlar/03-issue-1331-hypothesis.test.ts` dosyasının `actual/packages/loot-core/src/server/transactions/issue-1331-hypothesis.test.ts` konumuna kopyalanmasıdır.

## Arayüz adımları

1. `kanitlar/06-start-actual.sh`, `start-actual.sh` olarak kopyalandı ve Git Bash ile çalıştırıldı.
2. Yerel bütçe `Issue 1331 Test` oluşturuldu.
3. Hesaplar A ve B, başlangıç bakiyesi 0.
4. A: 12/23/2026, alacaklı `b`, deposit 25.00. B: aynı tarih, alacaklı `a`, payment 25.00.
5. Ön durum: A = 25.00, B = -25.00, iki işlem. `04-arayuz-once.png`, saat 20:54, adres `http://localhost:3001/accounts`.
6. Kural: payee is a → set payee A. Apply actions öncesi ekran `05-kural-duzenleyici.png`, saat 20:56, adres `http://localhost:3001/settings/rules`.
7. İkinci kural: payee is b → set payee B. Apply actions.
8. Kural sonrası Actual, kullanılmayan `a` / `b` alacaklılarını A / B ile birleştirmeyi sordu. `Do nothing` seçildi.
9. Son durum: A = 50.00, B = -50.00, dört transfer satırı. `06-arayuz-sonra-hata.png`, saat 20:57, adres `http://localhost:3001/accounts`.
10. Kenar çubuğu kapalıyken All Accounts listesinde dört satırın tarihi 12/23/2026, kategorisi Transfer görüldü: B → A payment 25.00, A ← B deposit 25.00, ve aynı çift bir kez daha.

Beklenen hata üretildi: eşleşen karşı işlem bağlanmadı, yeni karşı işlemler eklendi, bakiyeler ikiye katlandı.

## Arkadaş sonucu ile karşılaştırma

Hipotez testi:

| Alan | Arkadaş (`kanitlar/02-hipotez-testi-ciktisi.txt`) | Bu makine (`02-hipotez-testi-ciktisim.txt`) |
|---|---|---|
| Sonuç | Tests 2 passed \| 1 expected fail (3) | Tests 2 passed \| 1 expected fail (3) |
| count | 4 | 4 |
| balanceA | 5000 | 5000 |
| balanceB | -5000 | -5000 |
| Satırlar | A 2500 ↔ B -2500, iki ayrı çift; orijinal iki işlem birbirine bağlı değil | Aynı bağ yapısı, aynı id6–id9 kimlikleri |
| Yol | Claude scratch workspace | `C:/Users/elmaNOT/Desktop/ödevyeni/actual/packages/loot-core` |
| Başlangıç | 00:14:46 | 20:42:35 |
| Süre | 2.65s | 2.82s |

Sayılar ve bağlar aynı. Farklar yol, saat, süre ve bu makinedeki Vite `configLoader: 'native'` uyarısıdır. Uyarı testi düşürmedi.

Arayüz:

| Durum | Arkadaş | Bu makine |
|---|---|---|
| Kural öncesi | 2 işlem, A = +25, B = -25 | `04-arayuz-once.png`: A = 25.00, B = -25.00, iki tutar satırı |
| Kural sonrası | 4 işlem, A = +50, B = -50 | `06-arayuz-sonra-hata.png`: A = 50.00, B = -50.00, dört tutar satırı |

## Karşılaşılan sorunlar

| Hata | Neden | Çözüm |
|---|---|---|
| İlk ortam komutu PowerShell'de başarısız oldu | `&&` Bash sözdizimi | Komutlar PowerShell ile yeniden çalıştırıldı |
| `where.exe bash` sonuç vermedi | Git, `C:\Program Files\Git` altında değil | Git Bash `D:\Git\bin\bash.exe` üzerinden kullanıldı |
| `yarn start` Windows'ta `"sh -e" is not recognized` | Kök betik `./bin/watch-browser` kabuk betiği | `start-actual.sh` Git Bash ile çalıştırıldı |
| Vitest çıktısında `NativeCommandError` sarmalayıcıları | PowerShell, stderr'i hata kaydı gibi sardı | Testler `cmd` yönlendirmesiyle yeniden çalıştırıldı; çıkış kodu 0 |
| Vite `configLoader: 'native'` uyarısı | Vitest yapılandırması CommonJS olarak yükleniyor | Uyarı ölümcül değil; testler geçti |
| Alacaklı listesinde tıklama Transfer: B seçti | Açılır liste tıklaması kararsızdı | Alan temizlendi, Down ile Transfer To/From A vurgulandı, Return ile seçildi. Aynı yöntem Transfer: B için kullanıldı |
| `Do nothing` tıklaması ıskaladı | Sağdaki Agents Window alanı | Düğme yakınlaştırılıp yeniden tıklandı |
| webp dönüşümü `OutOfMemoryException` verdi | `System.Drawing` webp açamadı | PNG dönüşümü Pillow ile yapıldı |
| 04 ve 06'da Date/Payee sütunları kenar çubuğunun altında kaldı | Pencere genişliği ve Agents Window | Bakiyeler, tutar satırları, adres çubuğu ve saat görünür. Dört satırın tarih ve alacaklısı kenar çubuğu kapatılınca ayrıca okundu |

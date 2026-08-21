---
name: Ders Programı Yol Haritası
overview: "15 günlük ayrıntılı program: Gün 1–5 temel + React, Gün 6–10 v1 (program sitesi), Gün 11–12 v2/v3 fırsat, Gün 13–15 yayın ve gerçek kullanım. v1 15. günde kesin; deneme/kaynak leftover olabilir."
---

# Nasıl kullanılır (yeni sohbet açtığında oku)

Bu proje gün gün, ayrı sohbetlerde ilerliyor. Yeni bir sohbete başladığında:

1. Bu dosyayı (`ROADMAP.md`) oku.
2. Aynı klasörde `PROGRESS.md` varsa onu da oku — hangi güne kadar gelinmiş, hangi kavramda zorlanılmış, hangi kapı henüz geçilmemiş.
3. `git log --oneline` ve klasör yapısına bak, kodun gerçek durumunu doğrula (not'lar eskiyebilir, kod gerçeği söyler).
4. Kullanıcı "Gün X'e başlıyoruz" derse, aşağıdan o günün bölümüne git.

**Öğretim kuralı:** Tam dosya yazıp verme. Akışı kullanıcı anlatır, iskeleti birlikte kurarsınız, kodu kullanıcı yazar. Gün sonu 5 dakikalık geri anlatım yapılmadan o gün bitmiş sayılmaz. Bir gün kayarsa v2/v3'ü kes, v1'i ve "anlatabiliyor muyum" kapısını kesme.

## Todo durumu

- [ ] Gün 1 sabah: `web proje` kökü, git, Live Server, `mini-program/`
- [ ] Gün 1–3: HTML/CSS/JS, `id` dersi, localStorage kapı mini-projesi
- [ ] Gün 4–5: Vite+React+TS rebuild, Tailwind, sahte program ekranı
- [ ] Gün 6: Auth + RLS + v1 tabloları (`profiles`, `students`, `tasks`)
- [ ] Gün 7–10: v1 ürün (koç yazar, öğrenci işaretler, hafta, mobil)
- [ ] Gün 11–12: v2/v3 denemeler — v1 kilitli değilse atla
- [ ] Gün 13–15: cilası, Vercel, öğrencinle gerçek hafta, anlatım

(Bu kutucukları veya `PROGRESS.md`'yi güncel tutmak kullanıcının işi — her günün sonunda işaretlenir.)

---

# 15 Günlük Ayrıntılı Program

Varsayım: günde **5 saat** (4 yetmezse 6'ya çık; 8 saat "öğrendim" yanılsaması üretir). Hafta sonu da gün sayılır. Bir gün kayarsan **v2/v3'ü kes**, v1'i ve "anlatabiliyor muyum" kapısını kesme.

Cursor ile kural: tam dosya isteme. Akışı sen anlat, iskeleti birlikte kur, kodu sen yaz. Gün sonu 5 dakikalık geri anlatım yapılmadan o gün bitmiş sayılmaz.

```mermaid
flowchart TB
  w1[Hafta1_Gun1-5_temel_ve_React]
  w2[Hafta2_Gun6-10_v1_urun]
  w3[Hafta3_Gun11-15_v2v3_yayin]
  w1 --> w2 --> w3
```

---

## Haftaya bakış

- **Gün 1–3:** Tarayıcı alfabesi. Çıktı: localStorage'lı mini program (tek kullanıcı, senin laptop'un).
- **Gün 4–5:** Aynı şeyi React'te yeniden yaz. Çıktı: sahte verili haftalık ekran.
- **Gün 6–10: v1.** İki hesap, gerçek veritabanı, koç yazar / öğrenci işaretler. 15. günün "bitti"si bu.
- **Gün 11–12: v2/v3.** Deneme netleri, kaynak yüzdesi. v1 kilitli değilse bu günler v1 tamamlama günüdür.
- **Gün 13–15:** Telefon, internete koyma, öğrencinle gerçek hafta.

**v1:** sen görev yazarsın, öğrenci yapılmadı/yarım/yapıldı + not, sen siteden görürsün (ss yok).
**v2:** TYT/AYT net kaydı.
**v3:** kaynak yüzde. Yetişmezse leftover — başarısızlık değil.

Yığın: Gün 1–3 vanilla + Live Server; Gün 4+ Vite + React + TypeScript + Tailwind; backend Supabase (RLS); yayın Vercel. Klasör kökü: `web proje`. `mini-program/` (1–3), `app/` (4+).

---

## Gün 1 — HTML, CSS, Git, Live Server

**Amaç:** Haftalık ızgaranın iskeletini tarayıcıda görmek. JS yok.

**Sabah (~2s) — kurulum**
- `web proje` kökü, `git init`, `mini-program/index.html` + `style.css`.
- VS Code / Cursor **Live Server** (Ritwick Dey). Sağ tık → Open with Live Server. Kaydet = sayfa yenilenir (C'deki derle-çalıştır yok).
- İlk commit: `ilk html iskeleti`.

**Öğleden sonra (~3s) — yerleşim**
- Öğren: semantik etiket (`header`, `main`, `section`), form (`input`, `select`, `button`), Box Model (`margin` / `padding` / `border-box`), Flexbox, CSS Grid.
- Yap: Pzt–Cmt 6 kolon (Baykuş gibi), her kolonda başlık + "+ Görev ekle" (henüz çalışmaz), üstte ay/hafta `select` (sahte).
- Oyun: Flexbox Froggy + Grid Garden — bitirmeden "CSS bitti" deme. Referans: MDN, ezber kampı yok.

**Kapı (hepsi olmalı)**
- [ ] Live Server açık, kaydedince ızgara görünüyor
- [ ] 6 gün yan yana; dar pencerede kırılsa da olsun, mükemmel mobil yok
- [ ] En az 1 commit

**Geri anlatım:** Box Model nedir? Flex ile Grid'i ne zaman seçersin? (Izgara = Grid, kolon içi buton hizası = Flex.)

---

## Gün 2 — JavaScript ve `id`

**Amaç:** Dizi + kalıcı kimlik. Claude'un dersi kod olur.

**Sabah (~2.5s) — JS tarayıcıda**
- `script.js`, `querySelector`, `addEventListener`, formu `preventDefault` ile yakala.
- ES6: arrow, `map` / `filter` / `find`, template literal.
- Kaynak: javascript.info — dil tekrarı kısa; DOM + dizi metotları. Video kampı yok.

**Öğleden sonra (~2.5s) — `id` vs index**
- Her görev: `{ id, day, title, status, note }`. `id` = `Date.now()` veya sayaç. C'deki `struct` + unique alan.
- Ekle / sil / durum değiştir **hepsi `id` ile**. Index ile silme yasağı — silince kalanlar kayar, buton yanlış satıra bağlanır.
- Henüz `localStorage` şart değil; bellekte dizi yeter. İstersen akşam dene.

**Kapı**
- [ ] Formdan "Salı / AYT Mat" eklenince kolonuna düşüyor
- [ ] Silince diğer görevlerin durumu bozulmuyor
- [ ] `find` / `filter` kullandın, `tasks[i]` ile silmedin

**Geri anlatım:** Neden `tasks[1]` ile silmek tehlikeli? `id` kodu kısaltmaz; **kararlılık** sağlar.

---

## Gün 3 — Kapı mini-proje (vanilla)

**Amaç:** Sayfa yenilenince veri kalsın. Bunu bitirmeden React yok.

**Sabah (~2s)**
- `localStorage.setItem` / `getItem`, `JSON.stringify` / `parse`. Yüklenince diziyi çiz.
- Durum döngüsü: tıkla → `todo` → `half` → `done` → `todo` (renk: gri / sarı / yeşil).
- Not: `prompt` veya küçük `input`.

**Öğleden sonra (~3s)**
- Boş gün metni, "görev yok".
- Kırık JSON'da site ölmesin (`try/catch`).
- Commit: `vanilla mini program localStorage`.

**Kapı**
- [ ] Ekle, durum, not, sil
- [ ] F5: her şey duruyor
- [ ] Güncelleme `id` ile

**Geri anlatım:** F5'te veri neden kaybolmazdı / artık neden kaybolmuyor? `localStorage` sadece **bu tarayıcı**; öğrencinin telefonu başka bellek — asıl site için yetersiz, o yüzden Gün 6'da Supabase.

---

## Gün 4 — React'e çevir (aynı mini-proje)

**Amaç:** DOM'u sen tek tek değiştirmek yerine "veri değişince arayüz yenilenir".

**Sabah (~2.5s)**
- `app/` içinde Vite + React + TypeScript. `npm create vite@latest`.
- react.dev/learn: component, props, `useState`. "Tek yönlü veri": state değişir → React çizer.

**Öğleden sonra (~2.5s)**
- Vanilla mini-projeyi React'te yeniden yaz. Liste: `tasks.map(t => <TaskCard key={t.id} ... />)`. **`key={t.id}`** = Gün 2'nin React hali; `key={index}` yasak.
- Hâlâ localStorage. Tailwind yok, basit CSS yeter.

**Kapı**
- [ ] Vanilla'daki üç işlem React'te çalışıyor
- [ ] `key={index}` yok
- [ ] "State nerde, çizim nerde" bir cümleyle ayrılıyor

**Geri anlatım:** Vanilla'da satır eklerken `createElement` / `innerHTML` ne oluyordu, React'te neden yok?

---

## Gün 5 — Uygulama iskeleti + Tailwind

**Amaç:** Asıl sitenin iskeleti; içi hâlâ sahte veri.

**Sabah (~2s)**
- Tailwind. Bildiğin CSS'in kısayolu (`display:flex` → `flex`).
- `react-router`: `/` program, `/denemeler` ve `/kaynaklar` şimdilik "v2/v3, boş".

**Öğleden sonra (~3s)**
- Program sayfası: 6 kolon, sahte 8–10 görev, durum rengi. Koç/öğrenci diye iki sahte görünüm (henüz login yok).
- Commit: `program ekrani sahte veri`.

**Kapı**
- [ ] `/` ızgara sahte veriyle duruyor
- [ ] Tailwind ile hizaladın
- [ ] Deneme/kaynak linki var, içi dolu değil

**Geri anlatım:** Props aşağı, olay yukarı (`onStatusChange`) — child veritabanı değil, haberci.

---

## Gün 6 — Supabase: Auth + RLS + v1 tabloları

**Amaç:** İki gerçek kullanıcı. Anon key görünür olması sızıntı değil; koruyan RLS.

**Sabah (~2.5s)**
- supabase.com proje. Tablolar (yalnız v1):
  - `profiles`: `id` (= auth user), `role` (`coach` | `student`), `full_name`
  - `students`: `id`, `coach_id`, `user_id`
  - `tasks`: `id` (uuid PK), `student_id`, `week_start`, `day_of_week` (1–6), `title`, `status` (`todo`|`half`|`done`), `student_note`, `created_by`
- `exams` / `resources` **bugün yok.**

**Öğleden sonra (~2.5s)**
- Email/şifre: sen koç, öğrenci ayrı hesap.
- RLS: öğrenci yalnız kendi `tasks` satırı (status + student_note güncelleme); koç bağlı öğrencinin satırlarını okuma/yazma. Policy'siz tablo = herkes her şeyi görür.
- React: `@supabase/supabase-js`, login ekranı, `.env` (git'e şifre koyma; anon key zaten public).

**Kapı**
- [ ] İki hesap giriş yapıyor
- [ ] Table Editor'da görev var; yanlış hesapta RLS boş liste
- [ ] Anon key vs RLS'i bir cümleyle ayırıyorsun

**Geri anlatım:** JWT "ben kimim"? RLS "bu satıra bakabilir miyim"?

---

## Gün 7 — v1: koç görev yazar

**Amaç:** Form → `insert` → ızgarada gerçek satır.

- Program sayfasını Supabase'e bağla.
- Koç: güne title, kayıt, sayfada görünsün.
- Sil / başlık düzenle (`delete` / `update` by `id`).
- Yükleniyor / hata metni.

**Kapı:** senin hesabınla 3 görev yazıp F5 — duruyor; öğrenci hesabı henüz işaretlemese de **görebiliyor**.

**Geri anlatım:** Insert hangi kolonları doldurur? `id`'yi sen mi üretiyorsun, Postgres mi?

---

## Gün 8 — v1: öğrenci işaretler + not

**Amaç:** Ekran görüntüsünün öldüğü gün.

- Öğrenci: durum döngüsü + not → `update` yalnız `status`, `student_note`.
- Öğrenci görev **silemesin**; yalnız durum/not.

**Kapı:** iki tarayıcı (veya gizli pencere). Koç yazar → öğrenci işaretler → koç yenileyince görür.

**Geri anlatım:** Öğrenci `title`'ı değiştiremesin diye bunu UI'da gizlemek yetmez; **RLS `update` kolon/satır** kısıtı gerekir.

---

## Gün 9 — v1: hafta seçici

**Amaç:** Görevler `week_start` ile ayrılır.

- "Bu hafta" = bu pazartesi. Önceki/sonraki hafta butonları.
- Boş hafta: "görev yok" + koçta ekle.
- Form her zaman seçili `week_start` + `day_of_week`.

**Kapı:** 2 farklı haftaya görev; seçince karışmıyor.

**Geri anlatım:** Neden her göreve `week_start` gömülü?

---

## Gün 10 — v1 kilit: mobil + iki hesap gerçeği

**Amaç:** v1 "kullanılır" olsun.

- Öğrenci telefonunda: kolonlar alt alta veya gün sekmeli; işaret butonu parmak büyüklüğünde.
- Koç laptop, öğrenci telefon: uçtan uca bir gerçek haftalık deneme.
- Commit: `v1 kullanilabilir`.

**Kapı (v1 bitti sayılır)**
- [ ] Koç ekler/siler/düzenler
- [ ] Öğrenci durum + not
- [ ] Hafta değişir, veriler ayrılır
- [ ] Telefonda işaretlenir
- [ ] RLS hâlâ duruyor

Bugün v2'ye **geçilmez**. Kalan süre cilası veya erken bitiş.

---

## Gün 11 — v2 denemeler (yalnız v1 kilitliyse)

Değilse: Gün 10 kapı listesini bitir. v2 yok.

- Tablo `exams`: `student_id`, `exam_type` (`tyt`|`ayt`), `exam_date`, `scores` JSONB.
- RLS: v1 ile aynı fikir.
- Sayfa: form + liste. Grafik yok; CSS bar yeter.

**Kapı:** bir TYT kaydı F5'te duruyor.

---

## Gün 12 — v3 kaynaklar veya v1 cilası

v1/v2 delikse burası tamir günü.

- `resources`: `name`, `total_units`, `completed_units`, yüzde = `completed/total`.
- İsteğe bağlı: öğrenci `created_by = student` extra görev.

**Kapı:** bir kaynak yüzde gösteriyor **veya** v1 boş/hata halleri düzgün.

---

## Gün 13 — Sertleştirme

- Yükleniyor, hata, boş hafta, geçersiz login.
- `.env.example`, README: nasıl çalıştırılır + iki test hesabı notu (şifre README'ye yazılmaz).
- Realtime **opsiyonel leftover**.

**Kapı:** kasten yanlış şifre / boş hafta — site çökmeden mesaj.

---

## Gün 14 — Vercel

- GitHub'a push. Vercel import. Env: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`.
- Supabase Auth URL'ine Vercel domain (redirect).
- Telefondan **canlı link** ile giriş + bir görev.

**Kapı:** localhost kapalıyken öğrenci linki açıp işaretliyor.

---

## Gün 15 — Gerçek koçluk + sözlü

- Bu haftanın gerçek programını siteden kur.
- 15 dakikalık anlatım. Şunlar cümle olmalı:
  1. Index vs `id` (silme).
  2. Vanilla DOM vs React state.
  3. `localStorage` neden iki kişiye yetmez.
  4. Anon key public, koruyan RLS.
  5. Tıklama → `update` by `id` → koç `select` ile görür.

**15. gün skoru:** v1 canlı + öğrenci kullanıyor = hedef tutuldu. v2/v3 boş olsa da. v1 yarım + her şeyden biraz = hedef kaçtı.

---

## Kaynaklar (yalnız bunlar)

- MDN, javascript.info (DOM / Promises), Flexbox Froggy, Grid Garden
- react.dev/learn
- Supabase: Auth + **RLS policies**
- Live Server yalnız Gün 1–3

## Gün kayarsa

- 1–3 kaydı: React'i 1 gün sıkıştır, vanilla kapıyı atlama.
- 6–8 kaydı: 11–12'yi v1'e ver.
- 14 deploy yetişmezse: 15'te localhost + aynı WiFi geçici olur; asıl borç v1 mantığıdır, domain değil.

## Not: masaüstündeki `ders programı proje` klasörü

Aynı bilgisayarda `Desktop\ders programı proje` adında, bu roadmap'in v1+v2+v3'ünü tamamen bitirmiş, önceden (başka bir oturumda) yazılmış bir proje var. Kasıtlı olarak kullanılmıyor — bu proje sıfırdan, öğrenerek yazılıyor. O klasöre bakılmıyor, referans alınmıyor.

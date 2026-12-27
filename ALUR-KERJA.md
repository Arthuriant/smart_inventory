# Alur Kerja Harian (full terminal)

Modernisasi W1-T7 sudah selesai (riwayatnya ada di LANJUTAN-MODERNISASI.md, tidak perlu dibaca lagi kecuali butuh konteks).
Mulai 2026-10-06 semua pekerjaan dilakukan di **TERMINAL** (Claude Code di laptop, `C:\Project\Powerapps`):
membaca kode, menganalisis, mengedit `.pa.yaml`, compile, sampai commit dan push. Pembagian WEB/TERMINAL yang lama
tidak berlaku lagi.

**Sejak 2026-12-15 app yang dikembangkan ada di environment `ING | Well Construction | NEW`** (lihat Persiapan).
Folder kerja di laptop: `C:\Project\digital-inventory`. Salinan "Digital Inventory System V1" di environment lama
`ING | Well Construction - TLM` (c2194d0b, app 87f60c80) terakhir diubah 2026-11-01 dan sudah tertinggal: jangan
di-sync atau di-compile ke sana lagi.

---

## Prompt (salin, ganti bagian dalam kurung)

```
Baca ALUR-KERJA.md (Aturan dan Log) lalu kerjakan:
[tulis permintaan di sini, mis. "tombol Simpan di scr_frm_item tidak muncul, ini deskripsinya: ..."]
```

Kalau tidak ada perubahan file dan hanya mau bertanya/cek sesuatu di Studio, cukup tulis pertanyaannya biasa.

---

## Aturan

### Persiapan
1. Studio terbuka dalam mode edit di SATU tab (URL di bawah). `git pull`.
2. Connect: environment `fa3a4b84-292e-e48c-b37e-0e1cb5b20449` (`ING | Well Construction | NEW`,
   https://org2356baf8.crm4.dynamics.com/), app `8bcd126e-c98a-409e-a6f9-d0d47c8a099e`, login akun SLB yang punya
   hak edit app ini. App tidak solution-aware (tidak ada di tabel canvasapp), jadi untuk `pac` pakai namanya:
   `pac canvas download --name "Digital Inventory System V1"`. Solution terkait di environment yang sama:
   `DigitalInventorySystem` (tabel elv_*) dan `SmartInventoryFlows` (2 flow Bulk Import).
3. Sebelum mengedit: `sync_canvas` ke folder sementara baru (mis. scratchpad `studio`, JANGAN ke app/) dan bandingkan
   dengan app/ (`diff -r --strip-trailing-cr`). Kalau user mengubah sesuatu manual di Studio, salin dulu file itu ke
   app/ supaya tidak tertimpa.

### Mengedit
- Konteks app: app/canvas-app-plan.md, app/canvas-app-shared.md, app/canvas-discovery-packet.md, dan
  app/<screen>.screen-plan.md. Kalau ragu soal control/properti, cek dengan `describe_control`.
- Wajib ikuti "KOREKSI WAJIB" #1-#7 di app/canvas-app-shared.md (warna literal RGBA, instance komponen Stretch,
  form gaya asli, control yang dibuat ulang diberi nama baru, filter Dataverse dengan konstanta, tanpa ModernIcon dan
  container bersarang di baris galeri). **#8 TIDAK berlaku**: ganti ComboBox ke ModernCombobox sudah dicoba dan
  di-revert (merusak layout form). Jangan ubah tipe control di dalam form.
- Tabel hitam / dropdown form tidak bisa memilih = gejala "binding" Studio, BUKAN kesalahan YAML. Jangan ubah struktur
  YAML untuk gejala ini; minta user mengetik ulang rumus Fill / menghapus "Depends on" di Studio.
- Nama control unik di seluruh app. Kalau mengganti nama, ganti juga semua referensi lintas screen.
- Jangan pakai `Select(Parent)` di control dalam container baris galeri. ModernText tidak punya `Tooltip`.
- Logika data (OnSuccess form, Patch stok Receive/Consume/Transfer) jangan diubah kecuali memang diminta.
- Kalau info kurang (mis. "layout rusak" tanpa detail), tanya user dulu, jangan menebak.

### Compile
1. JANGAN compile langsung `app/`. Compile mengirim SEMUA file ke Studio; teks repo bisa beda format dengan Studio,
   jadi setiap screen dibangun ulang dan tabel yang sudah dibetulkan user jadi hitam lagi (gejala "binding"). Caranya:
   a. Pakai folder sementara hasil sync (langkah Persiapan #3).
   b. Salin ke folder itu HANYA file `.pa.yaml` yang diubah.
   c. `compile_canvas` dengan `directoryPath` = folder sementara itu.
   d. Error compile: perbaiki di app/, salin ulang, compile lagi sampai bersih.
   e. Hapus folder sementara setelah selesai.
2. Ingatkan user: tunggu Studio tampil (sering putih sebentar), JANGAN refresh, cek gejala "binding" di screen yang
   berubah, lalu File > Save.

### Penutup
- Tambah satu entri di Log, commit, push ke main. Jawab singkat.

URL Studio (mode edit):
https://make.powerapps.com/e/fa3a4b84-292e-e48c-b37e-0e1cb5b20449/canvas/?action=edit&app-id=%2Fproviders%2FMicrosoft.PowerApps%2Fapps%2F8bcd126e-c98a-409e-a6f9-d0d47c8a099e

---

---

## Log (entri terbaru di bawah)

Format: `- [tanggal] file yang diubah | ringkasan | status: belum compile / compile OK / compile gagal: ... | cek manual di Studio: ...`

- [2026-10-05, TERMINAL] (tidak ada perubahan .pa.yaml) | Penutupan modernisasi: compile T7 bersih, sesi Studio sama
  dengan repo (beda hanya format tulis Studio). | status: compile OK | cek manual di Studio yang masih terbuka:
  gejala "binding" (Fill baris galeri, Depends on dropdown form), uji stok Receive 3 / Consume 2 / qty > stok,
  menu Dashboard, filter History, File > Save. Masalah terbuka: layout form scr_frm_item rusak (butuh deskripsi
  atau screenshot dari user: bagian mana yang salah, nama control di Tree view).
- [2026-10-05, WEB] app/scr_consume.pa.yaml, app/scr_consume.screen-plan.md | Consume pakai foto: thumbnail
  `imgConsItem` 56x56 (dis_item_v2.Image) di tiap baris + header "FOTO", baris 72; filter Geounit/Location/Area
  otomatis terisi dari Assigned_area user (Default ddConsGeo/ddConsLoc/ddConsArea); qty terkunci untuk stok 0; tombol
  `btnConsClear` "Kosongkan" di footer. Logika Patch Consume tidak diubah. | status: compile OK (lihat entri TERMINAL di bawah) | cek manual di
  Studio: foto muncul di baris (item tanpa foto = kotak abu), baris tidak hitam; buka screen sebagai user yang punya
  Assigned_area -> 3 dropdown langsung terisi dan tombol Consume aktif setelah isi qty; ganti Geounit -> Location/Area
  ikut kosong; tombol Kosongkan dan setelah Consume qty kembali 0 (kalau qty tidak kembali 0, catat di Log).
- [2026-10-05, TERMINAL] app/scr_consume.pa.yaml | Compile entri WEB Consume foto: 1 error
  `imgConsItem.OnSelect = Select(Parent)` (Parent = GroupContainer conConsRow, tanpa OnSelect). Diperbaiki: OnSelect
  dihapus (foto hanya tampilan). Catatan untuk WEB: jangan pakai Select(Parent) di control dalam container baris
  galeri. | status: compile OK | cek manual di Studio: sama dengan entri WEB di atas, lalu File > Save.
- [2026-10-05, TERMINAL] app/scr_consume.pa.yaml, app/scr_consume.screen-plan.md, ALUR-KERJA.md | (1) Sebab tabel
  hitam lagi: compile `app/` mengirim semua 20 file, semuanya beda format dengan Studio, jadi Studio membangun ulang
  semua screen (termasuk Area yang sudah dibetulkan user). Aturan TERMINAL #3 diganti: sync Studio ke folder
  sementara, salin hanya file yang berubah, compile folder itu. (2) Consume jadi grid kartu ala online shop: galCons
  WrapCount 4, kartu 346 tinggi (foto 176 penuh lebar kartu, nama 2 baris, badge "Stok n uom", BPN · area, qty,
  peringatan), header kolom conConsHead dihapus, galeri 720 tinggi (2 baris kartu), conConsCard 876. Nama control
  dan logika Consume/Kosongkan tidak berubah; kartu ber-border biru kalau qty > 0. | status: compile OK (cara baru)
  | cek manual di Studio: Area tetap normal; kartu Consume tidak hitam (kalau hitam: ketik ulang Fill conConsRow),
  foto besar, isi qty -> border biru, Consume & Kosongkan jalan; lalu File > Save.
- [2026-10-05, TERMINAL] semua app/*.pa.yaml (+ Components) | Repo disamakan dengan Studio setelah user membetulkan
  dropdown ("Depends on") dan warna hitam (ketik ulang Fill) secara manual: hasil `sync_canvas` disalin ke app/.
  Mulai sekarang file di app/ memakai format tulis Studio (properti default tidak ditulis, rumus panjang jadi string
  satu baris dengan \n). Itu normal; WEB tetap boleh menulis gaya biasa. | status: compile OK (repo = sesi Studio)
  | cek manual di Studio: pastikan sudah File > Save.
- [2026-10-06] ALUR-KERJA.md | Alur kerja diganti jadi full terminal (tidak ada lagi pembagian WEB/TERMINAL). Sync
  Studio dicek: app/ sudah identik dengan sesi Studio. | status: tidak ada perubahan .pa.yaml | cek manual di Studio: -
- [2026-10-06] app/scr_consume.pa.yaml | Kotak qty Consume diperbesar: numConsQty tinggi 32 -> 48, huruf 13 -> 16;
  foto imgConsItem 176 -> 160 supaya tinggi kartu (346) dan grid 2 baris tetap. | status: compile OK | cek manual di
  Studio: kartu Consume tidak hitam (kalau hitam: ketik ulang Fill conConsRow), qty lebih besar, lalu File > Save.
- [2026-10-06] app/scr_consume.pa.yaml | Panel bukti "Consume tersimpan" (conConsReceipt + galConsReceipt) dihapus,
  beserta colConsumeReceipt / locConsHeader / locShowConsReceipt di btnConsSubmit. Simpan header, detail, dan
  pengurangan stok tidak berubah; toast hijau tetap ada. | status: compile OK | cek manual di Studio: Consume 1 item ->
  tidak ada panel bukti, stok berkurang, qty kembali 0; kartu tidak hitam; lalu File > Save.
- [2026-10-06] app/scr_find_item.pa.yaml | Tombol "Detail" (btnFindDetail, ModernButton Subtle + ikon Info) di kolom
  baru AKSI tiap baris galFind; menekannya membuka overlay conFindDetOverlay (locFindDetail = baris stok,
  locShowFindDetail) berisi foto, nama, badge stok/status, deskripsi, BPN/SPN/Kategori/UOM/Min. stok dan
  Geounit/Location/Area/Stok/Diperbarui; tutup lewat X atau tombol Tutup, direset di OnVisible. | status: compile OK |
  cek manual di Studio: baris galFind tidak hitam (gejala "binding"), klik Detail -> panel muncul di tengah dengan
  data yang benar, Tutup berfungsi; lalu File > Save.
- [2026-10-06] 16 screen + Components/Sidebar + Components/TopBar (semua kecuali App.pa.yaml) | Standarisasi bahasa
  Inggris: semua teks UI (label, judul, placeholder, tombol, AccessibleLabel/Tooltip, Notify, isi gblReceipt) dari
  Indonesia ke Inggris lewat peta terjemahan string literal; locale tanggal "id-ID" -> "en-US" (TopBar, Dashboard).
  Komentar // di rumus tidak diubah. Log In.pa.yaml lebih dulu disalin dari Studio (teks tagline yang diubah user).
  Nama control, kolom, dan logika tidak berubah. | status: compile OK | cek manual di Studio: karena semua screen
  dikirim ulang, gejala "binding" bisa muncul di SEMUA galeri/dropdown form (ketik ulang Fill baris, hapus
  "Depends on"); cek teks yang terpotong karena lebih panjang; lalu File > Save.
- [2026-10-06] app/scr_user.pa.yaml | Multi-area per user: pemilih `cmbUsrLAreas` (ModernCombobox SelectMultiple, di
  luar form, Items dis_areas, default = relasi N:N 'dis_areas (cr8a3_elv_dis_user_elv_dis_area_elv_dis_area)') di
  panel Edit User (tinggi 400). frmUsrL.OnSuccess menyamakan relasi N:N dengan pilihan (Unrelate yang dibuang, Relate
  yang baru; Primary area/Assigned_area selalu ikut), lalu Refresh(dis_users). Card Assigned_area diberi label
  "Primary area"; kolom daftar jadi AREAS (Concat semua area, fallback Assigned_area). Belum ada pembatasan akses
  (RBAC) - ini fondasinya. | status: compile OK | cek manual di Studio: baris galUsrL tidak hitam, dropdown form tidak
  kosong ("Depends on"), Edit user -> pilih 2-3 area -> Save -> kolom AREAS tampil semua; buang satu area -> Save ->
  hilang; lalu File > Save.
- [2026-10-06] app/App.pa.yaml, app/scr_consume.pa.yaml, app/scr_find_item.pa.yaml, app/scr_frm_Transaction.pa.yaml,
  app/scr_Transaction.pa.yaml | RBAC Administrator vs User (role selain administrator = user). App.Formulas baru:
  nfIsAdmin, nfMyAreas (relasi N:N user-area), nfHomeArea (Primary area, fallback area pertama), nfMyAreaIds,
  nfMyLocIds, nfMyGeoIds. fxMenuItems diberi kolom AdminOnly dan disaring: user tidak melihat Category Item, Item, Area,
  User. Consume & Find Item: dropdown Geounit/Location/Area user hanya berisi miliknya; Geounit & Location otomatis
  terisi dari nfHomeArea dan terkunci (kalau area user tersebar di >1 location/geounit, dropdown itu tetap bisa dipilih
  tapi hanya opsi miliknya); galeri stok user hanya area miliknya. Transaction form: From hanya area user; To hanya
  area user kalau tipe Receive (Transfer tetap boleh ke area mana saja). Tombol Delete transaksi hanya untuk admin.
  Admin tidak berubah. Catatan: Navigate di OnVisible ditolak compiler, jadi pembatasan screen admin lewat menu saja
  (tidak ada link lain ke screen admin dari screen user). | status: compile OK | cek manual di Studio: galeri Consume /
  Find / Transaction tidak hitam, dropdown form Transaction tidak kosong ("Depends on"); uji sebagai user: menu hanya 5,
  Geounit/Location terisi & abu-abu, Area hanya area yang di-assign; lalu File > Save.
- [2026-10-06] app/scr_geoloc.pa.yaml (baru), app/App.pa.yaml | Screen baru "Geounit & Location" (scr_geoloc, prefix Gl,
  menu admin-only, ikon Globe, di atas Area): kartu kiri = tabel Geounit (SHORT, LONG NAME, Edit/Delete/Show), kartu
  kanan = Location dari geounit yang dipilih di kiri (galGlLoc filter galGlGeo.Selected). Tambah/edit lewat panel inline
  di atas tabel (Patch, tanpa Form): geounit = short + long name (cek duplikat short name), location = nama + dropdown
  geounit (bisa pindah geounit). Delete pakai bar konfirmasi; geounit ditolak kalau masih punya location / dipakai area,
  location ditolak kalau masih dipakai area. Receipt hijau gblReceipt.Screen = "GeoLoc". | status: compile OK (screen
  terverifikasi ada di sesi Studio) | cek manual di Studio: baris galeri tidak hitam (ketik ulang Fill conGlGeoRow /
  conGlLocRow), klik geounit -> kanan ganti, Add/Edit/Delete kedua sisi, ikon menu muncul; lalu File > Save.
- [2026-10-06] app/App.pa.yaml, app/scr_consume.pa.yaml, app/scr_find_item.pa.yaml, app/Area.pa.yaml,
  app/Add_area.pa.yaml, app/scr_geoloc.pa.yaml | Fix dropdown Geounit/Location/Area kosong sejak RBAC. Penyebab (dicek
  di Dataverse via pac): dis_areas punya 2 lookup lokasi - `location` (elv_location, terisi 24/27 area, data lama) dan
  'elv_location (cr8a3_elv_location)' (terisi 4/27, area baru) - dan app hanya memakai yang kedua, sehingga
  nfMyLocIds/nfMyGeoIds berisi blank. Data Dataverse TIDAK diubah (keputusan user); logika saja: lokasi efektif =
  Coalesce(location, cr8a3) (nfHomeLoc baru, nfMyLocIds/nfMyGeoIds buang blank), filter area per lokasi =
  location match Or (IsBlank(location) And cr8a3 match), dropdown RBAC jadi If(nfIsAdmin, semua, Filter(...)).
  Add_area kini menulis ke `location`. Lokasi CIB belum punya geounit (dibiarkan, data). | status: compile OK, 35
  warning delegasi di filter dis_areas (IsBlank lookup; aman selama dis_areas < 500 baris) | cek manual di Studio:
  dropdown Consume/Find/Area tidak kosong ("Depends on"), galeri tidak hitam; lalu File > Save.
- [2026-10-23, TERMINAL] Dataverse: tabel baru `dis_racks` (cr8a3_dis_rack: Name, area -> dis_areas wajib & Restrict delete,
  note) + kolom lookup opsional `rack` (cr8a3_rack) di dis_stocks, dibuat via Web API di solution Cr25417 dan di-publish.
  App: screen baru app/scr_rack.pa.yaml (menu "Rack", admin; CRUD rak per area BL user), App.pa.yaml (menu),
  scr_find_item (kolom RACK + pilih/simpan/hapus rak di popup Detail), scr_consume (baris tampil "Rack X"),
  scr_frm_Transaction (picker & keranjang tampil rak: Consume = rak di From, Receive = rak di To, Transfer = From -> To).
  Log In.pa.yaml disalin dari Studio (Badge -> ModernBadge diubah manual di Studio). | status: compile OK (0 error,
  22 warning delegasi: 19 lama di Area + 3 di btnRackSave, aman karena tabel rak kecil) | cek manual di Studio:
  gejala binding di galRack/galFind/galTrxFCartList, uji tambah rak -> set rak di Find Item -> cek di Consume/Transaksi,
  File > Save. Non-admin perlu hak Read ke dis_racks bila memakai security role khusus.
- [2026-10-23, TERMINAL] app/scr_consume.pa.yaml | Kartu Consume: badge rak terpisah `bdgConsRack` ("Rack X" biru /
  "No rack" abu), teks area jadi "BPN .. · Area ..", kartu 346 -> 376. Filter baru `ddConsRack` (rak di area BL user,
  ikut ddConsArea; ganti area atau Reset mengosongkan rak), dipakai di Items/Visible galCons dan txtConsEmpty. Logika
  Consume tidak diubah. | status: compile OK (0 error, 22 warning delegasi lama) | cek manual di Studio: badge rak di
  kartu tidak hitam, dropdown Rack terisi, File > Save.
- [2026-10-23, TERMINAL] App.pa.yaml, Components/Sidebar.pa.yaml, scr_receive.pa.yaml (baru), scr_transfer.pa.yaml (baru),
  scr_Transaction.pa.yaml, scr_frm_Transaction.pa.yaml | Sidebar: grup "Transaction" (header buka/tutup via
  gblSbGroupOpen, anak Consume/Receive/Transfer menjorok; grup otomatis terbuka di halaman anaknya). fxMenuItems dapat
  field IsHeader/Group. Receive & Transfer = salinan list Transaction (prefix Rcv/Tfr) tanpa filter tipe, terkunci ke
  tipenya. Tombol New/Edit set gblTrxNewType -> form transaksi memakai tipe itu dan dropdown tipe dikunci; scr_Transaction
  (semua tipe, dibuka dari Dashboard "View all") set "" = tipe bebas. Logika simpan stok tidak diubah. | status: compile OK
  (0 error, 22 warning delegasi lama) | cek manual di Studio: sidebar klik "Transaction" buka/tutup, halaman Receive/
  Transfer (baris tabel tidak hitam), New Receive -> tipe terisi & terkunci, Save kembali ke halaman asal, File > Save.
- [2026-10-23, TERMINAL] app/scr_frm_receive.pa.yaml (baru), app/scr_receive.pa.yaml | Form New Receive baru (tidak lagi
  pakai scr_frm_Transaction): toolbar Area tujuan (wajib, nfMyAreas) + Note + Kategori + Search + tombol "Cart (n)".
  Tabel item (dis_item_v2S): stok & rak saat ini di area, Qty, dropdown Rak opsional (rak di area; default rak stok yang
  ada), Add -> colRcvCart {Item, Qty, Rack} (item sama digabung). Popup keranjang: ubah Qty/Rak, hapus rak, hapus baris,
  Empty cart, tombol Receive = 1 header Receive + detail + stok naik (stok baru dibuat bila belum ada) + rak disimpan di
  baris stok (kosong = rak lama dipertahankan), lalu kembali ke scr_receive. Ganti area mengosongkan rak di keranjang.
  Edit transaksi Receive lama tetap lewat scr_frm_Transaction. | status: compile OK (0 error, 22 warning delegasi lama)
  | cek manual di Studio: dropdown rak di baris tabel & popup tidak kosong/hitam, uji Receive 2 item (1 dengan rak),
  cek stok & rak di Find Item, File > Save.
- [2026-10-23, TERMINAL] app/scr_frm_receive.pa.yaml | Field Note dihapus dari New Receive (header Receive disimpan
  tanpa note). | status: compile OK (0 error) | cek manual di Studio: File > Save.
- [2026-10-23, TERMINAL] app/scr_receive.pa.yaml | List Receive dirombak: baris galeri tanpa container (posisi X/Y):
  ikon terima (Image SVG tile hijau) + kolom Nomor (atas) / Tanggal (bawah) + "Received to area" (area_to saja) + Edit/Delete.
  Kolom Type & Note dihapus, search hanya nomor. Tabel detail di bawah (conRcvDetailCard) dihapus; diganti popup
  conRcvDetOverlay (BPN, Item, Category, Qty, UOM, Rack sekarang) yang dibuka dengan klik 2x baris (emulasi: 2 klik
  di baris sama < 600 ms, galRcv.OnSelect). | status: compile OK (0 error) | cek manual di Studio: ikon tampil, klik 2x
  membuka popup, baris tidak hitam, File > Save.
- [2026-10-23, TERMINAL] app/scr_receive.pa.yaml | Perbaikan tampilan list Receive (blok biru, tanggal/area/aksi hilang,
  urutan header kacau): penyebabnya nama kontrol lama dipakai ulang setelah dipindah keluar container baris. Semua
  kontrol header/baris diberi nama baru (txtRcvHd*, *RcvRow*). | status: compile OK, sync ulang = sama dengan repo |
  cek manual di Studio: baris tampil benar, File > Save.
- [2026-10-23, TERMINAL] app/scr_receive.pa.yaml, app/scr_edt_receive.pa.yaml (baru) | List Receive: klik 2x dihapus,
  diganti tombol mata `btnRcvRowView` (aksi jadi 112 px: lihat/edit/hapus). Edit Receive tidak lagi ke
  scr_frm_Transaction tapi ke screen baru scr_edt_receive: filter Search + Kategori + "Receive to area" (bisa diganti),
  satu card daftar item transaksi itu saja (colRcvEdit {Detail, Item, OldQty, Qty, Rack}) dengan Qty & Rak bisa diubah,
  tombol Cancel/Save di bawah. Save mengoreksi stok dengan benar (area sama: qty - lama + baru; area beda: lama keluar
  dari area lama, baru masuk ke area baru), update qty detail, area_to header, rak di stok. Tambah/hapus item tidak bisa.
  | status: compile OK (0 error) | cek manual di Studio: ikon mata buka popup, Edit -> nilai awal benar, ubah qty 1 item
  lalu Save -> cek stok di Find Item, File > Save.
- [2026-10-23, TERMINAL] app/scr_transfer.pa.yaml | List Transfer disamakan dengan Receive (dibangun ulang dari
  scr_receive, nama kontrol baru *TfrRow*/*TfrHd*/*TfrDet*): ikon transfer (tile biru, 2 panah), Nomor/Tanggal, kolom
  "From → To", tombol mata/edit/hapus, popup detail item (Rack at destination). Tabel detail di bawah dihapus. New &
  Edit Transfer tetap lewat scr_frm_Transaction. | status: compile OK, sync ulang = sama dengan repo | cek manual di
  Studio: tampilan baris, ikon mata -> popup, File > Save.
- [2026-10-23, TERMINAL] app/scr_frm_transfer.pa.yaml (baru), app/scr_transfer.pa.yaml | Form Transfer baru, satu
  layar untuk New & Edit (gblTfrEdit kosong = New). Tanpa transaction number/type; ada From, To, Note. Tabel hanya
  stok di area From (Qty + rak tujuan opsional + Add, qty dibatasi stok tersedia), keranjang popup (ubah qty/rak,
  hapus). Simpan: pergerakan stok dihitung sebagai +/- per (item, area); Edit membatalkan dulu efek transfer lama lalu
  menerapkan yang baru (tidak dobel), detail lama diganti. | status: compile OK (0 error), sync = sama dengan repo |
  cek manual di Studio: New Transfer (stok From turun, To naik), Edit (ubah qty/area) -> cek stok di Find Item,
  File > Save.
- [2026-10-23, TERMINAL] 10 layar (History, Transaction, Receive, Edit Receive, New Receive, Transfer, form Transfer,
  Consume, form Transaction, Find Item) | SPN (client_number) ditampilkan di samping BPN: kolom "BPN / SPN" di tabel,
  teks "BPN x · SPN y" di kartu/keranjang/picker. Kotak search sekarang juga mencari SPN (placeholder "..., BPN or
  SPN"). Tidak ada kontrol baru. | status: compile OK (0 error) | cek manual: tabel & kartu menampilkan SPN, cari pakai
  SPN, File > Save.
- [2026-10-23, TERMINAL] Dataverse + app/scr_pic.pa.yaml (baru), app/Area.pa.yaml, app/App.pa.yaml | PIC per
  Lokasi + Business Line. Tabel baru cr8a3_dis_pic (Power Fx dis_pics: Name, location -> dis_locations (Cascade
  delete), 'business line' -> dis_subbls (RemoveLink), 'pic user' -> dis_users (RemoveLink)) di solution Cr25417;
  data source ditambah user di Studio. Halaman PIC (admin, menu setelah Area): form Location/BL/PIC (user dari BL
  itu), list + filter + edit/hapus; 1 kombinasi boleh >1 PIC, user sama tidak dobel. Area: tombol "Assign PIC" +
  kolom PIC (PIC lokasi+BL area tsb). Untuk email nanti. | status: compile OK (0 error), sync = sama dengan repo |
  cek manual: assign PIC CIB/WCM, lihat kolom PIC di Area, File > Save.
- [2026-10-23, TERMINAL] Dataverse + app/scr_pic.pa.yaml, app/Area.pa.yaml | PIC pakai email manual: kolom baru
  cr8a3_email (teks, format Email), lookup 'pic user' dihapus (tabel masih kosong). Form: Location (dis_locations) ->
  Business line -> PIC email (cek format, tidak boleh dobel per lokasi+BL). List & kolom PIC di Area menampilkan
  email. Setelah ubah skema: data source dis_pics di-Remove + Add ulang di Studio, dan variabel konteks diganti nama
  (locPicSel/locPicDel) karena tipe lama nyangkut. | status: compile OK (0 error) | cek manual: assign email, File > Save.
- [2026-10-23, TERMINAL] scr_consume, scr_frm_receive, scr_frm_transfer, scr_frm_Transaction, scr_item | Barang
  Non-Active (kolom status item yang sudah ada, tanpa ubah skema): disembunyikan dari Consume, New Receive, form
  Transfer, picker form transaksi lama. Set lewat Item (tombol mata per baris: Non-active/Activate) atau di kartu
  Consume (admin, stok 0 -> tombol "Non-active (not restocked)" + bar konfirmasi). Receive/Transfer punya centang
  "Show non-active"; barang Non-Active yang di-receive/transfer otomatis jadi Active lagi. History tetap utuh. |
  status: compile OK (0 error, tanpa warning baru) | cek manual: set 1 barang non-active, cek hilang dari Consume/
  Receive/Transfer, receive via "Show non-active" -> jadi Active, File > Save.
- [2026-10-24, TERMINAL] app/scr_consume.pa.yaml | Consume ramah tablet: numConsQty diganti tombol besar `btnConsMinus`
  (abu) / `numConsQtyVal` (ketik qty, rata tengah) / `btnConsPlus` (navy), 64x48, ditaruh langsung di template galCons
  (X/Y di bawah kartu, tanpa container bersarang; slot lama diisi spacer `txtConsQtySpace`). Qty pilihan disimpan di
  koleksi `colConsSel` {stockId, itemRec, areaId, avail, qty} sehingga tidak hilang saat search/filter/ganti rak;
  footer "n item(s) selected", Clear, dan Consume memakai colConsSel (cek qty > stok terbaru sebelum simpan). Patch
  header/detail/stok tidak diubah. Sesi Studio ternyata belum berisi commit Non-active (198be31), jadi scr_item,
  scr_frm_receive, scr_frm_transfer, scr_frm_Transaction ikut dikirim dari repo (tanpa perubahan). | status: compile OK
  (0 error, 22 warning delegasi lama), sync ulang = berisi semua perubahan | cek manual di Studio: kartu Consume tidak
  hitam (ketik ulang Fill conConsRow bila hitam), tombol -/+ dan ketik qty, pilih qty -> search item lain -> kembali,
  qty tetap; Consume 2 item -> stok turun, pilihan kosong; fitur Non-active ada di Item/Receive/Transfer; File > Save.
- [2026-10-24, TERMINAL] app/scr_consume.pa.yaml | Revisi qty Consume (permintaan user: tombol terlalu besar, menutupi
  angka): numConsQtyVal (ModernNumberInput, ada panah spin) diganti `inpConsQty` (ModernTextInput, tanpa panah, ketik
  manual, placeholder "0", TriggerOutput Delayed, teks bukan angka = 0). Tombol -/+ diperkecil 64x48 -> 40x40 (huruf 18),
  input jadi lebih lebar (lebar kartu - 112), baris qty di Y 302. colConsSel tidak berubah. | status: compile OK (0 error,
  22 warning delegasi lama) | cek manual di Studio: angka qty terlihat penuh di antara tombol, ketik qty manual, tombol
  -/+ jalan; File > Save.
- [2026-10-24, TERMINAL] Dataverse + app/scr_consume.pa.yaml, app/scr_frm_Transaction.pa.yaml | Requirement untuk Consume.
  Kolom choice baru `cr8a3_requirement` (Power Fx requirement, 'requirement (dis_trx_headers)': Workshop 542060000 /
  Material Request 542060001 / Unit 542060002, tidak wajib di DB) di cr8a3_dis_trx_header, solution Cr25417, dibuat via
  Web API (flow-excel/tools/add-requirement-column.ps1); data source di-Refresh user di Studio. Consume: `txtConsReqLbl` +
  dropdown `ddConsReq` di footer, wajib (tombol Consume nonaktif + Notify bila kosong), disimpan di setiap header Consume,
  di-reset setelah simpan / Clear. Form transaksi lama: kartu `requirement_DataCard1_TrxF` (ModernCombobox
  DataCardValueReq_TrxF) baris ke-3, hanya tampil & wajib untuk tipe Consume (tipe lain menyimpan kosong), note pindah ke
  baris 4; Save nonaktif + pesan bila Consume tanpa Requirement. Sebelum edit, kedua file disalin dari Studio (Badge ->
  ModernBadge di Consume, nama kolom di form ditulis ulang Studio). Consume lama tanpa Requirement = "Unspecified" nanti di
  diagram. | status: compile OK (0 error, 22 warning delegasi lama) | cek manual di Studio: dropdown Requirement di footer
  Consume tidak kosong, Consume tanpa Requirement ditolak, Consume dengan Requirement -> cek kolom requirement di
  dis_trx_headers; form Transaksi tipe Consume menampilkan Requirement (dropdown form tidak kosong / "Depends on"); File > Save.
- [2026-10-24, TERMINAL] app/scr_dashboard.pa.yaml | Card "Recent Transactions" (conDashRecentCard + galDashRecent dst.)
  diganti card baru `conDashReqCard` "Consume by Requirement": pemilih bulan `ddDashMonth` (12 bulan terakhir, default bulan
  berjalan), donat SVG `imgDashReqDonut` (Image data URI, total transaksi di tengah) dan legenda `galDashReq` (warna,
  nama, jumlah transaksi, persen). Hitungan = JUMLAH TRANSAKSI Consume (bukan qty) per requirement di bulan terpilih;
  tanpa requirement = "Unspecified" abu. Warna: Workshop navy #00126B, Material Request biru #2E9BD6, Unit oranye
  #E8A33D, Unspecified #A0A8B5. Tombol "View all" (ke scr_Transaction) dipindah ke header card (btnDashReqAll). Batas
  tanggal dihitung dulu (m0/m1 DateTime) supaya filter 'Created On' terdelegasi. Belum dibatasi area user (itu
  perbaikan #5). | status: compile OK (0 error, 22 warning delegasi lama) | cek manual di Studio: donat & legenda tampil,
  ganti bulan -> angka berubah, baris legenda tidak hitam (ketik ulang TemplateFill galDashReq bila hitam); File > Save.
- [2026-10-24, TERMINAL] app/scr_dashboard.pa.yaml | Dashboard per area Sub Business Line user (admin juga). Bar baru
  `conDashAreaBar` di atas KPI: dropdown `ddDashArea` ("All my areas" = nfMyAreaIds, atau satu area; sentinel GUID nol)
  + teks `txtDashAreaHint` (nama business line, jumlah area / pesan bila user tanpa Sub BL). Semua isi memakai area
  terpilih (With ids): KPI Total Item = jumlah item berbeda dengan stok > 0 di area (caption "Items with stock in
  area"), Stock below minimum = nfLowStock di area, Today's transactions = area_form atau area_to di area, daftar stok
  rendah galDashLow, dan donat Consume (area_form). nfMyAreas/App.pa.yaml tidak diubah. | status: compile OK (0 error,
  22 warning delegasi lama) | cek manual di Studio: dropdown Area terisi (tidak kosong), ganti area -> KPI, daftar
  stok rendah, dan donat ikut berubah; login sebagai user tanpa Sub BL -> angka 0 + pesan; File > Save.
- [2026-10-24, TERMINAL] app/scr_dashboard.pa.yaml | Pemilih Area Dashboard jadi footer tetap: Studio ternyata menaruh
  conDashAreaBar di AKHIR conDashBody (harus scroll). Dipindah ke conDashMain setelah conDashBody (di luar area scroll) dan
  diberi nama baru conDashAreaFoot / ddDashAreaFt / txtDashAreaFtLbl / txtDashAreaFtHint (semua referensi ddDashArea.
  diganti), putih + garis, tinggi 56, padding 24. File diambil dari Studio dulu. | status: compile OK (0 error, 22 warning
  delegasi lama), sync ulang: urutan TopBar, Body, Footer | cek manual: footer Area selalu terlihat, ganti area -> isi
  berubah, dropdown tidak kosong; File > Save.
- [2026-10-24, TERMINAL] Dataverse + app/scr_consume.pa.yaml, app/scr_dashboard.pa.yaml | (1) Label pilihan requirement
  542060000 "Workshop" -> "Workshop/TLM" (UpdateOptionValue, nilai tetap; flow-excel/tools/rename-requirement-workshop.ps1),
  data source di-Refresh user. ddConsReq Default = Workshop/TLM (Reset kembali ke default). (2) Perbaikan tampilan kartu
  Consume (badge "AB" besar di atas kartu, isi tergeser): badge stok/rak sudah di-upgrade Studio ke ModernBadge tetapi
  Intent masih enum Badge lama ('BadgeCanvas.ThemeColor'.*) -> dibuat ulang sebagai bdgConsStockB / bdgConsRackB dengan
  BadgeAppearance.Tint + BadgeIntent (Critical/Informative, Neutral/Highlight). (3) Donat menghitung JUMLAH BARIS BARANG
  (dis_trx_details) Consume per requirement (keputusan user), legenda "n item(s) · m transaction(s)", tengah donat "items
  consumed". Detail diambil terdelegasi (Created On >= awal bulan) lalu dicocokkan ke header bulan/area terpilih di app.
  Kedua file diambil dari Studio dulu. | status: compile OK (0 error, 22 warning delegasi lama) | cek manual: kartu Consume
  normal (badge kecil Stock/Rack, tombol -/+ tidak menutupi teks), Requirement terisi Workshop/TLM, donat menghitung item;
  bila tombol + ungu / dropdown kosong = gejala "binding" (ketik ulang BasePaletteColor / hapus "Depends on"); File > Save.
- [2026-11-01, TERMINAL] app/scr_frm_receive.pa.yaml, app/scr_consume.pa.yaml | New Receive: kolom ITEM lebih lebar (FillPortions 3->5, nama wrap 2 baris), IN THIS AREA 170->120 (wrap), QTY 96->80, RACK 180->130 (header ikut). Consume: dropdown Category 200->150 dan Rack 220->150 supaya search lebih lebar. Search Consume & New Receive: cari di bagian mana pun nama / BPN / SPN, semua kata yang diketik harus ada (urutan bebas, tidak lagi StartsWith); filter area/rak/kategori/RBAC tetap delegasi ke server, pencarian teks lokal atas hasilnya (peringatan delegasi galCons/galRcvF wajar; batas = Data row limit app). | status: compile OK (hanya peringatan delegasi) | cek manual di Studio: nama item panjang terlihat 2 baris di New Receive, kolom tidak terpotong, search mis. "glove" / "nitrile L" menemukan item, File > Save.
- [2026-12-15] ALUR-KERJA.md | Pindah ke environment NEW (fa3a4b84, app 8bcd126e); Persiapan dan URL Studio
  diganti, environment TLM tidak dipakai lagi. Source app di NEW diekspor (`pac canvas download` + unpack) dan
  dibandingkan dengan app/: logika semua screen identik (beda hanya properti default dan versi control). Perubahan
  yang sudah ada di kode tetapi belum tercatat di Log ini (tanggal persis tidak diketahui, antara 2026-11-01 dan
  2026-12-03):
  (1) screen baru scr_bulk "Bulk Import" (admin, grup Transaction): Template Excel lewat flow Bulk Import Template,
  Upload Excel lewat flow Bulk Import Read Excel, Check per baris, Import = item baru + 1 header Receive per area +
  detail + stok, dengan rollback bila satu langkah gagal (detail di flows/README.md);
  (2) akses area mengikuti Sub Business Line user: nfMyAreas = semua dis_areas dengan elv_dis_subblid = Sub Business
  Line user (bukan lagi relasi N:N user-area); Business Line dikelola di screen Area (galAreaLBl);
  (3) Non-active per area: kolom dis_stocks.inactive (bukan lagi status item), diatur dari Consume (stok 0) dan
  Find Item > Detail; Find Item Detail juga bisa mengubah min qty, note, dan rack per stok;
  (4) nama item harus unik (btnItmFSave menolak nama yang sudah ada; nama = identitas item di Bulk Import);
  (5) Consume: filter Category / Area / Rack (dropdown Geounit/Location dihapus); 1 header Consume per area asal.
  Masalah terbuka (belum diperbaiki, logika stok): Edit transaksi lewat scr_frm_Transaction menerapkan ulang efek
  stok tanpa membatalkan yang lama (stok dobel); Delete transaksi tidak mengembalikan stok; nomor transaksi dari
  4 digit terakhir header terakhir bisa bentrok bila 2 user simpan bersamaan; PK detail Consume/Receive pakai
  RandBetween. flows/README.md masih menyebut environment TLM dan OneDrive ARianto2 (belum diperbarui). |
  status: tidak ada perubahan .pa.yaml | cek manual di Studio: -
- [2026-12-18] app/scr_dashboard.pa.yaml, app/App.pa.yaml, app/Add_area.pa.yaml, app/scr_dashboard.screen-plan.md;
  DIHAPUS app/scr_Transaction.pa.yaml, app/scr_frm_Transaction.pa.yaml (+ screen-plan) | Feedback diskusi dengan
  Andika: form transaksi lama scr_frm_Transaction (satu form, pilih Type Receive/Consume/Transfer) sudah tidak
  dipakai. Dihapus bersama daftar lama scr_Transaction (hanya dibuka dari Dashboard "View all"). Dashboard: tombol
  btnDashNewTrx "New Transaction" dihapus, btnDashReqAll "View all" -> scr_History. Sisa referensi dibersihkan
  (Set gblTrxNewType di App.OnStart, Clear(colTempDetails) di tombol Back Add_area). Menu sidebar Consume / Receive
  / Transfer tidak berubah (screen sendiri). Ikut hilang: bug stok dobel saat Edit (hanya ada di form lama).
  Feedback lain (menu master data terlihat oleh user): dicek, kode sudah menyembunyikannya untuk role selain
  administrator (fxMenuItems AdminOnly); yang melihat memakai akun admin, jadi tidak ada perubahan. | status: belum
  compile | cek manual di Studio: screen scr_Transaction & scr_frm_Transaction hilang dari Tree view, Dashboard
  tanpa tombol New Transaction, "View all" membuka History, tidak ada error formula di App/Add_area; lalu File > Save.
- [2026-12-22] app/scr_receive.pa.yaml, app/scr_transfer.pa.yaml | Delete transaksi sekarang mengembalikan stok
  (dulu hanya hapus header + detail, "stock not restored"). btnRcvConfirmDel: qty tiap item (dijumlah per item) dikurangi
  dari dis_stocks area_to. btnTfrConfirmDel: qty dikurangi dari area_to dan dikembalikan ke area_form (stok dibuat bila
  belum ada di area asal; inactive -> false). Ditolak bila stok di area_to kurang dari qty transaksi (sudah dipakai
  Consume / Transfer lanjutan), pesan menyebut item + stok; tidak ada yang dihapus. Urutan: hapus detail + header dulu,
  stok baru diubah bila hapus berhasil. Collection baru colTrxDelLines / colTrxDelStock, context locDelBusy (tombol
  Delete disabled selama proses). Teks konfirmasi menyebut area, label wrap 2 baris (Height 40). Masalah stok yang
  masih terbuka: Edit Receive bisa membuat stok minus (tidak ada cek qty sudah terpakai); nomor transaksi bisa
  bentrok / terpakai ulang; PK pakai RandBetween (hanya label, tidak ada alternate key). | status: compile 2026-12-22
  (Studio sync + 2 file ini): 0 error / 0 warning dari kontrol baru; 9 error lama tetap ada dan sama persis di
  baseline tanpa perubahan ini (btnConsRvConfirm, btnTfrP2Submit: Patch "missing column Merk", kolom Merk tidak ada
  di repo, kemungkinan kolom baru di Dataverse). Belum di-paste ke Studio |
  cek manual di Studio: tidak ada error formula di scr_receive / scr_transfer; Delete Receive -> stok area turun
  sebesar qty; Delete Transfer -> stok To turun, From naik; Delete Receive yang sudah di-Consume -> ditolak dengan
  pesan; lalu File > Save.
- [2026-12-22] app/scr_consume.pa.yaml, app/scr_frm_transfer.pa.yaml | 9 error compile "missing column Merk" di
  btnConsRvConfirm dan btnTfrP2Submit. Penyebab: kolom Merk (cr8a3_merk, opsional) ditambahkan Andika 18 Des di
  cr8a3_dis_item_v2 langsung di Dataverse; record item yang dibawa lewat lookup dis_stocks.dis_item_v2 (colConsSel.itemRec,
  colTfrCart.Item) masih bertipe skema lama, sedangkan Patch ke dis_trx_details / dis_stocks mengharapkan skema baru.
  Refresh data source di Studio (dis_stocks, dis_item_v2S, dis_trx_details) tidak cukup. Perbaikan (saran Andika): 3 Patch
  ambil record item lewat LookUp(dis_item_v2S, dis_item_v2 = <id>): Consume detail (item), Transfer stok baru di area
  tujuan (dis_item_v2) dan Transfer detail (item). Logika tidak berubah. | status: compile 2026-12-22 OK (0 error;
  28 warning delegasi lama, sama dengan baseline); sudah masuk sesi Studio, perlu File > Save | cek manual di Studio:
  simpan 1 Consume dan 1 Transfer (baru + edit) berhasil, item di detail benar; lalu File > Save.
- [2026-12-22] mobile/scr_m_consume.pa.yaml | Error "missing column Merk" yang sama seperti Consume desktop: Patch detail
  transaksi memakai item: r.itemRec (record dari lookup dis_stocks.dis_item_v2, skema sebelum kolom Merk). Diganti
  LookUp(dis_item_v2S, dis_item_v2 = r.itemRec.dis_item_v2), pola yang sama dengan fix desktop (compile 0 error).
  scr_m_receive aman (item langsung dari dis_item_v2S). | status: BELUM compile - app mobile tidak ada di env NEW
  (pac canvas list), jadi belum bisa disambungkan ke Studio | cek manual di Studio app mobile: tidak ada error di
  tombol simpan Consume; simpan 1 Consume berhasil dan item di detail benar.
- [2026-12-23] app/scr_consume, scr_edt_receive, scr_frm_receive, scr_frm_transfer, scr_History, scr_item (.pa.yaml) |
  Semua dropdown Category menampilkan nama panjang (ItemDisplayText ThisItem.code -> ThisItem.name): ddConsCat,
  ddRcvE2Cat, ddRcvP2Cat, ddRcvP2NCat (item baru), ddTfrP2Cat, ddHistDCat, ddItmLCat. Form Item dan mobile sudah memakai
  nama. Logika filter/simpan tidak berubah. Belum diubah (bukan dropdown app): teks kategori di preview Bulk Import dan
  dropdown Category di template Excel masih kode. | status: compile OK (0 error, 28 warning delegasi lama), sync ulang =
  perubahan masuk sesi Studio | cek manual di Studio: nama kategori tidak terpotong (Consume lebarnya 150); lalu
  File > Save.
- [2026-12-24] app/scr_user.pa.yaml, app/scr_consume.pa.yaml | (1) User: tombol "Add User" (btnUsrLAdd) di baris judul User List
  (conUsrLListHead + txtUsrLListTitle, menggantikan txtUsrLCardTitle). Memakai form frmUsrL yang sama dalam mode New
  (context locUsrNew); role default User. Save di mode New menolak nama kosong, email tidak valid, role kosong, dan email
  yang sudah terdaftar. Email di-Trim saat simpan. (2) Consume: urutan filter jadi Search item (paling lebar, mengisi sisa),
  Area 160, Category 128, Rack 128; Show non-active 140 -> 124. Logika filter tidak berubah. | status: compile OK (0 error, 28 warning
  delegasi lama), sync ulang = perubahan dan urutan kontrol benar di sesi Studio | cek manual di Studio: tambah 1 user baru, coba email yang sudah ada -> ditolak, Edit
  user lama tetap normal, urutan dan lebar filter Consume; lalu File > Save.
- [2026-12-25] app/scr_frm_receive.pa.yaml, app/Area.pa.yaml | (1) Repo disamakan dengan app live: New Receive memakai tampilan
  Cart (popup) buatan Arfandi (versi live 39, 24 Des), diambil dari hasil sync_canvas. Jangan compile versi 2 panel yang lama.
  (2) Area: tombol Add Area terpotong di kanan; conAreaVToolbar sekarang LayoutWrap (2 baris, Height 100), conAreaVTable 376,
  galAreaV 336. File lain hanya beda nilai default yang tidak ditulis Studio. | status: compile OK (0 error, 28 warning
  delegasi lama), Save + Publish 25 Des 15:49, dicek di app live (Area dan New Receive).
- [2026-12-25] app/scr_frm_transfer.pa.yaml, app/scr_frm_item.pa.yaml | Dua bug yang ditemukan saat tes guide. (1) Transfer:
  baris dis_trx_details tidak tersimpan (stok pindah, detail 0 item, error "Could not find a property named
  cr8a3_dis_item_v2") karena LookUp(dis_item_v2S, dis_item_v2 = c.Item.dis_item_v2) dari fix Merk 22 Des; id sekarang
  ditaruh dulu di variabel With ({cid: ...}). (2) Form Item: tanpa foto, ikon placeholder SVG ikut dikirim sebagai foto dan item
  gagal tersimpan tanpa pesan (sejak 40afd1f); Update foto sekarang Blank() bila tidak ada foto, plus OnFailure yang menampilkan
  error. | status: compile OK (0 error, 28 warning delegasi lama); dites di Preview dengan data ZZ TEST: Add Item tanpa foto,
  Transfer baru, Edit Transfer, stok benar. Save + Publish 25 Des 16:22 (versi 42).
- [2026-12-25] app/scr_frm_item.pa.yaml | Bug lama: menyimpan Edit Item pada item berfoto menimpa foto asli dengan thumbnail 144x144
  (form selalu mengirim nilai kartu foto, dan ThisItem.Image / Parent.Default adalah thumbnail). Update kartu foto sekarang
  If(IsBlank(AddPicture1_ItmF.Media), ThisItem.Image.Full, AddPicture1_ItmF.Media). | status: compile OK (0 error, 28 warning
  lama); dites di Preview: edit item berfoto (foto 800x600 tetap identik), Add Item dan Edit Item tanpa foto. Unggah foto baru
  belum dites. Save + Publish 25 Des 17:00 (versi 43).
- [2026-12-27] app/scr_dashboard.pa.yaml, app/scr_consume.pa.yaml, app/scr_frm_receive.pa.yaml | Simpan Consume / Receive lambat
  (laporan Eta). Penyebab: (1) grafik Dashboard galDashReq dihitung ulang tiap header / detail tersimpan, juga saat user di
  screen lain; daftar id header dihitung ulang untuk setiap baris detail bulan itu (Desember: +-20 detik, browser membeku).
  (2) Consume dan Receive menyimpan per item, dan tiap stok yang tersimpan memuat ulang stok semua baris di layar.
  Perbaikan: rumus data Dashboard hanya jalan bila App.ActiveScreen = scr_dashboard dan id header per Requirement dihitung
  sekali; Consume (btnConsRvConfirm) dan Receive (btnRcvP2Submit) membaca data sekali (Concurrent) lalu Patch semua detail dan
  semua stok sekaligus; urutan header -> detail -> stok, berhenti dengan pesan error bila satu langkah gagal (stok tidak diubah
  bila detail gagal); tombol Receive menampilkan "Saving..." dan terkunci (locRcvBusy). Collection baru: colConsNow, colConsItm,
  colConsAr, colConsLast, colConsHdr, colRcvNow, colRcvLast, colRcvLine. Belum diubah: Edit Receive, Transfer, mobile
  (masih simpan per item). | status: compile OK (0 error, 28 warning delegasi lama); dites di Preview dengan data ZZ TEST:
  Consume 1 / 3 item dan 2 area, Receive stok baru / stok lama / campuran + rak. Consume 3 item: 34 detik di versi 43, stok
  tersimpan +-8,5 detik di Preview; grafik Desember 20 -> 2,5 detik. Publish 27 Des 14:14.
  Diukur di app live: Consume 1 item +-9,5 detik -> +-2,3 detik. Data ZZ TEST sudah dihapus. Pesan error belum dites (tidak ada
  simpan yang gagal).
- [2026-12-27] mobile/scr_m_consume.pa.yaml, mobile/scr_m_receive.pa.yaml, mobile/scr_m_dashboard.pa.yaml | Simpan Consume / Receive
  mobile dipercepat, pola sama dengan desktop: baca data sekali (Concurrent), lalu semua detail dan semua stok masing-masing
  satu Patch; urutan header -> detail -> stok, berhenti dengan pesan error bila satu langkah gagal. 6 angka dan daftar di
  Dashboard hanya dihitung bila App.ActiveScreen = scr_m_dashboard. Studio mobile ternyata masih memakai item: r.itemRec
  (error "missing column Merk", perbaikan 22 Des belum pernah masuk Studio); rumus baru memakai record dari dis_item_v2S.
  | status: compile OK (0 error, 2 warning delegasi lama), sync balik sama dengan repo, sudah Save di Studio. Dites
  di Preview dengan data ZZ TEST: Receive stok baru / campuran + rak, Consume 1 item dan 3 item dari 2 area. Publish 27 Des
  14:48. Di app live: Consume 1 item tersimpan +-2,4 detik, Consume 2 item dan Receive 2 item juga benar. Versi lama
  ternyata masih bisa menyimpan detail (error Merk tidak muncul). Data ZZ TEST sudah dihapus. Pesan error belum dites.
  Setelah Publish, tombol Refresh di banner kuning kadang masih membuka versi lama: tutup lalu buka lagi app-nya.

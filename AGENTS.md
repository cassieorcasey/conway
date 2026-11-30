# AGENTS.md: conway

## Proyek

Roadmap Lead Data Science berbentuk peta berurutan dengan pembaca materi. React 19, TypeScript, Vite 6, Motion, supabase-js. Struktur folder dan format catatan materi dijelaskan di `README.md`; baca sebelum menyunting `src/content/`.

## Perintah

Node 22 (sama dengan CI).

```bash
npm install
npm run dev         # buka path /conway/?demo
npm test            # esbuild + node:test, tests/*.test.ts
npm run typecheck
npm run build
npm run preview
```

Repo tidak menyimpan lockfile. `npm install` membuat `package-lock.json`; jangan ikut di-commit.

Tes browser (sama dengan `.github/workflows/e2e.yml`), dengan preview berjalan di port 4173:

```bash
npm install --no-save playwright@1.48.2
npx playwright install chromium webkit
node e2e/gulir.mjs
```

## Aturan mengubah

- Isi roadmap ada di `src/data/roadmap.ts`. **Jangan mengganti id yang sudah ada**: progres tersimpan per id langkah. Langkah baru memakai id baru.
- Setiap langkah harus punya tepat satu bab dengan blok `intinya` dan `rangkuman`; catatan baru didaftarkan di `src/content/index.ts`.
- `src/vendor/vaul/` adalah salinan Vaul yang dipangkas dengan alasan tertulis di README-nya. Jangan diganti paket npm tanpa membaca alasan itu.
- Nama lama sengaja dipertahankan: paket `waypoint`, tabel `waypoint_progress`, kunci demo `waypoint_demo_progress`.
- `base` Vite adalah `/conway/`.
- Antarmuka, materi, dan komentar berbahasa Indonesia.

## Deploy dan keamanan

Push ke `main` otomatis build dan deploy ke GitHub Pages. Project Supabase dipakai bersama aplikasi lain, jadi `schema.sql` tidak boleh menyentuh tabel lain, dan SQL dijalankan oleh pengguna. Publishable key Supabase boleh ada di kode selama RLS aktif. Jangan pernah memasukkan `service_role`/secret key, kata sandi, atau token.

## Git: commit & push (wajib)

Berlaku untuk semua agent dan semua perubahan, sekecil apa pun.

1. **Sebelum commit & push, tanya dulu** ke pengguna: mau commit & push sendiri, atau agent yang melakukannya? Tunggu jawabannya.
2. Bila pengguna memilih sendiri: jangan jalankan `git commit` atau `git push`. Cukup sebutkan file yang berubah.
3. Bila agent yang melakukannya: **tanya lagi mau diisi apa pesan commit-nya**, lalu pakai pesan itu persis. Jangan mengarang pesan, dan jangan commit sebelum dijawab.
4. Persetujuan hanya berlaku untuk commit & push saat itu. Untuk perubahan berikutnya, tanya lagi.

### Identitas (bila agent yang commit & push)

Author **dan** committer harus `cassieorcasey <sheishirorakki@gmail.com>`. Atur di repo ini (tanpa `--global`):

```bash
git config user.name "cassieorcasey"
git config user.email "sheishirorakki@gmail.com"
git commit -m "<pesan dari pengguna>"
git log -1 --format='%an <%ae> | %cn <%ce>'
```

Variabel lingkungan `GIT_AUTHOR_*` dan `GIT_COMMITTER_*` mengalahkan `git config`. Bila `git log` menampilkan identitas lain, hapus variabel itu, jalankan `git commit --amend --reset-author --no-edit` pada commit yang belum di-push, lalu periksa lagi sebelum push.

### Verifikasi lewat API GitHub (wajib, setelah push)

Jalankan untuk setiap commit yang baru di-push (ganti `HEAD` dengan SHA lain bila lebih dari satu):

```bash
gh api "repos/cassieorcasey/conway/commits/$(git rev-parse HEAD)" --jq '[.author.login, .committer.login, .commit.author.email, .commit.committer.email]'
```

Hasil yang benar:

```json
["cassieorcasey","cassieorcasey","sheishirorakki@gmail.com","sheishirorakki@gmail.com"]
```

`author.login` harus `cassieorcasey` (id akun 217584528). Tanpa `gh`, pakai `GET https://api.github.com/repos/cassieorcasey/conway/commits/<sha>` (repo privat perlu autentikasi) atau tool `get_commit` bila tersedia.

Laporkan hasilnya ke pengguna. Bila tidak cocok, atau API tidak bisa diakses, katakan apa adanya dan jangan menyebutnya terverifikasi. Jangan rewrite history atau force push tanpa izin.

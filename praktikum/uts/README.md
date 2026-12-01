# Tugas UTS DevSecOps: Axon Sales Dashboard

Proyek UTS mata kuliah DevSecOps dikerjakan berkelompok (Kelompok 2) di organisasi GitHub [kel-2-wdevsecops](https://github.com/kel-2-wdevsecops). Proyeknya adalah dashboard penjualan publik dan hanya-baca untuk Axon, retailer miniatur mobil klasik, dengan data dari database MySQL `classicmodels`.

Kode sumber tetap berada di repo kelompok. Folder ini memuatnya sebagai **git submodule**, yaitu penunjuk ke commit tertentu di repo asli, bukan salinan kode.

| Folder | Repo asli | Isi | Stack |
|---|---|---|---|
| [`axon-sales-frontend`](https://github.com/kel-2-wdevsecops/axon-sales-frontend) | `kel-2-wdevsecops/axon-sales-frontend` | Dashboard web, nginx dengan header keamanan, pipeline CI/CD | React 19, TypeScript, Vite, Tailwind |
| [`axon-sales-backend`](https://github.com/kel-2-wdevsecops/axon-sales-backend) | `kel-2-wdevsecops/axon-sales-backend` | API publik hanya-baca, user database berhak `SELECT` saja | Node.js 24, Express 5, Prisma 7, Zod |

## Mengambil isi submodule

Clone biasa hanya membuat folder submodule kosong. Untuk ikut mengambil isinya:

```bash
git clone --recurse-submodules https://github.com/SyikhaSonOfAdin/D4-RPL-LJ-DevSecOps.git
# atau, bila repo sudah terlanjur di-clone:
git submodule update --init --recursive
```

## Memperbarui ke commit terbaru repo kelompok

```bash
git submodule update --remote praktikum/uts/axon-sales-frontend praktikum/uts/axon-sales-backend
git add praktikum/uts
git commit -m "Perbarui submodule UTS"
```

# Genetic Algorithm - Knapsack Problem

Implementasi Algoritma Genetika untuk menyelesaikan **Knapsack Problem** menggunakan Python.

## Struktur File

| File | Deskripsi |
|------|-----------|
| `main.py` | Entry point utama, menjalankan GA dan menampilkan grafik |
| `InisiasiPopulasi.py` | Inisialisasi populasi awal secara acak |
| `EvaluasiFitness.py` | Evaluasi nilai fitness tiap kromosom |
| `selection.py` | Seleksi orang tua (Roulette Wheel & Tournament) |
| `crossover.py` | Operasi crossover (One-Point, Two-Point, Uniform) |
| `mutation.py` | Operasi mutasi (Swap, Inversion, Uniform) |

## Cara Menjalankan

```bash
pip install matplotlib numpy
python main.py
```

## Parameter GA (di `main.py`)

```python
run_ga(
    jumlah_generasi=50,
    jumlah_populasi=20,
    prob_crossover=0.5,
    prob_mutasi=0.1,
    kapasitas_tas=50,
)
```

## Output

- Grafik perkembangan fitness (terbaik, terburuk, rata-rata) per generasi
- Daftar barang terpilih beserta total nilai dan bobot

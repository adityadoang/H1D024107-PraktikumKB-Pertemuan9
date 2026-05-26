# Algoritma Genetika untuk Penyelesaian Knapsack Problem

Proyek ini mengimplementasikan Algoritma Genetika (Genetic Algorithm / GA) dalam bahasa pemrograman Python untuk menyelesaikan permasalahan *Knapsack Problem* (Permasalahan Ransel). 

Tujuannya adalah memaksimalkan total harga dari barang-barang yang dimasukkan ke dalam tas, tanpa melebihi kapasitas maksimal tas tersebut.

## Struktur File
Proyek ini dibuat secara modular yang terdiri dari file-file berikut:
1. `inisiasipopulasi.py`: Inisialisasi populasi kromosom awal.
2. `EvaluasiFitness.py`: Perhitungan nilai kebugaran (fitness) dari setiap kromosom.
3. `selection.py`: Fungsi seleksi orang tua (parent) untuk generasi selanjutnya.
4. `crossover.py`: Fungsi persilangan gen (crossover).
5. `mutation.py`: Fungsi mutasi gen.
6. `main.py`: Eksekusi utama yang menggabungkan seluruh fungsi di atas.
7. `GeneticAlgorithm.ipynb`: Versi gabungan (Jupyter Notebook) dari seluruh file-file tersebut.

---

## Penjelasan Kode Secara Detail (Baris per Baris / Blok)

### 1. `inisiasipopulasi.py`
Bertugas membuat populasi awal berisi kromosom-kromosom (kandidat solusi).
```python
import random # Mengimpor modul random untuk pengacakan nilai

def inisialisasi_populasi(jumlah_populasi, jumlah_gen):
    populasi = [] # Menyiapkan list kosong untuk menampung seluruh kromosom
    for i in range(jumlah_populasi): # Melakukan perulangan sebanyak ukuran populasi yang diinginkan
        # Membuat satu kromosom: array berisi gen 0 atau 1 secara acak, sebanyak jumlah gen (jumlah barang)
        kromosom = [random.randint(0, 1) for _ in range(jumlah_gen)]
        populasi.append(kromosom) # Memasukkan kromosom ke dalam list populasi
    return populasi # Mengembalikan list populasi awal
```
> **Penjelasan**: Gen `1` berarti barang diambil, dan `0` berarti barang tidak diambil.

### 2. `EvaluasiFitness.py`
Bertugas mengevaluasi seberapa baik suatu kromosom menyelesaikan masalah.
```python
def hitung_fitness(kromosom, barang, kapasitas_tas):
    total_harga = 0 # Inisialisasi total harga (value) awal = 0
    total_bobot = 0 # Inisialisasi total bobot (weight) awal = 0
    
    for i in range(len(kromosom)): # Looping pada setiap gen di kromosom
        if kromosom[i] == 1: # Jika gen = 1 (barang dipilih)
            total_harga += barang[i][1] # Tambahkan nilai/harga barang ke total harga
            total_bobot += barang[i][2] # Tambahkan bobot barang ke total bobot
            
    if total_bobot > kapasitas_tas:
        return 0  # Jika total bobot melebihi kapasitas tas, berikan penalti dengan nilai fitness = 0
    else:
        return total_harga # Jika masih muat, nilai fitness adalah total harga barang
```

### 3. `selection.py`
Bertugas menyeleksi kromosom yang akan menjadi indukan (parent). Ada 2 metode yang disediakan:

#### a. Roulette Wheel Selection
Pemilihan berdasarkan probabilitas proporsional terhadap nilai fitness. Kromosom dengan fitness besar memiliki 'potongan kue' peluang yang lebih besar.
```python
import random

def roulette_wheel_selection(populasi, fitness_populasi):
    total_fitness = sum(fitness_populasi) # Menghitung total semua nilai fitness di populasi
    if total_fitness == 0: # Jika semua fitness = 0 (semua bobot lebih), pilih parent secara acak
        idx = random.randrange(len(populasi))
        return populasi[idx], idx
        
    # Menghitung probabilitas setiap kromosom (fitness individu / total fitness)
    probabilitas = [fitness / total_fitness for fitness in fitness_populasi]
    
    kumulatif_prob = [] # List untuk probabilitas kumulatif
    kumulatif = 0
    for p in probabilitas: # Membuat rentang angka kumulatif dari 0 sampai 1
        kumulatif += p
        kumulatif_prob.append(kumulatif)
        
    r = random.random() # Membangkitkan angka acak antara 0.0 dan 1.0
    for i, kum_prob in enumerate(kumulatif_prob):
        if r <= kum_prob: # Jika nilai r jatuh pada rentang kumulatif kromosom ke-i
            return populasi[i], i # Kembalikan kromosom tersebut dan indeksnya
    return populasi[-1], len(populasi)-1 # Fallback, kembalikan yang terakhir
```

#### b. Tournament Selection
Pemilihan indukan dengan cara 'bertarung' sejumlah $k$ kandidat secara acak, yang paling bagus fitness-nya yang menang.
```python
def tournament_selection(populasi, fitness_populasi, k=3):
    if len(populasi) < k: # Memastikan nilai k tidak lebih besar dari ukuran populasi
        k = len(populasi)
    peserta_indices = random.sample(range(len(populasi)), k) # Memilih k buah indeks acak sebagai peserta
    # Mengumpulkan populasi peserta beserta nilai fitness-nya
    peserta = [(populasi[i], fitness_populasi[i], i) for i in peserta_indices]
    peserta.sort(key=lambda x: x[1], reverse=True) # Mengurutkan peserta dari fitness tertinggi ke terendah
    return peserta[0][0], peserta[0][2] # Mengembalikan peserta terbaik beserta indeksnya
```

### 4. `crossover.py`
Proses persilangan antara 2 induk (parent) menghasilkan 2 keturunan (anak). Ada 3 jenis metode yang disediakan:

#### a. One Point Crossover
```python
def one_point_crossover(parent1, parent2):
    titik_potong = random.randint(1, len(parent1)-1) # Memilih 1 titik potong acak
    # Anak 1: Kombinasi Parent1 (kiri) & Parent2 (kanan)
    anak1 = parent1[:titik_potong] + parent2[titik_potong:]
    # Anak 2: Kombinasi Parent2 (kiri) & Parent1 (kanan)
    anak2 = parent2[:titik_potong] + parent1[titik_potong:]
    return anak1, anak2
```

#### b. Two Point Crossover
```python
def two_point_crossover(parent1, parent2):
    titik1 = random.randint(1, len(parent1)-2) # Menentukan titik potong pertama
    titik2 = random.randint(titik1+1, len(parent1)-1) # Menentukan titik potong kedua
    
    # Menyilangkan kromosom di antara 2 titik tersebut
    anak1 = parent1[:titik1] + parent2[titik1:titik2] + parent1[titik2:]
    anak2 = parent2[:titik1] + parent1[titik1:titik2] + parent2[titik2:]
    return anak1, anak2
```

#### c. Uniform Crossover
```python
def uniform_crossover(parent1, parent2):
    # Membuat 'mask' / topeng (0 atau 1) sepanjang kromosom
    mask = [random.randint(0, 1) for _ in range(len(parent1))]
    anak1, anak2 = [], []
    for i in range(len(parent1)):
        if mask[i] == 0: # Jika 0, gen tidak disilangkan (diturunkan ke anak masing-masing)
            anak1.append(parent1[i])
            anak2.append(parent2[i])
        else: # Jika 1, gen saling disilang antar parent
            anak1.append(parent2[i])
            anak2.append(parent1[i])
    return anak1, anak2
```

### 5. `mutation.py`
Berfungsi untuk memutasi gen pada kromosom agar terjadi variasi dan mencegah *Local Optima*. Terdapat 3 fungsi mutasi:

#### a. Swap Mutation
```python
def swap_mutation(kromosom):
    kromosom = list(kromosom) 
    posisi1, posisi2 = random.sample(range(len(kromosom)), 2) # Mengambil 2 indeks gen acak
    # Menukar posisi (swap) kedua gen tersebut
    kromosom[posisi1], kromosom[posisi2] = kromosom[posisi2], kromosom[posisi1]
    return kromosom
```

#### b. Inversion Mutation
```python
def inversion_mutation(kromosom):
    posisi1 = random.randint(0, len(kromosom) - 2) # Titik rentang awal
    posisi2 = random.randint(posisi1 + 1, len(kromosom) - 1) # Titik rentang akhir
    # Membalikkan urutan (reverse) array gen di antara kedua titik tersebut
    kromosom[posisi1:posisi2] = list(reversed(kromosom[posisi1:posisi2]))
    return kromosom
```

#### c. Uniform Mutation
```python
def uniform_mutation(kromosom, mutation_rate=0.1):
    kromosom = list(kromosom)
    for i in range(len(kromosom)): # Mengecek satu per satu gen pada kromosom
        if random.random() < mutation_rate: # Probabilitas kecil terjadi mutasi (sesuai mutation_rate)
            kromosom[i] = 1 - kromosom[i] # Membalik nilai gen (bit-flip): 0 jadi 1, atau 1 jadi 0
    return kromosom
```

### 6. `main.py`
Ini adalah eksekutor algoritma dari inisialisasi awal sampai generasi akhir, yang disertai dengan proses visualisasi hasil.

```python
# Import modul
import random
import matplotlib.pyplot as plt
import numpy as np
from inisiasipopulasi import inisialisasi_populasi
from EvaluasiFitness import hitung_fitness
from selection import roulette_wheel_selection
from crossover import one_point_crossover
from mutation import swap_mutation

# Daftar barang yang direpresentasikan dengan Tuple (Nama, Harga, Bobot)
barang = [
    ("Barang1", 60, 10), ("Barang2", 100, 20), ("Barang3", 120, 30),
    ("Barang4", 90, 25), ("Barang5", 69, 11), ("Barang6", 70, 9),
    ("Barang7", 80, 15), ("Barang8", 90, 10), ("Barang9", 25, 3)
]

def run_ga(jumlah_generasi, jumlah_populasi, prob_crossover, prob_mutasi, kapasitas_tas):
    jumlah_gen = len(barang) # Jumlah gen diukur dari jumlah elemen barang yang ada
    # Tahap 1: Membangkitkan populasi awal
    populasi = inisialisasi_populasi(jumlah_populasi, jumlah_gen)
    
    # Menyiapkan list untuk menyimpan rekam jejak history fitness buat di plot ke dalam grafik
    best_fitness_list, worst_fitness_list, avg_fitness_list, all_fitness = [], [], [], []
    best_individu = None # Variabel penyimpan solusi kromosom terbaik yang ditemukan
    best_fitness_overall = 0
    
    # Mulai proses iterasi dari generasi ke generasi
    for generasi in range(jumlah_generasi):
        # Tahap 2: Evaluasi (Menghitung fitness semua kromosom dalam populasi)
        fitness_populasi = [hitung_fitness(ind, barang, kapasitas_tas) for ind in populasi]
        
        # Menyimpan statistik metrik pada generasi saat ini
        best_fitness = max(fitness_populasi)
        worst_fitness = min(fitness_populasi)
        avg_fitness = sum(fitness_populasi) / len(fitness_populasi)
        
        best_fitness_list.append(best_fitness)
        worst_fitness_list.append(worst_fitness)
        avg_fitness_list.append(avg_fitness)
        all_fitness.append(fitness_populasi.copy())
        
        # Mengecek apakah individu terbaik saat ini melebihi the best individu sepanjang masa
        if best_fitness > best_fitness_overall:
            best_fitness_overall = best_fitness
            index_best = fitness_populasi.index(best_fitness)
            best_individu = populasi[index_best] # Menyimpan solusi kromosom paling optimal
            
        new_populasi = []
        
        # Tahap Evolusi untuk mengisi next-gen populasi 
        while len(new_populasi) < jumlah_populasi:
            # Tahap 3: Seleksi 2 Indukan / Parent
            parent1, idx1 = roulette_wheel_selection(populasi, fitness_populasi)
            available_indices = [i for i in range(len(populasi)) if i != idx1]
            if not available_indices: # Jika sisa 1 individu, maka parent 2 sama dengan parent 1
                parent2 = parent1
            else: # Memilih Parent 2 dari sisa populasi agar tidak sama dengan parent 1 
                parent2, _ = roulette_wheel_selection([populasi[i] for i in available_indices], [fitness_populasi[i] for i in available_indices])
            
            # Tahap 4: Crossover (Persilangan)
            if random.random() < prob_crossover: # Dilakukan persilangan apabila nilai probabilitas memenuhi syarat
                anak1, anak2 = one_point_crossover(parent1, parent2)
            else: # Jika tidak memenuhi syarat probabilitas, anak identik dengan parent-nya
                anak1, anak2 = parent1[:], parent2[:]
                
            # Tahap 5: Mutasi
            if random.random() < prob_mutasi: # Dicek probabilitas satu per satu untuk setiap anak
                anak1 = swap_mutation(anak1)
            if random.random() < prob_mutasi:
                anak2 = swap_mutation(anak2)
                
            # Memasukkan keturunan ini ke list populasi generasi selanjutnya
            new_populasi.extend([anak1, anak2])
            
        # Limitasi jumlah populasi (memotong sisa anak jika jumlah iterasi genap menambah berlebih)
        populasi = new_populasi[:jumlah_populasi]

    # == TAHAP 6: VISUALISASI dan OUTPUT HASIL ==================
    plt.figure(figsize=(12, 7)) # Membuat figure matplotlob (lebar 12, tinggi 7)
    for i in range(jumlah_generasi): # Menampilkan sebaran seluruh kromosom pada latar belakang (Scatter plot)
        x = [i+1]*len(all_fitness[i])
        y = all_fitness[i]
        plt.scatter(x, y, color='gray', alpha=0.1)
        
    # Menggambar garis nilai Maksimum, Minimum, dan Rata-Rata Fitness selama generasi berlangsung
    plt.plot(range(1, jumlah_generasi+1), best_fitness_list, color='blue', label='Fitness Tertinggi')
    plt.plot(range(1, jumlah_generasi+1), worst_fitness_list, color='yellow', label='Fitness Terendah')
    plt.plot(range(1, jumlah_generasi+1), avg_fitness_list, color='red', label='Fitness Rata-rata')
    
    # Formatting visual Grafik
    plt.title('Perkembangan Nilai Fitness')
    plt.xlabel('Generasi')
    plt.ylabel('Nilai Fitness')
    plt.legend()
    plt.grid(True)
    plt.show() # Tampilkan Grafik ke Layar

    # Konversi hasil Kromosom Terbaik yang berbentuk biner menjadi List Objek Barang
    selected_items = [barang[i][0] for i in range(len(best_individu)) if best_individu[i] == 1]
    selected_value = hitung_fitness(best_individu, barang, kapasitas_tas) # Nilai total tas
    selected_weight = sum([barang[i][2] for i in range(len(best_individu)) if best_individu[i] == 1]) # Bobot total tas

    # Menuliskan luaran solusi optimal di terminal console
    print(f"Nilai Fitness Terbaik: {selected_value}")
    print(f"Total Bobot: {selected_weight}")
    print("Barang Terpilih:")
    for item in selected_items:
        print(f"- {item}")

# Pemicu agar run_ga langsung berjalan ketika file Python dieksekusi secara langsung
if __name__ == "__main__":
    run_ga(
        jumlah_generasi=50,   # Mengatur lama generasi GA berjalan
        jumlah_populasi=20,   # Ukuran populasi tiap generasi
        prob_crossover=0.5,   # Persentase (Peluang) 50% terjadinya persilangan gen 
        prob_mutasi=0.1,      # Peluang terjadinya mutasi sebesar 10%
        kapasitas_tas=50      # Target Kapasitas maksimal ransel / knapsack
    )
```

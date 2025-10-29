# uts-algoritma
#program codingan permainan tic tac toe

import random

# Warna terminal (ANSI)
WARNA_X = "\033[91m"   # Merah
WARNA_O = "\033[94m"   # Biru
RESET_WARNA = "\033[0m"

# Fungsi tampilkan papan
def tampilkan_papan(papan):

    for i in range(3):
        baris = []
        for j in range(3):
            isi = papan[i*3+j] if papan[i*3+j] != '' else str(i*3+j+1)
            if isi == 'X':
                isi = f"{WARNA_X}X{RESET_WARNA}"
            elif isi == 'O':
                isi = f"{WARNA_O}O{RESET_WARNA}"
            baris.append(f" {isi} ")
        print("|".join(baris))
        if i < 2:
            print("---+---+---")
    print()

# Cek pemenang
def cek_pemenang(papan, pemain):
    kombinasi = [
        (0, 1, 2),
        (3, 4, 5),
        (6, 7, 8),
        (0, 3, 6),
        (1, 4, 7),
        (2, 5, 8),
        (0, 4, 8),
        (2, 4, 6)
    ]
    for a, b, c in kombinasi:
        if papan[a] == papan[b] == papan[c] == pemain:
            return True
    return False

# AI memilih posisi acak
def posisi_ai(papan):
    return random.choice([i for i, x in enumerate(papan) if x == ''])

# Mode 2 pemain
def mainkan_2_player():
    papan = ['' for _ in range(9)]
    pemain = 'X'

    for giliran in range(9):
        tampilkan_papan(papan)
        posisi = int(input(f"Giliran Pemain {pemain} (1-9): ")) - 1

        if posisi < 0 or posisi > 8:
            print("Posisi tidak valid.")
            continue

        if papan[posisi] == '':
            papan[posisi] = pemain
            if cek_pemenang(papan, pemain):
                tampilkan_papan(papan)
                print(f"Pemain {pemain} MENANG! \n")
                return
            pemain = 'O' if pemain == 'X' else 'X'
        else:
            print("Posisi sudah diisi. Coba lagi.")

    tampilkan_papan(papan)
    print("Permainan berakhir seri!\n")

# Mode 1 pemain (vs AI)
def mainkan_vs_ai():
    papan = ['' for _ in range(9)]
    pemain = 'X'

    for giliran in range(9):
        tampilkan_papan(papan)

        if pemain == 'X':
            posisi = int(input(f"Giliran Pemain {pemain} (1-9): ")) - 1
        else:
            print("AI sedang berpikir...")
            posisi = posisi_ai(papan)

        if posisi < 0 or posisi > 8:
            print("Posisi tidak valid.")
            continue

        if papan[posisi] == '':
            papan[posisi] = pemain
            if cek_pemenang(papan, pemain):
                tampilkan_papan(papan)
                if pemain == 'X':
                    print("Kamu MENANG! \n")
                else:
                    print("AI MENANG \n")
                return
            pemain = 'O' if pemain == 'X' else 'X'
        else:
            print("Posisi sudah diisi. Coba lagi.")

    tampilkan_papan(papan)
    print("Permainan berakhir seri!\n")

# Menu utama (loop terus)
def menu_utama():
    while True:
        print("1. Main 1 Player (VS AI)")
        print("2. Main 2 Player")
        print("3. Keluar")

        pilihan = input("Pilih mode (1/2/3): ")

        if pilihan == '1':
            mainkan_vs_ai()
        elif pilihan == '2':
            mainkan_2_player()
        elif pilihan == '3':
            print("Terima kasih sudah bermain!")
            break
        else:
            print("Pilihan tidak valid. Coba lagi.\n")

# Jalankan program
menu_utama()

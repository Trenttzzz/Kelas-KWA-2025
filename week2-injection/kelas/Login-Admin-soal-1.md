# Login Admin
- Kelas: KWA
- Tanggal: 04/09/2025
- Nama Mahasiswa: Azza Farichi Tjahjono
- NRP: 5027231071

## Langkah-langkah

1. Pertama kali masuk, saya coba untuk locate leaderboard nya dengan locate ke url: `localhost:3000/#/score-board`, lalu muncul seperti ini:

    ![Tampilan Scoreboard](./img/chall1-scoreboard.png)

2. Kemudian menemukan chall pertama yaitu `Login Admin`. Disitu saya langsung coba ke bagian `login` kemudian mencoba beberapa payload sql injection berikut:
  - `' ` -> ini tidak berhasil
  - `' OR true` -> ini tidak berhasil juga
  - `' OR true --` -> ini berhasil login ke admin account

    ![Login Page n Payload](./img/chall1-login.png)

3. Ini adalah dashboard dari user Admin

    ![Dashboard Admin](./img/chall1-last.png)
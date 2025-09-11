# Forged Feedback
- Kelas: KWA
- Tanggal: 11/09/2025
- Nama Mahasiswa: Azza Farichi Tjahjono
- NRP: 5027231071

## Langkah-langkah

1. Pertama saya raya challenge ini mirip dengan `forged review` akan tetapi ada tahap tambahan seperti captcha. seperti yang bisa dilihat di payload saat kita review ini

    ![langkah pertama](https://github.com/user-attachments/assets/af5c1230-285e-4650-946f-f4a413895650)

2. Karena butuh captcha jadi saya coba request captcha yang terbaru di dengan cara `GET` kedalam `http://localhost:3000/rest/captcha/`, hasilnya adalah `36`

    ![langkah 2](https://github.com/user-attachments/assets/8e0a0cba-ed60-4164-8c9f-e44cb9024f7b)

3. setelah dapat saya bisa edit payload untuk feedbacknya dengan mengganti userID dan captcha nya 
    ```json
    {"UserId":2,"captchaId":0,"captcha":"36","comment":"aku benci banget sama jim eh aku jim (***der@juice-sh.op)","rating":1}
    ```

    ![success](https://github.com/user-attachments/assets/8aba9d6d-b7aa-48af-a060-e948e343caa5)

# Tayyor ovozlar kutubxonasi (`voices/`)

Telegram kanalda (`@alijonov_aex`) foydalanuvchilar so'ragan yangi ism yoki ibora ovozlarini **ilovani yangilamasdan turib** qo'shish tartibi:

1. Tayyor `.mp3` faylni shu `voices/` papkasiga yuklang (masalan: `voices/asadbek.mp3`).
2. `config.json` faylidagi `"readyVoices"` ro'yxatiga quyidagi blokni qo'shing:

```json
{
  "id": "asadbek_01",
  "name": "Asadbek qo'ng'iroq qilyapti",
  "category": "Ismlar",
  "subtitle": "Maxsus studiya ovozi",
  "audioUrl": "https://raw.githubusercontent.com/alijonovdevlopers/gapiruvchi-brat-config/main/voices/asadbek.mp3",
  "isVip": false
}
```

3. Saqlang (Commit). Ilova ochilishi bilan barcha foydalanuvchilarda **«Tayyor ovozlar»** bo'limida yangi ovoz darhol paydo bo'ladi!

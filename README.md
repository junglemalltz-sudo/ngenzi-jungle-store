# NGENZI JUNGLE STORE: server + PostgreSQL

Hii ni source code ya tovuti yenye backend na database ya pamoja. **Haijawa live mpaka uihost.**

## Kuanzisha
1. Pata hosting ya Node.js 20+ na PostgreSQL, pamoja na HTTPS/domain.
2. Tengeneza database PostgreSQL na connection string yake.
3. Nakili `.env.example` kuwa `.env`; weka DATABASE_URL, SESSION_SECRET (random chars 32+), ADMIN_EMAIL, ADMIN_PASSWORD (12+), WHATSAPP_NUMBER. Usipandishe `.env` kwenye Git.
4. Endesha `npm install` kisha `npm start`. Server huunda tables na admin wakati wa kuanza.
5. Fungua URL ya hosting (local: http://localhost:3000). Ingia kwa ADMIN_EMAIL na ADMIN_PASSWORD.
6. Admin anaweza kuongeza bidhaa, URL za picha za HTTPS, na kubadilisha status ya oda.

## Tahadhari kabla ya uzinduzi
- Badilisha bidhaa na bei za mfano, hakiki namba ya WhatsApp na maelezo ya malipo na usafirishaji.
- Hakuna integration ya kuthibitisha malipo. Admin hubadilisha status baada ya uthibitisho wa malipo kwa njia tofauti.
- Hakuna SMS/email verification, password reset, stock management, shipping calculator, backups automatic, wala notification ya oda mpya kwa admin. WhatsApp lazima mteja abonyeze Send; oda yenyewe huhifadhiwa kwenye database hata bila WhatsApp.
- Tumia HTTPS, backup za PostgreSQL, huduma ya email, monitoring, na sera ya faragha kabla ya kuanza kuchukua oda za wateja.
- Session token huhifadhiwa kwenye sessionStorage; kwa uzalishaji wa kiwango kikubwa tumia secure HttpOnly cookie na CSRF protection.
- Picha hutumika kwa HTTPS URL; upload ya picha kwenye seva haijajengwa.
- Admin password kutoka `.env` hutumika kutengeneza akaunti mara ya kwanza pekee; kubadili `.env` baadaye hakubadili password iliyopo.

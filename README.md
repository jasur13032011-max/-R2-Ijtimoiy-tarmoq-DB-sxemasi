[ijtimoiy_tarmoq_er_diagrammasi_va_arxitekturasi.md](https://github.com/user-attachments/files/36862722/ijtimoiy_tarmoq_er_diagrammasi_va_arxitekturasi.md)
# -R2-Ijtimoiy-tarmoq-DB-sxemasi
[Uploading ijtimoiy_tarmoq_db_sxemasi.sql…]()
-- ============================================================================
-- IJTIMOIY TARMOQ MA'LUMOTLAR BAZASI SXEMASI (PostgreSQL)
-- ============================================================================
-- Qamrab olingan konsepsiyalar:
--   * 1:1 munosabat: foydalanuvchilar <-> profillar (PK = FK)
--   * Self-referential N:N: obunalar (obunachi_id / obuna_bolingan_id)
--   * Self-referential 1:N: izohlar (ota_izoh_id -> izohlar.id)
--   * Denormalizatsiya va izchillik: postlar.layklar_soni + TRIGGER
-- ============================================================================

DROP TABLE IF EXISTS obunalar CASCADE;
DROP TABLE IF EXISTS layklar CASCADE;
DROP TABLE IF EXISTS izohlar CASCADE;
DROP TABLE IF EXISTS postlar CASCADE;
DROP TABLE IF EXISTS profillar CASCADE;
DROP TABLE IF EXISTS foydalanuvchilar CASCADE;

-- 1. FOYDALANUVCHILAR JADVALI
CREATE TABLE foydalanuvchilar (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username        VARCHAR(30) NOT NULL UNIQUE
                    -- Faqat kichik lotin harflari, raqamlar va pastki chiziq (3-30 belgi)
                    CONSTRAINT chk_username_format CHECK (username ~ '^[a-z0-9_]{3,30}$'),
    email           VARCHAR(150) NOT NULL UNIQUE,
    yaratilgan_vaqt TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. PROFILLAR JADVALI (1:1 -> foydalanuvchilar)
CREATE TABLE profillar (
    foydalanuvchi_id BIGINT PRIMARY KEY
                     -- ON DELETE CASCADE: Foydalanuvchi akkaunti o'chirilsa, unga tegishli
                     -- shaxsiy profil ham yetim qolmasligi uchun avtomatik o'chiriladi.
                     REFERENCES foydalanuvchilar(id) ON DELETE CASCADE,
    toliq_ism        VARCHAR(120) NOT NULL,
    bio              TEXT,
    avatar_url       VARCHAR(255),
    shahar           VARCHAR(80)
);

-- 3. POSTLAR JADVALI (1:N -> foydalanuvchilar)
CREATE TABLE postlar (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    muallif_id      BIGINT NOT NULL
                    -- ON DELETE CASCADE: Muallif akkauntini o'chirganda uning barcha
                    -- postlari ham birga o'chiriladi (muallifsiz post tizimda qolmaydi).
                    REFERENCES foydalanuvchilar(id) ON DELETE CASCADE,
    matn            TEXT NOT NULL CHECK (char_length(trim(matn)) > 0),
    media_url       VARCHAR(255),
    layklar_soni    BIGINT NOT NULL DEFAULT 0 CHECK (layklar_soni >= 0),
    yaratilgan_vaqt TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 4. IZOHLAR JADVALI (1:N -> postlar, 1:N -> foydalanuvchilar, Self-referential 1:N -> izohlar)
CREATE TABLE izohlar (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    post_id         BIGINT NOT NULL
                    -- ON DELETE CASCADE: Post o'chirilganda unga yozilgan barcha
                    -- izohlar daraxti ham avtomatik o'chiriladi.
                    REFERENCES postlar(id) ON DELETE CASCADE,
    muallif_id      BIGINT NOT NULL
                    -- ON DELETE CASCADE: Foydalanuvchi o'chirilganda uning yozgan
                    -- izohlari ham o'chiriladi (yoki anonymize qilinadigan tizimda SET NULL).
                    REFERENCES foydalanuvchilar(id) ON DELETE CASCADE,
    ota_izoh_id     BIGINT NULL
                    -- ON DELETE CASCADE: Ota izoh o'chirilganda unga yozilgan
                    -- barcha javob (reply) izohlar ham zanjir bo'ylab o'chiriladi.
                    REFERENCES izohlar(id) ON DELETE CASCADE,
    matn            TEXT NOT NULL CHECK (char_length(trim(matn)) > 0),
    yaratilgan_vaqt TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 5. LAYKLAR JADVALI (N:N junction: foydalanuvchilar <-> postlar)
CREATE TABLE layklar (
    foydalanuvchi_id BIGINT NOT NULL
                     -- ON DELETE CASCADE: Foydalanuvchi o'chirilganda uning bosgan
                     -- layklari o'chadi (trigger postlar.layklar_soni ni kamaytiradi).
                     REFERENCES foydalanuvchilar(id) ON DELETE CASCADE,
    post_id          BIGINT NOT NULL
                     -- ON DELETE CASCADE: Post o'chirilganda unga bosilgan layklar ham o'chadi.
                     REFERENCES postlar(id) ON DELETE CASCADE,
    yaratilgan_vaqt  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (foydalanuvchi_id, post_id)
);

-- 6. OBUNALAR JADVALI (Self-referential N:N: foydalanuvchilar <-> foydalanuvchilar)
CREATE TABLE obunalar (
    obunachi_id         BIGINT NOT NULL
                        -- ON DELETE CASCADE: Obunachi akkaunti o'chirilsa, uning obunalari o'chadi.
                        REFERENCES foydalanuvchilar(id) ON DELETE CASCADE,
    obuna_bolingan_id   BIGINT NOT NULL
                        -- ON DELETE CASCADE: Obuna bo'lingan foydalanuvchi o'chirilsa, bog'lanish o'chadi.
                        REFERENCES foydalanuvchilar(id) ON DELETE CASCADE,
    yaratilgan_vaqt     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (obunachi_id, obuna_bolingan_id),
    CONSTRAINT chk_oziga_obuna_taqiqlangan CHECK (obunachi_id <> obuna_bolingan_id)
);

-- ============================================================================
-- INDEKSLAR (Barcha FK ustunlari va asosiy lenta/hisobot so'rovlari uchun)
-- ============================================================================
-- Postlar va lenta (feed) uchun kompozit indeks (muallif + vaqt bo'yicha saralash)
CREATE INDEX idx_postlar_muallif_vaqt ON postlar (muallif_id, yaratilgan_vaqt DESC);
CREATE INDEX idx_postlar_layklar_soni ON postlar (layklar_soni DESC);

-- Izohlar FK va daraxt (thread) indekslari
CREATE INDEX idx_izohlar_post_id ON izohlar (post_id, yaratilgan_vaqt ASC);
CREATE INDEX idx_izohlar_muallif_id ON izohlar (muallif_id);
CREATE INDEX idx_izohlar_ota_izoh_id ON izohlar (ota_izoh_id);

-- Layklar FK indekslari (PK da foydalanuvchi_id birinchi, post_id uchun alohida indeks)
CREATE INDEX idx_layklar_post_id ON layklar (post_id);

-- Obunalar FK indekslari (PK da obunachi_id birinchi, obuna_bolingan_id uchun alohida indeks)
CREATE INDEX idx_obunalar_obuna_bolingan_id ON obunalar (obuna_bolingan_id);

-- ============================================================================
-- TRIGGER: postlar.layklar_soni keshini layklar jadvali bilan izchil saqlash
-- ============================================================================
CREATE OR REPLACE FUNCTION fn_yangila_post_layklar_soni()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        UPDATE postlar
        SET layklar_soni = layklar_soni + 1
        WHERE id = NEW.post_id;
        RETURN NEW;
    ELSIF TG_OP = 'DELETE' THEN
        UPDATE postlar
        SET layklar_soni = GREATEST(layklar_soni - 1, 0)
        WHERE id = OLD.post_id;
        RETURN OLD;
    END IF;
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_layklar_soni_sync
AFTER INSERT OR DELETE ON layklar
FOR EACH ROW
EXECUTE FUNCTION fn_yangila_post_layklar_soni();

-- ============================================================================
-- TEST MA'LUMOTLAR:
-- 7 foydalanuvchi, 16 post, 22 izoh (3 daraja chuqurlik), 34 layk, 17 obuna
-- ============================================================================

-- 7 ta foydalanuvchi (7-foydalanuvchi 'yangi_mehmon' ga hech kim obuna bo'lmagan)
INSERT INTO foydalanuvchilar (username, email, yaratilgan_vaqt) VALUES
('aziza_dev',     'aziza@tarmoq.uz',   NOW() - INTERVAL '60 days'),
('bekzod_ai',     'bekzod@tarmoq.uz',  NOW() - INTERVAL '55 days'),
('madina_ux',     'madina@tarmoq.uz',  NOW() - INTERVAL '50 days'),
('sardor_sql',    'sardor@tarmoq.uz',  NOW() - INTERVAL '45 days'),
('nilufar_art',   'nilufar@tarmoq.uz', NOW() - INTERVAL '40 days'),
('jasur_cloud',   'jasur@tarmoq.uz',   NOW() - INTERVAL '30 days'),
('yangi_mehmon',  'mehmon@tarmoq.uz',  NOW() - INTERVAL '2 days');

-- 6 ta profil (7-foydalanuvchi profilsiz — ixtiyoriy 1:1 ni ko'rsatadi)
INSERT INTO profillar (foydalanuvchi_id, toliq_ism, bio, avatar_url, shahar) VALUES
(1, 'Aziza Karimova',   'Backend muhandis va PostgreSQL ishqibozi', 'https://cdn.tarmoq.uz/a1.jpg', 'Toshkent'),
(2, 'Bekzod Rustamov',  'Sun''iy intellekt va Python tadqiqotchisi', 'https://cdn.tarmoq.uz/a2.jpg', 'Samarqand'),
(3, 'Madina Tosheva',   'Mahsulot dizayneri (UI/UX)',               'https://cdn.tarmoq.uz/a3.jpg', 'Toshkent'),
(4, 'Sardor Aliyev',    'Ma''lumotlar bazasi arxitektori',          'https://cdn.tarmoq.uz/a4.jpg', 'Buxoro'),
(5, 'Nilufar Qodirova', 'Raqamli rassom va fotograf',              'https://cdn.tarmoq.uz/a5.jpg', 'Farg''ona'),
(6, 'Jasur Tursunov',   'DevOps va bulutli infratuzilma',          'https://cdn.tarmoq.uz/a6.jpg', 'Namangan');

-- 16 ta post
INSERT INTO postlar (muallif_id, matn, media_url, yaratilgan_vaqt) VALUES
(1, 'PostgreSQL da indekslarni to''g''ri tanlash so''rovlarni 100 baravar tezlashtiradi!', NULL, NOW() - INTERVAL '15 days'),
(1, 'Bugun yangi REST API loyihamizni ishga tushirdik.', 'https://cdn.tarmoq.uz/p2.png', NOW() - INTERVAL '10 days'),
(1, 'Self-referential jadvallarni loyihalash bo''yicha qisqa qo''llanma.', NULL, NOW() - INTERVAL '3 days'),
(2, 'Katta til modellari uchun vektorli ma''lumotlar bazalari tahlili.', 'https://cdn.tarmoq.uz/p4.png', NOW() - INTERVAL '14 days'),
(2, 'Python asyncio va multithreading farqlari haqida.', NULL, NOW() - INTERVAL '8 days'),
(2, 'Samarqanddan tonggi manzara!', 'https://cdn.tarmoq.uz/p6.jpg', NOW() - INTERVAL '2 days'),
(3, 'Mobil ilovalar uchun qulay navigatsiya qoidalari.', 'https://cdn.tarmoq.uz/p7.png', NOW() - INTERVAL '13 days'),
(3, 'Dizayn tizimida ranglar kontrasti nima uchun muhim?', NULL, NOW() - INTERVAL '7 days'),
(3, 'Yangi portfolio saytim tayyor bo''ldi!', 'https://cdn.tarmoq.uz/p9.png', NOW() - INTERVAL '1 day'),
(4, '3NF va denormalizatsiya o''rtasidagi oltin o''rtalik.', NULL, NOW() - INTERVAL '12 days'),
(4, 'EXPLAIN ANALYZE o''qishni o''rganamiz.', 'https://cdn.tarmoq.uz/p11.png', NOW() - INTERVAL '6 days'),
(4, 'Tranzaksiyalar izolyatsiya darajalari: Read Committed vs Serializable.', NULL, NOW() - INTERVAL '12 hours'),
(5, 'Registon maydonida kuzgi fotosessiya.', 'https://cdn.tarmoq.uz/p13.jpg', NOW() - INTERVAL '11 days'),
(5, 'Minimalistik illyustratsiyalar to''plami.', 'https://cdn.tarmoq.uz/p14.jpg', NOW() - INTERVAL '5 days'),
(6, 'Docker va Kubernetes da zero-downtime deployment.', NULL, NOW() - INTERVAL '9 days'),
(6, 'Linux server xavfsizligi bo''yicha 10 ta asosiy qadam.', NULL, NOW() - INTERVAL '4 hours');

-- 22 ta izoh (kamida 2-3 daraja chuqurlikdagi javoblar bilan)
INSERT INTO izohlar (post_id, muallif_id, ota_izoh_id, matn, yaratilgan_vaqt) VALUES
-- 1-post ostidagi daraxt (3 daraja chuqurlik: 1 -> 2 -> 3)
(1, 2, NULL, 'Juda foydali post! Ayniqsa kompozit indekslar haqida ko''proq yozing.', NOW() - INTERVAL '14 days 20 hours'),
(1, 1, 1,    'Rahmat Bekzod! Keyingi postda B-tree va GIN indekslarni solishtiraman.', NOW() - INTERVAL '14 days 18 hours'),
(1, 4, 2,    'Partial indekslarni ham qo''shib o''tsangiz zo''r bo''lardi.', NOW() - INTERVAL '14 days 15 hours'),
(1, 3, NULL, 'Frontendchi sifatida ham tushunishga oson bo''ldi.', NOW() - INTERVAL '14 days 10 hours'),
-- 4-post ostidagi daraxt
(4, 1, NULL, 'pgvector kengaytmasini sinab ko''rdingizmi?', NOW() - INTERVAL '13 days 22 hours'),
(4, 2, 5,    'Ha, kichik va o''rta loyihalarda juda yaxshi ishlayapti.', NOW() - INTERVAL '13 days 20 hours'),
(4, 6, 6,    'HNSW indeksi bilan tezligi ancha oshadi.', NOW() - INTERVAL '13 days 18 hours'),
-- 7-post ostidagi daraxt
(7, 5, NULL, 'Bosh barmoq zonasi (thumb zone) haqidagi fikrga 100% qo''shilaman.', NOW() - INTERVAL '12 days 20 hours'),
(7, 3, 8,    'To''g''ri, katta ekranli telefonlarda bu juda seziladi.', NOW() - INTERVAL '12 days 19 hours'),
-- 10-post ostidagi daraxt
(10, 1, NULL, 'Trigger orqali kesh saqlash eng sevimli usulim.', NOW() - INTERVAL '11 days 20 hours'),
(10, 4, 10,   'Faqat yuqori yuklamada deadlock bo''lmasligiga e''tibor berish kerak.', NOW() - INTERVAL '11 days 18 hours'),
(10, 6, 11,   'Shuning uchun ba''zan navbat (queue) yoki materialized view ishlatamiz.', NOW() - INTERVAL '11 days 15 hours'),
-- 13-post ostidagi daraxt
(13, 3, NULL, 'Ranglar uyg''unligi ajoyib chiqibdi!', NOW() - INTERVAL '10 days 20 hours'),
(13, 5, 13,   'Katta rahmat Madina!', NOW() - INTERVAL '10 days 18 hours'),
(13, 2, NULL, 'Qaysi obyektivdan foydalandingiz?', NOW() - INTERVAL '10 days 15 hours'),
(13, 5, 15,   '50mm f/1.8 obyektiv bilan olingan.', NOW() - INTERVAL '10 days 12 hours'),
-- 15-post ostidagi daraxt
(15, 1, NULL, 'Rolling update strategiyasi eng ishonchlisi.', NOW() - INTERVAL '8 days 20 hours'),
(15, 6, 17,   'Ha, healthcheck to''g''ri sozlangan bo''lsa uzilish bo''lmaydi.', NOW() - INTERVAL '8 days 18 hours'),
-- 16-post ostidagi izohlar
(16, 4, NULL, 'SSH kalitlar va firewall birinchi o''rinda turishi kerak.', NOW() - INTERVAL '3 hours'),
(16, 2, NULL, 'Fail2ban ni ham ro''yxatga qo''shish mumkin.', NOW() - INTERVAL '2 hours'),
(16, 6, 19,   'Albatta, 1-bandda aynan shuni yozganman.', NOW() - INTERVAL '1 hour'),
(16, 1, 20,   'Fail2ban va UFW kombinatsiyasi juda samarali.', NOW() - INTERVAL '30 minutes');

-- 34 ta layk (har bir INSERT trigger orqali postlar.layklar_soni ni oshiradi)
INSERT INTO layklar (foydalanuvchi_id, post_id) VALUES
-- 1-post: 6 ta layk
(2, 1), (3, 1), (4, 1), (5, 1), (6, 1), (7, 1),
-- 10-post: 5 ta layk
(1, 10), (2, 10), (3, 10), (5, 10), (6, 10),
-- 13-post: 5 ta layk
(1, 13), (2, 13), (3, 13), (4, 13), (6, 13),
-- 4-post: 4 ta layk
(1, 4), (3, 4), (4, 4), (6, 4),
-- 7-post: 4 ta layk
(1, 7), (2, 7), (4, 7), (5, 7),
-- 15-post: 3 ta layk
(1, 15), (2, 15), (4, 15),
-- 16-post: 3 ta layk
(1, 16), (2, 16), (3, 16),
-- 2-post: 2 ta layk
(2, 2), (3, 2),
-- 9-post: 2 ta layk
(1, 9), (5, 9);

-- 17 ta obuna (o'zaro obunalar va bir tomonlama obunalar; 7-userda obunachi yo'q)
INSERT INTO obunalar (obunachi_id, obuna_bolingan_id) VALUES
-- O'zaro obunalar: (1 <-> 2), (1 <-> 4), (3 <-> 5)
(1, 2), (2, 1),
(1, 4), (4, 1),
(3, 5), (5, 3),
-- Boshqa obunalar (1-userda 5 ta, 4-userda 4 ta, 2-userda 3 ta obunachi)
(3, 1), (5, 1), (6, 1), (7, 1),
(2, 4), (3, 4), (6, 4),
(4, 2), (5, 2),
(1, 6),
(7, 3);

-- ============================================================================
-- KESHNI ASL MA'LUMOT BILAN SOLISHTIRUVCHI TEKSHIRUV SO'ROVI
-- ============================================================================
-- Maqsad: postlar.layklar_soni ustuni haqiqiy layklar jadvalidagi qatorlar soniga
-- 100% mos kelishini tekshirish (agar tafovut bo'lmasa, 0 ta qator qaytadi).
SELECT
    p.id AS post_id,
    p.layklar_soni AS keshlangan_soni,
    COUNT(l.foydalanuvchi_id) AS haqiqiy_soni,
    p.layklar_soni - COUNT(l.foydalanuvchi_id) AS tafovut
FROM postlar p
LEFT JOIN layklar l ON l.post_id = p.id
GROUP BY p.id, p.layklar_soni
HAVING p.layklar_soni <> COUNT(l.foydalanuvchi_id);

-- ============================================================================
-- 6 TA HISOBOT SO'ROVLARI
-- ============================================================================

-- HISOBOT 1: Foydalanuvchi lentasi (masalan, foydalanuvchi_id = 1 obuna bo'lgan
-- foydalanuvchilarning postlari yangilik tartibida)
SELECT
    p.id AS post_id,
    f.username AS muallif,
    pr.toliq_ism,
    p.matn,
    p.layklar_soni,
    p.yaratilgan_vaqt
FROM obunalar o
JOIN postlar p ON p.muallif_id = o.obuna_bolingan_id
JOIN foydalanuvchilar f ON f.id = p.muallif_id
LEFT JOIN profillar pr ON pr.foydalanuvchi_id = f.id
WHERE o.obunachi_id = 1
ORDER BY p.yaratilgan_vaqt DESC;

-- HISOBOT 2: O'zaro obunalar (Mutual follows — Self JOIN bilan)
-- Takrorlanmas juftliklar chiqishi uchun o1.obunachi_id < o1.obuna_bolingan_id sharti qo'yilgan
SELECT
    f1.id AS user_1_id,
    f1.username AS user_1,
    f2.id AS user_2_id,
    f2.username AS user_2
FROM obunalar o1
JOIN obunalar o2
    ON o1.obunachi_id = o2.obuna_bolingan_id
   AND o1.obuna_bolingan_id = o2.obunachi_id
JOIN foydalanuvchilar f1 ON f1.id = o1.obunachi_id
JOIN foydalanuvchilar f2 ON f2.id = o1.obuna_bolingan_id
WHERE o1.obunachi_id < o1.obuna_bolingan_id
ORDER BY f1.id, f2.id;

-- HISOBOT 3: TOP-5 eng mashhur post (layklar soni bo'yicha)
SELECT
    p.id AS post_id,
    f.username AS muallif,
    LEFT(p.matn, 60) AS qisqa_matn,
    p.layklar_soni,
    p.yaratilgan_vaqt
FROM postlar p
JOIN foydalanuvchilar f ON f.id = p.muallif_id
ORDER BY p.layklar_soni DESC, p.yaratilgan_vaqt DESC
LIMIT 5;

-- HISOBOT 4: Obunachilari eng ko'p 3 ta foydalanuvchi
SELECT
    f.id AS foydalanuvchi_id,
    f.username,
    pr.toliq_ism,
    COUNT(o.obunachi_id) AS obunachilar_soni
FROM foydalanuvchilar f
JOIN obunalar o ON o.obuna_bolingan_id = f.id
LEFT JOIN profillar pr ON pr.foydalanuvchi_id = f.id
GROUP BY f.id, f.username, pr.toliq_ism
ORDER BY obunachilar_soni DESC, f.username ASC
LIMIT 3;

-- HISOBOT 5: Izohlar va ularning javoblari (Self JOIN bilan, 1 daraja chuqurlik)
SELECT
    ota.post_id,
    ota.id AS ota_izoh_id,
    f_ota.username AS ota_muallif,
    ota.matn AS ota_izoh_matni,
    javob.id AS javob_izoh_id,
    f_javob.username AS javob_muallif,
    javob.matn AS javob_matni
FROM izohlar ota
JOIN foydalanuvchilar f_ota ON f_ota.id = ota.muallif_id
LEFT JOIN izohlar javob ON javob.ota_izoh_id = ota.id
LEFT JOIN foydalanuvchilar f_javob ON f_javob.id = javob.muallif_id
WHERE ota.ota_izoh_id IS NULL
ORDER BY ota.post_id, ota.id, javob.id;

-- HISOBOT 6: Hech kim obuna bo'lmagan foydalanuvchilar
SELECT
    f.id,
    f.username,
    f.email,
    f.yaratilgan_vaqt
FROM foydalanuvchilar f
LEFT JOIN obunalar o ON o.obuna_bolingan_id = f.id
WHERE o.obunachi_id IS NULL
ORDER BY f.id;
[Uploading ijtimoiy_tarmoq_er_diagrammasi_va_arxitekturasi.md…]()
# Ijtimoiy tarmoq ma'lumotlar bazasi ER diagrammasi

Ushbu hujjat Instagram/Twitter tipidagi ijtimoiy tarmoq sxemasining Entity-Relationship (ER) modelini va munosabatlar arxitekturasini aks ettiradi.

## Mermaid ER Diagramma

```mermaid
erDiagram
    foydalanuvchilar {
        bigint id PK
        varchar username UK
        varchar email UK
        timestamptz yaratilgan_vaqt
    }

    profillar {
        bigint foydalanuvchi_id PK, FK
        varchar toliq_ism
        text bio
        varchar avatar_url
        varchar shahar
    }

    postlar {
        bigint id PK
        bigint muallif_id FK
        text matn
        varchar media_url
        bigint layklar_soni
        timestamptz yaratilgan_vaqt
    }

    izohlar {
        bigint id PK
        bigint post_id FK
        bigint muallif_id FK
        bigint ota_izoh_id FK
        text matn
        timestamptz yaratilgan_vaqt
    }

    layklar {
        bigint foydalanuvchi_id PK, FK
        bigint post_id PK, FK
        timestamptz yaratilgan_vaqt
    }

    obunalar {
        bigint obunachi_id PK, FK
        bigint obuna_bolingan_id PK, FK
        timestamptz yaratilgan_vaqt
    }

    foydalanuvchilar ||--o| profillar : "ixtiyoriy profil (1:1)"
    foydalanuvchilar ||--o{ postlar : "joylaydi (1:N)"
    foydalanuvchilar ||--o{ izohlar : "yozadi (1:N)"
    postlar ||--o{ izohlar : "izohlanadi (1:N)"
    izohlar ||--o{ izohlar : "javob izoh (self 1:N)"
    foydalanuvchilar ||--o{ layklar : "layk bosadi (1:N)"
    postlar ||--o{ layklar : "layk oladi (1:N)"
    foydalanuvchilar ||--o{ obunalar : "obunachi (obunachi_id)"
    foydalanuvchilar ||--o{ obunalar : "obuna bo'lingan (obuna_bolingan_id)"
```

## Asosiy dizayn qarorlari

1. **1:1 munosabat (`foydalanuvchilar` ↔ `profillar`):** `profillar.foydalanuvchi_id` ham `PRIMARY KEY`, ham `FOREIGN KEY` sifatida belgilangan. Foydalanuvchi ro'yxatdan o'tganda profil to'ldirmasligi mumkin (`0..1`), lekin bitta foydalanuvchida ikkita profil bo'lishi imkonsiz.
2. **Self-referential N:N (`obunalar`):** Foydalanuvchilarning bir-biriga obuna bo'lishi `(obunachi_id, obuna_bolingan_id)` kompozit birlamchi kaliti bilan modellashtirilgan. `CHECK (obunachi_id <> obuna_bolingan_id)` cheklovi foydalanuvchining o'ziga o'zi obuna bo'lishini bazaning o'zida taqiqlaydi.
3. **Self-referential 1:N (`izohlar.ota_izoh_id`):** Asosiy izohlarda `ota_izoh_id = NULL`, izohga yozilgan javoblarda esa ota izohning `id` qiymati saqlanadi.
4. **Denormalizatsiya va izchillik (`postlar.layklar_soni`):** Lenta so'rovlarini tezlashtirish uchun `layklar_soni` ustuni qo'shilgan va `layklar` jadvalidagi `AFTER INSERT OR DELETE` triggeri orqali o'sha tranzaksiyada avtomatik yangilanadi.
5. Ikkala fayl ham tayyorlandi:

ijtimoiy_tarmoq.sql — PostgreSQL da to'g'ridan-to'g'ri ishga tushiriladigan 6 ta jadval, CHECK va ON DELETE cheklovlari, indekslar, layklar_soni triggeri, test ma'lumotlar to'plami, kesh tekshiruv so'rovi va 6 ta hisobot.

ijtimoiy_tarmoq_erd.md — Crow's-foot notatsiyasidagi Mermaid erDiagram va asosiy arxitektura qarorlari sharhi.

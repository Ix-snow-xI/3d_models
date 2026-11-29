# Неделя 1: Анализ самых продаваемых 3D-паков в Roblox, аудит моделей и сборка первых 2 паков

## 1. Анализ самых продаваемых 3D-паков (BuiltByBit / ClearlyDev / Gumroad / Creator Store)

По результатам анализа витрин **BuiltByBit**, **ClearlyDev**, **Gumroad** и **Roblox Creator Store** одиночные пропы продаются хуже всего — разработчики покупают **тематические жанровые наборы (Bundles)**, которые закрывают сразу одну игровую механику или стиль:

| Ниша пака | Что внутри у лидеров продаж | Средний чек (USD / Robux) | Почему покупают |
|---|---|---|---|
| **1. Stylized / Anime Melee Packs** | 4–10+ катан, кос, двуручных мечей, кинжалов для Anime Battlegrounds / Simulator | `$10–$25` (800–2,000 R$) | Высочайший спрос среди инди-студий; легко реколорить под ранги/грейды в игре |
| **2. Low-Poly Tactical / Sci-Fi FPS Packs** | Штурмовая винтовка, SMG, снайперка, граната/пистолет в едином стиле | `$12–$30` (1,000–2,500 R$) | Шутеры (ACS / FastCast) требуют единый визуальный стиль всего арсенала (< 1,500 tris на пушку) |
| **3. Vehicle / Car Packs** | 5–15 авто (спорткары, седаны, полиция) под A-Chassis | `$15–$40` | Сложно моделить с нуля; разработчики RP/гонок берут готовые кузова паком |
| **4. Y2K / Goth / Cyber UGC Bundles** | Короны, очки, маски, крылья, катаны (< 4,000 tris) | `$10–$20` или 95–140 R$ поштучно | Идеально под заливку в Avatar Marketplace и витрины Homestore |
| **5. Environment / Simulator World Kits** | Деревья, камни, домики, декорации под локацию | `$10–$25` | Быстрая сборка карт для Tycoon/Simulator |

---

## 2. Сверка (аудит) имеющихся 5 моделей с планом паков

| Имеющаяся папка | Модель | Треугольники | Куда пошла | Статус |
|---|---|---:|---|---|
| `roblox_cyber_dual_katana/` | Cyber Dual Katana | 2,280 | **Pack 1 (Cyber Anime Melee)** | Включена как флагманская модель #1 |
| `roblox_void_karambit/` | Void Dual Karambit | 696 | **Pack 1 (Cyber Anime Melee)** | Включена как модель #2 |
| `roblox_star_sigil_crown/` | Star Sigil Crown | 1,440 | Задел для **Pack 3 (Неделя 2: Y2K/UGC Bundle)** | Оставлена в своей папке |
| `roblox_y2k_flame_shades/` | Y2K Flame Shades | 624 | Задел для **Pack 3 (Неделя 2: Y2K/UGC Bundle)** | Оставлена в своей папке |
| `roblox_lowpoly_sports_car/` | Low-Poly Sports Car | 1,448 | Задел для **Pack 4 (Неделя 2: Street Vehicles)** | Оставлена в своей папке |

### Вывод по сверке:
- Для **Pack 1 (`pack_01_cyber_anime_weapons`)** уже было **2 модели** (`Dual Katana`, `Dual Karambit`), не хватало **3 моделей**, чтобы получился полноценный продаваемый пак из 5 оружий ближнего боя. Созданы: `Neon Cyber Scythe`, `Plasma Greatsword`, `Void Dual Kunai`.
- Для **Pack 2 (`pack_02_cyber_fps_weapons`)** не было ни одной модели — созданы с нуля **4 новые модели** арсенала: `Cyber Assault Rifle`, `Tactical Suppressor SMG`, `Railgun Sniper`, `EMP Plasma Grenade`.

---

## 3. Структура готовых паков и созданных моделей

### Пак 1: `packs/pack_01_cyber_anime_weapons/` (рекомендуемая цена `$12.99`)
1. `roblox_cyber_dual_katana` — 2,280 tris (существующая)
2. `roblox_void_karambit` — 696 tris (существующая)
3. `roblox_neon_cyber_scythe` — 804 tris (**новая**)
4. `roblox_plasma_greatsword` — 498 tris (**новая**)
5. `roblox_void_dual_kunai` — 684 tris (**новая**)
- Обложка: `packs/pack_01_cyber_anime_weapons/pack_01_banner.png`
- Описание для площадок (EN + RU): `packs/pack_01_cyber_anime_weapons/PACK_README.md`

### Пак 2: `packs/pack_02_cyber_fps_weapons/` (рекомендуемая цена `$14.99`)
1. `roblox_cyber_assault_rifle` — 500 tris (**новая**)
2. `roblox_tactical_smg` — 304 tris (**новая**)
3. `roblox_railgun_sniper` — 596 tris (**новая**)
4. `roblox_emp_plasma_grenade` — 460 tris (**новая**)
- Обложка: `packs/pack_02_cyber_fps_weapons/pack_02_banner.png`
- Описание для площадок (EN + RU): `packs/pack_02_cyber_fps_weapons/PACK_README.md`

---

## 4. Чеклист действий на 1-ю неделю (запуск продаж с $0)
1. **Заархивировать оба пака** (`.zip` с папками моделей + `PACK_README.md`) и загрузить на **BuiltByBit** (категория *Roblox → Builds / Models*) и **Gumroad** / **Itch.io**.
2. **Оформить карточки товара:** поставить `pack_01_banner.png` и `pack_02_banner.png` на главную обложку, добавить отдельные `*_preview.png` в галерею, скопировать англоязычное описание из `PACK_README.md`.
3. **Связать с заказами (Commissions):** зайти в **HiddenDevs Discord** (`#portfolios` / `#3d-modeling`) и на **Roblox Talent Hub**, прикрепить оба баннера и указать цену на кастомное оружие от `$20–$45` за единицу или `$100+` за пак.
4. **Следующий шаг (Неделя 2):** добить Pack 3 (Y2K UGC Accessories: достроить 2–3 модели к короне и очкам) и Pack 4 (Vehicles: достроить 3–4 машины к спорткару).

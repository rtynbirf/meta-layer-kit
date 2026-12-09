<!--ФОРЖ:МУЗА:НАЧАЛО-->
<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/rtynbirf/meta-layer-kit@main/repo-muse.svg" width="100%" alt="Муза meta-layer-kit: мастерская КУЗНЯ ПОЛИМАТ, кузня ПОЛИМАТ, раунд 12 · REVE=РЕВО" />
  <br/>
  <img src="https://cdn.jsdelivr.net/gh/rtynbirf/meta-layer-kit@main/forge-divider.svg" width="62%" alt="делитель мастерской КУЗНЯ ПОЛИМАТ" />
</div>
<!--ФОРЖ:МУЗА:КОНЕЦ-->

<!--ФОРЖ:ПАСПОРТ:НАЧАЛО-->
<div align="center">
  <img src="revo-page.svg" width="100%" alt="РЕВО-паспорт страницы meta-layer-kit в каноне ORNAMENTAL MYTHO-REALISM: орнаментальная решётка, медальон-миф, строение файлов, лексикон — по фактическому контенту" />
</div>

| ФАЙЛОВ | ПАПОК | КОММИТОВ | ОБНОВЛЕНО | РЕЛИЗОВ |
|---:|---:|---:|---|---:|
| 36 | 7 | 105 | 2026-12-09 | 1 |
<!--ФОРЖ:ПАСПОРТ:КОНЕЦ-->

# meta-layer-kit

<div align="center">

<a href="https://github.com/rtynbirf/meta-layer-kit"><img src="banner.png" width="100%" alt="meta-layer-kit — штандарт мастерской в каноне ORNAMENTAL MYTHO-REALISM"></a>

</div>





# meta-layer-kit

<div align="center">

<a href="https://github.com/rtynbirf/meta-layer-kit"><img src="banner.png" width="100%" alt="meta-layer-kit — штандарт мастерской в каноне ORNAMENTAL MYTHO-REALISM"></a>

</div>





# meta-layer-kit

<p align="center"><img src="https://cdn.jsdelivr.net/gh/rtynbirf/meta-layer-kit@main/.github/social-preview.png" alt="meta-layer-kit" width="100%"></p>

<div align="center">

<a href="https://github.com/rtynbirf/meta-layer-kit"><img src="banner.png" width="100%" alt="meta-layer-kit — штандарт мастерской в каноне ORNAMENTAL MYTHO-REALISM"></a>

</div>



# meta-layer-kit · ЕДИНЫЙ ZIP НАБОРА МЕТА-УПРАВЛЕНИЯ

> 1 смысл = 1 репо: здесь живёт единый ZIP комплекта мета-управления домом — и ничего больше.
> Для кого: для Хозяина и роя агентов, которые ставят мета-слой (карта дома + дрейф-гейт + CI) одним архивом.
> Отличие от соседей: `karta`/`inv-automat` считают карту по живому API на месте; этот кит — переносимый архив инструментов: `meta-layer` (карта+дрейф), `cosmos-kit` (учебная орбита), `universe-toolkit` (приватный слой по ключу владельца).

## Заявление — артефакт — верификатор (E-GATE)

| Элемент | Факт |
|---|---|
| Заявление | Комплект собран, целостен, выложен в дом и совпадает с верстаком бит-в-бит |
| Артефакт | `prorab-pack.zip` (пломба ниже), первый коммит кита `5c78dcfb` |
| Верификатор | байт-сверка анонимного скачивания из дома с локальной пломбой; CI-гейт репо: `sha256sum -c` + офлайн-дрейф из `api-capture.json` |
| Статус зрелости | целостность ZIP: **проверено** (пломба 2026-11-22) · инструменты кита: **в бою** — первый деплой `meta` из кита (2026-11-25: рождение по bootstrap-пути + канон + repo-born; страж поймал дрейф дома 83→84, бот залечил; патч деплоя v1.1) |

## Контроль целостности

```
69286688d9215a8f541837cd5f73004565f0ddea8bd105730f6ffeaf4dc934bf  prorab-pack.zip
```

## Состав архива

| Папка | Смысл |
|---|---|
| `meta-layer/` | мета-карта дома: `MAP.md` + `map.json` + дрейф-гейт `meta_snapshot.py` + `bootstrap.sh` (сборка мета-репо одной командой) |
| `cosmos-kit/` | учебная орбита: CI-манифесты, снапшот, демо-вселенная с тестами |
| `universe-toolkit/` | приватный слой: снимается только ключом владельца (`zapusk.sh`) |
| `meta-build-log.txt`, `cosmos-build-log.txt` | журналы сборки с пломбами прогонов |

## Как поставить

```bash
unzip prorab-pack.zip && cd meta-layer
bash bootstrap.sh --dry-run   # сухой прогон: без ключа и пуша
bash bootstrap.sh             # живой прогон: ключ — скрытый ввод
```

Правила работы в этом репо — `AGENTS.md`; уязвимости — `SECURITY.md`; лицензия — `LICENSE`.

<!--ФОРЖ:ПОДВАЛ-->

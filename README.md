# Mountain SOS Navigation App

Таулы және байланыс әлсіз немесе жоқ аймақтарда қауіпсіз қозғалуға арналған мобильді қосымша. Қосымша офлайн карталар мен маршруттар арқылы бағдарлануға мүмкіндік береді және төтенше жағдайда координаттармен бірге SOS көмек сигналын жібереді. Туристерге, альпинистерге, нұсқаушыларға және құтқару қызметтеріне арналған.

## Мақсаты
Таулы аймақтардағы пайдаланушыларды офлайн навигациямен қамтамасыз ету және төтенше жағдайда геокоординаттарды жедел жіберу арқылы көмек шақыру тиімділігін арттыру.

## Пайдаланушылар
- Турист / Альпинист
- Маршрут нұсқаушысы
- Құтқару қызметінің операторы
- Жүйе әкімшісі

## Талаптар
1. Пайдаланушы таулы аймақтың офлайн картасын және сақталған маршруттарды интернетсіз ашады.
2. Қосымша GPS арқылы ағымдағы координаттарды, биіктікті және қозғалыс бағытын нақты уақытта көрсетеді.
3. Пайдаланушы төтенше жағдайда SOS батырмасын басып, көмек сигналын іске қосады.
4. Жүйе ағымдағы GPS координаттарын, уақытын және батарея деңгейін тіркеп, сигналды құтқару орталығына жібереді.
5. Мобильді интернет болмаған жағдайда жүйе SMS немесе спутниктік/резервтік арна арқылы жіберуді қолдайды.
6. Жүйе құтқару орталығынан келген растау мәртебесін пайдаланушы экранында көрсетеді.
7. Құтқару операторы түскен SOS өтінімдерін картадан көріп, мәртебесін жаңартады.

## Құжаттама
### Мінез-құлық диаграммалары (12-апта)
- [Activity: SOS көмек сигналын жіберу](docs/analysis/activity-send-sos.png)
- [Sequence: SOS көмек сигналын жіберу](docs/analysis/sequence-send-sos.png)

### Деректер ағыны және деректер қоры (13-апта)
- [DFD Context: Жүйенің контекстік диаграммасы](docs/analysis/dfd-context.png)
- [DFD Level 0: Негізгі процестер мен деректер қоймалары](docs/analysis/dfd-level0.png)
- [DFD Level 1: SOS көмек сигналын жіберу процесі](docs/analysis/dfd-level1.png)
- [ERD: Деректер қорының логикалық моделі (3NF)](docs/database/erd.png)
- [SQL Schema: PostgreSQL кестелері мен сұраныстары](docs/database/schema.sql)
- [SQL Query Results: Сұраныстар нәтижесі](docs/database/query-results.png.png)


## Интерфейс (14-апта)

[Навигация PNG](docs/ui/navigation.png) · [Draw.io](docs/ui/navigation.drawio) · [Бағалау](docs/ui/evaluation.md)

| Экран | Талап | Кесте және бағандар |
|---|---|---|
| [Басты бет](docs/ui/screens/01-home.png) | Т1–Т3 | users.full_name, role; waypoints.latitude, longitude, elevation_m (демо GPS) |
| [Карта](docs/ui/screens/02-map.png) | Т1, Т2 | routes.route_name, difficulty, distance_km; user_routes.user_id, route_id; waypoints.point_name, latitude, longitude, elevation_m |
| [SOS формасы](docs/ui/screens/03-sos.png) | Т3, Т4 | sos_alerts.user_id, latitude, longitude, battery_level, channel, status, created_at |
| [Байланыс жоқ](docs/ui/screens/04-error.png) | Т4, Т5 | sos_alerts.channel, status |
| [Мәртебе](docs/ui/screens/05-status.png) | Т6 | sos_alerts.alert_id, latitude, longitude, battery_level, channel, status; rescue_responses.action_note |
| [Оператор](docs/ui/screens/06-operator.png) | Т7 | sos_alerts.alert_id, user_id, latitude, longitude, battery_level, channel, status; users.full_name |
| [Басқару](docs/ui/screens/07-manage.png) | Т7 | sos_alerts.status; rescue_responses.alert_id, operator_id, action_note, responded_at |

[Өрістерді тексеру күйі](docs/ui/screens/03-sos-validation.png): ендік бос болса GPS қайта алу; бойлық сан болмаса сандық мән енгізу. Бұл бөлек экран емес, SOS формасының күйі.

| Түс | Мәртебе / қызмет |
|---|---|
| #2563EB | sent, навигация |
| #CA8A04 | queued_sms, ескерту |
| #16A34A | acknowledged |
| #334155 | resolved, мәтін, SOS батырмасы |
| #FFFFFF | фон |

SOS формасы Sequence сценарийін орындайды: GPS алу → серверге жіберу → OK немесе SMS кезегі → мәртебе. alert_id автоматты SERIAL; created_at автоматты DEFAULT; user_id ағымдағы пайдаланушыдан; battery_level 0–100; channel және status CHECK мәндерінен алынады. Оператор response_id автоматты, responded_at DEFAULT. Бағыт пен нақты уақыттағы GPS — құрылғыдан алынатын дерек, SQL-ге жаңа баған қосылмайды. Карта схемалық макет, демо координаттар INSERT-тен алынған. Оператор режимі тек operator рөліне арналған; макетте рөлдер арасындағы демонстрациялық өту көрсетілген.

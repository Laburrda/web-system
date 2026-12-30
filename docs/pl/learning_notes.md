# Notatki do nauki

Poziomy: **wyjaśniam sam** / **częściowo** / **do powtórki**. Poziom zmienia się dopiero wtedy, gdy wyjaśnię temat własnymi słowami, a nie dlatego, że go omówiliśmy.

## Etap 0: projektowanie

### Bezstanowość (stateless)
Instancja API niczego nie pamięta między żądaniami, więc można ją dodać lub zabić w dowolnej chwili. Stan leży w bazie i w Redisie.
- Poziom: **do powtórki**
- Pytanie z rozmowy: co przestanie działać, jeśli koszyk trzymasz w pamięci instancji, a masz ich pięć?

### Gorący wiersz (hot row)
Wiele transakcji zmienia ten sam wiersz, więc czekają na siebie. Dokładanie instancji API nie pomaga, bo kolejka stoi w bazie. Dopisywanie nowych wierszy takiego problemu nie tworzy.
- Poziom: **częściowo** (sam zauważyłem różnicę między dopisywaniem a modyfikacją)
- Pytanie z rozmowy: dlaczego 10 serwerów nie sprzedaje szybciej niż jeden?

### Sharding a replikacja
Sharding dzieli dane: każda baza ma inną część. Replikacja kopiuje: każda baza ma to samo. Sharding pomaga przy zapisie, replikacja głównie przy odczycie i awariach.
- Poziom: **do powtórki**
- Pytanie z rozmowy: po czym dzielić dane i co się stanie, gdy jedna część dostanie większość ruchu?

### Podwójny zapis (dual write)
Zapis do dwóch systemów bez wspólnej transakcji. Awaria między zapisami zostawia je w niezgodzie.
- Poziom: **do powtórki**
- Pytanie z rozmowy: odejmujesz towar w jednej bazie, zapisujesz zamówienie w drugiej. Co może pójść nie tak?

### Idempotencja przy wielu bazach
Ponowienie tego samego żądania nie tworzy drugiego zamówienia. Pilnuje tego unikalny klucz, ale tylko w obrębie jednej bazy. Dlatego użytkownik musi wracać do tego samego regionu.
- Poziom: **do powtórki**

### `SET NX` w Redisie
„Ustaw, jeśli jeszcze nie istnieje” jako jedna niepodzielna operacja. Z dwóch równoczesnych żądań wygrywa jedno.
- Poziom: **do powtórki**
- Podobieństwo: `INSERT ... ON CONFLICT DO NOTHING` w Postgresie.

## Pytanie bez odpowiedzi
Baza `south` pada. Klient z Krakowa chce zobaczyć stare zamówienie, klient z Gdańska chce coś kupić. Co zobaczy każdy z nich?

## Do poszerzenia później
- Consistent hashing: jak dodać czwartą bazę bez przenoszenia wszystkich danych.
- Outbox, saga i 2PC: rozwiązania podwójnego zapisu. Outbox łączy się z RabbitMQ z magisterki.
- CAP i PACELC (wykład 1) na przykładzie naszych regionów.
- Książka: Martin Kleppmann, *Designing Data-Intensive Applications*, rozdziały o replikacji, partycjonowaniu i transakcjach.

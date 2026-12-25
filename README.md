<p align="center">
  <img src="latarnik-banner.png" alt="Latarnik, monitoring dostępności i wydajności infrastruktury IT" width="100%">
</p>

# Latarnik

Latarnik pilnuje stron, serwerów i łączy małych firm. Regularnie sprawdza, czy odpowiadają, i mówi po polsku, co przestało działać i od kiedy.

Projekt powstaje, pierwszą wersję planuję na 2027 rok. Kod jest prywatny, więc pokazuję tu działanie, wygląd i kilka decyzji technicznych.

## Jak to wygląda

Zrzuty pochodzą z działającej aplikacji. Firma i adresy są zmyślone.

![Lista monitorów. Portal klienta ma awarię od 14 minut, bo serwer zwraca kod 503](zrzuty/lista-monitorow.png)

![Dodawanie monitora. Formularz odrzuca adres z sieci wewnętrznej i podaje powód](zrzuty/dodawanie-monitora.png)

## Co już działa

- sprawdzanie stron (HTTP i HTTPS), także tego, czy jest na nich wybrany tekst
- ping i porty TCP, na przykład poczta albo zdalny dostęp
- wykrywanie awarii i powrotu usługi, z godziną i przyczyną
- konta firmowe z zaproszeniami i trzema rolami: właściciel, administrator, podgląd

W kolejnych etapach: ważność certyfikatów, powiadomienia e-mail, pulpit i instalacja na telefonie.

## Skąd wiadomo, że to awaria

Jedna nieudana próba o niczym nie świadczy, bo czasem na chwilę gubi się sieć. Alarm o czwartej rano musi być prawdziwy, dlatego Latarnik pyta drugi raz.

```mermaid
flowchart TD
    A[Planowe sprawdzenie] --> B{Usługa odpowiada?}
    B -- tak --> C[Zapisz czas odpowiedzi]
    B -- nie --> D[Odczekaj 30 sekund i sprawdź ponownie]
    D --> E{Odpowiada?}
    E -- tak --> C
    E -- nie --> F[Awaria: przyczyna i godzina pierwszej nieudanej próby]
```

### Serwer odpowiadał, a na stronie czegoś brakowało

25 grudnia 2026 r. przebudowałem [woodlandedge.pl](https://woodlandedge.pl). Chwilę później Latarnik zgłosił awarię: serwer odpowiadał, ale z nowej strony zniknęło słowo, którego pilnował monitor.

Tym razem to była moja zmiana. Tak samo wyglądałaby jednak pusta strona po nieudanej aktualizacji, a zwykły ping by jej nie zauważył.

## Z czego się składa

```mermaid
flowchart LR
    U[Przeglądarka] --> API[API]
    API --> DB[(PostgreSQL)]
    H[Harmonogram] --> DB
    H --> S[Strony, serwery i porty klientów]
```

| Część | Technologie |
|---|---|
| Aplikacja w przeglądarce | React, TypeScript, Vite, Tailwind CSS |
| API i harmonogram | Node.js, Express, TypeScript, Zod, Drizzle |
| Baza danych | PostgreSQL |
| Praca i testy | Docker, Vitest |

Harmonogram jest osobnym programem, więc sprawdza usługi także wtedy, gdy zatrzymam API.

## Trzy decyzje

**Adresy wewnętrzne są zablokowane.** Użytkownik sam wpisuje adres do sprawdzenia, więc bez ograniczeń mógłby kazać serwerowi Latarnika zaglądać do jego własnej sieci. Dlatego program odrzuca adresy prywatne.

**Wydajność jest zmierzona.** W lokalnym teście 1000 monitorów miało ten sam termin sprawdzenia. W pierwszej wersji ostatni ruszał po 42 sekundach, a po zmianie harmonogramu najpóźniej po 6,2 sekundy.

**Testy pilnują zmian.** Część serwerowa ma 121 testów automatycznych, które uruchamiam przed zapisaniem zmian.

## Kontakt

Szukasz takiego narzędzia dla firmy albo chcesz pogadać o kodzie? Napisz: [kontakt@woodlandedge.pl](mailto:kontakt@woodlandedge.pl).

Dawid Szempruch, [Woodland Edge](https://woodlandedge.pl)

© 2026 Dawid Szempruch. Opis i grafiki można oglądać i linkować. Wykorzystanie ich w innym miejscu wymaga mojej zgody.

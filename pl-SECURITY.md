**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | Polski | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

# Polityka bezpieczeństwa

VD Infos to narzędzie prywatności, które odczytuje wrażliwy stan urządzenia, więc zgłoszenia bezpieczeństwa są
traktowane poważnie.

## Zgłaszanie podatności

Prosimy zgłaszać problemy bezpieczeństwa **prywatnie**, a nie w publicznym zgłoszeniu:

- E-mail **vd.priv8@pm.me**.
- Opisz problem, dotkniętą wersję i jak go odtworzyć.
- Jeśli dotyczy ujawnienia danych, opisz klasę problemu; nie musisz dołączać
  działającego exploita.

Otrzymasz odpowiedź tak szybko, jak to możliwe. Prosimy o rozsądny okres na naprawę
problemu przed jakimkolwiek publicznym ujawnieniem.

## Co liczy się jako problem bezpieczeństwa

Ze względu na to, co VD Infos obiecuje, te są szczególnie ważne:

- Cokolwiek, co sprawiłoby, że aplikacja sięgnęłaby do sieci lub wysłałaby jakikolwiek odczyt poza
  urządzenie.
- Cokolwiek, co ujawniłoby wartość noszącą tożsamość do udostępnionego lub zapisanego **eksportu**
  (numer seryjny, IMEI, adres MAC, identyfikator reklamowy i tym podobne) mimo maskowania.
- Cokolwiek, co pozwala innej aplikacji odczytać prywatny plik raportu, który ma być
  odczytywalny tylko przez samą aplikację lub root.

## Co nie jest problemem bezpieczeństwa

- Odczyt, który wygląda "źle", ale jest uczciwą wartością, którą zwróciła metoda. VD Infos
  raportuje to, co powiedziała każda metoda; odczytanie porównania masz wykonać sam. Zobacz
  [przewodnik użytkownika](pl-USER-GUIDE).
- Odczyt oznaczony jako niedostępny. To oznacza, że metoda nie mogła odczytać tej wartości na twoim
  urządzeniu, co samo w sobie jest częścią porównania.

## Wspierane wersje

Wspierana jest tylko najnowsza wydana wersja. Prosimy odtworzyć na najnowszej kompilacji
przed zgłoszeniem.

<!-- doc-footer -->

---

> _Ta dokumentacja została wygenerowana za pomocą Claude (Anthropic) i jest utrzymywana przez VD171. Poprawki i ulepszenia są mile widziane; zobacz [CONTRIBUTING.md](pl-CONTRIBUTING)._

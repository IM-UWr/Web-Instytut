---
tytul: "Zdalny dostęp (LabGate)"
opis: "LabGate: zdalny dostęp do komputerów w pracowniach Instytutu przez przeglądarkę, całą dobę, z logowaniem SSO w portalu IM Home."
tytul_en: "Remote access (LabGate)"
opis_en: "LabGate: browser-based remote access to the Institute lab computers, 24/7, with single sign-on through the IM Home portal."
tresc_en: |
  <!-- UKŁAD JAWNY: ## rozpoczyna sekcję w spisie. Nazwę można zmieniać; {#id} zachowuje adres. Bloki :::nazwa … ::: sterują wyglądem; komentarze są tylko instrukcjami dla redaktora. -->

  **LabGate** lets you connect to the computers in the Institute labs at any time of day or night. The remote desktop opens in your web browser: you do not need a VPN client or the IP addresses of the workstations. LabGate is the way to work on the Institute computers outside classes.

  ## Logging in {#logowanie}

  <!-- PARY: etykieta w lewej kolumnie, treść obok. -->
  :::pary

  - **IM Home portal:** [im-math.pl](https://im-math.pl) — one sign-on (SSO) for LabGate and the other Institute services.
  - **LabGate directly:** [labgate.im-math.pl](https://labgate.im-math.pl)
  - **Account:** your Institute network login and password (the same as on the lab computers).
  - **Second factor (MFA):** a one-time code from an authenticator app (TOTP) on your phone.

  :::

  <!-- DO POTWIERDZENIA: jaką aplikację TOTP polecić i jak wygląda pierwsze logowanie (konfiguracja MFA). -->

  ## Working in a session {#sesja}

  After logging in, choose a free workstation in one of the labs. Its graphical desktop opens in the browser.

  - **Uploading files:** drag a file onto the browser window. It will appear in the `~/LabGate/GUACFS` folder on the lab computer.
  - **Downloading files:** move the file to `~/LabGate/GUACFS/Download` on the lab computer.
  - **Full keyboard:** to use shortcuts such as Alt+Tab or the Windows key on the remote computer, open the side menu with Ctrl+Alt+Shift, click your user name in the top right corner and choose full screen.
  - **Logging out:** log out inside the remote system. Closing the browser tab leaves the session running and blocks the workstation for other users.

  The system is monitored and sessions are recorded. Using it means accepting the [network and lab regulations](/instytut/infrastruktura-informatyczna/regulamin).

  ## Institute network accounts {#konta}

  Active students and staff of the Mathematical Institute have accounts in the Institute network. The login and password are the same for Linux and Windows in the labs and for remote access.

  <!-- DO POTWIERDZENIA: jak student dostaje login i hasło (dotąd: mailem — tak podaje też strona „Pierwszy rok” w Web-Studia). -->

  Teachers running classes in the labs can obtain an account or permissions by writing to [admin@math.uni.wroc.pl](mailto:admin@math.uni.wroc.pl) or in room 402.

  ## Login problems {#problemy}

  If you have problems with your account or with logging in, write from your university address (`@uwr.edu.pl` or `@math.uni.wroc.pl`) to [admin@math.uni.wroc.pl](mailto:admin@math.uni.wroc.pl) or come to room 402.

  [← IT infrastructure](/instytut/infrastruktura-informatyczna)
opublikowany: true
pasek_boczny: brak
format_tresci: jawne
---
<!-- UKŁAD JAWNY: ## rozpoczyna sekcję w spisie. Nazwę można zmieniać; {#id} zachowuje adres. Bloki :::nazwa … ::: sterują wyglądem; komentarze są tylko instrukcjami dla redaktora. -->

**LabGate** umożliwia łączenie się z komputerami w pracowniach Instytutu przez całą dobę. Zdalny pulpit otwiera się w przeglądarce: nie trzeba instalować klienta VPN ani znać adresów IP stanowisk. LabGate służy do pracy na komputerach Instytutu poza zajęciami.

## Logowanie {#logowanie}

<!-- PARY: etykieta w lewej kolumnie, treść obok. -->
:::pary

- **Portal IM Home:** [im-math.pl](https://im-math.pl) — jedno logowanie (SSO) do LabGate i pozostałych usług Instytutu.
- **LabGate bezpośrednio:** [labgate.im-math.pl](https://labgate.im-math.pl)
- **Konto:** login i hasło z sieci Instytutu (te same co na komputerach w pracowniach).
- **Drugi składnik (MFA):** jednorazowy kod z aplikacji uwierzytelniającej (TOTP) w telefonie.

:::

<!-- DO POTWIERDZENIA: jaką aplikację TOTP polecić i jak wygląda pierwsze logowanie (konfiguracja MFA). -->

## Praca w sesji {#sesja}

Po zalogowaniu wybiera się wolne stanowisko w jednej z pracowni. Jego pulpit graficzny otwiera się w przeglądarce.

- **Przesyłanie plików do pracowni:** plik przeciągnięty na okno przeglądarki trafia do folderu `~/LabGate/GUACFS` na komputerze w pracowni.
- **Pobieranie plików:** plik przeniesiony do folderu `~/LabGate/GUACFS/Download` na komputerze w pracowni zostanie pobrany na własny komputer.
- **Pełna obsługa klawiatury:** aby skróty takie jak Alt+Tab czy klawisz Windows działały na zdalnym komputerze, należy otworzyć menu boczne skrótem Ctrl+Alt+Shift, kliknąć nazwę użytkownika w prawym górnym rogu i wybrać tryb pełnoekranowy.
- **Wylogowanie:** należy wylogować się wewnątrz zdalnego systemu. Samo zamknięcie karty przeglądarki zostawia sesję w tle i blokuje stanowisko innym użytkownikom.

System jest monitorowany, a sesje są rejestrowane. Korzystanie z niego oznacza akceptację [regulaminu sieci i laboratoriów](/instytut/infrastruktura-informatyczna/regulamin).

## Konta w sieci Instytutu {#konta}

Konta w sieci Instytutu mają aktywni studenci oraz pracownicy Instytutu Matematycznego UWr. Login i hasło są wspólne dla systemów Linux i Windows w pracowniach oraz dla zdalnego dostępu.

<!-- DO POTWIERDZENIA: jak student dostaje login i hasło (dotąd: mailem — tak podaje też strona „Pierwszy rok” w Web-Studia). -->

Prowadzący zajęcia w pracowniach mogą uzyskać konto lub uprawnienia, pisząc na adres [admin@math.uni.wroc.pl](mailto:admin@math.uni.wroc.pl) lub w pokoju 402.

## Problemy z logowaniem {#problemy}

W razie problemów z kontem lub logowaniem należy napisać z adresu uczelnianego (`@uwr.edu.pl` lub `@math.uni.wroc.pl`) na [admin@math.uni.wroc.pl](mailto:admin@math.uni.wroc.pl) albo zgłosić się do pokoju 402.

[← Infrastruktura informatyczna](/instytut/infrastruktura-informatyczna)

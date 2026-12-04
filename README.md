# DAP ZAQE P30 - Root, DAC fix i mody audio

![Logo](logo.png)

[![Stars](https://img.shields.io/github/stars/pmcmal/zaqe-p30?style=social)](https://github.com/pmcmal/zaqe-p30)

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

> [!TIP]
> ☕ Jeśli pomogłem, postaw mi kawę, poświęciłem na to kilka wieczorów :) https://tipped.pl/pmcmalec
>
> ☕ If I helped, give me a tip, I spent several evenings on it :) https://tipped.pl/pmcmalec

> [!CAUTION]
> 🇵🇱 **Odblokowanie bootloadera (`fastboot flashing unlock`) KASUJE WSZYSTKIE DANE na urządzeniu** (aplikacje, zdjęcia, konta, ustawienia). Zrób kopię zapasową PRZED odblokowaniem. Tego nie da się cofnąć.
>
> 🇬🇧 **Unlocking the bootloader (`fastboot flashing unlock`) ERASES ALL DATA on the device** (apps, photos, accounts, settings). Back up BEFORE unlocking. This cannot be undone.

> ⚠️ **Modyfikacje na własną odpowiedzialność.** Zrób kopię zapasową przed rozpoczęciem — patrz również poradnik rootowania w [oilsky-g88](https://github.com/pmcmal/oilsky-g88). ⚠️

---

<details>
<summary><h2>🇵🇱 Polska wersja (kliknij aby rozwinąć)</h2></summary>


Repozytorium modów dla odtwarzacza muzyki ZAQE P30 (DAP): root Magiskiem, naprawa obsługi DAC (ES9018) i moduły Magiska. Siostrzane repo: [oilsky-g88](https://github.com/pmcmal/oilsky-g88) — ten sam segment urządzeń, ten sam DAC, wiele fixów przenosi się 1:1.

### 📋 Spis treści
- Specyfikacja urządzenia
- Root Magiskiem
- 🎧 Viper4Android RE 8.0 na P30
- 🔢 Moduł: unikalny numer seryjny USB
- 🔊 Gałka głośności, 🧰 tinymix, 🧠 swappiness, 🔎 DAC
- 🧩 TWRP (recovery) dla P30
- 🧭 Kompletny poradnik krok po kroku, 💡 wskazówki i odkrycia, 🌐 co jeszcze można wycisnąć
- Moduły Magiska w tym repo

### Specyfikacja urządzenia
- Chipset: MediaTek MT6765 (platforma `k62v1_64_bsp`; bootloader raportuje `MT6762V/WR`)
- Android 12 (SDK 31)
- DAC: **ES9018** (ten sam co w Oilsky G88)
- Dedykowana ścieżka audio: `ro.vendor.mtk_hifiaudio_support=1`

### ⚡ Odblokowanie bootloadera

> ⚠️ **Odblokowanie bootloadera KASUJE WSZYSTKIE DANE użytkownika.** Zrób kopię zapasową przed rozpoczęciem. Zrzutu `userdata.img` nigdy nie wrzucaj do publicznego repo (konta, hasła, wiadomości).

Urządzenie nie ma przycisków głośności (jest gałka), więc fizyczne potwierdzenie robi się przyciskami odtwarzacza.

1. Włącz opcje deweloperskie (7 stuknięć w numer modelu), a w nich **debugowanie USB** i **odblokowanie OEM**.
2. Wejdź do fastboota:
   ```bash
   adb reboot bootloader
   ```
3. Sprawdź stan (przed odblokowaniem: `unlocked: no`):
   ```bash
   fastboot getvar unlocked
   fastboot getvar all
   ```
   `fastboot getvar all` pokazuje m.in. `product: k62v1_64_bsp`, sloty A/B i `secure: yes`.
4. Sprawdź, czy odblokowanie jest dozwolone (wartość różna od 0 = dozwolone):
   ```bash
   fastboot flashing get_unlock_ability
   ```
5. Odblokuj. **Uwaga:** `fastboot oem unlock` NIE działa na tym urządzeniu (`FAILED (remote: 'unknown command')`) — użyj `flashing`:
   ```bash
   fastboot flashing unlock
   ```
   Na ekranie urządzenia potwierdź przyciskiem **Wstecz** (poprzedni utwór).
6. Potwierdź:
   ```bash
   fastboot getvar unlocked
   # unlocked: yes
   ```
7. Uruchom system: `fastboot reboot`. **Pierwszy start po odblokowaniu trwa 2–5 minut** i urządzenie stoi na ekranie `orange state` (ostrzeżenie o odblokowanym bootloaderze) — to normalne, nie przerywaj i nie wyłączaj. Dane są wyczyszczone, więc czeka Cię ponowna konfiguracja systemu.

Dalej: root Magiskiem (poniżej).

**Przydatne:** `adb reboot bootloader` działa też, gdy system jest uruchomiony; kombinacja Wstecz + Dalej uruchamia recovery, które oferuje tylko wipe (nie nadaje się do backupu).

### Root Magiskiem
1. Instalacja APK Magiska na urządzenie przez `adb install`.
2. W aplikacji Magisk: wybranie pliku `boot.img` ze stockowego firmware i spatchowanie go (Magisk → Install → Select and Patch a File) — wynik to `boot_a_patched.img`.
3. Flash spatchowanego obrazu przez fastboot na slot boot (ten sam ogólny proces co w [oilsky-g88](https://github.com/pmcmal/oilsky-g88#️-poradnik-rootowania-magiskiem-firmware-stockowy) — identyczny chipset MT6765).

### 🎧 Viper4Android RE 8.0 na P30

Wniosek po testach na urządzeniu: **bypass `direct_pcm` NIE jest potrzebny**, a moduł `zaqe_direct_pcm_fix.zip` powodował trzaski/przester na wyjściu 3,5 mm i zaburzał głośność, więc **go nie instaluj** (plik zostaje w repo tylko jako dokumentacja). Viper4Android działa w aplikacjach, które używają standardowego miksera Androida (np. AIMP, Onkyo HF Player). Aplikacje korzystające z AAudio/DIRECT (Poweramp, FiiO Music, HiBy Music) omijają efekty z założenia i Viper na nie nie działa.

Najważniejsze: biblioteka i aplikacja muszą być **zgodne ze sobą**. Starsza para (`libv4a_re` 0.6.x + stara aplikacja) dawała "No processing". Działa para:
1. Zainstaluj `zaqe_v4a_own.zip` (v2, w tym repo) — rejestruje silnik ViPER4Android RE 8.0 (`libv4a_re.so`, obie architektury) w `audio_effects.xml`, własny instalator bez MMT Extended.
2. Zrestartuj urządzenie.
3. Zainstaluj `V4A_RE.apk` (w tym repo, `com.wstxda.viper4android` 8.0).
4. W aplikacji **tryb legacy zostaw wyłączony**. Ekran statusu sterownika powinien pokazać "Enabled / Processing".

**Sprawdzone, nieistotne dla tego problemu** (pomiń przy debugowaniu podobnych urządzeń): liczba kroków głośności (`indexMax` w `audio_policy_engine_stream_volumes.xml`) i wykrywanie impedancji słuchawek (`HpImpedance_AudioParam.xml`).

### 🛠️ Własny zamiennik ACP (historyczne, niezalecane)

Moduł `acp.zip` (Audio Compatibility Patch) z [oilsky-g88](https://github.com/pmcmal/oilsky-g88) wymaga podczas instalacji wciśnięcia klawisza głośności w ciągu kilku sekund (potwierdzenie wyboru przez `chooseport`), co nie działa przy instalacji zdalnej (np. przez adb bez fizycznego dostępu). Moduł `zaqe_direct_pcm_fix.zip` w tym repo zawiera **własną, w pełni nieinteraktywną reimplementację** kluczowej części logiki ACP ("Patch - nowa logika"): neutralizuje flagę `AUDIO_OUTPUT_FLAG_DEEP_BUFFER` na porcie `deep_buffer` (→ `AUDIO_OUTPUT_FLAG_NONE`), obok już opisanego fixu `direct_pcm`. Oba patche są stosowane razem, bez żadnych promptów. **Uwaga:** na P30 ten moduł okazał się niepotrzebny i szkodliwy (trzaski, głośność) — patrz sekcja o Viperze wyżej.

### 🔢 Moduł: unikalny numer seryjny USB
Tak jak G88, ZAQE ma domyślnie generyczny numer seryjny USB `0123456789ABCDEF`, który koliduje z innymi urządzeniami MTK podłączonymi do tego samego komputera. Moduł `zaqe_serial_persist.zip` ustawia unikalny serial przy każdym boocie.

### 🔋 Moduł: whitelisting wszystkich aplikacji (Doze/tło)

Objaw: dźwięk w aplikacjach muzycznych (hi-res) tnie się / zacina po zgaszeniu ekranu.

Przyczyna: standardowy mechanizm Android Doze/App Standby ogranicza sieć i CPU aplikacjom w tle, które nie są na białej liście.

Moduł `allapps_doze_whitelist.zip` przy każdym starcie systemu dodaje **wszystkie zainstalowane aplikacje użytkownika** (nie systemowe) do whitelisty Doze i zezwala im działać w tle (`RUN_IN_BACKGROUND`/`RUN_ANY_IN_BACKGROUND`) — obejmuje to też aplikacje instalowane później, bez potrzeby ręcznego dodawania każdej z osobna.

### 🔊 Moduł: gałka głośności (`zaqe_volume_fix.zip`)
Firmware P30 **nigdy nie steruje sprzętową głośnością DAC** (ES9018) z głośności Androida: gałka i klawisze zmieniają tylko głośność programową. Moduł nasłuchuje zdarzeń `volume_changed` (strumień muzyki, `logcat -b events`) i ustawia kontrolkę ALSA `ES9018 Headphone Volume` = indeks × `MAX` / maks. Limit `MAX` (domyślnie 60, zakres 10–100) jest w `/data/adb/zaqe_volume.conf` i jest odczytywany przy każdej zmianie, więc można go zmieniać bez restartu.

### 🧰 Moduł: tinymix (`zaqe_tinymix.zip`)
Statyczny build `tinymix` (TinyALSA, BSD) dla arm64 w `/system/bin`. Przydaje się do wglądu w kontrolki DAC, np. `tinymix -D 0 contents`, `tinymix -D 0 set "ES9018 Headphone Volume" 30 30`.

### 🧠 Moduł: swappiness (`zaqe_swappiness_fix.zip`)
Ustawia swappiness grup pamięci (system 40, aplikacje 50) i utrzymuje `system_server`, `surfaceflinger` i composer w grupie `system`, żeby rdzeń systemu nie był zrzucany do swapu przed aplikacjami.

### 📵 Moduł: wyłączenie modemu + pilnowanie Vipera (`zaqe_modem_viper_keep.zip`)
P30 nie ma karty SIM ani działającego modemu, a modem (MD1) w pętli wpada w wyjątek i jest resetowany co ok. 15 s (`ccci_mdinit` / `gsm0710muxd`), co wybudza CPU i może powodować przycięcia dźwięku. Moduł po starcie systemu zatrzymuje te usługi (`gsm0710muxd`, `ccci_mdinit`, `ccci_rpcd`, `volte_md_status`).

Drugi problem: gdy Android zabije aplikację Viper4Android (jako „pustą"), MTK blokuje start jej procesu przez broadcast (`suppress to start process of staticReceiver`), więc efekt znika, a głośność nagle rośnie (znika preamp/limiter Vipera). Przyczyną jest to, że proces Vipera uruchomiony po starcie przez jego odbiornik bootu jest „pusty” (bez aktywności i usługi) i ActivityManager zabija go po ok. 2200 s (w logu `Killing …: empty for …s`). **Uwaga:** Android 12 nie ma ustawienia, które podnosiłoby ten limit (`max_empty_time_millis` tu nie istnieje; wcześniejsza wersja v2 tego modułu na nie liczyła i nic to nie dawało). Moduł (v3) wyłącza aplikację z ograniczeń oszczędzania, uruchamia ją raz po starcie (wtedy proces ma aktywność/usługę i nie jest „pusty”), a wolna siatka bezpieczeństwa (co 2 min) uruchamia ją ponownie, jeśli mimo to zginie, i zapisuje to w `/data/local/tmp/zaqe_keep.log`. Pilnuje aplikacji tego sterownika Vipera, którego moduł jest włączony. Odwracalny: `touch /data/adb/modules/zaqe_modem_viper_keep/disable`.

### 🔎 DAC ES9018 — co wiadomo
- DAC jest zasilany tylko podczas odtwarzania: jądro zlicza aktywne strumienie i wyłącza go ok. minutę po zatrzymaniu (zgodne z błędami I2C `-121` przy zgaszonym DAC).
- Kontrolki ALSA: `ES9018 Headphone Volume`, `Set_Gain_Control` (LOW/HIGH), `Es9018 CLK Divider`, `Set_HIFI_es9018_State`. **Brak kontrolki filtra cyfrowego.**
- ⚠️ **Nie zapisuj do `/proc/es9018*`** — zapis wywołuje panic jądra (`sscanf` na wskaźniku użytkownika) i restart urządzenia.

**DSD:** natywne DSD256 nie jest możliwe. SoC MT6765 wyprowadza do ES9018 tylko PCM przez I2S, a HAL audio zna tylko nazwy formatów `AUDIO_FORMAT_DSD`/`DSD_PCM` (z parsera XML polityki audio), bez żadnej obsługi DSD; tryb HiFi (bufory SRAM) ma stałe tylko do 192 kHz. DoP wymaga nośnika PCM: DSD64 = 176,4 kHz (w zasięgu), DSD128 = 352,8 kHz i DSD256 = 705,6 kHz (poza zasięgiem). Wniosek z analizy statycznej HAL i polityki audio, bez testu odtwarzania.

### 🧩 TWRP (recovery) dla P30
Działający TWRP 3.7.1 (Android 12), do pobrania w [Release](https://github.com/pmcmal/zaqe-p30/releases/tag/twrp-p30) (`twrp_p30.zip`, dwa obrazy: bez roota i z Magiskiem 30.7). Działa: GUI, dotyk, ADB, `super`, **`/data` z FBE (bez hasła)**, *Reboot → System*. Nie działa: MTP (tylko ADB).
- Wgranie: `fastboot flash boot_a <obraz>`. Zwykły restart uruchamia Androida, a TWRP wchodzi przez `adb reboot recovery` (ADB w TWRP po ok. 40 s).
- Backup kończy się bez komunikatu „Failed to unmount /vendor” (TWRP po odszyfrowaniu zwalnia `/vendor`); sam komunikat przy starcie TWRP zostaje, jest kosmetyczny.
- ⚠️ **Slot B jest pusty — nie ma slotu zapasowego.** Gdy urządzenie nie wstaje: wejście w BROM (brak klawiszy głośności; **Prev + Next przy wpinaniu USB**) i [mtkclient](https://github.com/bkerler/mtkclient): `mtk w boot_a <obraz>`. `fastboot boot` jest ignorowane przez ten bootloader.
- Dlaczego to było trudne (skrót): MediaTekowy `lk` odrzuca obraz boot bez stopki AVB; keystore2 wymaga manifestu VINTF i zamontowanego `/vendor`; FBE wymaga keyringa `fscrypt` w sesji procesu `recovery`; po odszyfrowaniu TWRP przełącza USB na MTP i gadżet się rozpada; a normalny start Androida wymaga stockowego `init` w obrazie recovery-as-boot. Szczegóły i narzędzia: repo `twrp-zaqe-p30` (na razie prywatne).

### 🧭 Kompletny poradnik krok po kroku (od zera do działającego zestawu)

Kolejność ma znaczenie. Każdy krok sprawdzaj, zanim przejdziesz do następnego.

**0. Przygotowanie (komputer)**
1. Zainstaluj `adb` i `fastboot` (Android platform-tools). Na Windows sprawdź `adb devices`.
2. Do trybu BROM (ratunek) potrzebujesz [mtkclient](https://github.com/bkerler/mtkclient) i sterownika UsbDk (po instalacji **zrestartuj komputer**).
3. Na Windows `fastboot` bywa niewidoczny: sterownik WinUSB (Zadig) i wpis `DeviceInterfaceGUIDs` w rejestrze dla urządzenia rozwiązują problem.
4. **Zrób pełną kopię zapasową przed czymkolwiek** (przez mtkclient w trybie BROM: `mtk r boot_a boot_a.bin`, `mtk rl <katalog>` dla wszystkich partycji). **Slot B jest pusty — nie ma slotu zapasowego**, więc ta kopia jest jedynym ratunkiem.

**1. Odblokowanie bootloadera** — patrz sekcja „Odblokowanie bootloadera" wyżej (`fastboot flashing unlock`, potwierdzenie przyciskiem Wstecz, pierwszy start 2–5 minut). ⚠️ **KASUJE WSZYSTKIE DANE użytkownika** — kopia zapasowa musi być zrobiona wcześniej (krok 0).

**2. Root**
1. Weź stockowy `boot.img` swojego firmware (albo zrzut z kopii: `boot_a.bin`).
2. Wgraj go na urządzenie i spatchuj w aplikacji Magisk (Install → Select and Patch a File), albo użyj gotowego `patched_boot.zip` z tego repo (tylko dla **tego samego** buildu firmware).
3. Wgraj: `adb reboot bootloader`, potem `fastboot flash boot_a boot_a_patched.img`, `fastboot reboot`.
4. Sprawdź: `adb shell su -c id` powinno zwrócić `uid=0(root)`.

**3. Moduły — instaluj w tej kolejności** (Magisk → Moduły → Zainstaluj z pamięci), na końcu jeden reboot:
1. `zaqe_serial_persist.zip` (unikalny serial USB, ułatwia pracę z kilkoma urządzeniami).
2. `zaqe_tinymix.zip` (narzędzie do wglądu w DAC).
3. `zaqe_volume_fix.zip` (gałka steruje sprzętową głośnością ES9018; limit `MAX` w `/data/adb/zaqe_volume.conf`).
4. `zaqe_v4a_own.zip`, **reboot**, potem `V4A_RE.apk` (Viper; nie instaluj `zaqe_direct_pcm_fix.zip`).
5. `zaqe_swappiness_fix.zip`, `allapps_doze_whitelist.zip`, `zaqe_jitter_silencer.zip` (stabilność przy zgaszonym ekranie).
6. `zaqe_modem_viper_keep.zip` (wyłączenie pętli modemu i pilnowanie Vipera).
7. Opcjonalnie: `zaqe_debloat_light.zip` (wyłącza zbędne pakiety i lokalizację), `zaqe_audio_rt.zip` (eksperyment, patrz niżej) i `zaqe_audio_logger.zip` (tylko pomiar, nic nie zmienia).

**4. Weryfikacja (wszystko po `adb shell su -c "..."`)**
- Modem zatrzymany: `getprop init.svc.ccci_mdinit` → `stopped`, a w `dmesg` nie przybywa `MD exception`.
- Viper żyje: `pidof com.wstxda.viper4android`.
- Efekt aktywny podczas grania: `dumpsys media.audio_flinger | grep "Effect Chains"` — liczba łańcuchów większa od zera oznacza, że efekt jest podpięty do sesji. W moim teście zdalnym (bez słuchawek, AIMP/Onkyo) widziałem 0 łańcuchów; nie rozstrzygnąłem, czy to norma dla tego sposobu uruchomienia, czy realny brak efektu, więc **sprawdź na słuchawkach, na słuch**.
- Głośność sprzętowa DAC: `tinymix -D 0 get "ES9018 Headphone Volume"`.
- Underruny (trzaski): `dumpsys media.audio_flinger`, sekcja `AudioOut_D`, liczniki `underruns=` i `raw underrun counters`.

**5. Gdy coś pójdzie źle**
- Moduł przeszkadza: `touch /data/adb/modules/<id>/disable` (przez `adb shell su -c`) i reboot; albo wyłącz go w aplikacji Magisk.
- Urządzenie nie wstaje: BROM (Prev + Next podczas wpinania USB), potem `mtk w boot_a boot_a.bin` z kopii zapasowej.

### 💡 Wskazówki i odkrycia (rzeczy, które nie są oczywiste)

- **Modem w pętli.** Urządzenie nie ma SIM, a modem MD1 co ok. 15 s wpada w wyjątek i jest resetowany (`RILMUXD`, `ccci_mdinit`). To wybudza CPU. Zatrzymanie usług modemu (moduł `zaqe_modem_viper_keep`) kończy pętlę; po zatrzymaniu `vendor.mtk.md1.status` zostaje na `exception`, ale nic go już nie resetuje.
- **MTK blokuje start procesów przez broadcast.** W logu: `suppress to start process of staticReceiver`. Gdy Android zabije aplikację Viper4Android („empty for …s"), zwykły broadcast jej nie wznowi; pomaga dopiero start aktywności (i powrót przyciskiem Wstecz).
- **Bez Vipera głośność skacze.** Viper ma preamp i limiter; gdy efekt się odłączy, sygnał idzie surowy i jest głośniejszy. Trzymaj głośność nisko na słuchawkach, dopóki nie masz pewności, że efekt działa.
- **`loadavg` ok. 13 przy bezczynnym systemie to nie jest obciążenie.** `top` pokazuje wtedy ok. 770% bezczynności z 800%. To najpewniej wątki jądra w stanie D, które liczą się do średniej. Do oceny obciążenia używaj `top` i `/proc/pressure/*`.
- **Mały bufor miksera.** Główny wątek miksera `AudioOut_D` (48 kHz) ma bufor HAL 256 ramek (ok. 5 ms). To niski latency, ale mała tolerancja na spóźnienia.
- **Wątek miksera nie jest czasu rzeczywistego.** `AudioOut_D` działa jako zwykły wątek CFS (`SCHED_OTHER`, nice −19), a tylko `FastMixer` i `writer` w HAL mają `SCHED_FIFO` (prio 3). Pod obciążeniem CPU mikser może się spóźnić. Moduł `zaqe_audio_rt` nadaje `AudioOut_*` `SCHED_FIFO` prio 2 (eksperyment; efekt na słuch nieweryfikowany). Składnia toybox to `chrt -f -p PID PRIO`.
- **Polityka audio.** `audio_policy_configuration.xml` deklaruje PCM do 192 kHz i `AUDIO_FORMAT_DSD_PCM` dla 88,2/176,4/352,8 kHz, ale HAL nie ma obsługi DSD (patrz niżej). Nie zakładaj, że to, co jest w XML, działa.
- **ES9018** jest zasilany tylko podczas odtwarzania; zapis do `/proc/es9018*` powoduje panic jądra.
- **BesLoudness (MTK).** `persist.vendor.audiohal.besloudness_state=1` włącza w torze audio MediaTeka wielopasmową kompresję dynamiki (DRC) i filtry. W `/vendor/etc/audio_param/PlaybackDRC_AudioParam.xml` scena `Music` ma 8 pasm z progami od −50 do −20 dB i wzmocnieniem 3072 (przy skali 1/256 dB to ok. +12 dB) dla cichych fragmentów, a scena `Ring` ok. +24 dB; kompensacja słuchawek (HCF) jest wyzerowana. **To moja interpretacja nazw i skal parametrów — nie sprawdzona słuchem ani pomiarem**; jeśli jest prawdziwa, cichsze fragmenty muzyki są podbijane, czyli ściskana jest dynamika. Do przetestowania: `setprop persist.vendor.audiohal.besloudness_state 0` i restart `audioserver`, porównanie na słuch.
- **`read_ahead_kb` microSD** da się zmienić (`/sys/block/mmcblk1/queue/read_ahead_kb`, root), ale test na pliku FLAC 35 MB nie pokazał różnicy (512 KB: 62–66 MB/s, 4096 KB: 61–69 MB/s), więc to nie jest wąskie gardło.
- **Pomiar zamiast zgadywania.** Moduł `zaqe_audio_logger` zapisuje co 20 s podczas grania (co 5 min w bezczynności) do `/data/local/tmp/zaqe_audio.log` underruny, obciążenie, częstotliwości CPU, temperaturę, pamięć/swap, stan Vipera i stan ekranu, a do `/data/local/tmp/zaqe_events.log` ostrzeżenia audio, zabijanie procesów i lmkd. Pobierz: `adb pull /data/local/tmp/zaqe_audio.log`.
- **Dwa urządzenia MTK naraz** mają w fastboot ten sam serial `0123456789ABCDEF`; odepnij jedno, zanim wgrasz cokolwiek drugiemu.
- **Pierwszy start po odblokowaniu** i każdy start pokazują ekran `orange state` (ok. 5 s opóźnienia w `lk`). Usunięcie tego opóźnienia wymaga patchowania `lk` przez BROM i jest ryzykowne — nie zrobione.

### 🌐 Co jeszcze można wycisnąć (z przeglądu sieci, nieprzetestowane na P30)

Poniższe pochodzi z opisów autorów modułów; **nie testowałem ich na tym urządzeniu**, więc traktuj to jako listę pomysłów, nie rekomendacje.
- [Audio misc settings](https://github.com/Magisk-Modules-Alt-Repo/audio-misc-settings) — podnosi jakość resamplera AudioFlinger i wyłącza framework efektów. ⚠️ Wyłączenie frameworka efektów **psuje Viper4Android**, więc ten moduł się z nim wyklucza.
- [Audio jitter silencer](https://github.com/yzyhk904/audio-jitter-silencer) — podnosi priorytet audioservera (SCHED_FIFO) i dostraja bufory. Nasz `zaqe_jitter_silencer` robi tylko część (wyłącza adaptacje systemowe); pełnego modułu nie sprawdzałem pod kątem zgodności z P30.
- [Hi-Res Audio](https://awesome.ecosyste.ms/projects/github.com%2Fadivenxnataly%2Fhi-resaudio) (MediaTek) — edytuje politykę audio, żeby odblokować do 32 bit/192 kHz. P30 już deklaruje PCM do 192 kHz, więc zysk jest wątpliwy.
- [USB Samplerate Unlocker](https://magisk-web.pages.dev/modules/usb-samplerate-unlocker/) i [Audio samplerate changer](https://magisk-web.pages.dev/modules/audio-samplerate-changer) — dla zewnętrznego DAC USB, nie dla wbudowanego ES9018.
- Moduły „performance" ([Uperf](https://ximitime.com/double-your-android-gaming-performance-with-the-uperf-module-5942/), [PerfMTK](https://awesome.ecosyste.ms/projects/github.com%2FJUANIMAN%2FPerfMTK), [LKT](https://www.github.com/korom42/legendary_kernel_tweaks)) — pod gry/CPU; PerfMTK celuje w układy z GPU Mali, a P35 ma PowerVR, więc może nie pasować. Dla dźwięku nie ma dowodu na korzyść.
- Dokumentacja AOSP o [przyczynach opóźnień i underrunów](https://source.android.com/docs/core/audio/latency/contrib) potwierdza, że przyczyny to m.in. planowanie CFS, wątki czasu rzeczywistego, długie obsługi przerwań i oszczędzanie energii; większe bufory pomagają kosztem opóźnienia.
- Bit-perfect z [preferred mixer attributes](https://source.android.com/docs/core/audio/preferred-mixer-attr) wymaga wsparcia HAL (AIDL) i dotyczy głównie USB — nie wbudowanej ścieżki P30 (Android 12).

### 🧹 Moduł: lekkie odchudzenie + lokalizacja wyłączona (`zaqe_debloat_light.zip`)
Wyłącza (dla użytkownika 0, `pm disable-user`) krótką listę pakietów, których DAP nie potrzebuje: `printservice.recommendation`, `feedback`, `onetimeinitializer`, `partnersetup`, `nearby.halfsheet`, `apps.restore`, `calendar`, `cellbroadcastreceiver`/`cellbroadcastservice` (brak SIM), `hotspot2.osulogin`, `mainline.telemetry`, oraz ustawia `location_mode=0` (zatrzymuje usługi lokalizacji GMS). **Nie rusza** Usług Google Play, Sklepu Play, WebView, `networkstack`, `permissioncontroller` ani aplikacji muzycznych. Lista jest w `packages.txt` w module (jeden pakiet na linię), wynik w `/data/local/tmp/zaqe_debloat.log`. Usunięcie modułu w Magisku włącza wszystko z powrotem; ręcznie: `pm enable <pakiet>` i `settings put secure location_mode 3`. Uwaga: wyłączenie modułu plikiem `disable` NIE przywraca pakietów.

Zmierzony efekt (zaraz po zastosowaniu): zajętość pamięci praktycznie bez zmian, bo te pakiety i tak nie były uruchomione; zysk dotyczy głównie wybudzeń od usług lokalizacji i telemetrii i zostanie oceniony loggerem.

### 🎚️ Starsze sterowniki ViPER4Android (32-bit): `zaqe_v4a_classic.zip` i `zaqe_v4a_2340.zip`
Zakładałem, że klasyczny Viper (32-bit) nie zadziała, bo `audioserver` jest 64-bitowy. To był błąd: efekty ładuje **32-bitowa usługa HAL audio** (`android.hardware.audio.service.mediatek`, `IEffectsFactory 7.0`), więc 32-bitowe sterowniki `libv4a_fx.so` ładują się normalnie. Są dwa gotowe moduły (każdy rejestruje sterownik w `audio_effects.xml` pod UUID `41d3c987-e6cf-11e3-a88a-11aba5d5c51b`):

| Moduł | Sterownik | Aplikacja |
|---|---|---|
| `zaqe_v4a_classic.zip` | ViPER4Android FX 2.7.2.1, sterownik 2.5.0.4 (z [ViPER4AndroidRepackaged](https://github.com/programminghoch10/ViPER4AndroidRepackaged)) | `V4A_classic_2.7.2.1.apk` (`com.pittvandewitt.viperfx`) |
| `zaqe_v4a_2340.zip` | ViPER4Android 2.3.4.0 (z [Miyaku/mkv4a-old](https://www.github.com/Miyaku/mkv4a-old)) | `V4A_2.3.4.0_old.apk` (`com.vipercn.mokee.viper4android_v2`) |

**Włączony ma być tylko jeden** z trzech modułów Vipera (`zaqe_v4a_own`, `zaqe_v4a_classic`, `zaqe_v4a_2340`); pozostałym dodaj plik `disable` i zrestartuj. Sprawdzenie: `dumpsys media.audio_flinger | grep -i viper` pokazuje wersję sterownika (`[2.5.0.4]` albo `[2.3.4.0]`), a podczas odtwarzania musi być co najmniej „1 Effect Chains". Moduł pilnujący (`zaqe_modem_viper_keep`, v3) sam wybiera aplikację odpowiadającą włączonemu modułowi. Które brzmi najlepiej, to kwestia słuchu; to nie zostało zmierzone.

> **⚠️ Wynik testu sterownika 2.3.4.0 (P30):** sterownik się ładuje (`ViPER4Android [2.3.4.0]`), ale **nie przetwarza dźwięku**: zarówno stara aplikacja (2.4.0.1), jak i 2.7.2.1 nie podpinają efektu do toru (0 „Effect Chains”), a „Driver status” pokazuje `NEON enabled: No`, `Status: Abnormal`, `Audio format: Unsupported`. Sterownik 2.5.0.4 (`zaqe_v4a_classic`) w tych samych warunkach daje `NEON: Yes`, `Status: Normal` i „1 Effect Chains”. Zalecany jest więc `zaqe_v4a_classic`; `zaqe_v4a_2340` zostaje jako materiał do dalszych prób (np. z innym buildem `libv4a_fx` z obsługą NEON na arm64).

### 🔊 Dolby Atmos jako alternatywa dla Vipera (`dolby/build_zaqe_dolby.py`)
Dolby Atmos (DAX 1.9.3, biblioteki 32-bit) **działa na P30**, bo HAL efektów jest 32-bitowy. Ze względów licencyjnych **bloby Dolby nie są w tym repo**: skrypt `dolby/build_zaqe_dolby.py` pobiera je z publicznego modułu [reiryuki/Dolby-Atmos-Material-Design-Magisk-Module](https://github.com/reiryuki/Dolby-Atmos-Material-Design-Magisk-Module) i składa `zaqe_dolby.zip` na Twoim komputerze (Python 3 i internet, bez dodatkowych pakietów): `python dolby/build_zaqe_dolby.py`.
1. Wgraj `zaqe_dolby.zip` w Magisku i zrestartuj. Moduł rejestruje efekt `dlb_atmos` w `audio_effects.xml`, sam instaluje aplikację Atmos (`com.atmos`) i wyłącza ograniczenie hidden API (`hidden_api_policy=0`), bez którego aplikacja wywala się przy starcie.
2. W aplikacji Dolby Atmos wybierz profil **Music** i włącz efekt. Weryfikacja: `dumpsys media.audio_flinger | grep -i dlb` pokazuje bibliotekę, a podczas grania „1 Effect Chains".
3. Odinstalowanie modułu cofa ustawienia hidden API i usuwa aplikację.

**Dolby albo Viper, nie oba naraz.** Moduły `zaqe_dolby`, `zaqe_v4a_classic` i `zaqe_v4a_own` zapisują własną wersję `audio_effects.xml`, więc działa tylko ostatnio zamontowana; dwa efekty jednocześnie dają też podwójne przetwarzanie i więcej CPU, więc nie jest to zalecane. Przełączanie: dodaj plik `disable` w katalogu modułu, którego nie chcesz, i zrestartuj. Wersja Vipera, która działa: `zaqe_v4a_classic.zip` + `V4A_classic_2.7.2.1.apk` (w aplikacji włącz **Legacy mode**, bez niego efekt nie podpina się do odtwarzaczy, które nie zgłaszają sesji, np. Onkyo). W moich odsłuchach Dolby brzmiał lepiej niż Viper 2.7.2.1, ale to subiektywna ocena jednego użytkownika.

Znane ograniczenia: foobar2000 w trybie AAudio/direct omija mikser (bit-perfect), więc żaden z tych efektów tam nie zadziała; starsze aplikacje Vipera (2.3–2.5) nie przetwarzają dźwięku na Androidzie 12; podczas przyciemniania ekranu zegar CPU potrafi chwilowo spaść (ok. 1,05 GHz), co może powodować krótkie przycięcia niezależnie od efektu.

### 🧪 Moduły: eksperyment z priorytetem miksera i logger (`zaqe_audio_rt.zip`, `zaqe_audio_logger.zip`)
`zaqe_audio_rt.zip` (**eksperymentalny**) nadaje wątkom miksera `AudioOut_*` priorytet czasu rzeczywistego `SCHED_FIFO` 2 (co 30 s, bo wątki są tworzone na nowo). Uzasadnienie: patrz „Wątek miksera nie jest czasu rzeczywistego" wyżej. Wpływu na słuch nie zweryfikowałem; wyłączysz go plikiem `disable` i rebootem.

`zaqe_audio_logger.zip` jest **wyłącznie diagnostyczny** — niczego nie zmienia, tylko zapisuje pomiary do `/data/local/tmp/zaqe_audio.log` i `zaqe_events.log` (opis w „Wskazówkach i odkryciach").

### Moduły Magiska w tym repo
| Plik | Co robi |
|---|---|
| `zaqe_direct_pcm_fix.zip` | ⚠️ **Niezalecany** (trzaski/przester, nie jest potrzebny do Vipera). Zdejmuje flagę `AUDIO_OUTPUT_FLAG_DIRECT` z `direct_pcm` i neutralizuje `deep_buffer` |
| `zaqe_v4a_own.zip` | Rejestruje silnik DSP ViPER4Android RE 8.0 w `audio_effects.xml` (v2; własny instalator, bez MMT Extended) |
| `zaqe_v4a_classic.zip` | Rejestruje starszy 32-bitowy sterownik ViPER4Android FX 2.7.2.1 (2.5.0.4); zamiast `zaqe_v4a_own` |
| `zaqe_v4a_2340.zip` | Rejestruje sterownik ViPER4Android 2.3.4.0; zamiast pozostałych modułów Vipera |
| `dolby/build_zaqe_dolby.py` | Skrypt budujący `zaqe_dolby.zip` (Dolby Atmos) z blobów pobranych z publicznego modułu; bez blobów w repo |
| `zaqe_volume_fix.zip` | Gałka/klawisze sterują sprzętową głośnością ES9018 (limit `MAX` w `/data/adb/zaqe_volume.conf`) |
| `zaqe_tinymix.zip` | Dodaje narzędzie `tinymix` (arm64, BSD) |
| `zaqe_swappiness_fix.zip` | Swappiness grup pamięci (system 40, aplikacje 50) i `system_server`/`surfaceflinger` w grupie `system` |
| `zaqe_serial_persist.zip` | Ustawia unikalny numer seryjny USB przy każdym boocie |
| `allapps_doze_whitelist.zip` | Whitelistuje wszystkie aplikacje użytkownika z Doze/tła przy każdym boocie |
| `zaqe_jitter_silencer.zip` | Wyłącza adaptive battery / adaptive charging / adaptive connectivity / Wi-Fi suspend przy każdym boocie (mniej jittera audio; własny, nieinteraktywny odpowiednik modułu z G88) |
| `zaqe_modem_viper_keep.zip` | Zatrzymuje pętlę resetów modemu (brak SIM) i pilnuje procesu Viper4Android (wznawia po zabiciu, wyłącza z oszczędzania) |
| `zaqe_audio_rt.zip` | 🧪 Eksperyment: priorytet czasu rzeczywistego (`SCHED_FIFO` 2) dla wątków miksera `AudioOut_*` |
| `zaqe_audio_logger.zip` | Tylko diagnostyka: co 20 s podczas grania loguje underruny, obciążenie, CPU, temperaturę, pamięć i stan Vipera |
| `zaqe_debloat_light.zip` | Wyłącza krótką listę zbędnych pakietów Google/systemowych i lokalizację (lista w `packages.txt`, usunięcie modułu przywraca) |
| `V4A_RE.apk` | Aplikacja ViPER4Android RE 8.0 (`com.wstxda.viper4android`, UI/sterowanie efektem) — musi pasować do `zaqe_v4a_own.zip` v2 |
| `V4A_classic_2.7.2.1.apk` | Aplikacja ViPER4Android FX 2.7.2.1 (`com.pittvandewitt.viperfx`) — do `zaqe_v4a_classic.zip` |
| `V4A_2.3.4.0_old.apk` | Stara aplikacja ViPER4Android (`com.vipercn.mokee.viper4android_v2`) — do `zaqe_v4a_2340.zip` |
| `patched_boot.zip` | `boot_a_patched.img` — boot spatchowany Magiskiem (Android 12, stock P30, 4 GB). Pasuje tylko do tego samego buildu firmware; flash: `fastboot flash boot_a boot_a_patched.img` |

Instalacja modułów: Magisk → Moduły → Zainstaluj z pamięci → wybierz plik `.zip` → reboot. APK instaluje się normalnie jak każda aplikacja.

---

> **💡 Tip**
>
> ☕ Jeśli pomogłem, postaw mi kawę, poświęciłem na to kilka wieczorów :) https://tipped.pl/pmcmalec

---

</details>

---

<details open>
<summary><h2>🇬🇧 English version (click to collapse)</h2></summary>

# DAP ZAQE P30 - Root, DAC fix and audio mods

Mod repository for the ZAQE P30 music player (DAP): Magisk root, DAC fix (ES9018) and Magisk modules. Sister repo: [oilsky-g88](https://github.com/pmcmal/oilsky-g88) — same device segment, same DAC, many fixes port over 1:1.

### Device spec
- Chipset: MediaTek MT6765 (platform `k62v1_64_bsp`; the bootloader reports `MT6762V/WR`)
- Android 12 (SDK 31)
- DAC: **ES9018** (same as Oilsky G88)
- Dedicated audio path: `ro.vendor.mtk_hifiaudio_support=1`

### ⚡ Unlocking the bootloader

> ⚠️ **Unlocking the bootloader ERASES ALL user data.** Back up first. Never publish a `userdata.img` dump to a public repo (accounts, passwords, messages).

The device has no volume buttons (it has a knob), so physical confirmation uses the player buttons.

1. Enable developer options (tap the model number 7 times), then **USB debugging** and **OEM unlocking**.
2. Enter fastboot:
   ```bash
   adb reboot bootloader
   ```
3. Check the state (before unlocking: `unlocked: no`):
   ```bash
   fastboot getvar unlocked
   fastboot getvar all
   ```
   `fastboot getvar all` shows e.g. `product: k62v1_64_bsp`, A/B slots and `secure: yes`.
4. Check that unlocking is allowed (non-zero = allowed):
   ```bash
   fastboot flashing get_unlock_ability
   ```
5. Unlock. **Note:** `fastboot oem unlock` does NOT work on this device (`FAILED (remote: 'unknown command')`) — use `flashing`:
   ```bash
   fastboot flashing unlock
   ```
   Confirm on the device with the **Previous** button (previous track).
6. Verify:
   ```bash
   fastboot getvar unlocked
   # unlocked: yes
   ```
7. Boot the system: `fastboot reboot`. **The first boot after unlocking takes 2–5 minutes** and sits on the `orange state` screen (unlocked-bootloader warning) — this is normal, don't interrupt or power off. Data is wiped, so you'll need to set Android up again.

Next: Magisk root (below).

**Handy:** `adb reboot bootloader` also works while Android is running; Previous + Next opens recovery, which only offers wipe (useless for backups).

### Magisk root
Rooted the standard way: patch `boot.img` with Magisk and flash via fastboot (same process as described in the [oilsky-g88](https://github.com/pmcmal/oilsky-g88) repo — identical MT6765 chipset).

### 🎧 Viper4Android RE 8.0 on the P30

Conclusion after on-device testing: the **`direct_pcm` bypass is NOT needed**, and the `zaqe_direct_pcm_fix.zip` module caused crackling/distortion on the 3.5 mm output and broke the volume behaviour, so **do not install it** (the file stays in the repo for documentation only). Viper4Android works in apps that use the standard Android mixer (e.g. AIMP, Onkyo HF Player). Apps that use AAudio/DIRECT (Poweramp, FiiO Music, HiBy Music) bypass effects by design and Viper does not affect them.

What matters: the library and the app must **match**. The older pair (`libv4a_re` 0.6.x + the old app) gave "No processing". This pair works:
1. Install `zaqe_v4a_own.zip` (v2, in this repo) — registers the ViPER4Android RE 8.0 DSP engine (`libv4a_re.so`, both ABIs) in `audio_effects.xml`, own installer without MMT Extended.
2. Reboot.
3. Install `V4A_RE.apk` (in this repo, `com.wstxda.viper4android` 8.0).
4. In the app **leave legacy mode off**. The driver status screen should show "Enabled / Processing".

**Checked and ruled out for this problem** (skip when debugging similar devices): volume step count (`indexMax` in `audio_policy_engine_stream_volumes.xml`) and headphone impedance detection (`HpImpedance_AudioParam.xml`).

### 🛠️ Own ACP replacement (historical, not recommended)

The `acp.zip` (Audio Compatibility Patch) module from [oilsky-g88](https://github.com/pmcmal/oilsky-g88) requires pressing a volume key within a few seconds during install (`chooseport` confirmation), which doesn't work for remote installs (e.g. via adb with no physical access). The `zaqe_direct_pcm_fix.zip` module in this repo instead ships a **fully non-interactive reimplementation** of ACP's key logic ("Patch - new logic"): it neutralizes the `AUDIO_OUTPUT_FLAG_DEEP_BUFFER` flag on the `deep_buffer` port (→ `AUDIO_OUTPUT_FLAG_NONE`), alongside the `direct_pcm` fix above. Both patches are applied together, no prompts. **Note:** on the P30 this module turned out to be unnecessary and harmful (crackle, volume) — see the Viper section above.

### 🔢 Module: unique USB serial number
Like G88, ZAQE ships with the generic USB serial `0123456789ABCDEF` by default, which collides with other MTK devices connected to the same computer. The `zaqe_serial_persist.zip` module sets a unique serial on every boot.

### 🔋 Module: whitelist all apps (Doze/background)

Symptom: hi-res audio apps stutter/cut out once the screen turns off.

Cause: standard Android Doze/App Standby throttles network and CPU for background apps not on the whitelist.

The `allapps_doze_whitelist.zip` module adds **every user-installed (non-system) app** to the Doze whitelist and allows background running on every boot — this also covers apps installed later, with no need to whitelist each one by hand.

### 🔊 Module: volume knob (`zaqe_volume_fix.zip`)
The P30 firmware **never drives the DAC's (ES9018) hardware volume** from the Android volume: the knob and keys only change the software volume. The module listens for `volume_changed` events (music stream, `logcat -b events`) and sets the ALSA control `ES9018 Headphone Volume` = index × `MAX` / max. The `MAX` cap (default 60, range 10–100) lives in `/data/adb/zaqe_volume.conf` and is re-read on every change, so it can be changed without a reboot.

### 🧰 Module: tinymix (`zaqe_tinymix.zip`)
A static arm64 build of `tinymix` (TinyALSA, BSD) in `/system/bin`. Handy for inspecting the DAC controls, e.g. `tinymix -D 0 contents`, `tinymix -D 0 set "ES9018 Headphone Volume" 30 30`.

### 🧠 Module: swappiness (`zaqe_swappiness_fix.zip`)
Sets the memory-cgroup swappiness (system 40, apps 50) and keeps `system_server`, `surfaceflinger` and the composer in the `system` group, so the core of the system is not pushed to swap before the apps.

### 📵 Module: modem off + Viper keepalive (`zaqe_modem_viper_keep.zip`)
The P30 has no SIM and no usable modem, and the modem (MD1) crashes and is reset in a loop every ~15 s (`ccci_mdinit` / `gsm0710muxd`), waking the CPU and possibly causing audio stutter. After boot the module stops these services (`gsm0710muxd`, `ccci_mdinit`, `ccci_rpcd`, `volte_md_status`).

Second problem: when Android kills the Viper4Android app (as an "empty" process), MTK blocks its process from being started by a broadcast (`suppress to start process of staticReceiver`), so the effect disappears and the volume suddenly gets louder (Viper's preamp/limiter is gone). The cause is that the Viper process started after boot by its boot receiver is "empty" (no activity or service) and ActivityManager kills it after about 2200 s (in the log `Killing …: empty for …s`). **Note:** Android 12 has no setting to raise that limit (`max_empty_time_millis` does not exist here; the earlier v2 of this module relied on it and it did nothing). The module (v3) exempts the app from standby limits, launches it once after boot (so the process has an activity/service and is not "empty"), and a slow safety net (every 2 min) restarts it if it still dies, logging it to `/data/local/tmp/zaqe_keep.log`. It guards the app of whichever Viper driver module is enabled. Reversible: `touch /data/adb/modules/zaqe_modem_viper_keep/disable`.

### 🔎 The ES9018 DAC — what is known
- The DAC is only powered while playing: the kernel counts active streams and powers it off about a minute after playback stops (matches the I2C `-121` errors while it is off).
- ALSA controls: `ES9018 Headphone Volume`, `Set_Gain_Control` (LOW/HIGH), `Es9018 CLK Divider`, `Set_HIFI_es9018_State`. **There is no digital-filter control.**
- ⚠️ **Do not write to `/proc/es9018*`** — a write panics the kernel (`sscanf` on a user pointer) and reboots the device.

**DSD:** native DSD256 is not possible. The MT6765 SoC only drives PCM over I2S to the ES9018, and the audio HAL only knows the format names `AUDIO_FORMAT_DSD`/`DSD_PCM` (from the audio-policy XML parser) with no DSD handling; HiFi mode (SRAM buffers) only has constants up to 192 kHz. DoP needs a PCM carrier: DSD64 = 176.4 kHz (within reach), DSD128 = 352.8 kHz and DSD256 = 705.6 kHz (out of reach). Conclusion from static analysis of the HAL and audio policy, not from a playback test.

### 🧩 TWRP (recovery) for the P30
A working TWRP 3.7.1 (Android 12), downloadable from the [Release](https://github.com/pmcmal/zaqe-p30/releases/tag/twrp-p30) (`twrp_p30.zip`, two images: no root and with Magisk 30.7). Works: GUI, touch, ADB, `super`, **`/data` with FBE (no password)**, *Reboot -> System*. Not available: MTP (ADB only).
- Flash: `fastboot flash boot_a <image>`. A plain reboot boots Android; TWRP is entered with `adb reboot recovery` (ADB in TWRP after ~40 s).
- A backup ends without the "Failed to unmount /vendor" message (after decrypting, TWRP releases `/vendor`); the message at TWRP start remains, it is cosmetic.
- ⚠️ **Slot B is empty — there is no fallback slot.** If the device does not boot: enter BROM (no volume keys; **Prev + Next while plugging USB**) and use [mtkclient](https://github.com/bkerler/mtkclient): `mtk w boot_a <image>`. `fastboot boot` is ignored by this bootloader.
- Why it was hard (short): the MediaTek `lk` rejects a boot image without an AVB footer; keystore2 needs a VINTF manifest and a mounted `/vendor`; FBE needs the `fscrypt` keyring in the `recovery` process session; after decrypting, TWRP switches USB to MTP and the gadget collapses; and a normal Android boot needs the stock `init` in a recovery-as-boot image. Details and tools: the `twrp-zaqe-p30` repo (private for now).

### 🧭 Complete step-by-step guide (from zero to a working setup)

Order matters. Verify each step before moving on.

**0. Preparation (PC)**
1. Install `adb` and `fastboot` (Android platform-tools). On Windows check `adb devices`.
2. For BROM mode (rescue) you need [mtkclient](https://github.com/bkerler/mtkclient) and the UsbDk driver (**restart the PC** after installing it).
3. On Windows `fastboot` can be invisible: a WinUSB driver (Zadig) plus a `DeviceInterfaceGUIDs` registry entry for the device fixes it.
4. **Make a full backup before anything else** (via mtkclient in BROM mode: `mtk r boot_a boot_a.bin`, `mtk rl <dir>` for all partitions). **Slot B is empty — there is no fallback slot**, so this backup is your only rescue.

**1. Unlock the bootloader** — see "Unlocking the bootloader" above (`fastboot flashing unlock`, confirm with the Back button, first boot takes 2–5 minutes). ⚠️ **It ERASES ALL user data** — the backup has to be done before (step 0).

**2. Root**
1. Take the stock `boot.img` of your firmware (or the dump from your backup: `boot_a.bin`).
2. Put it on the device and patch it in the Magisk app (Install → Select and Patch a File), or use the ready `patched_boot.zip` from this repo (only for the **same** firmware build).
3. Flash: `adb reboot bootloader`, then `fastboot flash boot_a boot_a_patched.img`, `fastboot reboot`.
4. Check: `adb shell su -c id` should return `uid=0(root)`.

**3. Modules — install in this order** (Magisk → Modules → Install from storage), one reboot at the end:
1. `zaqe_serial_persist.zip` (unique USB serial, handy with several devices).
2. `zaqe_tinymix.zip` (tool to inspect the DAC).
3. `zaqe_volume_fix.zip` (the knob drives the ES9018 hardware volume; cap `MAX` in `/data/adb/zaqe_volume.conf`).
4. `zaqe_v4a_own.zip`, **reboot**, then `V4A_RE.apk` (Viper; do not install `zaqe_direct_pcm_fix.zip`).
5. `zaqe_swappiness_fix.zip`, `allapps_doze_whitelist.zip`, `zaqe_jitter_silencer.zip` (stability with the screen off).
6. `zaqe_modem_viper_keep.zip` (stops the modem loop and keeps Viper alive).
7. Optional: `zaqe_debloat_light.zip` (disables unneeded packages and location), `zaqe_audio_rt.zip` (experiment, see below) and `zaqe_audio_logger.zip` (measurement only, changes nothing).

**4. Verification (everything through `adb shell su -c "..."`)**
- Modem stopped: `getprop init.svc.ccci_mdinit` → `stopped`, and `dmesg` no longer collects `MD exception` lines.
- Viper alive: `pidof com.wstxda.viper4android`.
- Effect active while playing: `dumpsys media.audio_flinger | grep "Effect Chains"` — a non-zero chain count means the effect is attached to the session. In my remote test (no headphones, AIMP/Onkyo) I saw 0 chains; I did not settle whether that is normal for that way of starting playback or a real absence of the effect, so **verify with headphones, by ear**.
- DAC hardware volume: `tinymix -D 0 get "ES9018 Headphone Volume"`.
- Underruns (crackles): `dumpsys media.audio_flinger`, the `AudioOut_D` section, the `underruns=` and `raw underrun counters` lines.

**5. When something goes wrong**
- A module gets in the way: `touch /data/adb/modules/<id>/disable` (via `adb shell su -c`) and reboot; or disable it in the Magisk app.
- The device does not boot: BROM (Prev + Next while plugging in USB), then `mtk w boot_a boot_a.bin` from your backup.

### 💡 Tips and findings (things that are not obvious)

- **Modem in a loop.** The device has no SIM, yet the MD1 modem crashes and is reset every ~15 s (`RILMUXD`, `ccci_mdinit`). That wakes the CPU. Stopping the modem services (module `zaqe_modem_viper_keep`) ends the loop; afterwards `vendor.mtk.md1.status` stays at `exception` but nothing resets it any more.
- **MTK blocks process starts by broadcast.** In the log: `suppress to start process of staticReceiver`. When Android kills the Viper4Android app ("empty for …s"), a plain broadcast will not bring it back; only starting an activity (and pressing Back) does.
- **Without Viper the volume jumps.** Viper has a preamp and a limiter; when the effect detaches, the signal goes through raw and is louder. Keep the headphone volume low until you are sure the effect works.
- **`loadavg` around 13 on an idle system is not load.** `top` then shows about 770% idle out of 800%. Most likely kernel threads in D state that count toward the average. Use `top` and `/proc/pressure/*` to judge load.
- **Small mixer buffer.** The main mixer thread `AudioOut_D` (48 kHz) has a 256-frame HAL buffer (about 5 ms). Low latency, but little tolerance for lateness.
- **The mixer thread is not real-time.** `AudioOut_D` runs as a normal CFS thread (`SCHED_OTHER`, nice −19); only `FastMixer` and the HAL `writer` are `SCHED_FIFO` (prio 3). Under CPU load the mixer can be late. The `zaqe_audio_rt` module gives `AudioOut_*` `SCHED_FIFO` prio 2 (experiment; the audible effect is unverified). The toybox syntax is `chrt -f -p PID PRIO`.
- **Audio policy.** `audio_policy_configuration.xml` declares PCM up to 192 kHz and `AUDIO_FORMAT_DSD_PCM` for 88.2/176.4/352.8 kHz, but the HAL has no DSD handling (see below). Do not assume that what is in the XML works.
- **ES9018** is powered only during playback; writing to `/proc/es9018*` panics the kernel.
- **BesLoudness (MTK).** `persist.vendor.audiohal.besloudness_state=1` enables multiband dynamic range control (DRC) and filters in MediaTek's audio path. In `/vendor/etc/audio_param/PlaybackDRC_AudioParam.xml` the `Music` scene has 8 bands with thresholds from −50 to −20 dB and a gain of 3072 (on a 1/256 dB scale that is about +12 dB) for quiet passages, and the `Ring` scene about +24 dB; the headphone compensation (HCF) is zeroed. **This is my interpretation of the parameter names and scales — not verified by ear or measurement**; if it is right, quieter passages of music are boosted, i.e. dynamics are compressed. To test: `setprop persist.vendor.audiohal.besloudness_state 0` and restart `audioserver`, then compare by ear.
- **microSD `read_ahead_kb`** can be changed (`/sys/block/mmcblk1/queue/read_ahead_kb`, root), but a test on a 35 MB FLAC showed no difference (512 KB: 62–66 MB/s, 4096 KB: 61–69 MB/s), so it is not a bottleneck.
- **Measure instead of guessing.** The `zaqe_audio_logger` module writes every 20 s while playing (every 5 min when idle) to `/data/local/tmp/zaqe_audio.log`: underruns, load, CPU frequencies, temperature, memory/swap, Viper state and screen state; and to `/data/local/tmp/zaqe_events.log`: audio warnings, process kills and lmkd. Pull it with `adb pull /data/local/tmp/zaqe_audio.log`.
- **Two MTK devices at once** share the fastboot serial `0123456789ABCDEF`; unplug one before flashing the other.
- **The first boot after unlocking** and every boot show the `orange state` screen (about 5 s delay in `lk`). Removing that delay requires patching `lk` via BROM and is risky — not done.

### 🌐 What else could be squeezed out (from a web survey, not tested on the P30)

The following comes from the module authors' own descriptions; **I did not test them on this device**, so treat it as a list of ideas, not recommendations.
- [Audio misc settings](https://github.com/Magisk-Modules-Alt-Repo/audio-misc-settings) — raises the AudioFlinger resampler quality and disables the effects framework. ⚠️ Disabling the effects framework **breaks Viper4Android**, so this module excludes it.
- [Audio jitter silencer](https://github.com/yzyhk904/audio-jitter-silencer) — raises audioserver's priority (SCHED_FIFO) and tunes buffers. Our `zaqe_jitter_silencer` only does part of it (turns off system adaptations); I did not check the full module for P30 compatibility.
- [Hi-Res Audio](https://awesome.ecosyste.ms/projects/github.com%2Fadivenxnataly%2Fhi-resaudio) (MediaTek) — edits the audio policy to unlock up to 32-bit/192 kHz. The P30 already declares PCM up to 192 kHz, so the gain is doubtful.
- [USB Samplerate Unlocker](https://magisk-web.pages.dev/modules/usb-samplerate-unlocker/) and [Audio samplerate changer](https://magisk-web.pages.dev/modules/audio-samplerate-changer) — for an external USB DAC, not the built-in ES9018.
- "Performance" modules ([Uperf](https://ximitime.com/double-your-android-gaming-performance-with-the-uperf-module-5942/), [PerfMTK](https://awesome.ecosyste.ms/projects/github.com%2FJUANIMAN%2FPerfMTK), [LKT](https://www.github.com/korom42/legendary_kernel_tweaks)) — aimed at games/CPU; PerfMTK targets Mali GPUs while the P35 has a PowerVR, so it may not fit. There is no evidence of a benefit for audio.
- AOSP documentation on the [causes of latency and underruns](https://source.android.com/docs/core/audio/latency/contrib) confirms the causes include CFS scheduling, real-time threads, long interrupt handlers and power management; bigger buffers help at the cost of latency.
- Bit-perfect via [preferred mixer attributes](https://source.android.com/docs/core/audio/preferred-mixer-attr) needs HAL (AIDL) support and mainly applies to USB — not the P30's built-in path (Android 12).

### 🧹 Module: light debloat + location off (`zaqe_debloat_light.zip`)
Disables (for user 0, `pm disable-user`) a short list of packages a DAP does not need: `printservice.recommendation`, `feedback`, `onetimeinitializer`, `partnersetup`, `nearby.halfsheet`, `apps.restore`, `calendar`, `cellbroadcastreceiver`/`cellbroadcastservice` (no SIM), `hotspot2.osulogin`, `mainline.telemetry`, and sets `location_mode=0` (stops the GMS location services). It **does not touch** Google Play Services, the Play Store, WebView, `networkstack`, `permissioncontroller` or the music apps. The list lives in the module's `packages.txt` (one package per line), the result in `/data/local/tmp/zaqe_debloat.log`. Removing the module in Magisk re-enables everything; by hand: `pm enable <package>` and `settings put secure location_mode 3`. Note: disabling the module with a `disable` file does NOT restore the packages.

Measured effect (right after applying): memory usage practically unchanged, since those packages were not running anyway; the gain is mainly fewer wake-ups from location services and telemetry, to be judged with the logger.

### 🎚️ Older 32-bit ViPER4Android drivers: `zaqe_v4a_classic.zip` and `zaqe_v4a_2340.zip`
I had assumed the classic (32-bit) Viper could not work because `audioserver` is 64-bit. That was wrong: effects are loaded by the **32-bit audio HAL service** (`android.hardware.audio.service.mediatek`, `IEffectsFactory 7.0`), so 32-bit `libv4a_fx.so` drivers load fine. Two ready modules (each registers the driver in `audio_effects.xml` under UUID `41d3c987-e6cf-11e3-a88a-11aba5d5c51b`):

| Module | Driver | App |
|---|---|---|
| `zaqe_v4a_classic.zip` | ViPER4Android FX 2.7.2.1, driver 2.5.0.4 (from [ViPER4AndroidRepackaged](https://github.com/programminghoch10/ViPER4AndroidRepackaged)) | `V4A_classic_2.7.2.1.apk` (`com.pittvandewitt.viperfx`) |
| `zaqe_v4a_2340.zip` | ViPER4Android 2.3.4.0 (from [Miyaku/mkv4a-old](https://www.github.com/Miyaku/mkv4a-old)) | `V4A_2.3.4.0_old.apk` (`com.vipercn.mokee.viper4android_v2`) |

**Only one** of the three Viper modules should be enabled (`zaqe_v4a_own`, `zaqe_v4a_classic`, `zaqe_v4a_2340`); add a `disable` file to the others and reboot. To verify: `dumpsys media.audio_flinger | grep -i viper` shows the driver version (`[2.5.0.4]` or `[2.3.4.0]`), and during playback there must be at least "1 Effect Chains". The keepalive module (`zaqe_modem_viper_keep`, v3) picks the app that matches the enabled module by itself. Which one sounds best is a matter of ears; it was not measured.

> **⚠️ Test result for the 2.3.4.0 driver (P30):** the driver loads (`ViPER4Android [2.3.4.0]`) but **does not process audio**: neither the old app (2.4.0.1) nor 2.7.2.1 attach the effect to the output (0 "Effect Chains"), and "Driver status" shows `NEON enabled: No`, `Status: Abnormal`, `Audio format: Unsupported`. The 2.5.0.4 driver (`zaqe_v4a_classic`) under the same conditions gives `NEON: Yes`, `Status: Normal` and "1 Effect Chains". So `zaqe_v4a_classic` is the recommended one; `zaqe_v4a_2340` stays as material for further attempts (e.g. a different `libv4a_fx` build with NEON detection that works on arm64).

### 🔊 Dolby Atmos as an alternative to Viper (`dolby/build_zaqe_dolby.py`)
Dolby Atmos (DAX 1.9.3, 32-bit libraries) **works on the P30** because the effects HAL is 32-bit. For licensing reasons **the Dolby blobs are not in this repo**: the script `dolby/build_zaqe_dolby.py` downloads them from the public module [reiryuki/Dolby-Atmos-Material-Design-Magisk-Module](https://github.com/reiryuki/Dolby-Atmos-Material-Design-Magisk-Module) and assembles `zaqe_dolby.zip` on your computer (Python 3 and internet, no extra packages): `python dolby/build_zaqe_dolby.py`.
1. Flash `zaqe_dolby.zip` in Magisk and reboot. The module registers the `dlb_atmos` effect in `audio_effects.xml`, installs the Atmos app (`com.atmos`) by itself and lifts the hidden-API restriction (`hidden_api_policy=0`) without which the app crashes at start.
2. In the Dolby Atmos app select the **Music** profile and enable the effect. Verification: `dumpsys media.audio_flinger | grep -i dlb` shows the library, and during playback there is "1 Effect Chains".
3. Removing the module reverts the hidden-API settings and uninstalls the app.

**Dolby or Viper, not both.** The modules `zaqe_dolby`, `zaqe_v4a_classic` and `zaqe_v4a_own` each ship their own `audio_effects.xml`, so only the one mounted last is used; two effects at once also means double processing and more CPU, so it is not recommended. To switch, add a `disable` file to the module directory you do not want and reboot. The Viper setup that works: `zaqe_v4a_classic.zip` + `V4A_classic_2.7.2.1.apk` (enable **Legacy mode** in the app; without it the effect does not attach to players that do not announce their audio session, e.g. Onkyo). In my listening Dolby sounded better than Viper 2.7.2.1, but that is one user's subjective opinion.

Known limitations: foobar2000 in AAudio/direct mode bypasses the mixer (bit-perfect), so none of these effects work there; older Viper apps (2.3–2.5) do not process audio on Android 12; when the screen dims the CPU clock can drop briefly (about 1.05 GHz), which may cause short glitches regardless of the effect.

### 🧪 Modules: mixer-priority experiment and logger (`zaqe_audio_rt.zip`, `zaqe_audio_logger.zip`)
`zaqe_audio_rt.zip` (**experimental**) gives the `AudioOut_*` mixer threads real-time `SCHED_FIFO` priority 2 (re-applied every 30 s because the threads are recreated). Rationale: see "The mixer thread is not real-time" above. I have not verified the audible effect; disable it with a `disable` file and a reboot.

`zaqe_audio_logger.zip` is **diagnostic only** — it changes nothing, it just writes measurements to `/data/local/tmp/zaqe_audio.log` and `zaqe_events.log` (described in "Tips and findings").

### Magisk modules in this repo
| File | What it does |
|---|---|
| `zaqe_direct_pcm_fix.zip` | ⚠️ **Not recommended** (crackle/distortion, not needed for Viper). Removes `AUDIO_OUTPUT_FLAG_DIRECT` from `direct_pcm` and neutralizes `deep_buffer` |
| `zaqe_v4a_own.zip` | Registers the ViPER4Android RE 8.0 DSP engine in `audio_effects.xml` (v2; own installer, no MMT Extended) |
| `zaqe_v4a_classic.zip` | Registers the older 32-bit ViPER4Android FX 2.7.2.1 driver (2.5.0.4); instead of `zaqe_v4a_own` |
| `zaqe_v4a_2340.zip` | Registers the ViPER4Android 2.3.4.0 driver; instead of the other Viper modules |
| `dolby/build_zaqe_dolby.py` | Script that builds `zaqe_dolby.zip` (Dolby Atmos) from blobs downloaded from the public module; no blobs in the repo |
| `zaqe_volume_fix.zip` | Knob/keys drive the ES9018 hardware volume (`MAX` cap in `/data/adb/zaqe_volume.conf`) |
| `zaqe_tinymix.zip` | Adds the `tinymix` tool (arm64, BSD) |
| `zaqe_swappiness_fix.zip` | Memory-cgroup swappiness (system 40, apps 50) and `system_server`/`surfaceflinger` kept in the `system` group |
| `zaqe_serial_persist.zip` | Sets a unique USB serial number on every boot |
| `allapps_doze_whitelist.zip` | Whitelists every user app from Doze/background throttling on every boot |
| `zaqe_jitter_silencer.zip` | Turns off adaptive battery / adaptive charging / adaptive connectivity / Wi-Fi suspend on every boot (less audio jitter; own non-interactive equivalent of the G88 module) |
| `zaqe_modem_viper_keep.zip` | Stops the modem reset loop (no SIM) and keeps the Viper4Android process alive (restarts it after a kill, exempts it from standby) |
| `zaqe_audio_rt.zip` | 🧪 Experiment: real-time priority (`SCHED_FIFO` 2) for the `AudioOut_*` mixer threads |
| `zaqe_audio_logger.zip` | Diagnostics only: every 20 s while playing it logs underruns, load, CPU, temperature, memory and Viper state |
| `zaqe_debloat_light.zip` | Disables a short list of unneeded Google/system packages and location (list in `packages.txt`, removing the module restores them) |
| `V4A_RE.apk` | The ViPER4Android RE 8.0 app (`com.wstxda.viper4android`, UI/control for the effect) — must match `zaqe_v4a_own.zip` v2 |
| `V4A_classic_2.7.2.1.apk` | ViPER4Android FX 2.7.2.1 app (`com.pittvandewitt.viperfx`) — for `zaqe_v4a_classic.zip` |
| `V4A_2.3.4.0_old.apk` | Old ViPER4Android app (`com.vipercn.mokee.viper4android_v2`) — for `zaqe_v4a_2340.zip` |
| `patched_boot.zip` | `boot_a_patched.img` — Magisk-patched boot (Android 12, stock P30, 4 GB). Only fits the same firmware build; flash with `fastboot flash boot_a boot_a_patched.img` |

Install modules: Magisk → Modules → Install from storage → pick the `.zip` file → reboot. Install the APK like any normal app.

---

> **💡 Tip**
>
> ☕ If I helped, give me a tip, I spent several evenings on it :) https://tipped.pl/pmcmalec

---

</details>

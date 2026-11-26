# DAP ZAQE P30 - Root, DAC fix i mody audio

![Logo](logo.png)

[![Stars](https://img.shields.io/github/stars/pmcmal/zaqe-p30?style=social)](https://github.com/pmcmal/zaqe-p30)

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

> ⚠️ **Modyfikacje na własną odpowiedzialność.** Zrób kopię zapasową przed rozpoczęciem — patrz również poradnik rootowania w [oilsky-g88](https://github.com/pmcmal/oilsky-g88). ⚠️

---

<details>
<summary><h2>🇵🇱 Polska wersja (kliknij aby rozwinąć)</h2></summary>


Repozytorium modów dla odtwarzacza muzyki ZAQE P30 (DAP): root Magiskiem, naprawa obsługi DAC (ES9018) i moduły Magiska. Siostrzane repo: [oilsky-g88](https://github.com/pmcmal/oilsky-g88) — ten sam segment urządzeń, ten sam DAC, wiele fixów przenosi się 1:1.

### 📋 Spis treści
- Specyfikacja urządzenia
- Root Magiskiem
- 🎧 Fix DAC / Viper4Android (direct_pcm offload bypass)
- 🔢 Moduł: unikalny numer seryjny USB
- Moduły Magiska w tym repo

### Specyfikacja urządzenia
- Chipset: MediaTek MT6765
- Android 12 (SDK 31)
- DAC: **ES9018** (ten sam co w Oilsky G88)
- Dedykowana ścieżka audio: `ro.vendor.mtk_hifiaudio_support=1`

### ⚡ Odblokowanie bootloadera

> ⚠️ **Odblokowanie bootloadera czyści dane użytkownika.** Zrób kopię zapasową przed rozpoczęciem. Zrzutu `userdata.img` nigdy nie wrzucaj do publicznego repo (konta, hasła, wiadomości).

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

### 🎧 Fix DAC / Viper4Android (direct_pcm offload bypass)

Objaw: DAC (ES9018) nie brzmi jak w oryginale, Viper4Android/EQ nie ma żadnego efektu na dźwięk.

Przyczyna: w `/vendor/etc/audio_policy_configuration.xml` port `direct_pcm` ma flagę `AUDIO_OUTPUT_FLAG_DIRECT` — audio idzie bezpośrednio do DSP z pominięciem frameworka audio Androida (offload), więc żadne przetwarzanie software'owe (w tym V4A) nie ma wpływu na dźwięk. Dokładnie ten sam problem i fix jak w [oilsky-g88](https://github.com/pmcmal/oilsky-g88#️-konfiguracja-dla-przetwornika-ess9018-dac).

**Fix (w pełni własna, nieinteraktywna instalacja — bez OverlayFS/ACP/AML z Magisk Repo):**
1. Zainstaluj `zaqe_direct_pcm_fix.zip` (w tym repo) — zdejmuje `AUDIO_OUTPUT_FLAG_DIRECT` z `direct_pcm` i neutralizuje flagę `deep_buffer` (własny zamiennik logiki ACP, patrz niżej).
2. Zainstaluj `zaqe_v4a_own.zip` (w tym repo) — rejestruje silnik DSP ViPER4Android RE (`libv4a_re.so`, obie architektury) w `audio_effects.xml`, własny instalator (bez frameworka MMT Extended).
3. Zrestartuj urządzenie.
4. Zainstaluj `V4A_RE.apk` (w tym repo).
5. Otwórz aplikację ViPER4Android → ikona koła zębatego (ustawienia) → włącz **tryb legacy** (pierwsza opcja).

**Sprawdzone, nieistotne dla tego problemu** (więc pomiń przy debugowaniu podobnych urządzeń): liczba kroków głośności (`indexMax` w `audio_policy_engine_stream_volumes.xml`) i wykrywanie impedancji słuchawek (`HpImpedance_AudioParam.xml`) — identyczne na działającym G88 i niedziałającym ZAQE, więc nie są przyczyną.

### 🛠️ Własny zamiennik ACP (bez interakcji fizycznej)

Moduł `acp.zip` (Audio Compatibility Patch) z [oilsky-g88](https://github.com/pmcmal/oilsky-g88) wymaga podczas instalacji wciśnięcia klawisza głośności w ciągu kilku sekund (potwierdzenie wyboru przez `chooseport`), co nie działa przy instalacji zdalnej (np. przez adb bez fizycznego dostępu). Moduł `zaqe_direct_pcm_fix.zip` w tym repo zawiera więc **własną, w pełni nieinteraktywną reimplementację** kluczowej części logiki ACP ("Patch - nowa logika"): neutralizuje flagę `AUDIO_OUTPUT_FLAG_DEEP_BUFFER` na porcie `deep_buffer` (→ `AUDIO_OUTPUT_FLAG_NONE`), obok już opisanego fixu `direct_pcm`. Oba patche są stosowane razem, bez żadnych promptów.

### 🔢 Moduł: unikalny numer seryjny USB
Tak jak G88, ZAQE ma domyślnie generyczny numer seryjny USB `0123456789ABCDEF`, który koliduje z innymi urządzeniami MTK podłączonymi do tego samego komputera. Moduł `zaqe_serial_persist.zip` ustawia unikalny serial przy każdym boocie.

### 🔋 Moduł: whitelisting wszystkich aplikacji (Doze/tło)

Objaw: dźwięk w aplikacjach muzycznych (hi-res) tnie się / zacina po zgaszeniu ekranu.

Przyczyna: standardowy mechanizm Android Doze/App Standby ogranicza sieć i CPU aplikacjom w tle, które nie są na białej liście.

Moduł `allapps_doze_whitelist.zip` przy każdym starcie systemu dodaje **wszystkie zainstalowane aplikacje użytkownika** (nie systemowe) do whitelisty Doze i zezwala im działać w tle (`RUN_IN_BACKGROUND`/`RUN_ANY_IN_BACKGROUND`) — obejmuje to też aplikacje instalowane później, bez potrzeby ręcznego dodawania każdej z osobna.

### Moduły Magiska w tym repo
| Plik | Co robi |
|---|---|
| `zaqe_direct_pcm_fix.zip` | Zdejmuje flagę `AUDIO_OUTPUT_FLAG_DIRECT` z `direct_pcm` i neutralizuje flagę `deep_buffer` (własny zamiennik ACP) |
| `zaqe_v4a_own.zip` | Rejestruje silnik DSP ViPER4Android RE w `audio_effects.xml` (własny instalator, bez MMT Extended) |
| `zaqe_serial_persist.zip` | Ustawia unikalny numer seryjny USB przy każdym boocie |
| `allapps_doze_whitelist.zip` | Whitelistuje wszystkie aplikacje użytkownika z Doze/tła przy każdym boocie |
| `zaqe_jitter_silencer.zip` | Wyłącza adaptive battery / adaptive charging / adaptive connectivity / Wi-Fi suspend przy każdym boocie (mniej jittera audio; własny, nieinteraktywny odpowiednik modułu z G88) |
| `V4A_RE.apk` | Aplikacja ViPER4Android RE (UI/sterowanie efektem) |
| `patched_boot.zip` | `boot_a_patched.img` — boot spatchowany Magiskiem (Android 12, stock P30, 4 GB). Pasuje tylko do tego samego buildu firmware; flash: `fastboot flash boot_a boot_a_patched.img` |

Instalacja modułów: Magisk → Moduły → Zainstaluj z pamięci → wybierz plik `.zip` → reboot. APK instaluje się normalnie jak każda aplikacja.

</details>

---

<details open>
<summary><h2>🇬🇧 English version (click to collapse)</h2></summary>

# DAP ZAQE P30 - Root, DAC fix and audio mods

Mod repository for the ZAQE P30 music player (DAP): Magisk root, DAC fix (ES9018) and Magisk modules. Sister repo: [oilsky-g88](https://github.com/pmcmal/oilsky-g88) — same device segment, same DAC, many fixes port over 1:1.

### Device spec
- Chipset: MediaTek MT6765
- Android 12 (SDK 31)
- DAC: **ES9018** (same as Oilsky G88)
- Dedicated audio path: `ro.vendor.mtk_hifiaudio_support=1`

### ⚡ Unlocking the bootloader

> ⚠️ **Unlocking the bootloader wipes user data.** Back up first. Never publish a `userdata.img` dump to a public repo (accounts, passwords, messages).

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

### 🎧 DAC / Viper4Android fix (direct_pcm offload bypass)

Symptom: the DAC (ES9018) doesn't sound like the original, Viper4Android/EQ has no effect on the sound.

Cause: in `/vendor/etc/audio_policy_configuration.xml`, the `direct_pcm` port has the `AUDIO_OUTPUT_FLAG_DIRECT` flag — audio goes straight to the DSP, bypassing the Android audio framework (offload), so no software processing (including V4A) can touch it. Same exact issue and fix as in [oilsky-g88](https://github.com/pmcmal/oilsky-g88).

**Fix (fully own, non-interactive install — no OverlayFS/ACP/AML from Magisk Repo):**
1. Install `zaqe_direct_pcm_fix.zip` (in this repo) — removes `AUDIO_OUTPUT_FLAG_DIRECT` from `direct_pcm` and neutralizes the `deep_buffer` flag (own replacement for ACP's patch logic, see below).
2. Install `zaqe_v4a_own.zip` (in this repo) — registers the ViPER4Android RE DSP engine (`libv4a_re.so`, both ABIs) in `audio_effects.xml`, own installer (no MMT Extended framework).
3. Reboot.
4. Install `V4A_RE.apk` (in this repo).
5. Open the ViPER4Android app → gear icon (settings) → enable **legacy mode** (first option).

**Checked and ruled out** (so skip these when debugging similar devices): volume step count (`indexMax` in `audio_policy_engine_stream_volumes.xml`) and headphone impedance detection (`HpImpedance_AudioParam.xml`) — identical on the working G88 and the broken ZAQE, so not the cause.

### 🛠️ Own ACP replacement (no physical interaction needed)

The `acp.zip` (Audio Compatibility Patch) module from [oilsky-g88](https://github.com/pmcmal/oilsky-g88) requires pressing a volume key within a few seconds during install (`chooseport` confirmation), which doesn't work for remote installs (e.g. via adb with no physical access). The `zaqe_direct_pcm_fix.zip` module in this repo instead ships a **fully non-interactive reimplementation** of ACP's key logic ("Patch - new logic"): it neutralizes the `AUDIO_OUTPUT_FLAG_DEEP_BUFFER` flag on the `deep_buffer` port (→ `AUDIO_OUTPUT_FLAG_NONE`), alongside the `direct_pcm` fix above. Both patches are applied together, no prompts.

### 🔢 Module: unique USB serial number
Like G88, ZAQE ships with the generic USB serial `0123456789ABCDEF` by default, which collides with other MTK devices connected to the same computer. The `zaqe_serial_persist.zip` module sets a unique serial on every boot.

### 🔋 Module: whitelist all apps (Doze/background)

Symptom: hi-res audio apps stutter/cut out once the screen turns off.

Cause: standard Android Doze/App Standby throttles network and CPU for background apps not on the whitelist.

The `allapps_doze_whitelist.zip` module adds **every user-installed (non-system) app** to the Doze whitelist and allows background running on every boot — this also covers apps installed later, with no need to whitelist each one by hand.

### Magisk modules in this repo
| File | What it does |
|---|---|
| `zaqe_direct_pcm_fix.zip` | Removes `AUDIO_OUTPUT_FLAG_DIRECT` from `direct_pcm` and neutralizes the `deep_buffer` flag (own ACP replacement) |
| `zaqe_v4a_own.zip` | Registers the ViPER4Android RE DSP engine in `audio_effects.xml` (own installer, no MMT Extended) |
| `zaqe_serial_persist.zip` | Sets a unique USB serial number on every boot |
| `allapps_doze_whitelist.zip` | Whitelists every user app from Doze/background throttling on every boot |
| `zaqe_jitter_silencer.zip` | Turns off adaptive battery / adaptive charging / adaptive connectivity / Wi-Fi suspend on every boot (less audio jitter; own non-interactive equivalent of the G88 module) |
| `V4A_RE.apk` | The ViPER4Android RE app (UI/control for the effect) |
| `patched_boot.zip` | `boot_a_patched.img` — Magisk-patched boot (Android 12, stock P30, 4 GB). Only fits the same firmware build; flash with `fastboot flash boot_a boot_a_patched.img` |

Install modules: Magisk → Modules → Install from storage → pick the `.zip` file → reboot. Install the APK like any normal app.

</details>

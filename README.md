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

### Root Magiskiem
Urządzenie rootowane standardowo: spatchowanie `boot.img` Magiskiem i flash przez fastboot (ten sam proces co opisany w repo [oilsky-g88](https://github.com/pmcmal/oilsky-g88#️-poradnik-rootowania-magiskiem-firmware-stockowy) — identyczny chipset MT6765).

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

### Moduły Magiska w tym repo
| Plik | Co robi |
|---|---|
| `zaqe_direct_pcm_fix.zip` | Zdejmuje flagę `AUDIO_OUTPUT_FLAG_DIRECT` z `direct_pcm` i neutralizuje flagę `deep_buffer` (własny zamiennik ACP) |
| `zaqe_v4a_own.zip` | Rejestruje silnik DSP ViPER4Android RE w `audio_effects.xml` (własny instalator, bez MMT Extended) |
| `zaqe_serial_persist.zip` | Ustawia unikalny numer seryjny USB przy każdym boocie |
| `V4A_RE.apk` | Aplikacja ViPER4Android RE (UI/sterowanie efektem) |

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

### Magisk modules in this repo
| File | What it does |
|---|---|
| `zaqe_direct_pcm_fix.zip` | Removes `AUDIO_OUTPUT_FLAG_DIRECT` from `direct_pcm` and neutralizes the `deep_buffer` flag (own ACP replacement) |
| `zaqe_v4a_own.zip` | Registers the ViPER4Android RE DSP engine in `audio_effects.xml` (own installer, no MMT Extended) |
| `zaqe_serial_persist.zip` | Sets a unique USB serial number on every boot |
| `V4A_RE.apk` | The ViPER4Android RE app (UI/control for the effect) |

Install modules: Magisk → Modules → Install from storage → pick the `.zip` file → reboot. Install the APK like any normal app.

</details>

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

**Fix:**
1. Usunąć `AUDIO_OUTPUT_FLAG_DIRECT` z `mixPort name="direct_pcm"` (flags="") w `audio_policy_configuration.xml`.
2. Usunąć `direct_pcm` z list `sources` w routach.
3. Zainstalować moduł `zaqe_direct_pcm_fix.zip` (w tym repo) zamiast ręcznej edycji — robi to automatycznie przez systemless overlay Magiska.
4. Doinstalować Viper4Android (patrz poradnik w [oilsky-g88](https://github.com/pmcmal/oilsky-g88#-instalacja-viper4android) — te same pliki/kroki, ten sam DAC).

**Sprawdzone, nieistotne dla tego problemu** (więc pomiń przy debugowaniu podobnych urządzeń): liczba kroków głośności (`indexMax` w `audio_policy_engine_stream_volumes.xml`) i wykrywanie impedancji słuchawek (`HpImpedance_AudioParam.xml`) — identyczne na działającym G88 i niedziałającym ZAQE, więc nie są przyczyną.

### 🔢 Moduł: unikalny numer seryjny USB
Tak jak G88, ZAQE ma domyślnie generyczny numer seryjny USB `0123456789ABCDEF`, który koliduje z innymi urządzeniami MTK podłączonymi do tego samego komputera. Moduł `zaqe_serial_persist.zip` ustawia unikalny serial przy każdym boocie.

### Moduły Magiska w tym repo
| Plik | Co robi |
|---|---|
| `zaqe_direct_pcm_fix.zip` | Zdejmuje flagę `AUDIO_OUTPUT_FLAG_DIRECT` z `direct_pcm`, odblokowując Viper4Android/DAC |
| `zaqe_serial_persist.zip` | Ustawia unikalny numer seryjny USB przy każdym boocie |

Instalacja: Magisk → Moduły → Zainstaluj z pamięci → wybierz plik `.zip` → reboot.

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

**Fix:**
1. Remove `AUDIO_OUTPUT_FLAG_DIRECT` from `mixPort name="direct_pcm"` (flags="") in `audio_policy_configuration.xml`.
2. Remove `direct_pcm` from the route `sources` lists.
3. Install the `zaqe_direct_pcm_fix.zip` module (in this repo) instead of manual editing — applies it automatically via a Magisk systemless overlay.
4. Install Viper4Android (see the guide in [oilsky-g88](https://github.com/pmcmal/oilsky-g88) — same files/steps, same DAC).

**Checked and ruled out** (so skip these when debugging similar devices): volume step count (`indexMax` in `audio_policy_engine_stream_volumes.xml`) and headphone impedance detection (`HpImpedance_AudioParam.xml`) — identical on the working G88 and the broken ZAQE, so not the cause.

### 🔢 Module: unique USB serial number
Like G88, ZAQE ships with the generic USB serial `0123456789ABCDEF` by default, which collides with other MTK devices connected to the same computer. The `zaqe_serial_persist.zip` module sets a unique serial on every boot.

### Magisk modules in this repo
| File | What it does |
|---|---|
| `zaqe_direct_pcm_fix.zip` | Removes the `AUDIO_OUTPUT_FLAG_DIRECT` flag from `direct_pcm`, unlocking Viper4Android/DAC processing |
| `zaqe_serial_persist.zip` | Sets a unique USB serial number on every boot |

Install: Magisk → Modules → Install from storage → pick the `.zip` file → reboot.

</details>

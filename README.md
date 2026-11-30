# DAP ZAQE P30 - Root, DAC fix i mody audio

![Logo](logo.png)

[![Stars](https://img.shields.io/github/stars/pmcmal/zaqe-p30?style=social)](https://github.com/pmcmal/zaqe-p30)

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

> [!TIP]
> ☕ Jeśli pomogłem, postaw mi kawę, poświęciłem na to kilka wieczorów :) https://tipped.pl/pmcmalec
>
> ☕ If I helped, give me a tip, I spent several evenings on it :) https://tipped.pl/pmcmalec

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
- Moduły Magiska w tym repo

### Specyfikacja urządzenia
- Chipset: MediaTek MT6765 (platforma `k62v1_64_bsp`; bootloader raportuje `MT6762V/WR`)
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

Drugi problem: gdy Android zabije aplikację Viper4Android (jako „pustą"), MTK blokuje start jej procesu przez broadcast (`suppress to start process of staticReceiver`), więc efekt znika, a głośność nagle rośnie (znika preamp/limiter Vipera). Moduł wyłącza aplikację z ograniczeń oszczędzania, ustawia jej niski `oom_score_adj` i co 20 s sprawdza, czy proces żyje — jeśli nie, uruchamia go ponownie (start aktywności i powrót). Odwracalny: `touch /data/adb/modules/zaqe_modem_viper_keep/disable`.

### 🔎 DAC ES9018 — co wiadomo
- DAC jest zasilany tylko podczas odtwarzania: jądro zlicza aktywne strumienie i wyłącza go ok. minutę po zatrzymaniu (zgodne z błędami I2C `-121` przy zgaszonym DAC).
- Kontrolki ALSA: `ES9018 Headphone Volume`, `Set_Gain_Control` (LOW/HIGH), `Es9018 CLK Divider`, `Set_HIFI_es9018_State`. **Brak kontrolki filtra cyfrowego.**
- ⚠️ **Nie zapisuj do `/proc/es9018*`** — zapis wywołuje panic jądra (`sscanf` na wskaźniku użytkownika) i restart urządzenia.

**DSD:** natywne DSD256 nie jest możliwe. SoC MT6765 wyprowadza do ES9018 tylko PCM przez I2S, a HAL audio zna tylko nazwy formatów `AUDIO_FORMAT_DSD`/`DSD_PCM` (z parsera XML polityki audio), bez żadnej obsługi DSD; tryb HiFi (bufory SRAM) ma stałe tylko do 192 kHz. DoP wymaga nośnika PCM: DSD64 = 176,4 kHz (w zasięgu), DSD128 = 352,8 kHz i DSD256 = 705,6 kHz (poza zasięgiem). Wniosek z analizy statycznej HAL i polityki audio, bez testu odtwarzania.

### 🧩 TWRP (recovery) dla P30
Działający TWRP 3.7.1 (Android 12), do pobrania w [Release](https://github.com/pmcmal/zaqe-p30/releases/tag/twrp-p30) (`twrp_p30.zip`, dwa obrazy: bez roota i z Magiskiem 30.7). Działa: GUI, dotyk, ADB, `super`, **`/data` z FBE (bez hasła)**, *Reboot → System*. Nie działa: MTP (tylko ADB).
- Wgranie: `fastboot flash boot_a <obraz>`. Zwykły restart uruchamia Androida, a TWRP wchodzi przez `adb reboot recovery` (ADB w TWRP po ok. 40 s).
- ⚠️ **Slot B jest pusty — nie ma slotu zapasowego.** Gdy urządzenie nie wstaje: wejście w BROM (brak klawiszy głośności; **Prev + Next przy wpinaniu USB**) i [mtkclient](https://github.com/bkerler/mtkclient): `mtk w boot_a <obraz>`. `fastboot boot` jest ignorowane przez ten bootloader.
- Dlaczego to było trudne (skrót): MediaTekowy `lk` odrzuca obraz boot bez stopki AVB; keystore2 wymaga manifestu VINTF i zamontowanego `/vendor`; FBE wymaga keyringa `fscrypt` w sesji procesu `recovery`; po odszyfrowaniu TWRP przełącza USB na MTP i gadżet się rozpada; a normalny start Androida wymaga stockowego `init` w obrazie recovery-as-boot. Szczegóły i narzędzia: repo `twrp-zaqe-p30` (na razie prywatne).

### Moduły Magiska w tym repo
| Plik | Co robi |
|---|---|
| `zaqe_direct_pcm_fix.zip` | ⚠️ **Niezalecany** (trzaski/przester, nie jest potrzebny do Vipera). Zdejmuje flagę `AUDIO_OUTPUT_FLAG_DIRECT` z `direct_pcm` i neutralizuje `deep_buffer` |
| `zaqe_v4a_own.zip` | Rejestruje silnik DSP ViPER4Android RE 8.0 w `audio_effects.xml` (v2; własny instalator, bez MMT Extended) |
| `zaqe_volume_fix.zip` | Gałka/klawisze sterują sprzętową głośnością ES9018 (limit `MAX` w `/data/adb/zaqe_volume.conf`) |
| `zaqe_tinymix.zip` | Dodaje narzędzie `tinymix` (arm64, BSD) |
| `zaqe_swappiness_fix.zip` | Swappiness grup pamięci (system 40, aplikacje 50) i `system_server`/`surfaceflinger` w grupie `system` |
| `zaqe_serial_persist.zip` | Ustawia unikalny numer seryjny USB przy każdym boocie |
| `allapps_doze_whitelist.zip` | Whitelistuje wszystkie aplikacje użytkownika z Doze/tła przy każdym boocie |
| `zaqe_jitter_silencer.zip` | Wyłącza adaptive battery / adaptive charging / adaptive connectivity / Wi-Fi suspend przy każdym boocie (mniej jittera audio; własny, nieinteraktywny odpowiednik modułu z G88) |
| `zaqe_modem_viper_keep.zip` | Zatrzymuje pętlę resetów modemu (brak SIM) i pilnuje procesu Viper4Android (wznawia po zabiciu, wyłącza z oszczędzania) |
| `V4A_RE.apk` | Aplikacja ViPER4Android RE 8.0 (`com.wstxda.viper4android`, UI/sterowanie efektem) — musi pasować do `zaqe_v4a_own.zip` v2 |
| `patched_boot.zip` | `boot_a_patched.img` — boot spatchowany Magiskiem (Android 12, stock P30, 4 GB). Pasuje tylko do tego samego buildu firmware; flash: `fastboot flash boot_a boot_a_patched.img` |

Instalacja modułów: Magisk → Moduły → Zainstaluj z pamięci → wybierz plik `.zip` → reboot. APK instaluje się normalnie jak każda aplikacja.

---

> [!TIP]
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

Second problem: when Android kills the Viper4Android app (as an "empty" process), MTK blocks its process from being started by a broadcast (`suppress to start process of staticReceiver`), so the effect disappears and the volume suddenly gets louder (Viper's preamp/limiter is gone). The module exempts the app from standby limits, gives it a low `oom_score_adj`, and every 20 s checks that the process is alive — if not, it starts it again (launches the activity and goes back). Reversible: `touch /data/adb/modules/zaqe_modem_viper_keep/disable`.

### 🔎 The ES9018 DAC — what is known
- The DAC is only powered while playing: the kernel counts active streams and powers it off about a minute after playback stops (matches the I2C `-121` errors while it is off).
- ALSA controls: `ES9018 Headphone Volume`, `Set_Gain_Control` (LOW/HIGH), `Es9018 CLK Divider`, `Set_HIFI_es9018_State`. **There is no digital-filter control.**
- ⚠️ **Do not write to `/proc/es9018*`** — a write panics the kernel (`sscanf` on a user pointer) and reboots the device.

**DSD:** native DSD256 is not possible. The MT6765 SoC only drives PCM over I2S to the ES9018, and the audio HAL only knows the format names `AUDIO_FORMAT_DSD`/`DSD_PCM` (from the audio-policy XML parser) with no DSD handling; HiFi mode (SRAM buffers) only has constants up to 192 kHz. DoP needs a PCM carrier: DSD64 = 176.4 kHz (within reach), DSD128 = 352.8 kHz and DSD256 = 705.6 kHz (out of reach). Conclusion from static analysis of the HAL and audio policy, not from a playback test.

### 🧩 TWRP (recovery) for the P30
A working TWRP 3.7.1 (Android 12), downloadable from the [Release](https://github.com/pmcmal/zaqe-p30/releases/tag/twrp-p30) (`twrp_p30.zip`, two images: no root and with Magisk 30.7). Works: GUI, touch, ADB, `super`, **`/data` with FBE (no password)**, *Reboot -> System*. Not available: MTP (ADB only).
- Flash: `fastboot flash boot_a <image>`. A plain reboot boots Android; TWRP is entered with `adb reboot recovery` (ADB in TWRP after ~40 s).
- ⚠️ **Slot B is empty — there is no fallback slot.** If the device does not boot: enter BROM (no volume keys; **Prev + Next while plugging USB**) and use [mtkclient](https://github.com/bkerler/mtkclient): `mtk w boot_a <image>`. `fastboot boot` is ignored by this bootloader.
- Why it was hard (short): the MediaTek `lk` rejects a boot image without an AVB footer; keystore2 needs a VINTF manifest and a mounted `/vendor`; FBE needs the `fscrypt` keyring in the `recovery` process session; after decrypting, TWRP switches USB to MTP and the gadget collapses; and a normal Android boot needs the stock `init` in a recovery-as-boot image. Details and tools: the `twrp-zaqe-p30` repo (private for now).

### Magisk modules in this repo
| File | What it does |
|---|---|
| `zaqe_direct_pcm_fix.zip` | ⚠️ **Not recommended** (crackle/distortion, not needed for Viper). Removes `AUDIO_OUTPUT_FLAG_DIRECT` from `direct_pcm` and neutralizes `deep_buffer` |
| `zaqe_v4a_own.zip` | Registers the ViPER4Android RE 8.0 DSP engine in `audio_effects.xml` (v2; own installer, no MMT Extended) |
| `zaqe_volume_fix.zip` | Knob/keys drive the ES9018 hardware volume (`MAX` cap in `/data/adb/zaqe_volume.conf`) |
| `zaqe_tinymix.zip` | Adds the `tinymix` tool (arm64, BSD) |
| `zaqe_swappiness_fix.zip` | Memory-cgroup swappiness (system 40, apps 50) and `system_server`/`surfaceflinger` kept in the `system` group |
| `zaqe_serial_persist.zip` | Sets a unique USB serial number on every boot |
| `allapps_doze_whitelist.zip` | Whitelists every user app from Doze/background throttling on every boot |
| `zaqe_jitter_silencer.zip` | Turns off adaptive battery / adaptive charging / adaptive connectivity / Wi-Fi suspend on every boot (less audio jitter; own non-interactive equivalent of the G88 module) |
| `zaqe_modem_viper_keep.zip` | Stops the modem reset loop (no SIM) and keeps the Viper4Android process alive (restarts it after a kill, exempts it from standby) |
| `V4A_RE.apk` | The ViPER4Android RE 8.0 app (`com.wstxda.viper4android`, UI/control for the effect) — must match `zaqe_v4a_own.zip` v2 |
| `patched_boot.zip` | `boot_a_patched.img` — Magisk-patched boot (Android 12, stock P30, 4 GB). Only fits the same firmware build; flash with `fastboot flash boot_a boot_a_patched.img` |

Install modules: Magisk → Modules → Install from storage → pick the `.zip` file → reboot. Install the APK like any normal app.

---

> [!TIP]
> ☕ If I helped, give me a tip, I spent several evenings on it :) https://tipped.pl/pmcmalec

---

</details>

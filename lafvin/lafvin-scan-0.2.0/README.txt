# LAFVIN passive timing scan — lafvin-scan-0.2.0

Μόνο για τη **LAFVIN ESP32-WROOM-32E**, TX25/RX26, όχι για P4/10.1 ή S3.
Μόνο listen-only: καμία εκπομπή CAN, ACK ή ECU request. Χωρίς Wi-Fi/οθόνη.
Ακολουθεί το monitor0.1.0 που στη φυσική δοκιμή έλαβε23ID αλλά είχε bus errors.
Η νέα σάρωση χρειάζεται φυσική δοκιμή· δεν δηλώνεται ως λύση πριν τα αποτελέσματα.

## Εγκατάσταση και χρήση

1. Με CANH/CANL αποσυνδεδεμένα, άνοιξε https://espressif.github.io/esptool-js/.
2. Γράψε **lafvin-can-scan-usb.bin** στη διεύθυνση **0x0**, Erase All OFF.
3. Με τροφοδοσίες κλειστές σύνδεσε το module στο επιβεβαιωμένο powertrain CAN:
   H→H, L→L, κοινό GND. **Termination OFF** στο ήδη τερματισμένο όχημα.
4. Οι συνδέσεις παραμένουν: module VCC→αποκλειστικό3V3 της LAFVIN,
   GND→GND, TX→signalS25, RX→signalS26, SLNT→GND. Αφορά το συγκεκριμένο
   TJA1051T/3 module με την ένδειξη3–5V Vin/logic w/5V boost.
5. Άνοιξε διακόπτη αυτοκινήτου και USB monitor στα **115200 baud,8N1**.
   Πάτησε RST: η εφαρμογή περιμένει5δευτερόλεπτα και μετά ζωντανή κίνηση CAN.
6. Κράτησε σταθερή την κατάσταση του οχήματος, με ανοιχτό διακόπτη και χωρίς
   Autel/άλλες ενέργειες κατά τη σάρωση. Χρειάζονται περίπου **9λεπτά**.

Δεν χρειάζεται START. Αν γράφει WAIT_FOR_CAN, δεν ξεκίνησε ακόμη η σάρωση:
περιμένει αρκετή κίνηση και τα τέσσερα γνωστά ID280/288/380/1A0.
Αποσυνδεδεμένο/ανενεργό δίκτυο δεν κατατάσσεται ως τέλειος χρονισμός.

## Ακριβές εύρος

Όλοι οι **102** ακριβείς συνδυασμοί **500000bit/s** που επιτρέπουν οι
παράμετροι του classic ESP32 TWAI με **APB80MHz και μονή δειγματοληψία**:

- BRP άρτιος2–128, TSEG1=1–16, TSEG2=1–8, SJW=1–4 και SJW≤TSEG2.
- Ακριβώς `BRP*(1+TSEG1+TSEG2)=160`. Οι πραγματικοί διαιρέτες είναι8/10/16/20/32/40.
- Τα μεγαλύτερα BRP ούτε στις νεότερες ESP32 revisions επιτρέπουν500k με
  τουλάχιστον3 χρονικά βήματα. PROP_SEG=0 στη legacy API του συγκεκριμένου ελεγκτή.
- Το εύρος περιλαμβάνει τις γνώριμες23 ρυθμίσεις20TQ και όλους τους άλλους
  έγκυρους αριθμούςTQ/θέσεις δείγματος/SJW, όχι μόνο60–85%.
- Δεν συγκρίνεται triple sampling ούτε άλλα bitrate/clock sources.

Πηγή ορίων: ESP-IDF5.5.3 `hal/esp32/include/hal/twai_ll.h`,
`hal/include/hal/twai_types_deprecated.h` και επίσημη τεκμηρίωση TWAI
https://docs.espressif.com/projects/esp-idf/en/v5.5.3/esp32/api-reference/peripherals/twai.html.

## Στάδια και κατάταξη

1. `AUTO SCAN1/102…102/102`:3δευτερόλεπτα ανά ρύθμιση, με250ms αρχική
   προσαρμογή που εξαιρείται από τη μέτρηση. Όλες οι ρυθμίσεις δοκιμάζονται.
2. `COARSE RANKING`: παρατίθενται όλα τα αποτελέσματα, όχι μόνο ο νικητής.
3. `VERIFY`: οι έξι καλύτερες ρυθμίσεις ελέγχονται10δευτερόλεπτα η καθεμία
   και ξανά10δευτερόλεπτα με αντίστροφη σειρά. Αν υπάρχουν λιγότερες κατάλληλες,
   εξετάζονται όσες υπάρχουν. Ο επανέλεγχος δεν μεταφέρει τα coarse errors.
4. `VERIFIED RANKING`, έπειτα `FINAL_VERIFY`: η καλύτερη επιλογή ελέγχεται60s.
5. `SCAN COMPLETE / BEST_MEASURED`: πλήρεις παράμετροι και αποτέλεσμα.
6. `LOCKED_MONITOR`: συνεχής ακρόαση στην επιλεγμένη ρύθμιση, με αναφορές ανά
   δευτερόλεπτο και σύνοψη ανά60s. Δεν ξανασαρώνει ούτε αποθηκεύει timing στηNVS.

Επιλεξιμότητα: κάθε παράθυρο απαιτεί ενεργό ελεγκτή/API, τουλάχιστον500msg/s
και20msg/s από ΚΑΘΕ γνωστό ID. Κατόπιν απαιτείται τουλάχιστον85% του καλύτερου
μετρημένου ρυθμού συνολικά ΚΑΙ ανά γνωστό ID. Έτσι μικρή/μερική λήψη με μηδέν
errors δεν νικά πλήρη λήψη. Αν η κατάσταση του οχήματος αλλάξει, η σύγκριση
δεν είναι ελεγχόμενη και χρειάζεται νέο τεστ μεRST.

Κατάταξη κατά σειρά: απώλειες/invalid ανά χρόνο, bus errors ανά χρόνο, χειρότερο
δευτερόλεπτο errors. Σε ισοπαλία προτιμάται το κέντρο συνεχούς καθαρής περιοχής
γειτονικώνSP με ίδιοBRP/SJW, περισσότεραTQ, εγγύτητα σεSP75% καιSJW3.
Οι τελευταίες επιλογές είναι κριτήρια ισοπαλίας, όχι απόδειξη υπεροχής τουSJW3.
Αρκετές ρυθμίσεις μπορεί να είναι ισοδύναμες μέσα στο διάστημα του τεστ.

`CLEAN FOR THE60s FINAL WINDOW` σημαίνει επαρκή λήψη και μηδέν errors/απώλειες
στο τελικό παράθυρο, όχι εγγύηση100% σε όλες τις συνθήκες ή απόδειξη σωστούTX.
`NOT CLEAN / TRAFFIC CHANGED` ή `SCAN STOPPED` δεν σημαίνουν επιτυχία.
Αν δεν βρεθεί καθαρή ρύθμιση, δεν αποκλείεται ηλεκτρικό πρόβλημα.

Τα RX/errors/missed/overrun/IDcounts στις σειρέςSCAN/VERIFY είναι ανά πραγματικό
διάστημα `dt` περίπου1s. Οι γραμμέςRESULT/COARSE/VERIFIED/BEST_MEASURED είναι
σύνολα του αντίστοιχου τεστ. Οι μετρητές reset σε κάθε νέα αρχικοποίηση CAN.
Οι αναφορές60s του monitor είναι ανά μπλοκ, όχι αθροιστικές από την εκκίνηση.
Το LAST είναι μόνο το τελευταίο έγκυρο raw frame, όχι πλήρες SavvyCAN log.

Στείλε **VERIFIED RANKING**, **SCAN COMPLETE/BEST_MEASURED** και2–3λεπτά
LOCKED_MONITOR. Το πλήρες αποθηκευμένο κείμενο βοηθά στη σύγκριση.

## Build / host verification

Με ESP-IDF5.5.3 από `firmware/lafvin_can_monitor`:

```sh
LAFVIN_FIRMWARE_VERSION=lafvin-scan-0.2.0 idf.py \
  -B ../../build/lafvin-can-scan \
  -DSDKCONFIG="$PWD/../../build/lafvin-scan-sdkconfig" \
  '-DSDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.scan' build
```

Από repo root:

```sh
g++ -std=c++17 -O1 -Wall -Wextra -Wpedantic -Werror \
  -fsanitize=address,undefined tests/lafvin_timing_scan_test.cpp -o /tmp/lafvin-timing-test
/tmp/lafvin-timing-test
python scripts/package_lafvin_scan.py --build build/lafvin-can-scan --out build/lafvin-scan-download
```

Το packager ελέγχει classicESP32/version/profile, compiled scan source,
απουσία TWAI transmit/Wi-Fi από τοELF, flash segments, checksums καιZIP.
Το monitor0.1.0 και τα κανάλια/αρχεία της10.1 παραμένουν διαθέσιμα χωριστά.

Ο πλήρης scanner ελέγχεται και με προσομοιωμένη API του hardware:

```sh
g++ -std=c++17 -O1 -Wall -Wextra -Wpedantic -Werror \
  -fsanitize=address,undefined -I tests/lafvin_scan_stubs \
  tests/lafvin_scan_runtime_test.cpp firmware/lafvin_can_monitor/main/scan_main.cpp \
  -o /tmp/lafvin-scan-runtime
/tmp/lafvin-scan-runtime success > /tmp/lafvin-scan-success.log
/tmp/lafvin-scan-runtime fail > /tmp/lafvin-scan-fail.log
/tmp/lafvin-scan-runtime traffic_change > /tmp/lafvin-scan-traffic.log
/tmp/lafvin-scan-runtime late_errors > /tmp/lafvin-scan-errors.log
```

Η προσομοίωση ελέγχει όλες τις102ρυθμίσεις, δύο περάσματαVERIFY, τελικό60s,
συνεχή monitor, listen-only σε κάθε αρχικοποίηση, ασφαλή τερματισμό σε αποτυχία
και απόρριψη ψευδούς επιτυχίας αν αλλάξει η κίνηση/εμφανιστούν αργότερα errors.
Δεν αποτελεί φυσική δοκιμή χρονισμού ή ηλεκτρικής σύνδεσης.

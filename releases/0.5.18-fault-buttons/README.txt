# KIT-B 0.5.18-fault-buttons — READ / CLEAR χωρίς διακόπτη

Βάση η 0.5.17-slider. Διατηρούνται η μπάρα FAN 0–100%, το περιοδικό 0%, η αυτόματη ανάγνωση των σελίδων 2/3, ο χρονισμός CAN, οι μετρήσεις, η βαθμονόμηση βενζίνης ADC20, η φωτογραφία εκκίνησης και οι κεφαλίδες μέσα από το πλαστικό. Δεν προστίθεται ομάδα 091.

## Δύο ξεχωριστά κουμπιά στη σελίδα βλαβών

- **READ**, πράσινο: ανοίγει τη σύνδεση TP2/KWP και εκτελεί μία ανάγνωση μνήμης. Μετά ολοκληρώνει τη συναλλαγή και σταματά. Για νέα ανάγνωση πατάς ξανά READ. Δεν υπάρχει συνεχές polling βλαβών ή διακόπτης ON/OFF.
- **CLEAR**, κόκκινο: πρώτο πάτημα ζητά επιβεβαίωση, δεύτερο εντός 4s ανοίγει τη σύνδεση και στέλνει μία διαγραφή. Δεν χρειάζεται να έχεις πατήσει READ πρώτα. Μόνο μετά από θετική επιβεβαίωση διαγραφής ακολουθεί μία ανάγνωση επανελέγχου.
- Κατά τη συναλλαγή τα κουμπιά απενεργοποιούνται και εμφανίζεται πρόοδος. Όταν ολοκληρωθεί, επανενεργοποιούνται. Η άρνηση/NRC, το timeout και η μη έγκυρη απάντηση διακρίνονται από το «καμία βλάβη».
- READ ακυρώνει οπλισμένη επιβεβαίωση CLEAR. Αλλαγή σελίδας/ρυθμίσεις/παύση/OTA ακυρώνουν εκκρεμή μελλοντική ενέργεια. Δεν ανακαλείται CLEAR που έχει ήδη παραδοθεί στην ECU. Δεν υπάρχει αυτόματη επανάληψη διαγραφής.

Τα κουμπιά είναι x672 και x928, y54, 224×58, με στρογγυλεμένες γωνίες και ευανάγνωστες λεζάντες, μέσα από τις πάνω γωνίες που κρύβει το πλαστικό.

## Αλλαγή στη ροή αιτημάτων

Η προηγούμενη εκκίνηση στηριζόταν κυρίως στην αλλαγή τρόπου λειτουργίας του driver. Γρήγορο OFF/ON ή αλλαγή σελίδας πριν προλάβει ο worker να αφήσει το NORMAL mode μπορούσε να μη δημιουργήσει νέα συναλλαγή. Κάθε νέο ρητό αίτημα έχει πλέον ξεχωριστή γενιά εκκίνησης. Ο worker ξεκινά νέα σύνδεση ακόμη και αν ήταν ήδη σε NORMAL mode και δεν απορρίπτει νέο αίτημα που έφτασε ενώ έκλεινε το προηγούμενο.

Το READ/CLEAR δεν χρησιμοποιεί κρυφό διακόπτη συνεχούς ανάγνωσης. Το job κρατά μόνο μία συγκεκριμένη ενέργεια. Πριν κλείσει η σύνδεση, αποστέλλεται το τελευταίο ACK της απάντησης. Άρνηση CLEAR δεν προκαλεί αυτόματο READ ή retry. Το UI έχει και συνολικό όριο 9s ως εφεδρική διακοπή, πέρα από τα όρια TP2/KWP του worker.

Αμετάβλητες επιβεβαιωμένες εντολές από τα logs Autel του χρήστη: session `10 89`, READ `18 00 FF 00`, CLEAR `14 FF 00`, τελική θετική επιβεβαίωση `54 FF 00`. Η ειδική καταγεγραμμένη αναμονή `7F 14 78` παραμένει περιορισμένη στα 3s. Δεν προστίθεται άλλη διαγνωστική εντολή ή αυθαίρετο CAN ID.

## Ενημέρωση / υλικό

Η έκδοση διατίθεται στο **online κανάλι KIT-B**. Wi-Fi/hotspot με internet → CHECK UPDATE. Εάν έχει ήδη εγκατασταθεί η 0.5.18-fault-buttons, εμφανίζεται Already up to date.

Εναλλακτικά, στη σελίδα `http://192.168.4.1` της οθόνης, «Ενημέρωση με αρχείο» δέχεται μόνο `dash-kitb-ota.bin`. Για USB χρησιμοποιείται το πλήρες `dash-kitb-usb.bin` στη **0x2000, Erase All OFF**, Program → RESET. Το πλήρες USB image επαναφέρει NVS μέσα στο εύρος εγγραφής, οπότε μπορεί να απαιτηθεί ξανά Wi-Fi/φωτεινότητα.

Μόνο για Waveshare ESP32-P4-WIFI6-KIT-B / ESP32-P4-WIFI6-M rev3.x 32MB και ξεχωριστή 10.1-DSI-TOUCH-A. Ίδια σύνδεση TX22/RX23, TJA1051 με termination OFF, 500kbit/s, SP60%/SJW4, TSEG1=11/TSEG2=8, XTAL40MHz/BRP4, single sampling.

## Έλεγχοι / όρια συμπεράσματος

Actual-worker tests: γρήγορη μετάβαση από ενεργό misfire σε READ, ένα READ ανά πάτημα, επαναληπτικό χειροκίνητο READ, ανεξάρτητο CLEAR και ένας επανέλεγχος, διπλά πατήματα όσο είναι busy, άρνηση/NRC, malformed reply, timeout, ακύρωση πριν από CLEAR και περιορισμός ενεργειών στη σωστή σελίδα. Capture tests: πραγματικές απαντήσεις/SAE κωδικοί, τελευταία ACK, tagged pending και θετική επιβεβαίωση μετά από 820ms, timeout 3s χωρίς επανάληψη και CLEAR refusal. Native LVGL tests: πραγματικά πατήματα στα δύο κουμπιά, disabled/busy states, επιβεβαίωση/ακύρωση, ορατές λεζάντες και εικόνα της σελίδας. Διατηρούνται οι έλεγχοι FAN, αυτόματων σελίδων και προστασιών CAN.

Δεν έχει γίνει νέα φυσική δοκιμή στην ECU. Η αλλαγή διορθώνει τη ροή εκκίνησης/χειρισμού και παραμένει προς δοκιμή για το αναφερόμενο πρόβλημα READ στο αυτοκίνητο· νέα άρνηση/NRC ή timeout χρειάζεται το ακριβές μήνυμα της οθόνης. Η αποδοχή του αιτήματος FAN και το γνωστό ζήτημα Wi-Fi δεν δηλώνονται λυμένα.

Build: ESP-IDF 5.5.3, BSP 2.0.1, LVGL 9.6.0~1, defaults `sdkconfig.defaults;sdkconfig.lafvin_transfer;sdkconfig.gpio22_23`, `DASH_FIRMWARE_VERSION=0.5.18-fault-buttons`, CMake `-DDASH_CLIMATE_EMULATION=ON`. Packager `scripts/package_kitb_fault18.py`. Τα release files είναι αμετάβλητα στο `releases/0.5.18-fault-buttons`, ενώ το online manifest δείχνει στην ίδια επαληθευμένη OTA εφαρμογή.


Copyright (c) 2020, Comma.ai, Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.


Protocol and numeric formula references. The bounded C++ implementation is written for this project.

Reference: https://github.com/I-CAN-hack/pq-flasher/tree/95d283075714c9476cacc6ef041fd810abc86f8a

MIT License

Copyright (c) 2021 Willem Melching

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


Reference: https://github.com/gmenounos/kw1281test/tree/6b3567f68db5aa8ce205d43694ad5decf3db787d

MIT License

Copyright © 2021 Greg Menounos

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

Reference: https://github.com/fazyamir/KLineScan/tree/251490c6ac425055eb323c2446c4722b00ecc184

MIT License

Copyright (c) 2026 fazyamir

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


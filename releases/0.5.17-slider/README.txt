# KIT-B 0.5.17-slider — μπάρα FAN και αυτόματη ανάγνωση ανά σελίδα

Βάση η 0.5.16-fan0, με τις διορθώσεις READ/CLEAR/misfire/knock της 0.5.15 από τις πραγματικές καταγραφές Autel. Ίδια φωτογραφία εκκίνησης, βαθμονόμηση βενζίνης ADC20, όργανα και κεφαλίδες πιο μέσα από τις πάνω γωνίες. Η ομάδα 091 παραμένει εκτός.

## Εγκατάσταση

**dash-kitb-usb.bin → 0x2000, Erase All OFF, Program → RESET.**

Πλήρες merged αρχείο για Waveshare ESP32-P4-WIFI6-KIT-B / ESP32-P4-WIFI6-M rev3.x 32MB με ξεχωριστή 10.1-DSI-TOUCH-A. Δεν είναι αρχείο LAFVIN/S3 ή appslots. Δεν αλλάζει καλωδίωση: TX22/RX23, TJA1051 με termination OFF, 500kbit/s, SP60%/SJW4, XTAL40MHz/BRP4, TSEG1=11/TSEG2=8, single sampling. Η εγγραφή του πλήρους image επαναφέρει NVS μέσα στο εύρος του αρχείου: ίσως χρειαστεί ξανά Wi-Fi/φωτεινότητα. Η σταθερή βαθμονόμηση βενζίνης μέσα στον κώδικα διατηρείται. Επιστροφή με το προηγούμενο πλήρες USB BIN στην ίδια διεύθυνση.

## Μπάρα FAN στη σελίδα 3

- Επιλογή **0–100%**, βήμα 1%, με ευανάγνωστο ποσοστό και κουμπί **0%**. Το σύρσιμο της μπάρας δεν αλλάζει σελίδα.
- Ξεκινά από 0%. Το ίδιο αίτημα Klima_1 / 0x5E0 μεταδίδεται κάθε 200ms, ακόμη και στο 0%. Η μετακίνηση της μπάρας αλλάζει την επόμενη τιμή, χωρίς πρόσθετα frames ανά βήμα.
- Η ανάγνωση misfire/knock συνεχίζεται όταν επιλέγεις θετικό FAN. Διαγνωστικά και FAN μοιράζονται τον ίδιο worker/ουρά με το υπάρχον όριο TX 50ms/TEC96.
- Έξοδος σελίδας, άνοιγμα ρυθμίσεων ή παρέλευση 2 λεπτών από την τελευταία αλλαγή ποσοστού επιστρέφουν στο περιοδικό 0%. Η επιλογή δεν αποθηκεύεται ούτε επανέρχεται μετά από επανεκκίνηση/παύση.
- PAUSE CAN/OTA σταματούν όλες τις εκπομπές. Χωρίς λήψη CAN για πάνω από 1s επιστρέφει σε listen-only. Σφάλμα TX/bus-off παραμένει σε παύση μέχρι χειροκίνητο START CAN. Διατηρείται η προστασία υπερβολικών CAN errors.

Αμετάβλητο payload: `00 8C 28 00 00 XX 00 8C`, DLC8. Το byte5 γίνεται `round(ποσοστό×2,5)`, κλίμακα 0,4%: 0%=00, 50%=7D, 80%=C8, 100%=FA. Τα μονά ποσοστά στρογγυλοποιούνται προς το πλησιέστερο διαθέσιμο βήμα, π.χ. 37% → raw93 → 37,2%. Οι υπόλοιπες συνθετικές τιμές παραμένουν όπως πριν, με συμπιεστή/A/C request off.

`FAN n%` είναι η επιλογή της μπάρας, `TX n%` το αίτημα της οθόνης, `ECU n%` το σήμα 0x480/byte4 από την ECU, όχι μέτρηση RPM βεντιλατέρ. `sN/fN` δείχνουν ολοκληρώσεις CAN/αποτυχίες μετάδοσης. Επιτυχής μετάδοση δεν αποδεικνύει αποδοχή της λειτουργίας από ECU. Η κωδικοποίηση χωρίς A/C μπορεί να κάνει την ECU να αγνοεί το μήνυμα. Δεν αλλάζει κωδικοποίηση και δεν δηλώνεται ότι το 0% καταργεί θερμική ή διαγνωστική απαίτηση βεντιλατέρ.

## Ανάγνωση ανά σελίδα

- **Σελίδα 1 / όργανα:** δεν στέλνει διαγνωστικές ερωτήσεις.
- **Σελίδα 2 / μετρήσεις:** με την είσοδο και φρέσκια λήψη CAN ξεκινά αυτόματα τις ομάδες 115, 106, 103, 004, 031, για τις ίδιες πέντε μετρήσεις.
- **Σελίδα 3 / misfire-knock:** ξεκινά αυτόματα μόνο 014, 015, 016, 020.
- **Σελίδα 4 / βλάβες:** δεν διαβάζει αυτόματα. Πατάς **READ FAULT** για ανάγνωση μνήμης. Το CLEAR εξακολουθεί να απαιτεί δύο χειροκίνητα πατήματα και ακολουθεί READ μόνο μετά από θετική επιβεβαίωση διαγραφής.

Η ανάγνωση σταματά όσο αλλάζεις σελίδα, στο καντράν, στις ρυθμίσεις, σε παύση ή σφάλμα. Η επιλογή AUTO READ μπορεί να κλείσει χειροκίνητα· μένει κλειστή όσο παραμένεις στη σελίδα. Νέα είσοδος στη σελίδα μετρήσεων/misfire την ενεργοποιεί πάλι. Διπλό SCROLL END δεν επανεκκινεί τον reader. Αν λείπει αρχικά CAN, περιμένει φρέσκια λήψη μία φορά· αποτυχία API/reader ή PAUSE ακυρώνει αυτή την αναμονή. Δεν γίνεται ατέρμονη αυτόματη επανάληψη ούτε επανεκκίνηση μετά από OTA/σφάλμα μόνο επειδή πέρασε χρόνος. Οι βλάβες και η διαγραφή δεν ενεργοποιούνται από swipe.

## Έλεγχοι / αναπαραγωγή

ESP-IDF 5.5.3, BSP 2.0.1, LVGL 9.6.0~1, defaults `sdkconfig.defaults;sdkconfig.lafvin_transfer;sdkconfig.gpio22_23`, `DASH_FIRMWARE_VERSION=0.5.17-slider`, CMake `-DDASH_CLIMATE_EMULATION=ON`. Packager `scripts/package_kitb_slider17.py` ελέγχει profile, ενεργή υποστήριξη slider, εκδόσεις, pins, partitions και περιεχόμενο/checksums merged image.

Actual-worker tests ελέγχουν εύρος/στρογγυλοποίηση, 100%, όριο συχνότητας κατά το σύρσιμο, ταυτόχρονα FAN/διαγνωστικά, λήξη θετικού αιτήματος ενώ γίνεται READ, έξοδο σελίδας, έλλειψη CAN, παύση/OTA και τα υπάρχοντα failure latches. Native LVGL tests χρησιμοποιούν πραγματικά pointer events στη μπάρα, αυτόματη είσοδο στις δύο σελίδες, αποκλεισμό αυτόματου READ FAULT/CLEAR, χειροκίνητο OFF, αρχική αναμονή/αποτυχία API, και screenshots των κεφαλίδων μαζί με τα πραγματικά captures διαγνωστικών.

Δεν έχει γίνει νέα φυσική δοκιμή στην οθόνη/στο αυτοκίνητο. Η πραγματική αποδοχή FAN από ECU και το γνωστό ζήτημα Wi-Fi παραμένουν προς έλεγχο. Ξεχωριστή διανομή `releases/0.5.17-slider`, χωρίς αλλαγή στο stable OTA.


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


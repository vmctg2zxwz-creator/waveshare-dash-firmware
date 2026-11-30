# KIT-B 10.1 — SavvyCAN GPIO22/23 SP60/SJW4

Έκδοση p4-gvret-0.2.0-22-23, για την ήδη λειτουργική ESP32-P4-WIFI6-KIT-B / WIFI6-M rev3.x με flash32 MB και διάταξη ota-32m-v1 της 0.5.14. Διατηρεί την υπάρχουσα καλωδίωση: TX22, RX23, CAN500 kbit/s, SP60%/SJW4, XTAL40 MHz, BRP4, TSEG1=11, TSEG2=8, single sampling. Termination OFF στο υπάρχον δίκτυο.

## Γράψιμο του προτεινόμενου αρχείου

**kitb-sniffer-22-23-appslots.bin → διεύθυνση 0x20000, Erase All OFF.**

Αυτό το συγκεκριμένο αρχείο γράφεται στη 0x20000, όχι στη 0x2000 των παλιών merged installers. Γράφει τον sniffer και στις δύο υπάρχουσες θέσεις εφαρμογής, ώστε να λειτουργεί ανεξάρτητα από την προηγούμενη επιλογή OTA. Διατηρεί bootloader, partition table, NVS, PHY και OTA metadata. Απαιτεί την ήδη υπάρχουσα διάταξη 32 MB της 0.5.14· δεν είναι installer για άδεια ή άλλη πλακέτα. Τα παλιά apps και στις δύο θέσεις αντικαθίστανται. Φύλαξε το BIN της 0.5.14 για επιστροφή μετά την καταγραφή.

Στο ZIP υπάρχει επίσης το συμβατικό kitb-savvycan-usb.bin για πλήρη εγκατάσταση στη 0x2000. Εκείνο περιέχει κενά NVS μέσα στο ενιαίο image και επαναφέρει τις αποθηκευμένες ρυθμίσεις ακόμη και με Erase All OFF. Για την υπάρχουσα οθόνη προτίμησε το appslots αρχείο παραπάνω.

Μετά το flash πάτα RESET και κλείσε/disconnect το ESP Tool ώστε να ελευθερωθεί η COM. Η οθόνη μένει μαύρη: LCD/LVGL/Wi-Fi/PSRAM δεν εκκινούν και το ESP32-C6 μένει σε reset. Το φλοτέρ στα 20/21 δεν χρησιμοποιείται ή επαναρυθμίζεται από τον sniffer. Δεν αλλάζεις συνδέσεις.

## SavvyCAN

Χρησιμοποίησε την ίδια UART USB / COM που χρησιμοποιείς με το ESP Tool και τις προηγούμενες καταγραφές. Η native USB/JTAG δεν είναι αυτή η σειριακή ροή.

1. Connection → Open Connection Window → Add New Device Connection.
2. Serial Connection (GVRET), σωστή COM, Create New Connection.
3. CAN bus0,500000 bit/s. Η σύνδεση GVRET χρησιμοποιεί 1000000 baud.
4. Επιβεβαίωσε ότι φτάνουν πολλά πραγματικά frames. Μην ξεκινήσεις το Autel πριν αρχίσει η καταγραφή.
5. File → Start Continuous Logging, μορφή SavvyCAN CSV. Εναλλακτικά Save Log File μετά την καταγραφή, διατηρώντας ολόκληρη τη συνεδρία.

Ο δέκτης ξεκινά με το GVRET handshake. Δεν εκκινεί μόνος από ένα απλό terminal. Καμία άλλη εφαρμογή δεν πρέπει να κρατά την ίδια COM. Η αλλαγή ρυθμίσεων σύνδεσης μπορεί να σταματήσει/επανεκκινήσει τη λήψη: ρύθμισέ την πριν αρχίσει η συνεδρία Autel.

## Μία καταγραφή για τα τωρινά προβλήματα

Ξεκίνα log ΠΡΙΝ μπεις στο 01 Engine στο Autel, ώστε να κρατήσουμε setup/session/διαπραγμάτευση IDs.

- Διάβασε τα αποθηκευμένα fault codes και κράτησε σημείωση των κωδικών που δείχνει το Autel. Μόνο ανάγνωση, χωρίς CLEAR.
- Άνοιξε ομάδα 014 περίπου 10 s: σημείωσε αναγνώριση misfire και σύνολο.
- Άνοιξε ομάδα 020 περίπου 10 s: σημείωσε τις τέσσερις τιμές καθυστέρησης ανάφλεξης.
- Προαιρετικά 015 και 016, αν θέλουμε να διασταυρώσουμε και τους μετρητές ανά κύλινδρο.

Σώσε το CSV πριν κλείσεις τη συνεδρία και στείλε το μαζί με τη σειρά ενεργειών/τις ενδείξεις Autel. Οι ECU αιτήσεις πρέπει να υπάρχουν στο πραγματικό log για να θεωρηθεί επιτυχής η καταγραφή στο powertrain CAN πίσω από το gateway. Δεν παράγονται αιτήσεις από την P4.

## Όρια και έλεγχοι

TWAI_LISTEN_ONLY, TX queue0, RX queue1024, interrupt IRAM, batches64. Δεν συνδέεται η twai_transmit· GVRET εντολές εκπομπής αγνοούνται. Καταγράφονται όλα τα standard/extended classic CAN data IDs χωρίς φίλτρο διάγνωσης. RTR και DLC0 παραλείπονται και μετρώνται χωριστά λόγω περιορισμών του GVRET/SavvyCAN client. Timestamp32 bit microseconds κατά την παραλαβή από worker, αναδίπλωση περίπου 71,6 min· προτίμησε σύντομο log.

Εκτός SavvyCAN, terminal στην ίδια COM/1000000 baud με εντολή Q εμφανίζει έκδοση, SP60/SJW4, TX22/RX23 και πραγματικούς μετρητές missed/overrun/bus_errors/uart_errors. Δεν στέλνουμε Q μέσα στο δυαδικό log. Δεν υποσχόμαστε μηδενικές απώλειες σε κάθε φόρτο USB/PC.

Έλεγχοι λογισμικού: πραγματικός worker με mock UART/TWAI, όλες οι βασικές αποτυχίες, GVRET handshake και απόρριψη εντολών TX. Η φυσική δοκιμή του νέου build εκκρεμεί. Η εφαρμογή 0.5.14 και οι διαγνωστικές της σελίδες δεν διορθώνονται από αυτόν τον προσωρινό sniffer.

## Build και συσκευασία

ESP-IDF5.5.3, υπάρχον project firmware/kitb_savvy_capture, χωρίς BSP/managed components:

```sh
cd firmware/kitb_savvy_capture
idf.py -B ../../build/kitb-savvy-capture -DDASH_SAVVY_GPIO22_23=ON build
cd ../..
python scripts/package_kitb_savvy22.py --build build/kitb-savvy-capture --out build/kitb-savvy22-download
```

Το OFF παράγει το παλιό p4-gvret-0.1.0-sp65sjw3 στα 2/3. Τα δημοσιευμένα παλιά αρχεία και το stable OTA δεν αλλάζουν. Ο packager ελέγχει chip/version/config, compile definition, απουσία CAN TX/Wi-Fi/LVGL symbols, όλα τα merged segments, διευθύνσεις των δύο OTA slots και αντίγραφα app/checksums/ZIP.

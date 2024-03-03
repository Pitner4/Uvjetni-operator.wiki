Welcome to the Uvjetni-operator wiki!

Jednostavniji oblici if-else naredbe mogu se zamijeniti uvjetnim operatorom (?).

Sintaksa uvjetnog operatora:
(uvjet) ? naredba_1 : naredba_2;

Kad izvršavanje programa dođe do uvjetnog operatora događa se sljedeće:

Izračuna se vrijednost uvjeta.
Ako je izračunata vrijednost različita od nule izvršit će se naredba_1.
Ako je izračunata vrijednost jednaka nuli izvršava se naredba_2.

Primjer 1:

linija koda:

(a%2==0) ? printf("Broj je paran") : printf("Broj je neparan);

ispituje je li ostatak pri dijeljenju vrijednosti varijable a sa brojem 2 jednak nuli. Ako je, ispisuje na zaslon tekst "Broj je paran", a ako nije, ispisuje tekst "Broj je neparan".

Napomena:

Uvjetni operator zamjenjuje samo oblike if naredbe unutar kojih se ne pojavljuje blok naredbi!

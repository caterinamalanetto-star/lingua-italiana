# Come l'italiano è diventato la lingua degli italiani

Dataviz Radar – QN. Indice con anteprime e snippet: https://caterinamalanetto-star.github.io/lingua-italiana/

- **L'italiano in famiglia, con gli amici e con gli estranei**: https://caterinamalanetto-star.github.io/lingua-italiana/contesti/
- **Residenti con una lingua madre diversa dall'italiano**: https://caterinamalanetto-star.github.io/lingua-italiana/madrelingue/
- **L'italiano in famiglia per classe di età**: https://caterinamalanetto-star.github.io/lingua-italiana/eta/
- **Analfabeti e abbonamenti alla tv, 1861-1981**: https://caterinamalanetto-star.github.io/lingua-italiana/analfabeti-tv/

## Dati e fonti

I CSV sono in `data/` (separatore `;`, virgola decimale). Per aggiornare un grafico basta cambiare il CSV.

- `contesti.csv`: persone di 6 anni e più che parlano solo o prevalentemente italiano in famiglia, con gli amici, con gli estranei, 1987/88-2024 (la prima rilevazione è messa sull'asse al 1988). Istat, *L'uso della lingua italiana, dei dialetti e delle lingue straniere. Anno 2024*, tav. 24
- `lingua-madre.csv`: persone di 6 anni e più con lingua madre diversa dall'italiano, 2006, 2015, 2024. Istat, indagini sull'uso della lingua italiana 2006, 2015 e 2024. Per il 2015 il report del 2017 ha 9,1% in tabella e 9,6% nel testo: si usa il 9,6, segnalato in nota
- `eta-famiglia.csv`: italiano in famiglia per classe di età, 2015 e 2024. Istat, report sull'anno 2015 (prospetto 2) e tavole sull'anno 2024 (tav. 1)
- `analfabeti.csv`: analfabeti ai censimenti 1861-1981, % sulla popolazione di 6 anni e più (1861: 5 anni e più; 1901-1931: chi non sa leggere), confini dell'epoca. Istat, *Il lungo cammino dell'istruzione*, fig. 1
- `abbonamenti-tv.csv`: abbonamenti privati alla tv ogni 100 famiglie, 1954-1981. Istat, Serie storiche, tav. 8.6 su dati Rai. Dopo il 1981 il dato non misura più la diffusione dei televisori

## Snippet per il CMS

Ogni snippet contiene l'iframe e lo script che adatta altezza e tema (inline, da non sostituire con un file esterno). Gli snippet pronti sono in `index.html`.

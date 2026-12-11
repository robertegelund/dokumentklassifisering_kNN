# Dokumentklassifisering med kNN

Besvarelse av obligatorisk innlevering 1a i IN2110 (UiO, våren 2023). Notebooken klassifiserer anmeldelser fra NoReC-korpuset i tre kategorier, *games*, *restaurants* og *literature*, med k-nærmeste-nabo (kNN).

## Hva notebooken gjør

1. **Pre-prosessering:** tokenisering med NLTK og sammenligning av tokeniseringsmetoder (antall tokens og ordtyper).
2. **Statistikk:** fordeling av dokumenter per kategori i treningssettet.
3. **Vektorisering:** bag-of-words med `CountVectorizer`, og deretter tf-idf-vekting.
4. **Visualisering:** dokumentvektorene projiseres ned til 2D/3D og plottes per kategori.
5. **Klassifisering:** `KNeighborsClassifier` for k = 1 til 20 på valideringssettet, og en endelig evaluering på testsettet med accuracy, F1 og forvekslingsmatrise.

Ifølge resultatene i notebooken gir k = 15 med tf-idf best resultat på valideringssettet, og testsettet får rundt 0,98 i både accuracy og F1.

Tekstsvarene står i markdown-cellene etter hver oppgave.

## Filer

| Fil | Innhold |
|---|---|
| `dokumentklassifisering_kNN.ipynb` | Oppgavetekst, kode og tekstsvar |
| `helpers/oblig1.py` | Prekode for plotting (scatterplot og forvekslingsmatrise) |
| `norec_excerpts.json` | Utdrag fra NoReC-korpuset (ca. 39 MB) |

## Kjøre notebooken

Krever Python 3 og disse pakkene:

```bash
pip install notebook nltk scikit-learn matplotlib numpy
jupyter notebook dokumentklassifisering_kNN.ipynb
```

Første celle laster ned NLTK-dataene `punkt` og `punkt_tab`.

**Usikkert:** listen over pakker er satt sammen fra importene i koden. Det finnes ingen `requirements.txt`, så versjonene som ble brukt i 2023 er ikke kjent. Lagrede resultater i notebooken kan avvike litt (under 0,005) fra en ny kjøring med nyere versjoner av scikit-learn.

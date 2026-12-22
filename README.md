# Objašnjivost dubokih modela u klasifikaciji medicinskih slika

Projekt iz kolegija **Računalni vid** na Sveučilištu u Slavonskom Brodu istražuje primjenu dubokog učenja i objašnjive umjetne inteligencije (Explainable Artificial Intelligence – XAI) u klasifikaciji rendgenskih snimki pluća.

## Opis projekta

Za binarnu klasifikaciju rendgenskih snimki koristi se konvolucijska neuronska mreža **ResNet18**. Model razlikuje dvije klase:

- `NORMAL` (0) – snimke označene kao normalne
- `PNEUMONIA` (1) – snimke označene kao upala pluća

Uz klasifikaciju, projekt obuhvaća primjenu i usporedbu metoda objašnjivosti koje prikazuju doprinos pojedinih dijelova slike predviđanju modela. Cilj je bolje razumjeti ponašanje neuronske mreže i prepoznati moguće oslanjanje na nerelevantne značajke slike.

## Metode objašnjivosti

| Metoda | Opis |
| --- | --- |
| Grad-CAM | Generira toplinsku mapu na temelju aktivacija i gradijenata konvolucijskog sloja. |
| Grad-CAM++ | Proširuje Grad-CAM drukčijim ponderiranjem gradijenata radi prikaza relevantnih područja. |
| Integrated Gradients | Procjenjuje doprinos ulaznih piksela predviđanju u odnosu na referentni ulaz. |
| LIME | Objašnjava pojedinačno predviđanje perturbacijom segmenata slike i lokalnom aproksimacijom modela. |

## Korištene tehnologije

- Python
- Google Colab / Jupyter Notebook
- PyTorch i torchvision
- ResNet18
- Knjižnice za obradu slike, evaluaciju modela i vizualizaciju rezultata

## Skup podataka

Projekt je namijenjen radu sa skupom rendgenskih snimki pluća *Chest X-Ray Images (Pneumonia)*. Prije izvođenja eksperimenta na stvarnim snimkama potrebno je provjeriti podrijetlo, uvjete korištenja i podjelu podataka.

## Metodologija

1. Učitavanje i predobrada slika.
2. Priprema modela ResNet18 za binarnu klasifikaciju.
3. Treniranje i validacija modela u odgovarajućem eksperimentalnom načinu.
4. Evaluacija klasifikacijskih rezultata.
5. Generiranje vizualnih objašnjenja primjenom četiriju XAI metoda.
6. Usporedba objašnjenja za iste ulazne slike i ciljnu klasu.

## Evaluacija modela

Za procjenu klasifikacijskih performansi predviđene su sljedeće metrike:

- Točnost (Accuracy)
- Preciznost (Precision)
- Odziv (Recall)
- F1-mjera (F1-score)
- AUROC (Area Under the ROC Curve)
- Matrica zabune (Confusion Matrix)

Vizualna usporedba objašnjenja omogućuje analizu područja koja pojedine metode ističu na ulaznim slikama. Rezultate tehničkih provjera na sintetičkim podacima potrebno je razlikovati od rezultata modela na stvarnim medicinskim snimkama.

## Pokretanje projekta

1. Preuzmite Jupyter bilježnicu (`.ipynb`) iz repozitorija.
2. Otvorite [Google Colab](https://colab.research.google.com/).
3. Odaberite **File → Upload notebook** i učitajte preuzetu bilježnicu.
4. Provjerite zahtjeve okruženja, konfiguraciju podataka i odabrani način izvođenja prema uputama u bilježnici.
5. Pokrenite ćelije redoslijedom ili odaberite **Runtime → Run all** nakon provjere konfiguracije.
6. Pregledajte generirane rezultate i vizualizacije.

## Ograničenja

Toplinske mape i ostala XAI objašnjenja ne predstavljaju dokaz medicinske dijagnoze niti potvrdu lokalizacije patoloških promjena. Projekt je obrazovni i istraživački prototip te nije namijenjen kliničkoj primjeni ili donošenju odluka o pacijentima.

## Autorica

**Anamarija Katinić**  
Sveučilište u Slavonskom Brodu  
Studij: Informatika i informacijske tehnologije  
Kolegij: Računalni vid  
Akademska godina: 2026./2027.

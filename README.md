# task-for-ML-and-AI


# Text Classification Project – 20 Newsgroups Dataset

## Përshkrimi i Projektit
Ky projekt është një shembull i një modeli të thjeshtë për klasifikimin e teksteve në kategori të ndryshme. Dataset-i përdorur është **20 Newsgroups**, i cili përmban rreth 20,000 dokumente të shpërndara në 20 kategori (p.sh., kompjuterë, sport, shkencë, politika, etj.).

Qëllimi i projektit është:
- Ngarkimi dhe eksplorimi i dataset-it.
- Pastrimi i teksteve për të hequr fjalë të parëndësishme dhe simbole.
- Transformimi i teksteve në **vektore TF-IDF**.
- Trajnimi i modeleve të klasifikimit: **Naive Bayes** dhe **Logistic Regression**.
- Vlerësimi i modeleve dhe krahasimi i performancës.
- Predikimi i kategorisë për tekste të reja.

## Dataset
- Emri: 20 Newsgroups
- Burimi publik: [scikit-learn datasets](https://scikit-learn.org/0.19/datasets/twenty_newsgroups.html)
- Numri i dokumenteve:
  - Train: 11,314
  - Test: 7,532
- Kategoritë: 20 kategori të ndryshme (alt.atheism, comp.graphics, rec.autos, sci.space, etj.)

## Procesi i Punës
1. **Preprocessing i Tekstit**
   - Shndërrimi i tekstit në lowercase
   - Heqja e simboleve dhe numrave
   - Heqja e **stopwords** dhe fjalëve shumë të shkurtra

2. **Transformimi në TF-IDF**
   - Çdo dokument shndërrohet në një vektor me 5000 features (fjalët më të rëndësishme)
   
3. **Trajnimi i Modeleve**
   - Naive Bayes
   - Logistic Regression

4. **Vlerësimi i Modeleve**
   - Metrics: Accuracy, Precision, Recall, F1-score
   - Confusion Matrix për Logistic Regression

5. **Predikimi**
   - Funksion që merr një fjali dhe parashikon kategorinë përkatëse.

## Rezultatet
- **Naive Bayes Accuracy:** 0.788 (~79%)
- **Logistic Regression Accuracy:** 0.82–0.85 (~82–85%)
- Predikimet për tekst të ri janë të sakta dhe koherente me përmbajtjen.

## Shembull Përdorimi
```python
text = "NASA launches a new satellite to explore Mars"
category = predict_category(text)
print("Kategoria e parashikuar:", category)
# Output: "sci.space"

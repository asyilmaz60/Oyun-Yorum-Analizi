# Steam Yorumları Word2Vec Analiz Projesi

## Proje Hakkında

Bu proje, Steam kullanıcı yorumları üzerinde **Lemmatization** ve **Stemming** ön işleme teknikleri kullanılarak eğitilmiş toplam **16 farklı Word2Vec modelinin** karşılaştırmalı analizini içermektedir.

Çalışmanın amacı; farklı ön işleme yöntemleri, Word2Vec mimarileri ve hiperparametrelerin anlamsal başarı üzerindeki etkilerini incelemektir. Modeller;

* Cosine Similarity analizi,
* Subjektif anlamsal değerlendirme,
* Jaccard Similarity tabanlı sıralama tutarlılığı

ölçütleri kullanılarak karşılaştırılmıştır.

---

## İçindekiler

* Proje Hakkında
* Kurulum
* Proje Yapısı
* Model Parametreleri
* Çalıştırma Talimatları
* Değerlendirme Yöntemleri
* Bulgular
* Sonuç

---

## Kurulum

Gerekli Python kütüphanelerini yüklemek için:

```bash
pip install pandas numpy gensim seaborn matplotlib scikit-learn nltk
```

Alternatif olarak:

```bash
pip install -r requirements.txt
```

---

## Proje Yapısı

```text
project/
│
├── data/
│   ├── steam_reviews_lemmatized.csv
│   └── steam_reviews_stemmed.csv
│
├── models/
│   └── *.model
│
├── results/
│   ├── semantic_results.txt
│   ├── cosine_results.txt
│
├── analyze_models.py
├── generate_heatmap.py
├── jaccard_heatmap.png
└── README.md
```

---

## Model Parametreleri

Projede kullanılan 16 model aşağıdaki parametre kombinasyonları ile eğitilmiştir.

### Ön İşleme Yöntemi

* Lemmatized
* Stemmed

### Word2Vec Mimarisi

* CBOW
* Skip-gram

### Window Size

* 2
* 4

### Vector Size (Embedding Dimension)

* 100
* 300

Toplam model sayısı:

```text
2 × 2 × 2 × 2 = 16 Model
```

---

## Çalıştırma Talimatları

### 1. Anlamsal ve Cosine Benzerlik Analizi

Belirlenen giriş metni için modellerin en benzer 5 sonucu üretmesi ve ortalama benzerlik skorlarının hesaplanması için:

```bash
python analyze_models.py
```

Çıktılar:

```text
results/
├── semantic_results.txt
└── cosine_results.txt
```

---

### 2. Jaccard Benzerlik Matrisi ve Heatmap

Modeller arasındaki sıralama tutarlılığını ölçmek ve 16×16 Jaccard benzerlik matrisini oluşturmak için:

```bash
python generate_heatmap.py
```

Çıktı:

```text
jaccard_heatmap.png
```

---

## Değerlendirme Yöntemleri

### Cosine Similarity

Kelime ve doküman vektörleri arasındaki anlamsal yakınlığı ölçmek amacıyla kullanılmıştır.

### Top-N Benzer Doküman Analizi

Her model için belirlenen sorguya en benzer ilk 5 yorum bulunmuş ve sonuçlar karşılaştırılmıştır.

### Jaccard Similarity

Farklı modellerin oluşturduğu sıralamaların ne kadar benzer olduğunu ölçmek amacıyla kullanılmıştır.

---

## Bulgular

### Lemmatization Etkisi

Lemmatization uygulanan modeller, stemming kullanılan modellere kıyasla daha yüksek anlamsal tutarlılık sağlamıştır.

### Vektör Boyutu Etkisi

300 boyutlu vektörler, 100 boyutlu vektörlere göre daha karmaşık anlamsal ilişkileri yakalamada daha başarılı sonuçlar vermiştir.

### Mimari Karşılaştırması

CBOW ve Skip-gram mimarileri genel olarak benzer performans göstermiştir. Ancak bazı sorgularda Skip-gram modeli daha anlamlı ilişkiler kurabilmiştir.

### Jaccard Analizi Sonuçları

Jaccard benzerlik matrisi, sıralama tutarlılığı üzerinde ön işleme yönteminin (Lemma vs. Stem) model mimarisinden (CBOW vs. Skip-gram) daha etkili olduğunu göstermiştir.

---

## Sonuç

Bu çalışma kapsamında farklı Word2Vec yapılandırmaları kullanılarak Steam kullanıcı yorumları üzerinde kapsamlı bir karşılaştırma gerçekleştirilmiştir.

Elde edilen sonuçlar, özellikle:

* Lemmatization kullanımının,
* Yüksek boyutlu vektörlerin (Dim=300),
* Uygun hiperparametre seçiminin

anlamsal temsil kalitesini artırdığını göstermektedir.

Bu proje, doğal dil işleme alanında Word2Vec modellerinin performansını değerlendirmek ve farklı yapılandırmaların etkilerini incelemek amacıyla hazırlanmıştır.

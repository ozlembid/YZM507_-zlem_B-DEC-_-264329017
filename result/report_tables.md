### Tablo 1. Rastgele seçilen görüntüler ve veri grupları (seed = 31043)

| group | sequence | frame | filename | block | ref_count |
|---|---|---|---|---|---|
| development | 01 | 36 | 01/t036.tif |  | 24 |
| development | 01 | 37 | 01/t037.tif |  | 24 |
| development | 01 | 54 | 01/t054.tif |  | 21 |
| development | 01 | 58 | 01/t058.tif |  | 21 |
| development | 01 | 61 | 01/t061.tif |  | 21 |
| development | 01 | 67 | 01/t067.tif |  | 21 |
| development | 01 | 68 | 01/t068.tif |  | 21 |
| development | 01 | 75 | 01/t075.tif |  | 21 |
| development | 01 | 87 | 01/t087.tif |  | 21 |
| development | 01 | 88 | 01/t088.tif |  | 21 |
| validation | 01 | 3 | 01/t003.tif |  | 23 |
| validation | 01 | 18 | 01/t018.tif |  | 23 |
| validation | 01 | 23 | 01/t023.tif |  | 24 |
| validation | 01 | 30 | 01/t030.tif |  | 24 |
| validation | 01 | 46 | 01/t046.tif |  | 24 |
| test | 02 | 20 | 02/t020.tif | B1 |  |
| test | 02 | 21 | 02/t021.tif | B1 |  |
| test | 02 | 22 | 02/t022.tif | B1 |  |
| test | 02 | 23 | 02/t023.tif | B1 |  |
| test | 02 | 24 | 02/t024.tif | B1 |  |
| test | 02 | 43 | 02/t043.tif | B2 |  |
| test | 02 | 44 | 02/t044.tif | B2 |  |
| test | 02 | 45 | 02/t045.tif | B2 |  |
| test | 02 | 46 | 02/t046.tif | B2 |  |
| test | 02 | 47 | 02/t047.tif | B2 |  |
| test | 02 | 57 | 02/t057.tif | B3 |  |
| test | 02 | 58 | 02/t058.tif | B3 |  |
| test | 02 | 59 | 02/t059.tif | B3 |  |
| test | 02 | 60 | 02/t060.tif | B3 |  |
| test | 02 | 61 | 02/t061.tif | B3 |  |

### Tablo 2. Kontrollü deneyler (geliştirme kümesi, n=10)

| Deney ID | Aşama | Değişen faktör | Yoğunluk | Filtre | Segment. | Morfoloji | min_area | Komşuluk | Ölçek | Dev MAE | Dev RMSE | Dev Bias | Dev F1 (işaretçi) | Ort. süre (s) | Seçildi |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| E01 | 0-Baseline min_area | min_area=0 | none | none | otsu | none | 0 | 8 | 1.0 | 703.2 | 711.793 | 703.2 | 0.024 | 0.0363 |  |
| E02 | 0-Baseline min_area | min_area=50 | none | none | otsu | none | 50 | 8 | 1.0 | 3.6 | 4.359 | 0.4 | 0.365 | 0.0422 | ✓ |
| E03 | 0-Baseline min_area | min_area=100 | none | none | otsu | none | 100 | 8 | 1.0 | 5.2 | 6.017 | -5.0 | 0.41 | 0.0407 |  |
| E04 | 0-Baseline min_area | min_area=200 | none | none | otsu | none | 200 | 8 | 1.0 | 7.9 | 8.106 | -7.9 | 0.438 | 0.0412 |  |
| E05 | 0-Baseline min_area | min_area=400 | none | none | otsu | none | 400 | 8 | 1.0 | 9.3 | 9.524 | -9.3 | 0.437 | 0.0418 |  |
| E06 | 0-Baseline komşuluk | 8-komşuluk | none | none | otsu | none | 50 | 8 | 1.0 | 3.6 | 4.359 | 0.4 | 0.365 | 0.0409 | ✓ |
| E07 | 0-Baseline komşuluk | 4-komşuluk | none | none | otsu | none | 50 | 4 | 1.0 | 4.3 | 4.889 | 0.7 | 0.332 | 0.0416 |  |
| E08 | 1-Yoğunluk | orijinal (dönüşüm yok) | none | none | otsu | none | 50 | 8 | 1.0 | 3.6 | 4.359 | 0.4 | 0.365 | 0.0508 |  |
| E09 | 1-Yoğunluk | contrast stretching min-max | minmax | none | otsu | none | 50 | 8 | 1.0 | 3.6 | 4.359 | 0.0 | 0.378 | 0.066 |  |
| E10 | 1-Yoğunluk | contrast stretching 1-99.5% | stretch(p_low=1,p_high=99.5) | none | otsu | none | 50 | 8 | 1.0 | 2.6 | 3.347 | -1.4 | 0.462 | 0.0764 |  |
| E11 | 1-Yoğunluk | sigmoid germe gain=12 | sigmoid(gain=12,cutoff=0.5) | none | otsu | none | 50 | 8 | 1.0 | 19.0 | 19.063 | -19.0 | 0.076 | 0.0611 |  |
| E12 | 1-Yoğunluk | log dönüşümü | log | none | otsu | none | 50 | 8 | 1.0 | 521.3 | 528.972 | 521.3 | 0.042 | 0.0972 |  |
| E13 | 1-Yoğunluk | gamma=0.5 | gamma(gamma=0.5) | none | otsu | none | 50 | 8 | 1.0 | 34.5 | 103.115 | 34.1 | 0.661 | 0.0459 | ✓ |
| E14 | 1-Yoğunluk | histogram equalization | histeq | none | otsu | none | 50 | 8 | 1.0 | 521.3 | 528.972 | 521.3 | 0.042 | 0.0753 |  |
| E15 | 1-Yoğunluk | CLAHE clip=2 tile=8 | clahe(clip=2.0,tile=8) | none | otsu | none | 50 | 8 | 1.0 | 3.8 | 4.219 | -2.8 | 0.493 | 0.0488 |  |
| E16 | 1-Yoğunluk | CLAHE clip=4 tile=8 | clahe(clip=4.0,tile=8) | none | otsu | none | 50 | 8 | 1.0 | 2.6 | 2.864 | -2.4 | 0.532 | 0.0495 |  |
| E17 | 1-Yoğunluk | histogram matching (dev ref.) | match | none | otsu | none | 50 | 8 | 1.0 | 3.3 | 4.087 | 0.9 | 0.407 | 0.0679 |  |
| E18 | 2-Filtre | filtre yok | gamma(gamma=0.5) | none | otsu | none | 50 | 8 | 1.0 | 34.5 | 103.115 | 34.1 | 0.661 | 0.0639 |  |
| E19 | 2-Filtre | Box (ortalama) 3x3 | gamma(gamma=0.5) | box(ksize=3) | otsu | none | 50 | 8 | 1.0 | 1.7 | 2.429 | -1.7 | 0.758 | 0.0526 |  |
| E20 | 2-Filtre | Box (ortalama) 5x5 | gamma(gamma=0.5) | box(ksize=5) | otsu | none | 50 | 8 | 1.0 | 2.4 | 3.066 | -2.2 | 0.776 | 0.0435 |  |
| E21 | 2-Filtre | Ağırlıklı ort. [1 2 1;2 4 2;1 2 1]/16 | gamma(gamma=0.5) | weighted_avg | otsu | none | 50 | 8 | 1.0 | 1.7 | 2.121 | -1.5 | 0.745 | 0.0447 |  |
| E22 | 2-Filtre | Gaussian 3x3 | gamma(gamma=0.5) | gaussian(ksize=3) | otsu | none | 50 | 8 | 1.0 | 1.8 | 2.324 | -1.6 | 0.747 | 0.0433 |  |
| E23 | 2-Filtre | Gaussian 5x5 | gamma(gamma=0.5) | gaussian(ksize=5) | otsu | none | 50 | 8 | 1.0 | 2.2 | 2.898 | -2.2 | 0.757 | 0.0441 |  |
| E24 | 2-Filtre | Gaussian 9x9 | gamma(gamma=0.5) | gaussian(ksize=9) | otsu | none | 50 | 8 | 1.0 | 1.9 | 2.55 | -1.9 | 0.771 | 0.0439 |  |
| E25 | 2-Filtre | Median 5x5 | gamma(gamma=0.5) | median(ksize=5) | otsu | none | 50 | 8 | 1.0 | 2.2 | 2.683 | 1.8 | 0.785 | 0.0485 |  |
| E26 | 2-Filtre | Bilateral d=9 | gamma(gamma=0.5) | bilateral(d=9,sigma_color=50,sigma_space=9) | otsu | none | 50 | 8 | 1.0 | 2.2 | 2.757 | -2.2 | 0.787 | 0.1117 |  |
| E27 | 2-Filtre | Laplacian (4-komşu) keskinleştirme | gamma(gamma=0.5) | laplacian_sharpen | otsu | none | 50 | 8 | 1.0 | 642.3 | 646.213 | 642.3 | 0.038 | 0.0998 |  |
| E28 | 2-Filtre | Laplacian (8-komşu) keskinleştirme | gamma(gamma=0.5) | laplacian8_sharpen | otsu | none | 50 | 8 | 1.0 | 837.6 | 839.472 | 837.6 | 0.025 | 0.0982 |  |
| E29 | 2-Filtre | Highboost k=3 | gamma(gamma=0.5) | highboost(k=3.0) | otsu | none | 50 | 8 | 1.0 | 566.8 | 573.3 | 566.8 | 0.038 | 0.079 |  |
| E30 | 2-Filtre | Gaussian 5x5 + unsharp | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | none | 50 | 8 | 1.0 | 1.5 | 2.214 | -1.1 | 0.732 | 0.0518 | ✓ |
| E31 | 3-Segmentasyon | sabit eşik T=58 (dev Otsu ort.) | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | fixed(T=58) | none | 50 | 8 | 1.0 | 2.2 | 2.828 | -0.4 | 0.726 | 0.0495 |  |
| E32 | 3-Segmentasyon | sabit eşik T=48 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | fixed(T=48) | none | 50 | 8 | 1.0 | 2.3 | 3.701 | 2.1 | 0.8 | 0.0499 |  |
| E33 | 3-Segmentasyon | Otsu | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | none | 50 | 8 | 1.0 | 1.5 | 2.214 | -1.1 | 0.732 | 0.0508 | ✓ |
| E34 | 3-Segmentasyon | Triangle | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | triangle | none | 50 | 8 | 1.0 | 3.9 | 4.183 | 3.9 | 0.853 | 0.053 |  |
| E35 | 3-Segmentasyon | Li | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | li | none | 50 | 8 | 1.0 | 5.7 | 6.025 | 5.7 | 0.802 | 0.0693 |  |
| E36 | 3-Segmentasyon | Adaptif Gauss b=151 C=-5 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | adaptive(block=151,C=-5) | none | 50 | 8 | 1.0 | 286.5 | 290.424 | 286.5 | 0.106 | 0.1809 |  |
| E37 | 3-Segmentasyon | Adaptif Gauss b=151 C=-15 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | adaptive(block=151,C=-15) | none | 50 | 8 | 1.0 | 8.7 | 9.083 | 8.7 | 0.53 | 0.1064 |  |
| E38 | 3-Segmentasyon | Adaptif Gauss b=301 C=-15 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | adaptive(block=301,C=-15) | none | 50 | 8 | 1.0 | 4.2 | 5.02 | 4.2 | 0.845 | 0.2014 |  |
| E39 | 3-Segmentasyon | Adaptif b=151 C=-5 ∧ >0.5·Otsu | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | adaptive(block=151,C=-5,global_floor=0.5) | none | 50 | 8 | 1.0 | 5.2 | 7.113 | 5.2 | 0.714 | 0.1083 |  |
| E40 | 3-Segmentasyon | K-means k=2 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | kmeans(k=2) | none | 50 | 8 | 1.0 | 1.6 | 2.28 | -1.4 | 0.738 | 0.0695 |  |
| E41 | 3-Segmentasyon | K-means k=3 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | kmeans(k=3) | none | 50 | 8 | 1.0 | 457.3 | 557.149 | 457.3 | 0.278 | 0.0968 |  |
| E42 | 4-Morfoloji | morfoloji yok | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | none | 50 | 8 | 1.0 | 1.5 | 2.214 | -1.1 | 0.732 | 0.0712 |  |
| E43 | 4-Morfoloji | erosion 5 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | erode5 | 50 | 8 | 1.0 | 3.3 | 3.962 | -3.3 | 0.602 | 0.0722 |  |
| E44 | 4-Morfoloji | dilation 5 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | dilate5 | 50 | 8 | 1.0 | 3.1 | 3.86 | 3.1 | 0.822 | 0.0539 |  |
| E45 | 4-Morfoloji | opening 3 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | open3 | 50 | 8 | 1.0 | 2.8 | 3.406 | -2.2 | 0.747 | 0.0517 |  |
| E46 | 4-Morfoloji | opening 7 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | open7 | 50 | 8 | 1.0 | 2.7 | 2.881 | 0.5 | 0.661 | 0.0516 |  |
| E47 | 4-Morfoloji | closing 7 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | close7 | 50 | 8 | 1.0 | 1.0 | 1.549 | 0.6 | 0.82 | 0.0523 | ✓ |
| E48 | 4-Morfoloji | opening 7 > closing 7 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | open7 > close7 | 50 | 8 | 1.0 | 3.1 | 3.86 | -2.9 | 0.72 | 0.0537 |  |
| E49 | 4-Morfoloji | closing 7 > opening 7 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | close7 > open7 | 50 | 8 | 1.0 | 2.4 | 2.49 | 1.8 | 0.774 | 0.0542 |  |
| E50 | 4-Morfoloji | opening 7 > fill holes | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | open7 > fill_holes | 50 | 8 | 1.0 | 2.7 | 2.881 | 0.5 | 0.734 | 0.1055 |  |
| E51 | 4-Morfoloji | opening 11 > fill holes | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | open11 > fill_holes | 50 | 8 | 1.0 | 3.4 | 3.742 | -3.4 | 0.756 | 0.1548 |  |
| E52 | 5-Ayırma | ayırma yok (CCL) | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | close7 | 50 | 8 | 1.0 | 1.0 | 1.549 | 0.6 | 0.82 | 0.0729 | ✓ |
| E53 | 5-Ayırma | watershed min_dist=7 σ=2 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | close7 | watershed(md=7,σ=2.0) | 50 | 8 | 1.0 | 10.0 | 10.602 | 10.0 | 0.673 | 0.2868 |  |
| E54 | 5-Ayırma | watershed min_dist=11 σ=2 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | close7 | watershed(md=11,σ=2.0) | 50 | 8 | 1.0 | 5.9 | 6.411 | 5.9 | 0.73 | 0.2809 |  |
| E55 | 5-Ayırma | watershed min_dist=15 σ=2 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | close7 | watershed(md=15,σ=2.0) | 50 | 8 | 1.0 | 3.3 | 3.912 | 3.3 | 0.772 | 0.3149 |  |
| E56 | 5-Ayırma | watershed min_dist=21 σ=2 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | close7 | watershed(md=21,σ=2.0) | 50 | 8 | 1.0 | 2.1 | 2.47 | 1.9 | 0.796 | 0.3243 |  |
| E57 | 6-min_area | min_area=0 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | close7 | 0 | 8 | 1.0 | 32.4 | 32.927 | 32.4 | 0.477 | 0.0462 |  |
| E58 | 6-min_area | min_area=50 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | close7 | 50 | 8 | 1.0 | 1.0 | 1.549 | 0.6 | 0.82 | 0.0527 | ✓ |
| E59 | 6-min_area | min_area=100 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | close7 | 100 | 8 | 1.0 | 1.1 | 1.378 | -1.1 | 0.848 | 0.053 |  |
| E60 | 6-min_area | min_area=200 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | close7 | 200 | 8 | 1.0 | 1.6 | 2.0 | -1.6 | 0.852 | 0.0524 |  |
| E61 | 6-min_area | min_area=400 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | close7 | 400 | 8 | 1.0 | 2.0 | 2.408 | -2.0 | 0.855 | 0.0543 |  |
| E62 | 6-min_area | min_area=800 | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | close7 | 800 | 8 | 1.0 | 3.2 | 3.521 | -3.2 | 0.851 | 0.0533 |  |
| E63 | 7-Ölçekleme | ölçek 1.0 (orijinal çözünürlük) | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | close7 | 50 | 8 | 1.0 | 1.0 | 1.549 | 0.6 | 0.82 | 0.0723 | ✓ |
| E64 | 7-Ölçekleme | ölçek 0.5 (INTER_AREA) | gamma(gamma=0.5) | gaussian(ksize=5) + unsharp(ksize=9,amount=1.0) | otsu | close7 | 50 | 8 | 0.5 | 2.1 | 2.665 | -1.7 | 0.783 | 0.0187 |  |

### Tablo 3. Aday pipeline'ların doğrulama performansı (n=5)

| Pipeline | Validation MAE | Validation RMSE | Validation Bias | Validation F1 (işaretçi) | Ortalama süre (s) | Karmaşıklık (adım) | Açıklama | Seçim |
|---|---|---|---|---|---|---|---|---|
| Baseline | 6.8 | 7.925 | -6.8 | 0.313 | 0.0543 | 2 | Otsu + bağlı bileşen (sabit) |  |
| Pipeline A | 2.4 | 2.449 | -2.4 | 0.786 | 0.0537 | 6 | Aşamalı deneylerde seçilen en iyi zincir |  |
| Pipeline B | 2.0 | 2.0 | -2.0 | 0.77 | 0.2861 | 7 | A ile aynı + distance transform watershed | ✓ Nihai |
| Pipeline C | 2.2 | 2.324 | -2.2 | 0.782 | 0.0693 | 6 | A ile aynı, segmentasyon: K-means k=2 |  |

Nihai pipeline parametreleri:

```json
{
  "name": "Pipeline B",
  "intensity": {
    "method": "gamma",
    "gamma": 0.5
  },
  "filters": [
    {
      "method": "gaussian",
      "ksize": 5
    },
    {
      "method": "unsharp",
      "ksize": 9,
      "amount": 1.0
    }
  ],
  "segmentation": {
    "method": "otsu"
  },
  "morphology": [
    {
      "op": "close",
      "size": 7
    }
  ],
  "separation": {
    "method": "watershed",
    "min_distance": 21,
    "smooth_sigma": 2.0
  },
  "min_area": 50,
  "connectivity": 8,
  "scale": 1.0
}
```

### Tablo 4. Test kareleri: gerçek ve tahmin edilen hücre sayıları

| Blok | Kare | Gerçek sayı | Baseline tahmini | Nihai tahmin | Baseline mutlak hata | Nihai mutlak hata |
|---|---|---|---|---|---|---|
| B1 | 20 | 25 | 18 | 30 | 7 | 5 |
| B1 | 21 | 24 | 22 | 30 | 2 | 6 |
| B1 | 22 | 24 | 20 | 28 | 4 | 4 |
| B1 | 23 | 24 | 23 | 34 | 1 | 10 |
| B1 | 24 | 23 | 20 | 30 | 3 | 7 |
| B2 | 43 | 27 | 34 | 27 | 7 | 0 |
| B2 | 44 | 26 | 37 | 30 | 11 | 4 |
| B2 | 45 | 26 | 38 | 28 | 12 | 2 |
| B2 | 46 | 28 | 43 | 30 | 15 | 2 |
| B2 | 47 | 27 | 45 | 27 | 18 | 0 |
| B3 | 57 | 31 | 23 | 34 | 8 | 3 |
| B3 | 58 | 31 | 26 | 37 | 5 | 6 |
| B3 | 59 | 31 | 24 | 33 | 7 | 2 |
| B3 | 60 | 31 | 25 | 33 | 6 | 2 |
| B3 | 61 | 31 | 24 | 35 | 7 | 4 |

### Tablo 5. Baseline ve nihai pipeline test performansı (n=15)

| Yöntem | MAE | RMSE | Bias | Exact-count Accuracy | Ortalama süre (s) |
|---|---|---|---|---|---|
| Baseline | 7.533 | 8.813 | 0.867 | 0.0 | 0.0438 |
| Nihai pipeline | 3.8 | 4.612 | 3.8 | 0.133 | 0.3263 |

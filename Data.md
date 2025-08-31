This page will have the explanation regarding the data

index / Unnamed: 0: satır indeksleri (kullanmasak olur).

Gene1, Gene2: cümlede etkileşimde olduğu belirtilen iki protein/gene adı (bilgi amaçlı).

Sentence: cümle metni; içinde etkileşim çifti [PROTEIN1]…[/PROTEIN1] ve [PROTEIN2]…[/PROTEIN2] ile işaretli.

Keywords: cümlede etkileşimi anlatan interaction keyword(ler). Çoklu olabilir, virgülle ayrılmış (örn. transcription, depends).

Direct dependency relations: keyword’lerin cümledeki parse ilişkileri (örn. nsubj(depends, transcription)); analize yardımcı, eğitim hedefi değil.

INO Type: ontolojideki etkileşim türünün etiketi (örn. regulation of transcription).

INO ID: o etkileşim türünün INO ontoloji kimliği (örn. INO_0000032).

Num. Keywords: gold anahtar kelime sayısı (kontrol/analiz için).

Keyword Identification (generation / extraction)
Girdi: Sentence (protein tag’lı).
Çıktı: Keywords listesini doğru üret (veya çok-etiketli sınıflandır).

INO Type / ID Prediction (multi-label)
Girdi: Sentence.
Çıktı: INO Type ve/veya INO ID (çoğu örnekte tek ID, ama mantık çok-etikli).
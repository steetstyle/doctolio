### Giriş

Eğer ```attention is all you need``` bu yazıdaki içerik ```is all you need to know``` :D. Şaka bi yana bu cümle ```attention is all you need``` bir makine öğrenmesi camiasında bi şekilde meme oldu. Attention mekanizmasını öğrenmek modern yapay zeka sistemleri üzerinde çalışan herkes için oldukça önemli bi yere sahip artık.

Bu konuyla ilgilenen herkesin en azından hayatında bir kere ```scaled dot-product attention``` fonksiyonunu bir kez kodlaması gerek. Bu bi noktada bu konu ile ilgilenenler için bir geçiş ayini gibi :D

Bu yazıda vaadedilen geniş ama sıkıştırılmış bir şekilde tecrübeli insanların hızlıca konular hakkındaki bilgisini tazeleme amacı güdüyor. Basit ```self attention```mekanizmasından ileri konular olan ```multi-head attention, position encoding ve verimli attention varyantları```nı inceleyeceğiz. Süreç boyunca benimsemeye yardımcı olması amacı ile örnek kod parçacıkları, görsel destekler ve sezgisel anlamtımlarla bilginin kalıcığını sağlamlaştırmayı temenni ediyorum.

İster bir interview için hazırlan, sunum için bilgilerini tazele veya basitçe bu konularla iç içe çalışmak için ilgileniyorsan, bu rehber bilmen gereken her şey için tek durak olmayı amaçlıyor.

## Öğreneceklerin:
- Attention mekanizması arkasındaki motivasyon ve transformer mimarisinin bu mekanizmadaki rolü
- Çeşitli attention mekanizma tipleri detaylarıyla birlikte (self-attention, multi-head attention, vb...)
- Attention mekanizmasını efektif yapmak için temel bileşenler
- Attemention bazlı modellerin training ve inference sürecini optimize etmek için bi kaç numara
- Attention mekanizmasındaki şuanki zorluklar ve gelecekte yönü

## Not:
Bu post attention mekanizması için giriş yazısı değildir, daha çok temel konseptler hakkındaki bilgisini tazelemek, sunum yapmak, interview sürecine hazırlanan bu konular üzerinde biraz veya tecrübeli insanları için bir rehber olmayı amaçlıyor. Ayrıca bunlar sadece konuları hatırlamama yardımcı olan ardarda bir token dizisi ve bu herkes için çok yararlı olmayabilir. Eğer bu attention'a denk geldiysen :D, kesinlikle aşağıdaki kaynaklara bi göz atmanı isterim bu sayede daha detaylı bilgileri ulaşabileceğinizden.

## Önerilen kaynaklar:
- Attention is All You Need (Vaswani et al., 2017)
- The Illustrated Transformer (Jay Alammar)
- The Annotated Transformer (Harvard NLP)

```
#include <iostream>
#include <vector>
#include <cmath>
#include <cassert>
#include <algorithm>

using Vector = std::vector<float>;
using Matrix = std::vector<Vector>;

// ------------------------------------------------------
// Transpoze fonksiyonu
// Bir matrisi satır-sütun yer değiştirerek döndürür
// ------------------------------------------------------
Matrix transpose(const Matrix &A) {
    size_t rows = A.size();
    size_t cols = A[0].size();

    Matrix result(cols, Vector(rows));
    for (size_t i = 0; i < rows; ++i) {
        for (size_t j = 0; j < cols; ++j) {
            result[j][i] = A[i][j];
        }
    }
    return result;
}

// ------------------------------------------------------
// Matris çarpımı (A x B)
// ------------------------------------------------------
Matrix matmul(const Matrix &A, const Matrix &B) {
    size_t n = A.size();       // A satır sayısı
    size_t m = B[0].size();    // B sütun sayısı
    size_t p = A[0].size();    // Ortak boyut
    assert(p == B.size());      // A ve B uyumlu olmalı

    Matrix B_T = transpose(B); // B'yi transpoze ederek daha iyi cache erişimi
    Matrix result(n, Vector(m, 0.0f));

    for (size_t i = 0; i < n; ++i) {         // A satırları
        for (size_t j = 0; j < m; ++j) {     // B sütunları
            float sum = 0.0f;
            for (size_t k = 0; k < p; ++k) { // Ortak boyut
                sum += A[i][k] * B_T[j][k];
            }
            result[i][j] = sum; // Sonucu matrise yaz
        }
    }
    return result;
}

// ------------------------------------------------------
// Softmax fonksiyonu
// Her satırdaki değerleri 0-1 arası normalize eder ve toplamını 1 yapar
// Numerik stabilite için maksimum değer çıkarılır
// ------------------------------------------------------
Matrix softmax(const Matrix &A) {
    Matrix result = A;
    for (auto &row : result) {
        size_t len = row.size();
        float max_val = *std::max_element(row.begin(), row.end()); // satır maksimumu

        // exp(x - max_val) ile overflow'u önlüyoruz
        Vector temp(len);
        float sum = 0.0f;
        for (size_t i = 0; i < len; ++i) {
            temp[i] = std::exp(row[i] - max_val);
            sum += temp[i];
        }

        // Normalize et (toplam = 1)
        for (size_t i = 0; i < len; ++i) {
            row[i] = temp[i] / sum;
        }
    }
    return result;
}

// ------------------------------------------------------
// Scaled Dot-Product Attention
// Q = query, K = key, V = value
// Attention = softmax(QK^T / sqrt(d_k)) V
// ------------------------------------------------------
Matrix scaled_dot_product_attention(const Matrix &Q, const Matrix &K, const Matrix &V) {
    size_t d_k = K[0].size();           // Key boyutu
    Matrix K_T = transpose(K);          // K transpoze
    Matrix scores = matmul(Q, K_T);     // Q * K^T = attention skorları

    // Skorları ölçeklendir (sqrt(d_k) ile)
    for (auto &row : scores) {
        for (float &val : row) {
            val /= std::sqrt(d_k);
        }
    }

    // Softmax ile olasılıklara çevir
    Matrix attn = softmax(scores);

    // Olasılıkları V matrisi ile çarp (weighted sum)
    Matrix output = matmul(attn, V);
    return output;
}

// ------------------------------------------------------
// Matrisi ekrana yazdırmak için yardımcı fonksiyon
// ------------------------------------------------------
void print_matrix(const Matrix &M, const std::string &name) {
    std::cout << name << ":\n";
    for (const auto &row : M) {
        for (float val : row)
            std::cout << val << "\t";
        std::cout << "\n";
    }
    std::cout << "\n";
}

// ------------------------------------------------------
// MAIN: örnek kullanım
// ------------------------------------------------------
int main() {
    // Örnek küçük matriksler
    Matrix Q = {{1, 0}, {0, 1}}; // query
    Matrix K = {{1, 0}, {0, 1}}; // key
    Matrix V = {{1, 2}, {3, 4}}; // value

    // Attention hesapla
    Matrix output = scaled_dot_product_attention(Q, K, V);

    // Sonucu yazdır
    print_matrix(output, "Attention Output");
    return 0;
}
```

# Transformerların yükselişi: Evriminin hikayesi

## RNN dönemi ve sınırları

2017 yılından önce RNN'ler NLP'lerin yapı taşıydı. Bu tür ağlar text'i ardarda işleyiyordu. Her bir kelime işlendiğinde arkadaki gizli durumları güncelliyordu, daha çok insanların bir yazıyı sağdan sola okuması gibi. Başlangıçta bu yaklaşım gerçtekten sezgilsel gibi görünüyordu ve bununla beraber bi kaç önemli sınırlarla geldi:

	1. Ardarda veriyi işlerken darboğaz: RNN'ler kelimeleri işlerken sıralı bi şekilde aynı anda 1 kelime işleyebiliyor , bu yüzden forward ve backward geçişleri ```O(sıra uzunluğu)``` paralelize edilemeyen işlem sayısı var. Bir kitap okuduğunuzu hayal edin kelimeyi okumadan, anlamadan ve bilgiyi özümsemeden bi sonraki kelime geçemiyorsunuz. Bu sıralı işleminin doğası gereği elinizdeki donanımın tüm gücünü kullanamayacağınız anlamına geliyordu, elinizde paralel işlem yapabilecek donanıma sahip olsanız bile. Bu yüzden RNN'ler modern GPU ve TPU'ların tam gücünü kullanmaktan yoksun kalıyorlardı. Bu yöntem ile büyük veri setlerini eğitmek haftalar hatta aylar alıyordu.

	2. Uzun mesafe bağımlılığı sorunu: RNN'ler O(sıra uzunluğu) kadar adım gerektiriyor kelimeler çiftleri arasındaki etkileşimi hesaplamak için. Bu yüzden uzun sıralı dizilerde context'i oluştururken sıkıntı yaşatıyor. Örneğin "Gölgenin altın huzurlu bir şekilde, sabahın ilk güneş ışıklarıyla yüzüne vurduğunda mırıldandı.". RNN "mırıldandı" kelimene gelene kadar "kedi" kelimesi arasındaki bağlantıyı kaybedebilir ki bu "kedi" cümledeki özne. fixed-length encoding vector'lerde bu bazen darboğaz problemi olarak adlandırılabiliyor. LSTM'ler ve GRUlar bu soruna çözüm olmak için bulundu fakat tam anlamıyla çözemediler.

	3. Kaybolan ve patlayan gradyanlar: RNNleri eğitirken aynı operasyonları ardarda uygulamak numerik olarak stabiliteyi azaltıyor. Gradyanlar ihmal ediliebilir değerleri shrinkleyebilir veya kontrolsüzce büyütebilir. Bu bi bakıma biraz problemlematik olabilir uzun mesafe bağımlılık içeren eğitimlerde.

### Transformer mimarisinin arkasında ki motivasyon
Bu mimari yaklaşımı tasarlayanların akıllarında 3 tane temel hedefi vardı:

	1. Paralel işlem gücünü maksimize etmek: Ya bütün kelimeleri aynı anda eş zamanlı olarak işleyebilseydik, sıralı olarak kelimeleri işlemek yerine? Bu bize modern donanumların tüm gücünden yararlanmamıza olanak sağlar. Tranformer mimarisi ```self-attention```mekanizması üzerinden buna erişebiliyor, training ve inference aşamalarını tüm kelimeleri işlerken paralel bir şekilde çalıştırarak.

	2. Yol uzunluğunu minimize etmek: Sıra uzunluğuna eşit yol uzunluğu oluşturarak, ilk kelime bütün içerideki kelimelerle birlikte son kelimeye kadar ulaşır. Transformer mimarisinde self-attention mekanizması ile herhangi iki kelimeyi direk etkileşime girmesi kelimelerin sıradaki  konumundan bağımsız olarak gerçekleşir. Bu 1'den başlayarak herhangi bir iki kelime arasındaki yol uzunluğuna eşit sabit bir yol uzunluğu oluşturur. Bu uzun yol bağımlılığı olan kelimeler için işleri kolaylaştırıyor.

	3. İşlemsel verimliliği optimize etmek: Çok güçlü modeller oluşturmak için verimli bi şekilde kelimelerin birbirleriyle etkileşime olanak tanımak gerekiyor. Transformer mimarları kendi attention mekanizması geliştirme sebeplerinin altında karşılanabilir hesaplama kompleksiteliği sağlamak özellikle kelime gösterimi boyutundan kısa olan sıra uzunluğu için. (Bu genellikle pratikte karşılaşılan bir durum)

RNN ve Transformer mimarisi arasındaki hesaplama kompleksiteliği:

Katman Tipi         Kompleksitelik      Sıralı operasyon sayısı
Attention           $O(n^2⋅d)$          O(1)
RNN                 $O(n⋅d^2)$          O(n)

### Ölçekleme yasaları: Transformerler ihtiyacımı olan şey mi?
Teknik detaylara girmeden önce Transformer mimar neden NLP dünyasında dominant bunu öğrenmekte fayda var.
- Transformers mimarisinde model boyutunu, eğittimiz veriyi, hesaplama kaynaklarımızı arttırarak elde ettiğimiz performansıda arttırabiliyoruz.
- Bu güç yasası herhangi bi yavaşlama belirtisi gözetmeksizin gözlemlenmiştir.
- Acaba bu modelleri yeterince ölçekleyebilirsek insan veya üstü bir seviyeye gelebilir mi?

#### Sonuç olarak:
- NLP görevlerinde çok iyi performans gösteriyorlar. Dil çevirimleri gibi.
- Önceki yaklaşımlara göre daha verimli bi şekilde eğitilibiliyorlar.
- Daha fazla hesaplama gücü ve veri ile kayda değer bir şekilde ölçeklenebiliyorlar.
- Sadece NLP görevlerinden öte protein folding ve computer vision gibi alanlardada başarılı.


## Self-Attention devrimi
Bu hedefleri mümkün kılan temel inovasyon self-attention mekanizması. RNNlerin aksine tek bir bilgiye odaklanmak yerine ilişkili olan tüm bilgileri yakalıyor. Self-attention mekanizması her bir kelime için bütün diğer kelimelerden dinamik olarak bilgiyi topluyor. Bu insaların karmaşık bi yazıyı nasıl okuduğuna karşın bir benzetme. Genellikle biz insanlar kitabı yada bilgiyi elde etmeye çalışırken gerideki ve ilerideki kelimelere/anlamlara bakarak birbirleri arasındaki ilişkiyi çıkarmaya çalışıyoruz.

Attention mekanizmasının hesaplama tarafı en temelinde  insan bilişinden ilham alarak modellerin gelen veriyi işlerken sadece belirli parçalarına odaklanmalarından örnek almıştır. Attentionı bir ```fuzzy lookup table```olarak düşünebilirsiniz. Normal geleneksel ```lookup table```lar her bir anahtarı bir değerle eşleştiriyor ama attention mekanizmasında bir anahtarın birden fazla açıdan birden fazla değeri olabilir ve bu değerlere göre farklı ağırlıklandırılmış sonuçlar döndürecek. Bu sıradaki farklı konuları ilişkilendirererk, attention katmanları sıralı verileri üzerinden bağlam üzerinde güçlü bir şekilde öğrenebiliyorlar ve bunun sonunda çalışma yapısıda modern derin öğrenmenin mimarisinin temel bileşenleriden biri haline geliyor.

## Queries, keys, ve values
Self-attention mekanizması akıllı bilgi temin eden bir sistem gibi çalışıyor. Her bir $x_i$ vektörü için üç farklı temsil oluşturuluyor.

### Query($q_i$):
	Vektörün o anki verdiği attention değerini temsilidir.

	-  Tüm önceki girdiler(keyler) ile karşılaştırılıp kendi $y_i$ çıktısı için bi ağırlık hesaplaması çıkarır.

	- Ağ bu temsili bir sonraki-hedef- token temsiline dönüştürür.

	- Inference aşamasında genellikle mevcut son token olur ve cachelenmesine gerek kalmaz.

### Key($k_i$):
	Diğer sorguların karşılaştılma yapacağı girdinin($x_i$) temsilidir.

	- Ağırlıklandırılmış attention skoru her bir konum için son çıktıyı verecek şekilde

	- Inference aşamsında verimlilik için cachelenir yeniden hesaplasının önüne geçmek için

	- Anahtarlar: Önceki tüm tokenlar ile ilişkilendirilmiş vektörler. Mevcut query ile karşılaştırma yapmak için kullanılır.

### Value($v_i$):
	Her bir konumdaki çıktıyı oluşturmak için gerçek içeriğin temsili.

	- Ağırlıklandırılmış attention skoru her bir konum için son çıktıyı verecek şekilde.

	- Inference aşamsında verimlilik için cachelenir.

	- Değerler: Diğer tüm tokenlar ile ilişkilendirilmiş vektörler, ağırlıklandırılmış toplamının(orjinal metin)mevcut attention odağını bulmak için çıktı vektörünü hesaplar.

#### Tercümesi:
	- Query ve key arasındaki benzerlik, valuenun ne kadar önemli olduğunu belirliyor.

	- Eğer attention spesifik bir kelime için yüksek ise. Model o andaki kelimenin bağlamının anlamda çok önemli olduğunu düşünür.

Klasik attention mekanizmasının avantajı bir token için bütün önceki tokenlara eşzamanlı olarak göz atabilmesidir. Yinede uzun diziler için bu çok maliyetli olabiliyor. Bu tarafı optimize etmek için iki farklı dal var ki bunları ileride tartışacağız.

### Soft attention vs. Hard attention
Daha önce bahsettiğimiz attention soft attentionlardan çünkü token sadece tek bir tokena(veya küçük bir token kümesine) dikkat etmiyor ama bütün tokenların bir ağrılıklandırışmış ortalaması var. Diferasiyelinin alınabilir olmasının ve gradyanın attention mekanizması üzerinden akabilmesi avatajları arasında fakat bunun için verimlilikten biraz fedakarlık yapmak gerekiyor. Hard attentionda ise bir tokenın (yada daha muhtemel olarak bir parça) diferensiyeli alınamayan bir örneklenmesini içerecek. Bu hesaplama kısmında daha verimli ama eğitmesi daha zor olan versiyonu. Buradaki ana fark ise ağırlıklandırılmış ortalamaları alıp almadığınız veya hard chunları seçmeniz.

### Global vs Local Attention
Global attention yönteminde, tüm durumlar (states) üzerinden karşılaştırma ve güncelleme için kullanılırken,
local attention, query çevresindeki yakın komşuluklara odaklanır. Global attention, uzun mesafeli bağımlılıklar içeren görevlerde bağlamı daha iyi yakalayabildiği için genellikle tercih edilir, local attention ise daha verimli olabiliyor ve paralelleştirmesi daha kolay yapılabiliyor.

### Transformer mimarisindeki self-attention mekanizması için tarif
#### Adım 1:
Gümülü temsiller ile beraber $X$ üzerinde ```query```leri, ```key```leri ve ```value```ları hesapla.

$q_i = W^Q x_i$ $k_i = W^K x_i$ $v_i = W^V x_i$
$Q = X W^Q$ $K = X W^K$ $V = X W^V$

#### Adım 2:
```Query```ler ve ```key```ler arasındaki attention skorunu hesapla.

$e_{ij} = q_i * k_j$
veya
$E = Q K^T$

#### Adım 3:
```Softmax``` fonskiyonu kullnarak attention skorlarını normalize et.

$a_{ij} = softmax(e_{ij}) = \frac{exp(e_{ij})}{\sum_k{exp(e_{ik})}}$
veya
$A = softmax(E)$


#### Adım 4:
Değerler üzerinden ağırlıklandırılmış toplamı al.

$Output_i = \sum_j a_{ij}v_j$
veya
$Output = AV$

Final eşitlik:

$Output = softmax(\frac{Q K^T}{\sqrt d_k})V$


## Çalışabilir hale getirelim: Temel bileşenler
Transformerın decoderlarını efektik hale getirmek için can alıcı bir kaç bileşen var. Bunların hepsine derinlemesine dalarak attention mekanizmasındaki rollerini anlamaya çalışalım bu bileşenlerin.

### Dot product içeren işlemdeki ölçekleme
Attention mekanizmasında $\sqrt{d_k}$ ölçekleme faktörü kritik ama genellikle gözden kaçan bir bileşenidir. Nokta çarpımlarının aşırı büyük değerler almasını önlemek amacıyla ortaya çıkarıldı.

#### Bu neden önemli?
$d_k$ ölçekleme faktörü olmadan ```key```lerin boyutu kontrolsüz büyüyor. ```Softmax``` fonksiyonu sonucu bölgelerin çok küçük gradyanların olduğun kısma götürüyor. Bu gradyanların kaybolmasına, numerik stabilizasyo problemlerine yol açarak, modelin daha zor eğitilmesine neden oluyor.

#### Not:
Niçin $\sqrt{d_k}$?

$R_k$ uzayındaki değerlere sahip bir vektör düşünelim.Ökliyden uzunluğu $\sqrt{k}c$ olur. Boyut arttıkça ortalama vektörlerin uzunluğunun ne kadar arttığını ifade eden bu miktarı ile bölerek normalize ediyoruz.

## Multi-Head Attention
Bir tane attention mekanizmasına sahip olmak yerine birden fazla attention mekanizmasını kullanmak daha verimli olabiliyor. Transformer mimarisinde işlemleri paralel olarak yapabilen bu her attention mekanizmasına "head" diyelim. Verilen input'a göre bu her "head" farklı perspektiflere odak atarak farklı şekilde öğrenebiliyor. Bazıları yakınlarda kelimlere ```attention``` vererek, bazıları uzun mesafe bağımlılara ```attention```vererek ve diğerleride dildeki diğer örüntülere dikkat vererek farklı şekillerde öğrenebiliyorlar. Dolayısıyla bu modele farklı perspektiflerden bilgileri toplayıp farklı konumlardan farklı temsillerle bilgiyi sunmasını sağlıyor.

### Multi-head Attentionın avantajları:
	- Paralelliştirme: Birden fazla ```attention``` mekanizması aynı anda işleme alınabiliyor.
	- Ayrık temsiller: Her bir ```head``` farklı noktalara odak atarak yorumlarını çeşitlendirebiliyorlar.
	- Arrtırılmış performans: Empirik olarak, ```multi-head attention``` tek bir ```attention```dan daha fazla performans gösteriyor :)

### Matematiksel olarak:
```Multi-head attention``` mekanizmasında, tüm ```embedding```lerimizi farklı parçılara ayırabilir ve farklı matrislerden geçirebiliriz. Bunu ```multi-head attention``` mekanizması olarak adlandırıyoruz. ```Head``` dediğimiz kısım tam olarak bölündüğü nokta aslında. Daha sonra bu bağımsız hareket eden ```attention```mekanizmaları birleştirilir ve gerekli olan boyuta lineer olarak birleştirilerek dönüştürülür.

$MultiHeadAttention(Q, K, V) = Concat(head_1, head_2, ... head_h) W^O$
 $where: head_i = Attention(Q W^Q, K W^K, V W^V)$


## Masked Attention
Attention maskeleri hangi input sıralarının dahil edileceğini hangilerinin yoksayılağını kontrol etmemizi sağlar. Özellikle ```autoregressive(bir sonraki token'ı önceki tokenlardan yola çıkarak tahmin etmek)``` olmak üzere maskele çeşitli senaryolarda çok önemli bir işlem. Modelin eğiitim sırasında daha ileri bakmasını engelleyerek bağlamını özellikle bazı noktalara odaklamak için.

### Nedensel dil modelleri ve causal masking
Nedensel dil modellerinde bi sonraki kelimeyi tahmin etmek isteriz. Bi sonraki kullanılan kelimelerin bilgisini kullanarak bu tahmin etmeyiz. Bu mantık çerçevesinde ```future token```olarak adlandırdığımız bu ilerideki kelimeleri training ve inference fazlarından ```masked self-attention``` mekanizmasını kullanarak saklarız. Bu mantığı uygulamadığımızda model ilerdeki kelimeleri kullanarak "hile" yapabiliyor training sürecinde.

Üst seviyelerde, modelden gelecek tokenlarla ilgili bilgiyi maskelenmek için, bu kelimelerin ```attention``` skorlarını softmax fonksiyonunu uygulamadan önce −∞ (veya çok büyük negatif bir değer) olarak ayarlarız. Bu sayede modelin maskelenmiş tokenları dikkate almamasını sağlarız.

Gelecektekli bilgileri maskelemek için ```self-attention```mekanizması kullanımı:
```Decorder```larda  ```self attention``` mekanizmasını kullanabilmek için, ```future token```ların kullanılmadığından emin olmamız gerekir. Bunu yapmak için şunları yapabiliriz:
	- Her bir adımda tüm ```key```ve ```query```ler içinden tüm ```future token```ları silebiliriz (verimsiz)
	- Paralelelleştirmeyi aktif etmek için tüm attention skorlarını −∞ a eşitleyerek maskeleyebiliriz.

```
Attention Skorları:     Maskeleme:              Maskelenmiş skorlar:
[[1,    2,      3],    [[0,     −∞,     −∞],    [[1,    −∞,     −∞],
 [4,    5,      6],  +  [0,     0,      −∞],  = [4,     5,      −∞],
 [7,    8,      9]]     [0,     0,      0]]     [7,     8,      9]]
```

Maskelemeyi kod üzerinde implemente etmek aslında oldukça basit:

```
#include <iostream>
#include <vector>
#include <cmath>
#include <limits>
#include <algorithm>
#include <cassert>

using Vector = std::vector<float>;
using Matrix = std::vector<Vector>;

// ------------------------------
// Transpose ve matmul fonksiyonları
// ------------------------------
Matrix transpose(const Matrix &A) {
    size_t rows = A.size();
    size_t cols = A[0].size();
    Matrix result(cols, Vector(rows));
    for (size_t i = 0; i < rows; ++i)
        for (size_t j = 0; j < cols; ++j)
            result[j][i] = A[i][j];
    return result;
}

Matrix matmul(const Matrix &A, const Matrix &B) {
    size_t n = A.size();
    size_t m = B[0].size();
    size_t p = A[0].size();
    assert(p == B.size());
    Matrix B_T = transpose(B);
    Matrix result(n, Vector(m, 0.0f));
    for (size_t i = 0; i < n; ++i)
        for (size_t j = 0; j < m; ++j)
            for (size_t k = 0; k < p; ++k)
                result[i][j] += A[i][k] * B_T[j][k];
    return result;
}

// ------------------------------
// Softmax (satır bazlı)
// ------------------------------
Matrix softmax(const Matrix &A) {
    Matrix result = A;
    for (auto &row : result) {
        float max_val = *std::max_element(row.begin(), row.end()); // numerik stabilite
        Vector temp(row.size());
        float sum = 0.0f;
        for (size_t i = 0; i < row.size(); ++i) {
            temp[i] = std::exp(row[i] - max_val); // overflow önleme
            sum += temp[i];
        }
        for (size_t i = 0; i < row.size(); ++i)
            row[i] = temp[i] / sum;
    }
    return result;
}

// ------------------------------
// Üst üçgen maskesi uygular (causal mask)
// i < j olan yerlere -inf koyar
// ------------------------------
void apply_mask(Matrix& mat) {
    size_t n = mat.size();
    for (size_t i = 0; i < n; ++i) {
        for (size_t j = i + 1; j < n; ++j) {
            mat[i][j] = -std::numeric_limits<float>::infinity();
        }
    }
}

// ------------------------------
// Masked Attention (causal)
// Attention = softmax((QK^T / sqrt(d_k)) + mask) V
// ------------------------------
Matrix masked_attention(const Matrix& query, const Matrix& key, const Matrix& value) {
    size_t d_k = query[0].size();

    // QK^T hesapla
    Matrix key_T = transpose(key);
    Matrix scores = matmul(query, key_T);

    // Skorları ölçeklendir (sqrt(d_k) ile)
    float scale = std::sqrt(static_cast<float>(d_k));
    for (auto &row : scores)
        for (float &val : row)
            val /= scale;

    // Üst üçgen maskesi uygula (causal attention)
    apply_mask(scores);

    // Softmax uygula
    Matrix attention_weights = softmax(scores);

    // Weighted sum ile output'u hesapla
    Matrix output = matmul(attention_weights, value);
    return output;
}

// ------------------------------
// Örnek kullanım
// ------------------------------
int main() {
    Matrix query = {{1.0, 0.0}, {0.0, 1.0}};
    Matrix key = {{1.0, 0.0}, {0.0, 1.0}};
    Matrix value = {{10.0, 0.0}, {0.0, 10.0}};

    Matrix out = masked_attention(query, key, value);

    std::cout << "Masked Attention Output:\n";
    for (const auto& row : out) {
        for (float val : row)
            std::cout << val << " ";
        std::cout << "\n";
    }

    return 0;
}
```

### Padding ve Batching
Causal masking modelin ```future token```lar ile ilgili bilgilere dokunmasını engellerken, bizim ayrıca başka ürdün bi maskeleme ile daha ilgilenmemiz gerek değişken uzunluklara karşın: ```padding masks```

#### Padding neden gerekli?
Gerçek dünya senaryolarında dizilerin uzunlukları genelde birbirinden farklıdır. Bunları paralel ve verilmli bi şekilde işleme almak için, bunları daha kısa dizilere ```pad```lememiz gerekiyor kısa uzunluktaki dizileri en uzun dizideki uzunlukla eşlemek için batch içerisindeki. Yinede modelin bu paddinglediğimiz tokenlardan etkilenmesini istemiyoruz.

#### Padding Masks:
Padding mask işlemi bir binary tensor gerçek bilgi içeren tokenları 1 ile işaretleyen ```padding```lenmiş değerleri 0 ile eşitleyen bir işlem. Causal mask bağlamındaki bu işlemle model sadece geçerli bilgi içeren ve ```future token``` olmayan bilgilere odaklanmış oluyor.

## Konumsal Temsil:
```Attention```ın kelime sırasına dayanan bi doğası olmadığından, bizim kelimelerin tam olarak nerede var olduğunu açıkca belirtmemiz gerekiyor. Bu yolu sağlamak için iki tane ana düzlük var önümüzde birincisi ```positional embeddings```ve ```positional encodings```

### Positional Embeddings
```Positional embedding```ler ```input embedding```lere eklenen öğrenmiş vektörler aslında dizideki her bir tokenın pozisoyununu temsil eden.

Özellikle $R^{Nxd}$ uzayında $N$ maximum dizi uzunluğu ve $d$ boyutuna sahip bir $P$ matrisi oluştururuz. $i$ numaralı token için ```position embedding``` $P[,,:]$ olarak verilir.
Bir kelimenin gömülü (embedded) temsilini alıyoruz, sonra o kelimenin pozisyonunun gömülü temsilini üzerine ekliyoruz. Yani, kelimenin anlamını ve nerede olduğunu birlikte modele veriyoruz.
$x^-_i = P_i + x_i$
bu değerin üzerinde ```self attention```mekanizmasını uyguluyoruz normalde yaptığımız gibi. Böylece model, aynı kelime farklı pozisyonda olduğunda (örneğin pozisyon i ile pozisyon j’de) onları farklı şekilde değerlendirebiliyor.

İmplementasyonu ise gerçekten çok basit:
1. Embedding matrisi oluştur.
2. Oluşturulan embedding matrisi random -0.1f ve +0.1f arasındaki sayılar ile doldur.
3. Girdi olarak batch_size x sequence_length x d_model uzunluğun batch matrisi alalım.
4. Bu girdi parametresini kullanarak her bir batch için oluşturduğumuz embedding matrisini ekleyelim.

```
#include <iostream>
#include <vector>
#include <random>
#include <stdexcept>

using Vector = std::vector<float>;
using Matrix = std::vector<Vector>;

// ------------------------------
// Positional Embedding sınıfı
// ------------------------------
class PositionEmbedding {
private:
    int max_len;            // Maksimum sequence uzunluğu
    int d_model;            // Feature boyutu (embedding boyutu)
    Matrix embedding_matrix; // [max_len x d_model] boyutunda embedding matrisi

public:
    // Constructor: max_len ve embedding boyutunu alır
    PositionEmbedding(int max_len_, int d_model_) : max_len(max_len_), d_model(d_model_) {
        // Rastgele sayı üreteci
        std::random_device rd;
        std::mt19937 gen(rd());
        std::uniform_real_distribution<float> dis(-0.1f, 0.1f);

        // Embedding matrisini oluştur ve rastgele değerlerle doldur
        embedding_matrix.resize(max_len);
        for (int i = 0; i < max_len; ++i) {
            embedding_matrix[i].resize(d_model);
            for (int j = 0; j < d_model; ++j) {
                embedding_matrix[i][j] = dis(gen);
            }
        }
    }

    // Girdi matrisine pozisyon embedding ekle
    void add_position_embedding(std::vector<Matrix>& input) {
        int batch_size = input.size();
        int sequence_length = input[0].size();

        if (sequence_length > max_len)
            throw std::out_of_range("Sequence length is longer than max_len!");

        // Batch ve sequence üzerinde dolaş
        for (int b = 0; b < batch_size; ++b) {
            for (int pos = 0; pos < sequence_length; ++pos) {
                for (int dim = 0; dim < d_model; ++dim) {
                    input[b][pos][dim] += embedding_matrix[pos][dim];
                }
            }
        }
    }
};

// ------------------------------
// Örnek kullanım
// ------------------------------
int main() {
    int batch_size = 2;
    int sequence_length = 4;
    int d_model = 8;

    // Batch için [batch_size x sequence_length x d_model] boyutunda sıfır matris oluştur
    std::vector<Matrix> input(batch_size, Matrix(sequence_length, Vector(d_model, 0.0f)));

    // Positional embedding objesi oluştur
    PositionEmbedding pos_emb(5000, d_model);

    // Embedding ekle
    pos_emb.add_position_embedding(input);

    // Sonucu yazdır
    for (int b = 0; b < batch_size; ++b) {
        std::cout << "Batch " << b << ":\n";
        for (int pos = 0; pos < sequence_length; ++pos) {
            std::cout << " Position " << pos << ": ";
            for (int dim = 0; dim < d_model; ++dim) {
                std::cout << input[b][pos][dim] << " ";
            }
            std::cout << "\n";
        }
        std::cout << "---------------------\n";
    }

    return 0;
}
```

Bu yöntemin dezavantajlarından biri her uzunluktaki bütün dizileri görmemiz gerektiği diğer türlü ilişkili ```position embedding```ler eğitilmiş olmuyor.Bi yandan avantajları kolayca implemente edilebiliyor ve gayet iyi çalışıyor.

### Positional Encoding
```Position encoding``` ```embedding```ler ile aynı yöntem çalışıyor aslında, tek fark konum vektörlerini öğrenmiyoruz sadece bir fonskiyon seçiyoruz $f: N -> R^k$ ve konumları gerçek sayılarla eşleştiriyoruz. Sonra arkamıza yaslanıp ```network```ümüzün bunların nasıl kodlanacağınız çözmesine izin veriyoruz. İyi seçilmiş bir fonksiyonun ile, eğitim sırasında daha uzun dizilerle başa çıkabiliriz(tabi bu dizilede çok iyi bir performans göstermesi pek olası değil ama en azından deneyebiliriz). Dezavantajı ise ```encoding```fonksiyonu şeçimindeki karmaşık ```hyperparameter```lar ve bu ```hyperparameter```lar implementasyonu biraz kompleksleştiriyor.

Hem ```embedding```ler hem ````encoding```ler için bolca farklı seçenek var. Nelerin mümkün olduğuna örnek vermek gerekirse işte bi kaç ipucu:

#### Sinusoidal position encoding
Değişen periyotlarda sinuzoidal fonksiyonları birleştirebiliriz.

$PE_{(pos, 2i)} = sin(pos/10000^{2i/d})$ ve $PE_{(pos, 2i+1)} = cos(pos/10000^{2i/d})$

İşleri basitleştirmek ve anlamayı basitleştirmek için bölen kısmını basitleştirebiliriz $n = 10000$ değerini kullanarak:

$\frac{1}{n^{2i/d}} = n^{-\frac{2i}{d}}$
$ = e^{log(n^{-\frac{2i}{d}})}$
$ = e^{-\frac{2i}{d} log(n)}$

ve işte implementasyonumuz.


```
#include <iostream>
#include <vector>
#include <cmath>
#include <iomanip>

using Vector = std::vector<float>;
using Matrix = std::vector<Vector>;

// --------------------------------------------
// Sinüs ve Cos tabanlı Positional Encoding
// --------------------------------------------
Matrix positional_encoding(int sequence_length, int d_model, float n = 10000) {
    // [sequence_length x d_model] boyutunda sıfır matrisi
    Matrix pos_enc(sequence_length, Vector(d_model, 0.0f));

    for (int pos = 0; pos < sequence_length; ++pos) {
        for (int i = 0; i < d_model; ++i) {
            // Pozisyon ve boyut için çarpan (div_term)
            float exponent = (2.0f * std::floor(i / 2.0f)) / static_cast<float>(d_model);
            float div_term = std::pow(n, -exponent);

            // Çift indekslerde sin, tek indekslerde cos
            if (i % 2 == 0) {
                pos_enc[pos][i] = std::sin(pos * div_term);
            } else {
                pos_enc[pos][i] = std::cos(pos * div_term);
            }
        }
    }

    return pos_enc;
}

// --------------------------------------------
// Örnek kullanım
// --------------------------------------------
int main() {
    int seq_len = 5;   // Sequence uzunluğu
    int d_model = 8;   // Feature boyutu

    auto encoding = positional_encoding(seq_len, d_model);

    // Sayıları daha okunaklı göstermek için precision ayarı
    std::cout << std::fixed << std::setprecision(4);
    for (int pos = 0; pos < seq_len; ++pos) {
        std::cout << "Position " << pos << ": ";
        for (int i = 0; i < d_model; ++i) {
            std::cout << encoding[pos][i] << " ";
        }
        std::cout << "\n";
    }

    return 0;
}
```

#### Attention with Linear Bias(ALiBi)
"Uzak" kelimelerden ziyade "yakın" kelimelere odaklanmaktadır.

$\alpha_i = softmax(k_{1:n}q_i + [-i, ..., -1, 0 ,1, ..., -(n - i)])$
$k_{1:n}$ dizideki ```key```, $q_i$ ise  i. sıradaki ```token```ın ```query``` vektörüdür, $[-i, ..., -1, 0 ,1, ..., -(n - i)]$ ise linear bias terimidir ve ```attention``` mekanizmasını daha yakın kelimelere odaklanacak şekilde yönlendirir. Buradaki bias terimi uzaklık arttıkça değeri daha negatif yaparak ```attention```skorunu düşürür ve modelin yakındaki kelimelere öncelik vermesini sağlar.

```
#include <iostream>
#include <vector>
#include <cmath>
#include <algorithm>
#include <iomanip>

using Vector = std::vector<float>;
using Matrix = std::vector<Vector>;

// --------------------------------------------
// Matris çarpımı ve transpozeyi önceki örneklerden kullanabilirsiniz
// --------------------------------------------
Matrix transpose(const Matrix& A) {
    size_t rows = A.size();
    size_t cols = A[0].size();
    Matrix result(cols, Vector(rows));
    for (size_t i = 0; i < rows; ++i)
        for (size_t j = 0; j < cols; ++j)
            result[j][i] = A[i][j];
    return result;
}

Matrix matmul(const Matrix& A, const Matrix& B) {
    size_t n = A.size();
    size_t m = B[0].size();
    size_t p = A[0].size();
    Matrix B_T = transpose(B);
    Matrix result(n, Vector(m, 0.0f));
    for (size_t i = 0; i < n; ++i)
        for (size_t j = 0; j < m; ++j)
            for (size_t k = 0; k < p; ++k)
                result[i][j] += A[i][k] * B_T[j][k];
    return result;
}

// Softmax fonksiyonu
Matrix softmax(const Matrix& A) {
    Matrix result = A;
    for (auto& row : result) {
        float max_val = *std::max_element(row.begin(), row.end());
        float sum = 0.0f;
        for (auto& val : row) {
            val = std::exp(val - max_val);
            sum += val;
        }
        for (auto& val : row)
            val /= sum;
    }
    return result;
}

// --------------------------------------------
// ALiBi bias matrisi oluşturma
// --------------------------------------------
Matrix build_alibi_bias(int sequence_length, float slope) {
    Matrix bias(sequence_length, Vector(sequence_length, 0.0f));
    for (int i = 0; i < sequence_length; ++i) {
        for (int j = 0; j < sequence_length; ++j) {
            int distance = j - i;
            // Sadece ileri yönlü (causal) bias ekliyoruz
            bias[i][j] = distance > 0 ? -slope * distance : 0.0f;
        }
    }
    return bias;
}

// --------------------------------------------
// ALiBi attention hesaplama
// --------------------------------------------
Matrix alibi_attention(const Matrix& Q, const Matrix& K, const Matrix& V, float slope) {
    int d_k = Q[0].size();
    // Dot-product attention skorlarını hesapla
    Matrix scores = matmul(Q, transpose(K));
    float scale = std::sqrt(static_cast<float>(d_k));
    for (auto& row : scores)
        for (auto& val : row)
            val /= scale;

    // ALiBi bias ekle
    Matrix bias = build_alibi_bias(Q.size(), slope);
    for (size_t i = 0; i < scores.size(); ++i)
        for (size_t j = 0; j < scores[i].size(); ++j)  // hata burada düzeltildi
            scores[i][j] += bias[i][j];

    // Softmax uygula ve output'u hesapla
    Matrix attention_weights = softmax(scores);
    return matmul(attention_weights, V);
}

// --------------------------------------------
// Matris yazdırma fonksiyonu
// --------------------------------------------
void print_matrix(const Matrix& M, const std::string& name) {
    std::cout << name << ":\n";
    for (const auto& row : M) {
        for (float val : row)
            std::cout << val << "\t";
        std::cout << "\n";
    }
    std::cout << "\n";
}

// --------------------------------------------
// Örnek kullanım
// --------------------------------------------
int main() {
    Matrix Q = {{1.0, 0.0}, {0.0, 1.0}, {1.0, 1.0}};
    Matrix K = {{1.0, 0.0}, {0.0, 1.0}, {1.0, 1.0}};
    Matrix V = {{10.0, 0.0}, {0.0, 10.0}, {5.0, 5.0}};

    float slope = 0.5;  // Daha büyük değer, uzak pozisyonlara daha güçlü negatif bias

    Matrix output = alibi_attention(Q, K, V, slope);

    print_matrix(output, "ALiBi Attention Output");

    return 0;
}
```

### Feed Forward Networks
Self-attention mekanizmasında eleman bazlı ```non-linear``` işlemler olduğundan aslında sadece ```value``` vektörlerinin ortalamasını almaktan ibaret. Buna çözüm olarak çıktıya ```feed-forwardlayer ```  uygulayabiliriz tüm ```attention``` çıktısı için ```non-linear``` aktivasyon (ek olarak ifade gücü) sağlayarak. ```Attention layer```a uyguladıktan sonra, her bir konum ```feed-forward neural network``` üzerinden gidecek. Bu modelin odaklanılan bilgiyi dönüştürmesini ve işleme ```non-linear```lik katmasını sağlar.
$FFN(x) = ReLU(xW_1 + b_1) W_2 + b_2$

LLaMa modelinde kullanılan modern MLP implemetasyonu bundan çokta komplike değil:

```
#include <iostream>
#include <vector>
#include <cmath>
#include <random>

using Vector = std::vector<float>;
using Matrix = std::vector<Vector>;

// --------------------------------------------
// Aktivasyon fonksiyonları
// --------------------------------------------
float sigmoid(float x) {
    return 1.0f / (1.0f + std::exp(-x));
}

// SiLU / Swish: x * sigmoid(x)
float silu(float x) {
    return x * sigmoid(x);
}

// --------------------------------------------
// Element-wise çarpım
// --------------------------------------------
Vector elementwise_mul(const Vector& a, const Vector& b) {
    Vector out(a.size());
    for (size_t i = 0; i < a.size(); ++i)
        out[i] = a[i] * b[i];
    return out;
}

// --------------------------------------------
// Dropout
// --------------------------------------------
Vector dropout(const Vector& x, float prob, bool training) {
    if (!training) return x;

    std::random_device rd;
    std::mt19937 gen(rd());
    std::bernoulli_distribution dist(1.0f - prob);

    Vector out = x;
    for (auto& val : out)
        val *= dist(gen) ? 1.0f : 0.0f;
    return out;
}

// --------------------------------------------
// Matris-vektör çarpımı
// --------------------------------------------
Vector matmul(const Matrix& mat, const Vector& vec) {
    size_t rows = mat.size();
    size_t cols = vec.size();
    Vector out(rows, 0.0f);

    for (size_t i = 0; i < rows; ++i) {
        for (size_t j = 0; j < cols; ++j) {
            out[i] += mat[i][j] * vec[j];
        }
    }
    return out;
}

// --------------------------------------------
// Rastgele matris üretimi (normal dağılım)
// --------------------------------------------
Matrix random_matrix(int rows, int cols) {
    std::random_device rd;
    std::mt19937 gen(rd());
    std::normal_distribution<float> dist(0.0f, 0.02f);

    Matrix mat(rows, Vector(cols));
    for (int i = 0; i < rows; ++i)
        for (int j = 0; j < cols; ++j)
            mat[i][j] = dist(gen);

    return mat;
}

// --------------------------------------------
// MLP sınıfı
// --------------------------------------------
class MLP {
public:
    MLP(int dim, int hidden_dim, float dropout_rate = 0.1f)
        : dim(dim), hidden_dim(hidden_dim), dropout_rate(dropout_rate) 
    {
        // Ağırlıkları rastgele başlat
        w1 = random_matrix(hidden_dim, dim);
        w2 = random_matrix(dim, hidden_dim);
        w3 = random_matrix(hidden_dim, dim);
    }

    Vector forward(const Vector& x_input, bool training = true) {
        // 1. hidden layer ve SiLU aktivasyonu
        Vector x1 = matmul(w1, x_input);
        for (auto& val : x1)
            val = silu(val);

        // 2. skip/elementwise branch
        Vector x3 = matmul(w3, x_input);

        // 3. Gated linear unit benzeri element-wise çarpım
        Vector x = elementwise_mul(x1, x3);

        // 4. Output layer
        x = matmul(w2, x);

        // 5. Dropout
        x = dropout(x, dropout_rate, training);
        return x;
    }

private:
    int dim, hidden_dim;
    float dropout_rate;
    Matrix w1, w2, w3;
};

// --------------------------------------------
// Test
// --------------------------------------------
int main() {
    int dim = 4;
    int hidden_dim = 8;
    MLP mlp(dim, hidden_dim);

    Vector input = {0.5f, -0.2f, 0.1f, 0.9f};
    Vector output = mlp.forward(input);

    std::cout << "MLP output:\n";
    for (float val : output)
        std::cout << val << " ";
    std::cout << std::endl;

    return 0;
}
```

## Training numaraları:
### Training numarası #1: Layer normalization [Ba et al., 2016]#
Verilen ```layer```üzerindeki parametreleri eğitmek biraz zor oluyor çünkü ```layer```dan gelen girdiler sürekli kayıyor. Bunu şuna benzetebiliriz, diyelim ki her gün başka bir kalemle yazı yazmaya öğrenmeye çalışıyorsun: biri uzun, biri kısa, biri kayıyor... zor değil mi? :) Aslında ```layer normalization```ile diyoruz ki "Al işte sana her gün aynı tutuşta, aynı kalem." bu sayede artık her gün her seferinde kaleme uyum sağlamak yerine sadece öğrenmeye odaklanabilirsin. Peki ```layer normalization```bunu nasıl yapıyor:
- Gelen veriyi bir sakinleştirelim diyor
- Veriyi ortalama 0, standart sapma 1 olacak şekilde normalize ediyor.

Böylece ```layer``` neyle çalışıtığını daha iyi biliyor, training süreci daha kararlı hale geliyor ve öğrenmek daha kolaylaşıyor, buna ulaşmak için 2 farklı normalizasyon tekniği var bunlardan biri ```LayerNorm``` diğeri ise ```RMSNorm```:

#### Layer Norm:
```
#include <iostream>
#include <cmath>
#include <vector>

using Vector = std::vector<float>;

// --------------------------------------------
// Layer Normalization
// --------------------------------------------
class LayerNorm {
public:
    LayerNorm(int dim, float eps = 1e-8f)
        : eps(eps), weight(dim, 1.0f), bias(dim, 0.0f) {}

    Vector forward(const Vector &x) {
        // Ortalama hesapla
        float mean = 0.0f;
        for (float v : x) mean += v;
        mean /= x.size();

        // Varyans hesapla
        float var = 0.0f;
        for (float v : x) var += (v - mean) * (v - mean);
        var /= x.size();

        float stdv = std::sqrt(var + eps);

        // Normalizasyon uygula ve ağırlık/bias ekle
        Vector out(x.size());
        for (size_t i = 0; i < x.size(); ++i) {
            out[i] = ((x[i] - mean) / stdv) * weight[i] + bias[i];
        }

        return out;
    }

private:
    float eps;
    Vector weight, bias;
};

// --------------------------------------------
// Test
// --------------------------------------------
int main() {
    Vector input = {1.0f, 2.0f, 3.0f, 4.0f};

    LayerNorm ln(input.size());
    Vector ln_out = ln.forward(input);

    std::cout << "LayerNorm output: ";
    for (auto v : ln_out) std::cout << v << " ";
    std::cout << std::endl;

    return 0;
}
```


### RMS Norm:
```
#include <iostream>
#include <cmath>
#include <vector>

using Vector = std::vector<float>;

// --------------------------------------------
// RMS Normalization
// --------------------------------------------
class RMSNorm {
public:
    RMSNorm(int dim, float eps = 1e-8f)
        : eps(eps), weights(dim, 1.0f) {}  // ağırlıkları 1.0 ile başlat

    Vector forward(const Vector& x) {
        // RMS (Root Mean Square) hesapla
        float mean_sq = 0.0f;
        for (float v : x) mean_sq += v * v;
        mean_sq /= x.size();

        float rms = std::sqrt(mean_sq + eps);

        // Normalizasyon uygula ve ağırlıkla çarp
        Vector out(x.size());
        for (size_t i = 0; i < x.size(); ++i) {
            out[i] = (x[i] / rms) * weights[i];
        }

        return out;
    }

private:
    float eps;
    Vector weights;
};

// --------------------------------------------
// Test
// --------------------------------------------
int main() {
    Vector input = {1.0f, 2.0f, 3.0f, 4.0f};

    RMSNorm rmsnorm(input.size());
    Vector rmsnorm_out = rmsnorm.forward(input);

    std::cout << "RMSNorm output: ";
    for (auto v : rmsnorm_out) std::cout << v << " ";
    std::cout << std::endl;

    return 0;
}
```


### Training numarası #2: Residual connections [**He et al., 2016]#
```Residual connection```larbasit ama güçlü bir teknik ```computer vision```dan gelme, ```deep network``` train ederken ```gradient```lerin ```network``` üzerinden daha kolay akmasına izin verir. ```Deep network```ler ```identity function```u tanırken çok iyi değiller. Bu yüzden ```raw embedding```leri bir sonraki ```layer``` üzerine direk paslayabiliriz, bu sayede ```network```ün önemli veya kaybolan bilgileri hala bir çok ```layer``` üzerinden işlenebiliyor.

```
#include <iostream>
#include <vector>
#include <cmath>
#include <random>
#include <iomanip>

using Vector = std::vector<float>;
using Matrix = std::vector<Vector>;

// --------------------------------------------
// Önceki örneklerden temin edilen fonksiyonlar:
// matmul, transpose, softmax, alibi_attention, random_matrix
// LayerNorm, MLP, Linear sınıfları
// add ve apply_layer_norm
// --------------------------------------------

Matrix add(const Matrix& A, const Matrix& B) {
    Matrix result = A;
    for (size_t i = 0; i < A.size(); ++i)
        for (size_t j = 0; j < A[i].size(); ++j)
            result[i][j] += B[i][j];
    return result;
}

Matrix apply_layer_norm(const Matrix& M, LayerNorm& norm) {
    Matrix result;
    for (const auto& row : M)
        result.push_back(norm.forward(row));
    return result;
}

// --------------------------------------------
// Transformer Block
// --------------------------------------------
class TransformerBlock {
public:
    TransformerBlock(int dim, int hidden_dim, float slope = 0.5f, float dropout_rate = 0.1f)
        : norm1(dim), norm2(dim),
          wq(dim, dim), wk(dim, dim), wv(dim, dim),
          mlp(dim, hidden_dim, dropout_rate),
          slope(slope) {}

    Matrix forward(const Matrix& x) {
        // 1. LayerNorm + Attention
        Matrix x_norm1 = apply_layer_norm(x, norm1);

        Matrix query = wq.forward(x_norm1);
        Matrix key   = wk.forward(x_norm1);
        Matrix value = wv.forward(x_norm1);

        Matrix attn_output = alibi_attention(query, key, value, slope);

        // Residual connection
        Matrix res1 = add(x, attn_output);

        // 2. LayerNorm + Feed-Forward
        Matrix x_norm2 = apply_layer_norm(res1, norm2);
        Matrix ff_out;
        for (const auto& vec : x_norm2)
            ff_out.push_back(mlp.forward(vec, true));

        // Residual connection
        Matrix res2 = add(res1, ff_out);

        return res2;
    }

private:
    LayerNorm norm1, norm2;
    Linear wq, wk, wv;
    MLP mlp;
    float slope;
};

// --------------------------------------------
// Test
// --------------------------------------------
int main() {
    int seq_len = 3;
    int dim = 4;
    int hidden_dim = 8;

    Matrix input = {
        {0.1f, 0.2f, 0.3f, 0.4f},
        {0.5f, 0.6f, 0.7f, 0.8f},
        {0.9f, 1.0f, 1.1f, 1.2f}
    };

    TransformerBlock block(dim, hidden_dim);

    Matrix output = block.forward(input);

    std::cout << "Transformer Block Output:\n";
    std::cout << std::fixed << std::setprecision(4);
    for (const auto& row : output) {
        for (float val : row)
            std::cout << val << "\t";
        std::cout << "\n";
    }

    return 0;
}
```

Bu bileşenler ve teknikler birlikte çalıştığında ```transformer``` mimarisini güçlü ve eğitilebilir yapıyor. Birazdan ```transformer```modellerini deployment aşamasında nasıl daha verimli yapabileceğimiz hakkında ```inference``` aşaması pratiklerine bakacağız.


## Inference pratikleri
```Transformer``` modelleri oldukça güçlü modeller ama hesaplama aşamasında oldukça hesabı kabarık olabilir, özellikle ```inference``` aşamasında, bu yüzden bi kaç optimizasyon tekniği hakkında konuşalım istiyorum.

### KV Caching
```Transformer``` mimarisindeki  ```autoregressive decoding```işlemi için ```key-value cache```leme yöntemien çok kullanılan ve en önemli optimizasyon tekniklerinden biri.

#### Nasıl çalışıyor:
1. Her bir ```layer```da hesaplandıktan sonra key ve value tensörlerini kaydet.
2. Sadece gerekli adımlarda yeni ```token```lar için ```query```'i hesapla ve önceden cachelenmiş ```key``` ve ```value``` kullan.

#### Yararları:
	- Uzun dizilerde önemli miktarda hesapala yükünü düşürüyor.
	- Özellikle ```autoregressive generation``` tarafında efektif.

```
#include <iostream>
#include <vector>
#include <algorithm>
#include <stdexcept>

// Alias
using Vector = std::vector<float>;

// KVCache: Key ve Value cache'lerini saklamak için
class KVCache {
public:
    KVCache(int max_batch_size, int max_seq_length, int num_heads, int head_dim)
        : max_batch_size(max_batch_size), max_seq_length(max_seq_length),
          num_heads(num_heads), head_dim(head_dim) {
        init_cache();
    }

private:
    void init_cache() {
        size_t total_size = (size_t)max_batch_size * max_seq_length * num_heads * head_dim;
        key_cache.resize(total_size, 0.0f);
        value_cache.resize(total_size, 0.0f);
    }

    inline size_t index(int b, int t, int h, int d) const {
        if (b >= max_batch_size || t >= max_seq_length || h >= num_heads || d >= head_dim) {
            throw std::out_of_range("KVCache index out of bounds");
        }
        // Row-major flattening: b -> t -> h -> d
        return ((size_t)b * max_seq_length * num_heads * head_dim)
             + ((size_t)t * num_heads * head_dim)
             + ((size_t)h * head_dim)
             + (size_t)d;
    }

public:
    // Key ve Value'lara erişim
    float& key(int b, int t, int h, int d) { return key_cache[index(b,t,h,d)]; }
    float& value(int b, int t, int h, int d) { return value_cache[index(b,t,h,d)]; }

    const float& key(int b, int t, int h, int d) const { return key_cache[index(b,t,h,d)]; }
    const float& value(int b, int t, int h, int d) const { return value_cache[index(b,t,h,d)]; }

    // Cache'i sıfırla
    void clear() {
        std::fill(key_cache.begin(), key_cache.end(), 0.0f);
        std::fill(value_cache.begin(), value_cache.end(), 0.0f);
    }

private:
    int max_batch_size;
    int max_seq_length;
    int num_heads;
    int head_dim;

    Vector key_cache;
    Vector value_cache;
};

int main() {
    KVCache cache(2, 4, 2, 3); // batch=2, seq_len=4, num_heads=2, head_dim=3

    // Örnek key ve value atama
    cache.key(0,0,0,0) = 0.1f;
    cache.key(0,0,0,1) = 0.2f;
    cache.key(0,0,0,2) = 0.3f;

    cache.value(0,0,0,0) = 1.1f;
    cache.value(0,0,0,1) = 1.2f;
    cache.value(0,0,0,2) = 1.3f;

    std::cout << "Keys for batch=0, seq=0, head=0: ";
    for (int d = 0; d < 3; ++d) std::cout << cache.key(0,0,0,d) << " ";
    std::cout << "\n";

    std::cout << "Values for batch=0, seq=0, head=0: ";
    for (int d = 0; d < 3; ++d) std::cout << cache.value(0,0,0,d) << " ";
    std::cout << "\n";

    cache.clear();
    std::cout << "After clear(), first key element = " << cache.key(0,0,0,0) << "\n";

    return 0;
}
```

Önceden implemente ettiğimiz ```TransformerBlock```umuz genişletip KVCache'i implemente ederek daha verimli olur dediğimiz yöntemi uygulayabiliriz:

```
class TransformerBlock {
public:
    TransformerBlock(int dim, int hidden_dim, KVCache* cache = nullptr, float slope = 0.5f)
        : norm1(dim), norm2(dim), wq(dim, dim), wk(dim, dim), wv(dim, dim),
          mlp(dim, hidden_dim), slope(slope), kv_cache(cache) {}

    Matrix forward(const Matrix &x, int batch_idx = 0) {
        // LayerNorm uygulanır
        Matrix x_norm1 = apply_layer_norm(x, norm1);

        // Query oluştur
        Matrix query = wq.forward(x_norm1);

        Matrix key, value;
        if (kv_cache != nullptr) {
            get_or_compute_key_value(x_norm1, key, value, batch_idx);
        } else {
            key = wk.forward(x_norm1);
            value = wv.forward(x_norm1);
        }

        // Attention (ALiBi veya başka) uygulanır
        Matrix attn_output = alibi_attention(query, key, value, slope);

        // Residual bağlantı
        Matrix res1 = add(x, attn_output);

        // LayerNorm ve MLP
        Matrix x_norm2 = apply_layer_norm(res1, norm2);
        Matrix ff_out;
        for (const auto& vec : x_norm2) {
            ff_out.push_back(mlp.forward(vec, true));
        }

        Matrix res2 = add(res1, ff_out);
        return res2;
    }

private:
    void get_or_compute_key_value(const Matrix& x, Matrix& key, Matrix& value, int batch_idx) {
        size_t sequence_length = x.size();
        size_t dim = x[0].size();

        key.resize(sequence_length, Vector(dim));
        value.resize(sequence_length, Vector(dim));

        // Yeni hesaplanacak zaman adımlarını belirle
        std::vector<size_t> compute_indices;
        for (size_t t = 0; t < sequence_length; t++) {
            // 0 değeri ile kontrol etmek yerine uygun bir sentinel veya flag kullan
            bool empty = true;
            for (size_t d = 0; d < dim; d++) {
                if (kv_cache->key(batch_idx, t, 0, d) != 0.0f) {
                    empty = false;
                    break;
                }
            }
            if (empty) compute_indices.push_back(t);
        }

        if (!compute_indices.empty()) {
            Matrix x_to_compute;
            for (size_t t : compute_indices) x_to_compute.push_back(x[t]);

            Matrix computed_keys = wk.forward(x_to_compute);
            Matrix computed_values = wv.forward(x_to_compute);

            for (size_t i = 0; i < compute_indices.size(); i++) {
                size_t t = compute_indices[i];
                for (size_t d = 0; d < dim; d++) {
                    kv_cache->key(batch_idx, t, 0, d) = computed_keys[i][d];
                    kv_cache->value(batch_idx, t, 0, d) = computed_values[i][d];
                }
            }
        }

        // Cache’den oku
        for (size_t t = 0; t < sequence_length; t++) {
            for (size_t d = 0; d < dim; d++) {
                key[t][d] = kv_cache->key(batch_idx, t, 0, d);
                value[t][d] = kv_cache->value(batch_idx, t, 0, d);
            }
        }
    }

private:
    LayerNorm norm1, norm2;
    Linear wq, wk, wv;
    MLP mlp;
    float slope;
    KVCache* kv_cache;
};
```

### Top-k sampling
En yüksek olasılığa sahip $k$ tane kelime içinden biraz rastgelelik eklenir ve seçimlerde tekrar aynı kelimeler çıkmaz.

```
#include <iostream>
#include <vector>
#include <algorithm>
#include <numeric>
#include <limits>

using Vector = std::vector<double>;

Vector top_k_logits(const Vector& logits, size_t k) {
    if (k == 0) throw std::out_of_range("k number cannot be 0");
    if (k >= logits.size()) return logits;

    std::vector<size_t> indices(logits.size());
    std::iota(indices.begin(), indices.end(), 0);

    std::partial_sort(indices.begin(), indices.begin() + k, indices.end(),
        [&logits](size_t i, size_t j) { return logits[i] > logits[j]; });

    Vector output(logits.size(), -std::numeric_limits<double>::infinity());
    for (size_t i = 0; i < k; i++) {
        output[indices[i]] = logits[indices[i]];
    }

    return output;
}

int main() {
    Vector logits = {1.0, 2.0, 0.5, 3.0, 0.1};

    Vector output = top_k_logits(logits, 2);
    for (double val : output) {
        std::cout << val << "\t";
    }
    std::cout << std::endl;

    return 0;
}
```

```top-k``` yönteminde biz sadece en yüksek olasılıklı k adet eleman içeren kümeyi bulup geri kalan elemanları eksi sonsuz değeri ile değiştiriyoruz.

### Top-p(nucleus) sampling
Olasılık sırasına göre dizilmiş kelimelerden, toplam olasılığı $p$'yi geçen en küçük küme alınır ve bu kümeden rastgele seçim yapılır. Toplam olasılığı baz aldığı için kadarını değil yeterliliği baz alır.


```
#include <iostream>
#include <vector>
#include <algorithm>
#include <numeric>
#include <cmath>
#include <random>
#include <limits>
#include <stdexcept>

using Vector = std::vector<double>;

// Softmax fonksiyonu
Vector softmax(const Vector& logits) {
    Vector out(logits.size());
    double max_logit = *std::max_element(logits.begin(), logits.end());
    double sum = 0.0;
    for (size_t i = 0; i < logits.size(); ++i) {
        out[i] = std::exp(logits[i] - max_logit);
        sum += out[i];
    }
    for (double& val : out) val /= sum;
    return out;
}

// Top-p (nucleus) logits filtreleme
Vector top_p_logits(const Vector& logits, double prob = 1.0) {
    std::vector<size_t> indices(logits.size());
    std::iota(indices.begin(), indices.end(), 0);

    std::sort(indices.begin(), indices.end(),
        [&logits](size_t i, size_t j) { return logits[i] > logits[j]; });

    Vector probs = softmax(logits);

    Vector cumulative(probs.size());
    cumulative[0] = probs[indices[0]];
    for (size_t i = 1; i < indices.size(); ++i) {
        cumulative[i] = cumulative[i - 1] + probs[indices[i]];
    }

    Vector new_logits(logits.size(), -std::numeric_limits<double>::infinity());
    for (size_t i = 0; i < indices.size(); ++i) {
        if (cumulative[i] > prob) break;
        new_logits[indices[i]] = logits[indices[i]];
    }

    return new_logits;
}

// Discrete sampling
size_t sample_from_probs(const Vector& probs) {
    static std::random_device rd;
    static std::mt19937 gen(rd());
    std::discrete_distribution<size_t> dist(probs.begin(), probs.end());
    return dist(gen);
}

// Token sampling
size_t sample(const Vector& logits, double temperature = 1.0, double top_p = 0.8) {
    if (temperature < 0.0) throw std::out_of_range("Sample temperature cannot be less than 0");

    if (temperature == 0.0) {
        // Greedy sampling
        return std::distance(logits.begin(), std::max_element(logits.begin(), logits.end()));
    }

    Vector filtered_logits = top_p_logits(logits, top_p);

    Vector scaled_logits(filtered_logits.size());
    double max_logit = *std::max_element(filtered_logits.begin(), filtered_logits.end());
    double sum = 0.0;

    for (size_t i = 0; i < filtered_logits.size(); ++i) {
        if (filtered_logits[i] == -std::numeric_limits<double>::infinity()) {
            scaled_logits[i] = 0.0;
            continue;
        }
        scaled_logits[i] = std::exp((filtered_logits[i] - max_logit) / temperature);
        sum += scaled_logits[i];
    }

    for (double& val : scaled_logits) val /= sum;

    return sample_from_probs(scaled_logits);
}

int main() {
    Vector logits = {1.0, 2.0, 0.5, 3.0, 0.1};

    size_t sampled_token = sample(logits, 1.0, 0.8);
    std::cout << "Sampled token index: " << sampled_token << std::endl;

    size_t greedy_token = sample(logits, 0.0, 0.8);
    std::cout << "Greedy token index: " << greedy_token << std::endl;

    return 0;
}
```

```Temperature scaling``` dağılımın ```keskinlik```değerini ayarlamak için bir parametre.
#### ```top-p```yönteminde:
1. ```Logit```leri sıralayıp kümülatif olasılıklarını hesaplıyoruz.
2. $p$ olasılığına ulaşan en az elemanlı kümeyi bulmaya çalışıyoruz.
3. Bulunan kümedeki elemanlar haricindeki her değeri eksi sonsuz ile değiştiriyoruz.

#### Beam Search
```Beam Search``` yol uzüerinde en umut vadeden yollardan birini seçip yoluna devam eden heturistik(sezgisel) bir arama algoritması. Tüm şeçenekleri incelemek iyerine, her adımda en iyi görününen belli sayıda ```beam```(seçeneğe) odaklanır.

#### Nasıl çalışır:
1. Bir hipotez listesi (beam) tutulur. Bu liste o ana kadar oluşturulmuş tüm seçenekleri içerir.
2. Her adımda listedeki her hipotez genişletilir, bir sonraki adımlar hesaplanır.
3. Genişletilen tüm yeni olasılıklardan sadece en yüksek skora sahio olan k tanesi tutulur.
4. Bu işlem belirtilen uzunluğa veya limite gelene kadar devam eder

#### Avantajları:
- ```Greedy``` yaklaşımına göre daha iyi sonuçlar verir, bunun nedni sadece en yüksek olasılığı seçip ilerlemek yerine, birden fazla yolu değerlendirir.

```
#include <iostream>
#include <vector>
#include <algorithm>
#include <numeric>
#include <cmath>
#include <functional>
#include <random>

using Vector = std::vector<double>;

Vector softmax(const Vector& logits) {
    Vector out(logits.size());
    double max_logit = *std::max_element(logits.begin(), logits.end());
    double sum = 0.0;
    for (size_t i = 0; i < logits.size(); ++i) {
        out[i] = std::exp(logits[i] - max_logit);
        sum += out[i];
    }
    for (double& val : out) val /= sum;
    return out;
}

struct Beam {
    std::vector<int> seq;
    double score;
    bool finished = false;
};

std::vector<int> beam_search(
    std::function<Vector(const std::vector<int>&)> model,
    int start_token,
    int eos_token,
    int beam_size = 4,
    int max_length = 50
) {
    std::vector<Beam> beams = { { { start_token }, 0.0, false } };

    for (int step = 0; step < max_length; ++step) {
        std::vector<Beam> new_beams;

        for (auto& beam : beams) {
            if (beam.finished) {
                new_beams.push_back(beam);
                continue;
            }

            Vector logits = model(beam.seq);
            Vector probs = softmax(logits);

            std::vector<int> indices(probs.size());
            std::iota(indices.begin(), indices.end(), 0);

            int k = std::min<int>(beam_size, probs.size());
            std::partial_sort(
                indices.begin(), indices.begin() + k, indices.end(),
                [&](int a, int b) { return probs[a] > probs[b]; }
            );

            for (int i = 0; i < k; ++i) {
                int token = indices[i];
                double prob = probs[token];
                Beam new_beam = beam;
                new_beam.seq.push_back(token);
                new_beam.score += std::log(prob + 1e-9);
                if (token == eos_token) new_beam.finished = true;
                new_beams.push_back(new_beam);
            }
        }

        int k = std::min<int>(beam_size, new_beams.size());
        std::partial_sort(
            new_beams.begin(), new_beams.begin() + k, new_beams.end(),
            [](const Beam& a, const Beam& b) { return a.score > b.score; }
        );
        new_beams.resize(k);
        beams = std::move(new_beams);

        if (std::all_of(beams.begin(), beams.end(),
                        [](const Beam& b) { return b.finished; })) {
            break;
        }
    }

    return beams[0].seq;
}

// Dummy model
Vector dummy_model(const std::vector<int>& seq) {
    int vocab_size = 6;
    static std::mt19937 gen(std::random_device{}());
    std::uniform_real_distribution<> dist(0.0, 10.0);

    Vector logits(vocab_size);
    for (int i = 0; i < vocab_size; ++i) logits[i] = dist(gen);
    return logits;
}

int main() {
    int start_token = 0;
    int eos_token = 5;

    std::vector<int> result = beam_search(dummy_model, start_token, eos_token, 3, 20);

    std::cout << "Generated sequence: ";
    for (int t : result) std::cout << t << " ";
    std::cout << std::endl;

    return 0;
}
```

### Quantization
```Quantization``` işlemi modelin ağırlık ve aktivasyonlarının duyarlılığını düşürme işlemidir. Genellikle ```32-bit floating point```den ```8-bit integer```a dönüştürülür.

#### Avantajları:
- ```Memory``` kullanımını ve hesaplama gereksiniminlerini düşürür.
- ```Inference``` aşamasını kayda değer şekilde hızlandırır özellikle özelleştirilmiş donanımlarda.

```
#include <iostream>
#include <vector>
#include <tuple>
#include <algorithm>
#include <cmath>

using Vector = std::vector<float>;
using QuantizedVector = std::vector<uint8_t>;

std::tuple<QuantizedVector, float, float> quantize(const Vector& x, int num_bits = 8) {
    float q_min = 0.0f;
    float q_max = static_cast<float>((1 << num_bits) - 1);

    auto [min_it, max_it] = std::minmax_element(x.begin(), x.end());
    float min_val = *min_it;
    float max_val = *max_it;

    float scale = (max_val - min_val) / (q_max - q_min);
    if (scale == 0.0f) scale = 1e-8f;

    float zero_point = q_min - min_val / scale;

    QuantizedVector q_x;
    q_x.reserve(x.size());

    for (float val : x) {
        float q = std::round(val / scale + zero_point);
        q = std::min(q_max, std::max(q_min, q));
        q_x.push_back(static_cast<uint8_t>(q));
    }

    return { q_x, scale, zero_point };
}

Vector dequantize(const QuantizedVector& q_x, float scale, float zero_point) {
    Vector x;
    x.reserve(q_x.size());

    for (uint8_t q : q_x) {
        float val = scale * (static_cast<float>(q) - zero_point);
        x.push_back(val);
    }

    return x;
}

int main() {
    Vector input = { 0.0f, 1.5f, 2.0f, 3.7f, 4.0f };

    auto [q_x, scale, zero_point] = quantize(input);

    std::cout << "Quantized values: ";
    for (auto q : q_x) std::cout << static_cast<int>(q) << " ";
    std::cout << "\n";

    Vector deq = dequantize(q_x, scale, zero_point);
    std::cout << "Dequantized values: ";
    for (float v : deq) std::cout << v << " ";
    std::cout << "\n";

    return 0;
}
```

#### Önemli noktalar:
- ```Quantization``` ```floating point(ondalıklı değerlere sahip sayı)```ları ```fixed set of integers```(sabit bir tam sayı kümesine) çeviren bir yöntem. (Genellikle 8 bitlik ```quantization``` için 256 değer kullanılır.)
- ```scale```ve ```zero_point``` hesaplayıp bi yerde tutarız tekrardan gerçek değerler kümesine maplemek için.
- ```Dequantization``` işlemi ```quantization``` işleminin yaptığını geri alır (x = scale * (q - zero_point))
- Bu işlem silsilesi memory kullanımını azaltıp hesaplama yapılan işlemlerin tükünü önemli derecede düşürür, özellikle bunun için özelleştirilmiş donanım desteğine sahipse.

## Attention ve varyantları
Bu bölümde konu olacaklar:
- ```Single Head Attention```: Basit bir attenion modülü
- ```Multi-head Attention```: Bu modülde input dizisi üzerinde birden fazla ```head``` uygulanır. Her ```head```kendi $Q$, $K$ ve $V$ setiyle çalışır. Bu sayede model bilgiyi farklı açılardan öğrenebilir.
- ```Multi-Query Attention```: Birden fazla $Q$ vardır fakat tek bir $K$ ve $V$ değer seti kullanılır. Bu sayede bellekte ve hesaplamada tasarrug yapılırken çok sorgular desteklenmiş olur.
- ```Grouped-Query Attention```: Sorgular gruplara ayırılır ve her grup birden fazla sorgu içerir ve her grup bir tek $K$ ile eşleşir.
- ```Linformer```: Klasic ```self-attention```mekanizmasındaki zaman ve hafıza karmaşılıkğının $O(n^2)$'den $O(n)$'e düşürür. Buda uzun dizilerle çalışırkan hesaplama açısından çok daha verimli bir model elde etmemizi sağlar.

### Single Head Attention
```Single-head attention``` ```attention``` mekanizmasının en basit formu. ```Key-value``` çiftleri ve ```query``` arasındaki ```attention``` skorunu hesaplıyor. Burada ```attention``` skoru ```query``` ve ```key```ler ile dot product işlemi yapılıp ardından ```softmax``` fonksiyonu uygulanarak gerçekleştirilir. Elde edilen bu ```attention``` skorları ağırlıklandırılmış değerleri bulmak ve çıktıda kullanılmak üzeri kullanılır.

Daha verimli bi yapı yapmak için bu sefer tek boyutlu bir vektör olarak tasarlayıp belliği lineer olarak tutmak çok daha iyi olur. Bu belleği ```contiguous```(ardışık) olarak tutacağın cache dostu olup erişimi hızlı daha hızlı olur.

#### Tensor2D
```
struct Tensor2D {
    int rows, cols;
    std::vector<float> data;

    Tensor2D(int r, int c) : rows(r), cols(c), data(r * c, 0.0f) {}

    inline int index(int r, int c) const {
        return r * cols + c;
    }

    // Const olmayan kullanım (değeri değiştirebilir)
    float& operator()(int r, int c) {
        return data[index(r, c)];
    }

    // Const kullanım (sadece okumak için)
    float operator()(int r, int c) const {
        return data[index(r, c)];
    }
};
```

Önceki örneklerimizden yaptığımız gibi ```matmul```, ```transpose```, ```softmax```, ```linear```ve ```dropout``` fonksiyonlarımızı tekradan yazdığımız ```Tensor2D```'ye göre uyarlayalım burada olabildiğince ```<algorithm>```` kütüphanesini kullanmadan yapıp açıkca yapmaya çalışalım.


#### matmul(Tensor2D)
```
Tensor2D matmul(const Tensor2D& A, const Tensor2D& B) {
    if (A.cols != B.rows) throw std::runtime_error("invalid matmul dims");

    // A(n, m) * B(m, k) = C (n, k)
    Tensor2D C(A.rows, B.cols);
    for (int i = 0; i < A.rows; ++i) {
        for (int j = 0; j < B.cols; ++j) {
            float sum = 0.0f;
            for (int k = 0; k < A.cols; ++k) {
                sum += A(i, k) * B(k, j);
            }
            C(i, j) = sum;
        }
    }

    return C;
}
```

#### transpose(Tensor2D)
```
Tensor2D transpose(const Tensor2D& A) {
    Tensor2D At(A.cols, A.rows);
    for (int i = 0; i < A.rows; ++i) {
        for (int j = 0; j < A.cols; ++j) {
            At(j, i) = A(i, j);
        }
    }
    return At;
}

```

#### softmax(Tensor2D) - satır bazında
```
void softmax_inplace(Tensor2D& A) {
	for (int i = 0; i < A.rows; ++i) {
		float max_val = -1e9f;
		for (int j = 0; j < A.cols; ++j) {
			if (A(i, j) > max_val) max_val = A(i, j);
		}

		float sum_exp = 0.0f;
		for (int j = 0; j < A.cols; ++j) {
			A(i, j) = std::exp(A(i, j) - max_val);
			sum_exp += A(i, j);
		}

		for (int j = 0; j < A.cols; ++j) {
			A(i, j) /= sum_exp;
		}
	}
}

Tensor2D softmax(const Tensor2D& A) {
	Tensor2D B(A.rows, A.cols);
	for (int i = 0; i < A.rows; ++i)
		for (int j = 0; j < A.cols; ++j)
			B(i, j) = A(i, j);

	softmax_inplace(B);
	return B;
}
```

#### Linear(Tensor2D)
```
struct Linear2D {
	int in_features, out_features;
	Tensor2D weight; // shape: (out_features, in_features)
	std::vector<float> bias; // shape: out_features

	Linear2D(int in_f, int out_f)
		: in_features(in_f), out_features(out_f), weight(out_f, in_f), bias(out_f, 0.0f) {}

	Linear2D(int in_f, int out_f, const std::vector<float>& b)
		: in_features(in_f), out_features(out_f), weight(out_f, in_f), bias(b) {}

	Linear2D(int in_f, int out_f, bool use_bias)
		: in_features(in_f), out_features(out_f), weight(out_f, in_f), bias(out_f, 0.0f) 
	{
		if (use_bias) {
			std::random_device rd;
			std::mt19937 gen(rd());
			std::uniform_real_distribution<float> dis(-0.1f, 0.1f);

			for (int i = 0; i < out_features; ++i) {
				bias[i] = dis(gen);
			}
		}
	}

	Tensor2D forward(const Tensor2D& input) {
		if (input.cols != in_features) throw std::runtime_error("Linear2D input dim mismatch");

		Tensor2D output(input.rows, out_features);
		for (int i = 0; i < input.rows; ++i) {
			for (int j = 0; j < out_features; ++j) {
				float sum = 0.0f;
				for (int k = 0; k < in_features; ++k) {  // burada parantez hatası düzeltilmeli
					sum += input(i, k) * weight(j, k);
				}
				output(i, j) = sum + bias[j];
			}
		}

		return output;
	}
};
```

#### Causal Mask(Upper triangle mask)
```
Tensor2D causal_mask(int seq_len) {
	Tensor2D mask(seq_len, seq_len);
	for (int i = 0; i < seq_len; ++i) {
		for (int j = 0; j < seq_len; ++j) {
			mask(i, j) = (j > i) ? -1e9f : 0.0f;
		}
	}
	return mask;
}
```

Önceki örneklerimizde kullanıdığımız ```Vector``` tipi 2 bouyutlu bir vektörü temsil ediyordu. Artık çok sayıda örneği aynı anda işlemeye çalışacağımızdan, her örnek ```sequence```(birden fazla tokendan) oluşup, her ```token``` birden ```dimension```(vektör) içereceğinden 3 boyutlu bir tensör kullanmamız gerekiyor.


#### Tensor3D
```
struct Tensor3D {
	int batch, seq_len, dim;
	std::vector<float> data;

	Tensor3D(int b, int s, int d): batch(b), seq_len(s), dim(d) {
		data.resize(batch * seq_len * dim, 0.0f);
	}

	inline int index(int b, int s, int d) const {
		return b * (seq_len * dim) + s * dim + d;
	}

	float& operator()(int b, int s, int d) {
		return data[index(b, s, d)];
	}

	float operator()(int b, int s, int d) const {
		return data[index(b, s, d)];
	}
};
```

#### Causal Mask(Upper triangle mask)
```
Tensor3D causal_mask(int S_q, int S_kv) {
    Tensor3D m(1, S_q, S_kv);
    const float NEG_INF = -1e30f;
    for (int i = 0; i < S_q; ++i) {
        for (int j = 0; j < S_kv; ++j) {
            m(0, i, j) = (j <= i) ? 0.0f : NEG_INF;
        }
    }
    return m;
}
```

#### softmax(Tensor3D) - satır bazında
```
Tensor3D softmax_inplace(Tensor3D& A) {
	for (int b = 0; b < A.batch; ++b) {
		for (int l = 0; l < A.seq_len; ++l) {
			float max_val = -1e9f;
			for (int d = 0; d < A.dim; ++d) {
				if(A(b, l, d) > max_val) {
					max_val = A(b, l, d);
				}
			}

			float sum_exp = 0.0f;
			for (int d = 0; d < A.dim; ++d) {
				A(b, l, d) = std::exp(A(b, l, d) - max_val);
				sum_exp += A(b, l, d);
			}

			for (int d = 0; d < A.dim; ++d) {
				A(b, l, d) /= sum_exp;
			}
		}
	}

	return A;
}

Tensor3D softmax(const Tensor3D& A) {
	Tensor3D B(A.batch, A.seq_len, A.dim);
	for (int b = 0; b < A.batch; ++b) {
		for (int l = 0; l < A.seq_len; ++l) {
			for (int d = 0; d < A.dim; ++d) {
				B(b, l, d) = A(b, l, d);
			}
		}
	}

	return softmax_inplace(B);
}
```
#### Dropout(Tensor2D)
```
#include <random>

struct Dropout {
    float dropout_prob;
    bool training;
    std::mt19937 gen;
    std::bernoulli_distribution dist;

    Dropout(float p) 
        : dropout_prob(p), training(true), gen(std::random_device{}()), dist(1.0f - p) {}

    Dropout(float p, bool t) 
        : dropout_prob(p), training(t), gen(std::random_device{}()), dist(1.0f - p) {}

    template<typename Tensor>
    Tensor forward(const Tensor& input) {
        if (!training || dropout_prob == 0.0f) return input;

        Tensor output = input;
        for (auto& x : output.data) {
            x = dist(gen) ? x / (1.0f - dropout_prob) : 0.0f;
        }
        return output;
    }
};
```

#### SingleHeadAttention
```
struct SingleHeadAttention {
    int dim, head_dim, max_seq_len;
    Linear2D wq, wk, wv, wo;
    Dropout attn_dropout, resid_dropout;

    SingleHeadAttention(int d, int hd, float dropout = 0.1f, int msl = 32768)
        : dim(d), head_dim(hd), max_seq_len(msl),
          wq(d, hd), wk(d, hd), wv(d, hd), wo(hd, d),
          attn_dropout(dropout), resid_dropout(dropout) {}

    Tensor3D forward(const Tensor3D& x) {
        int B = x.batch;
        int T = x.seq_len;
        int D = x.dim;

        Tensor3D output(B, T, dim);
        float scale = 1.0f / std::sqrt(static_cast<float>(head_dim));

        for (int b = 0; b < B; ++b) {
            Tensor2D input(T, D);
            for (int t = 0; t < T; ++t)
                for (int d = 0; d < D; ++d)
                    input(t, d) = x(b, t, d);

            Tensor2D q2d = wq.forward(input);
            Tensor2D k2d = wk.forward(input);
            Tensor2D v2d = wv.forward(input);

            Tensor2D kt = transpose(k2d);
            Tensor2D scores = matmul(q2d, kt);

            for (auto& val : scores.data) val *= scale;

            Tensor2D msk = causal_mask(T);
            for (int i = 0; i < T; ++i)
                for (int j = 0; j < T; ++j)
                    scores(i, j) += msk(i, j);

            softmax_inplace(scores);
            scores = attn_dropout.forward(scores);

            Tensor2D attn_out = matmul(scores, v2d);
            Tensor2D out2d = wo.forward(attn_out);
            out2d = resid_dropout.forward(out2d);

            for (int t = 0; t < T; ++t)
                for (int d = 0; d < dim; ++d)
                    output(b, t, d) = out2d(t, d);
        }

        return output;
    }
};
```

#### Kullanım Örneği
```
int main() {
    int batch = 2;
    int seq_len = 4;
    int dim = 8;
    int head_dim = 4;

    Tensor3D input(batch, seq_len, dim);

    for (auto& val : input.data) {
        val = static_cast<float>(rand()) / RAND_MAX;
    }

    SingleHeadAttention attn(dim, head_dim);
    Tensor3D output = attn.forward(input);

    std::cout << "Output Shape: ("
              << output.batch << ", "
              << output.seq_len << ", "
              << output.dim << ")\n";

    return 0;
}
```


### Multi Head Attention
```Multi-head Attention``` mekanizmasını ```Single-head Attention```' mekanizmasını genişleterek birden fazla ```attention``` skorlarını paralel olarak hesaplanmasını sağlar. Her bir ```head``` kendi öğrenme parametresi havuzuna sahip olarak çıktıları bu başlıkların sonuçları ile ```concatenate(birleştirilip)``` ```linear``` bir dönüşümden geçirilerek çıktı elde edilir

```
struct MultiHeadAttention {
    int dim, head_dim, max_seq_len;
    int num_heads_q, num_heads_kv, num_rep;

    std::vector<Linear2D> wq_heads, wk_heads, wv_heads;
    Linear2D wo;

    Dropout attn_dropout, resid_dropout;

    MultiHeadAttention(int d, int nh_q, int nh_kv = -1, float dropout = 0.1f, int msl = 32768)
        : dim(d),
          num_heads_q(nh_q),
          num_heads_kv(nh_kv == -1 ? nh_q : nh_kv),
          head_dim(d / nh_q),
          num_rep(nh_q / (nh_kv == -1 ? nh_q : nh_kv)),
          max_seq_len(msl),
          wo(nh_q * (d / nh_q), d),
          attn_dropout(dropout),
          resid_dropout(dropout)
    {
        for (int i = 0; i < num_heads_q; ++i)
            wq_heads.emplace_back(d, head_dim);

        for (int i = 0; i < num_heads_kv; ++i) {
            wk_heads.emplace_back(d, head_dim);
            wv_heads.emplace_back(d, head_dim);
        }
    }

    Tensor3D forward(const Tensor3D& x) {
        int B = x.batch;
        int T = x.seq_len;
        int D = x.dim;

        Tensor3D output(B, T, dim);
        float scale = 1.0f / std::sqrt(static_cast<float>(head_dim));

        for (int b = 0; b < B; ++b) {
            Tensor2D input(T, D);
            for (int t = 0; t < T; ++t)
                for (int d = 0; d < D; ++d)
                    input(t, d) = x(b, t, d);

            std::vector<Tensor2D> qs, ks, vs;

            for (auto& wq : wq_heads)
                qs.push_back(wq.forward(input));

            for (int i = 0; i < num_heads_kv; ++i) {
                ks.push_back(wk_heads[i].forward(input));
                vs.push_back(wv_heads[i].forward(input));
            }

            std::vector<Tensor2D> attn_outputs;
            for (int i = 0; i < num_heads_q; ++i) {
                int kv_i = i / num_rep;
                Tensor2D q = qs[i];
                Tensor2D k = ks[kv_i];
                Tensor2D v = vs[kv_i];

                Tensor2D kt = transpose(k);
                Tensor2D scores = matmul(q, kt);

                for (auto& val : scores.data) val *= scale;

                Tensor2D mask = causal_mask(T);
                for (int i = 0; i < T; ++i)
                    for (int j = 0; j < T; ++j)
                        scores(i, j) += mask(i, j);

                softmax_inplace(scores);
                scores = attn_dropout.forward(scores);

                Tensor2D attn_out = matmul(scores, v);
                attn_outputs.push_back(attn_out);
            }

            // concat heads
            Tensor2D concat(T, head_dim * num_heads_q);
            for (int t = 0; t < T; ++t)
                for (int h = 0; h < num_heads_q; ++h)
                    for (int d = 0; d < head_dim; ++d)
                        concat(t, h * head_dim + d) = attn_outputs[h](t, d);

            Tensor2D out2d = wo.forward(concat);
            out2d = resid_dropout.forward(out2d);

            for (int t = 0; t < T; ++t)
                for (int d = 0; d < dim; ++d)
                    output(b, t, d) = out2d(t, d);
        }

        return output;
    }
};
```

#### Kullanım Örneği
```
int main() {
    int batch = 2;
    int seq_len = 4;
    int dim = 8;
    int num_heads = 2;

    Tensor3D input(batch, seq_len, dim);
    for (auto& val : input.data)
        val = static_cast<float>(rand()) / RAND_MAX;

    MultiHeadAttention mha(dim, num_heads);
    Tensor3D output = mha.forward(input);

    std::cout << "Output shape: (" << output.batch << ", " << output.seq_len << ", " << output.dim << ")\n";
}
```

### Multi Query Attention
```Multi-query attention``` mekanizması ```Multi-head attention``` ile neredeyse aynıdır ancak önemli bir fark var. ```Multi-query attention``` tüm ```head```ler arasında tek bir paylaşılan ```key``` ve ```value``` kullanılır. Sadece ```query```ler ```head```ler arasında farklıdır bu yüzden aslında her ```head``` kendi ```query```sini üretir ve ```query```ler paylaşılmaz..


```
struct MultiQueryAttention {
    int dim, head_dim, num_heads_q;
    Linear2D wq, wk, wv, wo;
    Dropout attn_dropout, resid_dropout;

    MultiQueryAttention(int d, int hd, int nhq, float dropout = 0.1f)
        : dim(d), head_dim(hd), num_heads_q(nhq),
          wq(d, nhq * hd), wk(d, hd), wv(d, hd), wo(nhq * hd, d),
          attn_dropout(dropout), resid_dropout(dropout) {}

    Tensor3D forward(const Tensor3D& x) {
        int B = x.batch;
        int T = x.seq_len;
        int D = x.dim;

        Tensor3D output(B, T, dim);
        float scale = 1.0f / std::sqrt(static_cast<float>(head_dim));

        for (int b = 0; b < B; ++b) {
            Tensor2D input(T, D);
            for (int t = 0; t < T; ++t)
                for (int d = 0; d < D; ++d)
                    input(t, d) = x(b, t, d);

            Tensor2D q_proj = wq.forward(input); // [T, num_heads_q * head_dim]
            Tensor2D k_proj = wk.forward(input); // [T, head_dim]
            Tensor2D v_proj = wv.forward(input); // [T, head_dim]

            std::vector<Tensor2D> xq(num_heads_q, Tensor2D(T, head_dim));
            for (int h = 0; h < num_heads_q; ++h)
                for (int t = 0; t < T; ++t)
                    for (int d = 0; d < head_dim; ++d)
                        xq[h](t, d) = q_proj(t, h * head_dim + d);

            std::vector<Tensor2D> attn_out(num_heads_q, Tensor2D(T, head_dim));

            for (int h = 0; h < num_heads_q; ++h) {
                Tensor2D scores(T, T);
                for (int i = 0; i < T; ++i) {
                    for (int j = 0; j < T; ++j) {
                        float dot = 0.0f;
                        for (int d = 0; d < head_dim; ++d)
                            dot += xq[h](i, d) * k_proj(j, d);
                        scores(i, j) = dot * scale + (j > i ? -1e9f : 0.0f);
                    }
                }

                softmax_inplace(scores);
                scores = attn_dropout.forward(scores);
                attn_out[h] = matmul(scores, v_proj);
            }

            Tensor2D concat(T, head_dim * num_heads_q);
            for (int t = 0; t < T; ++t)
                for (int h = 0; h < num_heads_q; ++h)
                    for (int d = 0; d < head_dim; ++d)
                        concat(t, h * head_dim + d) = attn_out[h](t, d);

            Tensor2D out2d = wo.forward(concat);
            out2d = resid_dropout.forward(out2d);

            for (int t = 0; t < T; ++t)
                for (int d = 0; d < dim; ++d)
                    output(b, t, d) = out2d(t, d);
        }

        return output;
    }
};
```

#### Örnek kullanım
```
int main() {
    int batch_size = 2;
    int seq_len = 4;
    int dim = 32;
    int head_dim = 8;
    int num_heads_q = 4;

    Tensor3D input(batch_size, seq_len, dim);
    for (auto& val : input.data)
        val = static_cast<float>(rand()) / RAND_MAX;

    MultiQueryAttention mqa(dim, head_dim, num_heads_q);
    Tensor3D output = mqa.forward(input);

    std::cout << "Output shape: (" << output.batch << ", "
              << output.seq_len << ", " << output.dim << ")\n";

    return 0;
}
```

### Grouped Query Attention
```Grouped-query attention``` mekanizması ```Multi-query attention```ın genelleştirilmiş bir hali, bu yapıda ```query```ler ```head``` sayısından daha az ama birden fazla ```key-value head```ler kullanır. ```Grouped-query attention``` ```Multi-query attention```ın neden olduğu kailte sorununu azaltmak için geliştirilmiştir.

- ```Grouped-query attention``` ile $G$ tane grup oluşturulur.
- Eğer $G = 1$ ise bu yapı ```Multi-query attention``` mekanizmasına eşdeğerdir(Tek bir ```key-value head```i).
- Eğer $G = H (head sayısı)$ ise bu yapı ```Multi-head attention```mekanizmasına eşdeğerdir(Her  ```query head```i için ayrı ```key-valu head```i).
- Eğer $1 < G < H$ ise bu yapı ```Grouped-query attention``` olur

```
struct GroupedQueryAttention {
    int dim, head_dim, num_heads_q, num_heads_kv, num_rep;
    Linear2D wq, wk, wv, wo;
    Dropout attn_dropout, resid_dropout;

    GroupedQueryAttention(int d, int hd, int nhq, int nhkv = -1, float dropout = 0.1f, int msl = 32768)
        : dim(d), head_dim(hd), num_heads_q(nhq),
          num_heads_kv(nhkv > 0 ? nhkv : nhq),
          num_rep(nhq / (nhkv > 0 ? nhkv : nhq)),
          wq(d, nhq * hd), wk(d, (nhkv > 0 ? nhkv : nhq) * hd), wv(d, (nhkv > 0 ? nhkv : nhq) * hd), wo(nhq * hd, d),
          attn_dropout(dropout), resid_dropout(dropout) {}

    Tensor3D forward(const Tensor3D& x) {
        int B = x.batch;
        int T = x.seq_len;
        int D = x.dim;
        float scale = 1.0f / std::sqrt(static_cast<float>(head_dim));

        Tensor3D output(B, T, dim);

        for (int b = 0; b < B; ++b) {
            Tensor2D input(T, D);
            for (int t = 0; t < T; ++t)
                for (int d = 0; d < D; ++d)
                    input(t, d) = x(b, t, d);

            Tensor2D q_proj = wq.forward(input);
            Tensor2D k_proj = wk.forward(input);
            Tensor2D v_proj = wv.forward(input);

            std::vector<Tensor2D> q_heads(num_heads_q, Tensor2D(T, head_dim));
            for (int h = 0; h < num_heads_q; ++h)
                for (int t = 0; t < T; ++t)
                    for (int d = 0; d < head_dim; ++d)
                        q_heads[h](t, d) = q_proj(t, h * head_dim + d);

            std::vector<Tensor2D> k_heads(num_heads_kv, Tensor2D(T, head_dim));
            std::vector<Tensor2D> v_heads(num_heads_kv, Tensor2D(T, head_dim));
            for (int h = 0; h < num_heads_kv; ++h)
                for (int t = 0; t < T; ++t)
                    for (int d = 0; d < head_dim; ++d) {
                        k_heads[h](t, d) = k_proj(t, h * head_dim + d);
                        v_heads[h](t, d) = v_proj(t, h * head_dim + d);
                    }

            std::vector<Tensor2D> attn_out(num_heads_q, Tensor2D(T, head_dim));
            for (int h = 0; h < num_heads_q; ++h) {
                int kh = h / num_rep;
                Tensor2D& q = q_heads[h];
                Tensor2D& k = k_heads[kh];
                Tensor2D& v = v_heads[kh];

                Tensor2D scores(T, T);
                for (int i = 0; i < T; ++i)
                    for (int j = 0; j < T; ++j) {
                        float dot = 0.0f;
                        for (int d = 0; d < head_dim; ++d)
                            dot += q(i, d) * k(j, d);
                        scores(i, j) = dot * scale + (j > i ? -1e9f : 0.0f);
                    }

                softmax_inplace(scores);
                scores = attn_dropout.forward(scores);
                attn_out[h] = matmul(scores, v);
            }

            Tensor2D concat(T, head_dim * num_heads_q);
            for (int t = 0; t < T; ++t)
                for (int h = 0; h < num_heads_q; ++h)
                    for (int d = 0; d < head_dim; ++d)
                        concat(t, h * head_dim + d) = attn_out[h](t, d);

            Tensor2D out2d = wo.forward(concat);
            out2d = resid_dropout.forward(out2d);

            for (int t = 0; t < T; ++t)
                for (int d = 0; d < dim; ++d)
                    output(b, t, d) = out2d(t, d);
        }

        return output;
    }
};
```

#### Örnek kullanım
```
int main() {
    int batch_size = 2;
    int seq_len = 4;
    int dim = 32;
    int head_dim = 8;
    int num_heads_q = 4;
    int num_heads_kv = 2;

    Tensor3D input(batch_size, seq_len, dim);
    for(int b=0;b<batch_size;b++)
        for(int t=0;t<seq_len;t++)
            for(int d=0;d<dim;d++)
                input(b,t,d) = static_cast<float>((b*100 + t*10 + d) % 13);

    GroupedQueryAttention gqa(dim, head_dim, num_heads_q, num_heads_kv);
    Tensor3D output = gqa.forward(input);

    std::cout << "Output[0][0][0] = " << output(0,0,0) << std::endl;
    std::cout << "Output[1][2][5] = " << output(1,2,5) << std::endl;

    return 0;
}
```

### Decouple Rotary Position Embedding
```Standard Rotary Position Embedding``` yöntemi ```low-rank KV compression``` desteklemiyor çünkü $RoPE$ ```position-sensitive```hem ```key```ve ```query``` için.  $RoPE$ için ek ```multi-head query``` ler $q_{t, i}^{R} ​∈ R^{d_h^R}$  ve paylaşımlı ```key```ler $k_t^R ∈ R^{d_h^R} $ kullanmak $RoPE$ yöntemini ana ```attention```mekanizmasından ayırmamıza yardımcı oluyor.

1. $[q_{t, 1}^{R};q_{t, 2}^{R};...;q_{t, n_h}^{R};] = q_t^R = RoPE(W^{QR} c_t^Q)$
2. $k_t^R = RoPE(W^{KR} h_t)$
3. $q_{t, i} = [q_{t, i}^{C}; q_{t, i}^{R}]$
4. $k_{t, i} = [k_{t, i}^C; k_t^R]$
5. $o_{t, i} = \sum_{j=1}^{t}{{Softmax}_{j} (\frac{q_{t, i}^{T} k_{j, i}}{\sqrt{d>_h + d_h^R}}) v_{j, i}^C}$
6. $u_t = W^O [o_{t, 1};o_{t, 2};...;o_{t, n_h}]$
$W^{QR} ∈ R^{d_{h}^{R} x_b x d_c^t}$ ve $W^{KR} ∈ R^{d_{h}^{R} x d}$

#### Key-Value Cache karşılaştırması
1. ```Multi-Head Attention```
- Token başına KV-Cache: $2 n_h d_h l$
- Kabiliyet: Güçlü
2. ```Grouped-Query Attention```
- Token başına KV-Cache: $2 n_g d_h l$
- Kabiliyet: İdare eder
3. ```Muli-Query Attention```
- Token başına KV-Cache: $2 d_h l$
- Kabiliyet: Zayıf
4. ```Multi-Head Latent Attention```
- Token başına KV-Cache: $(d_c + d_h^R)l ≈ \frac{9}{2}d_h l$
- Kabiliyet: Daha Güçlü

$n_h$: dikkat (attention) başlıklarının (heads) sayısını ifade eder.
$d_h$: her bir dikkat başlığının boyutunu ifade eder.
$l$: katman (layer) sayısını ifade eder.
$n_g$: GQA (Grouped Query Attention) içindeki grup sayısını ifade eder.
$d_c$: MLA (Multi-Head Local Attention) içinde KV (key-value) sıkıştırma boyutunu ifade eder.
$d_h^R$: MLA’da ayrıştırılmış (decoupled)  ```query``` ve ```key``` başına düşen boyutunu ifade eder.

```
#include <iostream>
#include <vector>
#include <cmath>
#include <cassert>

// Precompute interleaved cos/sin per pair: 
// freqs[t, 2*i] 	= 	cos, 
// freqs[t, 2*i+1] 	= 	sin
inline Tensor2D precompute_freqs_cis(int dim, int seq_len, float theta = 10000.0f) {
    if (dim % 2 != 0) throw std::runtime_error("precompute_freqs_cis: dim must be even");
    Tensor2D freqs(seq_len, dim);

    for (int i = 0; i < dim / 2; ++i) {
        float exponent = (2.0f * i) / static_cast<float>(dim);
        float inv_theta = std::pow(theta, -exponent);
        for (int t = 0; t < seq_len; ++t) {
            float angle = static_cast<float>(t) * inv_theta;
            freqs(t, 2 * i)     = std::cos(angle);
            freqs(t, 2 * i + 1) = std::sin(angle);
        }
    }
    return freqs;
}

inline void apply_rotary_emb_inplace(
    const Tensor3D& xq,             // [B, S, D]
    const Tensor3D& xk,             // [B, S, D]
    const Tensor2D& freqs_cis,      // [max_seq_len, D] (cos, sin interleaved)
    Tensor3D& out_q,                // [B, S, D]
    Tensor3D& out_k,                // [B, S, D]
    int start_pos                   // absolute start index in the sequence cache/window
) {
    if (xq.batch != xk.batch || xq.seq_len != xk.seq_len || xq.dim != xk.dim)
        throw std::runtime_error("apply_rotary_emb_inplace: xq/xk shapes mismatch");
    if (xq.dim % 2 != 0)
        throw std::runtime_error("apply_rotary_emb_inplace: D must be even (re,im pairs)");

    const int B = xq.batch;
    const int S = xq.seq_len;
    const int D = xq.dim;

    const int max_pos = freqs_cis.rows;
    const int freqs_cols = freqs_cis.cols;

    if (start_pos < 0 || start_pos + S > max_pos)
        throw std::runtime_error("apply_rotary_emb_inplace: position window out of range");

    if (freqs_cols != D)
        throw std::runtime_error("apply_rotary_emb_inplace: freqs_cis.cols must equal D");

    if (out_q.batch != B || out_q.seq_len != S || out_q.dim != D ||
        out_k.batch != B || out_k.seq_len != S || out_k.dim != D)
        throw std::runtime_error("apply_rotary_emb_inplace: out shapes must match xq/xk");

    for (int b = 0; b < B; ++b) {
        for (int t_local = 0; t_local < S; ++t_local) {
            const int t_abs = start_pos + t_local;
            for (int d = 0; d < D; d += 2) {
                // Q
                float q_re = xq(b, t_local, d);
                float q_im = xq(b, t_local, d + 1);
                // K
                float k_re = xk(b, t_local, d);
                float k_im = xk(b, t_local, d + 1);
                // cos/sin
                float c = freqs_cis(t_abs, d);
                float s = freqs_cis(t_abs, d + 1);
                // rotate
                float rq_re = q_re * c - q_im * s;
                float rq_im = q_re * s + q_im * c;
                float rk_re = k_re * c - k_im * s;
                float rk_im = k_re * s + k_im * c;
                // write
                out_q(b, t_local, d)     = rq_re;
                out_q(b, t_local, d + 1) = rq_im;
                out_k(b, t_local, d)     = rk_re;
                out_k(b, t_local, d + 1) = rk_im;
            }
        }
    }
}
```


#### Kullanım Örneği
```
int main() {
	int B = 2;
	int S = 4;
	int D = 8;

	Tensor3D xq(B, S, D);
	Tensor3D xk(B, S, D);

	for (int b = 0; b < B; ++b) {
		for (int s = 0; s < S; ++s) {
			for (int d = 0; d < D; ++d) {
				xq(b, s, d) = 0.01f * (b * 100 + s * 10 + d);
				xk(b, s, d) = 0.01f * (b * 100 + s * 10 + d);
			}
		}
	}

	Tensor2D freqs = precompute_freqs_cis(D, S);

	Tensor3D out_q(B, S, D);
	Tensor3D out_k(B, S, D);

	apply_rotary_emb(xq, xk, freqs, out_q, out_k);

	// Print one result
	std::cout << "Rotated Q[0][0]: ";
	for (int d = 0; d < D; ++d)
		std::cout << out_q(0, 0, d) << " ";
	std::cout << std::endl;

	return 0;
}
```

### Multi Head Latent Attention
```Multi-head latent attention``` DeepSeek-V2 modelinde ilk kez tanıtıldı. ```KV-head```lerini ```low-rank``` matrisler kullanarak ```latent(gizli)``` durumlara sıkıştırıp işlem maliyetini azaltmaktı. Yapılan şey ```KV-head```lerin sayısını azaltmak değil ```key```lerin ve ```√alue```ların bir ```latent``` uzayına sıkıştırarark hem parametre sayısını hemde karmaşıklığını düşürmek.

#### Low-rank Key-Value Joint Compression
```KV-head``` sayısını azaltmak için```key```lerin ve ```value```ların  üzerinde yapılan ```low-rank``` mekanizması şöyle çalışıyor.

$c_t^{KV} = W^{DKV}h_t$
$k_t^C = W^{UK}c_t^{KV}$
$v_t^C = W^{UV}c_t^{KV}$


- $c_t^{KV} ∈ R^{d_c}$ ```key``` ve ```value```lar için ```latent``` vektörü
- $d_c (⋘ d_h n_h)$ ```KV``` sıkıştırma boyutunu temsil ediyor
- $W^{DKV} ∈ R^{d_c x d}$ ```down-projection``` matrisi
- $W^{UK}, W^{UV} ∈ R^{d_h n_k x d_c}$ ```key```ler için ```up-projection``` matrisi


Eğitim sırasında, ```query```ler üzerindede sıkıştırma yapılabiliyor ```activation``` belleğini azaltmak için

```
#pragma once
#include <cmath>
#include <stdexcept>
#include <algorithm>


Tensor3D softmax_lastdim(const Tensor3D& x) {
    Tensor3D y(x.batch, x.seq_len, x.dim);
    for (int b = 0; b < x.batch; ++b) {
        for (int i = 0; i < x.seq_len; ++i) {
            // find max
            float m = -1e30f;
            for (int j = 0; j < x.dim; ++j) m = std::max(m, x(b, i, j));
            // exp + sum
            float s = 0.0f;
            for (int j = 0; j < x.dim; ++j) {
                float e = std::exp(x(b, i, j) - m);
                y(b, i, j) = e;
                s += e;
            }
            // normalize
            float inv = 1.0f / s;
            for (int j = 0; j < x.dim; ++j) y(b, i, j) *= inv;
        }
    }
    return y;
}

```

```

struct MultiHeadLatentAttention {
    // Config
    int dim, head_dim, max_seq_len;
    int num_heads, d_rope;
    int dc_q, dc_kv; // latent dims

    // Projections
    Linear2D w_dq, w_dkv;      // down-proj
    Linear2D w_uq, w_uk, w_uv; // up-proj (to heads)
    Linear2D w_qr, w_kr;       // rope features
    Linear2D w_out;            // output proj

    float scale;

    Dropout attn_dropout, resid_dropout;

    Tensor2D freq_cis;         // [max_seq_len, 2*(D_pair)] where D_pair == head_dim OR d_rope per head-cat scheme

    // KV cache for incremental decoding
    Tensor3D cache_kv; // [Bmax, max_seq_len, dc_kv]
    Tensor3D cache_kr; // [Bmax, max_seq_len, d_rope]

    MultiHeadLatentAttention(
        int d,
        int hd,
        int nh = 8,
        int dc_q_ = 64,
        int dc_kv_ = 64,
        int dr = 32,
        float dropout_rate = 0.0f,
        int msl = 512,
        int max_batch_size = 32
    )
        : dim(d), head_dim(hd), max_seq_len(msl),
          num_heads(nh), d_rope(dr), dc_q(dc_q_), dc_kv(dc_kv_),
          w_dq(d, dc_q), w_dkv(d, dc_kv),
          w_uq(dc_q, nh * hd), w_uk(dc_kv, nh * hd), w_uv(dc_kv, nh * hd),
          w_qr(dc_q, nh * dr), w_kr(d, dr),
          w_out(nh * hd, d),
          scale(1.0f / std::sqrt(static_cast<float>(hd + dr))),
          attn_dropout(dropout_rate), resid_dropout(dropout_rate),
          freq_cis(precompute_freqs_cis(/*dim for rotation*/ hd, msl)),
          cache_kv(max_batch_size, msl, dc_kv),
          cache_kr(max_batch_size, msl, dr) {}

    Tensor3D forward(const Tensor3D& x,
                     const Tensor3D* key_value_states = nullptr,
                     const Tensor3D* mask = nullptr,
                     bool use_cache = false,
                     int start_pos = 0) {
        const int B = x.batch;
        const int L = x.seq_len;

        // 1) Down-proj queries -> c_q [B, L, dc_q]
        Tensor3D c_q(B, L, dc_q);
        for (int b = 0; b < B; ++b) {
            for (int l = 0; l < L; ++l) {
                Tensor2D inp(1, dim);
                for (int i = 0; i < dim; ++i) inp(0, i) = x(b, l, i);
                Tensor2D out = w_dq.forward(inp);
                for (int i = 0; i < dc_q; ++i) c_q(b, l, i) = out(0, i);
            }
        }

        // 2) Up-proj queries to heads and rope features
        Tensor3D x_q(B, L, num_heads * head_dim);
        Tensor3D x_qr(B, L, num_heads * d_rope);
        for (int b = 0; b < B; ++b) {
            for (int l = 0; l < L; ++l) {
                Tensor2D inp(1, dc_q);
                for (int i = 0; i < dc_q; ++i) inp(0, i) = c_q(b, l, i);
                Tensor2D uq = w_uq.forward(inp);
                Tensor2D qr = w_qr.forward(inp);
                for (int i = 0; i < num_heads * head_dim; ++i) x_q(b, l, i) = uq(0, i);
                for (int i = 0; i < num_heads * d_rope; ++i) x_qr(b, l, i) = qr(0, i);
            }
        }

        // 3) Keys/Values source
        bool is_cross_attention = (key_value_states != nullptr);
        const Tensor3D& kv_inputs = is_cross_attention ? *key_value_states : x;
        const int KV_len = kv_inputs.seq_len;

        // 4) Down-proj K/V -> c_kv [B, KV_len, dc_kv]
        Tensor3D c_kv(B, KV_len, dc_kv);
        for (int b = 0; b < B; ++b) {
            for (int l = 0; l < KV_len; ++l) {
                Tensor2D inp(1, dim);
                for (int i = 0; i < dim; ++i) inp(0, i) = kv_inputs(b, l, i);
                Tensor2D kv = w_dkv.forward(inp);
                for (int i = 0; i < dc_kv; ++i) c_kv(b, l, i) = kv(0, i);
            }
        }

        // 5) Cache (optional)
        if (use_cache) {
            if (start_pos + KV_len > cache_kv.seq_len)
                throw std::runtime_error("KV cache write out of bounds");
            // write KV
            for (int b = 0; b < B; ++b)
                for (int l = 0; l < KV_len; ++l)
                    for (int d = 0; d < dc_kv; ++d)
                        cache_kv(b, start_pos + l, d) = c_kv(b, l, d);
            // expand view over written range
            Tensor3D tmp(B, start_pos + KV_len, dc_kv);
            for (int b = 0; b < B; ++b)
                for (int l = 0; l < start_pos + KV_len; ++l)
                    for (int d = 0; d < dc_kv; ++d)
                        tmp(b, l, d) = cache_kv(b, l, d);
            c_kv = tmp; // now [B, used_len, dc_kv]

            // write KR features for rotation base
            for (int b = 0; b < B; ++b) {
                for (int l = 0; l < KV_len; ++l) {
                    Tensor2D inp(1, dim);
                    for (int i = 0; i < dim; ++i) inp(0, i) = kv_inputs(b, l, i);
                    Tensor2D kr = w_kr.forward(inp);
                    for (int i = 0; i < d_rope; ++i) cache_kr(b, start_pos + l, i) = kr(0, i);
                }
            }
        }

        // 6) Up-proj K and V from latent
        const int USED_KV = c_kv.seq_len;
        Tensor3D x_k(B, USED_KV, num_heads * head_dim);
        Tensor3D x_v(B, USED_KV, num_heads * head_dim);
        for (int b = 0; b < B; ++b) {
            for (int l = 0; l < USED_KV; ++l) {
                Tensor2D inp(1, dc_kv);
                for (int i = 0; i < dc_kv; ++i) inp(0, i) = c_kv(b, l, i);
                Tensor2D uk = w_uk.forward(inp);
                Tensor2D uv = w_uv.forward(inp);
                for (int i = 0; i < num_heads * head_dim; ++i) {
                    x_k(b, l, i) = uk(0, i);
                    x_v(b, l, i) = uv(0, i);
                }
            }
        }

        // 7) KR features (from cache when using cache, else compute fresh)
        Tensor3D x_kr(B, USED_KV, d_rope);
        if (use_cache) {
            for (int b = 0; b < B; ++b)
                for (int l = 0; l < USED_KV; ++l)
                    for (int i = 0; i < d_rope; ++i)
                        x_kr(b, l, i) = cache_kr(b, l, i);
        } else {
            for (int b = 0; b < B; ++b) {
                for (int l = 0; l < USED_KV; ++l) {
                    Tensor2D inp(1, dim);
                    for (int i = 0; i < dim; ++i) inp(0, i) = kv_inputs(b, l, i);
                    Tensor2D kr = w_kr.forward(inp);
                    for (int i = 0; i < d_rope; ++i) x_kr(b, l, i) = kr(0, i);
                }
            }
        }

        // 8) Apply rotary to (qr, kr). Note: we rotate only the rope channels, then concatenate with content channels.
        Tensor3D x_qr_rot(B, L, num_heads * d_rope);
        Tensor3D x_kr_rot(B, USED_KV, d_rope);
        // For rotation, treat rope dims as even to form (re,im) pairs. Ensure d_rope is even.
        if (d_rope % 2 != 0) throw std::runtime_error("d_rope must be even for rotary");
        // We rotate per-head rope chunks; here we rotate full rope blocks as a flat vector per token.
        apply_rotary_emb_inplace(x_qr, x_kr, freq_cis, x_qr_rot, x_kr_rot, start_pos);

        // 9) Concatenate [head_dim] content with [d_rope] rope per head -> cat dims = head_dim + d_rope
        const int cat_dim = head_dim + d_rope;
        Tensor3D x_q_cat(B, L, num_heads * cat_dim);
        Tensor3D x_k_cat(B, USED_KV, num_heads * cat_dim);
        for (int b = 0; b < B; ++b) {
            for (int l = 0; l < L; ++l) {
                for (int h = 0; h < num_heads; ++h) {
                    // copy content Q
                    for (int d = 0; d < head_dim; ++d)
                        x_q_cat(b, l, h * cat_dim + d) = x_q(b, l, h * head_dim + d);
                    // copy rope Q (rotated)
                    for (int d = 0; d < d_rope; ++d)
                        x_q_cat(b, l, h * cat_dim + head_dim + d) = x_qr_rot(b, l, h * d_rope + d);
                }
            }
            for (int l = 0; l < USED_KV; ++l) {
                for (int h = 0; h < num_heads; ++h) {
                    // content K
                    for (int d = 0; d < head_dim; ++d)
                        x_k_cat(b, l, h * cat_dim + d) = x_k(b, l, h * head_dim + d);
                    // rope K (rotated)
                    for (int d = 0; d < d_rope; ++d)
                        x_k_cat(b, l, h * cat_dim + head_dim + d) = x_kr_rot(b, l, d);
                }
            }
        }

        // 10) Scale queries
        for (int b = 0; b < B; ++b)
            for (int l = 0; l < L; ++l)
                for (int i = 0; i < num_heads * cat_dim; ++i)
                    x_q_cat(b, l, i) *= scale;

        // 11) Attention (compute per-head to avoid tricky indexing bugs)
        Tensor3D attn_out(B, L, num_heads * head_dim);
        for (int b = 0; b < B; ++b) {
            for (int h = 0; h < num_heads; ++h) {
                // scores: [L, USED_KV]
                Tensor3D scores(1, L, USED_KV);
                for (int i = 0; i < L; ++i) {
                    for (int j = 0; j < USED_KV; ++j) {
                        float sum = 0.0f;
                        for (int d = 0; d < cat_dim; ++d) {
                            float qd = x_q_cat(b, i, h * cat_dim + d);
                            float kd = x_k_cat(b, j, h * cat_dim + d);
                            sum += qd * kd;
                        }
                        scores(0, i, j) = sum;
                    }
                }
                // mask (causal default)
                Tensor3D attn_mask = mask ? *mask : causal_mask(L, USED_KV);
                for (int i = 0; i < L; ++i)
                    for (int j = 0; j < USED_KV; ++j)
                        scores(0, i, j) += attn_mask(0, i, j);
                // softmax over KV dim
                Tensor3D probs = softmax_lastdim(scores);
                probs = attn_dropout.forward(probs);
                // out = probs @ V_h  -> [L, head_dim]
                for (int i = 0; i < L; ++i) {
                    for (int d = 0; d < head_dim; ++d) {
                        float s = 0.0f;
                        for (int j = 0; j < USED_KV; ++j)
                            s += probs(0, i, j) * x_v(b, j, h * head_dim + d);
                        attn_out(b, i, h * head_dim + d) = s;
                    }
                }
            }
        }

        // 12) Output projection + residual dropout
        Tensor3D final_out(B, L, dim);
        for (int b = 0; b < B; ++b) {
            for (int l = 0; l < L; ++l) {
                Tensor2D inp(1, num_heads * head_dim);
                for (int i = 0; i < num_heads * head_dim; ++i)
                    inp(0, i) = attn_out(b, l, i);
                Tensor2D o = w_out.forward(inp);
                for (int i = 0; i < dim; ++i) final_out(b, l, i) = o(0, i);
            }
        }
        final_out = resid_dropout.forward(final_out);
        return final_out;
    }
};

```

```
int main(){
  int batch_size=2, seq_len=4, dim=32, head_dim=8, num_heads=4;
  Tensor3D input(batch_size, seq_len, dim); /* fill */
  MultiHeadLatentAttention mhla(dim, head_dim, num_heads);
  Tensor3D output = mhla.forward(input);
  std::cout << output(0,0,0) << "\n";
}
```

### Sliding Window Attention
[Longformer link](https://arxiv.org/abs/2004.05150) makalesinde tanılıtıp [Mistral 7B link](https://arxiv.org/abs/2310.06825v1) üzerinde kullanıldı. ```Sliding-window attention```  mekanizması ```standard self-attention``` üzerindeki $O(n^2)$ üzeri kompleksiteliği hafifletmeye çalışıyor verilen ```query``` içerisindeki ```local window sizze ``` $w$ ya göre. Bu ```window``` verilen ````query``` ortasında hizalanmış şekilde sadece ```window``` sınırları içerisindeki skorları hesaplar. ```Query``` içerisindeki $i$ konumunda olan token sadece ````key``` içerisindeki $[i - w, i + w]$ konumlarla ilişkilendirilebilir. ```Sliding-window attention``` kompleksitesi $O(nxw)$, verilen ```sequence length```` ve ```window size```` göre linear olarak ölçekleniyor. Bu patterni verilmli yapmak için $w$ boyutu $n$ e kıyasla küçük olmalıdır. Çoklu ```stacked layer```lar ile birlikte ```receptive field```lar arttırılabilir. ```CNN``` ile benzetme  ```stacking layer```ları verilen ```input``` üzerinden büyük bir parçadan ```high level feature``` lar üreten ```small kernel```lar olarak benzetilebilir. Bu durumda, ```transformer layer```ların ```receptive field``` boyutu $l x w$. ($w$nin tüm ```layer```lar boyunca değişmediğini varsayıyoruz)

```
#include <iostream>
#include <vector>
#include <cmath>

// Tensor3D: [batch, seq_len, dim]
struct Tensor3D {
    int batch, seq_len, dim;
    std::vector<float> data;

    Tensor3D(int b, int s, int d) : batch(b), seq_len(s), dim(d) {
        data.resize(batch * seq_len * dim, 0.0f);
    }

    inline int index(int b, int s, int d) const {
        return b * (seq_len * dim) + s * dim + d;
    }

    float& operator()(int b, int s, int d) {
        return data[index(b, s, d)];
    }

    const float& operator()(int b, int s, int d) const {
        return data[index(b, s, d)];
    }

    // Pointer access
    float* ptr(int b, int s, int d = 0) {
        return data.data() + index(b, s, d);
    }
};

// Tensor4D: [batch, n_chunks, chunk_size, dim] contiguous
struct Tensor4D {
    int batch, n_chunks, chunk_size, dim;
    std::vector<float> data;

    Tensor4D(int b, int n, int c, int d) : batch(b), n_chunks(n), chunk_size(c), dim(d) {
        data.resize(batch * n_chunks * chunk_size * dim, 0.0f);
    }

    inline int index(int b, int n, int c, int d_) const {
        return b * (n_chunks * chunk_size * dim) + n * (chunk_size * dim) + c * dim + d_;
    }

    float& operator()(int b, int n, int c, int d_) {
        return data[index(b, n, c, d_)];
    }

    float* ptr(int b, int n, int c, int d_ = 0) {
        return data.data() + index(b, n, c, d_);
    }
};

Tensor4D chunk(const Tensor3D& hidden_states, int window_overlap) {
    int bsz = hidden_states.batch;
    int seq_len = hidden_states.seq_len;
    int dim = hidden_states.dim;

    int n_chunks = std::floor(seq_len / window_overlap) - 1;
    int chunk_size = 2 * window_overlap;

    Tensor4D overlapping_chunks(bsz, n_chunks, chunk_size, dim);

    for (int b = 0; b < bsz; ++b) {
        float* src_base = hidden_states.ptr(b, 0);
        for (int i = 0; i < n_chunks; ++i) {
            float* dst_base = overlapping_chunks.ptr(b, i, 0);

            // Copy chunk_size * dim floats directly
            float* src = src_base + i * window_overlap * dim;
            float* dst = dst_base;

            std::copy(src, src + chunk_size * dim, dst);
        }
    }

    return overlapping_chunks;
}

Tensor3D sliding_window(const Tensor3D& x, int window_size, int step = -1) {
    if (step == -1) step = window_size;
    if (step < 1) throw std::invalid_argument("`step` must be positive");
    if (window_size < 1) throw std::invalid_argument("`window_size` must be positive");
    if (window_size > x.seq_len) throw std::invalid_argument("`window_size` too large");

    int n_windows = 1 + (x.seq_len - window_size) / step;
    Tensor3D out(x.batch, n_windows, window_size * x.dim);

    for (int b = 0; b < x.batch; ++b) {
        for (int w = 0; w < n_windows; ++w) {
            int start = w * step;
            float* dst = out.ptr(b, w);
            float* src = x.ptr(b, start);

            std::copy(src, src + window_size * x.dim, dst);
        }
    }

    return out;
}
```

#### Örnek Kullanım
```
// Test
int main() {
    int batch = 1, seq_len = 10, dim = 2, window_overlap = 3;
    Tensor3D hidden_states(batch, seq_len, dim);

    for (int s = 0; s < seq_len; ++s) {
        hidden_states(0, s, 0) = float(s);
        hidden_states(0, s, 1) = float(s * 10);
    }

    Tensor4D chunks = chunk(hidden_states, window_overlap);

    for (int i = 0; i < chunks.n_chunks; ++i) {
        std::cout << "Chunk " << i << ":\n";
        for (int j = 0; j < chunks.chunk_size; ++j) {
            for (int d = 0; d < chunks.dim; ++d) {
                std::cout << chunks(0, i, j, d) << " ";
            }
            std::cout << "\n";
        }
        std::cout << "----\n";
    }

	int window_size = 3, step = 2;
    Tensor3D windows = sliding_window(x, window_size, step);

    for (int w = 0; w < windows.seq_len; ++w) {
        std::cout << "Window " << w << ": ";
        for (int d = 0; d < windows.dim; ++d) {
            std::cout << windows(0, w, d) << " ";
        }
        std::cout << "\n";
    }

    return 0;
}
```

#### Longformer Self Attention

```
#include <memory>
#include <vector>
#include <numeric>
#include <stdexcept>

struct Tensor {
    std::shared_ptr<std::vector<float>> data;
    std::vector<int> shape;
    std::vector<int> strides;

    Tensor() = default;

    Tensor(const std::vector<int>& s) : shape(s) {
        compute_strides();
        data = std::make_shared<std::vector<float>>(numel(), 0.0f);
    }

    Tensor(const std::vector<int>& s, const std::vector<float>& backing_data)
        : shape(s) {
        compute_strides();
        if ((int)backing_data.size() != numel())
            throw std::runtime_error("backing data size mismatch");
        data = std::make_shared<std::vector<float>>(backing_data);
    }

	Tensor(const std::vector<int>& s, const std::shared_ptr<std::vector<float>>& shared_backing)
    	: shape(s), data(shared_backing) {
    	compute_strides();
    	if ((int)data->size() != numel())
        	throw std::runtime_error("backing data size mismatch");
	}

    float& operator()(const std::vector<int>& ids) {
        int offset = 0;
        for (size_t i = 0; i < shape.size(); ++i)
            offset += strides[i] * ids[i];
        return (*data)[offset];
    }

    const float& operator()(const std::vector<int>& ids) const {
        int offset = 0;
        for (size_t i = 0; i < shape.size(); ++i)
            offset += strides[i] * ids[i];
        return (*data)[offset];
    }

    int dim() const { return (int)shape.size(); }

    int numel() const {
        int total = 1;
        for (int s : shape) total *= s;
        return total;
    }

    Tensor view(const std::vector<int>& new_shape) const {
        int total = 1;
        for (int x : new_shape) total *= x;
        if (total != numel()) throw std::runtime_error("view shape mismatch");

        Tensor out_view;
        out_view.data = data;
        out_view.shape = new_shape;
        out_view.compute_strides();
        return out_view;
    }

private:
    void compute_strides() {
        strides.resize(shape.size());
        int total = 1;
        for (int i = (int)shape.size() - 1; i >= 0; --i) {
            strides[i] = total;
            total *= shape[i];
        }
    }
};

struct Identity {
    static float apply(float x) { return x; }
};

template<float alpha> 
struct LeakyReLU { 
	static float apply(float x){ return x>0?x:alpha*x;} 
};

template<typename ActivationType>
void apply_activation(Tensor& t) {
    for (auto& x : *t.data) {
        x = ActivationType::apply(x);
    }
}

template <typename ActivationType = Identity>
struct LinearFused {
	int in_features, out_features;
	Tensor weight; 	// [out_features, in_features]
	Tensor bias; 	// [out_features]

	LinearFused(int in_f, int out_f) :
		in_features(in_f), out_features(out_f),
		weight({in_f, out_f}), bias({out_f}) {
		
		std::random_device rd;
		std::mt19937 gen(rd());
		std::uniform_real_distribution<float> dis(-0.1f, 0.1f);

		for (auto& w : weight.data)
			w = dis(gen);
		
		for(auto& b : bias.data)
			b = dis(gen);
	}

	Tensor forward(const Tensor& x) {
		int B=x.shape[0], L=x.shape[1];
        Tensor out({B,L,out_features});

        for (int b=0;b<B;++b)
            for (int l=0;l<L;++l)
                for (int o=0;o<out_features;++o) {
                    float sum=(*bias.data)[o];
                    for(int i=0;i<in_features;++i)
                        sum += x({b,l,i}) * weight({i,o});
                    out({b,l,o}) = ActivationType::apply(sum);
                }

        return out;
	}
}

struct LongformerSelfAttention  {
	int num_heads, head_dim, window_overlap;

	LongformerSelfAttention(int nh, int hd, wo) : num_heads(nh), head_dim(hd), window_overlap(wo) {}

	Transformer forward(Tensor3D& x) {
		int B = x.batch;
		int L = x.seq_length;
		int H = num_haeds;
		int D = haed_dim;

		if (L % (2 * window_overlap) != 0)
			throw std::runtime_Error("sequence length and 2 * window_overlap mismatch");

		


		Tensor3D output(B, L, D);
		return output;
	}

};
```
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
using Vector = std::vector<float>;
using Matrix = std::vector<Vector>;

// Transpoze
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

// Matris çarpımı
Matrix matmul(const Matrix &A, const Matrix &B) {
	size_t n = A.size();
	size_t m = B[0].size();
	size_t p = A[0].size();
	assert(p == B.size());

	Matrix B_T = transpose(B); // B'nin transpoze'sini alıyoruz locality of reference yaklaşımına teşvik için bu bize row-wise access sağlayacak
	Matrix result(n, Vector(m, 0.0));
	for (size_t i = 0; i < n; ++i) {
		for (size_t j = 0; j < m ++j) {
			float sum = 0.0f;
			for (size_t k = 0; k < p; ++k) {
				sum += A[i][k] * B_T[j][k]; // Transpozesini almamız bize iyi spatial loclity sağlıyor. Dongü boyuncada temporal locality'i arttırıyor.
			}
			result[i][j] = sum;
		}
	}

	return result;
}


Matrix softmax(const Matrix &A) {
	Matrix result = A;
	for (auto &row : result) {
		size_t len = row.size();

		// Maksimum sayıyı bul numerik stabilite için
		float max_val = *std::max_element(row.begin(), row.end());

		// Eğer x çok büyük bir sayıysa, exp(x) aşırı büyük olur ve taşma
		// Aynı şekilde çok küçükse exp(x) sıfıra yaklaşır, ama bu da hassasiyet sorunlarına yol açar.
		// Tüm x_i değerlerinden sabit bir C çıkarırsan, softmax sonucu değişmez
		// Daha az büyük sayılarla uğraşır daha tutarlı olur overflow yaşamaz
		// softmax(x_i​)=exp(x_i​)/Σ_j​exp(x_j​)
		// softmax(x_i​−C)=exp(x_i​−C)/Σ_j​exp(x_j​−C)
		// exp(x_i​−C)=exp(x_i​)/exp(C)

		// exp(x - max) değerini hesapla
		Vector temp(len);
		for sum = 0.0f;
		for (size_t i = 0; i < len; ++i) {
			temp[i] = std::exp(row[i] - max_val);
			sum += temp[i];
		}

		// Normalize et
		for (size_t i = 0; i < len; ++i) {
			row[i] = temp[i] / sum;
		}
	}

	return result;
}

Matrix scaled_dot_product_attention(const Matrix &Q, const Matrix &K, Matrix &V) {
	size_t d_k = K[0].size();
	Matrix K_T = transpose(K);
	Matrix scores = matmul(Q, K_T);

	for (auto &row : scores) {
		for (float &val : row) {
			val /= std::sqrt(d_k);
		}
	}

	Matrix attn = softmax(scores);
	Matrix output = matmul(attn, V);
	return output;
}

void print_matrix(const Matrix &M, const std::string &name) {
    std::cout << name << ":\n";
    for (const auto &row : M) {
        for (float val : row)
            std::cout << val << "\t";
        std::cout << "\n";
    }
    std::cout << "\n";
}

int main() {
    Matrix Q = {{1, 0}, {0, 1}};
    Matrix K = {{1, 0}, {0, 1}};
    Matrix V = {{1, 2}, {3, 4}};

    Matrix output = scaled_dot_product_attention(Q, K, V);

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
#include <stdio>
#include <vector>
#include <cmath>
#include <limits>

// Önceki örnekten yaptığımız Matrix tanımını, transpose ve matmul fonksiyonlarını temin edebilirsiniz

void apply_mask(Matrix& mat) {
	size_t n = mat.size();
	for (size_t i = 0; i < n; ++i) {
		for (size_t j = i + 1; j< n; ++j) {
			mat[i][j] = -std::numeric_limits<float>::infinity();
		}
	}
}

Matrix masked_attention(const Matrix& query, const Matrix& key, const Matrix& value) {
	size_t d_k = query[0].size();

	Matrix key_T = transpose(key);
	Matrix scores = matmul(query, key_T);

	// sqrt(d_k) ile normalize et
	float scale = std::sqrt(static_cast<float>(d_k));
	for (auto& row : scores) {
		for (float& val : row) {
			val /= scale;
		}
	}

	apply_mask(scores);
	Matrix attention_weigths = softmax(scores);
	Matrix output = matmul(attention_weigths, value);
	return output;
}

int main() {
	Matrix query = {{1.0, 0.0}, {0.0, 1.0}};
	Matrix key = {{1.0, 0.0}, {0.0, 1.0}};
	Matrix value = {{10.0, 0.0}, {0.0, 10.0}};

	Matrix out = masked_attention(query, key, value);

	for (const auto& row : out) {
		for (float val : row) {
			std::cout << val << " ";
		}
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

// Önceki örneklerde yaptığımız Matrix tanımını temin edebilirsiniz

class PositionEmbedding {
	private:
		int max_len;
		int d_model;
		Matrix embedding_matrix;
	public:
		PositionEmbedding(int max_len_, d_model_) : max_len(max_len_), d_model(d_model_) {
			// Rastgele sayı üreteci
			std::random_device rd;
			std::mt19937 gen(rd());
			std::uniform_real_distribution<float> dis(-0.1f, 0.1f);

			// Embedding matrisini oluştur ve rastgele değerlerle doldur
			embedding_matrix.resize(max_len);
			for (int i = 0; i < max_len; ++i) {
				embedding_matrix[i].resize(i);
				for (int j = 0; j < d_model; ++j) {
					embedding_matrix[i][j] = dis(gen);
				}
			}
		}

	public:
		void add_position_embedding(std::vector<Matrix>& input) {
			int batch_size = input.size();
			int sequence_length = input[0].size();

			if (sequence_length > max_len)
    			throw std::out_of_range("Sequence length is longer than max_len!");

			for (int b = 0; b < batch_size; ++b) {
				for (int pos = 0; pos < seq_len; ++pos) {
					for (int dim = 0; dim < d_model; ++dim) {
						input[b][pos][dim] += embedding_matrix[pos][dim];
					}
				}
			}
		}
}

int main() {
	int batch_size = 2;
	int sequence_length = 4;
	int d_model = 8;

	std::vector<Matrix> input(batch_size, Matrix(sequence_length, std::vector(d_model, 0.0.f)));

	PositionalEmbedding pos_emb(5000, d_model);
	pos_emb.add_position_embedding(input);

    for (int b = 0; b < batch_size; ++b) {
        std::cout << "Batch " << b << ":\n";
        for (int pos = 0; pos < seq_len; ++pos) {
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

// Önceki örneklerde yaptığımız Matrix tanımını temin edebilirsiniz

Matrix positional_encoding(int sequence_length, int d_model, float n = 10000) {
	Matrix pos_enc(sequence_length, Vector(d_model, 0.0f));

	for (int pos = 0; pos < sequence_length; ++pos) {
		for (int i = 0; i < d_model; ++i) {
			float exponent = (2.0f * std::floor(i / 2.0f)) / static_cast<float>(d_model);
			float div_term = std::pow(n, -exponent);

			if (i % 2 == 0) {
				pos_enc [pos][i] = std::sin(pos * div_term);
				continue;
			}

			pos_enc[pos][i] = std::cos(pos * div_term);
		}
	}

	return pos_enc;
}

int main() {
    int seq_len = 5;
    int d_model = 8;

    auto encoding = positional_encoding(seq_len, d_model);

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
#include <algoritm>
#include <iomanip>

// Önceki örneklerde yaptığımız Matrix tanımını, matmul, transpose fonksiyonlarını temin edebilirsiniz

float dot_product(const Vector& a, const Vector& b) {
	float sum = 0.0f;
	for (size_t i = 0; i < a.size(); ++i) {
		sum += a[i] * b[i];
	}

	return sum;
}

// Pozisyon farkına dayalı bias matrisi oluşturalım
Matix build_alibi_bias(int sequence_length, float slope) {
	Matrix bias(sequence_length, Vector(sequence_length, 0.0f));

	for (int i = 0; i < sequence_length; ++i) {
		for (int j = 0; j < sequence_length; ++j) {
			int distance = j - i;
			// Causal: sadece ileri yönlü bias
			bias[i][j] = distance > 0 ? -slope * distance : 0.0f;
		}
	}

	return bias;
}

Matrix alibi_attention(const Matrix& Q, const Matrix& K, const Matrix& V, float slope) {
	int d_k = Q[0].size();
	Matrix scores = matmul(Q, transpose(K));
	float scale = std::sqrt(static_cast<float>(d_k));
	for (auto& row : scores) {
		for (auto& val : row) {
			val /= scale;
		}
	}

	Matrix bias = build_alibi_bias(Q.size(), slope);
	for (size_t i = 0; i < scores.size(); ++i) {
		for (size_t j = 0; j < scores[i].size(), ++j) {
			scores[i][j] += bias[i][j];
		}
	}

	Matrix attention_weigths = softmax(scores);
	return matmul(attention_weigths, V);
}

void print_matrix(const Matrix &M, const std::string &name) {
    std::cout << name << ":\n";
    for (const auto &row : M) {
        for (float val : row) std::cout << val << "\t";
        std::cout << "\n";
    }
    std::cout << "\n";
}

int main() {
    Matrix Q = {{1.0, 0.0}, {0.0, 1.0}, {1.0, 1.0}};
    Matrix K = {{1.0, 0.0}, {0.0, 1.0}, {1.0, 1.0}};
    Matrix V = {{10.0, 0.0}, {0.0, 10.0}, {5.0, 5.0}};

    float slope = 0.5;  // daha yüksek değer daha agresif uzaklık biası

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

// Önceki örneklerde yaptığımız Matrix tanımını, matmul fonksiyonlarını temin edebilirsiniz

float sigmoid(float x) {
	return 1.0f / (1.0f + std::exp(-x));
}

float silu(float x) {
	return x * sigmoid(x);
}

Vector elementwise_mul(const Vector& ai const Vector& b) {
	Vector out(a.size());
	for (size_t i = 0; i < a.size(); ++i) {
		out[i] = a[i] * b[i];
	}
	return out;
}

Vector dropout(const Vector& x, float prob, bool training) {
	if (!training) return x;

	std::random_device rd;
	std::mt19937 gen(rd());
	std::bernoulli_distrubiton dist(1.0f - prob);

	Vector out = x;
	for (auto& val : out) {
		val *= dist(gen) = 1.0f : 0.0f;
	}
	return out;
}

Vector random_matrix(int rows, int cols) {
	std::random_device rd;
	std::mt19937 gen(rd());
	std::normal_distribution<float> dist(0.0f, 0.02f);

	Matrix mat(rows, Vector(cols));
	for (int i = 0; i < rows; ++i) {
		for (int j = 0; j < cols; ++j) {
			mat[i][j] = dist(gen);
		}
	}
	return mat;
}

class MLP {
	public:
		MLP(int dim, int hidden_dim, float dropout_rate = 0.1f)
			: dim(dim), hidden_dim(hidden_dim), dropout_rate(dropout_rate){
				w1 = random_matrix(hidden_dim, dim);
				w2 = random_matrix(dim, hidden_dim);
				w3 = random_matrix(hidden_dim, dim);
			}

		Vector forward(const Vector& x_input, bool) {
			Vector x1 = matmul(w1, x_input);
			for (auto& val : x1) {
				val = silu(val);
			}

			Vector x3 = matmul(w3, x_input);
			Vector x = elementwise_mul(x1, x3);
			x = matmul(w2, x);
			x = dropout(x, dropout_rate, training);
			return x;
		}

	private:
		int dim, hidden_dim;
		float dropout_rate;
		Matrix w1, w2, w3;
};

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

// Önceki örneklerde yaptığımız Vector temin edebilirsiniz

class LayerNorm {
	public:
		LayerNorm(int dim, float eps = 1e-8f)
			: eps(eps), weigth(dim, 1.0f), bias(dim, 0.0f) {}

	Vector forward(const Vector &x) {
		float mean = 0.0f;
		for (float v : x) mean += v;
		mean /= x.size();

		float var = 0.0f;
		for (float v: x) var += (v - mean) * (v - mean);
		var /= x.size();

		float stdv = std::sqrt(var + eps);

		Vector out(x.size());
		for (size_t i = 0; i < x.size(); ++i) {
			out[i] = ((x[i] - mean) / stdv) * weigths[i] + bias[i];
		}

		return out;
	}

	private:
		float eps;
		Vector weigths, bias;
};

int main() {
	Vector input = {1.0f, 2.0f, 3.0f, 4.0f};

	LayerNorm ln(input.size());
	Vector ln_out = ln.forward(input);

    std::cout << "LayerNorm output: ";
    for (auto v : ln_out) std::cout << v << " ";

    return 0;
}
```


### RMS Norm:
```
#include <iostream>
#include <cmath>
#include <vector>

// Önceki örneklerde yaptığımız Vector tanımını edebilirsiniz

class RMSNorm {
	public:
		RMSNorm(int dim, float eps = 1e-8f)
			: eps(eps), weights(dim, 1.0f) {}

		Vector forward(const Vector& x) {
			float mean_sq = 0.0f;
			for (float v : x) mean_sq += v * v;
			mean_sq /= x.size();

			float rms = std::sqrt(mean_sq + eps);

			Vector out(x.size());
			for (size_t i = 0; i < x.size(); ++i){
				out[i] = (x[i] / rms) * weigths[i];
			}

			return out;
		}

	private:
		float eps;
		Vector weigths;
}

int main() {
	Vector input = {1.0f, 2.0f, 3.0f, 4.0f};

	RMSNorm rmsnorm(input.size());
	Vector rmsnorm_out = rmsnorm.forward(input);

    std::cout << "RMSNorm output: ";
    for (auto v : rmsnorm_out) std::cout << v << " ";

    return 0;
}
```


### Training numarası #2: Residual connections [**He et al., 2016]#
```Residual connection```larbasit ama güçlü bir teknik ```computer vision```dan gelme, ```deep network``` train ederken ```gradient```lerin ```network``` üzerinden daha kolay akmasına izin verir. ```Deep network```ler ```identity function```u tanırken çok iyi değiller. Bu yüzden ```raw embedding```leri bir sonraki ```layer``` üzerine direk paslayabiliriz, bu sayede ```network```ün önemli veya kaybolan bilgileri hala bir çok ```layer``` üzerinden işlenebiliyor.

```
#include <iostream>
#include <vector>
#include <cmath>

// Önceki örneklerde yaptığımız Vector tanımını, MLP, LayerNorm ve RMSNorm sınıflarını ve alibi_attention fonsksiyonlarını temin edebilirsiniz

Matrix add(const Matrix& A, const Matrix& B) {
	Matrix result = A;

	for (size_t i = 0; i < A.size(); ++i) {
		for(size_t j = 0; j < A[i].size(); ++j) {
			result[i][j] += B[i][j];
		}
	}

	return result;
}

Matrix apply_layer_norm(const Matrix& M, LayerNorm& norm) {
	Matrix result;

	for (const auto& row : M) {
		result.push_back(norm.forward(row));
	}

	return result;
}

class Linear {
	public:
		Linear(int in_dim, int out_dim) {
			weights = random_matrix(out_dim, in_dim);
		}

		Vector forward(const Vector& input) {
			return matmul(weights, input);
		}

		Matrix forward(const Matrix& inputs) {
			Matrix out;

			for (const auto& vec : inputs) {
				out.push_back(forward(vec));
			}

			return out;
		}
	private:
		Matrix weights;
};

class TransformerBlock {
	public:
		TransformerBlock(int dim, int hidden_dim, float slope = 0.5f, float dropout_rate = 0.1f)
			:
			norm1(dim),
			norm2(dim),
			wq(dim, dim),
			wk(dim, dim),
			wv(dim, dim),
			mlp(dim, hidden_dim, dropout_rate),
			slope(slope) {}

		Matrix forward(const Vector& x) {
			Matrix x_norm1 = apply_layer_norm(x, norm1);

			Matrix query = wq.forward(x_norm1);
			Matrix key = wk.forward(x_norm1);
			Matrix value = wv.forward(x_norm1);

			Matrix attn_output = alibi_attention(query, key, value, slope);

			Matrix res1 = add(x, attn_output);

			Matrix x_norm2 = apply_layer_norm(res1, norm2);
			Matrix ff_out;
			for (const auto& vec : x_norm2) {
				ff_out.push_back(mlp.forward(vec, true));
			}

			Matrix res2 = add(res1, ff_out);
			return res2;
		}

	private:
		LayerNorm norm1, norm2;
		MLP mlp;
		Linear wq, wk, wv;
		float slope;

		Matrix add(const)
};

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
#include <vector>
#include <stdexcept>

// Önceki örneklerde yaptığımız Vector tanımını temin edebilirsiniz

class KVCache {
	public:
		KVCache(int max_batch_size, int max_seq_length, int num_heads, int head_dim)
			: max_batch_size(max_batch_size), max_seq_length(max_seq_length), num_heads(num_heads), head_dim(head_dim) {
				init_cache();
			}

	private:
		void init_cache() {
			size_t total_size = (size_t)max_batch_size * max_seq_length * num_heads * head_dim;
			key_cache.resize(total_size);
			value_cache.resize(total_size);
		}

		inline size_t index(int b, int t, int h, int d) const {
			if(b >= max_batch_size || t >= max_seq_length || h >= num_heads || d >= head_dim) {
				throw std::out_of_range("KVCache index out of bounds");
			}

			// Row-major flattening
			return ((size_t)b * max_seq_length * num_heads * head_dim)
					+ ((size_t)t * num_heads * head_dim)
					+ ((size_t)h * head_dim)
					+ (size_t)d
				;
		}

	public:
		float& key(int b, int t, int h, int d) {
			return key_cache[index(b, t, h, d)];
		}

		float& value(int b, int t, int h, int d) {
			return value_cache[index(b, t, h, d)];
		}

		const float& key(int b, int t, int h, int d) const {
			return key_cache[index(b, t, h, d)];
		}

		const float& value(int b, int t, int h, int d) const {
			return value_cache[index(b, t, h, d)];
		}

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
    KVCache cache(2, 4, 2, 3);

    cache.key(0, 0, 0, 0) = 0.1f;
    cache.key(0, 0, 0, 1) = 0.2f;
    cache.key(0, 0, 0, 2) = 0.3f;

    cache.value(0, 0, 0, 0) = 1.1f;
    cache.value(0, 0, 0, 1) = 1.2f;
    cache.value(0, 0, 0, 2) = 1.3f;

    std::cout << "Keys for batch=0, seq=0, head=0: ";
    for (int d = 0; d < 3; d++) {
        std::cout << cache.key(0, 0, 0, d) << " ";
    }
    std::cout << "\n";

    std::cout << "Values for batch=0, seq=0, head=0: ";
    for (int d = 0; d < 3; d++) {
        std::cout << cache.value(0, 0, 0, d) << " ";
    }
    std::cout << "\n";

    cache.clear();
    std::cout << "After clear(), first key element = " << cache.key(0,0,0,0) << "\n";
}
```

Önceden implemente ettiğimiz ```TransformerBlock```umuz genişletip KVCache'i implemente ederek daha verimli olur dediğimiz yöntemi uygulayabiliriz:

```

class TransformerBlock {
	public:
    	// ...var olan diğer kodlar

		TransformerBlock(int dim, int hidden_dim, float slope = 0.5f, float dropout_rate = 0.1f)
	        : norm1(dim),
	          // ...var olan diğer kodlar
	          kv_cache(nullptr) {}  // initially no cache


    	// ...var olan diğer kodlar

		// forward pass metodumuzu kv_cache'i kullanması için modifiye etmemiz gerekiyor.
		Matrix forward(const Matrix &x, int batch_idx = 0) {
    		// ...var olan diğer kodlar

			Matrix query = wq.forward(x_norm1);
			Matrix key, value;

			if (kv_cache != nullptr) {
				get_or_compute_key_value(key, value, batch_idx);
			}
			else {
				key = wk.forward(x_norm1);
				value = wv.forward(x_norm1);
			}

	    	// ...var olan diğer kodlar
		}

	private:
		void get_or_compute_key_value(const Matrix& x, Matrix& key, Matrix& value, int batch_idx) {
			size_t sequence_length = x.size();
			size_t dim = x[0].size();

			key.resize(sequence_length, Vector(dim));
			value.resize(sequence_length, Vector(dim));

		    std::vector<size_t> compute_indices;
		    for (size_t t = 0; t < seq_len; t++) {
		        if (kv_cache->key(batch_idx, t, 0, 0) == 0.0f) {
		            compute_indices.push_back(t);
		        }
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

		    for (size_t t = 0; t < seq_len; t++) {
		        for (size_t d = 0; d < dim; d++) {
		            key[t][d] = kv_cache->key(batch_idx, t, 0, d);
		            value[t][d] = kv_cache->value(batch_idx, t, 0, d);
		        }
		    }
		}

	public:
    	// ...var olan diğer kodlar

	private:
    	// ...var olan diğer kodlar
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
#include <cmath>
#include <stdexcept>

constexpr double INFINITY = std::numeric_limits<double>::infinity();

Vector top_k_logits(const Vector& logits, int k) {
	if (k <= 0) throw std::out_of_range("k number cannot be less and equal to 0");
	if (k > logits.size()) return logits;

	std::vector<size_t> indices(logits.size());
	std::iota(indices.begin(), indices.end(), 0);

	std::partial_sort(indices.begin(), indices.begin() + k, indices.end(),
		[&logits](size_t i, size_t j){ return logits[i] > logits[j]; }
	);

	Vector output(logits.size(), -INFINITY);
	for (int i = 0; i < k; i++) {
		output[indices[i]] = logits[indices[i]];
	}

	return output;
}

int main() {
    Vector logits = {1.0, 2.0, 0.5, 3.0, 0.1};

    Vector output = top_k_logits(logits, 2);
    for (const auto& val : output) {
        std::cout << val << "\t";
    }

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
#include <stdexcept>

constexpr double INFINITY = std::numeric_limits<double>::infinity();

Vector top_p_logits(const Vector& logits, float prob = 1.0f) {
	std::vector<size_t> indices(logits.size());
	std::iota(indices.begin(), indices.end(), 0);

	std::sort(indices.begin(), indices.end(),
		[&logits](size_t i, size_t j) { return logits[i] > logits[j]; }
	);

	Vector probs = softmax(logits);

	Vector cumulative(probs.size());
	cumulative[0] = probs[indices[0]];
	for (size_t i = 1; 1 < indices.size(); ++i) {
		cumulative[i] = cumulative[i - 1] + probs[indices[i]];
	}

	Vector new_logits(logits.size(), -INFINITY);
	for (size_t i = 0; i < indices.size(); ++i) {
		if (cumulative[i] >= p) break;

		new_logits[indices[i]] = logits[indices[i]];
	}

	return new_logits;
}

size_t sample_from_probs(const Vector& probs) {
	static std::random_device rd;
	static std::mt19937 gen(rd);

	std::discrete_distribution<size_t> dist(probs.begin(), probs.end());
	return dist(gen);
}

size_t sample(const Vector& logits, float temperature = 0.0f, float top_p = 0.8f) {
	Vector filtered_logits = logits;
	if(temperature >= 0) throw std::out_of_range("Sample temperature cannot be less than 0");

	if (0.0f == temperature) {
		return std::distance(filtered_logits.begin(), std::max_element(filtered_logits.begin(), filtered_logits.end()));
	}

	filtered_logits = top_p_logits(logits, top_p);

	Vector scaled_logits(filtered_logits.size());
	float max_logit = *std::max_element(filtered_logits.begin(), filtered_logits.end());

	float sum = 0.0f;
	for (size_t i = 0; i < filtered_logits.size(); ++i) {
		if (filtered_logits[i] == -INFINITY) {
			scaled_logits[i] = 0.0f;
			continue;
		}

		scaled_logits[i] = std::exp((filtered_logits[i] - max_logit) / temperature);
		sum += scaled_logits[i];
	}

	for (float& val : scaled_logits) {
		val /= sum;
	}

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
#include <string>
#include <algorithm>
#include <functional>
#include <numeric>
#include <cmath>

struct Beam {
    std::vector<int> seq;
    double score;
    bool finished = false;
};


std::vector<int> beam_search(
    std::function<std::vector<double>(const std::vector<int>&)> model,
    int start_token,
    int eos_token,
    int beam_size = 4,
    int max_length = 50
) {
    std::vector<Beam> beams = {
        { { start_token }, 0.0, false }
    };

    for (int step = 0; step < max_length; ++step) {
        std::vector<Beam> new_beams;

        for (auto& beam : beams) {
            // Eğer beam bitmişse, olduğu gibi taşınır
            if (beam.finished) {
                new_beams.push_back(beam);
                continue;
            }

            Vector logits = model(beam.seq);
            Vector probs = softmax(logits);

            std::vector<int> indices(probs.size());
            std::iota(indices.begin(), indices.end(), 0);

            std::partial_sort(
                indices.begin(), indices.begin() + beam_size, indices.end(),
                [&](int a, int b) { return probs[a] > probs[b]; }
            );

            for (int i = 0; i < beam_size; ++i) {
                int token = indices[i];
                double prob = probs[token];
                Beam new_beam = beam;
                new_beam.seq.push_back(token);
                // Olasılık çarpımlarında çok küçülür o yüzden logaritmasını alıp ekliyoruz (underflow problemi).
                // https://www.geeksforgeeks.org/machine-learning/underflow-and-overflow-with-numerical-computation/
                new_beam.score += std::log(prob + 1e-9);

                if (token == eos_token) {
                    new_beam.finished = true;
                }

                new_beams.push_back(new_beam);
            }
        }

        // Skorları sıralayıp en iyi beam_size tut
        std::partial_sort(
            new_beams.begin(), new_beams.begin() + beam_size, new_beams.end(),
            [](const Beam& a, const Beam& b) { return a.score > b.score; }
        );

        new_beams.resize(beam_size);
        beams = std::move(new_beams);

        // Eğer tüm beam’ler bitmişse erkenden durdur
        if (std::all_of(beams.begin(), beams.end(),
                        [](const Beam& b) { return b.finished; })) {
            break;
        }
    }

    return beams[0].seq;
}

std::vector<double> dummy_model(const std::vector<int>& seq) {
    int vocab_size = 6; // [0,1,2,3,4,5] diyelim
    std::vector<double> logits(vocab_size);

    for (int i = 0; i < vocab_size; ++i) {
        logits[i] = (double)(rand() % 100) / 10.0;
    }

    return logits;
}

int main() {
    int start_token = 0;
    int eos_token = 5; // mesela 5 numaralı token EOS olsun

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
#include <cmath>
#include <algorithm>

using QuantizedVector = std::vector<uint8_t>;

std::tuple<QuantizedVector, float, float> quantize(const Vector& x, int num_bits = 8) {
	float q_min = 0;
	// (1 << num_bits)Bitwise left shift
	// it means shift the binary value 1 to the left by num_bits positions
	// equivalent to calculate pow(2, num_bits)
	// (1 << 8) = 256
	// qmax = 256 - 1 = 255.0f
	float q_max = static_cast<float>((1 << num_bits) - 1);

	auto [min_it, max_it] = std::minmax_element(x.begin, x.end());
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

	std::cout << "Quantized values " ;
	for (auto q : q_x) {
		std::cout << static_cast<int>(q) << " ";
	}
	std::cout << "\n";

	Vector deq = dequantize(q_x, scale, zero_point);
	std::cout << "Dequantized values " ;
    for (float v : deq) {
        std::cout << v << " ";
    }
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

	float& operator()(int r, int c) const {
		return data[index(r, c)];
	}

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
		for (int j = 0; j < B.cols; ++i) {
			float sum = 0.0.f;
			for (int k = 0; k < A.cols; ++k) {
				sum += A(i,k) * B(b, j);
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
			if(A(i, j) > max_val) max_val = A(i, j);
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
	for(int i = 0; i < A.rows; ++i) {
		for (int j = 0; j < A.cols; ++j) {
			B(i, j) = A(i, j);
		}
	}

	softmax(B);
	return B;
}
```

#### Linear(Tensor2D)
```
struct Linear2D {
	int in_features, out_features;
	Tensor2D weight; // shape: (out_features, in_features)
	std::vector<float> bias; // shape: out_features
	std::mt19937 gen;
	std::bernoulli_distrubtion dist;

	Linear2D(int in_f, int out_f) : in_features(in_f), out_features(out_f), weight(out_f, in_f), bias(out_f, 0.0.f) {}
	Linear2D(int in_f, int out_f, std::vector<float> b) : in_features(in_f), out_features(out_f), weight(out_f, in_f), bias(b.size(), 0.0.f) {
		for (int i = 0; i < b.size(); ++i) {
			bias[i] = b[i];
		}
	}
	Linear2D(int in_f, int out_f, bool bias) {
		if (bias) {
			std::random_device rd;
			std::mt19937 gen(rd());
			std::uniform_real_distribution<float> dis(-0.1f, 0.1f);

			for (int i = 0; i < bias.size(); ++i) {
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
				float (int k = 0; k < in_features; ++k) {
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
};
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
Tensor3D causal_mask(int batch, int seq_len) {
	Tensor3D mask(batch, seq_len, seq_len);
	for (int b = 0; b < batch; ++b) {
		for (int i = 0; i < seq_len; ++i) {
			for (int j = 0; j < seq_len; ++j) {
				mask(b, i, j) = (j > i) ? -1e9f : 0.0f;
			}
		}
	}
	return mask;
};
```

#### softmax(Tensor3D) - satır bazında
void softmax_inplace(Tensor3D& A) {
	for (int b = 0; b < A.batch; ++b) {
		for (int l = 0; l < A.seq_len; ++l) {
			float max_val = -1e9f;
			for (int d = 0; d < A.dim; ++d) {
				if(A(b, l, d) > max_val) {
					max_val = A(b, l ,d);
				}
			}

			float sum_exp = 0.0f;
			for (int d = 0; d < A.dim; ++d) {
				A(b, l, d) = std::exp(A(b, l, d) - max_value);
				sum_exp += A(b, l, d);
			}

			for (int d = 0; d < A.dim; ++d) {
				A(b, l, d) /= sum_exp;
			}
		}
	}
}

void softmax(Tensor3D& A) {
	Tensor3D B(A.batch, A.seq_len, A.dim);
	for (int b = 0; b < A.batch; ++b) {
		for (int l = 0; l < A.seq_len; ++l) {
			for (int d = 0; d < A.dim; ++d) {
				B(b, l, d) = A(b, l, d);
			}
		}
	}

	softmax_inplace(B);

	return B;
}

#### Dropout(Tensor2D)
```
struct Dropout {
	float dropout_prob;
	bool tranining;
	std::mt19937 gen;
	std::bernoulli_distrubtion dist;

	Dropout(float p) : droupout_prob(p), training(true), gen(std::random_device{}()), dist(1.0f - p) {}
	Dropout(float p, bool t) : droupout_prob(p), training(t), gen(std::random_device{}()), dist(1.0f - p) {}

	template<typename Tensor>
    Tensor forward(const Tensor& input) {
        if (!training || dropout_prob == 0.0f) return input;

        Tensor output = input;
        for (auto& x : output.data) {
            x = dist(gen) ? x / (1.0f - dropout_prob) : 0.0f;
        }
        return output;
    }
}
```

#### SingleHeadAttention
```
struct SingleHeadAttention {
	int dim, head_dim, max_seq_len;
	Linear2D wq, wk, wv, wo;
	Dropout attn_dropout, resid_dropout;

	SingleHeadAttention(int d, int hd, float dropout = 0.1f, msl = 32768)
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
			for (int t = 0; t < T; ++t) {
				for (int d = 0; d < D; ++d) {
					input(t, d) = x(b, t, d);
				}
			}

			Tensor2D q2d = wq.forward(input);
			Tensor2D k2d = wk.forward(input);
			Tensor2D v2d = wv.forward(input);

			Tensor2D kt = transpose(k2d);
			Tensor2D scores = matmul(q2d, kt);

			for (auto& val : scores.data) val *= scale;

			Tensor2D msk = causal_mask(T);
			for (int i = 0; i < T; ++i) {
				for (int j = 0; j < T; ++j) {
					scores(i, j) += msk(i, j);
				}
			}

			softmax_inplace(scores);
			scores = attn_dropout.forward(scores);

			Tensor2D attn_out = matmul(scores, v2d);
			Tensord2D out2d = wo.forward(attn_out);

			out2d = resid_dropout.forward(out2d);

			for (int t = 0; t < T; ++t) {
				for (int d = 0; d < dim; ++d) {
					output(b, t, d) = out2d(t, d);
				}
			}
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

	for (auto& val : input.dat) {
		val = static_cast<float>(rand()) / RAND_MAX;
	}

	SingleHeadAttention attn(dim, head_dim);
	Tensor3D output = attn.forward(input);

	std::cout << "Output Shape: (" << output.batch ", " << output.seq_len << ", " << output.dim << ")" ;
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

	Dropout attn_dropout, resid_output;

	MultiHeadAttention(int d, int nh_q, int nh_kv = -1, float dropout = 0.1f, int msl = 32768)
		: dim(d), head_dim(d / nh_q), max_seq_len(msl),
		num_heads_q(nh_q), num_heads_kv(nh == -1 ? nh_q : nh_kv), num_rep(nh_q / (nh_kv == -1 ? nh_q : nh_kv)),
		wo(nh_q * (d / nh_q), d),
		attn_dropout(dropout),
		resid_dropıut(dropout) {
		for (int i = 0; i < num_heads_q; ++i) {
			wq_heads.emplace_back(d, head_dim);
		}

		for (int i = 0; i < num_heads_kv; ++i) {
			wk_heads.emplace_back(d, head_dim);
			wv_heads.emplace_back(d, head_dim);
		}
	}

	Tensor3D forward(const Tensor3D& x) {
		int B = x.batch;
		int T = x.seq_length;
		int D = x.dim;

		Tensor3D output(B, T , dim);
		float scale = 1.0f / std::sqrt(static_cast<float>(head_dim));

		for (int b = 0; b < B; ++b) {
			Tensor2D input(T, D);
			for (int t = 0; t < T; ++t) {
				for (int d = 0; d < D; ++d) {
					input(t, d) = x(b, t, d);
				}
			}

			std::vector<Tensor2D>, qs, ks, vs;

			for (auto& wq : wq_heads) {
				qs_push_back(wq.forward(input));
			}

			for (int i = 0; i < num_heads_kv; ++i) {
				ks.push_back(wk[i].forward(input));
				vs.push_back(wv[i].forward(input));
			}

			std::vector<Tensor2D> attn_outputs;

			for (int i = 0; i < num_heads_q; ++i) {
				int kv_i = i / num_rep;

				Tensor2D q = qs[i];
				Tensor2D k = ks[i];
				Tensor2D v = vs[i];

				Tensor2D kt = transpose(k);
				Tensor2D scores = matmul(q, kt);
				for (auto& val : scores.data) val *= scale;

				Tensor2D mask = causal_mask(T);
				for (int i = 0; i < T; ++i) {
					for (int j = 0; j < T; ++j) {
						scores(i, j) = mask(i, j);
					}
				}

				softmax_inplace(scores);
				scores = attn_dropout.forwad(scores);

				Tensor2D attn_out = matmul(scores, v);
				attn_outputs.push_back(attn_out);
			}

			/*
				Input: Attention Heads (attn_outputs)
				attn_outputs[0] =    // Head 0
				[ 1  2  3  4 ]        // Token 0
				[ 5  6  7  8 ]        // Token 1

				attn_outputs[1] =    // Head 1
				[ 10 11 12 13 ]
				[ 14 15 16 17 ]

				attn_outputs[2] =    // Head 2
				[ 20 21 22 23 ]
				[ 24 25 26 27 ]

				Output: concat
				concat =            // Shape: [2, 12]
				[  1  2  3  4   10 11 12 13   20 21 22 23 ]   // Token 0
				[  5  6  7  8   14 15 16 17   24 25 26 27 ]   // Token 1
			*/
			Tensor concat(T, head_dim * num_heads_q);
			for (int t = 0; t < T; ++t) {
				for (int h = 0; h < num_heads_q; ++h) {
					for (int d = 0; d < head_dim; ++d) {
						concat(t, h * head_dim + d) = attn_outputs[h](t, d);
					}
				}
			}

			Tensor2D out2d = wo.forwad(concat);
			out2d = resid_dropout.forward(out2d);

			for (int t = 0; t < T; ++t) {
				for (int d = 0; d < dim; ++d) {
					output(b, t, d) = out2d(t, d);
				}
			}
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
	int dim, head_dim, max_seq_len;
	int num_heads_q;

	Linear2D wq, wk, wv, wo;
	Dropout attn_dropout, resid_dropout;

	MultliQueryAttention(int d, int hd, iny nhq, float dropout = 0.1f, int msl= 32768)
		: dim(d), head_dim(hd), max_seq_len(msl),
		 num_heads_q(nhq),
		wq(d, nhq * hd), wk(d, hd), wv(d, hd), wo(nhq * hd, d),
		attn_dropout(dropout), resid_dropout(dropout) {}


	Tensor3D forward(const Tensor3D& x) {
		int B = x.batch;
		int T = x.seq_length;
		int D = x.dim;

		Tensor3D output(B, T, dim);
		float scale = 1.0f / std::sqrt(static_cast<float>(head_dim));

		for (int b = 0; b < B; ++b) {
			Tensor2D input(T, D);
			for (int t = 0; t < T; ++t) {
				for (int d = 0; d < D; ++d) {
					input(t, d) = x(b, t, d);
				}
			}

			Tensor2D q_proj = wq.forward(input); // [T, num_heads_q * head_dim]
			Tensor2D k_proj = wk.forward(input); // [T, head_dim]
			Tensor2D v_proj = wv.forward(input); // [T, head_dim]

			std::vector<Tensor2D> xq(num_heads_q, Tensor2D(T, head_dim));
			for (int h = 0; h < num_heads_q; ++h) {
				for (int t = 0; t < T; ++t) {
					for (int d = 0; d < head_dim; ++d) {
						xq[h](t, d) = q_proj(t, h * head_dim + d);
					}
				}
			}

			std::vector<Tensor2D> attn_out(num_head, Tensor2D(T, head_dim));

			for (int h = 0; h < num_heads_q; ++h) {
				Tensor2D scores(T, T);

				void compute_masked_attention_scores_inplace(
					const Tensor2D& query,    // shape: [T, head_dim]
					const Tensor2D& key,      // shape: [T, head_dim]
					Tensor2D& scores,         // shape: [T, T] (output)
					float scale
				) {
					int T = query.rows;
					int head_dim = query.cols;

					for (int i = 0; i < T; ++i) {
						for (int j = 0; j < T; ++j) {
							float dot = 0.0f;
							for (int d = 0; d < head_dim; ++d) {
								dot += query(i, d) * key(j, d);
							}

							scores(i, j) = dot * scale + (j > i ? -1e9f : 0.0f);
						}
					}
				}

				compute_masked_attention_scores_inplace(xq, k_proj, scores, scale);
				softmax_inplace(scores);

				scores = attn_dropout.forward(scores);
				attn_out[h] = matmul(scores, v_proj);
			}

			Tensor2D concat(T, head_dim * num_heads_q);
			for (int t = 0; t < T; ++t) {
				for (int h = 0; h < num_heads_q; ++h) {
					for (int d = 0; d < head_dim; ++d) {
						concat(t, h * head_dim + d) = attn_out[h](t, d);
					}
				}
			}

			concat = wo.forward(concat);
			concat = resid_dropout.forward(concat);

			for (int t = 0; t < T; ++t) {
				for (int d = 0; d < dim; ++d) {
					output(b, t, d) = concat(t, d);
				}
			}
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
    int num_heads_q = 4; // total dim = head_dim * num_heads_q = 32

    Tensor3D input(batch_size, seq_len, dim);
    for (int b = 0; b < batch_size; ++b) {
        for (int t = 0; t < seq_len; ++t) {
            for (int d = 0; d < dim; ++d) {
                input(b, t, d) = static_cast<float>((b * 100 + t * 10 + d) % 13); // just a pattern
            }
        }
    }

    MultiQueryAttention mqa(dim, head_dim, num_heads_q);
    Tensor3D output = mqa.forward(input);

    std::cout << "Output[0][0][0] = " << output(0, 0, 0) << std::endl;
    std::cout << "Output[1][2][5] = " << output(1, 2, 5) << std::endl;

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
	int dim, head_dim, max_seq_len;
	int num_heads_q, num_heads_kv, num_rep;

	Linear2D wq, wk, wv, wo;
	Dropout attn_dropout, resid_dropout;

	GroupedQueryAttention(int d, int hd, int nhq, int nhkv = -1, float dropout = 0.1f, int msl = 32768)
		: dim(d), head(dim), max_seq_len(msl),
			num_heads_q(nhq), num_heads_kv(nhkv > 0 ? nhkv : nhq), num_rep(nhq / (nhkv > 0 ? nhkv : nhq)),
			wq(d, nhq * hd), wk(d, num_heads_kv * hd), wv(d, num_heads_kv * hd), wo(nhq * hd, d),
			attn_dropout(dropout), resid_dropout(dropout) {}

	Tensor3D forward(const Tensor3D& x) {
		int B = x.batch;
		int T = x.seq_length;
		int D = x.dim;

		Tensor3D output(B, T ,D);

		for (int b = 0; b < B; ++b) {
			Tensor2D input(T, D);
			for (int t = 0; t < T; ++t) {
				for (int d = 0; d < D; ++d) {
					input(t, d) = x(b, t, d);
				}
			}

			Tensor2D q_proj = wq.forward(input);
			Tensor2D k_proj = wk.forward(input);
			Tensor2D v_proj = wv.forward(input);

			std::vector<Tensor2D> q_heads(num_heads_q, Tensor2D(T, head_dim));
			for (int h = 0; h < num_heads_q; ++h) {
				for (int t = 0; t < T; ++t) {
					for (int d = 0; d < D; ++d) {
						q_heads[i](t, d) = q_proj(t, h * head_dim + d);
					}
				}
			}

			std::vector<Tensor2D> k_heads(num_heads_kv, Tensor2D(T, head_dim));
			std::vector<Tensor2D> v_heads(num_heads_kv, Tensor2D(T, head_dim));
			for (int h = 0; h < num_heads_kv; ++h) {
				for (int t = 0; t < T; ++t) {
					for (int d = 0; d < D; ++d) {
						k_heads[i](t, d) = k_proj(t, h * head_dim + d);
						v_heads[i](t, d) = v_proj(t, h * head_dim + d);
					}
				}
			}

			std::vector<Tensor2D> attn_out(num_headsq, Tensor2D(T, head_dim));f
			for (int h = 0; h < num_heads_q; ++h) {
				int kh = h / num_rep; // Group index

				Tensor2D& q = q_heads[h];
				Tensor2D& k = k_heads[kh];
				Tensor2D& v = v_heads[kh];

				Tensor2D scores(T, T);
				for (int i = 0; i < T; ++i) {
					for (int j = 0; j < T; ++j) {
						float dot = 0.0f;
						for (int d = 0; d < head_dim; ++d) {
							dot += q(i, d) * k(j, d);
						}

						scores(i, j) = dot * scale + (j > i ? -1e9f : 0.0f);
					}
				}

				softmax_inplace(scores);
				scores = attn_droupout.forward(scores);
				attn_out[h] = matmul(scores, v);
			}

			Tensor2D concat(T, head_dim * num_heads_q);
			for (int t = 0; t < T; ++t) {
				for (int h = 0; h < num_heads_q; ++h) {
					for (int d = 0; d < head_dim; ++d) {
						concat(t, h * head_dim) = attn_out[h](t, d);
					}
				}
			}

			concat = wo.forward(concat);
			concat = resid_dropout.forward(concat);

			for (int t = 0; t < T; ++t) {
				for (int d = 0; d < dim; ++d) {
					output(b, t, d) = concat(t, d);
				}
			}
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
    int num_heads_q = 4; // total dim = head_dim * num_heads_q = 32
    int num_heads_kv = 2;

    Tensor3D input(batch_size, seq_len, dim);
    for (int b = 0; b < batch_size; ++b) {
        for (int t = 0; t < seq_len; ++t) {
            for (int d = 0; d < dim; ++d) {
                input(b, t, d) = static_cast<float>((b * 100 + t * 10 + d) % 13); // just a pattern
            }
        }
    }

    GroupedQueryAttention gqa(dim, head_dim, num_heads_q, num_heads_kv);
    Tensor3D output = gqa.forward(input);

    std::cout << "Output[0][0][0] = " << output(0, 0, 0) << std::endl;
    std::cout << "Output[1][2][5] = " << output(1, 2, 5) << std::endl;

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

Tensor2D precompute_freqs_cis(int dim, int seq_len, float theta = 100000.0f) {
	assert(dim % 2 == 0);

	Tensor2D freqs(seq_len, dim);

	for (int i = 0; i < dim / 2; ++i) {
		float exponent = static_cast<float>(i * 2) / dim;
		float inv_theta = 1.0f / std::pow(theta, exponent);

		for (int t = 0; t < seq_len; ++t) {
			float angle = t * inv_theta;

			freqs(t, 2 * i) = std::cos(angle);
			freqs(t, 2 * i + 1) = std::sin(angle);
		}
	}

	return freqs;
}

void apply_rotary_emb_inplace(
	const Tensor3D& xq,             // [B, S_new, D]
	const Tensor3D& xk,             // [B, S_new, D]
	const Tensor2D& freqs_cis,      // [max_seq_len, 2*(D/2)] (cos, sin interleaved per pair)
	Tensor3D& out_q,                // [B, S_new, D]
	Tensor3D& out_k                 // [B, S_new, D]
) {
	assert(xq.batch == xk.batch);
	assert(xq.seq_length == xk.seq_length);
	assert(xq.dim == xk.dim);
	assert(xq.dim % 2 == 0);

	const int B = xq.batch;
	const int S = xq.seq_length;
	const int D = xq.dim;

	const max_post = freqs_cis.rows;
	const int freqs_cols = freqs_cis.cols;

	if (start_pos < 0 || start_pos + S > max_pos) {
		throw std::runtime_error("apply_rotary_emb_window: freqs_cis position window out of range");
	}

	if (freqs_cols != D) {
		throw std::runtime_error("apply_rotary_emb_window: freqs_cis.cols must match D (cos, sin pairs)");
	}

	if (out_q.batch != B || out_q.seq_len != S || out_q.dim != D ||
		out_k.batch != B || out_k.seq_len != S || out_k.dim != D) {
		throw std::runtime_error("apply_rotary_emb_window: out of shapes must match xq/xk");
	}

	for (int b = 0; b < B; ++b) {
		for (int t_local = 0; t_local < S; ++t_local) {
			const int t_abs = start_pos + t_local;

			for (int d = 0; d < D; d += 2) {
				float q_re = xq(b, t_local, d);
				float q_im = xq(b, t_local, d + 1);

				float k_re = xq(b, t_local, d);
				float k_im = xq(b, t_local, d + 1);

				float c = freqs_cis(t_abs, d);
				float s = freqs_cis(t_abs, d + 1);

				float rq_re = q_re * c - q_im * s;
				float rq_im = q_re * s + q_im * c;

				float rk_re = k_re * c - k_im * s;
				float rk_im = k_re * s + k_im * c;

				out_q(b, t_local, d) = rq_re;
				out_q(b, t_local, d + 1) = rq_im;

				out_k(b, t_local, d) = rk_re;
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

struct MultiHeadLatentAttention {
	int dim, head_dim, max_seq_len;
	int num_heads, d_rope;

	Linear2D w_dq, w_dkv;
	Linear2D w_uq, w_uk, wuv;
	Linear2D w_qr, w_kr;
	Linear2D w_out;

	float scale;

	Dropout attn_dropout, resid_dropout;

	Tensor2D freq_cis;

	Tensor3D cache_kv, cache_kr;

	MultiHeadLatentAttention(int d,int hd,int nh=8,int dc_q_=64,int dc_kv_=64,int dr=32,float dropout_rate=0.0,int msl=512,int max_batch_size=32)
        : dim(d), head_dim(hd), num_heads(nh), d_rope(dr), max_seq_len(msl), dc_q(dc_q_), dc_kv(dc_kv_),
          w_dq(d,dc_q), w_dkv(d,dc_kv), w_uq(dc_q,nh*hd), w_uk(dc_kv,nh*hd), w_uv(dc_kv,nh*hd),
          w_qr(dc_q,nh*dr), w_kr(d,dr), w_out(nh*hd,d),
          scale(1.0f/std::sqrt(hd+dr)),
          attn_dropout(dropout_rate), resid_dropout(dropout_rate),
          cache_kv(max_batch_size,msl,dc_kv), cache_kr(max_batch_size,msl,dr)
          {}

	Tensor3D forward(const Tensor3D& x, const Tensor3D* key_value_states = nullptr, const Tensor3D* mask = nullptr, bool use_cache = false, int start_pos = 0) {
		int B = x.batch;
		int L = x.seq_len;

		Tensor3D c_q(B, L, dc_q);
		for (int b = 0; b < B; ++b) {
			for (int l = 0; l < L; ++l) {
				Tensor2D inp(1, dim);
				for (int i = 0; i < dim; ++i) {
					input(0, i) = x(b, l, i);
				}

				Tensor2D out = w_dq.forward(inp);
				for (int i = 0; i < dim; ++i) {
					c_q(b, l, i)= out(0, i);
				}
			}
		}

		Tensor3D x_q(B, L, num_heads * head_dim);
		Tensor3D x_qr(B, L, num_heads * d_rope);
		for (int b = 0; b < B; ++b) {
			for (int l = 0; l < L; ++l) {
				Tensor2D inp(1, dc_q);
				for (int i = 0; i < dc_q; ++i) {
					inp(0, i) = c_q(b, l, i);
				}

				Tensor2D uq = w_uq.forward(inp);
				for (int i = 0; i < num_heads * head_dim; ++i) {
					x_q(b, l , i) = uq(0, i);
				}

				Tensor2D qr = w_qr.forward(inp);
				for (int i = 0; i < num_heads * head_dim; ++i) {
					x_qr(b, l , i) = qr(0, i);
				}
			}
		}

		bool is_cross_attention = key_value_states != nullptr;
		const Tensor3D& kv_inputs = is_cross_attention  ? *key_value_states : x;
		int KV_len = kv_inputs.seq_len;

		Tensor3D c_kv(B, KV_len, dc_kv);
		for (int b = 0; b < B; ++b) {
			for (int l = 0; l < L; ++l) {
				Tensor2D inp(1, dim);
				for (int i = 0; i < dim; ++i) {
					inp(0, i) = kv_inputs(b, l, i);
				}

				Tensor2D kv = w_dkv.forward(inp);
				for (int i = 0; i < dc_kv; ++i) {
					c_kv(b, l, i) = kv(0 ,i);
				}
			}
		}

		if (use_cache) {
			if (start_pos + KV_len > cache_kv.seq_len) {
			    throw std::runtime_error("KV cache write out of bounds");
			}

			for (int b = 0; b < B; ++b) {
				for (int l = 0; l < KV_len; ++l) {
					for (int d = 0; d < dc_kv; ++d) {
						cache_kv(b, start_pos + l, d) = c_kv(b, l, d);
					}
				}
			}

			c_kv = Tensor3D(B, start_pos + KV_len, dc_kv);
			for (int b = 0; b < B; ++b) {
				for (int l = 0; l < start_pos + KV_len; ++l) {
					for (int d = 0; d < dc_kv; ++d) {
						c_kv(b, l, d) = cache_kv(b, l, d);
					}
				}
			}

			for (int b = 0; b < B; ++b) {
				for (int l = 0; l < KV_len; ++l) {
					Tensor2D inp(1, dim);
					for (int i = 0; i < dim; ++i) {
						inp(0, i) = kv_inputs(b, l, i);
					}

					Tensor2D kr = w_kr.forward(inp);
					for (int i = 0; i < d_rope; ++i) {
						cache_kr(b, start_pos + l, i) = kr(0, i);
					}
				}
			}
		}

		Tensor3D x_k(B, c_kv.seq_len, num_heads * head_dim);
		Tensor3D x_v(B, c_kv.seq_len, num_heads * head_dim);

		for (int b = 0; b < B; ++b) {
			for (int l = 0; l < c_kv.seq_len; ++l) {
				Tensor2D inp(1, dc_kv);
				for (int i = 0; i < dc_kv; ++i) {
					inp(0, i) = c_kv(b, l, i);
				}

				Tensor2D uk = w_uk.forward(inp);
				Tensor2D uv = w_uv.forward(inp);

				for (int i = 0; i < num_heads * head_dim; ++i) {
					x_k(b, l, i) = uk(0, i);
					x_v(b, l ,i) = uv(0, i);
				}
			}
		}

		Tensor3D x_kr(B, c_kv.seq_len, d_rope);
		for (int b = 0; b < B; ++b) {
			for (int l = 0; l < c_kv_seq_len; ++l) {
				for (int i = 0; i < d_rope; ++i) {
					x_kr(b, l, i) = cache_kr(b, l, i);
				}
			}
		}

		apply_rotary_emb_inplace(xq_r, x_kr, freq_cis, xq_r, x_kr);

		Tensor3D x_q_cat(B, L, num_heads * (head_dim + d_rope));
		for (int b = 0; b < B; ++b) {
			for (int l = 0; l < L; ++l) {
				for (int h = 0; h < num_heads; ++h) {
					for (int d = 0; d < head_dim; ++d) {
						x_q_cat(b, l, h * (head_dim + d_rope) + d) = x_q(b, l, h * head_dim + d);
					}

					for (int d = 0; d < d_rope; ++d) {
						x_q_cat(b, l, h * (head_dim + d_rope) + head_dim + d) = x_qr(b, l, h * head_dim + d);
					}
				}
			}
		}

		Tensor3D x_k_cat(B, c_kv.seq_len, num_heads * (head_dim + d_rope));
		for (int b = 0; b < B; ++b) {
			for (int l = 0; l < c_kv.seq_len; ++l) {
				for (int h = 0; h < num_heads; ++h) {
					for (int d = 0; d < head_dim; ++d) {
						x_k_cat(b, l, h * (head_dim + d_rope) + d) = x_k(b, l, h * head_dim + d);
					}

					for (int d = 0; d < d_rope; ++d) {
						x_k_cat(b, l, h * (head_dim + d_rope) + head_dim + d) = x_kr(b, l, d);
					}
				}
			}
		}

		for (int i = 0; i < B * L * num_heads * (head_dim + d_rope); ++i) {
			x_q_cat.data[i] *= scale;
		}

		Tensor3D attn(B, L, c_kv.seq_len * num_heads);
		for (int b = 0; b < B; b++) {
			for (int h = 0; h < num_heads; ++h) {
				for (int i = 0; i < L; ++i) {
					for (int j = 0; j < c_kv.seq_len; ++j) {
						float sum = 0.0f;
						for (int d = 0; d < head_dim + d_rope; ++d) {
							sum += x_q_cat(b, i, h * (head_dim + d_rope) + d) * x_k_cat(b, j, h * (head_dim + d_rope) + d);
						}

						attn(b, i, j * h) = sum;
					}
				}
			}
		}

		Tensor3D attn_mask = (mask != nullptr) ? *mask : causal_mask(1, c_kv.seq_len);
		for (int b = 0; b < B; ++b) {
			for (int i = 0; i < L; ++i) {
				for (int j = 0; j < c_kv.seq_len; ++j) {
					attn(b, i, j) += attn_mask(0, i, j);
				}
			}
		}

		Tensor3D attn_soft = softmax(attn);
		attn_soft = attn_dropout.forward(attn_soft);

		Tensor3D attn_out(B, L, num_heads * head_dim)
		for (int b = 0; b < B; ++b) {
			for (int h = 0; h < num_heads; ++h) {
				for (int i = 0; i < L; ++i) {
					for (int d = 0; d < head_dim; ++d) {
						float sum = 0.0f;
						for (int j = 0; j < c_kv.seq_len; ++j) {
							sum += attn_soft(b, i, j * h) * x_v(b, j, h * head_dim + d);
						}

						attn_out(b, i, h * head_dim + d) = sum;
					}
				}
			}
		}

		Tensor3D final_out(B, L, dim);
		for (int b = 0; b < B; ++b) {
			for (int l = 0; l < L; ++l) {
				Tensor2D inp(1, num_heads * head_dim);
				for (int i = 0; i < num_heads * head_dim; ++i) {
					inp(0, i) = attn_out(b, l, i);
				}

				Tensor2D o = w_out.forward(inp);
				for (int i = 0; i < dim; ++i) {
					final_out(b, l, i) = o(0, i);
				}
			}
		}

		final_out = resid_dropout.forward(final_out);
		return final_out;
	}
}
```
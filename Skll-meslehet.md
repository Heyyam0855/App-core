# Böyük Həcmli Məlumatların (10 Petabayt) Kiçik Yaddaşlara (256 GB) Sığdırılması Üsulları

## Niyə görə BƏLİ? (Hiyləgər üsullarla mümkündür)

İndi gələk sizin "mikro və nano kod" dediyiniz məntiqə. Düzgün yanaşma ilə bunu etməyin 3 fərqli yolu var:

### 1. Prosedural Generasiya ("Riyazi Toxum" üsulu)
Məsələn, *No Man's Sky* adlı bir oyun var. Oyunun içində 18 kentilyon fərqli planet, nəhəng bir kainat var. O kainatın bütün məlumatlarını data kimi yazsaq, bəlkə də 10 Petabaytdan çox yer tutardı. Amma oyunun ölçüsü cəmi **10-15 GB-dır!** 
Necə? Çünki yaradıcılar planetləri bir-bir yaddaşa yazmayıblar. Onlar sizin dediyiniz o "nano kodları" (riyazi tənlikləri) yazıblar. Kompyuteriniz o kodu oxuduqca planeti anında, yoxdan yaradır. Yəni, əgər o 10 Petabayt məlumat riyazi bir ardıcıllıqdırsa, onun cəmi **1 meqabaytlıq** bir kodla da ifadə etmək olar. Yaddaşda sadəcə kod qalır, məlumat ehtiyac olduqca o koddan "doğulur".

### 2. Həddindən artıq təkrarlanan məlumat (Sıxlaşdırma/Zip)
Əgər o 10 Petabaytlıq məlumatın çox böyük hissəsi eyni şeyin təkrarıdırsa (məsələn, milyardlarla sıfırlar və birlər qrupu), müasir arxivləşdirmə alqoritmləri deyəcək ki: *"Bunu milyon dəfə yazmaq əvəzinə, bura bir qeyd buraxıram ki, bu simvol 1 trilyon dəfə təkrarlanır."* Beləliklə, o nəhəng data 256 GB-a asanlıqla sığa bilər.

### 3. Süni İntellektdə "Quantization" (Budama və Kiçiltmə)
Bugünkü Süni İntellekt mühəndisləri tam da sizin düşündüyünüz şeyi edirlər! Məsələn, çox ağıllı bir AI modelinin 100 GB yer tutduğunu fərz edək. Mühəndislər onun "beynindəki" o kəsrli rəqəmləri (məs: 0.123456) qısaldırlar (məs: 0.1). Buna *Quantization* deyilir. Düzdür, 10 Petabaytı 256 GB-a qədər (təxminən 40.000 dəfə kiçiltmək) sıxmaq modeli tamamilə "axmaqlaşdırar", amma gələcəkdə "1-bit AI" texnologiyaları ilə çox nəhəng modelləri çox kiçik yaddaşlara yerləşdirmək mümkün olacaq.

---

**Xülasə:**
Əgər o məlumat "xalis və unikal İnformasiyadırsa" - Xeyr, 256 GB-a sığmaz. Amma o məlumat hər hansı bir məntiqə, qanunauyğunluğa əsaslanırsa - Bəli, sizin dediyiniz kimi çox kiçik "kodlara (alqoritmlərə)" bölərək, məlumatın özünü yox, "məlumatı yaradan xəritəni" 256 GB yaddaşa asanlıqla sığışdırmaq mümkündür!

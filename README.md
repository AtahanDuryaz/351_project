# Derleyici Optimizasyon Geçişleri — Sabit Katlama ve Sabit Yayılımı

Lex ve Yacc ile C'de yazılmış iki klasik derleyici optimizasyon geçişi. Kaynak program ayrıştırılıyor, sözdizim ağacı üzerinde optimizasyon uygulanıyor ve sadeleştirilmiş hâli yazdırılıyor.

## Geçişler

**Sabit katlama (constant folding).** Değeri derleme zamanında belli olan ifadeler hesaplanıp yerlerine sonuçları yazılıyor. Böylece çalışma zamanında yapılacak işlem sayısı azalıyor: `3 * 4 + 2` biçimindeki bir ifade, program koşmadan önce `14` hâline geliyor.

**Sabit yayılımı (constant propagation).** Bir değişkenin değeri derleme zamanında biliniyorsa, sonraki kullanımlarında değişken yerine doğrudan o değer konuyor. `a = 5` atamasından sonra gelen `b = a + 1` ifadesi `b = 5 + 1` olarak yeniden yazılıyor — ve bu, sabit katlamanın önünü açtığı için iki geçiş birlikte çalıştığında etki birikiyor.

## Yapı

Her geçiş kendi içinde tam bir ayrıştırıcı. İkisi de `project/` altında ayrı klasörlerde duruyor ve aynı dosya düzenini paylaşıyor:

`lexx.l` — Lex sözcük çözümleyici tanımı; girdiyi belirteçlere (tanımlayıcı, sayı, operatör) ayırıyor
`yacc.y` — Yacc gramer tanımı; optimizasyon mantığı ayrıştırma sırasında semantik eylemlerin içinde çalışıyor
`lex.yy.c`, `y.tab.c`, `y.tab.h` — Lex ve Yacc'ın ürettiği C kaynakları
`input.txt` — örnek girdi programı
`run.sh` — derleme ve çalıştırma betiği
`myProgram` — derlenmiş ikili

## Çalıştırma

    cd project/constant_folding
    ./run.sh

Betik lex ve yacc'ı çalıştırıp üretilen C kaynaklarını derliyor, ardından programı `input.txt` üzerinde koşturuyor. Sabit yayılımı için aynısını `project/constant_propagation` altında tekrarla.

## Gereksinimler

`flex` (veya `lex`) · `bison` (veya `yacc`) · `gcc`

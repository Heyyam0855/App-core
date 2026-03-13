# Cmd.exe Əsas 50 Əmri (Keywords)

Bu faylda Windows əməliyyat sisteminin Command Prompt (`cmd.exe`) vasitəsilə ən çox istifadə olunan, həm daxili (internal), həm də xarici (external) 50 təməl əmrin siyahısı və qısa izahı verilmişdir.

## Naviqasiya və Qovluq (Directory) Əməliyyatları
1. `cd` (və ya `chdir`) - Cari qovluğu dəyişir (Change Directory).
2. `dir` - Cari qovluqdakı faylların və alt qovluqların siyahısını göstərir.
3. `md` (və ya `mkdir`) - Yeni qovluq yaradır (Make Directory).
4. `rd` (və ya `rmdir`) - Boş qovluğu silir (Remove Directory).
5. `tree` - Qovluq strukturunu vizual (ağac kimi) göstərir.
6. `pushd` - Cari qovluğu yadda saxlayaraq başqa qovluğa keçir.
7. `popd` - `pushd` vasitəsilə yadda saxlanılan qovluğa geri qayıdır.

## Fayl Əməliyyatları
8. `copy` - Bir və ya bir neçə faylı başqa qovluğa kopyalayır.
9. `xcopy` - Qovluqları, alt qovluqları və faylları ətraflı şəkildə kopyalayır.
10. `robocopy` - Daha sürətli və qabaqcıl (advanced) kopyalama əmridir.
11. `move` - Faylı və ya qovluğu başqa yerə köçürür (Cut və Paste funksiyası).
12. `del` (və ya `erase`) - Bir və ya bir neçə faylı silir.
13. `ren` (və ya `rename`) - Faylın və ya qovluğun adını dəyişir.
14. `type` - Mətn faylının (.txt və s.) məzmununu ekranda göstərir.
15. `attrib` - Faylın və ya qovluğun atributlarını (gizli, oxunmaq üçün, sistem faylı) dəyişir və ya göstərir.
16. `find` - Mətn faylında xüsusi söz və ya simvolları axtarır.
17. `findstr` - Daha mürəkkəb mətn axtarışları edir (Regular Expressions dəstəkləyir).
18. `fc` (və ya `comp`) - İki faylın məzmununu müqayisə edir və fərqləri göstərir.
19. `sort` - Məlumatları/mətnləri əlifba sırası ilə düzür.
20. `assoc` - Fayl uzantılarının (extension) proqramlarla əlaqəsini göstərir.

## Sistem və Məlumat Əmrləri
21. `cls` - Ekranı (konsolu) təmizləyir (Clear Screen).
22. `exit` - Command Prompt pəncərəsini bağlayır və ya skripti dayandırır.
23. `help` - Əmrlər haqqında kömək məlumatı və siyahı verir (`help cd` kimi istifadə edə bilərsiniz).
24. `systeminfo` - Kompüterin donanımı (hardware) və əməliyyat sistemi haqqında ətraflı məlumat verir.
25. `tasklist` - Hazırda arxa planda işləyən bütün proqram və proseslərin siyahısını göstərir.
26. `taskkill` - İşləyən prosesi və ya proqramı məcburi bağlayır (PID və ya adla).
27. `shutdown` - Kompüterin söndürülməsi, yenidən başladılması (Restart) üçün istifadə olunur.
28. `logoff` - Cari istifadəçi hesabından (sessiyasından) çıxır.
29. `ver` - Windows əməliyyat sisteminin tam versiyasını göstərir.
30. `date` - Sistem gününü/tarixini göstərir və ya dəyişir.
31. `time` - Sistem saatını göstərir və ya dəyişir.

## Şəbəkə (Network) Əmrləri
32. `ipconfig` - Şəbəkə, IP ünvanı, Subnet Mask və Gateway məlumatlarını göstərir.
33. `ping` - Verilmiş IP ünvanı və ya saytla əlaqəni (internet paketini) yoxlayır.
34. `tracert` - Şuranın/saytın serverinə qədər keçilən router/qovşaq (hop) yollarını izləyir.
35. `netstat` - Aktiv şəbəkə bağlantılarını, portları və statistikaları siyahıya alır.
36. `nslookup` - Domen adından IP ünvanını və ya tərsinə, DNS məlumatlarını tapır.
37. `arp` - ARP (Address Resolution Protocol) cədvəlini idarə edir və göstərir.
38. `getmac` - Kompüterdəki şəbəkə kartlarının MAC ünvanlarını göstərir.

## Disk Əməliyyatları
39. `chkdsk` - Diskin vəziyyətini yoxlayır, səhvləri və zədəli sektorları (Bad Sector) təmir edir.
40. `diskpart` - Diskləri, bölmələri və həcmləri (volumes) idarə etmək üçün inkişaf etmiş alətdir.
41. `format` - Diski, flaş kartı və ya yaddaşı format edir (Bütün məlumatları silir).
42. `vol` - Diskin (volume) adını və seriya nömrəsini göstərir.
43. `label` - Diskin adını (label) dəyişir.
44. `cipher` - NTFS fayl sistemində məlumatları şifrələmək və ya boş sahəni tam silmək üçün istifadə olunur.

## Konsolun Görünüşü və Skriptləşdirmə
45. `color` - Command Prompt-un arxa plan və yazı rəngini dəyişir (`color 0A` kimi).
46. `title` - Pəncərənin üstündəki başlığı dəyişir.
47. `prompt` - `C:\>` şəklində görünən əmr sətrinin xarici görünüşünü fərdiləşdirir.
48. `echo` - Ekrana mətn/mesaj yazdırır. Mətnləri fayla yönləndirmək üçün (`echo salam > test.txt`) də istifadə olunur.
49. `set` - Sistemdəki ətraf mühit dəyişənlərini (Environment Variables) göstərir və ya müvəqqəti təyin edir.
50. `pause` - Skript (`.bat`) fayllarının icrasında prosesi dayandırır və "davam etmək üçün istənilən klavişə basın" mesajı verir.

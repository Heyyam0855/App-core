# C/C++ Core Keywords & Functions Guide

Bu sənəd C və C++ dillərinin əsas açar sözlərini, daxili funksiyalarını və xüsusilə server (socket) proqramlaşdırmada istifadə olunan önəmli metodları cəmləyir. Gələcək kodlamalarda bu sənədi referans kimi istifadə edərək işinizi xeyli asanlaşdıra bilərsiniz.

## 1. Əsas Açar Sözlər (Keywords)

### C dilində Açar Sözlər:
- **Dəyişənlər və Veri Tipləri**: `int`, `char`, `float`, `double`, `void`, `short`, `long`, `signed`, `unsigned`
- **İdarəetmə Strukturları**: `if`, `else`, `switch`, `case`, `default`, `for`, `while`, `do`, `break`, `continue`, `goto`, `return`
- **Konstruksiyalar**: `struct`, `union`, `enum`, `typedef`
- **Yaddaş və Saxlama Sınıfları**: `auto`, `register`, `static`, `extern`, `const`, `volatile`, `sizeof`

### C++ dilində Əlavə Açar Sözlər (OOP & Modern C++):
- **Obyekt Yönümlü Proqramlaşdırma (OOP)**: `class`, `public`, `private`, `protected`, `virtual`, `override`, `final`, `this`, `friend`
- **Xətaların İdarəolunması**: `try`, `catch`, `throw`, `noexcept`
- **Yaddaş İdarəetməsi**: `new`, `delete`
- **Şablonlar və Ad Fəzaları**: `template`, `typename`, `namespace`, `using`
- **Modern C++ (C++11 və sonrası)**: `auto`, `constexpr`, `nullptr`, `decltype`

## 2. Müntəzəm İstifadə Olunan Funksiyalar (Standart Kitabxana)

### C Standart Kitabxanası:
- **Giriş/Çıxış (`stdio.h`)**: `printf`, `scanf`, `sprintf`, `fprintf`, `fopen`, `fclose`, `fread`, `fwrite`
- **Yaddaş İdarəetməsi (`stdlib.h`)**: `malloc`, `calloc`, `realloc`, `free`, `exit`, `atoi`
- **Sətirlər (Strings) (`string.h`)**: `strlen`, `strcpy`, `strcat`, `strcmp`, `memset`, `memcpy`
- **Riyaziyyat (`math.h`)**: `pow`, `sqrt`, `abs`, `sin`, `cos`

### C++ Standart Kitabxanası (STL):
- **Giriş/Çıxış (`<iostream>`)**: `std::cout`, `std::cin`, `std::cerr`, `std::endl`
- **Sətirlər (`<string>`)**: `std::string`, `length()`, `substr()`, `find()`, `append()`
- **Kolleksiyalar (Containers)**: 
  - `std::vector` (`push_back()`, `size()`, `clear()`)
  - `std::map`, `std::unordered_map`
  - `std::list`, `std::set`
- **Alqoritmlər (`<algorithm>`)**: `std::sort()`, `std::find()`, `std::reverse()`

## 3. Server və Şəbəkə (Socket) Funksiyaları
Server qurarkən həm Linux həm də Windows-da (Winsock) tez-tez istifadə olunan əsas funksiyalar:

- `socket()`: Yeni bir socket yaradır.
- `bind()`: Socketi müəyyən bir IP ünvanına və porta bağlayır (server tərəfində).
- `listen()`: Gələn bağlantıları dinləməyə (qəbul etməyə) başlayır (maksimum connection sayı təyin edilir).
- `accept()`: Gələn müştəri (client) bağlantısını qəbul edir və yeni bir socket ID qaytarır.
- `connect()`: Müştəri kimi başqa bir serverə (müəyyən IP və Port) bağlanmaq üçün istifadə olunur.
- `send()` / `write()`: Bağlanmış socket vasitəsilə məlumat (data) göndərir.
- `recv()` / `read()`: Bağlanmış socket vasitəsilə məlumat qəbul edir.
- `close()` / `closesocket()`: Açılmış socket bağlantısını bağlayır.

*Tip: Windows (Winsock2) üzərində şəbəkə kodlaması edərkən mütləq proqramın əvvəlində `WSAStartup()` və sonunda `WSACleanup()` funksiyalarını çağırmağı unutmayın.*

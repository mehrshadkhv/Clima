<div dir="rtl" align="right">

[English](README.md) | [فارسی](README.fa.md)

# Clima

[![فلاتر ۳٫۵۰٫۰](https://img.shields.io/badge/Flutter-3.50.0-02569B?logo=flutter&logoColor=white)](https://flutter.dev/)
[![دارت ۳٫۱۴٫۰](https://img.shields.io/badge/Dart-3.14.0-0175C2?logo=dart&logoColor=white)](https://dart.dev/)
[![مجوز MIT](https://img.shields.io/badge/License-MIT-22863A)](LICENSE)

Clima یک اپلیکیشن فلاتری برای دیدن وضعیت فعلی آب‌وهواست. می‌توانید هوای جایی را که هستید ببینید یا نام شهر دیگری را جست‌وجو کنید. کنار دما و آیکن وضعیت هوا، یک پیشنهاد کوتاه هم می‌بینید؛ مثلاً اینکه چه لباسی بپوشید.

## تصاویر برنامه

در تصویر اول، دمای شهر گلوب ۲۸ درجه است و برنامه پیشنهاد بستنی می‌دهد. با جست‌وجوی تهران، همان صفحه دمای ۲ درجه را نشان می‌دهد و این بار شال‌گردن و دستکش پیشنهاد می‌کند.

| وضعیت فعلی هوا | جست‌وجوی شهر | نتیجهٔ جست‌وجو |
| :---: | :---: | :---: |
| <img src="assets/screenshots/main_screen.png" alt="هوای ابری گلوب با دمای ۲۸ درجه" width="200"/> | <img src="assets/screenshots/choose_city_screen(1).png" alt="نام تهران در کادر جست‌وجوی شهر" width="200"/> | <img src="assets/screenshots/main_screen(1).png" alt="هوای ابری تهران با دمای ۲ درجه" width="200"/> |

<details>
<summary>آیکن برنامه، صفحهٔ شروع، نشانگر بارگذاری و کادر خالی جست‌وجو</summary>

| آیکن برنامه | شروع برنامه | دریافت اطلاعات | ورود نام شهر |
| :---: | :---: | :---: | :---: |
| <img src="assets/screenshots/Logo.png" alt="آیکن Clima در صفحهٔ اصلی اندروید" width="200"/> | <img src="assets/screenshots/splash_screen.png" alt="صفحهٔ شروع Clima" width="200"/> | <img src="assets/screenshots/loading_screen.png" alt="نشانگر بارگذاری هنگام دریافت اطلاعات آب‌وهوا" width="200"/> | <img src="assets/screenshots/choose_city_screen.png" alt="کادر خالی نام شهر و دکمهٔ Get Weather" width="200"/> |

</details>

## امکانات

- **آب‌وهوای موقعیت فعلی:** برنامه هنگام اجرا مختصات دستگاه را می‌گیرد و وضعیت فعلی هوا را از [OpenWeather](https://openweathermap.org/current) می‌خواند.
- **جست‌وجوی شهر:** روی آیکن شهر بزنید، نام شهر را وارد کنید و **Get Weather** را بزنید. نتیجه در صفحهٔ اصلی نمایش داده می‌شود.
- **بازگشت به موقعیت فعلی:** با زدن دکمهٔ فلش، برنامه دوباره مختصات دستگاه و آب‌وهوای همان نقطه را می‌گیرد.
- **نمایش خلاصهٔ وضعیت هوا:** نام شهر و دما به درجهٔ سلسیوس و بدون اعشار نمایش داده می‌شوند. آیکن بر اساس وضعیت هوا انتخاب می‌شود و متن پیشنهاد به دما بستگی دارد.

## معماری و ابزارها

برای مدیریت وضعیت هر صفحه از `StatefulWidget` و `setState` استفاده کردم. جابه‌جایی بین سه صفحه با `Navigator` انجام می‌شود. پروژه پکیج جداگانه‌ای برای مدیریت وضعیت ندارد و از دیتابیس محلی هم استفاده نمی‌کند.

در شروع برنامه، `LoadingScreen` اطلاعات آب‌وهوا را از `WeatherModel` می‌خواهد. این کلاس مختصات را از `Location` می‌گیرد و درخواست را به `NetworkHelper` می‌سپارد. `NetworkHelper` پاسخ را دریافت و داده‌های JSON را به ساختارهای دارت تبدیل می‌کند. نتیجه در `LocationScreen` نمایش داده می‌شود.

برای جست‌وجوی شهر، `CityScreen` فقط نام شهر را با `Navigator.pop` برمی‌گرداند. سپس `LocationScreen` از همان `WeatherModel` برای دریافت اطلاعات شهر جدید استفاده می‌کند.

<div dir="ltr" align="left">

```text
lib/
├── main.dart                  # نقطهٔ شروع برنامه و تم تیره
├── screens/
│   ├── loading_screen.dart    # دریافت اولیهٔ آب‌وهوا
│   ├── location_screen.dart   # نمایش و به‌روزرسانی وضعیت هوا
│   └── city_screen.dart       # ورود نام شهر
├── services/
│   ├── location.dart          # دریافت مختصات دستگاه
│   ├── networking.dart        # ارسال درخواست و پردازش پاسخ
│   └── weather.dart           # ساخت درخواست و انتخاب آیکن و پیام
└── utilities/
    └── constants.dart         # استایل‌های مشترک متن و کادر ورودی
```

</div>

### پکیج‌ها

نسخه‌های جدول از [pubspec.lock](pubspec.lock) گرفته شده‌اند. محدودیت نسخهٔ هر پکیج را می‌توانید در [pubspec.yaml](pubspec.yaml) ببینید.

| پکیج | نسخه | کاربرد |
| --- | --- | --- |
| [material_ui](https://pub.dev/packages/material_ui) | `1.14.0` | ویجت‌های متریال، تم و جابه‌جایی بین صفحات |
| [geolocator](https://pub.dev/packages/geolocator) | `14.2.0` | دریافت موقعیت دستگاه |
| [http](https://pub.dev/packages/http) | `1.7.0` | ارسال درخواست به OpenWeather |
| [flutter_spinkit](https://pub.dev/packages/flutter_spinkit) | `5.2.2` | انیمیشن بارگذاری `SpinKitDoubleBounce` |
| [cupertino_icons](https://pub.dev/packages/cupertino_icons) | `1.0.9` | در وابستگی‌ها تعریف شده، اما صفحه‌های فعلی از آیکن‌های متریال استفاده می‌کنند |

وابستگی‌های توسعه شامل `flutter_test` از SDK فلاتر و `flutter_lints` نسخهٔ `5.0.0` هستند.

## راه‌اندازی پروژه

### ۱. بررسی محیط توسعه

نسخه‌های مورد استفاده در این پروژه Flutter `3.50.0` و Dart `3.14.0` هستند. در `pubspec.yaml` محدودیت دارت `^3.8.0` است، اما نسخه‌های ثبت‌شده در فایل قفل به Dart `>=3.14.0 <4.0.0` و Flutter `>=3.47.0` نیاز دارند. برای اجرای برنامه روی اندروید، اینترنت و سرویس مکان‌یابی گوشی یا شبیه‌ساز را فعال کنید.

<div dir="ltr" align="left">

```sh
flutter doctor
flutter devices
```

</div>

### ۲. کلون کردن مخزن و نصب وابستگی‌ها

<div dir="ltr" align="left">

```sh
git clone https://github.com/mehrshadkhv/Clima.git
cd Clima
flutter pub get
```

</div>

### ۳. تنظیم کلید OpenWeather

از [پنل OpenWeather](https://home.openweathermap.org/api_keys) یک کلید شخصی بگیرید. در نسخهٔ محلی فایل [lib/services/weather.dart](lib/services/weather.dart)، مقدار ثابت `apiKey` را با کلید خودتان جایگزین کنید. این نسخه از برنامه کلید را مستقیماً از همین ثابت می‌خواند. تغییر مربوط به کلید را فقط روی سیستم خودتان نگه دارید و کامیت نکنید.

### ۴. اجرای برنامه

<div dir="ltr" align="left">

```sh
flutter run
```

</div>

اگر برنامه اجازهٔ دسترسی به موقعیت مکانی خواست، آن را تأیید کنید. اگر از شبیه‌ساز استفاده می‌کنید، قبل از اجرا یک موقعیت آزمایشی برایش تعیین کنید. برای امتحان کردن جست‌وجو، روی آیکن شهر بزنید، `Tehran` را وارد کنید و **Get Weather** را بزنید. دمایی که می‌بینید مربوط به زمان اجرای برنامه است و ممکن است با تصویر بالا فرق داشته باشد.

## مجوز

این پروژه با [مجوز MIT](LICENSE) منتشر شده است.

</div>

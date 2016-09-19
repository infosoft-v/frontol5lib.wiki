## Библиотека полезных функций для кассового ПО [Frontol 5](http://atol.ru/software/front-office/frontol-5/)

### функция GetPathDBFrontol5(cPathVariant) - получение пути к БД Frontol5
Функция **GetPathDBFrontol5(cPathVariant)** - путь к базе данных Frontol5
возвращает строку, содержащую путь к БД Frontol или пустую строку, в случае ошибки

аргумент функции **cPathVariant** - строковой литерал со значением:
"OnlyPath" - по умолчанию - функция возвращает только путь к БД (E:\BASE\POSBASE\FT_5_TRADE\)
"HostAndPath" - функция возвращает хост и путь к БД (localhost:E:\BASE\POSBASE\FT_5_TRADE\)

Примеры использования

по умолчанию: `cPath = GetPathDBFrontol5(); // возвращает: E:\BASE\POSBASE\FT_5_TRADE\`

с аргументом "OnlyPath": `cPath = GetPathDBFrontol5("OnlyPath"); // возвращает: E:\BASE\POSBASE\FT_5_TRADE\`

с аргументом "HostAndPath": `cPath = GetPathDBFrontol5("HostAndPath"); // возвращает: localhost:E:\BASE\POSBASE\FT_5_TRADE\`

## Библиотека полезных функций для кассового ПО [Frontol 5](http://atol.ru/software/front-office/frontol-5/)

### функция GetPathDBFrontol5(cPathVariant) - получить путь к БД Frontol5
параметры:
**cPathVariant** - строковой литерал со значением:
* "OnlyPath" - по умолчанию - функция возвращает только путь к БД (пример - E:\BASE\POSBASE\FT_5_TRADE\)
* "HostAndPath" - функция возвращает хост и путь к БД (пример - localhost:E:\BASE\POSBASE\FT_5_TRADE\)

возвращает строку, содержащую путь к БД Frontol или пустую строку, в случае ошибки

Примеры использования:

* по умолчанию: `cPath = GetPathDBFrontol5(); // возвращает: E:\BASE\POSBASE\FT_5_TRADE\`
* с аргументом "OnlyPath": `cPath = GetPathDBFrontol5("OnlyPath"); // возвращает: E:\BASE\POSBASE\FT_5_TRADE\`
* с аргументом "HostAndPath": `cPath = GetPathDBFrontol5("HostAndPath"); // возвращает: localhost:E:\BASE\POSBASE\FT_5_TRADE\`

### функция getEAN13(anyCode, cPrefix) - получить код EAN-13 с контрольным символом
параметры:
* **anyCode**- число или строка длиной 10 символов. Код товара (без префикса)
* **cPrefix**- строка. Префикс кода EAN13. Значение по умолчанию "25"

возвращает строку, содержащую код EAN13 с корректно сформированным контрольным символом

Пример использования `cEAN13 = getEAN13("0000000001","20") // возвращает "2000000000015"`
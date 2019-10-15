## آوا یابی

معمولا در هر متن برخی از کلمات در مخزن پیدا نمی‌شوند. در این مرحله تلاش می‌کنیم با الگوریتم‌های هوش مصنوعی آوای مناسبی برای این دسته از کلمات پیش بینی کنیم.

برای این منظور از [مدلی](https://github.com/tihu-nlp/tihudict) که قبلا با کمک دادگان تیهو آموزش داده‌ایم استفاده می‌کنیم. در نهایت خروجی ما به صورت زیر خواهد شود:



|عالمی دیگر بباید ساخت وز نو آدمی|آدمی درعالم خاکی نمی آید به دست |
|--|--|
|<table dir="rtl"> <tr><th>توکن</th><th>نقش دستوری</th><th>آوا</th></tr><tr><td>عالمی</td><td>اسم</td><td>Alami</td></tr><tr><td></td><td>صفت</td><td>Alemi</td></tr><tr><td></td><td>فعل</td><td>Alemi</td></tr><tr><td>دیگر</td><td>صفت</td><td>digar</td></tr><tr><td></td><td>\*</td><td>digar</td></tr><tr><td>بباید</td><td>فعل</td><td>bebAyad</td></tr><tr><td>ساخت</td><td>اسم</td><td>sAxt</td></tr><tr><td></td><td>فعل</td><td>sAxt</td></tr><tr><td>وز</td><td></td><td>**vaz**</td></tr><tr><td>نو</td><td>صفت</td><td>no</td></tr><tr><td>آدمی</td><td>اسم</td><td>Adami</td></tr><tr><td></td><td>صفت</td><td>Adami</td></tr><tr><td></td><td>فعل</td><td>Adami</td></tr></table>|<table dir="rtl"> <tr><th>توکن</th><th>نقش دستوری</th><th>آوا</th></tr><tr><td>آدمی</td><td>اسم</td><td>Adami</td></tr><tr><td></td><td>صفت</td><td>Adami</td></tr><tr><td></td><td>فعل</td><td>Adami</td></tr><tr><td>در</td><td>اسم</td><td>dar</td></tr><tr><td></td><td>\*</td><td>dar</td></tr><tr><td>عالم</td><td>اسم</td><td>alam</td></tr><tr><td></td><td>صفت</td><td>alem</td></tr><tr><td>خاکی</td><td>اسم</td><td>xAki</td></tr><tr><td></td><td>صفت</td><td>xAki</td></tr><tr><td></td><td>فعل</td><td>xAki</td></tr><tr><td>نمی‌آید</td><td>فعل</td><td>nemiAyad</td></tr><tr><td>به</td><td>\*</td><td>be</td></tr><tr><td>دست</td><td>اسم</td><td>dast</td></tr></table>|


***

[بعدی: ابهام زدایی](Disambiguation) | [فهرست](Home) | [قبلی: جستجو در مخزن](Lexicon)
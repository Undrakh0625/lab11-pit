# Лаборатори №11: Mutation testing — PIT-ээр тестийн чанараа хэмжих

- **Овог, нэр:** Э.Ундрах
- **Оюутны код:** B252270135

## Орчны мэдээлэл
(Эцсийн тайлан дээр java -version болон mvn -version гаралтыг нэмнэ)

## Эхний хэмжилт (Starter)
- **JaCoCo:** Line Coverage 100% (25/25), Branch Coverage 92.6% (38/41)
- **PIT Mutation Coverage:** `Generated 63 mutations Killed 17 (27%)`

![JaCoCo Start](screenshots/jacoco-start.png)
![PIT Start](screenshots/pit-start.png)

**Эхний ажиглалт:**
JaCoCo-оор кодын мөрийн хамралт 100% (25/25) гарч байгаа боловч PIT-ийн Mutation Score ердөө 27% (17/63) гарч байгаа нь кодыг зүгээр ажиллуулж дайрч өнгөрөх нь тестийн чанарыг илэрхийлдэггүйг харуулж байна. Starter тестийн багц нь зөвхөн утга null биш эсэх эсвэл ерөнхий муж дотор байгаа эсэхийг шалгасан сул assertion-уудтай тул кодын логик өөрчлөгдсөн ч тестүүд унахгүй амьд үлдэж байна.

## Хэсэг A: Амьд мутантуудын ангилал

| Мөр | Мутаци (PIT-ийн тайлбар) | Ангилал | Арга хэмжээ ба Үндэслэл |
| :--- | :--- | :--- | :--- |
| 20 | `changed conditional boundary` (`< 0`, `> 100`), `negated conditional` | Тест дутуу | `0` болон `100` гэсэн яг зааг утгуудыг шалгах тест нэмнэ; энэ өөрчлөлт бодит зан төлөвийг өөрчилдөг тул тест дутуу. |
| 23 | `changed conditional boundary` (`>=` → `>`), `negated conditional`, `replaced return value` | Тест дутуу | `assertEquals("A", ...)` болгож, `90` / `89.99` зааг тест нэмнэ; энэ өөрчлөлт бодит зан төлөвийг өөрчилдөг тул тест дутуу. |
| 24 | `changed conditional boundary` (`>=` → `>`), `negated conditional`, `replaced return value` | Тест дутуу | `assertEquals("B", ...)` болгож, `80` / `79.99` зааг тест нэмнэ; энэ өөрчлөлт бодит зан төлөвийг өөрчилдөг тул тест дутуу. |
| 25 | `changed conditional boundary` (`>=` → `>`), `negated conditional`, `replaced return value` | Тест дутуу | `assertEquals("C", ...)` болгож, `70` / `69.99` зааг тест нэмнэ; энэ өөрчлөлт бодит зан төлөвийг өөрчилдөг тул тест дутуу. |
| 26 | `changed conditional boundary` (`>=` → `>`), `negated conditional`, `replaced return value` | Тест дутуу | `assertEquals("D", ...)` болгож, `60` / `59.99` зааг тест нэмнэ; энэ өөрчлөлт бодит зан төлөвийг өөрчилдөг тул тест дутуу. |
| 27 | `replaced return value with ""` | Тест дутуу | `assertEquals("F", ...)` болгож засна; энэ өөрчлөлт бодит зан төлөвийг өөрчилдөг тул тест дутуу. |
| 31 | `changed conditional boundary` (`length == 0` → `<= 0`) | Equivalent | Массивын урт сөрөг байх боломжгүй тул зан төлөв ижил тул equivalent. |
| 37–40 | `Replaced double addition with subtraction` (`+=` → `-=`) | Тест дутуу | `gpa`-ийн утгыг яг тоон утгаар нь (`assertEquals`) шалгана; энэ өөрчлөлт бодит зан төлөвийг өөрчилдөг тул тест дутуу. |
| 44 | `Replaced double division with multiplication`, `replaced double return with 0.0d` | Тест дутуу | Яг тодорхой `assertEquals` ашиглан дундаж утгыг шалгана; энэ өөрчлөлт бодит зан төлөвийг өөрчилдөг тул тест дутуу. |
| 48 | `changed conditional boundary` (`< 0`, `> 4`), `negated conditional` | Тест дутуу | `gpa = 0`, `gpa = 4`, `credits = 0` болон сөрөг зааг утгын тест нэмнэ; энэ өөрчлөлт бодит зан төлөвийг өөрчилдөг тул тест дутуу. |
| 51 | `negated conditional`, `replaced int return with 0` | Тест дутуу | Сахилгын зөрчилтэй үед яг `0` буцаахыг `assertEquals(0, ...)`-ээр шалгана; энэ өөрчлөлт бодит зан төлөвийг өөрчилдөг тул тест дутуу. |
| 52 | `changed conditional boundary` (`>= 3.8`, `>= 15`), `negated conditional`, `replaced int return` | Тест дутуу | `assertEquals(100, ...)` болгож, `(3.8, 15)` болон `(3.79, 15)`, `(3.8, 14)` зааг тест нэмнэ; энэ өөрчлөлт бодит зан төлөвийг өөрчилдөг тул тест дутуу. |
| 53 | `changed conditional boundary` (`>= 3.4`, `>= 12`), `negated conditional`, `replaced int return` | Тест дутуу | `assertEquals(70, ...)` болгож, `(3.4, 12)` болон `(3.39, 12)`, `(3.4, 11)` зааг тест нэмнэ; энэ өөрчлөлт бодит зан төлөвийг өөрчилдөг тул тест дутуу. |
| 54 | `changed conditional boundary` (`>= 3.0`), `negated conditional`, `replaced int return` | Тест дутуу | `assertEquals(50, ...)` болгож, `(3.0, 0)` болон `(2.99, 10)` зааг тест нэмнэ; энэ өөрчлөлт бодит зан төлөвийг өөрчилдөг тул тест дутуу. |
| 55 | `replaced int return with 0` (1 болгох) | Тест дутуу | Тэтгэлэггүй үед яг `0` буцаахыг `assertEquals(0, ...)`-ээр шалгана; энэ өөрчлөлт бодит зан төлөвийг өөрчилдөг тул тест дутуу. |

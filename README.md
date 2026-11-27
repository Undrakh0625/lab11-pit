# Лаборатори №11: Mutation testing — PIT-ээр тестийн чанараа хэмжих

- **Овог, нэр:** Э.Ундрах
- **Оюутны код:** B252270135

## Орчны мэдээлэл

**`java -version`:**
```text
java version "25.0.2" 2026-01-20 LTS
Java(TM) SE Runtime Environment (build 25.0.2+10-LTS-69)
Java HotSpot(TM) 64-Bit Server VM (build 25.0.2+10-LTS-69, mixed mode, sharing)
```

**`mvn -version`:**
```text
Apache Maven 3.10.0 (c43a36b8d67be7e0805a411bc0898af1a51f5472)
Maven home: /opt/homebrew/Cellar/maven/3.10.0/libexec
Java version: 27.0.1.0.3, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk/27.0.1.0.3/libexec/openjdk.jdk/Contents/Home
Default locale: en_MN, platform encoding: UTF-8, time zone: Asia/Ulaanbaatar
OS name: "mac os x", version: "26.2", arch: "aarch64", family: "mac"
```

*Тайлбар: Системийн үндсэн `PATH` дээр Oracle JDK 25.0.2 тохируулагдсан бол Homebrew-ээр суусан Maven нь өөрийн хамаарал бүхий OpenJDK 27.0.1.0.3 runtime-ийг ашиглан `pom.xml` дэх Java 17 target-ээр кодыг хөрвүүлж ажилласан.*

---

## Эхний хэмжилт (Starter)

- **JaCoCo:** Line Coverage 100% (25/25), Branch Coverage 92.7% (38/41)
- **PIT Mutation Coverage:** `>> Generated 63 mutations Killed 17 (27%)` (17 killed, 46 survived)

![JaCoCo Start](screenshots/jacoco-start.png)
![PIT Start](screenshots/pit-start.png)

**Эхний ажиглалт:**
JaCoCo-оор кодын мөрийн хамралт 100% (25/25) гарч байгаа боловч PIT-ийн Mutation Score ердөө 27% (17/63) гарч байгаа нь кодыг зүгээр ажиллуулж дайрч өнгөрөх нь тестийн чанарыг илэрхийлдэггүйг харуулж байна. Starter тестийн багц нь зөвхөн утга null биш эсэх эсвэл ерөнхий муж дотор байгаа эсэхийг шалгасан сул assertion-уудтай тул кодын логик өөрчлөгдсөн ч тестүүд унахгүй амьд үлдэж байна. PIT-ийн тайланд equivalent мутант нэг ч байгаагүй тул амьд үлдсэн бүх 46 мутант нь тестийн багцын дутагдлаас үүдэлтэй байна.

---

## Хэсэг A: Амьд мутантуудын ангилал (Нийт 46 SURVIVED)

| Мөр | Mutator (PIT-ийн бодит гаралт) | Тоо | Ангилал | Арга хэмжээ ба Үндэслэл |
| :--- | :--- | :---: | :--- | :--- |
| 20 | `ConditionalsBoundaryMutator` (`< 0`, `> 100`), `RemoveConditionalMutator_ORDER_IF` / `_ELSE` | 4 | Тест дутуу | `0` болон `100` гэсэн яг зааг утгуудыг шалгах тест нэмнэ; зан төлөв өөрчилдөг тул тест дутуу. |
| 23–26 | `ConditionalsBoundaryMutator` (`>=` → `>`), `RemoveConditionalMutator_ORDER_IF` / `_ELSE`, `EmptyObjectReturnValsMutator` | 16 | Тест дутуу | `assertEquals("A".."D", ...)` болгож, `90/89.99`, `80/79.99`, `70/69.99`, `60/59.99` зааг тест нэмнэ; тест дутуу. |
| 27 | `EmptyObjectReturnValsMutator` (`"F"` → `""`) | 1 | Тест дутуу | `assertEquals("F", ...)` болгож засна; буцаах утгыг өөрчилдөг тул тест дутуу. |
| 36–41 | `SwitchMutator`, `MathMutator` (`+=` → `-=`) | 2 | Тест дутуу | `gpa`-ийн утгыг яг тоон утгаар нь (`assertEquals`) шалгаж, бүх үсгэн дүнгийн салааг шалгана; тест дутуу. |
| 44 | `MathMutator` (`/` → `*`), `PrimitiveReturnsMutator` (`0.0d`) | 2 | Тест дутуу | Дундаж голчийг яг тоон утгаар (`assertEquals`) шалгана; тест дутуу. |
| 48 | `ConditionalsBoundaryMutator` (`< 0`, `> 4`), `RemoveConditionalMutator_ORDER_IF` / `_ELSE` | 4 | Тест дутуу | `gpa = 0`, `gpa = 4`, `credits = 0` болон сөрөг утгын тест нэмнэ; тест дутуу. |
| 51 | `RemoveConditionalMutator_EQUAL_IF`, `RemoveConditionalMutator_EQUAL_ELSE` | 2 | Тест дутуу | Сахилгын зөрчилтэй үед яг `0` буцаахыг `assertEquals(0, ...)`-ээр шалгана; тест дутуу. |
| 52–54 | `ConditionalsBoundaryMutator` (`>= 3.8/15`, `>= 3.4/12`, `>= 3.0`), `RemoveConditionalMutator_ORDER_IF` / `_ELSE`, `PrimitiveReturnsMutator` (`100/70/50` → `0`) | 15 | Тест дутуу | `assertEquals(100/70/50, ...)` болгож, `(3.8, 15)`, `(3.4, 12)`, `(3.0, 0)` болон доод зааг тест нэмнэ; тест дутуу. |

---

## Хэсэг B: Тестүүдийг хүчтэй болгосон явц

| Үе шат | Тайлбар | Нийт мутант | Устгасан (Killed) | Mutation Coverage | Гаралтын файл |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Эхлэл (Starter)** | Сул assertion-ууд (`assertNotNull`, `assertTrue`) | 63 | 17 | **27%** | `results/pit-start.txt` |
| **B1** | Assertion-уудыг яг утгын `assertEquals` болгосон | 63 | 45 | **71%** | `results/pit-B1.txt` |
| **B2 (Эцсийн)** | Бүх зааг утгын (boundary) тестүүд нэмсэн | 63 | 63 | **100%** | `results/pit-B2.txt` |

![PIT Final Report](screenshots/pit-B2.png)

---

## Хэсэг C: Гар мутаци ба Equivalent мутант

### 1. Гар мутацийн туршилт (`gpa >= 3.8` → `gpa > 3.8`)
`ScholarshipCalculator.java`-ийн 52-р мөр дэх `gpa >= 3.8` нөхцөлийг гараар `gpa > 3.8` болгож өөрчлөөд `mvn test` ажиллуулахад B2 шатанд нэмсэн зааг утгын тест мутантыг амжилттай барьж унагасан (`results/mvn-test-manual-mutant.txt`):
- **Унасан тест:** `ScholarshipCalculatorTest.scholarship_boundaryValues`
- **Алдааны мөр:** `ScholarshipCalculatorTest.scholarship_boundaryValues:82 expected: <100> but was: <70>`
- Туршилтын дараа `git restore src/main` командаар эх кодыг буцааж хэвийн болгосон.

### 2. Өөрийн зохиосон Equivalent мутант
PIT-ийн үүсгэсэн 63 мутант дотор equivalent мутант байгаагүй тул гараар дараах equivalent мутантуудыг зохиож шалгасан:
- **Жишээ 1 (`gpa()` доторх `default: break;` → `default: total += 0; break;`):** Нийлбэр дээр `0` нэмэх нь `total` хувьсагчийн утга болон буцаах дундаж голчийг ямар ч оролтын үед өөрчлөхгүй тул бүх 9 тест давж (0 уналт), equivalent мутант болох нь батлагдсан.
- **Жишээ 2 (`gpa()` 31-р мөр дэх `grades.length == 0` → `grades.length <= 0`):** Java дээр массивын урт хэзээ ч сөрөг (`< 0`) байх боломжгүй тул `== 0` болон `<= 0` нөхцөлүүд ямар ч оролтын үед яг ижил үр дүн өгдөг equivalent мутант болно.

---

## Дүгнэлт

Code coverage (мөр болон салааны хамралт) нь тестийн багц програмын аль мөрүүдийг ажиллуулж дайрч өнгөрснийг л хэмждэг бол mutation score нь тухайн тестүүд кодод орсон бодит алдааг хэр сайн илрүүлж чадаж байгааг буюу шалгалтын (assertion) чанарыг хэмждэг. Энэ лабораториор Starter багц нь 100% Line Coverage-тай байсан хэрнээ сул assertion-той тул мутантуудын ердөө 27%-ийг л барьж чадаж байсныг харлаа. Харин assertion-уудыг яг тодорхой утга шалгадаг болгож (B1), зааг утгуудын тестүүдийг нэмснээр (B2) mutation score 100%-д хүрсэн. Орчин үед AI ашиглан тест бичүүлэхэд AI ихэвчлэн кодын бүх мөрийг дайрсан өндөр coverage-тай тест үүсгэдэг ч зааг утгуудыг орхигдуулах эсвэл сул assertion бичих хандлагатай байдаг. Тиймээс AI-ийн бичсэн тестийн багцыг зөвхөн coverage-аар бус mutation testing-ээр давхар шалгаж баталгаажуулах нь програм хангамжийн найдвартай ажиллагаанд зайлшгүй шаардлагатай.

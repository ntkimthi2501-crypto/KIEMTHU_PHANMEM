
# Lab 01: Kiểm thử đơn vị với JUnit

**Môn:** Kiểm thử phần mềm  
**Sinh viên:** Nguyễn Thị Kim Thi  
**MSSV:** 1250080181  
**Lớp:** 12_ĐH_CNPM2

## Công nghệ sử dụng
- Java (maven.compiler.release 24)
- Apache NetBeans
- Maven
- JUnit 6.1.1

## Cấu trúc bài làm

### Lab01_JUnit
| Lớp kiểm thử | Nội dung | Số test |
|---|---|---|
| `TestJUnit` | Kiểm tra JUnit đã chạy được | 1 |
| `AppTest` | Kiểm tra số chẵn (`isEvenNumber`) | 4 |
| `MathUtilsTest` | Số nguyên tố (`isPrime`), số lớn nhất (`max`) | 15 |

### Lab01_ThucHanh
| Lớp kiểm thử | Nội dung | Số test |
|---|---|---|
| `MayTinhTest` | Cộng, trừ, nhân, kiểm tra số dương | 4 |
| `MayTinhCsvTest` | Phép cộng với `@CsvSource` | 5 |
| `ChuoiTienIchTest` | Đảo chuỗi, chuỗi đối xứng, đếm nguyên âm | 9 |

## Cách chạy
1. Mở project trong NetBeans (**File > Open Project**).
2. Chờ Maven tải thư viện.
3. Chọn **Run > Test Project** (Alt+F6).

Hoặc chạy bằng dòng lệnh (nếu máy đã cài Maven):

```bash
mvn test
```

## Kết quả mong đợi
- `Lab01_JUnit`: 20 tests, 0 failures, BUILD SUCCESS
- `Lab01_ThucHanh`: 18 tests, 0 failures, BUILD SUCCESS

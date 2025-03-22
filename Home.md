(English Documentation below)

## Mục lục
- [Lập trình C cơ bản](#lập-trình-c-cơ-bản)
- [Lập trình C nâng cao](#lập-trình-c-nâng-cao)
- [Phép thao tác bit](#phép-thao-tác-bit)

---

## Lập trình C cơ bản

- **Cấu trúc chương trình C cơ bản:** Giới thiệu cách tổ chức và cấu trúc file nguồn của chương trình C.
- **Các kiểu dữ liệu cơ bản:** Số, ký tự, và các kiểu dữ liệu nền tảng khác.
- **Các phép toán:** Các phép tính toán học và logic cơ bản.
- **Phép thao tác bit:** (Set bit, clear bit, toggle bit, v.v.)
- **Câu điều kiện:** Các cấu trúc điều kiện như `if`, `else`, `switch-case`.
- **Vòng lặp:** Các cấu trúc lặp như `for`, `while`, và `do-while`.
- **Hàm:** Cách định nghĩa và sử dụng hàm.
- **Mảng:** Các khái niệm và thao tác với mảng.

---

## Lập trình C nâng cao

- **Tổ chức chương trình thành nhiều file:** Cách chia chương trình C thành các file riêng biệt.
- **Quá trình biên dịch:** Các bước từ mã nguồn đến tệp thực thi.
- **Cách thức hoạt động của CPU:** Các nguyên tắc cơ bản về hoạt động của bộ xử lý.
- **Tổ chức bộ nhớ & cấp phát động:** Quản lý bộ nhớ tĩnh và động.
- **Phạm vi của biến và hàm:** Khái niệm về phạm vi hoạt động, bao gồm các từ khóa như `static`, `volatile`, `const`, `register`, `inline`,…
- **Con trỏ:** Cách khai báo và sử dụng con trỏ.
- **Con trỏ hàm & Callback function:** Khái niệm về con trỏ hàm và ứng dụng trong callback.
- **Quy tắc Coding Convention:** Các quy tắc đặt tên và phong cách lập trình.
- **Kiểu dữ liệu tự định nghĩa:** Sử dụng `struct`, `enum`, `union`,…
- **Truyền tham chiếu & tham trị:** Các phương pháp truyền tham số vào hàm.
- **Cấu trúc dữ liệu và giải thuật:** Bao gồm linked list tĩnh, linked list động, queue, v.v.

---

## Phép thao tác bit

### Giới thiệu

- **Đơn vị cơ bản:** Dữ liệu máy tính được biểu diễn bằng bit – đơn vị nhỏ nhất của thông tin.
- **Số thập phân và nhị phân:** Các số như 1, 2, 3, … là số thập phân; khi chuyển về dạng nhị phân, chúng biểu diễn bằng 0 và 1.
- **Tại sao cần hiểu nhị phân:** Máy tính sử dụng hệ nhị phân vì chỉ có hai trạng thái: có điện (1) và không có điện (0).

### Hệ nhị phân

- **Định nghĩa:** Hệ nhị phân chỉ sử dụng hai chữ số: 0 và 1.
- **So sánh:** Tương tự như hệ thập phân (0–9) nhưng chỉ có 0 và 1.
- **Ứng dụng:** Máy tính sử dụng hệ nhị phân vì chỉ có hai trạng thái: bật (1) và tắt (0).
### Bảng Chân Lý Các Phép Toán Bitwise

#### Phép AND bitwise (`&`)

| A | B | A & B |
|---|---|-------|
| 0 | 0 |   0   |
| 0 | 1 |   0   |
| 1 | 0 |   0   |
| 1 | 1 |   1   |

> **Ghi chú:** Phép toán `A & B` trả về `1` chỉ khi cả hai bit đều là `1`.  

### Ví dụ C:
```c
#include <stdio.h>

int main() {
    int a = 5;  // 0101
    int b = 3;  // 0011
    int result = a & b;  // Kết quả: 0001 (1)
    printf("AND: %d & %d = %d\n", a, b, result);
    return 0;
}
```
---

#### Phép OR bitwise (`|`)

| A | B | A \| B |
|---|---|-------|
| 0 | 0 |   0   |
| 0 | 1 |   1   |
| 1 | 0 |   1   |
| 1 | 1 |   1   |

> **Ghi chú:** Phép toán `A | B` trả về `1` nếu ít nhất một trong hai bit là `1`.  

```c
#include <stdio.h>

int main() {
    int a = 5;  // 0101
    int b = 3;  // 0011
    int result = a | b;  // Kết quả: 0111 (7)
    printf("OR: %d | %d = %d\n", a, b, result);
    return 0;
}
```
---

#### Phép XOR bitwise (`^`)

| A | B | A ^ B |
|---|---|------|
| 0 | 0 |  0   |
| 0 | 1 |  1   |
| 1 | 0 |  1   |
| 1 | 1 |  0   |

> **Ghi chú:** Phép toán `A ^ B` trả về `1` khi hai bit khác nhau, nếu giống nhau thì trả về `0`.  
```c
#include <stdio.h>

int main() {
    int a = 5;  // 0101
    int b = 3;  // 0011
    int result = a ^ b;  // Kết quả: 0110 (6)
    printf("XOR: %d ^ %d = %d\n", a, b, result);
    return 0;
}
```
---

#### Phép NOT bitwise (`~`)

| A | ~A |
|---|----|
| 0 |  1 |
| 1 |  0 |

> **Ghi chú:** Phép toán `~A` (bitwise NOT) đảo ngược tất cả các bit của số nhị phân.  
> Trong C, do sử dụng **bù hai (two’s complement)** nên `~A` thực tế bằng `-(A+1)`. Ví dụ, nếu `A = 5` (`0000 0101` trong 8-bit), thì `~A` sẽ là `1111 1010`, tức `-6`.  

```c
#include <stdio.h>

int main() {
    int a = 5;  // 0000 0101
    int result = ~a;  // Kết quả: 1111 1010 (trong hệ bù hai)
    printf("NOT: ~%d = %d\n", a, result);
    return 0;
}

```
---

#### Phép Dịch Trái (`<<`)

| A (nhị phân) | A << 1 (nhị phân) | Giá trị thập phân |
|--------------|------------------|------------------|
| 0001 (1)     | 0010 (2)         | 2               |
| 0010 (2)     | 0100 (4)         | 4               |
| 0101 (5)     | 1010 (10)        | 10              |

> **Ghi chú:** Phép **dịch trái (`<<`)** sẽ dời tất cả các bit sang trái một số vị trí nhất định, các bit trống bên phải sẽ được điền bằng `0`.  
> Thực tế, phép dịch trái **tương đương với nhân số đó cho 2** mỗi lần dịch một bậc.  

```c
#include <stdio.h>

int main() {
    int a = 5;  // 0101
    int result = a << 1;  // Kết quả: 1010 (10)
    printf("Shift Left: %d << 1 = %d\n", a, result);
    return 0;
}

```
---

#### Phép Dịch Phải (`>>`)

| A (nhị phân) | A >> 1 (nhị phân) | Giá trị thập phân |
|--------------|------------------|------------------|
| 0010 (2)     | 0001 (1)         | 1               |
| 0100 (4)     | 0010 (2)         | 2               |
| 1010 (10)    | 0101 (5)         | 5               |

> **Ghi chú:** Phép **dịch phải (`>>`)** sẽ dời tất cả các bit sang phải một số vị trí nhất định, các bit bên phải bị mất đi.  
> Nếu là **dịch phải số nguyên có dấu**, tùy vào hệ thống mà bit cao nhất có thể được **giữ nguyên** (dịch số âm).  
> **Dịch phải tương đương với chia số đó cho 2** mỗi lần dịch một bậc.  

```c
#include <stdio.h>

int main() {
    int a = 5;  // 0101
    int result = a >> 1;  // Kết quả: 0010 (2)
    printf("Shift Right: %d >> 1 = %d\n", a, result);
    return 0;
}

```

- **Tính ưu việt:**  
  - **Hiệu suất tính toán:** Ví dụ, dịch bit sang trái tương đương với nhân đôi số đó.
  - **Tiết kiệm bộ nhớ:** Dùng một biến 1 byte (8 bit) để lưu 8 trạng thái thay vì dùng 8 biến kiểu bool, giúp tiết kiệm bộ nhớ đáng kể.

### Ứng dụng trong lập trình nhúng

- **Điều khiển phần cứng:** Sử dụng các hàm thao tác bit (set, clear, toggle) để điều khiển trạng thái đèn LED và các thiết bị phần cứng khác.
- **Ví dụ thực tế:**  
  - Điều khiển bật, tắt và đảo trạng thái đèn LED.
  - So sánh việc đọc/ghi dữ liệu sử dụng hàm thông thường và việc dùng phép thao tác bit để điều khiển thanh ghi.
  - Đọc ghi nhiều tín hiệu cùng lúc, so sánh hiệu suất xử lý và sử dụng dữ liệu của hai phương pháp.
---
Welcome to the EmbeddedFundamentals wiki!
**Presented by:** Nguyễn Viết Dần

## Table of Contents
- [Basic C](#basic-c)
- [Advanced C](#advanced-c)
- [Bit Manipulation](#bit-manipulation)

---

## Basic C

- **Structure of a C Program:** An introduction to organizing and structuring source files in C.
- **Fundamental Data Types:** Numbers, characters, and other primary data types.
- **Operators:** Basic arithmetic and logical operators.
- **Bit Manipulation:** (Set bit, clear bit, toggle bit, etc.)
- **Conditional Statements:** Constructs like `if`, `else`, and `switch-case`.
- **Loops:** Loop constructs such as `for`, `while`, and `do-while`.
- **Functions:** How to define and use functions.
- **Arrays:** Concepts and operations on arrays.

---

## Advanced C

- **Organizing Programs into Multiple Files:** How to split your C program across several source files.
- **Compilation Process:** Steps from source code to executable.
- **How the CPU Works:** Basic principles of processor operation.
- **Memory Organization & Dynamic Allocation:** Managing static and dynamic memory.
- **Variable and Function Scope:** Concepts of scope, including keywords like `static`, `volatile`, `const`, `register`, `inline`, etc.
- **Pointers:** Declaration and use of pointers.
- **Function Pointers & Callback Functions:** Concepts and applications of function pointers in callbacks.
- **Coding Conventions:** Naming rules and programming style guidelines.
- **User-Defined Data Types:** Using `struct`, `enum`, `union`, etc.
- **Pass by Reference vs. Pass by Value:** Different methods to pass parameters to functions.
- **Data Structures and Algorithms:** Including static and dynamic linked lists, queues, etc.

---

## Bit Manipulation

### Introduction

- **Basic Unit:** Computer data is represented in bits—the smallest unit of information.
- **Decimal vs. Binary Numbers:** Everyday numbers (1, 2, 3, etc.) are decimal; in binary they appear as 0s and 1s.
- **Why Learn Binary:** Computers use binary because they operate using two electrical states: on (1) and off (0).

### Binary System

- **Definition:** The binary system uses only two digits: 0 and 1.
- **Comparison:** Similar to the decimal system (0–9) but limited to 0 and 1.
- **Usage:** Computers use binary because they only understand two states: on (1) and off (0).

### Bit Manipulation Operations

- **Basic Operations:** Includes shifting bits left (multiplying by 2), shifting right, setting, clearing, and toggling bits.
- **Advantages:**  
  - **Performance:** For example, left-shifting a bit is equivalent to multiplying by 2.
  - **Memory Efficiency:** Using one byte (8 bits) to store 8 states instead of 8 boolean variables saves memory.

### Applications in Embedded Programming

- **Hardware Control:** Use bit manipulation functions (set, clear, toggle) to control LEDs and other hardware.
- **Practical Examples:**  
  - Toggling LED states (on/off).
  - Comparing data read/write operations using standard functions versus bit manipulation for register control.
  - Handling multiple signals simultaneously, comparing data usage and processing performance.

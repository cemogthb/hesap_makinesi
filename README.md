# Hesap Makinesi (Calculator)

[English](#english) | [Türkçe](#türkçe)

![Hesap makinesi ekran görüntüsü](hesap_makinesi_screenshot.png) ![Negatif sayılar parantez içinde](hesap_makinesi_parantez_screenshot.png)

---

## English

A calculator built with Python and tkinter, usable with both buttons and the keyboard. This is my first project, made while learning Python. The code and interface are in Turkish.

### Features

- **Four operations and percent:** `+`, `-`, `x`, `/` and `%` (`50 % 20` → `10`)
- **Operator precedence:** `x`, `/` and `%` are calculated before `+` and `-` (`2 + 3 x 4` → `14`)
- **Negative numbers:** Pressing `-` at the start, or after `x`, `/` or `%`, makes the next number negative. After an operator it is shown in parentheses (`-5`, `5x(-3)` → `-15`). After `+` or `-`, pressing `-` replaces the operator instead
- **Decimals:** Only one decimal point per number; pressing `.` on an empty number writes `0.` (`-.` → `-0.`)
- **Backspace (`<--`):** Deletes the last digit; deleting an operator makes the previous number editable again
- **Clear (`C`):** Resets everything
- **Operator replacement:** Pressing two operators in a row keeps the last one
- **Continue from result:** After `=`, pressing an operator continues with the result, pressing a digit starts a new calculation
- **Division by zero:** Shows `Tanımsız` (undefined) instead of crashing
- **Leading zeros:** Inputs like `007` are read as `7`
- **Keyboard support:** Digits, `+` `-` `*` `/` `%`, `Enter` (=), `Backspace` (<--), `C` (clear), and `.` or the numpad `,` for decimals

The calculation does not use `eval`; the operator precedence algorithm is written by hand.

### How to run

Requires Python 3. tkinter comes with Python, nothing else to install.

```
python "Hesap makinesi 2.0.py"
```

---

## Türkçe

Python ve tkinter ile yaptığım, hem butonlarla hem klavyeyle kullanılabilen hesap makinesi. Python öğrenirken yaptığım ilk proje.

### Özellikler

- **Dört işlem ve yüzde:** `+`, `-`, `x`, `/` ve `%` (`50 % 20` → `10`)
- **İşlem önceliği:** Önce `x`, `/` ve `%`, sonra `+` ve `-` hesaplanır (`2 + 3 x 4` → `14`)
- **Negatif sayılar:** En başta ya da `x`, `/`, `%`'den sonra `-`'ye basılırsa sonraki sayı negatif olur. İşaretten sonra gelen negatif sayı parantez içinde gösterilir (`-5`, `5x(-3)` → `-15`). `+` veya `-`'den sonra `-`'ye basılırsa işaret değişir
- **Ondalık sayılar:** Bir sayıda yalnızca bir nokta olabilir, boşken noktaya basılırsa `0.` yazılır (`-.` → `-0.`)
- **Sil tuşu (`<--`):** Son rakamı siler; işaret silinince önceki sayı yeniden düzenlenebilir hale gelir
- **Temizle (`C`):** Her şeyi sıfırlar
- **İşaret değiştirme:** Art arda iki işarete basılırsa son basılan geçerli olur
- **Sonuçtan devam:** `=` sonrası işarete basılırsa sonuçla devam edilir, rakama basılırsa yeni işlem başlar
- **Sıfıra bölme kontrolü:** Ekranda `Tanımsız` yazar, program çökmez
- **Baştaki sıfırlar:** `007` gibi girişler `7` olarak alınır
- **Klavye desteği:** Rakamlar, `+` `-` `*` `/` `%`, `Enter` (=), `Backspace` (<--), `C` (temizle), ondalık için `.` veya numpad'deki `,`

Hesaplama `eval` kullanılmadan, işlem önceliği algoritması elle yazılarak yapılmıştır.

### Çalıştırma

Python 3 gerekir. tkinter Python ile birlikte gelir, ayrıca bir şey kurmaya gerek yoktur.

```
python "Hesap makinesi 2.0.py"
```

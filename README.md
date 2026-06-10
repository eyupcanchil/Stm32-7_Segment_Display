# STM32F446RE — Interrupt Sayaç + 7-Segment Display

STM32F446RE (Nucleo) kartı ile ortak anot 7-segment display kullanılarak yapılmış interrupt tabanlı sayaç projesi.

## Donanım

| Bileşen | Detay |
|---|---|
| Mikrodenetleyici | STM32F446RE (Nucleo-F446RE) |
| Display | 7-Segment, Ortak Anot |
| Buton | PC13 (Nucleo dahili kullanıcı butonu) |
| Direnç | 330Ω x7 (her segment için) |

## Pin Bağlantıları

| 7-Seg Pin | STM32 Pin |
|---|---|
| a | PA0 |
| b | PA1 |
| c | PA2 |
| d | PA3 |
| e | PA4 |
| f | PA5 |
| g | PA6 |
| COM (Anot) | 3.3V |

## Çalışma Mantığı

- Kart açıldığında display **0** gösterir
- Butona her basışta sayaç 1 artar
- 9'dan sonra tekrar 0'a döner
- Ortak anot olduğu için segment pinleri **ters mantıkla** çalışır (LOW = yanar)

## Kullanılan Araçlar

- STM32CubeIDE
- HAL kütüphanesi
- EXTI interrupt (yükselen kenar)

## Kurulum

1. Repoyu klonla
2. STM32CubeIDE ile aç
3. Build et ve Nucleo kartına yükle

# 🟦 FIFO Nedir? (First In, First Out)

FIFO = First In, First Out  
“İlk giren ürün ilk çıkar.” mantığıdır.

Yani depoya / stoğa ilk eklenen ürün, müşteriye ilk satılan üründür.

Bu özellikle son kullanma tarihi olan ürünlerde kullanılır.

---

# 🟩 Günlük Hayattan Örnek (Market)

🏪 Bir markette sütlerin raf dizilimini düşün:

Bugün gelen sütler tarihi daha eski.

Yarın gelecek sütler daha yeni tarihli olur.

Çalışan rafları düzenlerken şunu yapar:

“Öne eski tarihleri koyayım, en önce onlar satılsın.”

Bu tam olarak:  
**İlk gelen süt → ilk satılan süt**

---

# 🟦 Yazılımda FIFO Mantığı (Sanal Market İçin)

Diyelim ki Depoya şu sırayla ürün ekledin:

- Süt A – SKT: 10 Kasım
- Süt B – SKT: 12 Kasım
- Süt C – SKT: 15 Kasım

Bir müşteri süt siparişi verdiğinde FIFO şöyle der:

➡️ **En önce eklenen ürün hangisi?**  
→ Süt A  
➡️ **Onu sat!**

İkinci siparişte:  
→ Süt B

Üçüncü siparişte:  
→ Süt C

---

# 🟪 FIFO’nun Mantığı

- Eski ürünleri elinde bırakmazsın.
- Son kullanma tarihi yaklaşan ürünler önce gider.
- Stok yönetimi daha düzenli olur.

---

# 🟧 Kod mantığı (basitleştirilmiş)

Ürünleri gelen sıraya göre kuyrukta tutarsın:

```python
[Ürün1, Ürün2, Ürün3]

Bir sipariş geldi:

pop(0)

➡️ Listenin baştaki elemanı gider → FIFO
✔ Gıda, süt, meyve-sebze, yumurta → FIFO
En doğru yöntem.

✔ Pişmiş ürün, sıcak ekmek, hızlı tüketim fırın ürünleri → LIFO olabilir
Müşteri hep en tazeyi ister.

✔ Konserve, deterjan gibi SKT'si geniş ürünler → FIFO ama esnetilebilir

fifo = Gıda ürünleri
lifo =Fırın/tekstil/Kutu ürün

# 🟩 FIFO’ya Ek Sanal Market Örneği

## 🟦 Senin depo:
Depoya bugün **20 adet yumurta** geldi.  
Yarın **30 adet** daha geldi.

---

## 📦 Stok tablon:

| Batch | Miktar | SKT   |
|-------|--------|--------|
| 1     | 20     | 5 gün  |
| 2     | 30     | 10 gün |

---

## 🛒 Müşteri 10 adet yumurta aldı:

➡️ **FIFO → İlk batch’ten verirsin**

- Batch1’den 10 adet eksilir  
- Batch1 kalan → **10 adet**

---

## 🔁 Tekrar sipariş gelirse:

➡️ **FIFO → Önce Batch1 tamamen bitirilir**

- Batch1 → 0 olana kadar kullanılır  
- Batch2 → En son kullanılır

Bu yapı, son kullanma tarihi yaklaşan ürünlerin önce tüketilmesini sağlar.




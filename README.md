# Odoo Functional Portfolio — Procure to Pay

Studi kasus praktik **fungsional** alur **Procure to Pay (P2P)** di Odoo untuk pengadaan bahan baku usaha tahu, menggunakan modul **Purchase, Inventory, dan Invoicing**.

> Repo ini mendokumentasikan pemahaman proses bisnis dan penggunaan modul standar Odoo. Pengembangan modul custom saya ada di [odoo-equipment-loan](https://github.com/raihanzain-port/odoo-equipment-loan) dan [odoo-latihan-task](https://github.com/raihanzain-port/odoo-latihan-task).

## Skenario

Perusahaan **Tahu Hahu** membeli bahan baku dari supplier:

- **Supplier:** PT Tahu Susu
- **Produk:** Tahu Susu Mentah
- **Jumlah:** 100 unit
- **Harga satuan:** Rp135.000
- **Total:** Rp13.500.000

## Alur proses

```text
Master data supplier & produk
        ↓
Request for Quotation (RFQ) — P00001
        ↓
Konfirmasi menjadi Purchase Order
        ↓
Penerimaan barang (Receipt) — WH/IN/00001 → Done
        ↓
Vendor Bill — BILL/2026/05/0001 → Posted
        ↓
Pembayaran (Cash) → Paid
```

## Dokumen yang terbentuk

| Tahap | Dokumen | Status akhir |
|---|---|---|
| Permintaan penawaran | P00001 | RFQ |
| Pesanan pembelian | P00001 | Purchase Order |
| Penerimaan barang | WH/IN/00001 | Done |
| Tagihan supplier | BILL/2026/05/0001 | Posted |
| Pembayaran | Cash, Rp13.500.000 | Paid |

## Kemampuan yang ditunjukkan

- Menyiapkan master data supplier dan produk bahan baku.
- Membuat Request for Quotation dan mengonfirmasinya menjadi Purchase Order.
- Memvalidasi penerimaan barang hingga status Done.
- Membuat dan mem-posting Vendor Bill dari Purchase Order.
- Mencatat pembayaran hingga tagihan berstatus Paid.
- Menelusuri satu transaksi lintas modul: Purchase → Inventory → Invoicing.

## Screenshot

### 1. Master data supplier

![Master data supplier](docs/screenshots/01-supplier.png)

### 2. Request for Quotation — P00001

![Request for Quotation P00001](docs/screenshots/02-rfq.png)

### 3. Purchase Order terkonfirmasi

![Purchase Order P00001](docs/screenshots/03-purchase-order.png)

### 4. Penerimaan barang — WH/IN/00001 (Done)

![Receipt WH/IN/00001 Done](docs/screenshots/04-receipt-done.png)

### 5. Vendor Bill — BILL/2026/05/0001 (Posted)

![Vendor Bill Posted](docs/screenshots/05-vendor-bill-posted.png)

### 6. Pembayaran selesai — Paid

![Vendor Bill Paid](docs/screenshots/06-vendor-bill-paid.png)

## Catatan

Data perusahaan, supplier, harga, dan transaksi pada studi kasus ini adalah data simulasi untuk keperluan praktik. Nomor telepon pada screenshot supplier disensor.

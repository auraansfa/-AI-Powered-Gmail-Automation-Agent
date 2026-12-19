# Agen Otomasi Gmail

Workflow n8n yang membaca email masuk, mengkategorikan dan merangkumnya
dengan AI, menyimpannya ke Google Sheets, lalu mengirim notifikasi ke Telegram.

## Screenshot

![Workflow](images/workflow.png)

## Alur Kerja

Gmail Trigger → AI Agent (OpenRouter) → Code JavaScript → Google Sheets → Telegram

## Fitur

- Kategori email: pesanan, pertanyaan, keluhan, promosi, lainnya
- Ringkasan maksimal 2 kalimat dan saran tindakan
- Log otomatis ke Google Sheets
- Notifikasi Telegram

## Tech Stack

n8n, OpenRouter (LLM), Gmail API, Google Sheets API, Telegram Bot API

## Cara Pakai

1. Import file `workflows/agen-otomasi-gmail.json` ke n8n
   (Workflows → Import from File)
2. Siapkan credential: Gmail, OpenRouter, Google Sheets, Telegram
3. Isi sendiri `chatId` Telegram dan pilih spreadsheet kamu
4. Buat sheet dengan kolom: nama pengirim, email pengirim, subjek,
   tanggal, ringkasan, kategori, tindakan, waktu proses
5. Aktifkan workflow

## Yang Dipelajari

(ceritakan singkat tantangan yang kamu hadapi, misalnya membuat output AI
selalu berformat JSON dan menangani error parsing)# Agen Otomasi Gmail

Workflow n8n yang membaca email masuk, mengkategorikan dan merangkumnya
dengan AI, menyimpannya ke Google Sheets, lalu mengirim notifikasi ke Telegram.

## Screenshot

![Workflow](images/workflow.png)

## Alur Kerja

Gmail Trigger → AI Agent (OpenRouter) → Code JavaScript → Google Sheets → Telegram

## Fitur

- Kategori email: pesanan, pertanyaan, keluhan, promosi, lainnya
- Ringkasan maksimal 2 kalimat dan saran tindakan
- Log otomatis ke Google Sheets
- Notifikasi Telegram

## Tech Stack

n8n, OpenRouter (LLM), Gmail API, Google Sheets API, Telegram Bot API

## Cara Pakai

1. Import file `workflows/agen-otomasi-gmail.json` ke n8n
   (Workflows → Import from File)
2. Siapkan credential: Gmail, OpenRouter, Google Sheets, Telegram
3. Isi sendiri `chatId` Telegram dan pilih spreadsheet kamu
4. Buat sheet dengan kolom: nama pengirim, email pengirim, subjek,
   tanggal, ringkasan, kategori, tindakan, waktu proses
5. Aktifkan workflow

## Yang Dipelajari

(ceritakan singkat tantangan yang kamu hadapi, misalnya membuat output AI
selalu berformat JSON dan menangani error parsing)

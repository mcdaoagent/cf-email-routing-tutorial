# Cloudflare Email Routing Tutorial

Tutorial lengkap: forward email domain (`*@yourdomain.com`) ke Gmail pakai Cloudflare Email Routing.

## Apa itu?

Cloudflare Email Routing = fitur gratis dari Cloudflare yang memungkinkan kamu meneruskan (forward) semua email yang masuk ke domain kamu ke alamat email lain (Gmisalnya Gmail).

**Contoh:**
- `info@samanaka.bond` → `kamu@gmail.com`
- `support@marukey.cyou` → `kamu@gmail.com`
- `*@samanaka.bond` → `kamu@gmail.com` (catch-all: semua email masuk ke Gmail)

## Prasyarat

1. **Domain yang sudah ditambahkan ke Cloudflare** (NS pointing ke CF)
2. **Akun Cloudflare** (gratis)
3. **Alamat email tujuan** (Gmail, Outlook, dll)

## Cara Setup (Dashboard)

### Step 1: Login ke Cloudflare

Buka [dash.cloudflare.com](https://dash.cloudflare.com) dan login.

### Step 2: Pilih Domain

Klik domain yang ingin di-setup email routing-nya.

### Step 3: Buka Email Routing

Di sidebar kiri, klik **Email** → **Email Routing**.

### Step 4: Get Started

Klik tombol **Get Started** jika ini pertama kali.

Cloudflare akan otomatis menambahkan record DNS yang diperlukan:
- **MX records** (3 record): route1/2/3.mx.cloudflare.net
- **SPF record** (TXT): `v=spf1 include:_spf.mx.cloudflare.net ~all`

Klik **Add records and continue**.

### Step 5: Tambah Forwarding Rules

Tab **Routing Rules** → Klik **Add address**:

| Custom Address | Action | Destination |
|---|---|---|
| `info` | Forward | `kamu@gmail.com` |
| `support` | Forward | `kamu@gmail.com` |
| `hello` | Forward | `kamu@gmail.com` |

### Step 6: Aktifkan Catch-All

Tab **Routing Rules** → **Catch-all address** → Klik **Edit**:
- Action: **Forward to**
- Destination: `kamu@gmail.com`
- Klik **Save**

**Catch-all** = semua email ke `*@yourdomain.com` akan diteruskan ke Gmail kamu. Termasuk email ke alamat yang tidak ada (misalnya `random@yourdomain.com`).

### Step 7: Verifikasi

Kirim test email ke salah satu alamat yang sudah dibuat. Cek inbox Gmail kamu.

## Cara Setup (API / Script)

Untuk bulk setup (banyak domain sekaliknya), pakai API:

```bash
#!/bin/bash
# Setup Email Routing untuk banyak domain

DOMAINS=("domain1.com" "domain2.com" "domain3.com")
GMAIL="kamu@gmail.com"
CF_TOKEN="your-cloudflare-api-token"

for domain in "${DOMAINS[@]}"; do
  echo "=== Processing: $domain ==="
  
  # Dapatkan Zone ID
  ZONE_ID=$(curl -s "https://api.cloudflare.com/client/v4/zones?name=$domain" \
    -H "Authorization: Bearer $CF_TOKEN" | jq -r '.result[0].id')
  
  if [ "$ZONE_ID" = "null" ]; then
    echo "  SKIP: Domain tidak ditemukan di CF"
    continue
  fi
  
  # Tambah MX records
  for pair in "44:route1.mx.cloudflare.net" "19:route2.mx.cloudflare.net" "99:route3.mx.cloudflare.net"; do
    PRI="${pair%%:*}"
    MX="${pair##*:}"
    curl -s -X POST "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
      -H "Authorization: Bearer $CF_TOKEN" \
      -H "Content-Type: application/json" \
      -d "{\"type\":\"MX\",\"name\":\"@\",\"content\":\"$MX\",\"priority\":$PRI,\"proxied\":false}" > /dev/null
  done
  
  # Tambah SPF record
  curl -s -X POST "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
    -H "Authorization: Bearer $CF_TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"type":"TXT","name":"@","content":"v=spf1 include:_spf.mx.cloudflare.net ~all","proxied":false}' > /dev/null
  
  # Aktifkan catch-all
  curl -s -X PUT "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/email/routing/rules/catch_all" \
    -H "Authorization: Bearer $CF_TOKEN" \
    -H "Content-Type: application/json" \
    -d "{\"actions\":[{\"type\":\"forward\",\"value\":[\"$GMAIL\"]}],\"matchers\":[{\"type\":\"all\"}],\"enabled\":true}" | jq -r '.success'
  
  echo "  Done: $domain"
done
```

## Verifikasi DNS

```bash
# Cek MX records
dig +short yourdomain.com MX
# Expected: route1/2/3.mx.cloudflare.net

# Cek SPF
dig +short yourdomain.com TXT
# Expected: "v=spf1 include:_spf.mx.cloudflare.net ~all"
```

## Troubleshooting

| Masalah | Solusi |
|---|---|
| Email tidak masuk | Cek MX records sudah pointing ke CF |
| Catch-all tidak jalan | Tunggu 5-10 menit setelah enable |
| Domain "initializing" | NS belum propagate, tunggu 24-48 jam |
| Mau kirim DARI domain email | Perlu service lain (Resend, Mailgun, SES) - CF Email Routing hanya terima, bukan kirim |
| API error "Authentication" | Token CF perlu permission "Email Routing" |

## Limitasi

- **Hanya terima email** (receive), bukan kirim (send)
- **Gratis** tanpa batas
- **Catch-all** bisa aktif/nonaktif per domain
- **Rate limit**: ~1000 email/hari (free plan)

## Tips

1. **Buat alamat spesifik** (info@, support@) daripada hanya catch-all — lebih profesional
2. **Jangan pakai catch-all untuk domain publik** — bisa jadi target spam
3. **Untuk kirim email dari domain**, pakai service seperti Resend.com atau Mailgun
4. **Gmail "Send as"** bisa dikonfigurasi untuk kirim dari alamat domain kamu (Settings → Accounts → Send mail as)

## Link Berguna

- [Cloudflare Email Routing Docs](https://developers.cloudflare.com/email-routing/)
- [Cloudflare API Docs](https://developers.cloudflare.com/api/)
- [Resend.com](https://resend.com) - untuk kirim email dari domain

## License

MIT

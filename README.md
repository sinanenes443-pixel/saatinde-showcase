# Saatinde

**Appointment marketplace for salons, barbers, spas and studios in Türkiye — with a POS panel for businesses and a control tower for the platform.**

Built with Flutter Web and Supabase (PostgreSQL, Auth, Realtime, Storage).

> This repository is a **showcase**: screenshots, features and architecture. The source code is private.

🔗 **Live demo:** [saatinde-six.vercel.app](https://saatinde-six.vercel.app) · Business panel: [saatinde-panel.vercel.app](https://saatinde-panel.vercel.app)

> ⚠️ The live site is a **portfolio demo**: every page carries a demo banner, new business sign-ups are closed, businesses and bookings are not real, and search engines are told not to index it.

> 🇹🇷 Türkçe özet için [aşağıya](#türkçe-özet) bakın.

![Marketplace](docs/screenshots/marketplace.jpg)

---

## What it does

Saatinde is three apps on one database:

| App | For | What you can do |
| --- | --- | --- |
| **Marketplace**  | Customers | Browse businesses by category and city, pick a service and add-ons, choose a staff member (or "any"), book a free 15-minute slot, manage bookings, join a waitlist |
| **Business panel**  | Owners & staff | Register a business, live day timeline, walk-ins, services and add-ons, weekly hours, closed hours, staff, portfolio photos, store settings |
| **Control tower**  | Platform admins | Tenant list with status controls (suspend / reactivate), platform usage and event feed |

A single sign-in page routes each account to the right app by role: customers stay in the marketplace, owners and staff go to the panel, platform admins go to the control tower.

## Screenshots

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/mobile-marketplace.jpg" alt="Marketplace on mobile"></td>
    <td width="33%"><img src="docs/screenshots/mobile-spa.jpg" alt="Spa store page"></td>
    <td width="33%"><img src="docs/screenshots/mobile-nails.jpg" alt="Nail studio store page"></td>
  </tr>
  <tr>
    <td align="center">Marketplace</td>
    <td align="center">Store page: services &amp; portfolio</td>
    <td align="center">Store page: nails &amp; lashes</td>
  </tr>
  <tr>
    <td width="33%"><img src="docs/screenshots/mobile-pet.jpg" alt="Pet groomer store page"></td>
    <td width="33%"><img src="docs/screenshots/mobile-business-signup.jpg" alt="Business sign-up"></td>
    <td width="33%"><img src="docs/screenshots/business-login.jpg" alt="Sign-in with customer and business tabs"></td>
  </tr>
  <tr>
    <td align="center">Pet groomer</td>
    <td align="center">Business sign-up (panel)</td>
    <td align="center">One sign-in, routed by role</td>
  </tr>
</table>

<details>
<summary>Desktop views</summary>

![Marketplace, full page](docs/screenshots/marketplace-full.jpg)
![Store page on desktop](docs/screenshots/store-desktop.jpg)

</details>

## How it works

```mermaid
flowchart LR
  C[Marketplace<br/>Flutter Web] -->|RPC + views| DB[(Supabase<br/>PostgreSQL)]
  P[Business panel<br/>Flutter Web] -->|RLS-scoped tables<br/>+ Realtime| DB
  A[Control tower<br/>Flutter Web] -->|admin RPCs| DB
  DB --- AUTH[Supabase Auth<br/>email · Google · magic link]
  DB --- ST[Storage<br/>portfolio photos]
```

### Booking without double bookings

- The calendar is a **15-minute grid**. A slot's length is the service duration plus selected add-ons, plus any buffer.
- The marketplace fetches a staff member's busy ranges for the day in **one call** (`public_staff_availability`) and computes free slots on the client — no query per slot.
- The real guard is in the database: an **exclusion constraint** (`appointments_staff_no_overlap`) makes overlapping appointments for the same staff member impossible. Bookings go through the `create_customer_booking` RPC.
- If two customers race for the same slot, the loser sees *"Bu saat az önce doldu"* ("this slot was just taken") and the slots refresh.
- "Any staff" merges availability and assigns the first free person per start time.

### Business hours and time zones

- Each day's range comes from `business_hours`, falling back to the business's opening/closing time. Closed periods live in `schedule_blocks`.
- All times are converted with the business's own `timezone` (`Europe/Istanbul` for Turkish businesses).

### Money

- Prices are stored as integer **kuruş** (`*_cents`) — never `double` — and formatted with the `tr_TR` locale.

### Security

- Row Level Security on every table; staff only see their own business's data.
- Roles come from `profiles.role` and a separate `platform_admins` table; admin actions go through `security definer` RPCs.
- Public pages read from dedicated `storefront_*` views that expose only published data.

### Design system

- Dark theme by default in all three apps, color tokens via `context.palette` (no hard-coded colors).
- Status badges cover every `appointment_status` / `tenant_status` value and always include text.
- Tabular figures for numbers, toast notifications, async buttons with loading states.
- Businesses without their own photos get category-matched stock photos (barber, nails, spa, …) instead of random images.

## Tech stack

- **Frontend:** Flutter 3 (web), Dart workspace monorepo, Riverpod, go_router, intl
- **Backend:** Supabase — PostgreSQL (RLS, exclusion constraints, RPCs, views), Auth (email/password, Google OAuth, magic link), Realtime, Storage
- **Hosting:** Vercel (static Flutter web builds)
- **Tests:** Flutter widget/unit tests, SQL scenario tests against a local Postgres (`supabase/test`)

## Team

<table>
  <tr>
    <td align="center" width="160">
      <a href="https://github.com/sinanenes443-pixel"><img src="https://github.com/sinanenes443-pixel.png?size=120" width="80" alt="sinanenes443-pixel"><br><b>@sinanenes443-pixel</b></a><br>Developer
    </td>
    <td align="center" width="160">
      <a href="https://github.com/birkantzgll0"><img src="https://github.com/birkantzgll0.png?size=120" width="80" alt="Birkan Tazegül"><br><b>Birkan Tazegül</b></a><br>Contributor
    </td>
  </tr>
</table>

## Source code

The source code is kept in a **private repository** to protect the product. I am happy to walk through the code, architecture or a live demo — reach me via my [GitHub profile](https://github.com/sinanenes443-pixel).

---

## Türkçe özet

**Saatinde**, Türkiye'deki kuaför, berber, spa, tırnak ve fitness işletmeleri için bir randevu pazaryeridir. Aynı veritabanını kullanan üç uygulamadan oluşur:

- **Pazaryeri:** Müşteriler kategori ve şehre göre işletme bulur, hizmet ve ek hizmet seçer, 15 dakikalık ızgarada boş saate randevu alır.
- **İşletme paneli:** İşletme kaydı, günlük zaman çizelgesi, kapıdan gelen müşteri, hizmetler, çalışma saatleri, kapalı saatler, personel ve portfolyo.
- **Kontrol paneli:** Platform yöneticileri için işletme listesi (askıya alma / yeniden açma), kullanım ve olay akışı.

Öne çıkanlar:
- Çifte rezervasyonu veritabanındaki exclusion constraint engeller; çakışmada "Bu saat az önce doldu" gösterilip slotlar yenilenir.
- Müsaitlik günde tek çağrıyla alınır, boş slotlar istemcide hesaplanır.
- Para her zaman kuruş cinsinden tam sayı tutulur; saatler işletmenin saat dilimine göre gösterilir.
- Her tabloda RLS var; tek giriş ekranı hesabı rolüne göre doğru uygulamaya yönlendirir.

Canlı site bir **portfolyo demosudur**: her sayfada demo şeridi var, yeni işletme kaydı kapalı, işletmeler ve randevular gerçek değil.

Kaynak kod gizli bir repoda tutuluyor; bu repo yalnızca tanıtım amaçlıdır.

**Ekip:** [@sinanenes443-pixel](https://github.com/sinanenes443-pixel) (geliştirici) · [Birkan Tazegül](https://github.com/birkantzgll0) (katkıda bulunan)

Canlı demo: [saatinde-six.vercel.app](https://saatinde-six.vercel.app)

## License

All rights reserved. See [LICENSE](LICENSE).

# Glow Stay MSK Product Specification

## Overview
Glow Stay MSK is a bilingual (Thai/English/Chinese) web and mobile experience for discovering and booking dormitories around Mahasarakham University (MSU). The platform aligns three user roles—students/parents, dorm owners, and the platform administrator—to streamline the booking, payment, and verification lifecycle while delivering a modern, light-blue and light-gray themed UI/UX.

## Authentication
- Landing page displays combined login/register workflow.
- Registration requires choosing one of three roles: student, parent, or dorm owner.
- Email/password credentials with localization-aware labels; default language is Thai.
- Back button present on every step.

## Student & Parent Experience
### Dorm Listing Page
- Card-based grid similar to Shopee product tiles.
- Each card shows cover image, name, price, distance indicator, and a **"จอง / Book"** button.
- Global search bar plus multi-select filter modal:
  - Price: `2,000 – 3,000`, `3,001 – 4,000`, `>= 5,000` THB.
  - Distance from MSU (e.g., "รมย์รัมภา 1 กม.").
  - Room type: fan / air-conditioned.
- Recommendation ribbons ("หอใกล้มหาวิทยาลัย", "หอราคาประหยัด", etc.).

### Dorm Detail Page
- Carousel gallery, textual description, contact phone button, Google Maps deep link.
- Real user reviews: star rating (1–5) + comment + reviewer alias.

### Booking Flow
1. Tap **"จอง"** → Payment page with QR code.
   - Amount: 99 THB per booking to PromptPay `0979949687`.
   - Form collects full name, email, and upload of payment slip.
2. Submit to receive "จองสำเร็จ" confirmation and auto-lock selected room.
3. Redirect to **Outstanding Payments** screen summarizing remaining dues:
   - Deposit (e.g., 3,000 THB), first month rent (e.g., 3,000 THB), optional security charges.
   - Bank account details supplied by dorm owner.
   - Payment deadline: 5 days from reservation; overdue → booking auto-cancelled, 99 THB non-refundable.

### Payment Management
- System monitors 5-day window; unpaid bookings transition to cancelled state, freeing inventory and forfeiting booking fee.

### Reviews
- Authenticated users can submit app-level feedback and dorm reviews.

## Dorm Owner Experience
### Registration & Verification
- Form collects dorm name, address, phone, bankbook cover image, bank account, bank selection, optional security deposit and reservation deposit amounts.
- Submission triggers email notification to admin `Pitchaya25476@gmail.com`.
- Owner dashboard remains in "รอตรวจสอบข้อมูล" state until admin approval.

### Dashboard
- CRUD operations on dorm listings (name, description, price, available rooms, phone, Google Maps link, amenities, gallery uploads).
- Booking management table showing student/parent reservations and payment status.
- Inventory auto-decrements when full payments confirmed; cancellations restore availability.

## Admin (Platform Owner)
- Secure admin portal restricted to `Pitchaya25476@gmail.com` email.
- Capabilities to approve dorm owners, manage all dorm listings, and oversee bookings.

## Localization
- Thai as default language with instant switcher to English and Chinese.
- All static labels and FAQ content available in three languages.

## Help Center Chatbot
- FAQ intents include booking, payments, and contact guidance. Example responses:
  - "จองหอพักต้องทำอย่างไร?" → step-by-step booking instructions.
  - "จองออนไลน์ได้ไหม?" → confirms online booking availability.
  - "ต้องจ่ายเงินมัดจำเท่าไหร่?" → explains policy varies by dorm.
  - "จองล่วงหน้าได้กี่วัน?" → up to 5 days.
  - "ยกเลิกการจองได้เงินคืนไหม?" → conditions for refunds.
  - Payment methods support bank transfer and PromptPay.
  - Contact issues directed to dorm management with phone/LINE info on detail page.

## UI/UX Guidelines
- Light blue primary buttons, light gray backgrounds, consistent back navigation.
- Responsive layout adaptable to mobile and desktop.
- Prominent QR code display on payment pages.

## System Notes
- Booking fee is non-refundable after cancellation due to missed deadline.
- Automatic email notifications triggered for key events (reservation success, payment reminders, cancellations, verification updates).
- All uploaded slips and documents stored securely with audit trails.


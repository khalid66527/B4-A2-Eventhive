# EventHive Server

**EventHive** একটি মডুলার RESTful ব্যাকএন্ড API, যা ইভেন্ট ম্যানেজমেন্ট এবং টিকিট বুকিংয়ের জন্য তৈরি করা হয়েছে। এই প্রজেক্টটি **Node.js**, **TypeScript (`strict: true`)**, **Express 5**, এবং **PostgreSQL** (`pg.Pool` ও প্যারামিটারাইজড raw SQL কুয়েরি) ব্যবহার করে তৈরি করা হয়েছে।

---

## সংক্ষিপ্ত বিবরণ ও মূল ফিচারসমূহ

- **অথেনটিকেশন ও রোল-ভিত্তিক অ্যাক্সেস কন্ট্রোল (`attendee`, `organizer`):**
  - ইউজার রেজিস্ট্রেশনে `bcrypt` পাসওয়ার্ড হ্যাশিং (`10` সল্ট রাউন্ড) এবং JWT-ভিত্তিক অথেনটিকেশন (`{ id, role }`) ব্যবহার করা হয়েছে।
  - রোল এনফোর্সমেন্ট (`organizer` ছাড়া কেউ ইভেন্ট তৈরি বা ম্যানেজ করতে পারবে না) এবং কঠোর রিসোর্স ওনারশিপ চেক (`404` অস্তিত্ব যাচাই আগে, এরপর `403` ওনারশিপ যাচাই)।
- **পাবলিক ইভেন্ট ব্রাউজিং ও সার্চ:**
  - সব ইভেন্ট সবার জন্য উন্মুক্ত (`created_at DESC` অনুযায়ী নতুন ইভেন্ট আগে) এবং `title` বা `description`-এর ওপর case-insensitive আংশিক সার্চ (`ILIKE`) করা যায়।
  - সিঙ্গেল ইভেন্ট ডিটেইলসে নেস্টেড `organizer` (`{ id, name, email }`) অবজেক্ট যুক্ত থাকে।
- **সিট ইনভেন্টরি ও ট্রানজেকশন সেফটি:**
  - ইভেন্ট তৈরির সময় `available_seats` স্বয়ংক্রিয়ভাবে `total_seats`-এর সমান হয়, এবং `total_seats` আপডেট করলে `new_total_seats - sold` অনুযায়ী পুনরায় হিসাব হয়।
  - কোনো ইভেন্টে `confirmed` বুকিং থাকলে ইভেন্টটি ডিলিট করা যাবে না; তবে `cancelled` বুকিং থাকলে ইভেন্ট ডিলিট করার সাথে সাথে ক্যাসকেড ডিলিট হয়ে যাবে।
  - টিকিট বুকিং ও ক্যানসেলেশনের সময় অ্যাটমিক PostgreSQL ট্রানজেকশন (`BEGIN` / `FOR UPDATE` / `COMMIT` / `ROLLBACK`) ব্যবহার করা হয়েছে, যাতে রেস কন্ডিশন না ঘটে এবং ক্যানসেল করলে সিট স্বয়ংক্রিয়ভাবে ফিরে আসে।
- **সেন্ট্রালাইজড এরর হ্যান্ডলিং:**
  - কাস্টম `AppError` ক্লাস এবং Express 5 গ্লোবাল এরর মিডলওয়্যার ব্যবহার করে সামঞ্জস্যপূর্ণ JSON রেসপন্স দেওয়া হয়—কখনো স্ট্যাক ট্রেস বা raw SQL এরর প্রকাশ করা হয় না।

---

## লাইভ ডিপ্লয়মেন্ট ও লিংকসমূহ (ডেমো)

> **নোট:** নিচে লাইভ URL এবং ইন্টারভিউ ভিডিওর জায়গায় ডেমো লিংক দেওয়া আছে—ডিপ্লয় ও ভিডিও আপলোড সম্পন্ন হলে আপনার নিজস্ব লিংক দিয়ে আপডেট করে নেবেন।

- **লাইভ API বেস URL:** `https://demo-eventhive-server.vercel.app` *(ডেমো — পরে আপডেট করতে হবে)*
- **হেলথ চেক এন্ডপয়েন্ট:** `https://demo-eventhive-server.vercel.app/health` *(ডেমো — পরে আপডেট করতে হবে)*
- **GitHub রিপোজিটরি:** [https://github.com/khalid66527/B4-A2-Eventhive](https://github.com/khalid66527/B4-A2-Eventhive)
- **টেকনিক্যাল ইন্টারভিউ ভিডিও:** `https://drive.google.com/file/d/YOUR_VIDEO_ID_HERE/view?usp=sharing` *(ডেমো — আপনার নিজের ভিডিও লিংক দিন)*

---

## টেক স্ট্যাক ও আর্কিটেকচার

| স্তর / টুল | পছন্দ |
| --- | --- |
| **রানটাইম** | Node.js (LTS 22.x / 24.x) |
| **ভাষা** | TypeScript (`strict: true`) |
| **ফ্রেমওয়ার্ক** | Express `5.x` |
| **ডাটাবেস** | নেটিভ `pg` (`Pool`)-এর মাধ্যমে PostgreSQL — কোনো ORM নেই |
| **SQL নিরাপত্তা** | প্রতিটি কুয়েরিতে প্যারামিটারাইজড raw SQL (`$1, $2, ...`) |
| **পাসওয়ার্ড হ্যাশিং** | `bcrypt` (10 সল্ট রাউন্ড) |
| **অথ টোকেন** | `jsonwebtoken` (JWT) |
| **ভ্যালিডেশন** | `zod` রিকোয়েস্ট ভ্যালিডেশন |
| **আর্কিটেকচার** | ফিচার-ভিত্তিক মডুলার লেয়ার্ড ডিজাইন (`route → controller → service` + `validation`) |
| **ডিপ্লয়মেন্ট** | Vercel (`@vercel/node`) |

---

## ডাটাবেস স্কিমা সারসংক্ষেপ

সার্ভার চালু হওয়ার সময় বা সার্ভারলেস কোল্ড স্টার্টে টেবিলগুলো অনুপস্থিত থাকলে `initDatabase()` ফাংশন স্বয়ংক্রিয়ভাবে টেবিল তৈরি করে নেয় (`CREATE TABLE IF NOT EXISTS`)।

### ১. `users`
| কলাম | কনস্ট্রেইন্ট | বিবরণ |
| --- | --- | --- |
| `id` | `SERIAL PRIMARY KEY` | অটো-ইনক্রিমেন্ট ইউজার আইডি |
| `name` | `VARCHAR(150) NOT NULL` | ইউজারের পূর্ণ নাম |
| `email` | `VARCHAR(255) NOT NULL UNIQUE` | লোয়ারকেসড ইউনিক লগইন ইমেইল |
| `password` | `TEXT NOT NULL` | `bcrypt` হ্যাশ করা পাসওয়ার্ড (রেসপন্সে কখনো পাঠানো হয় না) |
| `role` | `VARCHAR(20) NOT NULL DEFAULT 'attendee' CHECK (role IN ('attendee', 'organizer'))` | অ্যাক্সেস কন্ট্রোল রোল |
| `created_at` | `TIMESTAMPTZ NOT NULL DEFAULT NOW()` | তৈরির সময় |
| `updated_at` | `TIMESTAMPTZ NOT NULL DEFAULT NOW()` | সর্বশেষ আপডেটের সময় |

### ২. `events`
| কলাম | কনস্ট্রেইন্ট | বিবরণ |
| --- | --- | --- |
| `id` | `SERIAL PRIMARY KEY` | অটো-ইনক্রিমেন্ট ইভেন্ট আইডি |
| `title` | `VARCHAR(200) NOT NULL` | ইভেন্টের শিরোনাম |
| `description` | `TEXT NOT NULL` | ইভেন্টের বিস্তারিত বিবরণ |
| `category` | `VARCHAR(100) NOT NULL` | ক্যাটাগরি ট্যাগ (যেমন: `tech`, `music`, `workshop`) |
| `date` | `TIMESTAMPTZ NOT NULL` | নির্ধারিত তারিখ ও সময় |
| `location` | `VARCHAR(255) NOT NULL` | ভেন্যু বা অনলাইন লিংক |
| `total_seats` | `INTEGER NOT NULL CHECK (total_seats > 0)` | সর্বোচ্চ টিকিট ধারণক্ষমতা |
| `available_seats` | `INTEGER NOT NULL CHECK (available_seats >= 0)` | বর্তমান খালি সিট (`chk_available_le_total: available_seats <= total_seats`) |
| `price` | `NUMERIC(10, 2) NOT NULL CHECK (price >= 0)` | প্রতিটি টিকিটের মূল্য |
| `organizer_id` | `INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE` | আয়োজক ইউজারের আইডি |
| `created_at` | `TIMESTAMPTZ NOT NULL DEFAULT NOW()` | তৈরির সময় |
| `updated_at` | `TIMESTAMPTZ NOT NULL DEFAULT NOW()` | ইভেন্ট বা সিট পরিবর্তনের সময় আপডেট হয় |

### ৩. `bookings`
| কলাম | কনস্ট্রেইন্ট | বিবরণ |
| --- | --- | --- |
| `id` | `SERIAL PRIMARY KEY` | অটো-ইনক্রিমেন্ট বুকিং আইডি |
| `event_id` | `INTEGER NOT NULL REFERENCES events(id) ON DELETE CASCADE` | সংশ্লিষ্ট ইভেন্ট (`cancelled` বুকিং ইভেন্ট ডিলিট হলে ক্যাসকেড ডিলিট হয়) |
| `attendee_id` | `INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE` | বুকিংকারী ইউজারের আইডি |
| `tickets_booked` | `INTEGER NOT NULL CHECK (tickets_booked > 0)` | বুক করা সিটের সংখ্যা |
| `total_price` | `NUMERIC(10, 2) NOT NULL CHECK (total_price >= 0)` | `tickets_booked * event.price` অনুযায়ী হিসাব করা মোট মূল্য |
| `status` | `VARCHAR(20) NOT NULL DEFAULT 'confirmed' CHECK (status IN ('confirmed', 'cancelled'))` | বুকিংয়ের অবস্থা |
| `created_at` | `TIMESTAMPTZ NOT NULL DEFAULT NOW()` | তৈরির সময় |
| `updated_at` | `TIMESTAMPTZ NOT NULL DEFAULT NOW()` | বুকিং ক্যানসেল করলে আপডেট হয় |

---

## লোকাল সেটআপ ও এনভায়রনমেন্ট ভ্যারিয়েবল

### ১. ক্লোন ও ইনস্টল
```bash
git clone https://github.com/khalid66527/B4-A2-Eventhive.git
cd B4-A2-Eventhive
npm install
```

### ২. এনভায়রনমেন্ট ভ্যারিয়েবল কনফিগারেশন
প্রজেক্টের রুট ডিরেক্টরিতে একটি `.env` ফাইল তৈরি করুন (নমুনার জন্য [.env.example](./.env.example) দেখুন):

```env
PORT=5000
DATABASE_URL=postgresql://username:password@localhost:5432/eventhive
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRES_IN=7d
```

| ভ্যারিয়েবল | প্রয়োজনীয়তা | বিবরণ |
| --- | --- | --- |
| `PORT` | ঐচ্ছিক (ডিফল্ট `5000`) | লোকাল HTTP সার্ভার পোর্ট (`1–65535`) |
| `DATABASE_URL` | আবশ্যক | PostgreSQL কানেকশন স্ট্রিং (`postgres://` অথবা `postgresql://`) |
| `JWT_SECRET` | আবশ্যক | JWT টোকেন সাইন ও ভেরিফাই করার গোপন কী |
| `JWT_EXPIRES_IN` | ঐচ্ছিক (ডিফল্ট `7d`) | JWT মেয়াদ উত্তীর্ণ হওয়ার সময়সীমা (যেমন: `7d`, `24h`) |

### ৩. লোকালে রান ও বিল্ড করা
```bash
# ডেভেলপমেন্ট মোড (tsx দিয়ে হট রিলোডসহ)
npm run dev

# TypeScript টাইপ-চেক ও dist/ ফোল্ডারে কম্পাইল করা
npm run build

# কম্পাইল করা প্রোডাকশন বিল্ড চালু করা
npm start
```

---

## অথেনটিকেশন ও এরর হ্যান্ডলিং নিয়মাবলি

- **JWT পেলোড:** `{ "id": <user_id>, "role": "attendee" | "organizer" }`
- **Authorization হেডার:** প্রতিটি প্রোটেক্টেড এন্ডপয়েন্ট নিচের দুটি ফরম্যাটেই টোকেন গ্রহণ করে:
  - `Authorization: Bearer <JWT_TOKEN>`
  - `Authorization: <JWT_TOKEN>`
- **`:id` এন্ডপয়েন্টে চেক করার ক্রম:** প্রথমে রিসোর্সটি আছে কিনা যাচাই করা হয় (`404 Not Found`), এরপর ওনারশিপ বা পারমিশন যাচাই করা হয় (`403 Forbidden`)।

### রেসপন্স ফরম্যাট

**সফল রেসপন্স (Success Response):**
```json
{
  "success": true,
  "message": "Operation description",
  "data": {}
}
```

**ভ্যালিডেশন এরর রেসপন্স (Validation Error Response):**
```json
{
  "success": false,
  "message": "Validation Error",
  "errors": [
    {
      "field": "tickets_booked",
      "message": "Tickets booked must be greater than 0"
    }
  ]
}
```

**বিজনেস / অথ এরর রেসপন্স (Business / Auth Error Response):**
```json
{
  "success": false,
  "message": "Insufficient available seats for this event"
}
```

### HTTP স্ট্যাটাস কোডসমূহ

| কোড | অর্থ |
| --- | --- |
| `200` | সফল `GET`, `PATCH`, অথবা `DELETE` রিকোয়েস্ট |
| `201` | সফল `POST` রিসোর্স তৈরি |
| `400` | ভ্যালিডেশন এরর, অবৈধ ইনপুট/আইডি, অতীতের ইভেন্ট তারিখ, অপর্যাপ্ত সিট, বিক্রি হওয়া টিকিটের চেয়ে কম `total_seats`, অথবা কনফার্মড বুকিং থাকা ইভেন্ট ডিলিটের চেষ্টা |
| `401` | অনুপস্থিত, বিকৃত, মেয়াদোত্তীর্ণ বা অবৈধ JWT টোকেন, অথবা ভুল লগইন তথ্য |
| `403` | বৈধ টোকেন কিন্তু অপর্যাপ্ত রোল পারমিশন, অর্গানাইজার কর্তৃক নিজের ইভেন্ট বুক করার চেষ্টা, বা অন্যের রিসোর্স পরিবর্তনের চেষ্টা |
| `404` | ইভেন্ট বা বুকিং পাওয়া যায়নি |
| `409` | সাইনআপে ডুপ্লিকেট ইমেইল বা আগে থেকেই ক্যানসেল হওয়া বুকিং পুনরায় ক্যানসেলের চেষ্টা |
| `500` | অপ্রত্যাশিত সার্ভার বা ডাটাবেস ত্রুটি (স্ট্যাক ট্রেস ও raw SQL এরর কখনোই প্রকাশ করা হয় না) |

---

## API এন্ডপয়েন্ট ডকুমেন্টেশন

বেস URL (ডেমো প্রোডাকশন): `https://demo-eventhive-server.vercel.app`  
বেস URL (লোকাল): `http://localhost:5000`

> ইউটিলিটি এন্ডপয়েন্ট: `GET /` রুট সার্ভার স্ট্যাটাস রেসপন্স (`200`) রিটার্ন করে এবং `GET /health` PostgreSQL কানেক্টিভিটি যাচাই করে (`200` / `503`)।

---

### অথেনটিকেশন মডিউল (Authentication Module)

#### ১. ইউজার রেজিস্ট্রেশন
- **এন্ডপয়েন্ট:** `POST /api/v1/auth/signup`
- **অ্যাক্সেস:** পাবলিক
- **রিকোয়েস্ট বডি:** (`role` ঐচ্ছিক; না দিলে ডিফল্ট `attendee` হয়; শুধুমাত্র `attendee` বা `organizer` গ্রহণযোগ্য)
```json
{
  "name": "Sarah Connor",
  "email": "sarah@eventhive.com",
  "password": "securePassword123",
  "role": "organizer"
}
```
- **সফল রেসপন্স (`201 Created`):**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "id": 1,
    "name": "Sarah Connor",
    "email": "sarah@eventhive.com",
    "role": "organizer",
    "created_at": "2026-11-15T09:00:00.000Z",
    "updated_at": "2026-11-15T09:00:00.000Z"
  }
}
```
- **এরর কেস:** `400` ভ্যালিডেশন ব্যর্থ · `409` ইমেইলটি আগে থেকেই নিবন্ধিত

---

#### ২. ইউজার লগইন
- **এন্ডপয়েন্ট:** `POST /api/v1/auth/login`
- **অ্যাক্সেস:** পাবলিক
- **রিকোয়েস্ট বডি:**
```json
{
  "email": "sarah@eventhive.com",
  "password": "securePassword123"
}
```
- **সফল রেসপন্স (`200 OK`):**
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": 1,
      "name": "Sarah Connor",
      "email": "sarah@eventhive.com",
      "role": "organizer"
    }
  }
}
```
- **এরর কেস:** `400` ভ্যালিডেশন ব্যর্থ · `401` ভুল ইমেইল বা পাসওয়ার্ড (ভুল ইমেইল এবং ভুল পাসওয়ার্ড—উভয় ক্ষেত্রেই একই মেসেজ রিটার্ন করা হয়)

---

### ইভেন্টস মডিউল (Events Module)

#### ৩. ইভেন্ট তৈরি করা
- **এন্ডপয়েন্ট:** `POST /api/v1/events`
- **অ্যাক্সেস:** প্রোটেক্টেড (শুধুমাত্র `organizer` রোল)
- **হেডার:** `Authorization: Bearer <JWT_TOKEN>` (অথবা `Authorization: <JWT_TOKEN>`)
- **রিকোয়েস্ট বডি:** (`organizer_id` টোকেনের `req.user.id` থেকে নেওয়া হয় এবং `available_seats` শুরুতে `total_seats`-এর সমান থাকে)
```json
{
  "title": "TypeScript Advanced Architecture",
  "description": "Deep dive into enterprise TS patterns and modular design.",
  "category": "tech",
  "date": "2026-12-10T10:00:00.000Z",
  "location": "Dhaka Tech Hub",
  "total_seats": 50,
  "price": 1500.00
}
```
- **সফল রেসপন্স (`201 Created`):**
```json
{
  "success": true,
  "message": "Event created successfully",
  "data": {
    "id": 1,
    "title": "TypeScript Advanced Architecture",
    "description": "Deep dive into enterprise TS patterns and modular design.",
    "category": "tech",
    "date": "2026-12-10T10:00:00.000Z",
    "location": "Dhaka Tech Hub",
    "total_seats": 50,
    "available_seats": 50,
    "price": "1500.00",
    "organizer_id": 1,
    "created_at": "2026-11-15T10:30:00.000Z",
    "updated_at": "2026-11-15T10:30:00.000Z"
  }
}
```
- **এরর কেস:** `400` ভ্যালিডেশন ব্যর্থ · `401` অননুমোদিত · `403` নিষিদ্ধ (অর্গানাইজার না হলে)

---

#### ৪. সব ইভেন্ট দেখা
- **এন্ডপয়েন্ট:** `GET /api/v1/events` (ঐচ্ছিক কুয়েরি: `GET /api/v1/events?search=TypeScript`)
- **অ্যাক্সেস:** পাবলিক
- **কুয়েরি প্যারামিটার:**
  - `search` *(ঐচ্ছিক)*: `title` বা `description`-এ case-insensitive আংশিক মিল (`ILIKE`)। `search` না দিলে সব ইভেন্ট `created_at DESC` ক্রমে রিটার্ন করে।
- **সফল রেসপন্স (`200 OK`):** (কোনো ইভেন্ট না মিললে `data: []`)
```json
{
  "success": true,
  "message": "Events retrieved successfully",
  "data": [
    {
      "id": 1,
      "title": "TypeScript Advanced Architecture",
      "description": "Deep dive into enterprise TS patterns and modular design.",
      "category": "tech",
      "date": "2026-12-10T10:00:00.000Z",
      "location": "Dhaka Tech Hub",
      "total_seats": 50,
      "available_seats": 50,
      "price": "1500.00",
      "organizer_id": 1,
      "created_at": "2026-11-15T10:30:00.000Z",
      "updated_at": "2026-11-15T10:30:00.000Z"
    }
  ]
}
```

---

#### ৫. আইডি দিয়ে নির্দিষ্ট ইভেন্ট দেখা
- **এন্ডপয়েন্ট:** `GET /api/v1/events/:id`
- **অ্যাক্সেস:** পাবলিক
- **পাথ প্যারামিটার:** `id` (ধনাত্মক পূর্ণসংখ্যা)
- **সফল রেসপন্স (`200 OK`):**
```json
{
  "success": true,
  "message": "Event retrieved successfully",
  "data": {
    "id": 1,
    "title": "TypeScript Advanced Architecture",
    "description": "Deep dive into enterprise TS patterns and modular design.",
    "category": "tech",
    "date": "2026-12-10T10:00:00.000Z",
    "location": "Dhaka Tech Hub",
    "total_seats": 50,
    "available_seats": 50,
    "price": "1500.00",
    "organizer_id": 1,
    "created_at": "2026-11-15T10:30:00.000Z",
    "updated_at": "2026-11-15T10:30:00.000Z",
    "organizer": {
      "id": 1,
      "name": "Sarah Connor",
      "email": "sarah@eventhive.com"
    }
  }
}
```
- **এরর কেস:** `400` অবৈধ ইভেন্ট আইডি · `404` ইভেন্ট পাওয়া যায়নি

---

#### ৬. ইভেন্ট আপডেট করা
- **এন্ডপয়েন্ট:** `PATCH /api/v1/events/:id`
- **অ্যাক্সেস:** প্রোটেক্টেড (শুধুমাত্র ইভেন্টটির সৃষ্টিকারী `organizer`)
- **হেডার:** `Authorization: Bearer <JWT_TOKEN>` (অথবা `Authorization: <JWT_TOKEN>`)
- **আপডেটযোগ্য ফিল্ডসমূহ:** `title`, `description`, `category`, `date`, `location`, `total_seats`, `price` *(কমপক্ষে একটি ফিল্ড দেওয়া আবশ্যক)*
- **বিজনেস রুলস:**
  - ডায়নামিক প্যারামিটারাইজড `SET` ক্লজ দিয়ে শুধুমাত্র পাঠানো ফিল্ড ও `updated_at = NOW()` আপডেট করা হয়।
  - `total_seats` আপডেট করা হলে `available_seats = new_total_seats - sold` (`confirmed` বুকিংগুলোর `tickets_booked`-এর যোগফল)। `available_seats < 0` হলে `400` দিয়ে বাতিল করা হয়।
  - `price` পরিবর্তন করলে তা শুধু ভবিষ্যতের বুকিংয়ের ক্ষেত্রে প্রযোজ্য হয়; আগের বুকিংগুলোর `total_price` অপরিবর্তিত থাকে।
- **রিকোয়েস্ট বডি:**
```json
{
  "title": "TypeScript Masterclass",
  "total_seats": 60
}
```
- **সফল রেসপন্স (`200 OK`):**
```json
{
  "success": true,
  "message": "Event updated successfully",
  "data": {
    "id": 1,
    "title": "TypeScript Masterclass",
    "description": "Deep dive into enterprise TS patterns and modular design.",
    "category": "tech",
    "date": "2026-12-10T10:00:00.000Z",
    "location": "Dhaka Tech Hub",
    "total_seats": 60,
    "available_seats": 60,
    "price": "1500.00",
    "organizer_id": 1,
    "created_at": "2026-11-15T10:30:00.000Z",
    "updated_at": "2026-11-15T11:00:00.000Z"
  }
}
```
- **এরর কেস:** `400` ভ্যালিডেশন ব্যর্থ / খালি বডি / বিক্রি হওয়া টিকিটের চেয়ে কম `total_seats` · `401` অননুমোদিত · `403` ইভেন্টের মালিক নন · `404` ইভেন্ট পাওয়া যায়নি

---

#### ৭. ইভেন্ট ডিলিট করা
- **এন্ডপয়েন্ট:** `DELETE /api/v1/events/:id`
- **অ্যাক্সেস:** প্রোটেক্টেড (শুধুমাত্র ইভেন্টটির সৃষ্টিকারী `organizer`)
- **হেডার:** `Authorization: Bearer <JWT_TOKEN>` (অথবা `Authorization: <JWT_TOKEN>`)
- **বিজনেস রুলস:**
  - ইভেন্টে কোনো `confirmed` বুকিং থাকলে `400` রিটার্ন করে ডিলিট করা থেকে বিরত রাখা হয়।
  - অন্যথায় ইভেন্টটি ডিলিট হয়ে যায় (এবং যেকোনো `cancelled` বুকিং `ON DELETE CASCADE`-এর মাধ্যমে সাথে সাথে ডিলিট হয়ে যায়)।
- **সফল রেসপন্স (`200 OK`):**
```json
{
  "success": true,
  "message": "Event deleted successfully",
  "data": null
}
```
- **এরর কেস:** `400` অবৈধ আইডি / ইভেন্টে কনফার্মড বুকিং রয়েছে · `401` অননুমোদিত · `403` ইভেন্টের মালিক নন · `404` ইভেন্ট পাওয়া যায়নি

---

### বুকিংস মডিউল (Bookings Module)

#### ৮. ইভেন্ট টিকিট বুক করা
- **এন্ডপয়েন্ট:** `POST /api/v1/bookings`
- **অ্যাক্সেস:** প্রোটেক্টেড (`attendee` অথবা `organizer`, তবে নিজের তৈরি ইভেন্ট বুক করা যাবে না)
- **হেডার:** `Authorization: Bearer <JWT_TOKEN>` (অথবা `Authorization: <JWT_TOKEN>`)
- **রিকোয়েস্ট বডি:**
```json
{
  "event_id": 1,
  "tickets_booked": 2
}
```
- **বিজনেস রুলস:**
  - ইভেন্ট না থাকলে `404`, অর্গানাইজার নিজের ইভেন্ট বুক করতে চাইলে `403`, ইভেন্টের তারিখ পার হয়ে গেলে বা `available_seats < tickets_booked` হলে `400` রিটার্ন করে।
  - অ্যাটমিক ট্রানজেকশন (`FOR UPDATE`)-এর ভেতর `total_price = event.price * tickets_booked` হিসাব করে, `available_seats` কমায় এবং `status: "confirmed"` দিয়ে বুকিং রেকর্ড তৈরি করে।
- **সফল রেসপন্স (`201 Created`):**
```json
{
  "success": true,
  "message": "Tickets booked successfully",
  "data": {
    "id": 1,
    "event_id": 1,
    "attendee_id": 2,
    "tickets_booked": 2,
    "total_price": "3000.00",
    "status": "confirmed",
    "created_at": "2026-11-15T11:15:00.000Z",
    "updated_at": "2026-11-15T11:15:00.000Z"
  }
}
```
- **এরর কেস:** `400` ভ্যালিডেশন ব্যর্থ / ইভেন্টের সময় শেষ / পর্যাপ্ত সিট নেই · `401` অননুমোদিত · `403` অর্গানাইজারের নিজের ইভেন্ট বুক করার চেষ্টা · `404` ইভেন্ট পাওয়া যায়নি

---

#### ৯. ইউজারের বুকিং তালিকা দেখা
- **এন্ডপয়েন্ট:** `GET /api/v1/bookings`
- **অ্যাক্সেস:** প্রোটেক্টেড (যেকোনো অথেনটিকেটেড ইউজার; শুধুমাত্র `req.user.id`-এর নিজস্ব বুকিংগুলো নতুন থেকে পুরনো ক্রমে রিটার্ন করে)
- **হেডার:** `Authorization: Bearer <JWT_TOKEN>` (অথবা `Authorization: <JWT_TOKEN>`)
- **সফল রেসপন্স (`200 OK`):** (কোনো বুকিং না থাকলে `data: []`)
```json
{
  "success": true,
  "message": "Bookings retrieved successfully",
  "data": [
    {
      "id": 1,
      "event": {
        "id": 1,
        "title": "TypeScript Masterclass",
        "date": "2026-12-10T10:00:00.000Z",
        "location": "Dhaka Tech Hub"
      },
      "tickets_booked": 2,
      "total_price": "3000.00",
      "status": "confirmed",
      "created_at": "2026-11-15T11:15:00.000Z"
    }
  ]
}
```
- **এরর কেস:** `401` অনুপস্থিত বা অবৈধ টোকেন

---

#### ১০. বুকিং ক্যানসেল করা
- **এন্ডপয়েন্ট:** `PATCH /api/v1/bookings/:id/cancel`
- **অ্যাক্সেস:** প্রোটেক্টেড (শুধুমাত্র বুকিংয়ের মালিক)
- **হেডার:** `Authorization: Bearer <JWT_TOKEN>` (অথবা `Authorization: <JWT_TOKEN>`)
- **বিজনেস রুলস:**
  - প্রথমে বুকিংয়ের অস্তিত্ব (`404`) ও মালিকানা (`403`) যাচাই করে।
  - আগে থেকেই `cancelled` হলে `409` এবং ইভেন্টের তারিখ পার হয়ে গেলে `400` রিটার্ন করে।
  - ট্রানজেকশনের মধ্যে বুকিং `status` পরিবর্তন করে `"cancelled"` করে এবং `tickets_booked` পুনরায় `events.available_seats`-এ যোগ করে দেয়।
- **সফল রেসপন্স (`200 OK`):**
```json
{
  "success": true,
  "message": "Booking cancelled successfully",
  "data": {
    "id": 1,
    "event_id": 1,
    "attendee_id": 2,
    "tickets_booked": 2,
    "total_price": "3000.00",
    "status": "cancelled",
    "created_at": "2026-11-15T11:15:00.000Z",
    "updated_at": "2026-11-15T12:00:00.000Z"
  }
}
```
- **এরর কেস:** `400` অবৈধ বুকিং আইডি / ইভেন্টের সময় শেষ · `401` অননুমোদিত · `403` বুকিংয়ের মালিক নন · `404` বুকিং পাওয়া যায়নি · `409` বুকিং আগে থেকেই ক্যানসেল করা হয়েছে

---

## ফোল্ডার স্ট্রাকচার

```text
B4-A2-Eventhive/
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
├── package.json
├── package-lock.json
├── tsconfig.json
├── vercel.json
└── src/
    ├── app.ts
    ├── server.ts
    ├── config/
    │   ├── db.ts
    │   └── env.ts
    ├── middleware/
    │   ├── auth.middleware.ts
    │   └── error.middleware.ts
    ├── modules/
    │   ├── auth/
    │   │   ├── auth.controller.ts
    │   │   ├── auth.route.ts
    │   │   ├── auth.service.ts
    │   │   └── auth.validation.ts
    │   ├── event/
    │   │   ├── event.controller.ts
    │   │   ├── event.route.ts
    │   │   ├── event.service.ts
    │   │   └── event.validation.ts
    │   └── booking/
    │       ├── booking.controller.ts
    │       ├── booking.route.ts
    │       ├── booking.service.ts
    │       └── booking.validation.ts
    ├── types/
    │   └── express.d.ts
    └── utils/
        └── appError.ts
```

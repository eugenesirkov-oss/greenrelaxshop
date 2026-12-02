# Green Relaxed Shop — Next.js 15 + Supabase

Повноцінна Full-Stack версія інтернет-магазину **Green Relaxed Shop** на **Next.js (App Router + TypeScript + Tailwind CSS)** та **Supabase (PostgreSQL)**.

## Швидкий старт

1. **Встановіть залежності:**
   ```bash
   npm install
   ```

2. **Налаштуйте базу даних Supabase:**
   - Створіть проект на [supabase.com](https://supabase.com).
   - Відкрийте **SQL Editor** та виконайте скрипт із файлу `supabase/schema.sql` (створить таблиці `products`, `promo_codes`, `orders`, RLS-політики та початкові 4 товари + промокод `NEW200`).

3. **Додайте змінні середовища:**
   Скопіюйте `.env.example` у `.env.local` та вставте ключі з **Project Settings → API**:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=...
   NEXT_PUBLIC_SUPABASE_ANON_KEY=...
   SUPABASE_SERVICE_ROLE_KEY=...
   TELEGRAM_BOT_TOKEN=...      # опціонально: сповіщення про замовлення
   TELEGRAM_ADMIN_CHAT_ID=...  # опціонально
   ```

4. **Запустіть локально або задеплойте:**
   ```bash
   npm run dev
   ```
   Для продакшену достатньо підключити репозиторій до **Vercel** або **Cloudflare Pages** і додати ті ж змінні середовища.

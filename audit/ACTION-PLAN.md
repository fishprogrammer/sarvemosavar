# Action Plan — سرو مصور — 2026/12/05 13:29

## GSC (live 2026-12-05)
- Indexed **48** / Not indexed **305** (۷ دلیل)
- ۴۰۴: **54** — Validation **Failed**
- CNI: **107** — Validation **Failed**
- Redirect: 61 · Alternate canonical: 53 · **noindex: 25** · Duplicate: 3 · Discovered CNI: 2

## اولویت ۱ — ۴۰۴ زنده
- `https://sarvemosavar.ir/سلام-دنیا/`
- `https://sarvemosavar.ir/product/بک-لایت/`
- `https://sarvemosavar.ir/product/سولیت/`
- `https://sarvemosavar.ir/product/فتو-گلاسه/`
- `https://sarvemosavar.ir/product/ونیل-براق/`
- `https://sarvemosavar.ir/blog/paper-label-guide/studio_sarv_ir`
- `https://sarvemosavar.ir/wp-login.php`
- `https://sarvemosavar.ir/my-account/?action=register`
- `https://sarvemosavar.ir/my-account/lost-password/`

## اولویت ۲ — هدف‌های مرده (soft 404)
- /shop/products/lbl-pvcwhite → /shop/products/white-pvc-label
- /shop/products/shabrang-label → /shop/products/echo-shabrang
- /shop/products/pvc-lable → /shop/products/glassory-pvc-label
- /shop/products/lbl-egg → /shop/products/destructible-security-label
- /product/لیبل-هلوگرام/ → /shop/products/hologram (was /shop)

## اولویت ۳ — noindex
- درست بماند: `/login` `/cart` `/checkout`
- الان indexable: `/contact` `/about` `/blog`
- ریدایرکت: feedها، `wp-login.php`، `blog/*/studio_sarv*`

## تسک‌ها
- [critical] دیپلوی edge overrides در proxy.ts (۴۰۴های باقی + retarget PDPهای مرده + هولوگرام)
- [high] Sync همان قوانین در SEO Studio/CRM تا hit_count و UI هم‌تراز edge شود
- [high] Validate Fix دوباره برای Not found (404) بعد از دیپلوی
- [high] بررسی سطل noindex: تأیید login/cart صحیح؛ ریدایرکت feed و wp-login
- [high] کار روی CNI ۱۰۷: تقویت داخلی‌لینک و محتوای PDP/بلاگ ایندکس‌شده
- [medium] بهبود CTR فرصت‌ها: لیبل dtf، خرید لیبل ژله‌ای، uvdtf

## داشبورد کارفرما
https://fishprogrammer.github.io/sarvemosavar/

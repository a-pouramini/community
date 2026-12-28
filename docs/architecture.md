# معماری و همگام‌سازی | Architecture and synchronization

## وضعیت

این سند مرزهای طراحی پیشنهادی برای اتصال مخزن جامعه به پلتفرم را ثبت می‌کند. کاتالوگ فعلی دستیارساز امکان همگام‌سازی دستی با Git checkout مورد اعتماد را دارد؛ اتصال همین مخزن جدید، Webhook و انتشار خودکار هنوز تأیید یا فعال نشده‌اند.

## منابع حقیقت

| دامنه | مالک |
|---|---|
| فایل‌ها، دستورالعمل‌ها، منابع عمومی، تاریخچه | Git / community |
| وضعیت انتشار کاتالوگ، پروفایل، مجوز، نصب، اعتبارسنجی اجرا | NocoBase |
| محتوا و منابع اختصاصی Database-backed | NocoBase |
| صفحات عمومی، جست‌وجوی کاتالوگ و نمایش آثار تأییدشده | Astro |
| embedding، index، تنظیمات بازیابی و اجرای ابزار | محیط اجرایی |

Git-backed resources retain an immutable source reference (repository, approved branch/commit, path and digest). NocoBase stores the catalog record and workflow state, not an independently editable copy of Git-owned content. Database-backed resources remain editable independently.

```text
GitHub PR -> review -> approved commit
                            |
                       verified sync
                            v
                NocoBase draft -> review -> publish
                    |                         |
                    | runtime import          v
                    | (separate)             Astro SSR
                    v
            native skills / knowledge / tools
```

Editorial Markdown is sourced from a reviewed Git commit, validated, built by Astro and published as a versioned release. Editing the repository alone does not deploy the site. Catalog publication changes do not require a rebuild.

## قرارداد همگام‌سازی

- فقط شاخه و مخازن تنظیم‌شده و مورد اعتماد را بخوانید؛ خواندن کامل و موفق snapshot لازم است.
- منابع جدید و تغییرکرده وارد پیش‌نویس/بازبینی شوند. بازگردانی فایل حذف‌شده به انتشار خودکار منجر نشود.
- حذف قطعی فایل از شاخه مورد تأیید، رکورد منتشرشده را withdraw کند؛ تاریخچه حفظ شود.
- شکست شبکه، خطای مجوز، حذف مبهم یا snapshot ناقص هیچ حذف یا عدم انتشار جمعی ایجاد نکند.
- اجراهای تکراری idempotent باشند؛ تغییر نام فقط با هویت پایدار یا تطابق قابل اثبات پردازش شود.
- منابع پایگاه داده تحت تأثیر همگام‌سازی Git قرار نگیرند.
- فقط projection عمومی و مصوب به Astro برسد؛ اسرار، مجوزهای داخلی و metadata محرمانه منتشر نشوند.
- Webhook آینده باید اعتبارسنجی امضا، حذف رویداد تکراری، صف/Retry و reconciliation دوره‌ای داشته باشد.

## اجرا و قابلیت انتقال

- Skills: use native Agent Skills import/export.
- Knowledge: store the original approved files; build a separate runtime index.
- Tools: use documented API or MCP descriptors and per-runtime adapters.
- Assistants/workflows: retain portable references; platform-specific execution definitions are explicit.
- External resources may be referenced by an immutable upstream URL and digest; never assume that public access permits redistribution.

A published catalog entry is not an executable installation. Installation, credentials, permissions, testing and runtime availability are independent; do not auto-execute contributed code.

## مسیر کاربران

Contributors currently work through GitHub Fork/PR. The planned in-site editor should read the authoritative file, propose edits through a branch/PR, detect conflicts and preserve authorship. Native NocoBase permissions and creator isolation are needed before opening self-service.

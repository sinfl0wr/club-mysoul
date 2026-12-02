# club-mysoul — сайт клуба My Soul

- Живой сайт: https://club-mysoul.pages.dev (Cloudflare Pages, проект club-mysoul). Деплой = git push в main.
- Один index.html + images/. Бренд: бордо #310807, крем #f3e8d8, Cormorant Garamond + Manrope.
- Психолог — только «Бахыт Курманова» (в падеже «Курмановой»), никогда «Амангельды».
- Контакты: WhatsApp +7 775 160-06-36, Instagram @club.mysoul.
- Правила под телефон: документ проекта My Soul claude/mobile-sites-playbook.md.
- iOS: символ ↗ рисуется как эмодзи (синий квадрат) — стрелки только inline SVG (.ic).
- Первый экран: появление через CSS-анимацию при загрузке, не через IntersectionObserver. Высота первого экрана и фото — в px (--sv = innerHeight при загрузке, пересчёт только при смене ширины), НЕ svh: в Chrome iOS svh меняется при скрытии панели и фото растягивается. На телефоне фото сверху 60%.
- Кнопки — шампань-градиент #ecd6b8→#cfa982, текст #2a0606.

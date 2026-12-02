# club-mysoul — сайт клуба My Soul

- Живой сайт: https://club-mysoul.pages.dev (Cloudflare Pages, проект club-mysoul). Деплой = git push в main.
- Один index.html + images/. Бренд: бордо #310807, крем #f3e8d8, Cormorant Garamond + Manrope.
- Психолог — только «Бахыт Курманова» (в падеже «Курмановой»), никогда «Амангельды».
- Контакты: WhatsApp +7 775 160-06-36, Instagram @club.mysoul.
- Правила под телефон: документ проекта My Soul claude/mobile-sites-playbook.md.
- iOS: символ ↗ рисуется как эмодзи (синий квадрат) — стрелки только inline SVG (.ic).
- Первый экран на телефоне: обычный поток, без привязки к высоте экрана — фото блоком aspect-ratio 1/1.04, текст под ним с margin-top -118px поверх градиента. Никаких svh/innerHeight на телефоне: в Chrome iOS при скролле панель меняет высоту и фото/текст едут. Появление — CSS-анимация при загрузке, не IntersectionObserver.
- Кнопки — шампань-градиент #ecd6b8→#cfa982, текст #2a0606.

# ИИ Атлас

Каталог ИИ-инструментов для работы, учёбы и творчества.

## Что это

Автономное приложение без привязки к внешним платформам и аккаунтам.
Android-сборка (Capacitor) включает интерфейс внутрь APK.

## Возможности

- 103 инструмента с описаниями и ссылками.
- Поиск, категории, сортировка, избранное.
- Тёмная тема, карточный и списочный вид.
- Полностью офлайн: каталог встроен в приложение.

## Разработка

```bash
npm install
npm run dev        # http://localhost:3000
```

## Сборка сайта

```bash
npm run build      # статика в out/
```

## Сборка APK

```bash
npm run android
```

Готовый файл:

```
cap-android/android/app/build/outputs/apk/debug/app-debug.apk
```

## Значки и сплэш

Исходники в `assets/`: `icon.png` (с фоном), `foreground.png` (символ),
`splash.png`. Из них `android/make_icons.py` рисует все плотности.

## Технологии

Next.js 16, React 19, TypeScript, Tailwind CSS, shadcn/ui, Capacitor 7.

## Лицензия

MIT — см. [LICENSE](LICENSE).

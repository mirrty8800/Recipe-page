# Frontend Mentor - Recipe Page Solution

Это мое решение задачи [Recipe page challenge на Frontend Mentor](https://www.frontendmentor.io/profile/mirrty8800)

## Обзор

### Задача

Пользователи должны иметь возможность:

- Просматривать рецепт,адаптирующийся под разные размеры экранов
- видеть четкую структуру ингредиентов и инструкций.

### Технологии

- Семантическая верстка HTML5
- CSS свойства (Custom properties, HSL colors)
- Flexbox для выравнивания элементов и создания таблицы нутриентов
- CSS Math functions (`min()`, `clamp()`)
- Mobile-first approach (адаптивность через Media Queries)

### Что я изучил:

1. **Работа с псевдоэлементами**: Использование `::marker` для стилизации маркеров списка.
2. **Адаптивная верстка**: Настройка переходов между десктопной и мобильной версиями
3. **Flexbox**: `flex: 1`.
4. **CSS функции**: Использование `width: min(736px, 100%)` для гибкого управления шириной контейнера

```css
.recipe-card {
  width: min(736px, 100%);
}

li::marker {
  color: hsl(14, 45%, 36%);
  font-weight: bold;
}
```

# Условие: преобразование строки в camelCase

Напишите функцию `camelize(str)`, которая преобразует строки вида
`«my-short-string»` в `«myShortString»`.

То есть дефисы удаляются, а все слова после них получают заглавную букву.

P.S. Подсказка: используйте `split`, чтобы разбить строку на массив слов,
затем переделайте их и методом `join` соедините обратно.

## Ожидаемое поведение

| Вход                   | Результат            |
| ---------------------- | -------------------- |
| `"background-color"`   | `"backgroundColor"`  |
| `"list-style-image"`   | `"listStyleImage"`   |
| `"-webkit-transition"` | `"WebkitTransition"` |

## Пример вызова

```js
camelize('background-color') === 'backgroundColor';
camelize('list-style-image') === 'listStyleImage';
camelize('-webkit-transition') === 'WebkitTransition';
```

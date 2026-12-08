# Условие: проверка строки на спам

Напишите функцию `checkSpam(str)`, возвращающую `true`, если `str` содержит
`'viagra'` или `'XXX'`, а иначе `false`.

## Правила

1. Функция должна быть нечувствительна к регистру.
2. Возвращаемое значение — булево (`true` / `false`).

## Ожидаемое поведение

| Вход                | Результат |
| ------------------- | --------- |
| `'buy ViAgRA now'`  | `true`    |
| `'free xxxxx'`      | `true`    |
| `'innocent rabbit'` | `false`   |

## Пример вызова

```js
checkSpam('buy ViAgRA now') === true;
checkSpam('free xxxxx') === true;
checkSpam('innocent rabbit') === false;
```

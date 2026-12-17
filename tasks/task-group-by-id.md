# Условие: группировка по id

Допустим, мы получили массив пользователей в виде
`{ id: ..., name: ..., age: ... }`.

Создайте функцию `groupById(arr)`, которая создаст из него объект с `id`
в качестве ключа и элементами массива в качестве значений.

Например:

```js
let users = [
  { id: 'john', name: 'John Smith', age: 20 },
  { id: 'ann', name: 'Ann Smith', age: 24 },
  { id: 'pete', name: 'Pete Peterson', age: 31 },
];

let usersById = groupById(users);

/*
после вызова должно получиться:

usersById = {
  john: { id: 'john', name: 'John Smith', age: 20 },
  ann: { id: 'ann', name: 'Ann Smith', age: 24 },
  pete: { id: 'pete', name: 'Pete Peterson', age: 31 },
}
*/
```

## Правила

1. Предполагается, что `id` уникален — двух элементов с одинаковым `id` нет.
2. Используйте метод `reduce` в решении.
3. Исходный массив не изменяется.

## Ожидаемое поведение

| Массив `users`      | Ключи объекта `usersById` |
| ------------------- | ------------------------- |
| `[john, ann, pete]` | `john`, `ann`, `pete`     |

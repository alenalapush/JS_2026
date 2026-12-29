# Решение: подсчёт свойств объекта через цикл

```html
<!doctype html>
<html>
  <body>
    <p>Перед скриптом...</p>
    <script>
      'use strict';

      let user = {
        name: 'John',
        age: 30,
      };

      function count(user) {
        let total = 0;
        for (let k of Object.keys(user)) {
          total += 1;
        }
        return total;
      }
      alert(count(user));
    </script>
    <p>...После скрипта.</p>
  </body>
</html>
```

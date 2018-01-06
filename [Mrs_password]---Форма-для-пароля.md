## [Mrs_password] - Форма для пароля
### [Итог]
![](https://s8.hostingkartinok.com/uploads/images/2018/01/f8345eb12dfab460218ef9cf6d882cc5.png)
## [Этап установки]
1. Скачать сам класс [Mrs_password]
2. Переместить класс в папку. // пример на рисунке [img_0]
3. Подключить дополнение "Material UI"
4. Подключить сам класс [Mrs_password]
## [Пример]
* Подключить классы [Mrs_UI] -> use app\MrsUI;
* Пишем такую хрень -> `$ifpassword = new mrs_password();`
* Установить пароль -> `$ifpassword->pass = 'Тут ваш пароль можно в sha256';`
* Установить ограничение символов -> `$ifpassword->isKeyLose= true;`
* Вызвать форму -> `$ifpassword->Mrs_password_show('Загаловак','Текст',true);`
Mrs_password_show -> `Mrs_password_show($title,$text,$Animation_showing);`
## [Имиджи]
### [img_0]
![](https://s8.hostingkartinok.com/uploads/images/2018/01/2b4e58d302635042c7613c890c87087b.png)


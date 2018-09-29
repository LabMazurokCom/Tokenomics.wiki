# JAVA
**DBUtils.java**

Запросы к базе данных, реализованной на базе файловой системы.

`public static void userRegistration(User user)`

Регистрация в базе указанного пользователя.
`public static void updateUser(User user)`

Обновление информации о пользователе.

`private static Map<UUID, User> readUsers()`

Читает из базы всех пользователей и возвращает словарь, ключами которого являются уникальные идентификаторы пользователей, а значениями - пользователи.

`private static void writeUsers(Map<UUID, User> users)`

Запись в базу данных.

`public static User getUser(UUID key)`

Получение пользователя из базы по ключу.

**RegisterController.java**
Spring-Controller, отвечающий за обработку запросов на регистрацию: "/registration"

`public String viewRegistration(Map<String, Object> model)`

Обрабатывает запрос, отправленный методом `GET`, возвращает страничку с формой регистрации.

`public String regUser(@Valid @ModelAttribute("name") StringWrapper name, Map<String, Object> model)`

Обрабатывает запрос, отправленный методом `POST`, регистрирует пользователя в базе, вызывается при отправке формы регистрации.

**RestRequestsController.java**

Контроллер, отвечающий на REST-запросы.

`@RequestMapping("/reg")

public String registration(@RequestParam(value = "name") String name)`

Регистрация пользователя в обход формы регистрации, защищенной капчей. **Открытый доступ к методу под вопросом.**

`@RequestMapping("/test")

public String test(@RequestParam(value = "key") UUID key, @RequestParam(value = "time") double time, @RequestParam(value = "lambda") double lambda)`

Принимает от пользователя его ответ на задачу и отправляет на тестирование, в ответ возвращает результат тестирования.

**StringWrapper.java**
Класс обертка для стандартного типа String для формы регистрации.

`public String getName()`

Возвращает завернутую строку.

`public void setName(String name)`

Устанавливает завернутую строку.

`Tester.java`

Синглтон, представляет из себя тестирующую систему.

`private static Tester tester`

Единственный объект класса

`public boolean test(User user, double time, double lambda)`

Метод, производящий тестирование присланного ответа, сравнивая его со значением функции из метода `lambdaFunction`.

private double lambdaFunction(double time)

Возвращает тестовое значение функции.

**User.java**

`private UUID key;`

Уникальный идентификатор пользователя

`private String name;`

Имя пользователя

`private double lastLambda;`

Минимальное время, которое может присылать на тестирование пользователь

`private int consensusQuantity;`

Количество достигнутых консенсусов

Класс содержит сеттеры и геттеры для данных полей.

# JSP
**registration.jsp**

Страница с регистрационной формой.

**successRegistration.jsp**

Страница отправляемая на сторону клиента в случае успешной регистрации и содержащая уникальный идентификатор пользователя.
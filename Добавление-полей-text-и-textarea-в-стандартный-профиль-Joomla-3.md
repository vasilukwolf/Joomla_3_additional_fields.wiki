# Предисловие
Причин, по которым необходима подобная модификация, может быть много. Как правило, необходимо, чтобы поля шли строго в том порядке, какой нужен вам, а не в том, который вам навязывают компоненты. Надеюсь, мой приведенный ниже опыт решения такой задачи поможет и вам.

Хочу предупредить, что при модификации вы должны будете сделать backup, причем на этот пункт прошу обратить особое внимаение. Второе, о чем я хочу вас попросить: во избежание всякого недопонимания сохраняйте файлы в UTF-8 без BOM, в виду особенностей языка PHP.

## Добавление дополнительных полей
Joomla 3 для простых текстовых полей, которые имеют тип "text" и "textarea" можно модифицивать без дополнительного програмирования на php.
Перед тем, как вы добавите поле в профиль, вы должны создать sql запрос к таблице prefix_users:
`ALTER TABLE  `prefix_users` ADD  `polevvoda` VARCHAR( 255 ) NOT NULL`

**В качестве альтернативы можете создать в phpmyadmin. Для начала выбираем сколько и куда добавлять полей.**

![make fields](https://lh3.googleusercontent.com/-dL5SIGl9mzY/UzIJ51P4-kI/AAAAAAAAAJE/v6-2OKEPGeM/w868-h202-no/3-26-2014+2-55-19+AM.jpg)

**Затем выбираем их типы.**

![SQL](https://lh6.googleusercontent.com/-cIk39uRqQXM/UzIKWXq_3NI/AAAAAAAAAJk/kW23gfCOVU4/w346-h442/3-26-2014+2-59-03+AM.jpg)

Создав нужное количество полей в вашей таблице, вы должны открыть соотвестствуюций файл. В нашем случае это будет /data/components/com_users/models/forms

Находим там файл - например, profile.xml

И создаем/добавляем поля.

`	<field name="aboutuser" type="textarea"
			description="COM_USERS_REGISTER_ABOUTME_DESC"
			filter="string"
			label="COM_USERS_REGISTER_ABOUTME_LABEL"
			required="false"
			size="30"
		/>`


1. name="polevvoda" - поле,которое соотвествует полю в базе.

2. description="COM_USERS_REGISTER_ABOUTME_DESC" - описание вашего поля

3. filter="string" - полтзовательская фильтрация

4. required="false" - обязательное или необязательное поле

5. size="30" - размеры

Аналогично для type="text"
`	<field name="aboutuser" type="text"
			description="COM_USERS_REGISTER_ABOUTME_DESC"
			filter="string"
			label="COM_USERS_REGISTER_ABOUTME_LABEL"
			required="false"
			size="30"
		/>`
Добаление полей возможно везде, и находятся они в аналогичных папках.

Источники:

1. [JOOMLA DOCS Standart  Field Type](http://docs.joomla.org/Standard_form_field_types)

2. [JOOMLA MAGIC](http://wedal.ru/uroki-joomla/joomla-magic-additional-fields-without-core-hack.html)

3. [Типы внутренних](http://wemarus.ru/joomla/210-tipy-xml-parametrov-joomla-i-primer-ix-ispolzovaniya.html)

4. [Joomla 1.5 добавление поля](http://wemarus.ru/joomla/138-dobavit-pole-v-formu-registraczii-joomla.html)

5. [Дополнительные поля в форме регистрации Joomla 3](http://www.joomla-show.ru/item/50-dopolnitelnyie-polya-v-forme-registratsii-joomla)

#Другие интересные публикации

[Кейс: Как сделать микронишевый MFA сайт под AdSense и получать пассивный доход $174 в месяц](https://wob.su/blog/kejs-kak-sdelat-mikronishevyj-sajt-bez-zatrat-i-poluchat-passivnyj-dohod-174-v-mesyats/)


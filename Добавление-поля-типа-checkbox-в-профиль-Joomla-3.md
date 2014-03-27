#Особенности XML Joomla
Не смотря на то, что в XML Joomla 3 стоит парсер, который с легкостью записывает текстовые поля, при работе с компонентом checkbox возникают трудности. При повторной отправке галочек элемент не отправляет 0 в базу данных.
Добавить checkbox можно по аналогии с [text и textarea](https://github.com/vasilukwolf/Joomla_3_additional_fields/wiki/%D0%94%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D0%BE%D0%BB%D0%B5%D0%B9-text-%D0%B8-textarea-%D0%B2-%D1%81%D1%82%D0%B0%D0%BD%D0%B4%D0%B0%D1%80%D1%82%D0%BD%D1%8B%D0%B9-%D0%BF%D1%80%D0%BE%D1%84%D0%B8%D0%BB%D1%8C-Joomla-3), нужно просто поставить соответствующий тип.
## Решение проблемы отсутствия записи "0" в базу данных
Для решения данной проблемы необходимо найти функцию, отвечающую за сохранение. В моем случае это [файл профиля frontend](https://github.com/vasilukwolf/Joomla_3_additional_fields/blob/vasilukwolf/components/com_users/models/profile.php).Функция называется save.
В неё необходимо добавить PHP код.
	
`if(!$this->type2) {`
   `$user->set('type1',0);`
`}`
`if(!$this->type2) {`
   `$user->set('type2',0);`
`}`

Где > type1,type2 - имена checkbox в XML
Так же это необходимо [добавить в контроеллеры](https://github.com/vasilukwolf/Joomla_3_additional_fields/blob/vasilukwolf/components/com_users/controllers/profile.php).
Функции сохранения везде разные, однако в Joomla они работаю с переменной data.
## Ссылки
[JOOMLA ChekBox DOCS](http://docs.joomla.org/Talk:Checkbox_form_field_type)








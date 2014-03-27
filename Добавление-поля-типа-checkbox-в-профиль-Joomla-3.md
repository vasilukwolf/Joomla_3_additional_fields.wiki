#Особенности XML Joomla
Не смотря на то, что к XML Joomla 3 стоит парсер, который с легкостью записывает текстовые поля при работе с компонентом checkbox возникают трудности. При повторной отправке галочек элемент не отправляет 0 в базу данных.
## Решение проблемы отсутствия записи "0" в базу данных
Для решения данной проблемы необходимо найти функцию отвечающую за сохранение.В моем случае это [файл профиля frontend](https://github.com/vasilukwolf/Joomla_3_additional_fields/blob/vasilukwolf/components/com_users/models/profile.php).Функция называется save.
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






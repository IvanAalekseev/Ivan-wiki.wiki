```php
function sent_message($title, $text, $el, $block, $domain){
	$text_res = "сайт: www.interkurort.ru<br><br>
	Получено новое сообщение с формы обратной связи
	<h1>".$title."</h1><br>";
	foreach($text as $name => $line){
		$text_res.= $name.": ".$line."<br>";
	}
	$text_res.= "<br><br><a href='http://".$domain.".ru/bitrix/admin/iblock_element_edit.php?IBLOCK_ID=".$block."&type=feedback&ID=".$el."&lang=ru&find_section_section=-1&WF=Y'>Ссылка в админ панели</a>";
	$text_res.= "<br><br>Сообщение сгенериовано автоматически";
	
	$arEventFields = array(
		"TITLE" => $title,
		"TEXT" => $text_res
	);

	CEvent::Send("FEEDBACK_FORM", "s1", $arEventFields);
	
}
```
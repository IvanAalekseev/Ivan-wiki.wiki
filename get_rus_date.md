```php
function get_rus_date($time) {
		// Перевод
		$translate = array(
		"am" => "дп",
		"pm" => "пп",
		"AM" => "ДП",
		"PM" => "ПП",
		"Monday" => "Понедельник",
		"Mon" => "Пн",
		"Tuesday" => "Вторник",
		"Tue" => "Вт",
		"Wednesday" => "Среда",
		"Wed" => "Ср",
		"Thursday" => "Четверг",
		"Thu" => "Чт",
		"Friday" => "Пятница",
		"Fri" => "Пт",
		"Saturday" => "Суббота",
		"Sat" => "Сб",
		"Sunday" => "Воскресенье",
		"Sun" => "Вс",
		"January" => "Января",
		"Jan" => "Янв",
		"February" => "Февраля",
		"Feb" => "Фев",
		"March" => "Марта",
		"Mar" => "Мар",
		"April" => "Апреля",
		"Apr" => "Апр",
		"May" => "Мая",
		"May" => "Мая",
		"June" => "Июня",
		"Jun" => "Июн",
		"July" => "Июля",
		"Jul" => "Июл",
		"August" => "Августа",
		"Aug" => "Авг",
		"September" => "Сентября",
		"Sep" => "Сен",
		"October" => "Октября",
		"Oct" => "Окт",
		"November" => "Ноября",
		"Nov" => "Ноя",
		"December" => "Декабря",
		"Dec" => "Дек",
		"st" => "ое",
		"nd" => "ое",
		"rd" => "е",
		"th" => "ое"
		);
		$months_rus=array(
			"",
			"Январь",
			"Февраль",
			"Март",
			"Апрель",
			"Май",
			"Июнь",
			"Июль",
			"Август",
			"Сентябрь",
			"Октябрь",
			"Ноябрь",
			"Декабрь"
		);
		// если передали дату, то переводим ее

		$get_date=getdate($time);
		foreach($get_date as &$date){
			if ($translate[$date])
				$date=$translate[$date];
		}
		switch ($get_date["wday"]){
			case 1:
			$get_date["wdayy"]="Пн";
			break;
			case 2:
			$get_date["wdayy"]="Вт";
			break;
			case 3:
			$get_date["wdayy"]="Ср";
			break;
				case 4:
			$get_date["wdayy"]="Чт";
			break;
				case 5:
			$get_date["wdayy"]="Пт";
			break;
				case 6:
			$get_date["wdayy"]="Сб";
			break;
				case 0:
			$get_date["wdayy"]="Вс";
			break;
		}
        $get_date["month2"]=$months_rus[$get_date["mon"]];
		return $get_date;
}
```
```php
function pre ($var,  $all = false, $hide = false, $die = false)
{
	global $USER;
	if ($USER->IsAdmin() || $all) {
		$pre = '<pre id="tester_id_tuta"' . (($hide) ? ' style="display: none;" >' : ' >') . print_r($var, true) .
			'</pre>';
		echo $pre;
	}
	if ($die)
		die;
}
```
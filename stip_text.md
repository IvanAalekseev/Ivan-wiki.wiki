```php
function stip($string, $len){
	$string = strip_tags($string);
	$string = substr($string, 0, $len);	
	$string = rtrim($string, "!,.-");
	$string = substr($string, 0, strrpos($string, ' '));
	$string = $string."...";
	return $string;
}
```
```php
function get_element_by_id($id){
	if ($id){
		$arFilter = Array("ID" => $id);
		
		$res = CIBlockElement::GetList(Array(), $arFilter);
		while($ob = $res->GetNextElement()){ 
			$resoult["FIELDS"] = $ob->GetFields();  
			$resoult["PROPS"] = $ob->GetProperties();
		}
		return $resoult;
	}
	return false;
}
```
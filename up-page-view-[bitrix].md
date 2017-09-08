```php
function up_view($id){
	$arFilter = Array("ID" => $id);
	$res = CIBlockElement::GetList(Array(), $arFilter, false, false, array("PROPERTY_VIEWS"));
	while($ob = $res->GetNext())
	{
		$count = $ob["PROPERTY_VIEWS_VALUE"];
	}
	if (!$count)
		$count = 0;

	CIBlockElement::SetPropertyValuesEx($id, false, array("VIEWS" => ($count+1)));
}
```
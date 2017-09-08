`function is_mobile(){`
	`if(`
		`strpos($_SERVER['REQUEST_URI'], '/m/') !== 0  `
		`&&  (`
		 `strstr($_SERVER['HTTP_USER_AGENT'], 'iPhone') `
		 `|| strstr($_SERVER['HTTP_USER_AGENT'],'iPod') `
		 `|| strstr($_SERVER['HTTP_USER_AGENT'],'Android')`
		`)`
	`) { `
		`return true;`
	`}`
	`return false;`
`}`
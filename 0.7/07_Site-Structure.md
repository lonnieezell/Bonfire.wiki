Bonfire's site is structured with three goals in mind: 

- Keep as much of Bonfire out of the application folder.
- Keep as much of your code (and ours) outside of the web root as possible for added security.
- Help you keep your project organized amid the pressures of everyday development.

Hopefully, this page will give you an idea of the reasoning and purpose behind the structure.

## Folder Structure

```html+php
application/
	archives/
	cache/
	config/
	controllers/
	core/
	db/
		backups/
		migrations/
	errors/
	helpers/
	hooks/
	language/
	libraries/
	logs/
	models/
	modules/
	third_party/
	views/
bonfire/
	codeigniter/
	helpers/
	libraries/
	migrations/
	modules/
install/
public/
	assets/
		cache/
		css/
		images/
		js/
	index.php
	install/
		index.php
	themes/
		admin/
		default/
tests/
	bugs/
	controllers/
	helpers/
	libraries/
	models/
	simpletest/unit_test.php
	views/
```

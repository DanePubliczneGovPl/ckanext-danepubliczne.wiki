1. Change translated text
2. Enable virtualenv: `workon ckan`
2. Change directory to extenstion: `/home/ckan/src/ckanext-danepubliczne/`
2. Extract messages from templates to translation template file (pot): `python setup.py extract_messages`
2. Change directory `cd ckanext/danepubliczne/i18n/`
4. Take translations from generated `ckanext-danepubliczne.pot` and place them in different languages `.po` files
5. Execute script `./aggregate_and_compile.sh -l pl -p "danepubliczne qa"` (possibly for other languages as well)
6. Restart the server (`--reload` option doesn't watch translation files)
1. Change translated text
2. In extension dir: `python setup.py extract_messages`
2. `cd ckanext/danepubliczne/i18n/`
3. TODO generate unique_pot to find translation relevant to current plugin
4. Take translations from generated `ckanext-danepubliczne.pot` and place them in different languages `.po` files
5. Execute script `./aggregate_and_compile.sh -l pl -p "danepubliczne qa"`
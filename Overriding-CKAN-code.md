This installation of CKAN overrides its original code. This could lead to problems when upgrading CKAN base code, because extended code could be incompatible with the upgraded CKAN base. This documents lists all files that should be checked and possibly modified when upgrading CKAN:

* /controllers/home.py
 * function: `index`

* /plugin.py
 * function: `_group_or_org_list_filtered` (overrides `_group_or_org_list` from `ckan/logic/action/get.py`)
 * function: `h_get_facet_items_dict_sortable` (extends `get_facet_items_dict` from helpers)

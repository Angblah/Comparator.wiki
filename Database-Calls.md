- in general: python functions get_json default param returns json string if not overridden

Sheet (both comparisons and templates):

	- add attribute:
		add_sheet_attribute()
		add_sheet_attribute_back()
		add_sheet_attributes()
	- change attribute field:
		set_sheet_attribute_field (WARNING: currently vulnerable to sql injection as field can be anything)
	- sort attributes:
		by list of id's: sort_by_attribute_ordering
		by attribute: sort_by_attribute

Comparison:

	- fresh comparison:
		create_new_empty_comparison()
	- comparison from template:
		create_comparison_from_user_template()
	- adding items:
		add_comparison_item()
		add_comparison_item_back()
	- setting values:
		set_comparison_attribute_value()
	- sort items:
		sort_by_item_ordering()
Template:

	- fresh template:
		create_new_empty_template()
	- copying templates:
		copy_template()
	
Relational Schema Diagram:
![Relational Schema](https://cloud.githubusercontent.com/assets/4447317/23817030/34aa03c6-05be-11e7-8815-a3f3ed8497aa.png)
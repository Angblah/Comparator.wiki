- in general: python functions get_json default param returns json string if not overridden

Sheet (both comparisons and templates):
        - add attribute:
                add_sheet_attribute()
                add_sheet_attribute_back()
                add_sheet_attributes()
        - change attribute field:
                set_sheet_attribute_field (WARNING: currently vulnerable to sql injection as field can be anything)

Comparison:
	- fresh comparison:
		create_new_empty_comparison()
	- comparison from template:
		create_comparison_from_user_template()
	- adding items
		add_comparison_item()
		add_comparison_item_back()
                add_comparison_items()
	- setting values
		- set_comparison_attribute_value()

Template:
	- fresh template:
		create_new_empty_template()
	- copying templates:
		copy_template()

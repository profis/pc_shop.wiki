Filtering products
==================
This is an example on using product filter parameters. `$this` in the example is
an instance of `PC_controller_pc_shop`.

```PHP
$filter = array();
$attribute_filter = array();
$custom_attribute_filter = array();

// Search by exact value in a database field.
$filter['p.mpn'] = 'TESTPRODUCT0001';

// Search by one of values in a database field.
$filter['p.mpn'] = array('TESTPRODUCT0001', 'TESTPRODUCT0002');

// Search by partial text in a database field.
// Do not use 'full_text' and 'full_text_all' operators, since they are
// available only in new versions of InnoDB.
$filter['p.mpn'] = array(
	'op' => 'LIKE',
	'value' => '%TEST%',
);

// Search by price range from $min to $max (no discounts applied).
$filter['price'] = array(
	'clause' => 'p.price BETWEEN ? AND ?',
	'query_params' => array($min, $max)
);

// Search by price range from $min to $max (discounts applied, but may be
// incorrect).
$filter['real_price'] = array(
	'field' => 'real_price', // this is required for calculated field 'real_price'
	'clause' => 'p.real_price BETWEEN ? AND ?',
	'query_params' => array($min, $max)
);

// Complex search by calculated price (HAVING):
// ((real_price BETWEEN $min1 AND $max1) OR (real_price BETWEEN $min2 AND $max2)) AND (real_price < $max3)
$filter['real_price1'] = array(
	'having_group' => 'complex_real_price1',
	'clause' => 'p.real_price BETWEEN ? AND ?',
	'query_params' => array($min1, $max1)
);
$filter['real_price2'] = array(
	'having_group' => 'complex_real_price1',
	'clause' => 'p.real_price BETWEEN ? AND ?',
	'query_params' => array($min2, $max2)
);
$filter['real_price3'] = array(
	'having_group' => 'complex_real_price2',
	'clause' => 'p.real_price < ?',
	'query_param' => $max3
);

// Complex search by price (WHERE):
// ((price BETWEEN $min1 AND $max1) OR (price BETWEEN $min2 AND $max2)) AND (price < $max3)
$filter['real_price1'] = array(
	'group' => 'complex_price1',
	'clause' => 'p.price BETWEEN ? AND ?',
	'query_params' => array($min1, $max1)
);
$filter['real_price2'] = array(
	'group' => 'complex_price1',
	'clause' => 'p.price BETWEEN ? AND ?',
	'query_params' => array($min2, $max2)
);
$filter['real_price3'] = array(
	'group' => 'complex_price2',
	'clause' => 'p.price < ?',
	'query_param' => $max3
);

// Search by exact predefined attribute value.
$attribute_filter[$attribtuteId] = $valueId;

// Search by one of predefined attribute values.
$attribute_filter[$attribtuteId] = array($valueId1, $valueId2);

// Search by complex set of predefined attribute values:
// (attr1 = val1 OR attr2 = val2) AND attr3 = val3
$attribute_filter[$attribtuteId1] = array(
	'having_group' => 1,
	'value' => $valueId1
);
$attribute_filter[$attribtuteId2] = array(
	'having_group' => 1,
	'value' => $valueId2
);
$attribute_filter[$attribtuteId3] = array(
	'having_group' => 2,
	'value' => $valueId3
);

// Search by complex set of predefined values:
// (attr1 = val1 AND attr2 = val2) OR attr3 = val3
$attribute_filter[$attribtuteId1] = array(
	'inverse_having_group' => 1,
	'value' => $valueId1
);
$attribute_filter[$attribtuteId2] = array(
	'inverse_having_group' => 1,
	'value' => $valueId2
);
$attribute_filter[$attribtuteId3] = array(
	'inverse_having_group' => 2,
	'value' => $valueId3
);

// Search by custom expression: all products with custom numeric attribute value
// in range from $min to $max.
// Custom attribute filter may also have 'having_group' or
// 'inverse_having_group' parameters.
$custom_attribute_filter[$attributeId] = array(
	'clause' => 'CONVERT(ia.value, DECIMAL(10,2)) BETWEEN ? AND ?',
	'query_params' => array($min, $max)
);

// Output the list of filtered products
echo $this->site->Get_widget_text('PC_plugin_pc_shop_products_widget', array(
	'category' => $this->currentCategory,
	'per_page' => $itemsPerPage,
	'fetchAttributes' => true,
	'default_sort' => 'position',
	'sort_options' => array(
		'position' => array('field' => 'position', 'var' => 'position', 'dir' => 'asc'),
		'price_asc' => array('field' => 'real_price', 'var' => 'price', 'dir' => 'asc'),
		'price_desc' => array('field' => 'real_price', 'var' => 'price', 'dir' => 'desc'),
		'name_asc' => array('field' => 'pc.name', 'var' => 'name', 'dir' => 'asc'),
	),
	'params' => array(
		'filter' => $filter,
		'attribute_filter' => $attribute_filter,
		'custom_attribute_filter' => $custom_attribute_filter,
	),
));

// or get products as an array.
$params = array(
	'filter' => $filter,
	'attribute_filter' => $attribute_filter,
	'custom_attribute_filter' => $custom_attribute_filter,
);
$products = $this->shop->products->Get(null, null, $params);
```
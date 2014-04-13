====mysql: IFNULL func====
<code>
WHERE {thistable}.subject_id = (SELECT subject_id FROM unit WHERE id = IFNULL('{unit___id}',0))
</code>

====css: layout of total area====
<code>.fabrikForm dl {
width:200px;
clear:left;
border-bottom: 1px dotted #ddd;
}

.fabrikForm  dt, .fabrikForm dd.splittotal {
clear:left;
width: 100px;
text-align: right;
padding: 5px;
float:left;
}
.fabrikForm dd {
float:left;
 padding: 5px;
}
.fabrikForm  dd.splittotal{
margin-left:25px;
font-weight: bold;
font-style: italic;
}
</code>
====Java: rename an element dynamically====
<code>
document.id('group61').getElement('dt').set('text', "Im sorry Dave, I'm afraid I can't do that");
document.id('group61').getElement('legend').set('text', "Im sorry Dave, I'm afraid I can't do that");
 </code>

php: Access to an element in a entry form
<code>
$radio_value = $data['mytable___radio_raw'];
$radio_value = is_array($radio_value) ? $radio_value[0] : $radio_value;
return $radio_value == '1';
</code>
====Ordering repeated groups====
http://fabrikar.com/forums/index.php?threads/ordering-repeated-groups.29074/#post-154016
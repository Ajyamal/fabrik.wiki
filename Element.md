==Element Model==
===Data===
;Field
*id
*name
*section_id
*field_set_id
*group_id
*class
**Form | Didplay | Modal 
;Row
*A.One Table Name ⇔ One Element Name
**Flexible Join but make a bunch of join statements.
**Can join ON PHP.
*B.Only One Table for User Data
**If bigtable which is on mysql was avariable?
===View===
;HTML4
*layout
**inline
***input
****<code><input>,<label></code>
***output
****<code><a>,<abbr>,<acronym>,<b>,<basefont>,<bdo>,<br>,<cite>,<code>,<dfn>,<em>,<font>,<i>,<img>,<kbd>,<q>,<s>,<samp>,<select>,<small>,<span>,<strike>,<strong>,<sub>,<sup>,<textarea>,<tt>,<u>,<var></code>
**block
***input
****<code><form>,<fieldset></code>
***output
****<code><code><address>,<blockquote>,<center>,<div>,<dl>,<h1>-<h6>,<hr>,<noframes>,<noscript>,<ol>,<p>,<pre>,<table>,<ul></code>
*Field
**type
**label
**description
**class
**readonly
**disabled
**size
**required

*class
**Form | Didplay | Modal
;HTML5
*Type
**button,checkbox,color,date,datetime,datetime-local,email,file,hidden,image,month,number,password,radio,range,reset,search,submit,tel,text,time,url,week 
*Drag and Drop

*Plugin
**field{x:y,....}
**date{x:y,....}
**google{x:y,....}
**user{x:y,....}
**databasejoin{x:y,....}

===Controler===
JS
*data
**filter,add,edit,delete,copy,paste,batch,calc
***row | col
*view
**show,hide,toggle
***row | col
*session
**filter,add,edit,delete,copy,paste,batch
***row | col
*class
**Form | Didplay | Modal
PHP
*data
**filter,add,edit,delete,copy,paste,batch,calc
***row | col
*view
**show,hide,toggle
***row | col
*session
**filter,add,edit,delete,copy,paste,batch,calc
***row | col
*connection
**database
**table
*class
**Form | Didplay | Modal
SQL
*DB
**user
**password
**host
**database
**table
**param
*TBL
**select
**inster
**update
**delete
*ATL
**table
**field
*class
**Form | Didplay | Modal
URI
*object
*prameter
*opeland
*class
**Form | Didplay | Modal

;Criteria
*select:1,inster:1,update:1,delete:0
*Access
**Database
***Right{R:On,W:Off,RW:Off,RWD:Off} Count{R:1,W:1,RW:1,RWD:1}
**Session
***Right{R:On,W:Off,RW:Off,RWD:Off} Count{R:1,W:1,RW:1,RWD:1}
**Operator
***Right{R:On,W:Off,RW:Off,RWD:Off} Count{R:1,W:1,RW:1,RWD:1}
**Showin_display
***Right{load:On,show:Off} Count{R:1,W:1,RW:1,RWD:1}
**Showin_form
***Right{load:On,show:On} Count{R:1,W:1,RW:1,RWD:1}

;Model
IN (dynamic,static)
OUT(dynamic,static)

View
Object(IN)
*line: meta(media type) - html,Html5,javascript,pdf,email....
*block:meta(media type) - html,Html5,javascript,pdf,email....
*grid(X,Y): meta(media type) - Html5,javascript,pdf
Object(OUT)
*line: meta(media type) - html,Html5,javascript,pdf,email....
*block:meta(media type) - html,Html5,javascript,pdf,email....
*grid(X,Y): meta(media type) - Html5,javascript,pdf

;group
Object
*namespace id
*group name
Meta
*read only element
*rewritable element
*form add
*form unit
*view unit
*record permission unit
*record owner unit
*roll based acl  <= joomla has managed maybe
*tags
*whatever

;Element
Object
*namespace id
*name
Meta
*created
*modified
*property
**field
**user
**date
**databasejoin
**google
**whatever
*attribute
**group

;Table
 A.One Table Name ⇔ One Element Name -> Flexible Join but make a bunch of join statements.
 B.Only One Table for User Data -> 

;Controler
 IO(access roll, file permmision)
 Connection (PDO,Joomla)
 Render (setter,gettter,sorter,generator,modifier,calculator,encoder,decorder,optimizer)
 Storer (setter,gettter,sorter,generator,modifier,calculator,encoder,decorder,optimizer)
 Process (prepear,threader,modifier,excution,error,debug)
 File generated (json,xml)
 cahce
 buffer
 tmp
  
hmm...
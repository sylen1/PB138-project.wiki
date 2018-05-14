### Application Requirements:
1.  Organize media into categories
2.  Create and manage categories:  
  i. Create new category  
  ii. Delete empty category  
  iii. Move media between categories  
3. Search in the media collection:  
  i. Search by attributes  
  ii. Search by category  
4. Add media to selected category
5. Remove selected media from the media collection

### Used Technologies
- [eXist database](http://exist-db.org)
- [Spring Framework](http://spring.io/)
- [XML:DB API](http://xmldb-org.sourceforge.net/xapi/)

### Use Case Diagram

// TODO

### Class Diagram

We don't have any entities in our project. We have decided to use a different approach, which we think is more convenient to our application:
* We use the eXist Database API to store the data,
* via XQuery we retrieve a desired XML String (e.g. searched category/media, all categories) from the database,
* then we transform the string via XSLT into a HTML fragment,
* and finally insert HTML fragment into HTML template.

~~~
XML Database -- XQuery -> XML String -- XSLT -> HTML
~~~

### Dependencies

// TODO
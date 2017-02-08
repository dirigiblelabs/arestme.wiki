1 List resource collection:
GET [collection endpoint]
Example: GET http://host/service/Customers
Returns a JSON array of entities or empty array and HTTP code 200

Query operators:
- $expand: instructs the query to expand in the response each entity's associated entity sets if any. Valid values are none (interpreted as expand all), one or more valid association names as defined by this service ORM backend /todo: make this service metadata instead to decouple/. Example: `myService.js?$expand=contacts`, which will expand inline in the returned entity the associated entities for contacts

- $select: instructs the query to include only the listed entity properties in the response. Valid values are none (interpreted as select all), one or more valid property names as defined by this service ORM backend /todo: make this service metadata instead to decouple/. Example: `myService.js?$select=name`, which will result in sql such as: `SELECT NAME FROM`(provided the name property maps to NAME in sql), and the returned entity will contain only the specified field' `{ name: ..}`. Note that if used together with $expand the returned entity will also include the ids used to join the expanded entities. 

- $filter (_beta_): instructs the query to use LIKE operator for the provided fields instead of = . Valid value is a list of valid entity persistent field names with type String. Always goes in pair with a key-value query string entries for the fields included in $filter. The argument for the LIKE operation is the value of this pair with % wildcard appended at the end. Useful for clients using suggestions such as type-ahead UI controls. Example:
`myservice.js?$filter=name&name=Shtu`, which will result in sql such as `NAME LIKE 'Shtu%'` (provided the name property maps to NAME in sql)

2 Get entity:
GET [collection endpoint]/{id}
Example: GET http://host/service/Customers/190
Returns a JSON object representing the requested entity and code 200 or HTTP code 404

3 Get entity associations:
GET [collection endpoint]/{id}/{associationPath}
Example: GET http://host/service/Customers/190/orders
Returns a JSON object/array (depending on the multiplicity defined for this association) representing the requested entity's association set/entity and code 200 or HTTP code 404

4 Insert entity:
POST  [collection endpoint]
Body: JSON object representing the entity to insert. Valid inline associations provided with this entity are inserted after the insert operation completes successfully and with references set to the id of the inserted context entity. An attempt to delete created objects and rollback changes is performed on failure to create any of the inline associated entities.
No response payload. Returned code is 204.

5 Update Entity
PUT [collection endpoint]/{id}
Body: JSON representing the entity to update.
Response is 204 on successful update or 404 if there is no such entity. 

6 Remove entity
DELETE [collection endpoint]/{id}
Deletes the requested entity and all dependent entities.
Response is 204 on successful delete or 404 if there is no such entity
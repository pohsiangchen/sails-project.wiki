Table of Contents
=================
* [Simple RESTful API](#simple-restful-api)
    * [Overridden RESTful API](#overridden-restful-api)
    * [Protected RESTful API](#protected-restful-api)
    * [Extended RESTful API](#extended-restful-api)
    * [Disabled RESTful API](#disabled-restful-api)

### Simple RESTful API
create `/user` API
+ create a User.js model in folder `./api/models`
```javascript
module.exports = {
  attributes: {}
};
```
+ create a UserController.js model in folder `./api/controllers`
```javascript
module.exports = {};
```
+ visit `/user/create?name=joe` to create a user
+ then visit `/user`
```json
[
  {
    "name": "joe",
    "createdAt": "2016-02-23T08:59:11.241Z",
    "updatedAt": "2016-02-23T08:59:11.241Z",
    "id": "56cc1f5f3abff2647d9d3390"
  }
]
```
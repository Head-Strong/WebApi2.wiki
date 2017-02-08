### Cross Cutting Features : 
* DelegatingHandler
* ExceptionHandler
* ExceptionLogger
* ModelValidatorProvider
* IFilterProvider
* DataAnnotationsModelValidatorProvider
* ExceptionFilterAttribute
* ActionFilterAttribute
* ValidateAttribute
* AuthorizeAttribute
* Unity IOC Container
* Serilog
* Swagger
* EntityFramework
* DefaultHttpControllerSelector

# Get Request

v1 : http://localhost:2967/api/v2/Service/GetData

> Content-Type : application/json

> Authorization : Bearer 123

# Post Request

v1 : http://localhost:2967/api/v2/service/SaveCustomer

> Content-Type : application/json

> Authorization : Bearer 123

`Body : {`
       `"Id":0,`
       `"Name":"FnameXXX",`
       `"LastName":"LastNameXXX",`
       `"Addresses":[`
                                   `{`
                                        `"AddressId":0,`
                                        `"CustomerId":0,`
                                        `"Pin":"101"`
                                    `},`
                                    `{`
                                          `"AddressId":0,`
                                          `"CustomerId":0,`
                                           `"Pin":"102"`
                                      `}`
                             `]`
`}`


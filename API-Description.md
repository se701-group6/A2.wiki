# *Split* API description

The backend server is hosted from a CherryPy server. Both webpages and API requests are made over HTTP.

All API calls are POST requests. Both send and return parameters are contained in the payload body in JSON format. 
Bill refers to an entire payment split between many people, whereas payment refers to an individual payment from one person as part of the bill.

For API development and testing, a collection of requests for Postman is available below.

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/4f3b814e50a9969156f1)

For more information on what Postman is and how to use it, click [here](https://www.postman.com/).

## Example js API invocation:
```var xhttp = new XMLHttpRequest();   // new HttpRequest instance 
var theUrl = "/api/some_api";
xhttp.open("POST", theUrl, true);
xhttp.setRequestHeader("Content-Type", "application/json;charset=UTF-8");
xhttp.onreadystatechange = function() { //return callback       
  if(xhttp.readyState === 4 && xhttp.status === 200)
  {
     let response = JSON.parse(xhttp.responseText);
     let some_data = response.some_data;
  }
}
xhttp.send(JSON.stringify({ "email": "hello@user.com", "response": { "name": "Tester" } })); 
```
## Endpoints:
### **/api/account/register:**

**Purpose:** Sends a request for a new account to be created

**Send Parameters:**
| Parameter Name | Format | Description |
| -------------- | ------ | ----------- |
| username | string | Name used for login |
| password | string | Password used for login, preferably hashed (we need to decide whether client or server hashes) |

**Return Parameters:**
| Parameter Name | Format | Description
| -------------- | ------ | ----------- |
| success | bool | true if registered sucessfully, false otherwise |
| message (optional) | string | e.g. "Account with this name already exists" |

### **/api/account/login:**

**Purpose:** Sends a request to log in to a specific user account

**Send Parameters:**
| Parameter Name | Format | Description |
| -------------- | ------ | ----------- |
| username | string | Name used for login |
| password | string | Password used for login |

**Return Parameters:**
| Parameter Name | Format | Description
| -------------- | ------ | ----------- |
| success | bool | true if logged in sucessfully, false otherwise |
| message (optional) | string | e.g. "Password incorrect" |

### **/api/bill_data/list_bills:**

**Purpose:** Requests the summaries of all bills belonging to this account.


**Send Parameters:**
None

**Return Parameters:**
| Parameter Name | Format | Description
| -------------- | ------ | ----------- |
| bills | list of bill JSONs | every user bill summary in format shown below |
| message (optional) | string | error message if applicable (e.g. not signed in) |

**Bill Summary format:**
| Parameter Name | Format | Description
| -------------- | ------ | ----------- |
| bill_id | integer | unique identifier for this bill |
| timestamp | unix epoch timestamp | time of bill creation |
| name | string | user-defined name of this bill (e.g. maccas run) |
| total | float | the value of the entire bill |
| is_paid | bool | whether this entire bill is completely paid |


### **/api/bill_data/get_bill:**

**Purpose:** Requests details about a specific bill

**Send Parameters:**
| Parameter Name | Format | Description |
| -------------- | ------ | ----------- |
| bill_id | integer | unique identifier for this bill |

**Return Parameters:**
| Parameter Name | Format | Description
| -------------- | ------ | ----------- |
| bill_id | integer | unique identifier for this bill |
| timestamp | unix epoch timestamp | time of bill creation |
| message (optional) | string | error message if applicable (e.g. not signed in) |
| name | string | user-defined name of this bill (e.g. maccas run) |
| payments | list of payment JSONs | each individual payment that makes up this bill, format described below |
| total | float | the value of the entire bill |
| is_paid | bool | whether this entire bill is completely paid |

**Individual Payment Format:**
| Parameter Name | Format | Description
| -------------- | ------ | ----------- |
| name | string | name of the person owing/owed money |
| amount | float | value of the money this person owes |
| is_paid | bool | whether this payment is complete |

### **/api/bill_exec/create_bill:**

**Purpose:** Requests the creation of a bill

**Send Parameters:**
| Parameter Name | Format | Description |
| -------------- | ------ | ----------- |
| name | string | user-defined name of this bill (e.g. maccas run) 
| payments | list of payment JSONs | each individual payment that makes up this bill, format described above ||

**Return Parameters:**
| Parameter Name | Format | Description
| -------------- | ------ | ----------- |
| success | bool | true if payment made, false otherwise |
| message (optional) | string | error message if applicable (e.g. not signed in) |
| bill_id | integer | unique identifier for this bill |
| timestamp | unix epoch timestamp | time of bill creation |

### **/api/pay_exec/make_payment:**

**Purpose:** Clears an individual payment from a bill

**Send Parameters:**
| Parameter Name | Format | Description |
| -------------- | ------ | ----------- |
| bill_id | integer | unique identifier for this bill |
| payee_name | string | name of payee who has paid their part of the bill |

**Return Parameters:**
| Parameter Name | Format | Description
| -------------- | ------ | ----------- |
| success | bool | true if payment made, false otherwise |
| message (optional) | string | error message if applicable (e.g. not signed in) |
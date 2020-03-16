# Postman Guide for API Testing
Postman is a useful tool for API testing and development. It allows sending and receiving of HTTP requests, and includes tools for automated testing, as well as features for collaborative workspaces.

To get started with using Postman for developing/testing the Split API, download the application [here](https://www.postman.com/downloads/).

## Initial Setup

Once you have Postman downloaded and installed, you can get the latest collection of Split API tests from the button below.

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/4f3b814e50a9969156f1)

You should now see this following in the Collections tab on the left side of the application.

![image](https://user-images.githubusercontent.com/8885794/76722061-f6bc7780-67a6-11ea-9035-48b9fbf2ed2a.png)
 
Next you need to set up an environment. 
An environment allows you to easily switch between different configurations and variables.
 
First, open up the "Manage Environments" window.

![image](https://user-images.githubusercontent.com/8885794/76722520-d392c780-67a8-11ea-84b9-6e57011ea662.png)

Next, click the "Add" button.

![image](https://user-images.githubusercontent.com/8885794/76722676-86632580-67a9-11ea-896f-faebcf4d821b.png)

Give your environment a name. It doesn't really matter what it is, but call it something sensible.

Next, you need to create an environment variable called **base_url**. This variable is used in the address for every request, and its value should be set URL you are hosting the Split server at.

**You must set this correctly for any of the tests to work.**

![image](https://user-images.githubusercontent.com/8885794/76722633-5451c380-67a9-11ea-8f22-41e31c36ff1a.png)

Click "Add", and exit the window, navigating back to the main screen.
Finally, we need to set our environment.
Do this by clicking the drop down in the top right corner and selecting your newly created environment. 

![image](https://user-images.githubusercontent.com/8885794/76722871-47819f80-67aa-11ea-92b5-ed7a99d3712d.png)


 **Congrats, you're all ready to get started with API testing!**
## Manual Testing
The simplest way to use Postman for API testing is manually sending requests and reviewing the response. 
A folder of request templates is included in the API Calls collection. These templates provide the body structure and data fields necessary for each API call.
In order to use each template, the body must simply be filled with the data you wish to send.

Lets use the ***account/register*** template as an example of editing and sending a request.

* Expand the **API Calls** folder.
* Expand the **Templates** folder. 
* Select the API call you want to send. In this case its ***account/register***.
* Select the **Body** tab of the request.
* **Edit** the fields of the body data with your own test data.
* **Send** the request.

![image](https://user-images.githubusercontent.com/8885794/76723673-f626df80-67ac-11ea-808d-ef6c548db5ae.png)

**Sweet!** You've sent your first request. Now what?

**Lets look at the response.**
At the bottom of the main window, you should see the response, along with other useful bits of information like the HTTP status code and the return time.

![image](https://user-images.githubusercontent.com/8885794/76723804-76e5db80-67ad-11ea-98cb-b2d29cf56a89.png)

**Thats it!** Thats really all there is to manually testing the API endpoints. Should you create additional endpoints, be sure to add a new template to the collection and update the documentation.

## Automated Testing
In addition to the templates, there is also a few sets of automated tests. These automated test sets are multiple API calls run in succession, with the response being run through a series of tests to determine if it is correct.
These can be very useful for quickly validating any changes made to the API.

Lets go through an example of setting up and executing one of these automated test sets.
For this example,  we will use **Test Set 1 - Register and Login**.

Before we get started, we will need a dataset. Unlike the manual tests, the automated tests use variables for their request body data. the body of the **account/register** request in Test Set 1 looks like this:
``` json
{
	"username" : "{{username}}",
	"password" : "{{password}}"
}
```
The text inside the ` {{ }}` denotes a variable. These variables can be set in environment or collection, but the best and easiest way to set these is to create a **data file.** The advantages of using a data file include the ability to run multiple iterations, as well as importing external data.

This is an example of what a data file for the first test set might look like:
``` json
[
  {
    "username": "johnsmith",
    "password": "password123"
  },
  
  {
    "username": ";DROP TABLE Users",
    "password": "testest"
  }
]
```
First of all, the data file must be an **array**. Each object in the array contains the data for **one iteration** of the test set. So for this example, in the first iteration, there would be an attempt to register and login to an account with the username `johnsmith`  and password `password123` . On the next iteration, it would use the next set of data. 
Save the data file as a **.json** file.

The variables that need to be provided is dependent on which set of tests is being executed. A example for each of the test sets is provided [at the bottom of the page](#data-file-examples-for-automated-tests).

Once you have created your data file, it is time to run  the collection.  

* Open the Runner window using the button in the top left corner.

![image](https://user-images.githubusercontent.com/8885794/76727521-1fe60380-67b9-11ea-8691-5354f4f5c26c.png)

* Navigate to the **folder** which contains the tests you want to run. Here it is **Test Set 1 - Register and Login**
* Set your **environment** to whichever one you have set up.
* Load your **data file** by clicking the "Select File" button.
* **Preview** the data you have loaded in. Ensure the values are correct and that the data file type is set correctly. 

![image](https://user-images.githubusercontent.com/8885794/76727959-47899b80-67ba-11ea-8d01-6463e39a5364.png)
* **(Optional)** If you want to be able to view the **response** for each request and not just the test results, tick the "Save responses" checkbox.
* Click the **Run** button at the bottom of the window.

![image](https://user-images.githubusercontent.com/8885794/76728191-ed3d0a80-67ba-11ea-90ac-d5eb4bca1620.png)



After starting the collection run, the results window should appear. From here you can view the results of the tests, including which tests passed and on which iteration.

![image](https://user-images.githubusercontent.com/8885794/76728300-2ffee280-67bb-11ea-837c-e99840767866.png)

**Awesome!** You've now run the automated tests.  You can extend or customise the tests as you please. For more information on writing your own tests, check out [this guide]([https://learning.postman.com/docs/postman/scripts/test-scripts/](https://learning.postman.com/docs/postman/scripts/test-scripts/)) on the Postman website.

You are now a **Certified Postman Expert™**.

## Data File Examples for Automated Tests

### Test Set 1

``` json
[
	{
	    "username": string,
	    "password": string
	}
]
  ```
### Test Set 2
``` json
[
	{
		"success_expected": bool,  
		"title": string,  
		"payer_name": string,  
		"total_price": float,  
		
		"payee_name_1": string,  
		"payee_amount_1": float,  

		"payee_name_2": string,  
		"payee_amount_2": float,  

	}  
]
```
# Front-end Testing
The testing protocol for front-end as of yet is mostly manual.
The following steps should be taken to ensure that the code is functional, with minimal bugs.
## Testing Protocols

### **Important Notes**
* `npm <...>` should be executed in the **"A1/split-webapp/split"** directory.  
* **Run** `npm i` first to install dependencies before executing other `npm` commands
* **Ensure** you have the back-end server running before `npm run start`. This can be done by navigating to **"A1/server/src"** and running `python3 main.py` on a terminal
* [Click here](https://github.com/SOFTENG701G1/A1#getting-started) for more details on how to run the web-app locally

### Developer's Responsibilities
* Write **[unit tests]( https://create-react-app.dev/docs/running-tests/)**, and use `npm run test` to check whether your unit tests pass against your written code.
* Use `npm run lint` to check and fix bad code practices that could introduce bugs. ([Click here](https://github.com/SOFTENG701G1/A1/wiki/Code-Style) for more information)
* Use `npm run start` and check whether your code builds and is functional.  

_**Tip**: It is recommended to open the local server from Google Chrome as it provides great developer tools for debugging!_
### Testing via Manual Visual Inspection
**Using peripherals (i.e mouse, keyboard)** navigate through the UI to ensure new changes have not negatively affected other aspects of the web-app.
* Using peripherals, test whether the specific changes gives the desired response.  
* Additionally look at the issue that is being resolved with this code, does the UI behave as desired in the documentation?    
  
**Example of testing via manual inspection:** An issue states that a login page should be able authenticate and navigate the user to a home page. 
To test this, check if the code achieves the desired solution. Potential steps could be:
1. Navigate to the area of interest 
1. Enter credentials using the keyboard
1. Click the Login Button using a mouse
1. UI navigates to the Home page **(Result)**

If the UI doesn't flow as expected and there are no alternative decisions behind it (should be mentioned in the PR), the code is likely not functioning as per requirements and this should be addressed.

### Inspecting the software for hidden bugs/errors
* Open the web-app by running `npm run start` and navigate to the area of interest (Make sure you have the web-app open in Google Chrome)
* Right click on a blank part of the Web-page and click **Inspect** 
* Check for console errors that may appear as a result of new changes, or `console.log()` statements that were used for debugging (Make sure the debugging statements are cleared before pushing/merging code).  


During **code reviews** or **quality assurance**, a reviewer/tester should check out the code/branch. This [git workflow](https://github.com/SOFTENG701G1/A1/wiki/Accessing-other-people's-work) mentioned in the wiki can be used to access another users branch for testing. Follow the [visual inspection guidelines](https://github.com/SOFTENG701G1/A1/wiki/Guide-to-Front-end-Testing#testing-via-manual-visual-inspection) to see if the assignee missed something during their own testing.  

**Note:** CI/CD has been integrated to check whether a developer's responsibilities were enacted (This is **NOT** a substitute for manually enacting the responsibilities, but a supplementary step). This is to ensure that if the user forgot to test the code, it is automatically checked again before it can be merged. If the CI/CD pipeline fails for the branch, the issues must be addressed before the merge.

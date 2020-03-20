This page hopefully gives some ideas to the next group (or anyone) who wants to contribute to our project some ideas on where they can take Split. Of course, you are more than welcome to try out anything you can think of!

## Outstanding issues
* [Add metadata to the web-app](https://github.com/SOFTENG701G1/A1/issues/110)
* [npm warnings](https://github.com/SOFTENG701G1/A1/issues/115)
* [Hash Passwords](https://github.com/SOFTENG701G1/A1/issues) //todo make an issue for this :)
* [I'm not David Dollar](https://github.com/SOFTENG701G1/A1/issues) //todo make an issue for this :)

## New features
### Different ways to split bills
Currently bills are only split evenly. Split could be extended by allowing multiple options for how a bill is split. There can be many ways this is done, such as by percentage, by items (for example if people order different priced meals at a restaurant) or even randomly if the users want a cheeky gamble.

### Splitting across multiple bills
It would be nice to be able to log many bills, such as when a group a users go on a trip together. Then at the end, the app could settle all the bills and find a nice way to minimise the number of payments that need to be done. We have some research into a possible algorithm [here](https://github.com/SOFTENG701G1/A1/wiki/Splitting-Multiple-Bills).

### User to user payments
The app could allow users to send other users payments and the bill could appear in both people's transactions list, as opposed to how bills are currently tracked now (linked to a single account).

### Styling
You are more the welcome to add any style Split as you see fit. For example, bills could be colour coded and appear green if they are fully paid, red if there is still a transaction outstanding.  

## Nice to have
* Front-end unit tests for things such as the validation in the create bill form
* Prevent SQL injections
* Searching through bills by title, payees, amount outstanding etc.
* Filtering by bills e.g. fully paid bills, outstanding bills only, bills >$50 etc.

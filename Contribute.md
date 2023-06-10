Adding, modifying, or removing an event requires:

**Creating your own fork of the repository**

1. At the top of the on-this-day repository, click Fork.
2. Choose your GitHub account as the owner.
3. Click Create Fork.

![](images/create-fork.png)

**Editing your copy of the repository**

For convenience, consider using the [GitHub Desktop.app](https://desktop.github.com) to clone your fork to your computer where you can work on the files locally and then update your forked version of the repository.

1. Locate a daily file to modify.
2. For simplicity’s sake, copy an existing event and add to the bottom of the events list.
3. Change the event ID of your new event to the next sequential number.
4. Edit the name, year, and description tags with details of the event.
5. Add references (URLs, UNIX file paths, etc.).  
  **Example:** `<reference id="1">https://en.wikipedia.org/wiki/Apple_II</reference>`  
  **Example:** `<reference id=“2”>/usr/share/calendars/calendar.lotr</reference>`  
6. Assign each reference a unique ID beginning with “1”.

**Creating a pull request to merge your branch into this repository**

1. From your GitHub repository, click Pull Requests.
2. Click New Pull Request.
3. Ensure your fork is pointing to the apple-admins fork and it says **”Able to merge”**.
4. Click Create Pull Request.  
  ![](images/create-pull-request.png)
5. Provide a short description of the changes you’re making and then click Create Pull Request.  
  ![](images/open-pull-request.png)


[<< Data Structure](Data%20structure)
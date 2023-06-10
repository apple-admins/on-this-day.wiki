“On this day” for Apple Admins is a community resource. Contributors are welcome!

Events are organized and formatted to facilitate automated access from external services. Please, follow this structure. Altering the structure will break external services.

## Directory and file structure

Events are stored in the `daily-files` directory.

Each daily file is named using a two-digit month and two-digit day with a .txt file extension.

**Example:** `06-10.txt`

This directory and file structure is simple, understandable, and self-sorting. There’s no need to introduce more complexity.

## Data structure

Events themselves are stored in XML files to facilitate parsing by command line tools. Each event includes:

* Sequential ID
* Name
* Year
* Description
* References

A file may contain multiple `event` and `reference` elements.

* Each event is a assigned a sequential ID number:  
  Add new events **to the end** of the events list.  
  *Please, do not reorder existing events.*

* Each reference is assigned a sequential ID number within the event:  
  Add new references **to the end** of the references list.  
  *Please, do not reorder existing references.*

**Example:**

```
<?xml version="1.0" encoding="UTF-8"?>
<events>
    <event id="1">
        <name>First Apple II shipped</name>
        <year>1977</year>
        <description>Retailing at $1,298, the Apple II was the machine that turned Apple into a million-dollar company. It shipped just six months after Apple's founding. Two years later Apple would be worth nearly 50 million dollars. Apple continued selling the Apple II until 1993, shipping between 5 million and 6 million computers.</description>
        <references>
            <reference id="1">https://en.wikipedia.org/wiki/Apple_II</reference>
            <reference id="2">https://www.computerhistory.org/tdih/June/10/</reference>
        </references>
    </event>
    <event id="2">
        <name>Jamf's birthday</name>
        <year>2002</year>
        <description>Zach Halmstad founded Jamf in 2002, driven by his experience as a student and IT professional at the University of Wisconsin – Eau Claire. There, he noted the absence of technologies to manage hundreds of Mac computers and knew he could solve the problem for universities and any organization utilizing Mac devices. In 2003, he was joined by Chip Pearson and together they built Jamf with a mission to help organizations of all sizes to succeed with the Apple platform.</description>
        <references>
            <reference id="1">https://www.linkedin.com/posts/dean-hager-26b4681a_we-owe-them-so-much-the-first-five-jamf-activity-6942520577081450498-i-pj?trk=public_profile_like_view</reference>
            <reference id="2">https://interests.summitpartners.com/summit-stories-jamf-ipo/</reference>
        </references>
    </event>
</events>
```

## Contribute

Adding, modifying, or removing an event requires:

**Creating your own fork of the repository**

1. At the top of the on-this-day repository, click Fork.
2. Choose your GitHub account as the owner.
3. Click Create Fork.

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
5. Provide a short description of the changes you’re making adn then click Create Pull Request.
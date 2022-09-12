## Goal
This iteration's goals are to improve the navigation and page layout, add a poll's end date, and provide some practical ways so that views may query a poll via methods rather than directly checking attributes.

## Features
1. Voting on the questions has a deadline that might be invalid if voting is permitted at any time.
2. Send users to the polls index page if they try to visit a poll detail page while voting is allowed and show an error message on the page.
3. Send users to the polls index page if they access the website's base URL.
4. Allow visitor to view results without voting.
## Goal
This iteration's goals are to improve the navigation and page layout, add a poll's end date, and provide some practical ways so that views may query a poll via methods rather than directly checking attributes.

## Features
1. Voting on the questions has a deadline that might be invalid if voting is permitted at any time.
2. Send users to the polls index page if they try to visit a poll detail page while voting is allowed and show an error message on the page.
3. Send users to the polls index page if they access the website's base URL.
4. Allow visitor to view results without voting.
5. Admin may change the deadline and poll' choices.

## Milestone
- Each poll has a deadline time, so users may vote during that time.
- Without voting, a user can return using the Back to List of Polls links.
- Admin may change the deadline and polling.

## Acceptance Criteria
1. `Iteration 2`'s work must be completely merged into the `master` branch.
2. When the end dates, the poll closes.
3. Improve the design of the polls.
4. After the deadline, users cannot vote.
5. One vote per user is allowed.
6. Results are available for viewing without voting.
7. Passing every test.
8. Using links in the application, users can go between pages.

## Retrospective Summary

#### What went right?
- The page can run correctly
#### What went wrong?
- Problems about git command that makes my brach have many errors
#### What have I learned?
- Many commands that I used to misunderstand, understand HTML better.
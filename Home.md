Welcome to the john-expense-tracking wiki!
This is my 1st React Framework App called John's Expense Tracker.

It tracks the Actor's typed in expenses with local browser storage.

# Commands used and learned

## heroku commands learning

A [Heroku](heroku.com) created a login account

B [ Instructions for heroku setup](https://devcenter.heroku.com/articles/heroku-cli)

C [Downloaded from heroku.com CLI for Windows](https://devcenter.heroku.com/articles/heroku-cli)

D restarted my VSC environment and it picked up the new heroku environment variables.

PS > `heroku --version`
```
heroku/7.59.2 win32-x64 node-v12.21.0
```
I decided to do two phase authentication for my account so heroku had me download the Salesforce Authentication App from my Smart Phone App store.  Salesforce owns Heroku or does it's security. It's also mentioned in the heroku Terms of Service.
`I logged into the Salesforce Authentication App and did what it bade me do...`

PS > `heroku login`
```
heroku: Press any key to open up the browser to login or q to exit:
Opening browser to https://cli-auth.heroku.com/auth/cli/browser/ef4cbf13-bdb5-4582-8241-dd6d9cf85ae2?requestor=SFMyNTY.g2gDbQAAAAw3My4xMS4yNi4yMzZuBgCwJkAnfwFiAAFRgA.bu-E3O7R0nOOaBiLCLslmJnWkACtaaZ-h7xo_QYoKqk
Logging in... done
Logged in as encompassing.residential@gmail.com
```

PS > `heroku create`
```
Creating app... done, ⬢ gentle-crag-64091
https://gentle-crag-64091.herokuapp.com/ | https://git.heroku.com/gentle-crag-64091.git
```
PS > `heroku create john-expense-tracking --buildpack mars/create-react-app`    
```
Creating ⬢ john-expense-tracking... !
 !    Name john-expense-tracking is already taken
```

My base / default website was up.  Nothing set up yet, No Code uploaded or ran on heroku.
[my heroku Expense Tracking App john-expense-tracking.herokuapp.com](https://john-expense-tracking.herokuapp.com/`)

Next is trying to get a basic React App uploaded and talking to my Github account.

In `heroku -> setting` I added Node.js as base package.

(Following this website for heroku install instructions of React App)[https://github.com/mars/create-react-app-buildpack#usage]



```
For funsies I tried URL [https://random-name-here.herokuapp.com/](https://random-name-here.herokuapp.com/) and heroku responded on 02/23/2022 @ 07:53:58 PACific time with webpage of:

// 20220223075358
// https://random-name-here.herokuapp.com/

{
  "message": "Name Generator App"
}
```

## npm and other commands to get versions of code used:
```
PS > npm view react version
17.0.2

PS john-expense-tracking> npm list --depth 0
C:\Users\johnc\Documents\Computer\SDMM\john-expense-tracking
└── (empty)

PS john-expense-tracking> cd expense-tracking

PS john-expense-tracking\expense-tracker> npm list --depth 0 
expense-tracker@0.1.0 C:\Users\johnc\Documents\Computer\SDMM\john-expense-tracking\expense-tracker
├── @testing-library/jest-dom@5.16.2
├── @testing-library/react@12.1.2
├── @testing-library/user-event@13.5.0
├── react-dom@17.0.2
├── react-scripts@5.0.0
├── react@17.0.2
└── web-vitals@2.1.4
```

## git commands learning
[Click here to get John's Expense Tracking on GitHub](https://github.com/EncompassingResidential/John-Expense-Tracking.git)

`git --version`
git version 2.35.1.windows.2

`git remote add origin "https://github.com/EncompassingResidential/John-Expense-Tracking.git"`

### switched to main branch
`git checkout main`

### Merge in the changes from master branch
```
git merge master

git add --all

git commit -m "<commit comment here>"

git show "to show latest commit and hash."

git branch        [to show local branches]

git branch -r     [to show remote branches]

git branch -a     [to show local and remote branches]
```

This shows the differences from the previous version of the file in a subdirectory<br>
`git diff HEAD~1 expense-tracker/src/App.js`

This shows the differences from the current and the 3rd version Back from the HEAD of the file in a subdirectory<br>
`git diff HEAD~3 expense-tracker/src/App.js`

## React commands

In my VSC (Visual Studio Code) App in it's Terminal < Ctrl-` is Switch to Terminal or Hide it ><br>

[Note: I use Power Shell for my Terminal hence the PS> ]

```
PS> npx create-react-app@latest expense-tracker

PS> cd expense-tracker

PS> npm start
```

[Adding Images, Fonts and Files to React App](https://create-react-app.dev/docs/adding-images-fonts-and-files/)

[React Image Tage](https://daveceddia.com/react-image-tag/)

[Chris Sev's How to Add Fonts to a React Project](https://www.better.dev/how-to-add-fonts-to-a-react-project)
Shows Google fonts example and different ways to use:

1. HTML link
2. npm install WebFontLoader
3. React public/font folder and CSS' @font-face

## HTML Learning
[CSS Marker used for Bullet Point manipulation](https://developer.mozilla.org/en-US/docs/Web/CSS/::marker)

[This Developer Mozilla page](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/br) one stated Do Not use `<br>` for breaks because they cause havoc for Accessibility Readers.<br>

## Javascript [Re-]learnings

Oh yes, JSON.stringify() can help you show / print out what objects contents are.  e.g. 
```
const element = (
  <h1 className="header">This is JSX 2/15/22 4:03 pm {Date.now()}</h1>
)
console.log(JSON.stringify(element))
// {"type":"h1","key":null,"ref":null,<
    "props":{"className":"header","children":["This is JSX 2/15/22 4:03 pm ",1644961580301]},
    "_owner":null,"_store":{}}
```
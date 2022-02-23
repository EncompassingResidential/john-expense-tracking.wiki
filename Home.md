Welcome to the john-expense-tracking wiki!
This is my 1st React Framework App called John's Expense Tracker.

It tracks the Actor's typed in expenses with local browser storage.

# Commands used and learned

## heroku commands learning

`heroku create john-expense-tracking --buildpack mars/create-react-app`

For funsies I tried URL [https://random-name-here.herokuapp.com/](https://random-name-here.herokuapp.com/) and heroku responded on 02/23/2022 @ 07:53:58 PACific time with webpage of:
```
// 20220223075358
// https://random-name-here.herokuapp.com/

{
  "message": "Name Generator App"
}
```

## git commands learning
[Click here to get John's Expense Tracking on GitHub](https://github.com/EncompassingResidential/John-Expense-Tracking.git)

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
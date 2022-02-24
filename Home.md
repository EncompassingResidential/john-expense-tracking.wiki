Welcome to the john-expense-tracking wiki!
This is my 1st React Framework App called John's Expense Tracker.

#H3 HERE is 2/24/2022 7:20 am heroku logs --tail 
```
PS C:\Users\johnc\Documents\Computer\SDMM\john-expense-tracking> heroku logs --tail

2022-02-24T15:08:40.160980+00:00 app[api]: Deploy 9d0b8403 by user encompassing.residential@gmail.com
2022-02-24T15:08:40.160980+00:00 app[api]: Release v11 created by user encompassing.residential@gmail.com
2022-02-24T15:08:40.445978+00:00 heroku[web.1]: Restarting
2022-02-24T15:08:40.517930+00:00 heroku[web.1]: State changed from up to starting
2022-02-24T15:08:41.510464+00:00 heroku[web.1]: Stopping all processes with SIGTERM
2022-02-24T15:08:41.933523+00:00 heroku[web.1]: Process exited with status 143
2022-02-24T15:08:46.000000+00:00 app[api]: Build succeeded
2022-02-24T15:08:48.456538+00:00 heroku[web.1]: Starting process with command `npm start`
2022-02-24T15:08:51.004566+00:00 app[web.1]:
2022-02-24T15:08:51.004601+00:00 app[web.1]: > expense-tracker@0.1.0 start
2022-02-24T15:08:51.004601+00:00 app[web.1]: > react-scripts start
2022-02-24T15:08:51.004601+00:00 app[web.1]:
2022-02-24T15:08:58.727337+00:00 app[web.1]: (node:29) [DEP_WEBPACK_DEV_SERVER_ON_AFTER_SETUP_MIDDLEWARE] DeprecationWarning: 'onAfterSetupMiddleware' option is deprecated. Please use the 'setupMiddlewares' option.
2022-02-24T15:08:58.727350+00:00 app[web.1]: (Use `node --trace-deprecation ...` to show where the warning was created)
2022-02-24T15:08:58.727695+00:00 app[web.1]: (node:29) [DEP_WEBPACK_DEV_SERVER_ON_BEFORE_SETUP_MIDDLEWARE] DeprecationWarning: 'onBeforeSetupMiddleware' option is deprecated. Please use the 'setupMiddlewares' option.
2022-02-24T15:08:58.838180+00:00 heroku[web.1]: State changed from starting to up
2022-02-24T15:09:00.461555+00:00 app[web.1]: Starting the development server...
2022-02-24T15:09:00.461561+00:00 app[web.1]:
2022-02-24T15:09:29.516928+00:00 heroku[router]: at=error code=H12 desc="Request timeout" method=GET path="/" host=john-expense-tracking.herokuapp.com request_id=16cceb9f-3da6-4580-96fc-4413975d3ce1 fwd="73.11.26.236" dyno=web.1 connect=0ms service=30000ms status=503 bytes=0 protocol=http
2022-02-24T15:09:36.643572+00:00 app[web.1]: Compiled with warnings.
2022-02-24T15:09:36.643578+00:00 app[web.1]: 
2022-02-24T15:09:36.643923+00:00 app[web.1]: src/MainContent.js
2022-02-24T15:09:36.643925+00:00 app[web.1]: Line 26:13:  Using target="_blank" without rel="noreferrer" (which implies rel="noopener") is a security risk in older browsers: 
see https://mathiasbynens.github.io/rel-noopener/#recommendations  react/jsx-no-target-blank
2022-02-24T15:09:36.643925+00:00 app[web.1]:
2022-02-24T15:09:36.643926+00:00 app[web.1]: src/data.js
2022-02-24T15:09:36.643927+00:00 app[web.1]: Line 2:1:  Assign array to a variable before exporting as module default  import/no-anonymous-default-export
2022-02-24T15:09:36.643967+00:00 app[web.1]:
2022-02-24T15:09:36.643968+00:00 app[web.1]: Search for the keywords to learn more about each warning.
2022-02-24T15:09:36.644010+00:00 app[web.1]: To ignore, add // eslint-disable-next-line to the line before.
2022-02-24T15:09:36.644010+00:00 app[web.1]:
2022-02-24T15:09:36.721772+00:00 app[web.1]: assets by path static/ 1.55 MiB
2022-02-24T15:09:36.721773+00:00 app[web.1]: asset static/js/bundle.js 1.48 MiB [emitted] (name: main) 1 related asset
2022-02-24T15:09:36.721774+00:00 app[web.1]: asset static/media/earth_image.0d61699a9ac938d59358.png 40.9 KiB [emitted] [immutable] [from: src/images/earth_image.png] (auxiliary name: main)
2022-02-24T15:09:36.721775+00:00 app[web.1]: asset static/media/map_flag_pngguru.fcf5bbf960e5fd21bd62.png 21.8 KiB [emitted] [immutable] [from: src/images/map_flag_pngguru.png] (auxiliary name: main)
2022-02-24T15:09:36.721776+00:00 app[web.1]: asset index.html 2.17 KiB [emitted]
2022-02-24T15:09:36.721776+00:00 app[web.1]: asset asset-manifest.json 380 bytes [emitted]
2022-02-24T15:09:36.721777+00:00 app[web.1]: runtime modules 28.2 KiB 13 modules
2022-02-24T15:09:36.721777+00:00 app[web.1]: modules by path ./node_modules/ 1.34 MiB 98 modules
2022-02-24T15:09:36.721778+00:00 app[web.1]: modules by path ./src/ 25.2 KiB (javascript) 62.7 KiB (asset)
2022-02-24T15:09:36.721778+00:00 app[web.1]: javascript modules 25.1 KiB
2022-02-24T15:09:36.721778+00:00 app[web.1]: modules by path ./src/*.js 13 KiB
2022-02-24T15:09:36.721779+00:00 app[web.1]: ./src/index.js 1.74 KiB [built] [code generated]
2022-02-24T15:09:36.721779+00:00 app[web.1]: + 4 modules
2022-02-24T15:09:36.721779+00:00 app[web.1]: modules by path ./src/*.css 12.1 KiB
2022-02-24T15:09:36.721780+00:00 app[web.1]: ./src/index.css 2.72 KiB [built] [code generated]
2022-02-24T15:09:36.721780+00:00 app[web.1]: + 3 modules
2022-02-24T15:09:36.721780+00:00 app[web.1]: asset modules 84 bytes (javascript) 62.7 KiB (asset)
2022-02-24T15:09:36.721781+00:00 app[web.1]: ./src/images/earth_image.png 42 bytes (javascript) 40.9 KiB (asset) [built] [code generated]
2022-02-24T15:09:36.721781+00:00 app[web.1]: ./src/images/map_flag_pngguru.png 42 bytes (javascript) 21.8 KiB (asset) [built] [code generated]
2022-02-24T15:09:36.721782+00:00 app[web.1]:
2022-02-24T15:09:36.721782+00:00 app[web.1]: WARNING in src/MainContent.js
2022-02-24T15:09:36.721783+00:00 app[web.1]: Line 26:13:  Using target="_blank" without rel="noreferrer" (which implies rel="noopener") is a security risk in older browsers: 
see https://mathiasbynens.github.io/rel-noopener/#recommendations  react/jsx-no-target-blank
2022-02-24T15:09:36.721783+00:00 app[web.1]:
2022-02-24T15:09:36.721783+00:00 app[web.1]: src/data.js
2022-02-24T15:09:36.721784+00:00 app[web.1]: Line 2:1:  Assign array to a variable before exporting as module default  import/no-anonymous-default-export
2022-02-24T15:09:36.721784+00:00 app[web.1]:
2022-02-24T15:09:36.721784+00:00 app[web.1]: webpack 5.69.1 compiled with 1 warning in 37911 ms
2022-02-24T15:11:06.130429+00:00 heroku[router]: at=info method=GET path="/" host=john-expense-tracking.herokuapp.com request_id=61c9c900-eda5-407d-b4e3-39f5c878b18d fwd="73.11.26.236" dyno=web.1 connect=0ms service=52ms status=200 bytes=1466 protocol=http
2022-02-24T15:11:06.560914+00:00 heroku[router]: at=info method=GET path="/static/js/bundle.js" host=john-expense-tracking.herokuapp.com request_id=f6541746-d8f7-42d9-b94c-fb1247d3d59c fwd="73.11.26.236" dyno=web.1 connect=0ms service=134ms status=200 bytes=328989 protocol=http
2022-02-24T15:11:07.362326+00:00 heroku[router]: at=info method=GET path="/static/media/earth_image.0d61699a9ac938d59358.png" host=john-expense-tracking.herokuapp.com request_id=969264ec-3c8e-473f-94b7-96a16e0f2545 fwd="73.11.26.236" dyno=web.1 connect=0ms service=3ms status=200 bytes=42146 protocol=http
2022-02-24T15:11:07.592006+00:00 heroku[router]: at=info method=GET path="/images/NC_Home.JPG" host=john-expense-tracking.herokuapp.com request_id=b6275585-8599-4501-b0a2-800bb2bea134 fwd="73.11.26.236" dyno=web.1 connect=0ms service=120ms status=200 bytes=4649903 protocol=http
2022-02-24T15:11:06.314620+00:00 heroku[router]: at=info method=GET path="/style.css" host=john-expense-tracking.herokuapp.com request_id=6a1f20cc-9a26-419c-bd6c-bfb2d8387c62 fwd="73.11.26.236" dyno=web.1 connect=0ms service=10ms status=200 bytes=1466 protocol=http
2022-02-24T15:11:07.416894+00:00 heroku[router]: at=info method=GET path="/static/media/map_flag_pngguru.fcf5bbf960e5fd21bd62.png" host=john-expense-tracking.herokuapp.com request_id=a2a15d63-3efa-4727-9950-07aed962cd34 fwd="73.11.26.236" dyno=web.1 connect=0ms service=5ms status=200 bytes=22675 protocol=http

```

#H3 Here is the heroku build log

```
git add --all
git commit -m "commit descrption"
git push

PS C:\Users\johnc\Documents\Computer\SDMM\john-expense-tracking> heroku restart      

Restarting dynos on ⬢ john-expense-tracking... done

PS C:\Users\johnc\Documents\Computer\SDMM\john-expense-tracking> git push heroku main

Enumerating objects: 20, done.
Counting objects: 100% (20/20), done.
Delta compression using up to 4 threads
Compressing objects: 100% (14/14), done.
Writing objects: 100% (14/14), 13.91 KiB | 103.00 KiB/s, done.
Total 14 (delta 10), reused 0 (delta 0), pack-reused 0
remote: Compressing source files... done.
remote: Building source:
remote: 
remote: -----> Building on the Heroku-20 stack
remote: -----> Using buildpack: heroku/nodejs
remote: -----> Node.js app detected
remote:        
remote: -----> Creating runtime environment
remote:
remote:        NPM_CONFIG_LOGLEVEL=error
remote:        NODE_VERBOSE=false
remote:        NODE_ENV=production
remote:        NODE_MODULES_CACHE=true
remote:
remote: -----> Installing binaries
remote:        engines.node (package.json):  16.x
remote:        engines.npm (package.json):   unspecified (use default)
remote:
remote:        Resolving node version 16.x...
remote:        Downloading and installing node 16.14.0...
remote:        Using default npm version: 8.3.1
remote:        
remote: -----> Restoring cache
remote:        - node_modules
remote:        
remote: -----> Installing dependencies
remote:        Installing node modules
remote:        
remote:        added 1238 packages, and audited 1239 packages in 26s
remote:
remote:        169 packages are looking for funding
remote:          run `npm fund` for details
remote:
remote:        6 moderate severity vulnerabilities
remote:
remote:        To address all issues (including breaking changes), run:
remote:          npm audit fix --force
remote:
remote:        Run `npm audit` for details.
remote:        
remote: -----> Build
remote:        Running build
remote:        
remote:        > expense-tracker@0.1.0 build
remote:        > react-scripts build
remote:
remote:        Creating an optimized production build...
remote:        Compiled with warnings.
remote:
remote:        src/MainContent.js
remote:          Line 26:13:  Using target="_blank" without rel="noreferrer" (which implies rel="noopener") is a security risk in older browsers: see https://mathiasbynens.github.io/rel-noopener/#recommendations  react/jsx-no-target-blank
remote:
remote:        src/data.js
remote:          Line 2:1:  Assign array to a variable before exporting as module default  import/no-anonymous-default-export
remote:
remote:        Search for the keywords to learn more about each warning.
remote:        To ignore, add // eslint-disable-next-line to the line before.
remote:
remote:        File sizes after gzip:
remote:
remote:          43.96 kB  build/static/js/main.306e0586.js
remote:          742 B     build/static/css/main.9d99a4b7.css
remote:
remote:        The project was built assuming it is hosted at /.
remote:        You can control this with the homepage field in your package.json.
remote:
remote:        The build folder is ready to be deployed.
remote:        You may serve it with a static server:
remote:
remote:          npm install -g serve
remote:          serve -s build
remote:
remote:        Find out more about deployment here:
remote:
remote:          https://cra.link/deployment
remote:
remote:        
remote: -----> Caching build
remote:        - node_modules
remote:        
remote: -----> Pruning devDependencies
remote:        
remote:        up to date, audited 1239 packages in 2s
remote:
remote:        169 packages are looking for funding
remote:          run `npm fund` for details
remote:
remote:        6 moderate severity vulnerabilities
remote:
remote:        To address all issues (including breaking changes), run:
remote:          npm audit fix --force
remote:
remote:        Run `npm audit` for details.
remote:        
remote: -----> Build succeeded!
remote: -----> Discovering process types
remote:        Procfile declares types     -> (none)
remote:        Default types for buildpack -> web
remote:
remote: -----> Compressing...
remote:        Done: 77M
remote:        Released v11
remote:        https://john-expense-tracking.herokuapp.com/ deployed to Heroku
remote:
remote:  !
remote:  ! ## Warning - The same version of this code has already been built: 9d0b8403eceac464dcdd516f21dddc9100f718b4
remote:  !
remote:  ! We have detected that you have triggered a build from source code with version 9d0b8403eceac464dcdd516f21dddc9100f718b4
remote:  ! at least twice. One common cause of this behavior is attempting to deploy code from a different branch.
remote:  !
remote:  ! If you are developing on a branch and deploying via git you must run:
remote:  !
remote:  !     git push heroku <branchname>:main
remote:  !
remote:  ! This article goes into details on the behavior:
remote:  !   https://devcenter.heroku.com/articles/duplicate-build-version
remote:
remote: Verifying deploy... done.
To https://git.heroku.com/john-expense-tracking.git
   45dfd99e..9d0b8403  main -> main
```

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
That created a heroku project with a randomly generated heroku project name of gentle-crag-64091

PS > `heroku create john-expense-tracking --buildpack mars/create-react-app`    
```
Creating ⬢ john-expense-tracking... !
 !    Name john-expense-tracking is already taken
```
It stated name project name already taken, but it did create a 2nd project with the proper heroku name of john-expense-tracking

My base / default website was up.  Nothing set up yet, No Code uploaded or ran on heroku.
[my heroku Expense Tracking App john-expense-tracking.herokuapp.com](https://john-expense-tracking.herokuapp.com/`)

Next is trying to get a basic React App uploaded and talking to my Github account.

In `heroku -> setting` I added Node.js as base package.

[Following this website for heroku install instructions of React App](https://github.com/mars/create-react-app-buildpack#usage)

### Creating the heroku link to the remote heroku server / website

`PS > heroku git:remote -a john-expense-tracking`

To send to Github
`PS > git push`

This is the BIG Push to heroku (The autobuild feature of heroku might not need this command, but it might get the code updates from Github directly)
`PS > git push heroku main`

### IF push heroku fails with message `Your account has reached its concurrent builds limit.`

Then you need to run command line `PS > heroku restart`

To test production version on my machine : local VSC terminal
`PS > npm run build`

to see heroku runtime log of Application running:
`PS > heroku logs --tail`

to open heroku hosted webpage from the command line
`PS > heroku open`

For funsies I tried URL [https://random-name-here.herokuapp.com/](https://random-name-here.herokuapp.com/) and heroku responded (autogenerated) on 02/23/2022 @ 07:53:58 PACific time with a webpage of:

```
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
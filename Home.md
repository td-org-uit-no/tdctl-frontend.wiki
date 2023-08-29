## Welcome to the tdctl-frontend wiki!

This wiki is intended to serve as a good supplement to README.md and CONTRIBUTING.md, which can both be found in the source code. As of right now, it is very limited. Feel free to suggest tutorials and other pages that may be useful here.

# FAQ

## I'm getting a ton of linter errors in my code editor!
When you run either the frontend or the api through a docker container, all the dependencies are correctly installed on the docker image used in the container and _not on your system_. The linter in your code editor doesn't have access to the container files, so it doesn't know about the packages that are used in the code. You must manually install them on your system as well to get correct linting and autocomplete.

### Frontend
1. Install [npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)
2. Install yarn:
```sh
npm install --global yarn
```
3. Install the dependencies:
```sh
yarn install
```
> Still have linter errors on the frontend? Make sure you open the folder containing `tsconfig.json` in your editor.
### API
Install dependencies with pip:
```sh
pip install requirements.txt
```
## I don't have permission to push my code upstream!
To push code upstream you must be a member of the organization td-uit-org-no. Contact nettsideansvarlig via [e-mail](mailto:nettside-ansvarlig@td-uit.no) or ask someone on the [IFI discord server](https://discord.gg/f7BFBVdqnh) to get an invite.


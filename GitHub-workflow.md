>The following page describes the GitHub workflow for `NHS-Practitioners-Guide`

## 1) Fork the repository

Use the `fork` button on the official repository to fork the repository to your personal GitHub account. This function will create a copy of the official repository on you personal account. 

![forked_repo (2)](https://user-images.githubusercontent.com/74986777/154323586-5640972e-7882-4cf5-becd-f8056753986d.png)

## 2) Clone the forked repository to your local machine 

Next, the forked repository on your personal GitHub account must be cloned to your local machine. The `git clone` command can be used to do so. First `cd` to the desired location on your local machine. Next, run the following command:

> :warning: **Warning:** Ensure you use the correct link from your forked repository.

```
$ git clone -b main https://github.com/YOUR_USERNAME/NHS-Practitioners-Guide.git
```

Note, only the `main` branch needs to be cloned, as this is the branch that contains the relevant content. 

## 3) Add an upstream link to the main repository 

Next, create the upstream remote using the command below. This will let you easily keep your local repository up-to-date as the official project progresses. 

> **Note:** The `upstream` repository should be the official NHS repo. 

```
$ git remote add upstream https://github.com/NHS-Dev/NHS-Practitioners-Guide.git
```

remotes can be verified using:

```
$ git remote -v

origin  https://github.com/YOUR_USERNAME/NHS-Practitioners-Guide.git (fetch)
origin  https://github.com/YOUR_USERNAME/NHS-Practitioners-Guide.git (push)
upstream        https://github.com/NHS-Dev/NHS-Practitioners-Guide.git (fetch)
upstream        https://github.com/NHS-Dev/NHS-Practitioners-Guide.git (push)
```

`origin` should point to the forked repository on your personal account, and `upstream` should point to the official repository

## **Important:** Keeping your local repository up-to-date

It is important to frequently keep your local repository up-to-date with updates from the official repository 

```

$ git fetch upstream 

```

## 4) Commit and push the changes to your forked repository.

After making changes, save and commit the changes and push them to the forked repository. 

```
$ git add . 
$ git commit -m "_commit message here_"
$ git push origin 

```

## 5) Submit a pull request
---
title: "How I Made This Website"
date: 2026-12-29
draft: false
description: "Hugo, a retro terminal theme, and a few custom tweaks: how the pieces of this site fit together and why I chose them."
---

## Motivation
I wanted a website that  supports a basic page structure , a light personal blog and a project portfolio. This website can serve as a way to make something that looks appealing and shows personality. As a place where I can share thoughts and write about technology I am excited about. And as somewhere I can display professional and creative projects that would otherwise be out of place in my social media. 

Some of the inspiration for this project came from the following resources:
* [How To / Why Make Internet Art](https://youtu.be/0DZ0wBjFKg4?si=te6PnTE_JQyKI1PL)
* [I started a blog.....in 2024 (why you should too) ](https://youtu.be/dnE7c0ELEH8?si=qQBmmK7gAAhRSOQt)
* [Building a static website in Markdown with Hugo](https://youtu.be/MX4yy1dTVYg?si=9sR5KDgHIwP2bQ9n)

## Architecture
So the list of technical specifications I came up with are the following:

* Support for articles and content in markdown format, one of my favorite to write and maintain notes.
* Version control to easily keep changes, backup content and seamlessly do a roll back when something breaks. Git is the best tool for locally managing versioning, and GitHub will store the repository remotely.
* A host provider that helps the deployment be agile, low cost, but also reliable. With a little research, Cloudflare pages turned out to be one of the best options
* A simple domain name. Bought it on Clouflare and this made the setup one-click almost.
* As much as I like a challenging project, I rather decided to work with a static content generator to begin with the basic site scaffolding, a basic theme and the markdown-to-html engine provided for. Hugo looked to me like the best balance of light, easy and adjustable. I also went for the "Terminal" theme

![system diagram](website-architecture.svg)

## Implementation

I already had git installed in my environment, so I do not go over installing git.

To setup the requirements for the website I rant the following commands in the powershell terminal:

```Powershell
winget install -e --id Hugo.Hugo 
hugo new project personal-portfolio
cd .\personal-portfolio\
git init
git submodule add -f https://github.com/panr/hugo-theme-terminal.git themes/terminal
echo "theme = 'terminal'" >> hugo.toml
hugo server
```

I installed Hugo via ```winget install -e --id Hugo.Hugo ```. The command ```hugo new project personal-portfolio``` creates both the personal-portfolio project and the files for the hugo project. I cd into the folder just created and ```git init``` initializes the local repository for version control. 
The next line ```git submodule add -f https://github.com/panr/hugo-theme-terminal.git themes/terminal``` downloads the repository from the given url and into the folder path themes/terminal. Using the command git submodule ensures my repository knows the theme folder is a sub repository with its own version control. Finally ```echo "theme = 'terminal'" >> hugo.toml``` declares the theme used in our Hugo project configuration file; a file where a lot of other useful information like menus get declared. ```hugo server``` spins up a local server that serves our project accesible via http://localhost:1313/

After creating the initial project the rest consisted on creating the home page, and then staging, commiting and pushing my initial project to the remote repository


```
# creating the homepage markdown file
New-Item content/_index.md -ItemType File
# staging all the files in my project
git add .
# creating the main branch for versions of my project
git branch -M main
# comming all the staged changes/files
git commit -m "Created homepage for personal portfolio"
# pushing the git repo to my remote one
git remote add origin https://github.com/[myusername]/personal-portfolio.git
```

 I use the command ``` git push origin main ``` to push the local repository to the remote one. Initially git will ask us to authenticate to github if this has not been done before.

Once the project and the repository has been setup, the next step is to create the project in cloud flare. 

![](Pasted%20image%2020261217215338.png)

![](Pasted%20image%2020261217215404.png)

The important step when creating the application (beside connecting the github account and correct repository) is to configure the settings. There a chance cloudflare forces the project as a worker rather than as a classic Cloudflare pages project. For faster deployment I recommend selecting "use classic pages workflow" during the initial setup as it will make deploying the project much easier.

| Setting                | Value                                             |
| ---------------------- | ------------------------------------------------- |
| Build command          | `git submodule update --init --recursive && hugo` |
| Build output directory | `public`                                          |

Additionally it is recommended to add the environment variable indicating the hugo version used. HUGO_VERSION set to my local version. This can be found with command ``` hugo version```

# customizing

This is the part I want to keep open as keep adjusting this website and I discover new way to do so. The best resource to learn how to do so is the Hugo documentation of course. 

For me, the main thing to learn was that the main pages and posts will be created in the _content_ folder. Custom css to override certain parts of the theme should live in 
_static/css_ folder. And to override certain html elements, we can create new html files in _layouts/partials_. The reason we want to use these folders rather than directly changing files inside our theme folder is that the aforementioned folders Hugo treats as having higher precedence, and we also wont run into problems when needing the update the theme.

As an example of what we can adjust, I created the following files to change to my previously designed logo, and change the color that come by default with the Terminal theme

``` html layouts\partials\logo.html
<a href="/">
    <div class="logo custom-logo">
        <span>&lt;ALBERTO</span>
        <span>ESCOBAR&gt;</span>
    </div>
</a>
```

```css static\css\terminal.css
@import url('https://fonts.googleapis.com/css2?family=Rubik+Mono+One&display=swap');
  
:root {
  --background: #1d2021;
  --foreground: #ebdbb2;
  --accent: #35d939;
  --radius: 0;
  --font-size: 1rem;
  --line-height: 1.54em;
}
  
.logo.custom-logo {
    font-family: 'Rubik Mono One', monospace;
    font-weight: 400;
    flex-direction: column;
    align-items: flex-start;
    line-height: 0.9;
}
```

As result, I obtained something more personalized than what I had out of the box. 

# Conclusion

This is by no means a complete explanation of everything that I adjusted in my website, and there is a lot that Hugo, html, javascript, etc. have to offer. As I continue experimenting around with this website, I discover something cool worth going over I will definitely write a  bit more about it in the future. However, I don't want to make this quick explainer too long so I am keeping the focus on the setup and outlining the architecture for now. Cheers
# Tools
The main development environment is based on Unity and C#. It's recommended to use JetBrains Rider for its extended integration with the Unity editor.
[Unity Download](https://store.unity.com/download)  
[Rider Download](https://www.jetbrains.com/rider/download)

# Setup
Please adhere to the [Git Conventions]() used.
Clone the repository to your local file system.  
`git clone https://github.com/Ezraay/card-game`  
  
Switch to the development branch.  
`git branch develop`  
  
Make sure you use the same Unity version as the project.  

# Changes
Checkout a new branch for the feature you wish to work on. See the [Issues Page](https://github.com/Ezraay/card-game/issues) for ideas on what needs to be done. Branch names are described in the [Branches](https://github.com/Ezraay/card-game/wiki/Branches) page. For example:  
`git checkout -b "feature/options-menu`

Make sure your commit messages are in line with the conventions shown in the [Commit Messages](https://github.com/Ezraay/card-game/wiki/Commit-Messages) page.  
`git commit -m "feature/music-volume-slider"`  

Then when all commits are done that solve an issue, push to your issue branch and create a pull request to the develop branch.  
`git push`
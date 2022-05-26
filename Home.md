Welcome to the ohmyzsh wiki!

* Clone this repo

* Install the font https://github.com/powerline/fonts/blob/master/RobotoMono/Roboto%20Mono%20for%20Powerline.ttf
  * Setup `Iterm2 -> Preferences -> Profiles -> Default -> Text -> Fonts` 
  * `ITerm 3.3.7`

* Checkout branch `feature/personal-setup`

* Update the file `~/.zshrc`

```bash
  1 . ~/.bash_profile
  2
  3 # Path to your oh-my-zsh installation.
  4 export ZSH=/${HOME}/.oh-my-zsh
  5
  6 . ~/.oh-my-zsh/lib/cli-versions.sh
```

* Create the file `~/.bash_profile`

* If you need, update terminal with zsh

```console
chsh -s $(which zsh)
```

> Don't forget to install `gitmoji`
> `brew install gitmoji`
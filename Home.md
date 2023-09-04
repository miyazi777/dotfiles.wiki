```
[alias]
	co = checkout
	sw = !git branch -v| fzf --no-sort | awk '{ print substr($0, 2)}' | awk '{print $1}' | xargs git co
	st = status	
	cm = commit -m
        pushf = push --force-with-lease
	tree = log --graph --pretty=format:'%x09%C(auto) %h %Cgreen %ar %Creset%x09by"%C(cyan ul)%an%Creset" %x09%C(auto)%s %d'
        df = "!f() { args=$@; [ -z \"$args\" ] && args=HEAD; ([ \"$args\" = \"HEAD\" ] && git status --short || git diff --name-status $args | sed 's/\t/  /') | fzf --preview \"echo {} | cut -c 4- | xargs git diff --color=always $args --\" --multi --height 90% | cut -c 4-; }; f"
        ad = !git df | xargs git add --
        rs = !git df | xargs git reset --

```

```
## common docker container selector
alias -g DC='`docker ps | tail -n +2 | fzf | cut -d" " -f1`'
```

```
# git setting
function git_branch() {
  git branch -v| fzf --no-sort | awk '{ print substr($0, 2)}' | awk '{print $1}'
}

alias g='git'
alias ggraph='git log --oneline --graph --decorate'
alias -g B='"$(git_branch)"'
alias gsw='git switch B'
```

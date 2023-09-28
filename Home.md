https://github.com/mollifier/anyframe

```
#### gcp project switcher
function anyframe-widget-execute-gcp-project() {
  gcloud config configurations list | tail -n +2 \
  | anyframe-selector-auto \
  | awk '{print $1}' \
  | anyframe-action-execute gcloud config configurations activate
}
zle -N anyframe-widget-execute-gcp-project
alias gcp=anyframe-widget-execute-gcp-project

```



```

		_, err := testcli(me.Email).GetPopulation(ctx, params)
		var e *ogen.ErrorStatusCode
		if !errors.As(err, &e) {
			t.Fatalf("received unexpected response: err=%+v", err)
		}
		if e.StatusCode != http.StatusNotFound {
			t.Errorf("expected error to be of type *population.GetPopulationNotFound, got %T", err)
		}
```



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

## common docker container selector
alias -g DC='`docker ps | tail -n +2 | fzf | cut -d" " -f1`'
alias -g DCA='`docker ps -a | tail -n +2 | fzf | cut -d" " -f1`'
alias -g DI='$(docker images | tail -n +2 | fzf | awk "{print \$1\":\"\$2}")'

alias dex='docker exec -it DC /bin/bash'
alias dlog='docker logs DC'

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
```
# fzf
export FZF_DEFAULT_COMMAND='rg --files --hidden --follow --glob "!.git/*"'
export FZF_DEFAULT_OPTS='--height 50% --exact --reverse --border'
export FZF_COMPLETION_TRIGGER="**"
alias fz='fzf'
[ -f ~/.fzf.zsh ] && source ~/.fzf.zsh
```
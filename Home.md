```
// 既定値を上書きするには、このファイル内にキー バインドを挿入します
[
  // -------------------------------------------------------------------
  // editor
  // -------------------------------------------------------------------
  // エディターの移動
  {
    "key": "ctrl+l",
    "command": "workbench.action.nextEditor",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  {
    "key": "ctrl+h",
    "command": "workbench.action.previousEditor",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  // エディターの位置を移動
  {
    "key": "ctrl+k ctrl+l",
    "command": "workbench.action.moveEditorRightInGroup",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  {
    "key": "ctrl+shift+pagedown",
    "command": "-workbench.action.moveEditorRightInGroup"
  },
  {
    "key": "ctrl+k ctrl+h",
    "command": "workbench.action.moveEditorLeftInGroup",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  {
    "key": "ctrl+shift+pageup",
    "command": "-workbench.action.moveEditorLeftInGroup"
  },
  // ペイン分割
  {
    "key": "ctrl+j shift+5",
    "command": "workbench.action.splitEditorRight",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  {
    "key": "ctrl+j shift+'",
    "command": "workbench.action.splitEditorDown",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  // ペインのフォーカス移動
  {
    "key": "ctrl+j h",
    "command": "workbench.action.navigateLeft",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  {
    "key": "ctrl+j l",
    "command": "workbench.action.navigateRight",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  {
    "key": "ctrl+j k",
    "command": "workbench.action.navigateUp",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  {
    "key": "ctrl+j j",
    "command": "workbench.action.navigateDown",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  // エディタに戻る
  {
    "key": "ctrl+; e",
    "command": "workbench.action.focusFirstEditorGroup",
    "when": "!editorFocus"
  },
  // エディタを閉じる
  {
    "key": "ctrl+w",
    "command": "workbench.action.closeActiveEditor",
    "when": "editorFocus"
  },

  // ---------------------------------
  // bookmark plugin
  // ---------------------------------
  // toggle bookmarks
  {
    "key": "ctrl+m ctrl+m",
    "command": "bookmarks.toggle",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  // next bookmarks
  {
    "key": "ctrl+m ctrl+n",
    "command": "bookmarks.jumpToNext",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  // previous bookmarks
  {
    "key": "ctrl+m ctrl+p",
    "command": "bookmarks.jumpToPrevious",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  // show bookmarks
  {
    "key": "ctrl+m ctrl+l",
    "command": "bookmarksExplorer.focus",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  // labeled bookmark
  {
    "key": "ctrl+m ctrl+.",
    "command": "bookmarks.toggleLabeled"
  },
  // claer all bookmak: command pallete: [ Bookmarks: Clear From All Files ] 

  // ---------------------------------
  // todo tree plugin
  // ---------------------------------
  {
    "key": "ctrl+; o",
    "command": "todo-tree-view.focus",
    // "command": "todo-tree.ShowTreeView",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },

  // -------------------------------------------------------------------
  // search under cursor extension
  // -------------------------------------------------------------------
  {
    "key": "; s",
    "command": "extension.searchUnderCursor",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  // -------------------------------------------------------------------
  // 検索
  // -------------------------------------------------------------------
  // 検索窓を開く
  {
    "key": "ctrl+; s",
    "command": "workbench.view.search"
  },

  // ワークスペース検索窓内にフォーカスがある時、検索結果に移動
  {
    "key": "ctrl+r",
    "command": "search.action.focusSearchList",
    "when": "hasSearchResult && sideBarFocus && !listFocus && inputFocus"
  },
  // ワークスペース検索結果内にいる時、検索結果をクリア
  {
    "key": "ctrl+c",
    "command": "search.action.clearSearchResults",
    "when": "hasSearchResult && sideBarFocus && listFocus"
  },

  // -------------------------------------------------------------------
  // file explorer
  // -------------------------------------------------------------------
  // file explorerを開く
  {
    "key": "ctrl+; f",
    "command": "workbench.view.explorer"
  },
  // file explorerからエディタに戻る
  {
    "key": "ctrl+; e",
    "command": "workbench.action.focusFirstEditorGroup",
    "when": "!editorFocus"
  },
  // タイムラインペインを開く
  // alias: open-timeline
  {
    "key": "ctrl+; h",
    "command": "timeline.focus"
  },
  // ファイルを開く
  {
    "key": "Enter",
    "command": "list.select",
    "when": "explorerViewletFocus && explorerViewletVisible && !explorerResourceIsFolder && !InputFocus"
  },
  // フォルダを開く
  {
    "key": "Enter",
    "command": "list.toggleExpand",
    "when": "explorerViewletFocus && explorerViewletVisible && explorerResourceIsFolder && !InputFocus"
  },
  // ファイル追加
  {
    "key": "ctrl+a",
    "command": "explorer.newFile",
    "when": "explorerViewletFocus && explorerViewletVisible && !InputFocus"
  },
  // フォルダ追加
  {
    "key": "ctrl+f",
    "command": "explorer.newFolder",
    "when": "explorerViewletFocus && explorerViewletVisible && !InputFocus"
  },
  // ファイル名変更
  {
    "key": "ctrl+r",
    "command": "renameFile",
    "when": "explorerViewletFocus && explorerViewletVisible && !InputFocus"
  },
  // ファイルコピー
  {
    "key": "ctrl+c",
    "command": "filesExplorer.copy",
    "when": "explorerViewletFocus && explorerViewletVisible && !InputFocus"
  },
  // ファイルペースト
  {
    "key": "ctrl+p",
    "command": "filesExplorer.paste",
    "when": "explorerViewletFocus && explorerViewletVisible && !InputFocus"
  },
  // ファイル削除
  {
    "key": "ctrl+d",
    "command": "deleteFile",
    "when": "explorerViewletFocus && explorerViewletVisible && !InputFocus"
  },
  // 指定フォルダ内の検索
  {
    "key": "ctrl+s",
    "command": "filesExplorer.findInFolder",
    "when": "explorerResourceIsFolder && explorerViewletVisible && filesExplorerFocus && !InputFocus"
  },

  // -------------------------------------------------------------------
  // GitLens extension
  // -------------------------------------------------------------------
  // ファイルのコミット履歴を開く
  // alias: open-git-commit-history
  {
    "key": "ctrl+; g",
    "command": "gitlens.openFileHistory",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },

  // -------------------------------------------------------------------
  // terminal
  // -------------------------------------------------------------------
  // ターミナルを開く
  {
    "key": "ctrl+; t",
    "command": "workbench.action.terminal.focus",
    "when": "!terminalFocus"
  },
  // ターミナル最大化
  {
    // "key": "alt+shift+m",
    "key": "ctrl+k m",
    "command": "workbench.action.toggleMaximizedPanel",
    "when": "terminalProcessSupported && terminalFocus"
  },
  // 規定のctrl+jを無効に(ターミナルでtmuxを使う為にprefix keyとかぶらないようにする必要がある)
  {
    "key": "ctrl+j",
    "command": "-workbench.action.togglePanel",
    "when": "terminalFocus && terminalProcessSupported"
  },
  // 規定のctrl+eを無効に
  {
    "key": "ctrl+e",
    "command": "-workbench.action.quickOpen",
    "when": "terminalFocus && terminalProcessSupported"
  },
  // ターミナルresize
  // {
  //   "key": "alt+shift+k",

  //   "command": "workbench.action.terminal.resizePaneUp",
  //   "when": "terminalProcessSupported && terminalFocus"
  // },
  // {
  //   "key": "alt+shift+j",
  //   "command": "workbench.action.terminal.resizePaneDown",
  //   "when": "terminalProcessSupported && terminalFocus"
  // },

  // -------------------------------------------------------------------
  // debug 
  // -------------------------------------------------------------------
  // ブレークポイントリストの表示
  {
    "key": "ctrl+; d",
    "command": "workbench.debug.action.focusBreakpointsView",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  // ブレークポイントのトグル
  {
    "key": "; d",
    "command": "editor.debug.action.toggleBreakpoint",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  // 選択してデバックを開始
  {
    "key": "ctrl+; 5",
    "command": "workbench.action.debug.selectandstart",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  // ブレークポイントのリストを表示
  // 変数のリストを表示
  // luの設定を表示
  
  // 実行とデバックを表示
  // {
  //   "key": "ctrl+; r",
  //   "command": "workbench.view.debug",
  //   "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  // },
  // open debug console
  // {
  //   "key": "ctrl+; d",
  //   "command": "workbench.panel.repl.view.focus",
  //   "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  // },

  // -------------------------------------------------------------------
  // code runner extension
  // -------------------------------------------------------------------
  // 実行
  {
    "key": "ctrl+; r",
    "command": "code-runner.run",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },

  // -------------------------------------------------------------------
  // quick open
  // -------------------------------------------------------------------
  // コマンドパレットを起動
  {
    "key": "; c",
    "command": "workbench.action.showCommands",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  // クイックオープンを開く
  {
    "key": "; ;",
    "command": "workbench.action.quickOpen",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  // ファイル内のシンボル移動
  {
    "key": "; o",
    "command": "workbench.action.gotoSymbol",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  // クイックオープン内を移動
  // {
  //   "key": "ctrl+n",
  //   "command": "workbench.action.quickOpenNavigateNextInFilePicker",
  //   "when": "inFilesPicker && inQuickOpen"
  // },
  // {
  //   "key": "ctrl+p",
  //   "command": "workbench.action.quickOpenNavigatePreviousInFilePicker",
  //   "when": "inFilesPicker && inQuickOpen"
  // },
  // // クイックオープン内を移動する為に既存の設定を無効化
  // {
  //   "key": "ctrl+p",
  //   "command": "-workbench.action.quickOpenNavigateNextInFilePicker",
  //   "when": "inFilesPicker && inQuickOpen"
  // },
  // {
  //   "key": "ctrl+shift+p",
  //   "command": "-workbench.action.quickOpenNavigatePreviousInFilePicker",
  //   "when": "inFilesPicker && inQuickOpen"
  // },

  // -------------------------------------------------------------------
  // problem open
  // -------------------------------------------------------------------
  {
    "key": "ctrl+; p",
    "command": "workbench.action.problems.focus",
    "when": "!problemsFocus"
  },

  // -------------------------------------------------------------------
  // sidebar
  // -------------------------------------------------------------------
  // サイドバーの表示・非表示
  {
    "key": "ctrl+k s",
    "command": "workbench.action.toggleSidebarVisibility"
  },
  // サイドバーの移動
  {
    "key": "ctrl+alt+n",
    "command": "workbench.action.nextSideBarView"
  },
  {
    "key": "ctrl+alt+p",
    "command": "workbench.action.previousSideBarView"
  }

  // -------------------------------------------------------------------
  // activity bar
  // -------------------------------------------------------------------
  // アクティビティバーの表示・非表示
  {
    "key": "ctrl+k a",
    "command": "workbench.action.toggleActivityBarVisibility"
  },
  // アクティビティバーの表示・非表示
  {
    "key": "ctrl+; a",
    "command": "workbench.action.focusActivityBar"
  },

  // -------------------------------------------------------------------
  // panel 
  // -------------------------------------------------------------------
  // パネルの表示・非表示
  {
    "key": "ctrl+k p",
    "command": "workbench.action.togglePanel"
  },
  // パネルの移動
  {
    "key": "ctrl+alt+.",
    "command": "workbench.action.nextPanelView"
  },
  {
    "key": "ctrl+alt+,",
    "command": "workbench.action.previousPanelView"
  },
  // 既定の設定を無効化
  {
    "key": "ctrl+j",
    "command": "-workbench.action.togglePanel"
  },

  // -------------------------------------------------------------------
  // quick view
  // -------------------------------------------------------------------
  // クイックビューを開く
  {
    "key": "ctrl+k q",
    "command": "workbench.action.quickOpenView"
  },

  // -------------------------------------------------------------------
  // show all editors
  // -------------------------------------------------------------------
  // 全てのエディタを表示
  {
    "key": "ctrl+k ctrl+e",
    "command": "workbench.action.showAllEditors"
  },
  {
    "key": "ctrl+k ctrl+p",
    "command": "-workbench.action.showAllEditors"
  },

  // -------------------------------------------------------------------
  // ???
  // -------------------------------------------------------------------
  {
    "key": "ctrl+[",
    "command": "-editor.action.outdentLines",
    "when": "editorTextFocus && !editorReadonly"
  },

  // -------------------------------------------------------------------
  // trigger suggest
  // -------------------------------------------------------------------
  {
    "key": "shift+space",
    "command": "editor.action.triggerSuggest",
    "when": "editorHasCompletionItemProvider && textInputFocus && !editorReadonly"
  },
  // {
  //   "key": "ctrl+space",
  //   "command": "-editor.action.triggerSuggest",
  //   "when": "editorHasCompletionItemProvider && textInputFocus && !editorReadonly"
  // },


  // -------------------------------------------------------------------
  // etc
  // -------------------------------------------------------------------
  // 新規の空ファイルを作成
  {
    "key": "; n",
    "command": "workbench.action.files.newUntitledFile",
    "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  },
  // 文字の拡大縮小のリセット
  {
    "key": "ctrl+shift+alt+0",
    "command": "editor.action.fontZoomReset"
  },
  // 文字の拡大
  {
    "key": "ctrl+shift+alt+=",
    "command": "editor.action.fontZoomIn"
  },
  // 文字の縮小
  {
    "key": "ctrl+shift+alt+-",
    "command": "editor.action.fontZoomOut"
  },
  {
    "key": "ctrl+alt+e",
    "command": "-rest-client.switch-environment"
  },
  {
    "key": "ctrl+m ctrl+x",
    "command": "bookmarks.jumpToNext",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+alt+l",
    "command": "-bookmarks.jumpToNext",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+k ctrl+p",
    "command": "workbench.action.files.copyPathOfActiveFile"
  },
  {
    "key": "ctrl+k p",
    "command": "-workbench.action.files.copyPathOfActiveFile"
  },
  // 現在のエディタで開いているファイルの相対パスをクリップボードにコピー
  // alias: copy-path
  // {
  //   "key": "' p",
  //   "command": "copyRelativeFilePath",
  //   "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  // },
  // {
  //   "key": "ctrl+k ctrl+shift+alt+c",
  //   "command": "-copyRelativeFilePath",
  //   "when": "editorFocus"
  // },
]

// かつての設定
  // -------------------------------------------------------------------
  // source control explorer
  // -------------------------------------------------------------------
  // // scmを開く
  // {
  //   "key": "ctrl+; g",
  //   "command": "workbench.view.scm"
  // },
  // // git add(stage)
  // {
  //   "key": "ctrl+i",
  //   "command": "git.stage",
  //   "when": "sideBarFocus && activeViewlet == 'workbench.view.scm'"
  // },
  // // git checkout(unstage)
  // {
  //   "key": "ctrl+u",
  //   "command": "git.unstage",
  //   "when": "sideBarFocus && activeViewlet == 'workbench.view.scm'"
  // },
  // // spaceでエディターにdiffを開きつつカーソルは残したまま
  // {
  //   "key": "space",
  //   "command": "list.selectAndPreserveFocus",
  //   "when": "sideBarFocus && activeViewlet == 'workbench.view.scm'"
  // },
  // // コミットメッセージの入力へ
  // {
  //   "key": "ctrl+c",
  //   "command": "git.commitStaged",
  //   "when": "sideBarFocus && activeViewlet == 'workbench.view.scm'"
  // },
  // // プッシュ
  // {
  //   "key": "ctrl+p",
  //   "command": "git.push",
  //   "when": "sideBarFocus && activeViewlet == 'workbench.view.scm'"
  // },
  // // commit message input fieldからフォーカスを外す
  // {
  //   "key": "ctrl+l",
  //   "command": "list.focusFirst",
  //   "when": "sideBarFocus && activeViewlet == 'workbench.view.scm'"
  // },

  // -------------------------------------------------------------------
  // github pull request extension
  // -------------------------------------------------------------------
  // pull request extensionを表示する
  // alias: open-pull-request
  // {
  //   "key": "ctrl+; r",
  //   "command": "pr:github.focus",
  //   "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  // },
  // // githubで開く(not working!!!)
  // {
  //   "key": "ctrl+o",
  //   "command": "pr.openPullRequestOnGitHub",
  //   "when": "pr:githubFocus"
  // },

  // -------------------------------------------------------------------
  // clipboard manager extension
  // -------------------------------------------------------------------
  // クリップボード履歴から貼り付け
  // ※ペーストはどうもうまく動作していないので使わない。代わりにclipと打ち込むことで履歴をペーストした方がうまくいく
  // {
  //   "key": "; y",
  //   "command": "clipboard-manager.editor.pickAndPaste",
  //   "when": "!terminalFocus && !sideBarFocus && vim.mode != 'Insert'"
  // },
  // {
  //   "key": "ctrl+alt+y",
  //   "command": "workbench.view.extension.clipboard-manager"
  // },

  // -------------------------------------------------------------------
  // terminal
  // -------------------------------------------------------------------
  // ターミナル分割
  // {
  //   "key": "ctrl+j shift+5",
  //   "command": "workbench.action.terminal.split",
  //   "when": "terminalProcessSupported && terminalFocus"
  // },
  // 分割したターミナルを移動
  // {
  //   "key": "ctrl+j l",
  //   "command": "workbench.action.terminal.focusNextPane",
  //   "when": "terminalFocus && terminalProcessSupported"
  // },
  // {
  //   "key": "ctrl+j h",
  //   "command": "workbench.action.terminal.focusPreviousPane",
  //   "when": "terminalFocus && terminalProcessSupported"
  // },
  // ----- 規定のショートカットを無効に
  //{
  //  "key": "alt+right",
  //  "command": "-workbench.action.terminal.focusNextPane",
  //  "when": "terminalFocus && terminalProcessSupported"
  //},
  //{
  //  "key": "alt+left",
  //  "command": "-workbench.action.terminal.focusPreviousPane",
  //  "when": "terminalFocus && terminalProcessSupported"
  //},

  // ターミナル追加
  // {
  //   "key": "ctrl+j c",
  //   "command": "workbench.action.terminal.new",
  //   "when": "terminalProcessSupported && terminalFocus"
  // },
  // ----- 規定のショートカットを無効に
  // {
  //   "key": "ctrl+shift+`",
  //   "command": "-workbench.action.terminal.new",
  //   "when": "terminalProcessSupported"
  // },
  // ターミナル切り替え
  // {
  //   "key": "ctrl+j n",
  //   "command": "workbench.action.terminal.focusNext",
  //   "when": "terminalProcessSupported && terminalFocus"
  // },
  // {
  //   "key": "ctrl+j p",
  //   "command": "workbench.action.terminal.focusPrevious",
  //   "when": "terminalProcessSupported && terminalFocus"
  // },
  // ターミナルresize
  //{
  //  "key": "alt+shift+l",
  //  "command": "workbench.action.terminal.resizePaneRight",
  //  "when": "terminalProcessSupported && terminalFocus"
  //},
  //{
  //  "key": "alt+shift+h",
  //  "command": "workbench.action.terminal.resizePaneLeft",
  //  "when": "terminalProcessSupported && terminalFocus"
  //},
  //// ターミナル移動1
  //{
  //  "key": "ctrl+j 1",
  //  "command": "workbench.action.terminal.focusAtIndex1",
  //  "when": "terminalProcessSupported && terminalFocus"
  //},
  //// ターミナル移動2
  //{
  //  "key": "ctrl+j 2",
  //  "command": "workbench.action.terminal.focusAtIndex2",
  //  "when": "terminalProcessSupported && terminalFocus"
  //},
  //// ターミナル移動3
  //{
  //  "key": "ctrl+j 3",
  //  "command": "workbench.action.terminal.focusAtIndex3",
  //  "when": "terminalProcessSupported && terminalFocus"
  //},
  //// ターミナル移動4
  //{
  //  "key": "ctrl+j 4",
  //  "command": "workbench.action.terminal.focusAtIndex4",
  //  "when": "terminalProcessSupported && terminalFocus"
  //},
  //// ターミナル移動5
  //{
  //  "key": "ctrl+j 5",
  //  "command": "workbench.action.terminal.focusAtIndex5",
  //  "when": "terminalProcessSupported && terminalFocus"
  //},
```
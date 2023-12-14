# Welcome to our wikipage.

# Some technical aspects
1. [Git Workflow](Git_Workflow)
2. Code Style/Smell
  * Please use Black to format your code: https://black.readthedocs.io/en/stable/getting_started.html, one can use the following command to format the code: `black <filename>`.
  * Please use flake8 to check your code: https://flake8.pycqa.org/en/latest/index.html, one can use the following command to check the code: `flake8 <filename>`.
3. If you want to work on multiple branches at the same time, please use `git worktree` to create multiple working trees: https://git-scm.com/docs/git-worktree.
  * [How to use Git worktree](Git_worktree.md): 
4. Regarding the documentation, please use the following format: https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html
5. Source command.vim in each folder: Put the following code in your `init.vim`
```
" Function to source only if the file command.vim exists
" https://devel.tech/snippets/n/vIIMz8vZ/load-vim-source-files-only-if-they-exist
function! SourceIfExists(file)
  if filereadable(expand(a:file))
    " if input("Coffee or beer? ") == "beer"
    "   echo "Cheers!"
    " endif
    echom a:file . " is about to be sourced."
    exe 'source' a:file
  endif
endfunction
autocmd BufEnter * call SourceIfExists("command.vim")

```
6. [Lsp Config for nvim](Lsp-Config-for-nvim.md)

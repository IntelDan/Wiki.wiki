Use gtags.vim to nagivate code, and bind the below keys:

    Alt + s: find sysmbol
    Alt + r: find reference
    Alt + d: find definition

first need to define the keybings in gtags-scope.vim:

    "find definition
    :nmap <M-d> :Gtags -d <CR>
    "find symbol
    :nmap <M-s> :Gtags -s <CR>
    "find reference
    :nmap <M-r> :Gtags -r <CR>

Then add below code to the .vimrc under the gtags：

     execute "set <M-d>=\ed"
     execute "set <M-s>=\es"
     execute "set <M-r>=\er"
If need to bind new key with Alt, just change the word after "\e".
How to define the above three lines according to [this](https://stackoverflow.com/questions/7501092/can-i-map-alt-key-in-vim).


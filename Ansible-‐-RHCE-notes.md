RHEL 8.4
Ansible 2.9

Set tab to 2 spaces and autoindent(only works in files with markup extension .yml) 

in ~/.vimrc :

set autoindent
tabstop=2

of 

autocmd FileType yaml setlocal ai ts=2 sw=2 et nu cuc

(A)lcoholic (F)ootbal (S)chool centas

autocmd FileType yaml setlocal autoindent tabstop=2 shiftwidth=2 expandtab number cursorcolumn
autocmd FileType yaml colo desert

Wat betekenen de opties(: help modelines)

Check in indentation in VIM:

: set list

List all ansible modules

# ansible-doc -l

RESET root password RHEL8

BRON: https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_basic_system_settings/changing-and-resetting-the-root-password-from-the-command-line_configuring-basic-system-settings

Ansible configuration options

Make ansible use Python 3

ansible.cfg

[defaults]

interpreter_python = auto

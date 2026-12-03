mintx@mintx-MS-7B49:~$ bash
mintx@mintx-MS-7B49:~$ ^[[200~flatpak install flathub io.github.shiftey.Desktop~
flatpak: command not found
mintx@mintx-MS-7B49:~$ wget -qO - https://apt.packages.shiftkey.dev/gpg.key | gpg --dearmor | sudo tee /usr
[sudo] password for mintx: gpg: no valid OpenPGP data found.
           
tee: /usr: Is a directory
mintx@mintx-MS-7B49:~$ sudo sh -c 'echo "deb [arch=amd64 signed-by=/usr/share/keyrings/shiftkey-pack
> sudo apt update && sudo apt install github-desktop

1. Login in root - [How to allow GUI root login on Ubuntu 20.04 Focal Fossa Linux](https://linuxconfig.org/how-to-allow-gui-root-login-on-ubuntu-20-04-focal-fossa-linux)
2. Change `ubuntu` or `pi` user to `rlovelett` - `usermod --login rlovelett --home /home/rlovelett --move-home ubuntu`
3. Change `ubuntu` or `pi` group to `rlovelett` - `groupmod --new-name rlovelett ubuntu`
4. Undo changes from step 1.
5. [Re-disabling your root account](https://help.ubuntu.com/community/RootSudo#Re-disabling_your_root_account)
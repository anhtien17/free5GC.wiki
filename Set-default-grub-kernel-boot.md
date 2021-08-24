The following text shows how to set Default GRUB kernel boot.

1. Get the `$menuentry_id_option` for the `submenu` named "Advanced options for Ubuntu":

```bash
   $ grep submenu /boot/grub/grub.cfg
   submenu 'Advanced options for Ubuntu' $menuentry_id_option 'gnulinux-advanced-43fea22c-500a-4846-ab6d-ecd32e472183' {
```

Copy the following text in the result:
```bash
   $ gnulinux-advanced-43fea22c-500a-4846-ab6d-ecd32e472183
```

2. Get the `$menuentry_id_option` for the `5.4.0-42-generic` kernel boot: 

```bash
   $ grep gnulinux /boot/grub/grub.cfg
   menuentry 'Ubuntu, with Linux 5.4.0-42-generic' --class ubuntu --class gnu-linux --class gnu --class os $menuentry_id_option 'gnulinux-5.4.0-42-generic-advanced-43fea22c-500a-4846-ab6d-ecd32e472183' {
```

Copy the following text in the result:
```bash
   gnulinux-5.4.0-42-generic-advanced-43fea22c-500a-4846-ab6d-ecd32e472183
```

3. Edit `Default Grub`

```bash
   # Make a backup of the file, to our home directory:
   sudo cp /etc/default/grub ~

   # Edit Grub file:
   sudo vi /etc/default/grub
```


The following text shows how to set Default GRUB kernel boot.

1. Get the `$menuentry_id_option` for the `submenu` named "Advanced options for Ubuntu":

```bash
   $ grep submenu /boot/grub/grub.cfg
   submenu 'Advanced options for Ubuntu' $menuentry_id_option 'gnulinux-advanced-43fea22c-500a-4846-ab6d-ecd32e472183' {
```

Copy the following text in the result:
```bash
   gnulinux-advanced-43fea22c-500a-4846-ab6d-ecd32e472183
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

3. Edit `Default GRUB`:

```bash
   # Make a backup of the file, to our home directory:
   sudo cp /etc/default/grub ~

   # Edit GRUB file:
   sudo vi /etc/default/grub
```

* Edit the GRUB file by:
   * Hit `i` to insert text
   * Hit `ESC` to escape the insert mode
   * Hit `:wq` to save and close the file

* Comment the following commands:

```bash
#GRUB_DEFAULT=0
#GRUB_HIDDEN_TIMEOUT=0
```

* Press `i` to insert the copied text in the above:

```bash
GRUB_DEFAULT='gnulinux-advanced-43fea22c-500a-4846-ab6d-ecd32e472183>gnulinux-5.4.0-42-generic-advanced-43fea22c-500a-4846-ab6d-ecd32e472183'
```

Remember that there is `>` between these texts.

Follow [this guide](http://www.humans-enabled.com/2014/08/how-to-set-default-grub-kernel-boot.html) for more detail.

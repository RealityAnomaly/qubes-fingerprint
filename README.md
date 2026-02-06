# Qubes Fingerprint Support

This repository contains a proof of concept for fingerprint authentication support on Qubes OS by proxying DBus into a VM that runs fprintd and the fingerprint sensor drivers. This has the added advantage of isolating proprietary drivers in their own dedicated VM.

## Setup
1. Create a VM named `sys-security` and assign the USB device for your fingerprint reader to it. You can name this VM whatever you want, but you'll need to change the name in the systemd service and other examples.
2. In the template for `sys-security`, run `dnf install fprintd`. You can also install i.e. the tod1 version of libfprint instead if you need it for proprietary drivers.
3. `cd` to `pam` and run `meson build`; then cd to `build` and run `meson compile` to build the patched libfprint pam module. Copy the `src/pam_fprintd.so` file to `/usr/lib64/security` in dom0 via any method you deem fit. You can also copy the source code to dom0 and manually vet it before compiling if you don't trust your build VM.
4. In dom0, run `authselect create-profile qubes --base-on=sssd` to create a new PAM profile. This isn't strictly necessary, but it's good practice to not directly edit the base profiles, and you can easily switch back if you break something.
5. Edit `/etc/authselect/custom/system-auth` and `/etc/authselect/custom/fingerprint-auth`. Find the lines with `pam_fprintd.so` and append the following value immediately at the end of them (after a space): `dbus=unix:path=/run/qubes/fprint-dbus.sock`.
6. Start `sys-security`. Edit `/rw/config/qubes-bind-dirs.d/50_user.conf` and add `binds+=( '/var/lib/fprint' )` to it to ensure fingerprint data persists. Restart `sys-security` to ensure the system creates the new bind dir.
7. Copy `qubes-fingerprint.service` to `/usr/lib/systemd/system` in dom0. Run `systemctl daemon-reload` and then `systemctl enable qubes-fingerprint && systemctl start qubes-fingerprint`.
8. In dom0, run `authselect select qubes with-fingerprint` to activate the new PAM profile.

## Usage
1. In `sys-security`, run `sudo fprintd-enroll user`. Follow the instructions to enroll your fingerprint.
2. You should now be able to authenticate in dom0 at the lock screen or any other prompt using your fingerprint.

## Known issues
It isn't possible to immediately unlock the screen after waking from sleep, because it takes time to reattach devices. This will hopefully be solved by future changes to make the qubes admin stack async (https://github.com/QubesOS/qubes-issues/issues/4719). A workaround is to wait 15-20 seconds after resuming from sleep until you get the fingerprint prompt; you can also just use your password.

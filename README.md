# KernelSU Next Guide Notes

> I run kernelsunext.com, an independent guide about KernelSU Next. I am not a KernelSU Next maintainer and I am not affiliated with the project; the official project and downloads are on GitHub: https://github.com/KernelSU-Next/KernelSU-Next

These are my own companion notes for people deciding whether to modify their phone: what to check first, what to have ready for recovery, and what the trade-offs are. They are not install instructions for any specific device, and they do not replace the official project documentation or guidance for your exact model.

For the longer explanations behind this checklist, see the [full guide at kernelsunext.com](https://kernelsunext.com/).

## Before you change anything

- [ ] **Write down your exact device details.** Record the full model number (including region/carrier variant), the current software build, and the kernel version from Settings. "Same phone name" is not enough — variants of one model can need different files, and a file meant for a similar model or a different build can leave the phone unable to boot.
- [ ] **Check kernel and GKI 2.0 compatibility for your device.** Confirm from the official project information that your kernel version and device are actually supported, including whether your device uses a GKI 2.0 kernel. If support for your exact kernel is unclear, stop there rather than trying the closest-looking download.
- [ ] **Treat SUSFS as a separate compatibility question.** SUSFS features depend on the kernel/build supporting them; they are not something to assume or bolt on afterward. Only consider a build that explicitly states SUSFS support for your device and kernel, and expect to re-check that support after every system or kernel update.
- [ ] **Decide whether the costs are acceptable first.** Unlocking a bootloader and modifying the system can affect your warranty, and banking, payment, and some work or streaming apps may refuse to run or lose features on a modified device. If the phone is your only way to access banking or work accounts, weigh that before you start, not after.

## Get recovery ready while the phone still works

- [ ] **Make a backup — and open it.** Copy photos, documents, and anything else you cannot lose to somewhere off the phone, then actually open a sample of the copied files to confirm the backup is readable. A finished progress bar is not proof. Remember that app data, authenticator seeds, and chat histories often need their own export or transfer step, and a factory reset will erase what is only on the phone.
- [ ] **Download the stock firmware for your exact variant.** Get the official firmware that matches your model variant, region, and current build, and keep it on your computer before modifying anything. Check any published checksum if one is provided. This is what lets you return the phone to a known-good state; hunting for it while the phone will not boot is much harder.
- [ ] **Practice fastboot / download mode.** While everything still works, learn the button combination for your device's fastboot or download mode, enter it once, confirm your computer and cable recognize the phone, and practice leaving it again without changing anything. Charge the phone well before any modification, and use a cable and USB port you trust.
- [ ] **Note your current versions.** Write down the versions of anything you install or change, one change at a time. If something breaks later, knowing exactly what changed last is the difference between undoing one step and starting over.

## After installing: keep privileges small

- [ ] **Use App Profiles with least privilege.** Grant root access per app, only to the apps that genuinely need it, and leave everything else on the default profile with no extra access. Review the list occasionally and remove grants you no longer use — every app with root is an app whose bugs or compromise have root too.
- [ ] **Add modules one at a time.** Install one module, reboot, and use the phone normally for a while before adding the next. If a problem appears, the most recent change is the prime suspect, and you will know which one it was.
- [ ] **Re-check compatibility before every update.** A system update can change the kernel and break compatibility. Before accepting an update, confirm support for the new build and make sure your stock firmware and backup are current.

## If it bootloops

1. **Stop and do not flash random files.** A bootloop is not fixed by trying downloads meant for other models or builds; that usually makes recovery harder. Note exactly what you changed last.
2. **Force a restart** using your device's button combination, and give the phone a few minutes on the first boot before assuming it is stuck.
3. **Get into fastboot / download mode** the way you practiced, and confirm the computer still sees the phone.
4. **Undo the last change if you safely can** — for example, restoring the stock boot image or firmware that matches your exact variant and build, using the copies you prepared earlier. Follow device-specific recovery guidance for your model rather than generic steps from another phone.
5. **Factory reset only as a last resort.** It can clear a software bootloop, but it erases everything on the phone — which is why the opened, off-phone backup matters.
6. **Ask for help with specifics.** If you ask in a device community, include your exact model variant, build, kernel version, what you installed, and what changed last. That information is what makes useful help possible.

## A final sanity check

If any box above is unchecked — unknown compatibility, no verified backup, no matching stock firmware, no practiced way into fastboot/download mode — the safest move is to pause and finish that step first. Modifying a phone is optional; being able to recover it is not.

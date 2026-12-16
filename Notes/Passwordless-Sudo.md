# How to Set Up Passwordless Sudo

```
sudo visudo
```

Look for the line:

```text
%sudo ALL=(ALL:ALL) ALL
```

And add this after it:

```text
birdnet ALL=(ALL) NOPASSWD: ALL
```

You can then run the BirdNET-Pi installer:

```
curl -s https://raw.githubusercontent.com/Nachtzuster/BirdNET-Pi/main/newinstaller.sh | bash
```
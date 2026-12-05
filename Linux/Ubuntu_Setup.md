# Ubuntu Setup Using WSL

## Aim

To install Ubuntu on Windows using Windows Subsystem for Linux (WSL).

## Setup Commands

Open Windows PowerShell as Administrator and check WSL status:

```powershell
wsl --status
```

If WSL is not installed, install it using:

```powershell
wsl --install --web-download
```

Follow the on-screen instructions. Ubuntu will launch and ask you to create a default Unix username and password.

## Username Rules

The Linux username must begin with a lowercase letter or underscore. It can contain lowercase letters, digits, underscores, and hyphens.

For this practical, the Linux username created was:

```text
pallavi
```

When entering a Linux password, the terminal does not display characters or symbols. This is normal. Type the password and press Enter, then type it again when asked.

## Setup Result

The terminal confirmed that WSL and Ubuntu were installed successfully and that the password was updated successfully. The optional platform-metrics question was answered with `n`.

## Open Ubuntu Later

You can open the Ubuntu application from the Windows Start menu. You can also open PowerShell or Windows Terminal and run:

```powershell
wsl
```

After Ubuntu opens, use Linux commands at the Ubuntu prompt.

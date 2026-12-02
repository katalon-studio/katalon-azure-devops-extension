# Test the extension on Azure DevOps Server (Windows VM only)

Use this to test the extension without publishing it to the Marketplace and without an organization admin on dev.azure.com. Everything happens inside a Windows VM.

The versions in the table of step 4 were true on 2026-11-10 (`latest` = 11.7.0, `10-latest` = 10.4.3). Check `releases.json` in `katalon-studio/katalon-studio` for today's values.

## 1. Install Azure DevOps Server

- [ ] Download **Azure DevOps Server Express** (the non-RC one, EXE) from Microsoft.
- [ ] Run it. Click Next. Choose **Basic**.
- [ ] Search page: uncheck **Install and configure Search**.
- [ ] Readiness Checks: port 22 is optional. Ignore it. Click **Configure**.
- [ ] If the end says `Create Database failed` / `TF255271`: Start menu -> **Azure DevOps Server Administration Console** -> **Team Project Collections** -> delete the failed one -> **Create Collection** named `DefaultCollection`.

## 2. Upload the extension

- [ ] Download the `.vsix` from the GitHub CI run (artifact `vsix-prod`) into the VM.
- [ ] Open `http://localhost/DefaultCollection`.
- [ ] Marketplace icon (bag) -> **Browse local extensions** -> **Manage extensions** -> **Upload new extension** -> choose the `.vsix`.
- [ ] Click **Install** and pick the collection.

## 3. Run an agent

Use the **x64** agent. The ARM64 agent fails with `Unsupported architecture: arm64`.

- [ ] Collection settings -> Agent pools -> Default -> **New agent** -> Windows -> download the **x64** zip.
- [ ] PowerShell:
```powershell
mkdir C:\agent; cd C:\agent
Expand-Archive $HOME\Downloads\vsts-agent-win-x64-*.zip -DestinationPath .
.\config.cmd
```
  - Server URL: `http://localhost/DefaultCollection`
  - Auth type: press Enter (Negotiate)
  - Pool: `Default`. Run as a service: `N`.
- [ ] `.\run.cmd`. Leave it open until it says "Listening for Jobs".
- [ ] Start it again later: PowerShell -> `cd C:\agent` -> `.\run.cmd`.

## 4. Run a pipeline

This server has no classic editor. Use YAML, all in the browser.

- [ ] Create a project. **Repos** -> **Initialize** (empty repo, keep the README).
- [ ] **Pipelines -> New pipeline -> Azure Repos Git** -> pick the repo -> **Starter pipeline**.
- [ ] Replace the YAML with:
```yaml
pool:
  name: Default

steps:
  - task: katalonTask@1
    inputs:
      version: 'latest'
      executeArgs: '-version'
```
- [ ] **Save and run**. Read the log.
- [ ] First run: a yellow banner says "This pipeline needs permission to access a resource". Click **View** on its right end, then **Permit**. The job starts after that.
- [ ] To try another version: **Edit** the pipeline, change the `version:` line, run again.

| `version` | Log must show |
| --- | --- |
| `latest` | `Resolved 'latest' to Katalon Studio version 11.7.0.` |
| `10-latest` | resolves to `10.4.3` |
| `11-latest` | resolves to `11.7.0` |
| `10.4.3` | exact version, works as before |

The job may fail at the KRE step because `-version` is not a real run. That is fine. The resolve and download lines are the test.

## 5. Share the server with a teammate on the same LAN

Use this when the VM runs on a Mac with NAT networking (VMware Fusion). A teammate cannot reach the VM's NAT address. Your Mac can. Forward port 80 from the Mac to the VM. The teammate installs nothing.

Do not use ngrok or other HTTP tunnels. They break the Windows (NTLM) login, and Azure DevOps writes `http://` asset links that the browser blocks as mixed content. A plain TCP forward has neither problem.

**In the VM**

- [ ] Get the VM address: `ipconfig` -> IPv4 Address (example `172.16.178.50`).
- [ ] Create a Windows account for the teammate. Do not share your own password:
```powershell
net user teammate "<strong-password>" /add
```
- [ ] Open `http://localhost/DefaultCollection` -> **Project settings** -> **Permissions** -> add `<VMNAME>\teammate` to **Contributors**. Get `<VMNAME>` with `hostname`.

**On the Mac**

- [ ] Find the Mac's office LAN address (the one on the same subnet as the teammate):
```bash
ipconfig getifaddr en0
```
  Do not use the `172.16.x.x` or `192.168.x.x` addresses of the VMware networks. The teammate cannot reach them.
- [ ] Install `socat` once, then forward port 80 to the VM. Port 80 needs `sudo`:
```bash
brew install socat
sudo socat TCP-LISTEN:80,fork,reuseaddr TCP:<vm-ip>:80
```
- [ ] Keep that terminal open. `Ctrl+C` stops the forward. Click **Allow** if macOS asks about incoming connections.
- [ ] Send the teammate `http://<mac-lan-ip>/DefaultCollection/`. They log in as `<VMNAME>\teammate`.

**Why port 80.** Azure DevOps builds page links from the host the browser used and drops the port. A forward on port 8080 loads the login, then shows a blank page, because the stylesheets are requested from port 80.

**Check before you send the link.** From the Mac:
```bash
curl -I http://<mac-lan-ip>/DefaultCollection/
```
Expect `401` with `WWW-Authenticate: NTLM`. This proves the forward reaches IIS.

**When done.** Stop `socat` (`sudo pkill socat`) and disable the account in the VM: `net user teammate /active:no`.

## Problems

| Symptom | Fix |
| --- | --- |
| Teammate sees a blank page after login | The forward is not on port 80. See step 5. |
| Teammate times out | Wrong Mac address (use the office LAN one), different network or VPN, or macOS firewall. Allow incoming connections for `socat`. |
| Login dialog keeps coming back | Use `<VMNAME>\teammate`, not just `teammate`. Check the account exists and has project permissions. |
| `socat: Address already in use` | Another process holds port 80. Run `sudo lsof -nP -iTCP:80 -sTCP:LISTEN` and stop it. |
| `ERR_NGROK_*` or login loop through ngrok | Do not use ngrok for this server. See step 5. |
| `Unsupported architecture: arm64` | Reinstall the x64 agent. |
| `TF255271` at the end of the wizard | See step 1. |
| Upload rejected | Raise the version, or remove the old extension. |
| `katalonTask@1` not found | Extension not installed in this collection. Check the exact name in **Show assistant** (right side of the YAML editor). |
| Job waits, yellow permission banner | Click **View** on the banner, then **Permit**. |
| `all potential agents are running other requests` | Wait a minute and refresh. Else Agent pools -> Default -> **Jobs**: cancel any old run. **Agents** tab: it must be Online. Check the `.\run.cmd` window. |
| Job waits forever | `.\run.cmd` must still be running. Pool must be `Default`. |

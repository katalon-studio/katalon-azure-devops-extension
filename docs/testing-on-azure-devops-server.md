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

For a Mac host with a NAT VM. The teammate installs nothing.

- [ ] VM: `ipconfig` -> note the IPv4 address (`<vm-ip>`).
- [ ] VM: create an account for the teammate and add it in **Project settings** -> **Permissions**:
```powershell
net user teammate "<strong-password>" /add
```
- [ ] Mac: get the office LAN address (`<mac-ip>`):
```bash
ipconfig getifaddr en0
```
- [ ] Mac: forward port 80 to the VM. Keep the terminal open:
```bash
brew install socat
sudo socat TCP-LISTEN:80,fork,reuseaddr TCP:<vm-ip>:80
```
- [ ] Send the teammate `http://<mac-ip>/DefaultCollection/`. Login: `<VMNAME>\teammate` (`hostname` shows `<VMNAME>`).

Use port 80. Azure DevOps drops the port from page links, so another port gives a blank page.

To stop: `Ctrl+C`, then `net user teammate /active:no` in the VM.

## Problems

| Symptom | Fix |
| --- | --- |
| Teammate sees a blank page after login | The forward is not on port 80. |
| Teammate times out | Wrong Mac address, or macOS firewall. Allow `socat`. |
| `Unsupported architecture: arm64` | Reinstall the x64 agent. |
| `TF255271` at the end of the wizard | See step 1. |
| Upload rejected | Raise the version, or remove the old extension. |
| `katalonTask@1` not found | Extension not installed in this collection. Check the exact name in **Show assistant** (right side of the YAML editor). |
| Job waits, yellow permission banner | Click **View** on the banner, then **Permit**. |
| `all potential agents are running other requests` | Wait a minute and refresh. Else Agent pools -> Default -> **Jobs**: cancel any old run. **Agents** tab: it must be Online. Check the `.\run.cmd` window. |
| Job waits forever | `.\run.cmd` must still be running. Pool must be `Default`. |

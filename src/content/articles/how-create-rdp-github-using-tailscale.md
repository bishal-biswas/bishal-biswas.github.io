---
title: How to Create Your Own RDP on GitHub Using Tailscale
slug: how-create-rdp-github-using-tailscale
image: how-create-rdp-github-using-tailscale.webp
author: Bishal Biswas
publishDate: 2026-12-03
isDraft: false
category: Tech Information
tags:
  - Remote Desktop
  - Github Actions
  - Tailscale
---
# How to Create Your Own RDP on GitHub Using Tailscale

Have you ever wanted to access a Windows computer remotely without paying for a dedicated cloud VM?

In this tutorial, we are going to explore how GitHub Actions and Tailscale can work together to create a temporary Windows remote desktop. We will configure a GitHub Actions workflow, connect the Windows runner to a private Tailscale network, and access it using an RDP client.

The interesting part is that we can connect to this temporary Windows machine from both a Windows PC and an Android phone.

I tested this setup myself and ran into a few questions along the way, particularly about connecting from Android, troubleshooting RDP error `0x204`, and shutting down the workflow. I have included those experiences in the FAQ section.

> **Important:** GitHub-hosted runners are designed for automated development workflows, not permanent remote desktop hosting. This setup is temporary and may be unsuitable for some uses under GitHub's policies. Review GitHub's current terms and usage limits before using it. Never store sensitive data on the runner.

## What are we going to build?

Before getting started, let's understand how the setup works.

GitHub Actions provides a temporary Windows runner. We configure that runner to accept Remote Desktop connections and connect it to Tailscale.

Tailscale creates a private network connection between our devices. Once the runner joins this network, we can use its Tailscale IP address to connect through an RDP client.

```mermaid
flowchart TD
    A[Start GitHub Actions workflow] --> B[Temporary Windows runner starts]
    B --> C[Enable RDP and configure account]
    C --> D[Connect runner to Tailscale]
    D --> E[Get runner's Tailscale IP]
    E --> F[Connect from PC or Android]
    F --> G[Finish work and cancel workflow]
    G --> H[Temporary runner is removed]
```

We need two different tools for this setup:

* **Tailscale:** Creates a private network connection between our devices.
* **RDP client:** Allows us to view and control the remote Windows desktop.

Remember that Tailscale is not an RDP client. We need both tools on the device from which we want to connect.

## Requirements

Before we begin, make sure you have the following:

* A GitHub account.
* A GitHub repository where GitHub Actions is available.
* A Tailscale account.
* Tailscale installed on the PC or Android phone you will use.
* An RDP client on the connecting device.
* A Tailscale authentication key.
* A strong password for the temporary Windows account.

GitHub-hosted runners are temporary virtual machines. The workflow in this tutorial uses the `windows-2025` runner image. GitHub also provides other supported runner images, depending on availability and account eligibility.

## Step 1: Create a Tailscale authentication key

First, we need to connect our GitHub Actions runner to Tailscale.

Open the [Tailscale Admin Console](https://login.tailscale.com/admin) and create an authentication key.

For this setup, use a dedicated tag such as `tag:ci`. Configure the tag in your Tailscale access policy and use an ephemeral key where appropriate.

The authentication key allows the GitHub Actions runner to join your Tailscale network.

Keep this key private. Do not paste it directly into your workflow file or print it in GitHub Actions logs.

Official guide: [Tailscale GitHub Action](https://tailscale.com/docs/integrations/github/github-action)

## Step 2: Add GitHub repository secrets

Next, we need to store our credentials securely in GitHub.

Open your GitHub repository and navigate to:

**Settings → Secrets and variables → Actions → New repository secret**

Create the following two secrets:

| Secret name         | Value                                               |
| ------------------- | --------------------------------------------------- |
| `TAILSCALE_AUTHKEY` | Your Tailscale authentication key                   |
| `RDP_PASSWORD`      | A strong password for the temporary Windows account |

We will reference these secrets from the workflow instead of writing credentials directly into the YAML file.

Use a unique password for this temporary session. Avoid reusing passwords from your other accounts.

## Step 3: Create the GitHub Actions workflow

Now comes the interesting part. We are going to create a workflow that performs the following tasks:

1. Starts a Windows runner.
2. Enables Remote Desktop.
3. Creates a local Windows account.
4. Connects the runner to Tailscale.
5. Displays the runner's Tailscale IP address.
6. Keeps the workflow running until we cancel it or it reaches its time limit.

Inside your repository, create this file:

```text
.github/workflows/temporary-rdp.yml
```

Add the following configuration:

```yaml
name: Temporary Windows RDP

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  rdp:
    runs-on: windows-2025
    timeout-minutes: 350

    steps:
      - name: Enable RDP and create a local user
        shell: pwsh
        env:
          RDP_PASSWORD: ${{ secrets.RDP_PASSWORD }}
        run: |
          $password = ConvertTo-SecureString $env:RDP_PASSWORD -AsPlainText -Force

          New-LocalUser `
            -Name "rdpuser" `
            -Password $password `
            -FullName "Temporary RDP User" `
            -PasswordNeverExpires

          Add-LocalGroupMember `
            -Group "Remote Desktop Users" `
            -Member "rdpuser"

          Set-ItemProperty `
            -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" `
            -Name "fDenyTSConnections" `
            -Value 0

          Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
          Set-Service -Name TermService -StartupType Automatic
          Start-Service -Name TermService

      - name: Connect runner to Tailscale
        uses: tailscale/github-action@v4
        with:
          authkey: ${{ secrets.TAILSCALE_AUTHKEY }}
          tags: tag:ci

      - name: Show Tailscale IP
        shell: pwsh
        run: |
          tailscale ip -4

      - name: Keep the temporary session running
        shell: pwsh
        run: |
          while ($true) {
            Start-Sleep -Seconds 60
          }
```

This is an example workflow for a temporary session. It is not a permanent Windows hosting solution.

The workflow uses `workflow_dispatch`, which means we can start it manually from the GitHub Actions interface.

The `timeout-minutes` value is set to 350 minutes. GitHub-hosted jobs have a documented maximum duration of six hours, but the job may end earlier if it fails or is canceled.

## Step 4: Start the workflow

Once the workflow file has been committed to the repository, open the **Actions** tab.

Follow these steps:

1. Select **Temporary Windows RDP**.
2. Click **Run workflow**.
3. Select the branch containing the workflow.
4. Click **Run workflow** again.
5. Wait for the Windows runner to start and the Tailscale connection step to complete.

After the Tailscale step finishes, open the **Show Tailscale IP** section in the workflow logs.

You should see an IP address similar to:

```text
100.x.x.x
```

This is the private Tailscale IP address assigned to the temporary Windows runner.

Copy this address because we will need it when connecting through Remote Desktop.

**Remember:** Every new workflow run creates a new temporary runner. The Tailscale IP can change, so always use the IP from the currently running workflow.

## Step 5: Connect from a Windows PC

Let's first connect using another Windows computer.

Before opening Remote Desktop, make sure Tailscale is installed and connected on your PC. It must be signed in to the same Tailscale network as the GitHub runner.

Windows already includes a Remote Desktop Connection client, so we don't need to install another application.

Follow these steps:

1. Press `Win + R` on your keyboard.
2. Type `mstsc` and press Enter.
3. Enter the Tailscale IP address copied from GitHub Actions.
4. Click **Connect**.
5. Enter the username `rdpuser`.
6. Enter the password stored in your `RDP_PASSWORD` GitHub secret.

If everything is configured correctly, we should be able to access the temporary Windows desktop.

![Windows PC connecting to a temporary GitHub Actions Windows runner through Tailscale](windows-rdp-connection.png "Windows PC connecting to a temporary GitHub Actions Windows runner through Tailscale")

## Step 6: Connect from an Android phone

One of the things I wanted to test was whether I could access the same Windows runner from my Android phone.

The answer is yes!

However, there is one important detail: installing Tailscale on your desktop does not automatically connect your Android phone to the same private network.

We need to install two separate applications on Android.

**1. Install Tailscale**

Download [Tailscale for Android](https://play.google.com/store/apps/details?id=com.tailscale.ipn).

Open the application and sign in using the same Tailscale account or tailnet used by the GitHub Actions runner.

Turn on the Tailscale connection.

**2. Install an RDP client**

Next, install [Windows App](https://play.google.com/store/apps/details?id=com.microsoft.rdc.androidx) from Google Play, if it is available for your device.

This application allows us to connect to a remote Windows PC.

**3. Add a PC connection**

Open Windows App and add a new PC connection.

Enter the following details:

| Field    | Value                              |
| -------- | ---------------------------------- |
| PC Name  | Current GitHub runner Tailscale IP |
| Username | `rdpuser`                          |
| Password | Your `RDP_PASSWORD` secret         |

Save the connection and tap it to connect.

<figure>
  <img src="images/android-rdp-connection.svg" alt="Android phone connecting to a Windows remote desktop using Tailscale and an RDP client" />
  <figcaption>Android needs Tailscale for networking and an RDP client for remote desktop access.</figcaption>
</figure>

That's it! We can now access the temporary Windows desktop from Android.

One thing worth remembering is that Tailscale and Windows App perform different jobs. Tailscale creates the private network connection, while Windows App handles the remote desktop session.

## Step 7: How to close the workflow

Once we finish our work, we should stop the GitHub Actions workflow.

To do that:

1. Open your GitHub repository.
2. Navigate to the **Actions** tab.
3. Open the currently running workflow.
4. Click **Cancel workflow**.
5. Confirm the cancellation if prompted.

When the workflow is canceled, GitHub stops the job and terminates the temporary runner.

Our RDP connection will immediately stop working because the Windows machine is no longer running.

**Important:** Save your files before canceling the workflow. The temporary runner's local files, installed applications, and settings will not be available in the next run unless you have saved or exported them elsewhere.

## Troubleshooting: RDP error 0x204

During my Android connection test, I encountered an error:

```text
Unable to connect
Error Code: 0x204
```

Initially, I wasn't sure what was wrong.

After reviewing how the connection works, I realized that there are several things we need to check before assuming the username or password is incorrect.

Here is the checklist I would follow:

**1. Check the workflow status**

Open GitHub Actions and confirm that the workflow is still running.

If the workflow is completed, failed, or canceled, the temporary Windows runner is no longer available.

**2. Check Tailscale on the connecting device**

If connecting from Android, open the Tailscale app and make sure the connection is active.

If connecting from Windows, check the Tailscale desktop application.

Both devices must be connected to the same tailnet.

**3. Verify the IP address**

Make sure you are using the Tailscale IP from the current workflow run.

An IP address copied from an earlier run may no longer work.

**4. Check the RDP service and firewall**

If the workflow is still running and Tailscale is connected, the next step is to inspect the Windows Remote Desktop service and firewall rules.

The RDP service must be running, TCP port `3389` must be listening, and the firewall must permit the connection.

Error `0x204` does not identify one specific cause. These checks help narrow down whether the problem is related to the network, firewall, or RDP service.

## Frequently asked questions

### 1. Can I start the workflow on my desktop and connect from Android?

Yes. We can start the GitHub Actions workflow from a desktop browser and connect from Android afterward.

The important requirement is that Tailscale must also be connected on Android.

The desktop used to start the workflow does not have to remain connected as the RDP client.

### 2. Does Tailscale need to be running on both devices?

Yes. Tailscale needs to be connected on the temporary Windows runner and the device we are using to access it.

For example, if we connect from Android, both the GitHub runner and Android phone must be connected to the same tailnet.

### 3. Do I need to install Tailscale inside Windows App?

No. Tailscale runs separately on Android.

Windows App is only the RDP client. We use Tailscale to establish the private network connection and Windows App to control the remote desktop.

### 4. Can I connect from a Windows PC?

Yes. Windows includes the Remote Desktop Connection client.

We can open it by pressing `Win + R`, typing `mstsc`, and entering the temporary runner's Tailscale IP address.

### 5. What happens when I click Cancel workflow?

GitHub stops the running job and terminates the temporary Windows runner.

The RDP session ends, and the runner is no longer accessible through Tailscale.

We can start another workflow whenever we need a new session.

### 6. Will my files and installed applications remain after the workflow ends?

No. GitHub-hosted runners are temporary.

Files, applications, browser profiles, and settings on the runner should be treated as temporary. A new workflow run creates a fresh machine.

Save important files to a suitable external location before ending the session.

### 7. Can I use Windows 10 instead of Windows 11?

We can only select the Windows images GitHub currently provides.

The workflow cannot select an arbitrary Windows version. GitHub's hosted runner labels include supported Windows Server images and Windows 11 ARM images, but not a general Windows 10 desktop image.

### 8. Can I use Windows 7, Windows 8, or Windows XP?

Not as a standard GitHub-hosted runner image.

Running those versions would require a separate machine or virtual machine. They are also not recommended for internet-connected remote desktop use because they no longer receive normal security updates.

### 9. Is this a permanent cloud PC?

No. This setup creates a temporary Windows runner for a limited session.

If we need a remote computer that stays available, a dedicated Windows PC or cloud VM is a better option.

### 10. Can I use this setup for gaming?

This setup is not intended for gaming.

GitHub-hosted runners are temporary environments and are not designed to provide a reliable, low-latency gaming experience. For gaming, we would need a suitable GPU-enabled machine and a remote streaming solution designed for that purpose.

## Final thoughts

Setting up a temporary Windows RDP using GitHub Actions and Tailscale is an interesting way to understand remote desktop connections, private networking, and cloud-based virtual machines.

We use GitHub Actions to start the Windows environment, Tailscale to connect it securely to our private network, and an RDP client to access the desktop from a PC or Android phone.

I also learned an important lesson while testing this setup: connecting Tailscale on a desktop does not automatically connect other devices. Each device that needs access must join the same tailnet.

However, we should remember that this is a temporary environment, not a replacement for a dedicated cloud PC. For regular remote work, a persistent Windows machine is a much better solution.

## Official references

* [GitHub-hosted runners](https://docs.github.com/en/actions/concepts/runners/github-hosted-runners)
* [GitHub Actions usage limits](https://docs.github.com/en/actions/reference/limits)
* [Tailscale GitHub Action](https://tailscale.com/docs/integrations/github/github-action)
* [Tailscale: Access remote desktops using Windows RDP](https://tailscale.com/docs/solutions/access-remote-desktops-using-windows-rdp)
* [Microsoft: Connect to a remote PC with Windows App](https://learn.microsoft.com/en-us/windows-app/get-started-connect-devices-desktops-apps)

---
description: Submit your Snap for allowlisting on the MetaMask extension.
sidebar_position: 9
---

# Get allowlisted

:::caution
As of November 30th, MetaMask is pausing submissions of new Snaps from third-party developers.
You can still install Snaps that are already available and keep using the ones you’ve already installed.
We’ll share any updates in the [Snaps docs](https://docs.metamask.com/snaps/how-to/get-allowlisted).
You may ask questions on the [Builder Hub](https://builder.metamask.com).
:::

Once you have built your Snap, tested it, and published it to npm, you can make it available to MetaMask users.

If your Snap only uses [open permissions](#open-permissions), anyone can install it on the MetaMask extension.
However, third-party Snaps that use
[protected permissions](#open-permissions)
must be put on an allowlist before users can install them.
This means that at this time, for Snaps that use protected permissions, only those that are reviewed by MetaMask can be installed.
In the future, this system will be opened up.

:::caution Important
By including a Snap on the allowlist, Consensys is not endorsing, recommending, or guaranteeing the
safety of a Snap for your use or use for any reason.
Always do your own research before installing a Snap.
:::

## Prerequisites

- Ensure that your Snap:
  - Has publicly available source code.
    You don't need to publish your code with an open source license, but users should be able to read
    the source code of the Snap package.
  - Is [published](publish-a-snap.md) to npm.
  - Does not impair MetaMask's compliance with laws or regulations.

- Remove any `console` logs, "to-do" comments, and unused permissions or methods.

- Scan your Snap for security vulnerabilities using [Snapper](https://github.com/sayfer-io/Snapper) and
  resolve any reported issues.

- If your Snap uses any of the following API methods related to key management, you must provide
  evidence of a third-party audit from an approved auditor:
  - [`snap_getBip32Entropy`](../reference/snaps-api/snap_getbip32entropy.mdx)
  - [`snap_getBip32PublicKey`](../reference/snaps-api/snap_getbip32publickey.mdx)
  - [`snap_getBip44Entropy`](../reference/snaps-api/snap_getbip44entropy.mdx)
  - [`snap_getEntropy`](../reference/snaps-api/snap_getentropy.mdx)
  - [`snap_manageAccounts`](../reference/snaps-api/snap_manageaccounts.mdx)

  The audit must cover the Snap source code that is to run within the Snaps system, and any modules
  used for key management.
  You must provide the commit that was audited and the commit that has any fixes documented in the
  audit report.

  :::info
  A list of approved third-party auditors and details about the audit process are available on the
  [MetaMask Snaps Wiki](https://github.com/MetaMask/snaps/wiki/Audits).
  :::

## Steps

### 1. Submit your Snap

Fill out the [MetaMask Snaps Directory Information form](https://go.metamask.io/snaps-directory-request).
The form requests information about your Snap, including the following:

- **Snap name** - The name of your Snap.
  This must match the `proposedName` field in the Snap [manifest file](../learn/about-snaps/files.md#manifest-file).
  You cannot use these words in the name: "MetaMask," "Snap," "Meta," or "Mask."

- **Snap builder name and URL** - The company, project, or personal site for your brand, where users
  can learn more about you.

- **Snap website URL** - A website where users can interact with your Snap.
  If your Snap does not require a website to be used, you can leave this blank.
  If your Snap works with multiple websites, you can include the URLs of additional websites in the
  **long description**, but this URL should be an official website designed to interact with your Snap.

- **Snap short description** - A one or two sentence description of your Snap.
  Try not to say "is a MetaMask Snap." Users already know this!

- **Snap long description** - A description of your Snap's features and how to use them.
  You can use line breaks, lists, and URLs.
  You cannot use HTML.
  If applicable, describe quick steps to onboard and use the Snap.

- **GitHub repository and npm package URLs** - The public GitHub repo that hosts your Snap's
  source code, and the npm package of your [published Snap](../how-to/publish-a-snap.md).
  If your Snap's source code is hosted on a different site, such as GitLab, you can link to that instead.

- **Snap version number to be allowlisted** - The Snap version number as specified in `package.json`
  and `snap.manifest.json`.
  Make sure that the version numbers match and that the Snap has been built with the correct `shasum`.

- **Snap auditor and audit report** - A PDF or URL of the [required audit report](#prerequisites),
  if your Snap uses one or more of the key management API methods.
  If your Snap doesn't require an audit, leave this field blank.

  :::note
  The audit report will be made public.
  You can ask your auditor to publish the report on their website and provide the link to us.
  :::

- **Customer support details** -
  [Customer support information](https://github.com/MetaMask/snaps/wiki/User-Support-Information)
  to ensure a smooth user experience for your Snap.
  This allows MetaMask to escalate any issues that a user might encounter with your Snap.
  The escalation contact will be kept confidential within MetaMask, and the rest of the information
  will be public.
  You must provide an escalation contact and at least one other customer support item.

- **Images** - Screenshots or promotional images to help users get an idea of what your Snap can do.
  Here's your opportunity to provide compelling previews of your Snap!

- **Demo video** - A video walking through how to use your Snap.
  This will help MetaMask review your Snap, and might also be used by the MetaMask marketing team.

### 2. Allowlist review

Your Snap will be reviewed by the MetaMask Snaps team to ensure it is functional and well-designed.
If the Snap requires an audit, the team will review the audit report to ensure that all
vulnerabilities with medium or higher risk have been addressed.
All Snaps require at least two approvals to be allowlisted.

### 3. Directory listing

Once your Snap is on the allowlist, it will appear in the [MetaMask Snaps Directory](https://snaps.metamask.io).
You can direct users to the directory to find and install your Snap.

### 4. Distribute your Snap

You can deploy a companion dapp where users can learn about your Snap and install it, or you can
integrate your Snap with your existing dapp.

If your Snap is designed to communicate with dapps, you can encourage other dapp developers to
[connect to your Snap](connect-to-a-snap.md).

:::note
While testing your Snap, you might have designed your dapp to require MetaMask Flask.
Once your Snap is allowlisted, you should update your dapp to support any flavor of MetaMask,
and show the orange MetaMask logo instead of the purple Flask logo.
:::

### 5. Update your Snap

The allowlist uses strict versioning for all Snaps.
After publishing a new version of your Snap to npm, you must re-submit it for allowlisting by
filling out the
[MetaMask Snaps Directory Information Update form](https://go.metamask.io/snaps-directory-update-request).
Users will not be able to install a new version until it is allowlisted.

You can also update any information about your Snap using the form.
For fields that you don't need to update, you can leave them blank or enter "N/A."
When providing the new version to be allowlisted, you should also note whether previous versions of
your Snap should be removed from the allowlist (that is, replaced with the new version).

## Open permissions

The following is a list of permissions that do not require allowlisting:

- [`endowment:cronjob`](../reference/permissions.md#endowmentcronjob)
- [`endowment:ethereum-provider`](../reference/permissions.md#endowmentethereum-provider)
- [`endowment:lifecycle-hooks`](../reference/permissions.md#endowmentlifecycle-hooks)
- [`endowment:page-home`](../reference/permissions.md#endowmentpage-home)
- [`endowment:signature-insight`](../reference/permissions.md#endowmentsignature-insight)
- [`endowment:transaction-insight`](../reference/permissions.md#endowmenttransaction-insight)
- [`snap_dialog`](../reference/snaps-api/snap_dialog.mdx)
- [`snap_getPreferences`](../reference/snaps-api/snap_getpreferences.mdx)
- [`snap_manageState`](../reference/snaps-api/snap_managestate.mdx)
- [`snap_notify`](../reference/snaps-api/snap_notify.mdx)

If your Snap only uses permissions from this list,
it can be installed in the MetaMask extension without inclusion on the allowlist.

Any permissions not on this list are _protected permissions_ and require allowlisting.

# Workflow Diagram

The following diagram explains the process flow for storing a recovery key and
enabling encryption.

<img src='https://raw.githubusercontent.com/google/cauliflowervest/master/res/initial_encryption_process.png' />

# Client Workflow Screenshots

Users are prompted to enter a Google Account password, for authentication with
Google App Engine, and a local account, used to enable FileVault 2.

<img src='https://raw.githubusercontent.com/google/cauliflowervest/master/res/client_encryption_enabled.png' />

Once "Encrypt" is clicked, FileVault 2 will be enabled.  And encryption will
begin after a reboot.

<img src='https://raw.githubusercontent.com/google/cauliflowervest/master/res/client_applying_encryption.png' />

If executed after the reboot, encrypted volumes detected and the user is
presented with options such as Verify Escrow, Revert Volume, etc.

<img src='https://raw.githubusercontent.com/google/cauliflowervest/master/res/client_post_encryption_options.png' />

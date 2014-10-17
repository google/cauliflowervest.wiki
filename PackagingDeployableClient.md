# Packaging a Deployable Client

  1. Ensure your admin machine is setup and configured per the [AdminSetup documentation](wiki/AdminSetup).
  1. Ensure that your App Engine subdomain/domain are configured per [Configuration documentation](wiki/Configuration).
  1. Ensure that your tests pass! See the [Testing](wiki/Testing) document.
  1. Execute ` make dmg ` to create a DMG to deploy to your fleet.
  1. Deploy the new dmg in the ` dist/ ` directory to your machines by your usual methods.

# DMG

The receipt for the install package is named ` com.google.code.cauliflowervest `.

# Troubleshooting

## make: command not found

If ` make dmg ` outputs ` -bash: make: command not found `, you likely have not installed XCode.  See the  [AdminSetup documentation](wiki/AdminSetup).

# Automatic Client Execution

To enforce encryption compliance on your Mac workstations you will likely want to execute Cauliflower Vest as part of the user's login steps, perhaps by using a login hook. For more information, see our [LoginHook](wiki/LoginHook) wiki.
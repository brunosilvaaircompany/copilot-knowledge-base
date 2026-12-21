# Connecting Copilot cloud sandboxes to your private network

## About connecting to a private network

Cloud sandboxes run on GitHub-hosted infrastructure, so by default Copilot can't reach resources on your private network. If you use Tailscale, you can connect cloud sandbox sessions to your tailnet. Each session joins your tailnet as a device, and your Tailscale grants control which resources it can reach.

To connect sessions, you add a Tailscale auth key as an Agents secret. The sandbox uses the key to join your tailnet. The key isn't exposed to Copilot or to the commands it runs.

## Limitations

* Only sessions that run in a cloud sandbox can connect. Sessions that run on GitHub Actions don't connect to your tailnet.
* Tailscale is the only supported private network provider.
* Anyone who can start a Copilot session in a repository with access to the secret can use the connection. Allow sessions to reach only the resources that Copilot needs.

## Defining what sessions can access

Use a tag to identify Copilot sessions in your tailnet, then write grants for that tag.

1. In your tailnet policy file, define a tag for Copilot sessions in `tagOwners`, and add grants that allow the tag to reach only the resources Copilot needs. For example, this policy lets sessions reach devices tagged `tag:package-registry` on port 443:

   ```json
   {
     "tagOwners": {
       "tag:copilot": ["autogroup:admin"],
       "tag:package-registry": ["autogroup:admin"]
     },
     "grants": [
       {
         "src": ["tag:copilot"],
         "dst": ["tag:package-registry"],
         "ip": ["tcp:443"]
       }
     ]
   }
   ```

   For more information, see [Grants](https://tailscale.com/kb/1324/grants) in the Tailscale documentation.

1. Check your policy for broader rules that also apply to sessions. If your policy still allows all traffic, for example with the default rule from `*` to `*`, sessions can reach every device in your tailnet.

## Creating an auth key

1. In the Tailscale admin console, generate an auth key with these settings. For more information, see [Auth keys](https://tailscale.com/kb/1085/auth-keys) in the Tailscale documentation.

   * **Reusable**: Each session joins your tailnet as a new device, so the key must work more than once.
   * **Ephemeral**: Tailscale removes each session's device after it goes offline.
   * **Tags**: Select the tag that you defined, such as `tag:copilot`, so that your grants apply to sessions.
   * **Pre-approved**: Select this setting if your tailnet requires device approval.

1. Copy the key. Auth keys expire after at most 90 days, so generate a new key and update the secret before the key expires.

## Adding the auth key to your repository or organization

Add an Agents secret named `COPILOT_TAILSCALE_AUTH_KEY`, with the auth key as its value.

* To connect sessions in one repository, add a repository secret.
* To connect sessions in several repositories, add an organization secret, then choose which repositories can access it.

For the steps, see [Configure Secrets And Variables](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/configure-secrets-and-variables).

## Allowing private hostnames through the firewall

If the firewall for Copilot cloud agent is enabled, which is the default, Copilot can only resolve domain names that are on the allowlist. Add the domain names of your private resources to the custom allowlist, such as your tailnet's MagicDNS domain. You can find your tailnet DNS name on the DNS page of the Tailscale admin console. See [Customize The Firewall](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-firewall).

## Checking the connection

1. Start a new cloud sandbox session in a repository that has access to the secret.
1. Ask Copilot to use a private resource. For example:

   ```text copy
   Install the project's dependencies from our internal package registry.
   ```

If the sandbox can't join your tailnet, the session still starts, but Copilot can't reach your private resources. Check that the auth key is reusable and hasn't expired, and that your grants allow the session's tag to reach the resource.

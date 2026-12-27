# Upgrading `terraform-hetzner-firewall`

This module requires Terraform or OpenTofu `>= 1.7` and `hetznercloud/hcloud ~> 1.70`.

## Before you upgrade

1. Back up the state of the root configuration that calls the module.
2. Commit its `.terraform.lock.hcl`. A child module's lock file does not constrain the root.
3. Change the module version in the root configuration.
4. Run `terraform init -upgrade` or `tofu init -upgrade`.
5. Run `terraform plan` or `tofu plan`. Review the plan and the lock file changes before applying anything.

Check property names against the [documented inputs](../README.md#inputs). Terraform can silently discard
unknown properties when converting a value to an object.

Keep the firewall name and the keys in `rules` and `apply` stable. Check who owns the current attachments.

The upgrade and import steps have not been tested in a live Hetzner project.

## From v2.0 to v2.1

Inline `apply` targets keep their behavior. If you switch to the optional separate attachment,
[import the complete target set](#taking-over-existing-resources) before applying.

## From v1 to v2

| v1                            | v2                                                                                              |
| ----------------------------- | ----------------------------------------------------------------------------------------------- |
| Engine `>= 1.0`               | `>= 1.7`                                                                                        |
| `hetznercloud/hcloud ~> 1.49` | `hetznercloud/hcloud ~> 1.70`                                                                   |
| Required `labels`             | Optional, defaults to `{}`. Keep existing labels to preserve them.                              |
| Untyped `rules`               | Use a map of rule objects. Descriptions are optional.                                           |
| Untyped `apply`               | Use a map of targets. Set either a numeric `server_id` or a string `label_selector` per target. |

Convert any lists to maps with named entries. Use `direction = "in"` with only `source_ips`, or
`direction = "out"` with only `destination_ips`. Supply at least one valid IPv4 or IPv6 CIDR.
Set a nonempty `port` for `tcp` and `udp`. Omit it for `icmp`, `gre` and `esp`.
A selector target can look like `{ label_selector = "environment=prod" }`.

Rules and inline targets remain nested in `hcloud_firewall.current`. No state move is needed.
Check that the plan keeps the same effective rules and targets. Stop if it replaces the firewall,
detaches servers or drops administrative access.

## Taking over existing resources

Rehearse the switch in a disposable project. A nested target has no resource address for a `moved` block.

1. Record the firewall ID and all server IDs and label selectors. Coordinate with anyone managing
   `firewall_ids` on servers. Only one resource can own the attachment set.
2. Set `apply = {}` and supply the complete `server_ids` and `label_selectors` sets.
   Include at least one target. Use `attach = true` if IDs are unknown until apply.
3. Import the attachment using the firewall ID. Replace `firewall` with the actual module call name.

   ```sh
   terraform import 'module.firewall.hcloud_firewall_attachment.current[0]' '<firewall_id>'
   ```

4. Review the plan before applying. The firewall keeps its address. Stop if any target would be detached.

# `terraform-hetzner-firewall` Architecture

One call manages one firewall. The keys in the rule and inline target maps organize nested blocks.
They do not give each rule or target a separate Terraform address.

## Coverage

This section describes what the module owns, and the [generated schema report](SCHEMA.md) lists the provider fields.

### Managed resources

| Resource                     | Where | Purpose                                                        |
| ---------------------------- | ----- | -------------------------------------------------------------- |
| `hcloud_firewall`            | Root  | Define the firewall, its traffic rules and any inline targets. |
| `hcloud_firewall_attachment` | Root  | Optionally manage the entire target set separately.            |

### Left out

- The module cannot split attachments across multiple resources. The separate attachment owns all server IDs and label selectors for the firewall.
- A separate attachment cannot guarantee protection on first boot because it takes effect after server creation.

## Attachment ownership

Use either inline targets or the separate attachment. The module rejects enabling both.
A server's `firewall_ids` can also manage the association, so coordinate with the server owner before moving it.

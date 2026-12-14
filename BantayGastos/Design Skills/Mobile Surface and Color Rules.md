# Mobile Surface and Color Rules

Adapted from the GeoFlora `better-ui` and `better-colors` skills.

## Semantic palette

| Token | Role | Starting value |
| --- | --- | --- |
| `surface.page` | Main app background | `#F7F9F8` |
| `surface.panel` | Grouped content | `#FFFFFF` |
| `brand.accent` | Primary action and active scan control | `#00695C` |
| `brand.accent-container` | Soft selected and supporting surfaces | `#B2DFDB` |
| `text.primary` | Main content | `#263238` |
| `text.secondary` | Metadata and helper text | `#607D7B` |
| `status.verified` | Verified status | `#2E7D32` |
| `status.flagged` | Possible issue status | `#EF8C00` |
| `status.rejected` | Destructive or rejected status | `#C62828` |
| `status.info` | Sync and informational state | `#1565C0` |

## Rules

- Give each semantic token one job.
- Use one filled accent action per view unless color represents a separate status or category.
- Pair every status color with a label or icon.
- Use warm-white page space and white panels to create hierarchy.
- Keep shadows soft and use borders for structure and selected states.
- Use concentric radii for nested surfaces. The outer radius should account for inset padding.
- Use image outlines for receipt thumbnails so edges remain clear on light surfaces.
- Test every color against the surface where it is actually rendered.

## Surface scale

- 8 dp for small controls and status pills.
- 12–16 dp for fields, list rows, and panels.
- 20–24 dp for major cards and scan-result containers.
- 999 dp for pills and circular controls.

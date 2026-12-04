# Prototype Scope and Roadmap

## Implemented in the current browser demo

| Area | Current behavior |
|---|---|
| Registration | Creates an in-memory child record from the form |
| Photo selection | Reads selected image files for an in-page preview |
| Wristband | Displays a generated child ID and QR-style SVG graphic |
| QR scan | Simulates a scan by creating an in-page notification |
| Guides | Displays parent/child and staff instructions |
| Safe Points | Displays illustrative Safe Point cards/signage |
| Staff reporting | Creates an in-page report notification |
| Case resolution | Allows a notification to be marked resolved |

## Simulated or not yet implemented

- A real, scannable QR code containing a safe reference to a child record
- Persistent storage or a database
- Backend services or APIs
- Authentication and staff roles/permissions
- Notifications across multiple devices
- Live indoor positioning or verified location tracking
- Integration with airport security, operations, or emergency systems
- Production-grade privacy, security, audit, and retention controls

## Suggested development roadmap

These are future possibilities, not features currently delivered.

1. **Requirements and safety review**: map stakeholders, define incident states, and review privacy, safeguarding, and operational requirements with qualified airport stakeholders.
2. **Backend foundation**: define a data model and API for child registration, incident reports, staff accounts, and case status.
3. **Secure identity and access**: implement authentication, role-based permissions, audit logs, and data minimization.
4. **Real QR workflow**: generate standards-compliant QR codes that reference protected records without exposing sensitive data in the code itself.
5. **Multi-user coordination**: implement server-side incident updates and notifications for authorized staff.
6. **Testing and validation**: test usability, accessibility, failure cases, privacy, and operational readiness with stakeholders.

## Safety note

Use fictional data only in this prototype. A real child-safety service would handle highly sensitive information and must not be deployed without professional security, privacy, legal, and operational review.

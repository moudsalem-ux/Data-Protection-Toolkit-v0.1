# Fictional case: browser-based data-rights request generator
The user enters contact details locally; the intended design generates a letter without sending input to a backend. This is a hypothetical assessment inspired by the type of service Bayanaty provides, not a verified audit of Bayanaty.

| Risk | Proposed safeguard | Evidence required |
|---|---|---|
| Analytics capture form values | No form tracking; restrict scripts | Browser network inspection |
| Local persistence on shared devices | No default persistence; clear inputs | Storage and refresh tests |
| Incorrect request or recipient | User review before export | Content/UX tests |
| Third-party scripts access inputs | Restrictive CSP and dependency review | Source audit and CSP tests |

Review remains pending until verified. A site can still process IP addresses or infrastructure logs even when form inputs are never transmitted. Do not claim zero collection without reviewing the entire service.

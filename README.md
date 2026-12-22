# SUNRA — Company Operating System

SUNRA is the connected operating system for the entire company, from the CEO to department managers, employees, and dealers.

It includes:
- CEO company-wide overview, approvals, and management reporting
- Production planning and factory execution
- Sales and dealer ordering / preorders
- Inventory and procurement (one department within the system)
- Finance and budget controls
- Human resources, staffing, and holiday planning
- Quality control
- Dispatch and finished-goods availability
- Employee roles, permissions, tasks, and interdepartmental workflows

The GitHub Pages prototype is published from `docs/`.

## Current prototype status

The website demonstrates the company-wide navigation, department workspaces, role previews, and sample cross-department scenario. It is not yet a live multi-user application: secure authentication, role enforcement, and shared database writes still require backend integration.

## Hosting

- GitHub Pages for the static prototype
- Neon PostgreSQL is the planned shared database
- Backend and authentication must be connected before real employee or dealer data is used

The standalone inventory-only demo has been removed. Inventory remains a department in the complete SUNRA operating system.

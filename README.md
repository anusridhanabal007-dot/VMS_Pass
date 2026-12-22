# VisitorPro

VisitorPro provides separate Administrator, Employee, and Visitor accounts with role-specific screens.

## Run in VS Code

1. Open this folder in VS Code.
2. Open `index.html` in a browser, or use the Live Server extension.
3. Sign in with one of these accounts:

| Role | Username | Password |
|---|---|---|
| Administrator | `admin` | `admin123` |
| Employee | `employee` | `employee123` |
| Visitor | `visitor` | `visitor123` |

Administrators can manage all screens, employees can review visitor requests, and visitors can submit registration requests. Records are stored in the current browser using local storage. This is a local single-browser app, so role checks are for the user interface and are not suitable for protecting real personal data.

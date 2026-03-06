This deliverable implements the core web flow for the casino app with clean-layered structure and session-based gameplay access.

## Implemented Features
- Home page with navigation to authentication and roulette.
- User registration (register) creating a player profile.
- User login/logout with persistent session handling.
- Session-aware roulette access (player identity is taken from session, no manual user ID input).
- Roulette play flow:
- - receives bet input,
- - applies roulette rules,
- - stores bet result,
- - returns outcome to UI.
- Player balance update fix so balance changes after each bet result.
- Global navigation bar added across pages for easier movement.
- CSS refactor:
- - moved large inline styles out of templates,
- - centralized styling in [site.css](vscode-file://vscode-

## Architecture/Code Quality Work

- Reduced fat views by moving validation/business logic out of views.
- Introduced/used forms for input validation (interface/forms.py).
- Kept business orchestration in application services.
- Kept data access in repositories.
- Preserved domain separation (domain, application, infrastructure, interface).
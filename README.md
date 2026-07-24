# Frontend Angular 19 — ProjetGoin (partie 2)

Frontend Angular qui se connecte au backend Laravel 12 (auth Sanctum par cookie + CRUD tâches).

## Prérequis
- Node.js 18+ et npm
- Le backend Laravel doit tourner sur http://127.0.0.1:8000 (`php artisan serve`)

## Démarrage

```bash
npm install
npm start
```

Puis ouvrir http://127.0.0.1:4200

`npm start` lance `ng serve --proxy-config proxy.conf.json`. Le proxy redirige
`/api/*` et `/sanctum/*` vers Laravel (http://127.0.0.1:8000), ce qui évite les
problèmes de CORS et de cookie CSRF en développement.

## Parcours
1. Inscription (/register)
2. Connexion automatique
3. Affichage des tâches (/)
4. Ajout / modification (case à cocher) / suppression
5. Déconnexion

## Structure
```
src/app/
  core/
    auth/        AuthService + User model
    http/        Intercepteur d'erreurs (401 -> /login)
    guards/      authGuard
  features/
    auth/pages/  login-page, register-page
    tasks/       services, models, pages/tasks-page
  app.config.ts  Router + HttpClient + APP_INITIALIZER (charge l'utilisateur au démarrage)
  app.routes.ts  Routes avec lazy loading
```

## Notes
- Authentification par session/cookie (Sanctum SPA) : `AuthService.csrf()` appelle
  `/sanctum/csrf-cookie` avant register/login pour obtenir le jeton CSRF.
- Si vous obtenez 419 : vérifiez que le backend tourne et que le proxy est actif
  (toujours passer par http://127.0.0.1:4200, pas par le port 8000 directement).

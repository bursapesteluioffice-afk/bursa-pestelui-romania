# Bursa Peștelui România

Platformă de intermediere B2B pentru conectarea furnizorilor și cumpărătorilor de pește din România.

## API

- Runtime: Node.js + Express
- Database: PostgreSQL
- Authentication: express-session with PostgreSQL-backed session storage (`connect-pg-simple`)
- Health check: `/api/health`

Sesiunile de autentificare sunt persistate în PostgreSQL pentru a supraviețui repornirilor serviciului API.

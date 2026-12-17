# Sentry for Odoo 20

The OCA 20.0 base is `de5fe467f9550712deeadcf9be6736abd5fecfb0`. The add-on and its tests originate from [OCA/server-tools 19.0 at a55c127](https://github.com/OCA/server-tools/tree/a55c1274e9f8bbf8c8b00efb688b1850c02fe1e6/sentry).

- Use the Odoo 20 HTTP router for the WSGI application. The original root object and request proxy remain in place.
- Parse the textual enable flag in the Sentry section as a boolean. Suppress automatic initialization on Odoo.sh development (`dev` or `development`) and staging workers.
- Install a compatible Python SDK before including `sentry` in the server-wide modules. Run the add-on tests with `--load=base,web,sentry --test-tags /sentry` and an isolated test database. The tests use an in-memory transport.

The add-on retains its AGPL-3 license and upstream credits.

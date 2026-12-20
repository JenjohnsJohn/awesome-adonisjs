# awesome-adonisjs

AdonisJS resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [docs.adonisjs.com](https://docs.adonisjs.com/)
- [lucid.adonisjs.com](https://lucid.adonisjs.com/)
- [vinejs.dev](https://vinejs.dev/)
- [japa.dev](https://japa.dev/)

## Practical comparison

Validate a new booking and insert it inside a transaction. Force a duplicate and check there is no partial row.

Compare request validation with database constraints under concurrent writes.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).

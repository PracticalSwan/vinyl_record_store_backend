# Groovehaus backend

The Next.js API behind the [Groovehaus vinyl storefront](https://github.com/PracticalSwan/vinyl_record_store_frontend). It serves the catalog and explainable recommendations and can store customer preferences when configured with MongoDB.

**Completed course project.** The previous Netlify API and classroom database were retired. This repository preserves source, course methods, and evaluation evidence; it does not provide a live service.

## Try it locally

Install Node.js and npm, then run:

```sh
npm ci
npm run dev
```

The API listens at http://localhost:3000. Check `/api/health` or `/api/products` to confirm that the default bundled catalog is available. This seed mode does not need a database. Account writes and the MongoDB-backed classroom recommendation modes need a separate test database and configuration; see [the environment template](.env.example) and [dataset guide](docs/AMAZON_REVIEWS_DATA_INTEGRATION_PLAN.md).

The course implementation includes content-based recommendations, cold-start fallbacks, and a hybrid mode with item-based collaborative filtering. Historical offline evaluation is not evidence of live recommendation quality. The project does not implement payments or real orders.

## Learn more

- [Documentation](docs/README.md): project context, data, and evaluation.
- [API contract](docs/API_CONTRACT_PLAN.md): routes, response shapes, and validation.
- [Course recommender methodology](docs/PROFESSOR_RECOMMENDER_COMPLIANCE.md): setup, algorithm choices, and evidence limits.
- [License](LICENSE)

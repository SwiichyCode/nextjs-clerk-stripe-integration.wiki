# TODO List - Dependency Injection & Error Handling

## 2. Enhance Prisma Repository Error Handling
- [ ] Create custom error classes in `domain/errors`
  - [ ] `RepositoryError`
  - [ ] `NotFoundError`
  - [ ] `ValidationError`
- [ ] Implement try/catch in repositories
  - [ ] Handle Prisma specific errors
  - [ ] Map to custom domain errors
  - [ ] Add context information to errors

## 3. Sentry Monitoring Decorator
- [ ] Create `withMonitoring` decorator

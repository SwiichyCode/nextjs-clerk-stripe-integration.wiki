# TODO List - Dependency Injection & Error Handling

## 1. Implement DI Services & Repositories
- [ ] Create base interfaces for all services in `domain/ports`
- [ ] Implement Note service & repository
- [ ] Implement User service & repository
- [ ] Create DI modules for each feature
- [ ] Update DI container with new modules
- [ ] Update `DI_SYMBOLS` and `DI_RETURN_TYPES`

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

# CHANGELOG
## v1.1.3
- Update `@tak-ps/node-cot` to 14.69.0 (from 14.63.0). It is a dependency of `@tak-ps/etl`, so it is picked up through the lockfile; the `@tak-ps/etl` range `^14.1.0` already allowed it. The task writes icon paths with an explicit `.png` extension, and the code and tests needed no change
- Update dependencies: `@tak-ps/etl` 11.6.0, `eslint` 10.17.0, `tsx` 4.23.18 and `typescript-eslint` 8.79.0, and raise the ranges in `package.json` to match. `minimatch` is updated by `npm audit fix` to clear an advisory, so `npm audit` and `npm audit --production` report 0 vulnerabilities. `typescript` stays on 6.0.3, as `typescript-eslint` requires below 6.1.0
- Use the Node 26 Lambda base image (`public.ecr.aws/lambda/nodejs:26`) in the `Dockerfile` and Node 26 in the deploy and lint workflows, as the other TAK-NZ ETLs do. `engines` stays at `>= 24`
- Update the licence notice in the README

## v1.1.2
- Submit features with the `default` Output schema, so CloudTAK styles them with the layer's Field Mappings instead of the legacy Styles. Without a `schema`, `@tak-ps/etl` posts to the legacy `/layer/<id>/cot` endpoint, which only applies the layer's Styles and ignores its Mappings. The task publishes a single unnamed Output schema, which `@tak-ps/etl` exposes as `default`
- **Action required:** a layer that styled this ETL with the legacy Styles needs equivalent Mappings (schema `default`, destination `CoreFeature`) before it upgrades, including a default Mapping with a null query. Features without a matching Mapping are still delivered as CoT, but unstyled
- Test that the task publishes the submitted schema (`test/schema.test.ts`)
- Update dependencies: `@tak-ps/etl` 11.4.1, `eslint` 10.16.0, `typescript-eslint` 8.75.0, and raise the ranges in `package.json` to match. `npm audit` reports 0 vulnerabilities, so the `npm audit --production` CI step passes. `typescript` stays on 6.0.3, as `typescript-eslint` requires below 6.1.0
## v1.1.1
- Update `@tak-ps/etl` to `^11.4.0`. CloudTAK v14 requires ETLs to be on ETL-Base v11 or higher. v11 publishes Output schemas as named schemas, so this task needed no change for that, and the release also works with CloudTAK v13
- Update the other dependencies within their existing ranges, which clears the `npm audit --production` findings that the deploy workflow checks
## v1.1.0

- Add a `capabilities.json` manifest so CloudTAK can read the task's requirements from the image (TAK-NZ/CloudTAK#171). It declares a single required permission, `feature:submit` (the only CloudTAK API the task uses is `submit()`), 1024 MB memory / 120 s timeout, and a default `rate(15 minutes)` schedule, matching Safeswim's roughly 15 minute update frequency and the 20 minute stale time. It is validated against `StaticCapabilitiesSchema` from `@tak-ps/etl`, and a test guards it in CI
- Build and push the image with `docker buildx` in the demo and production deploy jobs, embedding `capabilities.json` as the `com.cloudtak.capabilities` OCI annotation, with `docker/setup-buildx-action@v4` providing the `docker-container` builder the annotation needs. The annotation was confirmed locally by pushing the image to a throwaway registry with a `docker-container` builder and reading it back from the manifest, where it matched the compact `capabilities.json`. It has not been checked against ECR or in the demo environment
- Deliberately NOT adopting the `cloudtak-etl` CLI from `@tak-ps/etl` for the build and push: its `bin/build.ts` hardcodes the destination ECR repository as `tak-vpc-<Environment>-cloudtak-tasks`, which does not match the `<stackname>-etltasks` repository used by TAK.NZ base-infra. The existing lookup of the repository through the `EcrEtlTasksRepoArn` CloudFormation export is kept unchanged
- Add a basic test suite (`npm test`, `node:test` run through `tsx`) covering the task's static config, input and output schemas and the manifest; the `lint` script now also covers `test/`
- Use `Task.init()` for the local and Lambda entry points. No change in Lambda behaviour, `ETL_TOKEN` is always provided there
- Require Node 24 (`engines` `>= 24`), and use Node 24 in the deploy workflow's build job (it was still on Node 18), matching the Lambda base image and lint workflow
- Update dependencies: `@tak-ps/etl` 10.22.2 (minimum raised to `^10.13.0`, required for `capabilities.json`), `eslint` 10.12.0, `typescript-eslint` 8.71.1 and new dev dependency `tsx` 4.23.15. `npm audit` now reports 0 vulnerabilities (6 before, including 1 critical). `typescript` stays on 6.0.3 as `typescript-eslint` still limits supported versions to below 6.1.0
- Remove the `fast-xml-parser` override: with the updated dependencies the package is no longer in the dependency tree, so the pin had no effect
- Add a `.dockerignore` so `.git`, `.github`, `node_modules`, `dist`, `test`, `docs`, `iconset` (icon sources, packaged separately by the icon set release workflow), the `etl-safeswim.png` logo, `.env*` and markdown files are kept out of the image build context. `capabilities.json`, `task.ts`, `package*.json` and `tsconfig.json` stay in the context
- The icon set release workflow (`iconset-release.yml`) is intentionally unchanged

## v1.0.0

- Initial release
- Fetches beach water quality and lifeguard patrol status from the Safeswim API
- Composite icons combining water quality colour with patrol/safety overlay badges (SafeSwim NZ iconset)
- Configurable `Show All` filter (hide GREEN/no-warning locations by default)
- Configurable `Display Mode` (combined, quality, patrol)
- Falls back to patrol-status icons for locations without a reported water quality rating
- 20 minute stale time, matching Safeswim's ~15 minute update frequency
- Update GitHub Actions to releases that run on Node.js 24, clearing the Node.js 20 deprecation warnings: `actions/checkout` v7, `actions/setup-node` v7 and `aws-actions/configure-aws-credentials` v6. `aws-actions/amazon-ecr-login` v2 already runs on Node.js 24. Not yet run in CI on these versions
- Pin the workflow runners to `ubuntu-24.04` instead of `ubuntu-latest`, so the `ubuntu-latest` migration to Ubuntu 26 (starting October 19, 2026) does not change the build environment unannounced

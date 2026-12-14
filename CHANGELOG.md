# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## major.minor.patch (yyyy.mm.dd)

## 1.3.7 (2026.12.14)

### Fixed

* Do not attach a body to bodyless requests. `encode_body/1` serialized a nil body to the literal `"null"`, so every GET/DELETE carried a JSON body. Older HTTP clients dropped it, but Req >= 0.7 transmits it and Typesense returns 404 for a GET-with-body (e.g. `get_collection` on `/collections/:name`), breaking collection existence checks and reindexing.
* Issues with union search [#72](https://github.com/jaeyson/ex_typesense/issues/72). Thank you [@florianbrinkmann](https://github.com/florianbrinkmann) and [@vvdgro](https://github.com/vvdgro) for pointing it out!.

## 1.3.6 (2026.08.24)

### Fixed

* Do not attach a body to bodyless requests (fixes 404s under Req >= 0.7) [64](https://github.com/jaeyson/open_api_typesense/pull/64). Thank you [@andrejj](https://github.com/andrejj)!

## 1.3.5 (2026.06.09)

### Chore

* [Forked Poison](https://github.com/jaeyson/fork_poison) to use Decimal v3.

## 1.3.4 (2026.06.07)

### Chore

* Force Hex resolution to pick from 2.x or 3.x line validly for [Decimal](https://github.com/advisories/GHSA-rhv4-8758-jx7v): Unbounded exponent in `Decimal.new` enables unauthenticated DoS.

## 1.3.3 (2026.05.31)

### Fixed

* Relax :poison constraint to allow 4.x, 5.x, or 6.x ([PR #50](https://github.com/jaeyson/open_api_typesense/pull/50)). Thanks [@kianmeng](https://github.com/kianmeng)!

## 1.3.2 (2026.04.26)

### Fixed

* Ignore `Ash.NotLoaded` when encoding payload to send to the Typesense server

### Chore

* Update typespecs to include map type as body/payload
* Consolidate llm.yml and ci_v30.1.yml Github action workflow files

## 1.3.1 (2026.04.14)

### Fixed

* Add 404 on response for `Analytics.upsert_analytics_rule`.

## 1.3.0 (2026.04.14)

### Chore

* Support for Typesense v30.1. See <https://typesense.org/docs/30.1/api>

## 1.2.0 (2026.04.13)

### Deprecated

* `Synonyms.upsert_search_synonym/4` in favor of `upsert_synonym_set/3` or `upsert_synonym_set_item/4` when using Typesense v30.0+.
* `Synonyms.get_search_synonyms/2` in favor of `retrieve_synonym_set_items/2` or `retrieve_synonym_sets/1` when using Typesense v30.0+.
* `Synonyms.get_search_synonym/3` in favor of `retrieve_synonym_set/2` or `retrieve_synonym_set_item/3` when using Typesense v30.0+.
* `Synonyms.delete_search_synonym/3` in favor of `delete_synonym_set/2` or `delete_synonym_set_item/3` when using Typesense v30.0+.

### Chore

* Updated `priv/open_api.yml` for structure changes (v30.0). See <https://typesense.org/docs/30.0/api/#deprecations-behavior-changes>

## 1.1.0 (2026.04.06)

### Added

* `NlSearchModels` operation
* `Analytics.flush_analytics/1`
* `Analytics.get_analytics_status/1`
* `Analytics.get_analytics_events/1`

### Chore

* update `priv/open_api.yml` to <https://github.com/typesense/typesense-api-spec/commit/eac4e46bc934dd1f621406602c2c46184961788f>
* Changed `DropTokensMode` schema from string to object.
* Updated few failing tests on different versions.
* Updated dependencies.

### Removed

* `Operations.config/2`. Use `Operations.toggle_slow_request_log/2`

## 1.0.4 (2025.06.18)

### Fixed
* Refactor `renderer.ex`, `client.ex` and operation schemas for consistently returning appropriate types [PR #33](https://github.com/jaeyson/open_api_typesense/pull/33).

### Added
* [Poison](https://hex.pm/packages/poison) library for custom json decoder.
* Use fork version of [`open-api-generator`](https://github.com/jaeyson/open-api-generator), for adding `default` value in `defstruct` declarations.
* Module (`OpenApiTypesense.Converter`) for maps/structs with mixed keys to full atom key conversions. 

## 1.0.3 (2025.06.16)

### Chore

* Add few documents tests
* Add custom encoder for JSON encoding all schemas.
* Typespecs and client definitions to use snake casing for consistency.
* Add custom renderer plugin for OpenAPI code gen.
* Use fork version for open-api-generator, with added `default` field for generated schema.

## 1.0.2 (2025.06.08)

### Fixed

* Reduce unsafe atom keys conversion. [PR #30](https://github.com/jaeyson/open_api_typesense/pull/30)

## 1.0.1 (2025.06.06)

### Fixed

* Typespecs for Documents and Stemmings. See [`ex_typesense` issue](https://github.com/jaeyson/ex_typesense/issues/80)

## 1.0.0 (2025.05.31)

### Changed

* Passing `conn` as part of `opts` when calling a function, as this reduces code duplication. [Issue #26](https://github.com/jaeyson/open_api_typesense/issues/26) [PR #29](https://github.com/jaeyson/open_api_typesense/pull/29)

### Chore

* Bumped dev dependencies

## 0.7.1 (2025.04.06)

### Fixed

* Parsing results from using multi search [unions](https://typesense.org/docs/28.0/api/federated-multi-search.html#union-search)

## 0.7.0 (2025.04.06)

### Changed ([#28](https://github.com/jaeyson/open_api_typesense/pull/28))

* Update to include Typesense [v28.0](https://typesense.org/docs/28.0/api)
* Removed deprecated functions in `OpenApiTypesense.Client`
* Bump dependency versions.
* Renamed `search` to `search_collection` from `Documents` module.

### Added

* Tests for [stemming](https://typesense.org/docs/28.0/api/stemming.html)
* Doc version tags

## 0.6.5 (2025.03.23)

### Changed ([#25](https://github.com/jaeyson/open_api_typesense/pull/25))

* the client now accepts all options defined in Req.new/1
* global configuration can be set in config.exs
* per-function call overrides are possible using the req argument
* the Req client configuration has been deprecated and moved from the Client module to the Connection module

## 0.6.4 (2025.02.16)

### Added

* Separate dev and test environments.
* JOINs tests.

### Changed

* No timeouts during tests.
* Bump dependency versions.

## 0.6.3 (2025.01.30)

### Removed

* Logic for checking environment during test.

## 0.6.2 (2025.01.26)

### Added

* Tests for [JOIns](https://typesense.org/docs/latest/api/joins.html)

### Changed

* Handle unknown HTTP status response
* Use [`config_env/0`](https://hexdocs.pm/elixir/Config.html#config_env/0) instead of [`Mix.env/0`](https://hexdocs.pm/mix/Mix.html#env/0)

## 0.6.1 (2025.01.19)

### Added

* `401` status code for unauthorized access

## 0.6.0 (2025.01.19)

### Changed

* CI to support Typesense versions v26.0, v27.0, v27.1

### Removed

* Support for Typesense version v0.25.2

## 0.5.2 (2025.01.16)

### Changed

* Documentation typos
* Tidy documentation flow

### Added

* Error status code missing from creating a snapshot
* More test coverage

## 0.5.1 (2025.01.12)

### Removed

* `filter_by` option from `Documents.update_document`.

## 0.5.0 (2025.01.08)

### Added

* User(s) can use another HTTP client instead of default ([Req](https://hexdocs.pm/req)).

### Changed

* Update docs
* Static to Dynamic fetching of application name for connection defaults.
* Update docs and include few anchor links.
* Update specific test where async is disabled when using [`Application.put_env/4`](https://elixirforum.com/t/using-application-get-env-application-put-env-in-exunit-tests/8019/2)

## 0.4.3 (2024.12.27)

### Changed

* Formatting `open_api.yml` file.
* Bump `ex_doc`
* Typo in `:oapi_generator` config for dev environment.

## 0.4.2 (2024.12.22)

### Added

* More tests for coverage
* Options for some functions
* Endpoints, params for `priv/open_api.yml`

## 0.4.1 (2024.12.19)

### Changed

* Disable protocol consolidation during dev or test (for `mix docs`).

## 0.4.0 (2024.12.17)

### Changed

* Typespecs for each functions

## 0.3.0 (2024.12.15)

### Changed

* HTTP request construction in `OpenApiTypesense.Client` to include `options`.

### Added

* `options` in config `config/config.exs`.
* `get_options/0` function in `Client` to fetch the `options` configuration.
* tests for `get_options/0` in `ClientTest`.

## 0.2.1 (2024.12.15)

### Changed

* Update consistency in docs

## 0.2.0 (2024.12.14)

### Changed

* Bumped dependencies

### Added

* Default client, currently using [`Req`](https://hexdocs.pm/req).
* `Connection` module, which is taken from [`ExTypesense`](https://hexdocs.pm/ex_typesense) because someone requested for loading of credentials at runtime.
* `defstruct` in Modules `Debug`, `Documents` and `Stopwords` because it is throwing undefined struct error.
* Few descriptions in `priv/open_api.yml` for 4XX response.

## 0.1.0 (2024.11.08)

* Initial release

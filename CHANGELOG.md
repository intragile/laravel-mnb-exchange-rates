# Changelog

Developed and maintained by [IntrAgile Kft.](https://intragile.eu)

All notable changes are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [1.0.1] - 2026-11-24

**Backward-incompatible change (PHP 8.6):** the public class constant
`Transport\SoapRequest::NAMESPACE` is renamed to `Transport\SoapRequest::XML_NAMESPACE`. PHP 8.6
deprecates class constants named `namespace`, and the old name cannot be kept as an alias, because
declaring it is what PHP 8.6 deprecates. This is the one exception to Semantic Versioning in
1.0.1: replace `SoapRequest::NAMESPACE` with `SoapRequest::XML_NAMESPACE`. Code that only uses
`MnbClient`, the facade or the fakes is not affected.

### Fixed

- No deprecation notice on PHP 8.6.

### Added

- The test matrix covers PHP 8.6; the early-warning job moves to PHP 8.7.

## [1.0.0] - 2026-11-09

### Added

- `MnbClient`: latest table, the table in force on a day with a lookback fallback, date ranges and
  the currency list, without `ext-soap`.
- Exact decimal rates normalised to one unit; HUF as the base with rate 1; float conversion
  through the forint cross rate.
- Laravel layer: container bindings, a facade, response caching with separate lifetimes for
  history and today, `Mnb::fake()` and the `mnb:rates` command.
- `FakeExchangeRates` and `RecordedTransport` for tests without Laravel.

[1.0.1]: https://github.com/intragile/laravel-mnb-exchange-rates/releases/tag/v1.0.1
[1.0.0]: https://github.com/intragile/laravel-mnb-exchange-rates/releases/tag/v1.0.0

---

Developed and maintained by [IntrAgile Kft.](https://intragile.eu).

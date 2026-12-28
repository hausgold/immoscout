### next

* TODO: Replace this bullet point with an actual description of a change.

### 2.16.0 (28 December 2026)

* Added Ruby 4.1 support ([#43](https://github.com/hausgold/immoscout/pull/43))

### 2.15.0 (26 December 2026)

* Upgraded the `webmock` gem to 6.0 and the `vcr` gem to 6.4 ([#42](https://github.com/hausgold/immoscout/pull/42))

### 2.14.0 (28 September 2026)

* Dropped the json gem <3.0 pin ([#41](https://github.com/hausgold/immoscout/pull/41))

### 2.13.0 (28 September 2026)

* Upgraded the simplecov gem to 1.3 ([#40](https://github.com/hausgold/immoscout/pull/40))

### 2.12.0 (14 September 2026)

* Pinned json gem to <3.0 ([#39](https://github.com/hausgold/immoscout/pull/39))

### 2.11.0 (27 August 2026)

* Corrected some RuboCop glitches ([#38](https://github.com/hausgold/immoscout/pull/38))

### 2.10.0 (20 May 2026)

* Corrected some RuboCop glitches ([#37](https://github.com/hausgold/immoscout/pull/37))

### 2.9.0 (4 May 2026)

* Dropped Ruby 3.x and Rails <8.1 support ([#36](https://github.com/hausgold/immoscout/pull/36))

### 2.8.0 (16 March 2026)

* Corrected some RuboCop issues ([#35](https://github.com/hausgold/immoscout/pull/35))

### 2.7.0 (19 February 2026)

* Upgraded the `faraday-oauth1` gem which supports Ruby 4 ([#34](https://github.com/hausgold/immoscout/pull/34))

### 2.6.0 (18 February 2026)

* Dropped 3rd-level gem dependencies which are not directly used
  by this gem ([#33](https://github.com/hausgold/immoscout/pull/33))

### 2.5.0 (28 January 2026)

* Dropped Rails 7.1 support ([#32](https://github.com/hausgold/immoscout/pull/32))

### 2.4.0 (19 January 2026)

* Corrected some Rubocop glitches

### 2.3.0 (7 January 2026)

* Upgraded to Ubuntu 24.04 on Github Actions ([#31](https://github.com/hausgold/immoscout/pull/31))
* Migrated to hausgold/actions@v2 ([#30](https://github.com/hausgold/immoscout/pull/30))
* Dropped Ruby 3.2 and Rails 7.1 support ([#27](https://github.com/hausgold/immoscout/pull/27))
* Added Ruby 4.0 support ([#28](https://github.com/hausgold/immoscout/pull/28))
* Upgraded to Faraday 2 ([#29](https://github.com/hausgold/immoscout/pull/29))

### 2.2.0 (19 December 2025)

* Migrated to a shared Rubocop configuration for HAUSGOLD gems ([#26](https://github.com/hausgold/immoscout/pull/26))

### 2.1.0 (23 October 2025)

* Dropped Reek ([#23](https://github.com/hausgold/immoscout/pull/23))
* Added support for Rails 8.1 ([#24](https://github.com/hausgold/immoscout/pull/24))
* Switched from `ActiveSupport::Configurable` to a custom implementation based
  on `ActiveSupport::OrderedOptions` ([#25](https://github.com/hausgold/immoscout/pull/25))

### 2.0.0 (28 June 2025)

* Corrected some RuboCop glitches ([#21](https://github.com/hausgold/immoscout/pull/21))
* Drop Ruby 2 and end of life Rails (<7.1) ([#22](https://github.com/hausgold/immoscout/pull/22))

### 1.9.1 (21 May 2025)

* Corrected some RuboCop glitches ([#18](https://github.com/hausgold/immoscout/pull/18))
* Upgraded the rubocop dependencies ([#19](https://github.com/hausgold/immoscout/pull/19))
* Corrected some RuboCop glitches ([#20](https://github.com/hausgold/immoscout/pull/20))

### 1.9.0 (30 January 2025)

* Added all versions up to Ruby 3.4 to the CI matrix ([#17](https://github.com/hausgold/immoscout/pull/17))

### 1.8.1 (17 January 2025)

* Added the logger dependency ([#16](https://github.com/hausgold/immoscout/pull/16))

### 1.8.0 (12 January 2025)

* Switched to Zeitwerk as autoloader ([#15](https://github.com/hausgold/immoscout/pull/15))

### 1.7.0 (3 January 2025)

* Raised minimum supported Ruby/Rails version to 2.7/6.1 ([#14](https://github.com/hausgold/immoscout/pull/14))

### 1.6.5 (15 August 2024)

* Just a retag of 1.6.1

### 1.6.4 (15 August 2024)

* Just a retag of 1.6.1

### 1.6.3 (15 August 2024)

* Just a retag of 1.6.1

### 1.6.2 (9 August 2024)

* Just a retag of 1.6.1

### 1.6.1 (9 August 2024)

* Added API docs building to continuous integration ([#13](https://github.com/hausgold/immoscout/pull/13))

### 1.6.0 (8 July 2024)

* Moved the development dependencies from the gemspec to the Gemfile ([#11](https://github.com/hausgold/immoscout/pull/11))
* Dropped support for Ruby <2.7 ([#12](https://github.com/hausgold/immoscout/pull/12))

### 1.5.0 (24 February 2023)

* Added support for Gem release automation

### 1.4.0 (18 January 2023)

* Bundler >= 2.3 is from now on required as minimal version ([#10](https://github.com/hausgold/immoscout/pull/10))
* Dropped support for Ruby < 2.5 ([#10](https://github.com/hausgold/immoscout/pull/10))
* Dropped support for Rails < 5.2 ([#10](https://github.com/hausgold/immoscout/pull/10))
* Updated all development/runtime gems to their latest
  Ruby 2.5 compatible version ([#10](https://github.com/hausgold/immoscout/pull/10))

### 1.3.2 (15 October 2021)

* Migrated to Github Actions
* Migrated to our own coverage reporting
* Added the code statistics to the test process

### 1.3.1 (12 May 2021)

* Corrected the GNU Make release target

### 1.3.0 (9 September 2020)

* Dropped support for Rails <5.2 ([#9](https://github.com/hausgold/immoscout/pull/9))
* Dropped support for Ruby <2.5 ([#9](https://github.com/hausgold/immoscout/pull/9))
* Updated the faraday gem spec to `~> 1.0` ([#9](https://github.com/hausgold/immoscout/pull/9))

### 1.2.0 (6 March 2019)

* Added a changelog file to track changes for library users
* Allow newer version of faraday/faraday-middleware. ([#7](https://github.com/hausgold/immoscout/pull/7))
* Set `HausgoldImmoscout/#{gem_version}` as user agent
* Set correct content type and filename for mixed multipart ([#5](https://github.com/hausgold/immoscout/pull/5))
* Dropped support for EOL Ruby 2.2
* Added support for Ruby 2.6

### 1.1.0 (6 September 2018)

* Add support for property `international_country_region` in address

### 1.0.0 (9 May 2018)

* The first stable release
* All initial Immoscout models are mapped

# Changelog
### [2.0.1](https://github.com/ratepay/php-library/compare/2.0.0...2.0.1) (2026-12-02)
* Security: Enforce TLS certificate and hostname verification

### [2.0.0](https://github.com/ratepay/php-library/compare/1.8.5...2.0.0) (2026-10-19)
* Added SECCI Api Calls

### [1.8.5](https://github.com/ratepay/php-library/compare/1.8.4...1.8.5) (2026-06-11)
* Added compatibility to PHP 8.5

### [1.8.4](https://github.com/ratepay/php-library/compare/1.8.3...1.8.4) (2023-05-09)

### [1.8.3](https://github.com/ratepay/php-library/compare/1.8.2...1.8.3) (2023-05-04)

### [1.8.3](https://github.com/ratepay/php-library/compare/1.8.2...1.8.3) (2023-01-16)

### Update
* Change Ratepay address

### [1.8.2](https://github.com/ratepay/php-library/compare/1.8.1...1.8.2) (2022-09-05)


### Bug Fixes

* installment: fix calculation of getAllowedMoth on ConfigurationRequest ([#29](https://github.com/ratepay/php-library/issues/29)) ([10e5e6d](https://github.com/ratepay/php-library/commit/10e5e6d6235dd4fdd39224f940f981dcb60aed06))
* trim leading/trailing whitespaces from model-values ([#28](https://github.com/ratepay/php-library/issues/28)) ([35d4fc5](https://github.com/ratepay/php-library/commit/35d4fc536ee16b35156e5660efd7e46ecd6dc28f))

### [1.8.1](https://github.com/ratepay/php-library/compare/1.8.0...1.8.1) (2022-05-06)


### Bug Fixes

* deprecated nullish value as string on PHP8.1 ([77e6b3a](https://github.com/ratepay/php-library/commit/77e6b3adc3178b7e1980e8f965662dc1194643d8)), closes [#27](https://github.com/ratepay/php-library/issues/27)

## [1.8.0](https://github.com/ratepay/php-library/compare/1.7.0...1.8.0) (2022-03-28)


### Features

* add handling for fatal errors by the gateway ([#25](https://github.com/ratepay/php-library/issues/25)) ([29eae73](https://github.com/ratepay/php-library/commit/29eae7378d061e423e501d078a9d31d1e5f8db8c))

## [1.7.0](https://github.com/ratepay/php-library/compare/1.6.1...1.7.0) (2022-02-01)


### Features

* reorganize offline inst-calculation ([624cc8e](https://github.com/ratepay/php-library/commit/624cc8e5f5539f0a39d6b5a725c49b6a744d8840))

### [1.6.1](https://github.com/ratepay/php-library/compare/1.6.0...1.6.1) (2022-01-26)


### Bug Fixes

* incorrect locale code for Austria ([#24](https://github.com/ratepay/php-library/issues/24)) ([a7d07f3](https://github.com/ratepay/php-library/commit/a7d07f315e032ddb3f9718f0d6d65b8d3120f090))

## [1.6.0](https://github.com/ratepay/php-library/compare/1.5.1...1.6.0) (2022-01-25)


### Features

* implement 0% instalment calculation ([#23](https://github.com/ratepay/php-library/issues/23)) ([946cec6](https://github.com/ratepay/php-library/commit/946cec6287e9860647097960caec9f5520f81dc1))

### [1.5.1](https://github.com/ratepay/php-library/compare/1.5.0...1.5.1) (2021-07-13)


### Bug Fixes

* missing model mapping for multiple tracking ids ([a0d8d99](https://github.com/ratepay/php-library/commit/a0d8d99873f5ae9c8c3c20e0bac2fb50cd5d0d0b))
* multiple tracking ids: fix missing model mapping ([eebea1a](https://github.com/ratepay/php-library/commit/eebea1aca578d1e8cc758edd20c97f0773e16e90))

## [1.5.0](https://github.com/ratepay/php-library/compare/1.4.0...1.5.0) (2021-06-10)


### Features

* adds php8.0 compatibility ([0d79010](https://github.com/ratepay/php-library/commit/0d79010fa4c337505c231ccb7ef35332b6172083))

## [1.4.0](http://bitbucket.ratepay.com:7999///compare/1.3.0...1.4.0) (2021-03-10)


### Features

* add support for multiple tracking-ids ([8ab5c84](http://bitbucket.ratepay.com:7999///commit/8ab5c847bbd863abafd1548d1e7aee9e77c6c7b5))

## [1.3.0](http://bitbucket.ratepay.com:7999///compare/1.2.0...1.3.0) (2020-11-30)


### Features

* **models:** add annotations and functions to set dates ([f0eee3a](http://bitbucket.ratepay.com:7999///commit/f0eee3a8f25475437e40377421cec5264d1a3680)), closes [#15](http://bitbucket.ratepay.com:7999///issues/15)


### Bug Fixes

* incorrect method annotation ([0b823fd](http://bitbucket.ratepay.com:7999///commit/0b823fd5645fc76df9fb327cabca4a1193d484a4)), closes [#14](http://bitbucket.ratepay.com:7999///issues/14)

## [1.2.0](http://bitbucket.ratepay.com:7999///compare/1.1.0...1.2.0) (2020-10-14)


### Features

* add field reference into backaccount ([1eab2c9](http://bitbucket.ratepay.com:7999///commit/1eab2c945c41c7928dd745e0bf3b3193d3f4107b))

## [1.1.0](http://bitbucket.ratepay.com:7999///compare/1.0.3...1.1.0) (2020-10-12)


### Features

* update version on contant file ([1e3c609](http://bitbucket.ratepay.com:7999///commit/1e3c609173f5bc6fe34a21d2f4767821c7b66c55))

### [1.0.3](http://bitbucket.ratepay.com:7999///compare/1.0.2...1.0.3) (2020-09-30)


### Bug Fixes

* change incorrect creditor id ([bfdcf59](http://bitbucket.ratepay.com:7999///commit/bfdcf59d2f2b6f88732e110a1c9455eb7122065a))
* change incorrect text references ([89b5db0](http://bitbucket.ratepay.com:7999///commit/89b5db0e74af6498ba6458c56470e7ac93b6aeac))
* pass response text to installment-plans ([3cec50f](http://bitbucket.ratepay.com:7999///commit/3cec50f493e92e37ed2fc64c361fd08d73c63547)), closes [#9](http://bitbucket.ratepay.com:7999///issues/9)

### [1.0.2](http://bitbucket.ratepay.com:7999///compare/1.0.1...1.0.2) (2020-07-15)


### Bug Fixes

* **locale:** include missing translations ([af27f74](http://bitbucket.ratepay.com:7999///commit/af27f74772b19d1240bff879417fd55e60ebe1ad))

### [1.0.1](https://github.com/ratepay/php-library/compare/1.0.0...1.0.1) (2020-04-08)


### Bug Fixes

* **items:** allow empty description on discount ([f7371a6](https://github.com/ratepay/php-library/commit/f7371a6d3b33649b1a3cbba04ac3e8dbba786412))
* **release:** add README.md release updates ([4ac030e](https://github.com/ratepay/php-library/commit/4ac030ed87346a273e293f4dafd381b9a19f0bdd))

## [1.0.0](https://github.com/ratepay/php-library/compare/0.10.1...1.0.0) (2020-04-01)


### Features

* **i18n:** add support for other languages ([a57bfba](https://github.com/ratepay/php-library/commit/a57bfba414ec22668640130874c899eef78b49e4))
* Add fax and mobile attributes to contacts model ([10b510f](https://github.com/ratepay/php-library/commit/10b510f657d40eaa4fd8e60e640cf1980aa76df2))
* Add support for zero percent installment ([f62331e](https://github.com/ratepay/php-library/commit/f62331eaa2f4b9081dd1ca1f2a7c35f69486d053))

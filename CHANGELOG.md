## [1.10.1](https://github.com/victronenergy/venus-grafana/compare/1.10.0...1.10.1) (2026-12-15)

### Bug Fixes

* install bash in grafana image, 13.3.1 base dropped it ([8005524](https://github.com/victronenergy/venus-grafana/commit/80055245119c5155d6d753fac55a222500bd321f))
* update grafana docker image from 13.2.4 to 13.2.5 ([3839b22](https://github.com/victronenergy/venus-grafana/commit/3839b22568d16fab38f7bbcb4bed6f3df9f3ea57))
* update grafana docker image from 13.2.5 to 13.3.1 ([b4e39ec](https://github.com/victronenergy/venus-grafana/commit/b4e39ec760491fde320277bd36965e9fe7c3d1a9))
* update grafana docker image from 13.3.1 to 13.3.2 ([e4782d0](https://github.com/victronenergy/venus-grafana/commit/e4782d0c1fba8d87b9a1c6a4b2897b969ea60c8d))
* update grafana docker image from 13.3.2 to 13.4.0 ([85163e0](https://github.com/victronenergy/venus-grafana/commit/85163e0f903473af52a2bdf64f59bb6d0b491dd9))

# [1.10.0](https://github.com/victronenergy/venus-grafana/compare/1.9.0...1.10.0) (2026-10-21)


### Features

* bump examples to venus-influx-loader and venus-grafana 1.10 ([f1746a5](https://github.com/victronenergy/venus-grafana/commit/f1746a5fbe8e7fe62070a3b0b1d18f9f0af4b36a))

# [1.9.0](https://github.com/victronenergy/venus-grafana/compare/1.8.1...1.9.0) (2026-10-13)


### Bug Fixes

* infer the docker image tag from git, SemVer and major.minor on a tag, develop otherwise ([a69b7c4](https://github.com/victronenergy/venus-grafana/commit/a69b7c4fffbb42392a8c32ad43fba57c5e1a53f4))
* update grafana docker image from 13.2.0 to 13.2.1 ([f10ee8a](https://github.com/victronenergy/venus-grafana/commit/f10ee8a29bd32664d793314bb15d25ab0c2039f9))
* update grafana docker image from 13.2.1 to 13.2.2 ([136472d](https://github.com/victronenergy/venus-grafana/commit/136472d61512912011f730ff809b8e7633c89552))
* update grafana docker image from 13.2.2 to 13.2.3 ([c3f70d1](https://github.com/victronenergy/venus-grafana/commit/c3f70d108a47c0913219e3e85db02f81e9cbaf1a))
* update grafana docker image from 13.2.3 to 13.2.4 ([6a90a33](https://github.com/victronenergy/venus-grafana/commit/6a90a3322f8f1d6b57d35a1015cb04c750c8ed2a))
* update simpod-json-datasource plugin from 0.6.3 to 0.6.7 ([942f517](https://github.com/victronenergy/venus-grafana/commit/942f517e293cccd5b46b166f56846131d323e972))
* venus-devices dashboard column override for Last Measurement Timestamp ([4bb5ca9](https://github.com/victronenergy/venus-grafana/commit/4bb5ca913a84fc0c897ed716bd99aa3b8bb188c3))
* wait up to 300s for Grafana in bootstrap scripts, slow hosts need more than 120s to start ([25fa9a3](https://github.com/victronenergy/venus-grafana/commit/25fa9a3dfe4b738103b6ea9b66e64485f124d271))


### Features

* add InfluxDB 2 and 3 compose examples, bump examples to venus-influx-loader and venus-grafana 1.9 and influxdb 1.12 ([2a57451](https://github.com/victronenergy/venus-grafana/commit/2a574517dd87738cd5fe9116504690a00e6090e3))
* configure Grafana Git Sync from VIL_GITSYNC_* environment variables ([4259b77](https://github.com/victronenergy/venus-grafana/commit/4259b77e32b497b174b3d98fcca70b32f6bf2ec9))
* configure Grafana home dashboard via VIL_HOME_DASHBOARD_TITLE ([#43](https://github.com/victronenergy/venus-grafana/issues/43)) ([064cde5](https://github.com/victronenergy/venus-grafana/commit/064cde574e41bce07fabbe428c74f8528cd6876a))

## [1.8.1](https://github.com/victronenergy/venus-grafana/compare/1.8.0...1.8.1) (2026-08-21)


### Bug Fixes

* update grafana docker image from 13.0.3 to 13.1.2 ([a030def](https://github.com/victronenergy/venus-grafana/commit/a030def7e9fd6dd2ec10fbcc5672aae3761db457))
* update grafana docker image from 13.1.2 to 13.2.0 ([09b1477](https://github.com/victronenergy/venus-grafana/commit/09b147755700d7f76cc64615b0c3759af5451407))

# [1.8.0](https://github.com/victronenergy/venus-grafana/compare/1.7.2...1.8.0) (2026-06-24)


### Bug Fixes

* bump venus-grafana, venus-influx-loader to 1.8 ([5bb9a2d](https://github.com/victronenergy/venus-grafana/commit/5bb9a2d892b4a00ed583c90f6de93972231c8847))
* update grafana docker image from 13.0.1 to 13.0.2 ([f432f25](https://github.com/victronenergy/venus-grafana/commit/f432f257a363ff8d7c56a1f2dc7cf65db07c1574))
* update grafana docker image from 13.0.2 to 13.0.3 ([5de33c6](https://github.com/victronenergy/venus-grafana/commit/5de33c69b0b6d3efdaa3359e079e20c62e4f6e82))


### Features

* update grafana docker image from 12.4.3 to 13.0.1 ([6ff3951](https://github.com/victronenergy/venus-grafana/commit/6ff39513cca212ff0f3f8b0b562e37fe3cb888ae))

## [1.7.2](https://github.com/victronenergy/venus-grafana/compare/1.7.1...1.7.2) (2026-04-17)


### Bug Fixes

* bump grafana docker image from 12.4.2 to 12.4.3 ([051c3fa](https://github.com/victronenergy/venus-grafana/commit/051c3fab474c7b34ff82e3e0e8374b7c218f8e21))

## [1.7.1](https://github.com/victronenergy/venus-grafana/compare/1.7.0...1.7.1) (2026-03-26)


### Bug Fixes

* bump grafana docker image from 12.4.1 to 12.4.2 ([10890bd](https://github.com/victronenergy/venus-grafana/commit/10890bd2aef18804fa4720886c033ae476f0664e))

# [1.7.0](https://github.com/victronenergy/venus-grafana/compare/1.6.1...1.7.0) (2026-03-19)


### Bug Fixes

* bump grafana docker image from 12.1.1 to 12.2.0 ([2927f1e](https://github.com/victronenergy/venus-grafana/commit/2927f1eee9e5c0f319a051c400c677a583f6eed6))
* bump grafana docker image from 12.2.0 to 12.2.2 ([587b469](https://github.com/victronenergy/venus-grafana/commit/587b469257501c5518a36d1946ae124f479d879a))
* bump grafana docker image from 12.3.2 ([625ec89](https://github.com/victronenergy/venus-grafana/commit/625ec89ef2ae00b16e823e8ca758803b7821ce2f))
* bump grafana docker image from 12.3.2 to 12.3.4 ([bd3c91c](https://github.com/victronenergy/venus-grafana/commit/bd3c91c146bc6a2d1f33332f16ddb555f13b78ae))
* bump grafana docker image from 12.3.4 to 12.4.1 ([20af7d5](https://github.com/victronenergy/venus-grafana/commit/20af7d5d6538a9ebeba9641f910e36584cbaec43))
* docker compose version is obsolete ([59f27f5](https://github.com/victronenergy/venus-grafana/commit/59f27f512d079dc1e59909de96d3987557354771))


### Features

* bump venus-grafana, venus-influx-loader to 1.7 ([4212331](https://github.com/victronenergy/venus-grafana/commit/421233150b25e6d37907924472ae4eabce89853c))

## [1.6.1](https://github.com/victronenergy/venus-grafana/compare/1.6.0...1.6.1) (2025-09-16)


### Bug Fixes

* bump grafana docker image from 11.6.1 to 11.6.2 ([3b081c7](https://github.com/victronenergy/venus-grafana/commit/3b081c782708d454a5bec4253b63a33676099cda))
* bump grafana docker image from 11.6.2 to 11.6.2-security-01 ([35f82c0](https://github.com/victronenergy/venus-grafana/commit/35f82c0da078c2084283e71788d9370e5ddbd424))
* bump grafana docker image from 11.6.2-security-01 to 11.6.3 ([5143d74](https://github.com/victronenergy/venus-grafana/commit/5143d740b51c7e2a7bbac636519b4aba29defa2b))
* bump grafana docker image from 11.6.3 to 11.6.3-security-01 ([ccecc77](https://github.com/victronenergy/venus-grafana/commit/ccecc77c2adc44a9061eb3e827761c4802194bfa))
* bump grafana docker image from 11.6.3-security-01 to 12.1.0 ([08177ed](https://github.com/victronenergy/venus-grafana/commit/08177ed26310702c8ddbde4d10daf279263e4029))
* bump grafana docker image from 12.1.0 to 12.1.1 ([4540854](https://github.com/victronenergy/venus-grafana/commit/45408549f790115f01d3a92b519c57590506c200))

# [1.6.0](https://github.com/victronenergy/venus-grafana/compare/1.5.0...1.6.0) (2025-05-13)


### Features

* bump grafana docker image from 11.5.2 to 11.6.1 ([ddf6eb9](https://github.com/victronenergy/venus-grafana/commit/ddf6eb9c86ae47ad19cac3bb7c4df8d25dba7b10))
* bump venus-grafana, venus-influx-loader to 1.6 ([85b79fa](https://github.com/victronenergy/venus-grafana/commit/85b79fa8ba93e8189257d626fb3edefd17057f13))

# [1.5.0](https://github.com/victronenergy/venus-grafana/compare/1.4.0...1.5.0) (2025-03-12)


### Bug Fixes

* Update README.md with new community link ([#38](https://github.com/victronenergy/venus-grafana/issues/38)) ([e963293](https://github.com/victronenergy/venus-grafana/commit/e9632930c7f65aa78e03702bfcd3ff4a063267e0))


### Features

* bump grafana docker image from 11.4.0 to 11.5.1 ([b11df44](https://github.com/victronenergy/venus-grafana/commit/b11df44f87baf4a6e171bd2c5696bf039c29d0ee))
* bump grafana docker image from 11.5.1 to 11.5.2 ([78dee73](https://github.com/victronenergy/venus-grafana/commit/78dee73eed4611cfb8e9443beb36dfb8bd2def7c))
* bump venus-grafana, venus-influx-loader to 1.5 ([0c5029f](https://github.com/victronenergy/venus-grafana/commit/0c5029f54fb0666d75134319bb68b534ab415e17))

# [1.4.0](https://github.com/victronenergy/venus-grafana/compare/1.3.1...1.4.0) (2024-12-16)


### Bug Fixes

* bump grafana docker image from 11.3.1 to 11.4.0 ([1a49f6f](https://github.com/victronenergy/venus-grafana/commit/1a49f6f4b9d8302504a07d4a679a50c2efd90961))
* bump grafana docker image from11.3.0-security-01 to 11.3.1 ([0d26c16](https://github.com/victronenergy/venus-grafana/commit/0d26c160130654817f9e14e0730126e8313255f7))


### Features

* bump venus-grafana, venus-influx-loader to 1.4 ([60b7802](https://github.com/victronenergy/venus-grafana/commit/60b7802295b882a6ae9e41f19758651f7ee57995))

## [1.3.1](https://github.com/victronenergy/venus-grafana/compare/1.3.0...1.3.1) (2024-11-13)


### Bug Fixes

* bump grafana docker image from 11.3.0 to 11.3.0-security-01 ([54be913](https://github.com/victronenergy/venus-grafana/commit/54be913167df953982f4a398be5b6d2551491ae2))

# [1.3.0](https://github.com/victronenergy/venus-grafana/compare/1.2.0...1.3.0) (2024-11-12)


### Features

* bump venus-influx-loader, venus-grafana from 1.2 to 1.3 ([c4b970e](https://github.com/victronenergy/venus-grafana/commit/c4b970ecb70d86aa4cb88e44a9409381d1062c45))
* Display `$VIL_PUBLIC_URL` on `welcome.json` dashboard ([cd645ef](https://github.com/victronenergy/venus-grafana/commit/cd645ef7fede7660cbb4e57004c89ddef571e39a))

# [1.2.0](https://github.com/victronenergy/venus-grafana/compare/1.1.1...1.2.0) (2024-09-13)


### Features

* **examples:** bump victronenergy/venus-influx-loader from 1.1 to 1.2 ([d262194](https://github.com/victronenergy/venus-grafana/commit/d262194d6997b5d66edc5b30db90b6b37df0969c))

## [1.1.1](https://github.com/victronenergy/venus-grafana/compare/1.1.0...1.1.1) (2024-09-13)


### Bug Fixes

* **examples:** use maj.min version tag for docker images ([13ed40c](https://github.com/victronenergy/venus-grafana/commit/13ed40cf3b034a3d7288d6b62c3fe121184b0713))
* **examples:** use properly tagged docker images in example compose files ([6c5458b](https://github.com/victronenergy/venus-grafana/commit/6c5458b435e43acda554a8cad8efa62e264c3775))

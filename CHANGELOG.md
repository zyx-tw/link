# Changelog

## [0.1.0](https://github.com/zyx-tw/link/compare/v0.0.1...v0.1.0) (2026-12-21)


### Features

* **layout:** the zyx.tw frame standard from ui.zyx.tw ([#13](https://github.com/zyx-tw/link/issues/13)) ([03c00e0](https://github.com/zyx-tw/link/commit/03c00e0c5886d7fa5d5cf3f15718431921d3187e))


### Bug fixes

* **deps:** update next to 16.4.6 ([#15](https://github.com/zyx-tw/link/issues/15)) ([58dc1a7](https://github.com/zyx-tw/link/commit/58dc1a75803caf89ac2e7008d4cf27033d046dc0))

## [0.0.1](https://github.com/zyx-tw/link/compare/v0.0.1...v0.0.1) (2026-12-10)


### Features

* add apps/time, link, temp, md + Projects section ([242141f](https://github.com/zyx-tw/link/commit/242141f8750b5e6a96a5f6418ef1ade35e31e94d))
* default owned sites to Traditional Chinese with shared language selection ([#89](https://github.com/zyx-tw/link/issues/89)) ([66e0083](https://github.com/zyx-tw/link/commit/66e0083410f56b3ca1464844612272798ada9557))
* full SEO sweep across web / things / temp / link / time / good ([888bf37](https://github.com/zyx-tw/link/commit/888bf37a390d5dcd8a32eee4e11b06142fbc98b5))
* **observability:** wire apps to Sensorium via shared @workspace/otel package ([#11](https://github.com/zyx-tw/link/issues/11)) ([8223b1a](https://github.com/zyx-tw/link/commit/8223b1a8134127d44e5c34db3074ffed0b85c4c2))
* **og:** every app shares one black-bg / white-zyx-shape OG image ([e825e33](https://github.com/zyx-tw/link/commit/e825e33b963e3a29e19c75036a4db381cd329e96))
* one icon for every zyx.tw app ([#242](https://github.com/zyx-tw/link/issues/242)) ([28ebcca](https://github.com/zyx-tw/link/commit/28ebccad99520d7d1f9cd4978a2b000f16b26f44))
* one Privacy and one Terms for every zyx.tw site ([#57](https://github.com/zyx-tw/link/issues/57)) ([7972f03](https://github.com/zyx-tw/link/commit/7972f032503f5fdb94a184a5843ebd28e43af387))
* prefix supabase tables with their owning app and create the schemas on supabase.zyx.tw ([3c35603](https://github.com/zyx-tw/link/commit/3c3560371f77a9d2376efcc1588e9fbe569c7a24))
* run every zyx.tw app as a container on spawner ([#142](https://github.com/zyx-tw/link/issues/142)) ([61d6061](https://github.com/zyx-tw/link/commit/61d6061fa0180c746181290219306de5bbbf681d))
* **seo:** descriptive titles, crawlable headings, and a private 1909 ([#60](https://github.com/zyx-tw/link/issues/60)) ([fd89d31](https://github.com/zyx-tw/link/commit/fd89d317572e38fbbb2e0bfd2d86c6a553da4df6))
* **ui:** adopt stock radius, Inter with Noto Sans JP and TC, dark default ([#41](https://github.com/zyx-tw/link/issues/41)) ([3a125a2](https://github.com/zyx-tw/link/commit/3a125a27b37b9ad5ca34d24c796135ae8ac6e54a))
* **ui:** corners and page motion without Next.js ([#216](https://github.com/zyx-tw/link/issues/216)) ([a9109bf](https://github.com/zyx-tw/link/commit/a9109bfef4d6d994d7318c7789a54cd6d89a6718))
* **ui:** draw windows and fields with glyph frames ([#145](https://github.com/zyx-tw/link/issues/145)) ([1f2bce2](https://github.com/zyx-tw/link/commit/1f2bce2e3e3a5d34189b3a9ec34c10212db2c9cc))
* **ui:** make the terminal look the design system of every app ([#140](https://github.com/zyx-tw/link/issues/140)) ([af1d574](https://github.com/zyx-tw/link/commit/af1d574ff6e065918407ab23859246455b770d7a))
* **ui:** one four-corner frame for every zyx.tw app ([#48](https://github.com/zyx-tw/link/issues/48)) ([41217b1](https://github.com/zyx-tw/link/commit/41217b13006b425dd992cf373d0dae93ff1b99f1))
* **ui:** pixel loaders: Spinner, Progress and a pixel Skeleton ([#213](https://github.com/zyx-tw/link/issues/213)) ([37b1422](https://github.com/zyx-tw/link/commit/37b1422d5c9f29847a55bed7e99f3de46c3999df))


### Bug fixes

* **a11y:** name the link and temp controls ([#31](https://github.com/zyx-tw/link/issues/31)) ([a3fc560](https://github.com/zyx-tw/link/commit/a3fc560f5cebd1a0ef0f84c04a5c1968ef3dd103))
* current corners (breadcrumb on phones) ([#6](https://github.com/zyx-tw/link/issues/6)) ([b69f5ff](https://github.com/zyx-tw/link/commit/b69f5ff7c65b99714bc57ec40848259cd9667978))
* encapsulate TooltipProvider inside Header and Footer ([56ccf01](https://github.com/zyx-tw/link/commit/56ccf017160028de7fcd8dad8eee24e27978d11f))
* **link:** answer bad action POSTs in the proxy and stop logging them as errors ([#241](https://github.com/zyx-tw/link/issues/241)) ([84e6c91](https://github.com/zyx-tw/link/commit/84e6c91b7b1e16aa4deed7470f0f911a2551e322))
* **link:** answer POST / without Next-Action with 405 ([#203](https://github.com/zyx-tw/link/issues/203)) ([e3dd029](https://github.com/zyx-tw/link/commit/e3dd029657e45b757d02f69888ce7d033fcc7dd8))
* **security:** update Next.js to 16.4.3 ([#121](https://github.com/zyx-tw/link/issues/121)) ([dfefb09](https://github.com/zyx-tw/link/commit/dfefb09a4e89f50681213a81bed934a48dff6a24))
* **seo:** clean 404 heads on the tool apps and share images on every www page ([#61](https://github.com/zyx-tw/link/issues/61)) ([b30a83b](https://github.com/zyx-tw/link/commit/b30a83b48229ff0f78eb6bc290d72f0de1597d0f))
* **theme:** enforce 80/24/16/14px typography ([#77](https://github.com/zyx-tw/link/issues/77)) ([303ef28](https://github.com/zyx-tw/link/commit/303ef2804fdbbec4b7db9b1eddbbe802b1573568))
* **theme:** whiter page background ([#3](https://github.com/zyx-tw/link/issues/3)) ([bc18a93](https://github.com/zyx-tw/link/commit/bc18a937bffe012972811dab75a0b53ed800e4b0))
* **ui:** cn keeps the type scale next to a text color ([#106](https://github.com/zyx-tw/link/issues/106)) ([c3c5051](https://github.com/zyx-tw/link/commit/c3c50510fb17a8de9dead9f0e6039d998c647e30))
* **ui:** every site names itself after the mark, and nav brackets hang outside ([#239](https://github.com/zyx-tw/link/issues/239)) ([d50da1a](https://github.com/zyx-tw/link/commit/d50da1ab8e2fbdfe088e933954145874e31e77f7))


### Continuous integration

* align with the house repo standard ([#7](https://github.com/zyx-tw/link/issues/7)) ([d260890](https://github.com/zyx-tw/link/commit/d2608901937a37ca11d82c74f4da54a2f5fedd5f))

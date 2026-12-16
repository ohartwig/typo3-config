## [5.19.4](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.19.3...v5.19.4) (2026-12-16)

### :bug: Fixes

* **session:** sessionLifetime follows the TYPO3 session timeout ([f11ac44](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/f11ac44fe957cad16da2676fd6083dc85b93a7f6))

## [5.19.3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.19.2...v5.19.3) (2026-12-14)

### :bug: Fixes

* **deps:** update dependency composer/installers to ^2.4.0 [security] ([5bd28a9](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/5bd28a9fbc504caac5bdc1c2908861a3827d2d4e))

### :repeat: Chores

* **deps:** update lefthook hook images ([6da4c37](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/6da4c372f4ee00f362aebc4b71d6bd1582e3ef3e))

## [5.19.2](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.19.1...v5.19.2) (2026-12-11)

### :repeat: Chores

* **deps:** update dependency php-mock/php-mock-phpunit to ^2.17.0 ([9a1f337](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/9a1f337dadd056bd2654e80ec96b96f2ec75f27c))
* **deps:** update lefthook hook images ([259019d](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/259019df4a58cc7830b5576ce946c9a34749e603))

## [5.19.1](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.19.0...v5.19.1) (2026-12-02)

### :repeat: Chores

* **deps:** update dependency mfc/oauth2 to ^4.4.2 ([182ae8e](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/182ae8e26a7ec297a7acbd0c98a939455ba6767c))

## [5.19.0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.18.2...v5.19.0) (2026-12-02)

### :sparkles: Features

* **caching:** move the extension caches that use the database into valkey ([8523058](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/8523058d7a174ce089520e25236f8d6042d5fbe3))

## [5.18.2](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.18.1...v5.18.2) (2026-12-02)

### :bug: Fixes

* **oauth2:** pass the PasswordHashFactory that mfc/oauth2 4.4.1 requires ([ced8815](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/ced8815bd9ec1483698e7dee1d2101f4cc14c52d))

### :repeat: Chores

* **deps:** update lefthook hook images ([e6934d0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/e6934d0a16335413708f472f002bf692eddffccc))

## [5.18.1](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.18.0...v5.18.1) (2026-11-25)

### :repeat: Chores

* **deps:** update dependency ergebnis/composer-normalize to ^2.59.0 ([71fd04e](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/71fd04e52a2075fb964ea19d6aed71af5bb58a7d))

## [5.18.0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.17.3...v5.18.0) (2026-11-25)

### :sparkles: Features

* **logging:** send warnings and auth audit events to stderr ([95ba35d](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/95ba35d147039858d16d281c7ea6661fcbb2e268))

### :repeat: Chores

* **deps:** update lefthook hook images ([c9abd8d](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/c9abd8d0c43fbb103a396bf29c689d02be5c9bf8))

## [5.17.3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.17.2...v5.17.3) (2026-11-20)

### :repeat: Chores

* **deps:** update dependency ergebnis/composer-normalize to ^2.58.0 ([bda5ddd](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/bda5ddd373d48ded9f51b339cb251ce578cf83f7))

## [5.17.2](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.17.1...v5.17.2) (2026-11-17)

### :bug: Fixes

* **security:** kill the escaped mutant and the dead README link ([c126382](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/c126382356e8cda66e883f9fb7bbf263b336c317))
* **security:** declare restrictDashboardRssHosts in ConfigInterface ([5ec57ed](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/5ec57ed506f6482348da9a920a6b9f2f4d3cfc9a))
* **security:** deny dashboard RSS widget hosts by default ([8d2bdaa](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/8d2bdaaf91fbf7880ef7cf84b27dc39c3ecc1645))

## [5.17.1](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.17.0...v5.17.1) (2026-11-17)

### :bug: Fixes

* **composer:** point homepage at the package page ([acfa82d](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/acfa82d8b354a1530859ca83019dd74ee3ab4020))

### :repeat: Chores

* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.246-8.5 ([da18733](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/da18733ec2405f719bf4f9fa3d112cb7dd6f7b9b))

## [5.17.0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.16.0...v5.17.0) (2026-11-14)

### :sparkles: Features

* **secrets:** resolve through moselwal/secret-resolver when it is installed ([e43b827](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/e43b8275ffdefb3e6fab05be701f3cade3dbcecd))

### :bug: Fixes

* **tests:** keep the secret-resolver stub out of composer's class scan ([a629189](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/a629189e8b122c6dfa554e40bb7b6d746d6593e3))
* normalized composer.json, stub outside the psr-4 scan ([a2f1460](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/a2f14602e71ba25146dad011225e04871ec3e202))

## [5.16.0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.15.0...v5.16.0) (2026-11-14)

### :sparkles: Features

* **secrets:** ask the broker only for the names it serves ([ed526bf](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/ed526bf77ae2c08eee766a5c3a44d103dfe700fe))

## [5.15.0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.14.3...v5.15.0) (2026-11-14)

### :sparkles: Features

* **secrets:** ask the pod's secret broker first ([302aeb2](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/302aeb22a7d133ec74359c32d321269ef2684fa7))

## [5.14.3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.14.2...v5.14.3) (2026-11-14)

### :repeat: Chores

* **deps:** update dependency ergebnis/composer-normalize to ^2.57.0 ([3f67836](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/3f67836bb4c234968dbd0c9aba4773a5175cf41a))

## [5.14.2](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.14.1...v5.14.2) (2026-11-13)

### :bug: Fixes

* **caching:** bound the KeyValue cache and lock connection timeouts ([be3b97e](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/be3b97e951e6b0c0efaba57bb01cf5e39d44796b))

## [5.14.1](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.14.0...v5.14.1) (2026-11-12)

### :repeat: Chores

* **deps:** update dependency ergebnis/composer-normalize to ^2.56.1 ([78f443a](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/78f443ad0247c28dfbf4eab97e3a790c3eb278a1))

## [5.14.0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.13.0...v5.14.0) (2026-11-10)

### :sparkles: Features

* **caching:** forward CLUSTER_CACHE_PHP_VERIFY_MEMO to the cluster file backend ([acbf742](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/acbf742dc1c9c8cb575f7d51c9f6e02d0af67d19))

## [5.13.0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.12.3...v5.13.0) (2026-11-10)

### :sparkles: Features

* **caching:** put the koh/typo3-fal-s3 metadata cache on the KeyValue store ([6b86490](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/6b86490785f3a08aa7edda1c845af7ea8d933337))

## [5.12.3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.12.2...v5.12.3) (2026-11-10)

### :bug: Fixes

* **oauth2:** carry the resolved GitLab login over to authUser() ([3fd4f8a](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/3fd4f8a867935f00bc3f2695c9f5702ffc91bd92))

### :repeat: Chores

* **repo-templates:** sync ([09a09c3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/09a09c388cd964d6f904844e75e811adadf6c5b3))

## [5.12.2](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.12.1...v5.12.2) (2026-11-09)

### :bug: Fixes

* **config:** make useShorterCacheLifetime an explicit no-op, deprecated ([5da699b](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/5da699b963be5a2843313b1d6555569632902557))

### :repeat: Chores

* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.173-8.5 ([c95ac01](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/c95ac01925917987af9f3b81b5b0cd80706a6eeb))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.172-8.5 ([301125a](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/301125a2794a44293acbad87f33b98f97726e226))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.171-8.5 ([44f9c9c](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/44f9c9c8427ed4a942b9c86fafcaea92adac285b))

## [5.12.1](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.11.6...v5.12.1) (2026-11-08)

### :sparkles: Features

* **cache:** switch on the cluster cache metadata memo by environment ([ad40877](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/ad4087725fc9756b617a318544b455f33f45dcbc))

### :bug: Fixes

* **security:** keep customer namespaces out of the public mirror ([754f26b](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/754f26bce72b2a31eb43c1d3cb9f740327f87713))

### :repeat: Chores

* **repo-templates:** sync ([95f19af](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/95f19af2e6ea9eb480f016cac09b376bcf73b2b0))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.150-8.5 ([354e7a3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/354e7a38ea589eea8be3395f9576a4a6598f9944))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.149-8.5 ([f9d9c2b](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/f9d9c2b5050f1345dbecd60f23e11ccd4a56e6c9))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.148-8.5 ([959e8ee](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/959e8eea40f44894d1a0e01c338ac1a2f6466911))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.147-8.5 ([dbb8a29](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/dbb8a29842b087b5ea1610c955db31a7c35a49cc))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.146-8.5 ([999d111](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/999d11193f517356dfa901699746d11aefc594ee))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.144-8.5 ([a0e543a](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/a0e543af15f163fc6fb9439b20e3a00390a524d1))

## [5.12.0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.11.6...v5.12.0) (2026-11-08)

### :sparkles: Features

* **cache:** switch on the cluster cache metadata memo by environment ([ad40877](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/ad4087725fc9756b617a318544b455f33f45dcbc))

### :repeat: Chores

* **repo-templates:** sync ([95f19af](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/95f19af2e6ea9eb480f016cac09b376bcf73b2b0))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.150-8.5 ([354e7a3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/354e7a38ea589eea8be3395f9576a4a6598f9944))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.149-8.5 ([f9d9c2b](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/f9d9c2b5050f1345dbecd60f23e11ccd4a56e6c9))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.148-8.5 ([959e8ee](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/959e8eea40f44894d1a0e01c338ac1a2f6466911))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.147-8.5 ([dbb8a29](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/dbb8a29842b087b5ea1610c955db31a7c35a49cc))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.146-8.5 ([999d111](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/999d11193f517356dfa901699746d11aefc594ee))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.144-8.5 ([a0e543a](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/a0e543af15f163fc6fb9439b20e3a00390a524d1))

## [5.11.6](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.10.3...v5.11.6) (2026-11-07)

### :sparkles: Features

* **oauth2:** decide GitLab backend access from a group, without read_api ([4c00e79](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/4c00e79ce7cc2819fc29c02d35edc5571ced4b96))

### :repeat: Chores

* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.143-8.5 ([278f67d](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/278f67d99a99e8a7d672891dfac8c0691edf87b7))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.142-8.5 ([23e8c26](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/23e8c26f931afcce439bce2c079c74620b0a30c3))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.139-8.5 ([935eca9](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/935eca9445f8fb52a75e57bab43fef1828b39142))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.138-8.5 ([978a1b3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/978a1b310d765394a572764069277f66ab1228dd))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.137-8.5 ([dc6adcc](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/dc6adcc421954d79f753aadec34e757a59b58941))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.136-8.5 ([3f14cd3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/3f14cd346696b2fc6c6b71534b35460b1348a8cf))
* **repo-templates:** sync ([eceb40c](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/eceb40ce18d55d43d72840a7a658fc8ceca2735d))

## [5.11.5](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.10.3...v5.11.5) (2026-11-06)

### :sparkles: Features

* **oauth2:** decide GitLab backend access from a group, without read_api ([4c00e79](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/4c00e79ce7cc2819fc29c02d35edc5571ced4b96))

### :repeat: Chores

* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.142-8.5 ([23e8c26](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/23e8c26f931afcce439bce2c079c74620b0a30c3))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.139-8.5 ([935eca9](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/935eca9445f8fb52a75e57bab43fef1828b39142))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.138-8.5 ([978a1b3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/978a1b310d765394a572764069277f66ab1228dd))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.137-8.5 ([dc6adcc](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/dc6adcc421954d79f753aadec34e757a59b58941))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.136-8.5 ([3f14cd3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/3f14cd346696b2fc6c6b71534b35460b1348a8cf))
* **repo-templates:** sync ([eceb40c](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/eceb40ce18d55d43d72840a7a658fc8ceca2735d))

## [5.11.4](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.10.3...v5.11.4) (2026-11-06)

### :sparkles: Features

* **oauth2:** decide GitLab backend access from a group, without read_api ([4c00e79](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/4c00e79ce7cc2819fc29c02d35edc5571ced4b96))

### :repeat: Chores

* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.138-8.5 ([978a1b3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/978a1b310d765394a572764069277f66ab1228dd))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.137-8.5 ([dc6adcc](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/dc6adcc421954d79f753aadec34e757a59b58941))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.136-8.5 ([3f14cd3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/3f14cd346696b2fc6c6b71534b35460b1348a8cf))
* **repo-templates:** sync ([eceb40c](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/eceb40ce18d55d43d72840a7a658fc8ceca2735d))

## [5.11.3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.10.3...v5.11.3) (2026-11-06)

### :sparkles: Features

* **oauth2:** decide GitLab backend access from a group, without read_api ([4c00e79](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/4c00e79ce7cc2819fc29c02d35edc5571ced4b96))

### :repeat: Chores

* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.137-8.5 ([dc6adcc](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/dc6adcc421954d79f753aadec34e757a59b58941))
* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.136-8.5 ([3f14cd3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/3f14cd346696b2fc6c6b71534b35460b1348a8cf))
* **repo-templates:** sync ([eceb40c](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/eceb40ce18d55d43d72840a7a658fc8ceca2735d))

## [5.11.2](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.10.3...v5.11.2) (2026-11-06)

### :sparkles: Features

* **oauth2:** decide GitLab backend access from a group, without read_api ([4c00e79](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/4c00e79ce7cc2819fc29c02d35edc5571ced4b96))

### :repeat: Chores

* **deps:** update dependency registry.ole-hartwig.eu/devops/images/franken-php/ci to v3.2.136-8.5 ([3f14cd3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/3f14cd346696b2fc6c6b71534b35460b1348a8cf))
* **repo-templates:** sync ([eceb40c](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/eceb40ce18d55d43d72840a7a658fc8ceca2735d))

## [5.11.1](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.10.3...v5.11.1) (2026-11-05)

### :sparkles: Features

* **oauth2:** decide GitLab backend access from a group, without read_api ([4c00e79](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/4c00e79ce7cc2819fc29c02d35edc5571ced4b96))

### :repeat: Chores

* **repo-templates:** sync ([eceb40c](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/eceb40ce18d55d43d72840a7a658fc8ceca2735d))

## [5.11.0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.10.3...v5.11.0) (2026-11-05)

### :sparkles: Features

* **oauth2:** decide GitLab backend access from a group, without read_api ([4c00e79](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/4c00e79ce7cc2819fc29c02d35edc5571ced4b96))

## [5.10.3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.10.2...v5.10.3) (2026-11-05)

### :bug: Fixes

* **test:** make test:infection start under PHPUnit 13 ([ed103a0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/ed103a085edaa8c26ef9217fabc4c1a10bc49188))

## [5.10.2](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.10.1...v5.10.2) (2026-11-04)

### :bug: Fixes

* **security:** AUD-053 F01 — replace customer identifiers with placeholders ([009466f](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/009466fa733edc071fd1387e77140d67c835a662))

### :white_check_mark: Tests

* **security:** AUD-053 F01 — fix the hygiene test namespace (PSR-4) ([2479b1f](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/2479b1f8ab932c11d416e06b369d9863946ec2d0))
* **security:** AUD-053 F01 — add the customer-name hygiene test ([511a859](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/511a85978d00420af4dbbef8a8ba42e4e2dc6d3f))

### :repeat: Chores

* **deps:** update dependency ergebnis/composer-normalize to ^2.56.0 ([e821f08](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/e821f08536e645b790efad6a61778507ddda7757))

## [5.10.1](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.10.0...v5.10.1) (2026-10-30)

### :repeat: Chores

* **deps:** update dependency mfc/oauth2 to ^4.4.0 ([637f830](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/637f830271d5870078992cd94dcc2e653dac7bf8))

## [5.10.0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.9.5...v5.10.0) (2026-10-28)

### :sparkles: Features

* **oauth2:** re-apply GitLab rights on every backend login by default ([3db74c9](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/3db74c9678abeafe574d774d1741df48abbe36df))

### :bug: Fixes

* **oauth2:** link GitLab backend logins by GitLab user id only ([df7768f](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/df7768fd82ba6656c55e3897df287c4e85d7d359))

## [5.9.5](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.9.4...v5.9.5) (2026-10-26)

### :bug: Fixes

* **deps:** update dependency php to ^8.5.12 ([437e250](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/437e2508b7e5b5bb903db63456058920782fc310))

### :repeat: Chores

* **deps:** update dependency davidanson/markdownlint-cli2 to v0.24.0 ([33f8b1a](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/33f8b1a4c5a42c30ee8669161090948a6274749d))

## [5.9.4](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.9.3...v5.9.4) (2026-10-16)

### :repeat: Chores

* **repo-templates:** sync ([5eb5635](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/5eb56351157267df289468f918e9bb41604f4171))

## [5.9.3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.9.2...v5.9.3) (2026-10-05)

### :repeat: Chores

* **repo-templates:** sync ([019a95b](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/019a95b7b04011fe6c712ab902d37e8df8788ed6))

## [5.9.2](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.9.1...v5.9.2) (2026-10-03)

### :repeat: Chores

* **deps:** update dependency php-mock/php-mock-phpunit to ^2.16.0 ([866f93e](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/866f93e7d6e317bdc349ba4ff6589a5fe721b8c0))

## [5.9.1](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.9.0...v5.9.1) (2026-10-03)

### :repeat: Continuous Integrations

* follow composed-default-pipelines on the rolling major tag ([438b8e8](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/438b8e81b73591f48235bdd0fd115eb6c9f0b471))
* **deps:** update dependency devops/ci-cd-components/composed-default-pipelines to v2.21.18 ([8c2c213](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/8c2c2134184a07b0020d628f6d32b06678efa3d9))
* **deps:** update dependency devops/ci-cd-components/composed-default-pipelines to v2.21.17 ([6b6dc8d](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/6b6dc8d8a80af073fe6222eb909b093428eb2bb5))
* **deps:** update dependency devops/ci-cd-components/composed-default-pipelines to v2.21.11 ([4973c27](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/4973c27a5dfc457e2590d90fcbfa25c1b36cd087))
* **deps:** update dependency devops/ci-cd-components/composed-default-pipelines to v2.21.10 ([f62d760](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/f62d760f304fa06bc48addd774c0ab499ea911cd))
* **deps:** update dependency devops/ci-cd-components/composed-default-pipelines to v2.21.9 ([89aa629](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/89aa62998bb3f882de5ce4375f4b63896ac92018))

### :repeat: Chores

* **repo-templates:** sync ([962da15](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/962da155f9afa30ed62d16a857183f98d205b281))

## [5.9.0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.8.12...v5.9.0) (2026-09-28)

### :sparkles: Features

* **license:** relicense the package under GPL-2.0-or-later ([9847541](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/9847541fee3ef6679cd44a36a85117b4dfc6eff4))

### :repeat: Continuous Integrations

* **deps:** update dependency devops/ci-cd-components/composed-default-pipelines to v2.21.3 ([d7bc406](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/d7bc406c5c78a68767d07295c99139f72fd1d3fd))
* **deps:** update dependency devops/ci-cd-components/composed-default-pipelines to v2.21.2 ([482aa11](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/482aa113ed6da0ce9b31904d45efe0de38e7d0ef))

### :repeat: Chores

* **deps:** update dependency devops/ci-cd-components/composed-default-pipelines to v2.21.1 ([17de3dc](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/17de3dcfeea11b1eef6113c434a8fa62bb2d4255))

### :scroll: Licence

The licence changed from MIT to GPL-2.0-or-later as of v5.9.0; earlier releases remain available under MIT.

## [5.8.12](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.8.11...v5.8.12) (2026-09-28)

### :memo: Documentation

* give the shell examples in CONTRIBUTING.md a language ([ac3319f](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/ac3319fa96f1c880e490f7f4e4fe78dc902139ba))
* add full licence text, contribution guide and code of conduct ([bcc4538](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/bcc453862b3acab3454a8b36aa5d3726e8cefb18))

### :repeat: Chores

* **ci:** restore the GitHub mirror on release tags ([187ac32](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/187ac32faff9198ce2202b6d2a138cd13556218f))
* point package metadata at the public GitHub repository ([e62b36e](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/e62b36ee23f1e39081a3c439c21cb1d2d22dd250))
* **deps:** update dependency mstruebing/editorconfig-checker to v3.11.3 ([13c1d0e](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/13c1d0e2f73c5700ce71c2439abeaa82e08d60d8))
* **deps:** update dependency davidanson/markdownlint-cli2 to v0.23.3 ([9b67d07](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/9b67d078a42ed0d037c65b0ce682861f85513de9))

## [5.8.11](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.8.10...v5.8.11) (2026-09-26)

### :bug: Fixes

* **deps:** update dependency php to ^8.5.11 ([de34bed](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/de34bed1dc1530b2c6cd7daa17aa5fe013a820c2))

## [5.8.10](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.8.9...v5.8.10) (2026-09-25)

### :repeat: Chores

* **deps:** update dependency ergebnis/composer-normalize to ^2.54.0 ([7c0d19a](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/7c0d19a6543af74858b1a6cf90ca0b012cba839f))

## [5.8.9](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.8.8...v5.8.9) (2026-09-17)

### :bug: Fixes

* **deps:** update dependency composer/installers to ^2.3.0 ([49d4c30](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/49d4c30c04261a2553c354197b611259f828215d))

### :repeat: Continuous Integrations

* release with yasrt ([5eb9baf](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/5eb9baf002f0e8b454cc094935d43b974caf7dff))

### :repeat: Chores

* **deps:** update dependency mfc/oauth2 to ^4.3.0 ([bcacb2e](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/bcacb2e057dcbb211bdf72f0a44d10024f977a8e))

## [5.8.8](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.8.7...v5.8.8) (2026-09-10)

### :repeat: Chores

* **deps:** update dependency ergebnis/composer-normalize to ^2.53.0 ([74d8d76](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/74d8d76731e6bd1078b9c202a1048b33cbe6fcb8))

## [5.8.7](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.8.6...v5.8.7) (2026-09-08)

### :bug: Fixes

* **config-loader:** Cache-Key um TYPO3__*-Fingerprint erweitern ([2362b31](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/2362b3108f270b7a3f2579a350c0885da454bbeb))

### :repeat: Chores

* **deps:** update dependency devops/ci-cd-components/composed-default-pipelines to v2 ([9747119](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/974711983cf6117a1979326da328c382d611d599))

## [5.8.6](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.8.5...v5.8.6) (2026-09-03)

### :bug: Fixes

* **database:** auch die Datenbankverbindung faellt nicht mehr auf Klartext zurueck ([241074f](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/241074ffd28639dd4a8c459f6886058209ca0a92))
* **keyvalue:** kein stiller Rueckfall auf Klartext bei der Cache-Verbindung ([3b88837](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/3b88837390705e87a320d03a18035cd08bb97179))

## [5.8.5](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.8.4...v5.8.5) (2026-09-03)

### :repeat: Chores

* **repo-templates:** sync ([a0a8fd4](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/a0a8fd448546a844755dc1b4bddddca7d6666e38))

## [5.8.4](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.8.3...v5.8.4) (2026-09-02)

### :bug: Fixes

* **deps:** update dependency php to ^8.5.10 ([c5ea578](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/c5ea578cb5ce75a01a5f181f4c6a4bf4e974d255))

### :repeat: Chores

* **ci:** Coverage ueber Eingaben statt ueber Job-Overrides ([95661ca](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/95661caa5f8d1ecbf23743f32ccce2924f9f8555))

## [5.8.3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.8.2...v5.8.3) (2026-09-01)

### :bug: Fixes

* **ci:** Infection die Coverage des Unit-Jobs weiterreichen ([4fed0ca](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/4fed0ca14f0232340c3cf340f710a5e0180616ea))

## [5.8.2](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.8.1...v5.8.2) (2026-08-31)

### :bug: Fixes

* **logging:** nach stderr statt in Dateien, die niemand liest ([999aabb](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/999aabb25b5e2ce0cf3e22b6e578cf55e3affad7))

## [5.8.1](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.8.0...v5.8.1) (2026-08-30)

### :bug: Fixes

* **login:** den GitLab-Rueckweg auf einen Pfad legen, den es gibt ([bb734ce](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/bb734ceeb3df6e4e53818e540c8ea9a83ad91cf0))

## [5.8.0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.7.7...v5.8.0) (2026-08-28)

### :sparkles: Features

* **login:** wire GitLab as an OAuth2 login provider for the backend ([df22b7f](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/df22b7fea72aa19a341ebd9749714b0222fb6068))

## [5.7.7](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.7.6...v5.7.7) (2026-08-22)

### :bug: Fixes

* **tests:** MailTransportTest disarmed the function mocks in two other files ([7d26645](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/7d26645497daab6e9aaabd488e166c672b9ea45f))

## [5.7.6](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.7.5...v5.7.6) (2026-08-22)

### :bug: Fixes

* **mail:** a DSN that is set and never read is worse than no DSN ([61b96f2](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/61b96f2e5cb339e85a35f5e0029bdb4f55c3f718))

## [5.7.5](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.7.4...v5.7.5) (2026-08-15)

### :repeat: Chores

* **ci:** drop the local .releaserc.yml, which was overriding the preset ([48a2074](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/48a20741eb634d8f0887c3bdef430eb2cb5d2f97))

## [5.7.4](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.7.3...v5.7.4) (2026-08-15)


### Bug Fixes

* **deps:** update dependency php to ^8.5.9 ([a7513d2](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/a7513d255204c6fe2536f781f56000b6a17609ff))

## [5.7.3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.7.2...v5.7.3) (2026-08-15)


### Bug Fixes

* **tests:** order tests by dependency and chance, never by defects ([626f17a](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/626f17adf5bbeb089f7c74d71b8f70a0501657ef))

## [5.7.2](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.7.1...v5.7.2) (2026-08-14)


### Bug Fixes

* allow the infection extension installer plugin ([b695d5f](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/b695d5f409a92cee21a3297e66b581698d0ede7d))
* **ci:** point at the current hosts ([2e2a7ef](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/2e2a7ef3ce067ea802845534416824b81e70082b))

## [5.7.1](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.7.0...v5.7.1) (2026-08-12)


### Bug Fixes

* **security:** add coding-agent to .gitsigners ([e8d0e9f](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/e8d0e9fa7510babd2e5c9e50b282f7874f18f332))

# [5.7.0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.6.2...v5.7.0) (2026-08-07)


### Features

* **commit-signing:** add .gitsigners + lefthook hint (G-SDLC-002 step 3) ([8c4e2ad](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/8c4e2adfcffa48edc1da6c4fee4b6c51cbaf2101))

## [5.6.2](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.6.1...v5.6.2) (2026-07-29)


### Bug Fixes

* **docs:** point at the handbook repository, not an unreachable domain ([1209141](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/1209141c12db5f686ac4737253772c6ddf34e5b6))

## [5.6.1](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.6.0...v5.6.1) (2026-07-28)


### Bug Fixes

* **preset:** clear the backend HTTPS lock in the development preset ([0150d6f](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/0150d6f9971a29ddb3a505a923ffb5f4ad47a4ff))

# [5.6.0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.5.4...v5.6.0) (2026-07-28)


### Features

* attach the edge request id to every log record ([e79d9c7](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/e79d9c7d2434445d05ae64095e60c2ce0e50381c))

## [5.5.4](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.5.3...v5.5.4) (2026-07-24)


### Bug Fixes

* **ci:** drop github-mirror (no public mirroring for now) ([8624763](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/8624763a4f28824483667bd319006475cf01add6))

## [5.5.3](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.5.2...v5.5.3) (2026-07-24)


### Bug Fixes

* **ci:** adopt github-mirror 1.2.10 (skip mirror when no token) ([8da82f8](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/8da82f875d9e44dcf72c262e1cc59678778cf04a))
* **ci:** github-mirror 1.2.11 (contains skip-if-no-token) ([3196778](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/3196778d314337a589e9552407142596b8777fa6))

## [5.5.2](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.5.1...v5.5.2) (2026-06-10)


### Bug Fixes

* **security:** patch H3 CLI-preset + M7 revproxy default + M8 denylist depth ([033f518](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/033f51844a5e8f63b741927ba8c7e0ac26aa74a8))

## [5.5.1](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.5.0...v5.5.1) (2026-06-08)


### Bug Fixes

* **tests:** migrate [@test](https://git.ole-hartwig.eu/test) annotation to PHPUnit 13 #[Test] attribute ([40361b7](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/40361b79654a85dc25028d697aa36c9bd6e7fbe4))

# [5.5.0](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.4.5...v5.5.0) (2026-06-07)


### Features

* **release:** add develop branch as rc-prerelease channel ([7891f75](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/7891f75665aeb08333ad05c893e4c3e7ae475601))

## [5.4.5](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.4.4...v5.4.5) (2026-06-07)


### Bug Fixes

* **release:** drop [skip ci] from semantic-release commit ([2dae982](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/2dae982f1b87cfaa168ccc1d9aa1876c74e5628e))

## [5.4.4](https://git.ole-hartwig.eu/development/moselwal/typo3-config/compare/v5.4.3...v5.4.4) (2026-06-07)


### Bug Fixes

* **ci:** allow_failure on 9 known-broken component jobs ([c139808](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/c139808796451b4e5d9bce36b3eeca7a24c4d97c))
* composer normalize + require-checker whitelist for transitive symbols ([a0482ab](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/a0482abfa6a585af21d2f338f26a8982a5a73c9e))
* **composer:** add homepage field ([0d05253](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/0d052535ec5e9b9198cd649b7280d4764eb46202))
* **md:** replace bare fenced codeblocks with ```text ([da1c1d5](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/da1c1d57b282e0aab9f1948e4c6c4fe175c7c1ba))
* **md:** scope markdownlint to public surfaces ([674705c](https://git.ole-hartwig.eu/development/moselwal/typo3-config/commit/674705cfde49c4c0573166549bc4a73a8b9c33ba))

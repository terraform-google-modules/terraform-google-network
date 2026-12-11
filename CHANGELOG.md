# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

## [18.4.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v18.3.1...v18.4.0) (2026-12-11)


### Features

* bump module dependencies to Terraform Google Provider V8 ([#731](https://github.com/terraform-google-modules/terraform-google-network/issues/731)) ([2426dda](https://github.com/terraform-google-modules/terraform-google-network/commit/2426dda378fa34169258eeef278065365b570e0f))

## [18.3.1](https://github.com/terraform-google-modules/terraform-google-network/compare/v18.3.0...v18.3.1) (2026-10-08)


### Bug Fixes

* populate null defaultValue in psc-endpoint blueprint metadata ([#719](https://github.com/terraform-google-modules/terraform-google-network/issues/719)) ([9881251](https://github.com/terraform-google-modules/terraform-google-network/commit/98812519345b09d9f2fb2285ce8a1632468d3e22))
* populate null defaultValue in psc-producer blueprint metadata ([#720](https://github.com/terraform-google-modules/terraform-google-network/issues/720)) ([efee00f](https://github.com/terraform-google-modules/terraform-google-network/commit/efee00f843fc3c653639ae11803282977b3eb679))

## [18.3.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v18.2.0...v18.3.0) (2026-09-11)


### Features

* **deps:** Update Terraform Google Provider to v8 ([#713](https://github.com/terraform-google-modules/terraform-google-network/issues/713)) ([5000bed](https://github.com/terraform-google-modules/terraform-google-network/commit/5000bedb16e9cfba74253b54d74089b3fea1d698))


### Bug Fixes

* Update boot disk image from Debian 11 to 13 in example ([#717](https://github.com/terraform-google-modules/terraform-google-network/issues/717)) ([fe85cbf](https://github.com/terraform-google-modules/terraform-google-network/commit/fe85cbfd3bfdb41e4e5155ec1070e5f8033d457d))

## [18.2.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v18.1.2...v18.2.0) (2026-08-27)


### Features

* add support for other Google universes ([#712](https://github.com/terraform-google-modules/terraform-google-network/issues/712)) ([2a9912f](https://github.com/terraform-google-modules/terraform-google-network/commit/2a9912fc0ac01e93bead9894a07801ad3e83a54a))
* New foundation network module ([#665](https://github.com/terraform-google-modules/terraform-google-network/issues/665)) ([bc23eeb](https://github.com/terraform-google-modules/terraform-google-network/commit/bc23eeb097e483f7eaf70f00d267e309921e1f45))

## [18.1.2](https://github.com/terraform-google-modules/terraform-google-network/compare/v18.1.1...v18.1.2) (2026-06-10)


### Bug Fixes

* added dependency in output variable ([#701](https://github.com/terraform-google-modules/terraform-google-network/issues/701)) ([708a488](https://github.com/terraform-google-modules/terraform-google-network/commit/708a48821475027673bca760aa727bf763b890ba))

## [18.1.1](https://github.com/terraform-google-modules/terraform-google-network/compare/v18.1.0...v18.1.1) (2026-06-04)


### Bug Fixes

* added new output field in vpc and corrected connetion in routes ([#698](https://github.com/terraform-google-modules/terraform-google-network/issues/698)) ([8993633](https://github.com/terraform-google-modules/terraform-google-network/commit/89936338dd64356a6effaba761de06536bbc3205))
* updated the output field name for vpc ([#700](https://github.com/terraform-google-modules/terraform-google-network/issues/700)) ([15a08fd](https://github.com/terraform-google-modules/terraform-google-network/commit/15a08fd1c83934dcfd18bf7eb9c0f4f7cb68a4bc))

## [18.1.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v18.0.0...v18.1.0) (2026-05-03)


### Features

* Implement private services connection module with examples and tests ([#692](https://github.com/terraform-google-modules/terraform-google-network/issues/692)) ([1abce4f](https://github.com/terraform-google-modules/terraform-google-network/commit/1abce4fef75e4889396fac663affe86199ed7af2))
* support reserved_internal_range in secondary_ranges ([#693](https://github.com/terraform-google-modules/terraform-google-network/issues/693)) ([5f8760d](https://github.com/terraform-google-modules/terraform-google-network/commit/5f8760d40fdf5325a908c49c6f4e0f0d6d53de2b))

## [18.0.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v17.1.0...v18.0.0) (2026-04-13)


### ⚠ BREAKING CHANGES

* **deps:** Update Terraform terraform-google-modules/cloud-dns/google to v7 ([#662](https://github.com/terraform-google-modules/terraform-google-network/issues/662))

### Features

* Add MySQL and PostgreSQL connections ([#690](https://github.com/terraform-google-modules/terraform-google-network/issues/690)) ([bca5e20](https://github.com/terraform-google-modules/terraform-google-network/commit/bca5e20430ac0c2663e84073455c503053363130))


### Bug Fixes

* **deps:** Update Terraform terraform-google-modules/cloud-dns/google to v7 ([#662](https://github.com/terraform-google-modules/terraform-google-network/issues/662)) ([2027d08](https://github.com/terraform-google-modules/terraform-google-network/commit/2027d0885f3fa9577d6990bb1005e15e11b66cd3))

## [17.1.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v17.0.0...v17.1.0) (2026-04-09)


### Features

* Add connection with regional L7 load balancer ([#687](https://github.com/terraform-google-modules/terraform-google-network/issues/687)) ([fe9ef03](https://github.com/terraform-google-modules/terraform-google-network/commit/fe9ef0389207161cdc87e3e37eea2c0aad210622))

## [17.0.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v16.1.0...v17.0.0) (2026-04-07)


### ⚠ BREAKING CHANGES

* **TPG>6.28.0:** expose ip_collection and external_ipv6_prefix in subnets module ([#685](https://github.com/terraform-google-modules/terraform-google-network/issues/685))

### Features

* **TPG>6.28.0:** expose ip_collection and external_ipv6_prefix in subnets module ([#685](https://github.com/terraform-google-modules/terraform-google-network/issues/685)) ([7599552](https://github.com/terraform-google-modules/terraform-google-network/commit/7599552c7da6fdcf953f60f573ee1b7801870a7c))

## [16.1.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v16.0.1...v16.1.0) (2026-03-09)


### Features

* Added connections with VPC component ([#682](https://github.com/terraform-google-modules/terraform-google-network/issues/682)) ([28eeaeb](https://github.com/terraform-google-modules/terraform-google-network/commit/28eeaeb60badaefa18654c58f55b0dbca892c3f2))

## [16.0.1](https://github.com/terraform-google-modules/terraform-google-network/compare/v16.0.0...v16.0.1) (2026-02-25)


### Bug Fixes

* added the new output variable for subets, added the visibility to the existing output variables and added input variable subnets_region ([#678](https://github.com/terraform-google-modules/terraform-google-network/issues/678)) ([2b8c9fe](https://github.com/terraform-google-modules/terraform-google-network/commit/2b8c9fe96da03b62ff1d783c69901bcf082c4f87))

## [16.0.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v15.2.0...v16.0.0) (2026-02-19)


### ⚠ BREAKING CHANGES

* add ADC compliance for modules/routes ([#677](https://github.com/terraform-google-modules/terraform-google-network/issues/677))

### Features

* add ADC compliance for modules/routes ([#677](https://github.com/terraform-google-modules/terraform-google-network/issues/677)) ([8eff67d](https://github.com/terraform-google-modules/terraform-google-network/commit/8eff67dffb8d8ae2c1f1c63fb55134f7ea88d279))

## [15.2.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v15.1.0...v15.2.0) (2026-02-09)


### Features

* Adding connection with ILB ([#673](https://github.com/terraform-google-modules/terraform-google-network/issues/673)) ([3341231](https://github.com/terraform-google-modules/terraform-google-network/commit/3341231a29669362f6b6d19c99be43aae92ab762))

## [15.1.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v15.0.0...v15.1.0) (2026-02-05)


### Features

* **firewall_rules:** add connections and output types in metadata.yaml ([#671](https://github.com/terraform-google-modules/terraform-google-network/issues/671)) ([9a526c9](https://github.com/terraform-google-modules/terraform-google-network/commit/9a526c995181aa7ac36d4c2ecb66afee625d7c07))

## [15.0.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v14.0.0...v15.0.0) (2026-02-04)


### ⚠ BREAKING CHANGES

* fixing connection with global & regional lb modules ([#669](https://github.com/terraform-google-modules/terraform-google-network/issues/669))

### Bug Fixes

* fixing connection with global & regional lb modules ([#669](https://github.com/terraform-google-modules/terraform-google-network/issues/669)) ([fbbd57e](https://github.com/terraform-google-modules/terraform-google-network/commit/fbbd57eb30c9ab535bd1eaf681f1ed3e9a7f8cc9))

## [14.0.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v13.1.0...v14.0.0) (2026-02-02)


### ⚠ BREAKING CHANGES

* Fixing connection with psc producer ([#667](https://github.com/terraform-google-modules/terraform-google-network/issues/667))
* **TPG>6.42:** Add policy_type variable to network firewall policy ([#657](https://github.com/terraform-google-modules/terraform-google-network/issues/657))

### Features

* **TPG>6.42:** Add policy_type variable to network firewall policy ([#657](https://github.com/terraform-google-modules/terraform-google-network/issues/657)) ([3ca6e5e](https://github.com/terraform-google-modules/terraform-google-network/commit/3ca6e5ecbee6990921cc66e43d10b51060f6da91))


### Bug Fixes

* Fixing connection with psc producer ([#667](https://github.com/terraform-google-modules/terraform-google-network/issues/667)) ([5c5a8cb](https://github.com/terraform-google-modules/terraform-google-network/commit/5c5a8cb80e363ad1338d468d485cf3e788f10f61))

## [13.1.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v13.0.1...v13.1.0) (2026-01-22)


### Features

* Add an output variable network_unique_id to align with TF resource output network_id ([#659](https://github.com/terraform-google-modules/terraform-google-network/issues/659)) ([715edd1](https://github.com/terraform-google-modules/terraform-google-network/commit/715edd15da6dc6f47c6362ca42af7852f902126f))
* private-service-connect-endpoints-for-published-services and private-service-connect-producer submodules ([#652](https://github.com/terraform-google-modules/terraform-google-network/issues/652)) ([ed2e126](https://github.com/terraform-google-modules/terraform-google-network/commit/ed2e1260f290e086261c72e8e54c2a0ac08980cf))


### Bug Fixes

* add enum values to PSC modules metadata.display.yaml ([#658](https://github.com/terraform-google-modules/terraform-google-network/issues/658)) ([6b0edf4](https://github.com/terraform-google-modules/terraform-google-network/commit/6b0edf42245dd347be30dc9c36a61b43e6e81937))

## [13.0.1](https://github.com/terraform-google-modules/terraform-google-network/compare/v13.0.0...v13.0.1) (2025-12-18)


### Bug Fixes

* make bgpAlwaysCompareMed and bgpInterRegionCost conditional on STANDARD mode ([#654](https://github.com/terraform-google-modules/terraform-google-network/issues/654)) ([0e7ac7e](https://github.com/terraform-google-modules/terraform-google-network/commit/0e7ac7e727585f3de9eedaacfad5429e6bc85936))

## [13.0.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v12.0.0...v13.0.0) (2025-11-12)


### ⚠ BREAKING CHANGES

* **TPG>7.8:** added ncc preset topology ([#642](https://github.com/terraform-google-modules/terraform-google-network/issues/642))

### Features

* **TPG>7.8:** added ncc preset topology ([#642](https://github.com/terraform-google-modules/terraform-google-network/issues/642)) ([c177a8b](https://github.com/terraform-google-modules/terraform-google-network/commit/c177a8b5a98efae1af668834ed0524e4b16efb77))


### Bug Fixes

* Enable metadata generation for lint tests in local setup ([#639](https://github.com/terraform-google-modules/terraform-google-network/issues/639)) ([0f4ad32](https://github.com/terraform-google-modules/terraform-google-network/commit/0f4ad329f2a2d6145a59d3aadc34be45d7dec0bd))

## [12.0.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v11.1.1...v12.0.0) (2025-09-05)


### ⚠ BREAKING CHANGES

* **TPG>=6.49:** added include_import_ranges in network connectivity center sub-module ([#633](https://github.com/terraform-google-modules/terraform-google-network/issues/633))
* **deps:** Update Terraform terraform-google-modules/cloud-dns/google to v6 ([#613](https://github.com/terraform-google-modules/terraform-google-network/issues/613))

### Features

* added producer VPC network spoke ([#634](https://github.com/terraform-google-modules/terraform-google-network/issues/634)) ([d79ab8b](https://github.com/terraform-google-modules/terraform-google-network/commit/d79ab8ba4553e59e766274d051de967150734b5a))
* **deps:** Update Terraform Google Provider to v7 (major) ([#629](https://github.com/terraform-google-modules/terraform-google-network/issues/629)) ([5a3faca](https://github.com/terraform-google-modules/terraform-google-network/commit/5a3facae2e90912219ecdf6f00245913599cbe15))
* **TPG>=6.49:** added include_import_ranges in network connectivity center sub-module ([#633](https://github.com/terraform-google-modules/terraform-google-network/issues/633)) ([f10a323](https://github.com/terraform-google-modules/terraform-google-network/commit/f10a3238ece8550da7e41b596b20e2592b615b92))


### Bug Fixes

* **deps:** Update Terraform terraform-google-modules/cloud-dns/google to v6 ([#613](https://github.com/terraform-google-modules/terraform-google-network/issues/613)) ([34ae6ad](https://github.com/terraform-google-modules/terraform-google-network/commit/34ae6ad3d7146530da437a5a7d175d868056d9f6))
* **docs:** Correct bgp_best_path_selection_mode default value ([#618](https://github.com/terraform-google-modules/terraform-google-network/issues/618)) ([6e5ac89](https://github.com/terraform-google-modules/terraform-google-network/commit/6e5ac8999f5f50ee2169b360af48a8b5e6dcda90))
* typo on the variables ([#624](https://github.com/terraform-google-modules/terraform-google-network/issues/624)) ([8097ce9](https://github.com/terraform-google-modules/terraform-google-network/commit/8097ce9594ef6bfe185d8cb162867f88494877a6))

## [11.1.1](https://github.com/terraform-google-modules/terraform-google-network/compare/v11.1.0...v11.1.1) (2025-05-27)


### Bug Fixes

* default value for bgp_inter_region_cost and bgp_best_path_selection_mode ([#616](https://github.com/terraform-google-modules/terraform-google-network/issues/616)) ([1bb1b32](https://github.com/terraform-google-modules/terraform-google-network/commit/1bb1b32a72583122b18cebe417b2c0b4d253b2aa))

## [11.1.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v11.0.0...v11.1.0) (2025-05-08)


### Features

* added bgp_best_path_selection_mode bgp_always_compare_med bgp_inter_region_cost in VPC module ([#610](https://github.com/terraform-google-modules/terraform-google-network/issues/610)) ([aab974a](https://github.com/terraform-google-modules/terraform-google-network/commit/aab974aa485132f97edab4e404108e874baaa0a2))

## [11.0.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v10.0.0...v11.0.0) (2025-04-23)


### ⚠ BREAKING CHANGES

* **TPG>6.28:** added support for packet mirroring firewall policy rule,  src_networks, src_network_scope and dest_network_scope ([#596](https://github.com/terraform-google-modules/terraform-google-network/issues/596))

### Features

* added security profile rule support in network firewall policy ([#602](https://github.com/terraform-google-modules/terraform-google-network/issues/602)) ([339e6f6](https://github.com/terraform-google-modules/terraform-google-network/commit/339e6f6013d5d7b749f4e8eb18410dc59f1d6ab3))
* **TPG>6.28:** added support for packet mirroring firewall policy rule,  src_networks, src_network_scope and dest_network_scope ([#596](https://github.com/terraform-google-modules/terraform-google-network/issues/596)) ([3ac6496](https://github.com/terraform-google-modules/terraform-google-network/commit/3ac64964bd2fd7f9f4f763d6f5152e9456f2e175))

## [10.0.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v9.3.0...v10.0.0) (2024-12-11)


### ⚠ BREAKING CHANGES

* Add network_profile setting to network, update network resource provider ([#584](https://github.com/terraform-google-modules/terraform-google-network/issues/584))

### Features

* Add network_profile setting to network, update network resource provider ([#584](https://github.com/terraform-google-modules/terraform-google-network/issues/584)) ([456a6d9](https://github.com/terraform-google-modules/terraform-google-network/commit/456a6d91235792ab3ee91be05fb01e0f5e515a3c))

## [9.3.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v9.2.0...v9.3.0) (2024-10-07)


### Features

* allow enabling global access for PSC endpoints ([#577](https://github.com/terraform-google-modules/terraform-google-network/issues/577)) ([8abb57b](https://github.com/terraform-google-modules/terraform-google-network/commit/8abb57be5f8a88e4e5e326d73d57d72dec58165f))
* Create module and example for NCC ([#575](https://github.com/terraform-google-modules/terraform-google-network/issues/575)) ([3a6c8fb](https://github.com/terraform-google-modules/terraform-google-network/commit/3a6c8fb900f90bbe999526007c147c515d506d9a))


### Bug Fixes

* tests failing on hierarchical policy attachment to org ([#580](https://github.com/terraform-google-modules/terraform-google-network/issues/580)) ([69fca12](https://github.com/terraform-google-modules/terraform-google-network/commit/69fca128fdbb37e71cb144383ce01dfae3637aa0))

## [9.2.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v9.1.0...v9.2.0) (2024-08-29)


### Features

* Change serverless-connector input type and update metadata ([#568](https://github.com/terraform-google-modules/terraform-google-network/issues/568)) ([830b09c](https://github.com/terraform-google-modules/terraform-google-network/commit/830b09c7566f32cbbbf25d557912e5013357a43e))
* **deps:** Update Terraform Google Provider to v6 (major) ([#574](https://github.com/terraform-google-modules/terraform-google-network/issues/574)) ([c90da25](https://github.com/terraform-google-modules/terraform-google-network/commit/c90da2594f488ad0c433931deb29bf9d96cb76a5))

## [9.1.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v9.0.0...v9.1.0) (2024-04-15)


### Features

* add hierarchical firewall policy sub-module ([#553](https://github.com/terraform-google-modules/terraform-google-network/issues/553)) ([c7c0f07](https://github.com/terraform-google-modules/terraform-google-network/commit/c7c0f078ff31227696bda5f186d681bb48751e24))
* Add service_directory_registrations: namespace and service_directory_region ([#548](https://github.com/terraform-google-modules/terraform-google-network/issues/548)) ([d4855d6](https://github.com/terraform-google-modules/terraform-google-network/commit/d4855d6b82b7963e22ed0f05aa31900915cfb954))

## [9.0.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v8.1.0...v9.0.0) (2024-01-03)


### ⚠ BREAKING CHANGES

* Add dynamic block to define secondary subnets ([#523](https://github.com/terraform-google-modules/terraform-google-network/issues/523))

### Features

* Add dynamic block to define secondary subnets ([#523](https://github.com/terraform-google-modules/terraform-google-network/issues/523)) ([2adc566](https://github.com/terraform-google-modules/terraform-google-network/commit/2adc566aa37d564e9b87b3183cb8195b5fa11958))


### Bug Fixes

* src_threat_intelligences is missing from the variable object definition. ([#530](https://github.com/terraform-google-modules/terraform-google-network/issues/530)) ([654c366](https://github.com/terraform-google-modules/terraform-google-network/commit/654c366349b29b3a78a95fab42bc8cd387d0a7ce))

## [8.1.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v8.0.0...v8.1.0) (2023-12-04)


### Features

* Add in disabled field to firewall-rules ([#524](https://github.com/terraform-google-modules/terraform-google-network/issues/524)) ([f851f06](https://github.com/terraform-google-modules/terraform-google-network/commit/f851f06cf5b8a1a5400a51a0bdd659a35395b057))

## [8.0.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v7.5.0...v8.0.0) (2023-11-04)


### ⚠ BREAKING CHANGES

* bumping tf to v1.3 for fabric-net-firewall ([#515](https://github.com/terraform-google-modules/terraform-google-network/issues/515))
* **deps:** Update Terraform terraform-google-modules/cloud-dns/google to v5 ([#489](https://github.com/terraform-google-modules/terraform-google-network/issues/489))

### Bug Fixes

* bumping tf to v1.3 for fabric-net-firewall ([#515](https://github.com/terraform-google-modules/terraform-google-network/issues/515)) ([c08ea5f](https://github.com/terraform-google-modules/terraform-google-network/commit/c08ea5f269cc845db7c335b30b45c6d5d728029b))
* **deps:** Update Terraform terraform-google-modules/cloud-dns/google to v5 ([#489](https://github.com/terraform-google-modules/terraform-google-network/issues/489)) ([adb3e2a](https://github.com/terraform-google-modules/terraform-google-network/commit/adb3e2adb92dfbcd9792cd1db7df1b048ee7d7cb))
* network-firewall-policy not able to use target_secure_tags ([#514](https://github.com/terraform-google-modules/terraform-google-network/issues/514)) ([a5418b4](https://github.com/terraform-google-modules/terraform-google-network/commit/a5418b40729e6f72b3f3e0c76825381f7aa68d9d))

## [7.5.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v7.4.0...v7.5.0) (2023-10-18)


### Features

* add stack type to peering module ([#500](https://github.com/terraform-google-modules/terraform-google-network/issues/500)) ([bc711d2](https://github.com/terraform-google-modules/terraform-google-network/commit/bc711d29657953cf596a2dec458702b5b3ac0f1f))


### Bug Fixes

* upgraded versions.tf to include minor bumps from tpg v5 ([#503](https://github.com/terraform-google-modules/terraform-google-network/issues/503)) ([4ef6a9b](https://github.com/terraform-google-modules/terraform-google-network/commit/4ef6a9b9d33a3904ff8271164dad8ce4932e5f74))

## [7.4.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v7.3.0...v7.4.0) (2023-10-02)


### Features

* add firewall policy enforcement order ([#486](https://github.com/terraform-google-modules/terraform-google-network/issues/486)) ([a65c41a](https://github.com/terraform-google-modules/terraform-google-network/commit/a65c41a8afede4a6cc64d5090c91a6cb25a23f87))


### Bug Fixes

* Adds pass-through variables for ipv6 ([#495](https://github.com/terraform-google-modules/terraform-google-network/issues/495)) ([d477082](https://github.com/terraform-google-modules/terraform-google-network/commit/d477082964d8f798c75bfb39d1a7d7ca11820360))
* restrict provider version to "&lt;5.0" for modules missing max version ([#501](https://github.com/terraform-google-modules/terraform-google-network/issues/501)) ([22736f5](https://github.com/terraform-google-modules/terraform-google-network/commit/22736f50e0ff0edbab3cb6300087f5813fa209ee))
* update simple IPv6 subnet example ([#498](https://github.com/terraform-google-modules/terraform-google-network/issues/498)) ([7fdd9ab](https://github.com/terraform-google-modules/terraform-google-network/commit/7fdd9abb06e1a523cf91eaa82e06a5abff15b1a5))

## [7.3.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v7.2.0...v7.3.0) (2023-08-09)


### Features

* add ingress and egress firewall rules to main module ([#485](https://github.com/terraform-google-modules/terraform-google-network/issues/485)) ([663f1d8](https://github.com/terraform-google-modules/terraform-google-network/commit/663f1d892ce4dd74b46b7a69767eb29731882e0d))


### Bug Fixes

* added missing variables ([#481](https://github.com/terraform-google-modules/terraform-google-network/issues/481)) ([71a1177](https://github.com/terraform-google-modules/terraform-google-network/commit/71a11777cb5c432459ae0cdca2bc625c5c513651))
* network attachment error in firewall policy sub-module ([#478](https://github.com/terraform-google-modules/terraform-google-network/issues/478)) ([2dde9d8](https://github.com/terraform-google-modules/terraform-google-network/commit/2dde9d83cba253148a37621cfbe69d2a1f2b9a14))

## [7.2.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v7.1.0...v7.2.0) (2023-07-25)


### Features

* Add IPv6 ULA support and document subnet ipv6 support ([#466](https://github.com/terraform-google-modules/terraform-google-network/issues/466)) ([eb9d9fb](https://github.com/terraform-google-modules/terraform-google-network/commit/eb9d9fba67777ae3f0f20ac425789bc6489634c6))
* add metadata_fields support ([#467](https://github.com/terraform-google-modules/terraform-google-network/issues/467)) ([f311cba](https://github.com/terraform-google-modules/terraform-google-network/commit/f311cba5b0689c84882ac7ae225b15e612371c6c))

## [7.1.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v7.0.0...v7.1.0) (2023-06-27)


### Features

* add destination_ranges and source_ranges in firewall rules ([#464](https://github.com/terraform-google-modules/terraform-google-network/issues/464)) ([83a7e85](https://github.com/terraform-google-modules/terraform-google-network/commit/83a7e85ec0085309d41e103d959eecf17c7a6b14))
* added network firewall policy sub-module ([#453](https://github.com/terraform-google-modules/terraform-google-network/issues/453)) ([7b197c6](https://github.com/terraform-google-modules/terraform-google-network/commit/7b197c6448c13bb5664f7865d42890b8d2fba7e1))

## [7.0.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v6.0.1...v7.0.0) (2023-04-13)


### ⚠ BREAKING CHANGES

* **TF >= 1.3:** allow optional vars in firewall rules module ([#438](https://github.com/terraform-google-modules/terraform-google-network/issues/438))
* **TPG >=4.25:** add IPv6 support ([#420](https://github.com/terraform-google-modules/terraform-google-network/issues/420))

### Features

* **TPG >=4.25:** add IPv6 support ([#420](https://github.com/terraform-google-modules/terraform-google-network/issues/420)) ([4470952](https://github.com/terraform-google-modules/terraform-google-network/commit/447095261290c25dae760cabfda5f21d941f0826))


### Bug Fixes

* **TF >= 1.3:** allow optional vars in firewall rules module ([#438](https://github.com/terraform-google-modules/terraform-google-network/issues/438)) ([b188d37](https://github.com/terraform-google-modules/terraform-google-network/commit/b188d37aa20a6975b465dde016656e22321b9432))

## [6.0.1](https://github.com/terraform-google-modules/terraform-google-network/compare/v6.0.0...v6.0.1) (2022-12-30)


### Bug Fixes

* align subnet modules ([#412](https://github.com/terraform-google-modules/terraform-google-network/issues/412)) ([36d1c55](https://github.com/terraform-google-modules/terraform-google-network/commit/36d1c553ba757f8b3d73632e32b81395949de66c))
* fixes lint issues and generates metadata ([#411](https://github.com/terraform-google-modules/terraform-google-network/issues/411)) ([f29b20c](https://github.com/terraform-google-modules/terraform-google-network/commit/f29b20c1242602d5e6b2a99ece7800661053aa26))

## [6.0.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v5.2.0...v6.0.0) (2022-11-21)


### ⚠ BREAKING CHANGES

* update minimum TPG version to 3.33 for firewall-rules #381
* increase subnets module minimum TPG to 2.15 (#377)

### Bug Fixes

* increase subnets module minimum TPG to 2.15 ([#377](https://github.com/terraform-google-modules/terraform-google-network/issues/377)) ([3978cf1](https://github.com/terraform-google-modules/terraform-google-network/commit/3978cf1c5d834e158423ce525f6782e4550e1c23))
* update minimum TPG version to 3.33 for firewall-rules [#381](https://github.com/terraform-google-modules/terraform-google-network/issues/381) ([0640fdd](https://github.com/terraform-google-modules/terraform-google-network/commit/0640fdd36173d196054135c997f0feba851fb4a3))

## [5.2.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v5.1.0...v5.2.0) (2022-07-28)


### Features

* add private service connect module ([#368](https://github.com/terraform-google-modules/terraform-google-network/issues/368)) ([4e90bee](https://github.com/terraform-google-modules/terraform-google-network/commit/4e90bee24bad734ec9a8c99f32902b5904f68796))

## [5.1.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v5.0.0...v5.1.0) (2022-05-16)


### Features

* add filter_expr control in subnet log_config ([#360](https://github.com/terraform-google-modules/terraform-google-network/issues/360)) ([5f7e227](https://github.com/terraform-google-modules/terraform-google-network/commit/5f7e22782c8f22e5d4f1a6ed448ae70e91a26b8d))

## [5.0.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v4.1.0...v5.0.0) (2022-02-04)


### ⚠ BREAKING CHANGES

* update min TPG versions 3.83 (#349)

### Bug Fixes

* update min TPG versions 3.83 ([#349](https://github.com/terraform-google-modules/terraform-google-network/issues/349)) ([74efa6a](https://github.com/terraform-google-modules/terraform-google-network/commit/74efa6a63ed3f2068c3ecf85fc55a914afcd4be2))

## [4.1.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v4.0.1...v4.1.0) (2022-01-18)


### Features

* Promote role and purpose of subnet to GA ([#343](https://github.com/terraform-google-modules/terraform-google-network/issues/343)) ([8b98a36](https://github.com/terraform-google-modules/terraform-google-network/commit/8b98a36eecef8d29c7a2435d1b0809cbd8e1ba6f))

### [4.0.1](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v4.0.0...v4.0.1) (2021-11-11)


### Bug Fixes

* Update Google provider constraints to allow 4.x ([#335](https://www.github.com/terraform-google-modules/terraform-google-network/issues/335)) ([9c07970](https://www.github.com/terraform-google-modules/terraform-google-network/commit/9c07970ea8be848bdee4071a3f3d417d5e4c1a9a))

## [4.0.0](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v3.5.0...v4.0.0) (2021-10-25)


### ⚠ BREAKING CHANGES

* shared_vpc attachments in the `fabric-net-svpc-access` submodule have been refactored, changing the state location.

### Bug Fixes

* require google-beta also in the root module, not just in vpc module ([#327](https://www.github.com/terraform-google-modules/terraform-google-network/issues/327)) ([e28f1e5](https://www.github.com/terraform-google-modules/terraform-google-network/commit/e28f1e511c42587b4e1cd64b43e6ffe925be423e))
* use for_each for shared VPC service project connections ([#329](https://www.github.com/terraform-google-modules/terraform-google-network/issues/329)) ([3f400af](https://www.github.com/terraform-google-modules/terraform-google-network/commit/3f400aff1c4ae91569d9357415960380a0d2036a))

## [3.5.0](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v3.4.0...v3.5.0) (2021-10-06)


### Features

* Add max_throughput to vpc-serverless-connector-beta ([#322](https://www.github.com/terraform-google-modules/terraform-google-network/issues/322)) ([1cc50ca](https://www.github.com/terraform-google-modules/terraform-google-network/commit/1cc50ca5c9ce5a1c33b30e4f24fa6b562688afd2))

## [3.4.0](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v3.3.0...v3.4.0) (2021-08-13)


### Features

* add top-level output network_id from the vpc module ([#315](https://www.github.com/terraform-google-modules/terraform-google-network/issues/315)) ([be66cf4](https://www.github.com/terraform-google-modules/terraform-google-network/commit/be66cf4b6d6173b9736bc11746c8a8b304441574))


### Bug Fixes

* **fabric:** Replaced `count` with `for_each` on `google_compute_subnetwork_iam_binding` to prevent destroy/recreate when the list changes. ([#311](https://www.github.com/terraform-google-modules/terraform-google-network/issues/311)) ([ead88f8](https://www.github.com/terraform-google-modules/terraform-google-network/commit/ead88f802123be56dfc9f8ee7b06a3d67d9f7017))

## [3.3.0](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v3.2.2...v3.3.0) (2021-06-01)


### Features

* Adding vpc-serverless-connector-submodule-beta ([#280](https://www.github.com/terraform-google-modules/terraform-google-network/issues/280)) ([3f720fa](https://www.github.com/terraform-google-modules/terraform-google-network/commit/3f720fa5d44639f5605b1b5b07a92bedad0f67ca))


### Bug Fixes

* adds `subnet_ids` as an output ([#299](https://www.github.com/terraform-google-modules/terraform-google-network/issues/299)) ([fe89ce6](https://www.github.com/terraform-google-modules/terraform-google-network/commit/fe89ce6e0b7155cc481c95359eb1b5b78310d1bc))

### [3.2.2](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v3.2.1...v3.2.2) (2021-04-24)


### Bug Fixes

* Add variable type for http_target_tags variable ([#276](https://www.github.com/terraform-google-modules/terraform-google-network/issues/276)) ([08842fa](https://www.github.com/terraform-google-modules/terraform-google-network/commit/08842fab8810f1d304a82328f145fac4bc2d10cf))

### [3.2.1](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v3.2.0...v3.2.1) (2021-04-08)


### Bug Fixes

* Switch shared_vpc resources to beta provider in access submodule ([#269](https://www.github.com/terraform-google-modules/terraform-google-network/issues/269)) ([5b00673](https://www.github.com/terraform-google-modules/terraform-google-network/commit/5b006736344bb125c2416c7a5d37038798112374))

## [3.2.0](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v3.1.2...v3.2.0) (2021-03-04)


### Features

* Add support for export_local_subnet_routes_with_public_ip and export_peer_subnet_routes_with_public_ip ([#255](https://www.github.com/terraform-google-modules/terraform-google-network/issues/255)) ([8666553](https://www.github.com/terraform-google-modules/terraform-google-network/commit/8666553e0912af92e072eef9fa8c75e754af6f1b))

### [3.1.2](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v3.1.1...v3.1.2) (2021-02-25)


### Bug Fixes

* Eliminate deprecation warning due to pre-0.12 string interpolation syntax ([#249](https://www.github.com/terraform-google-modules/terraform-google-network/issues/249)) ([1d833dc](https://www.github.com/terraform-google-modules/terraform-google-network/commit/1d833dc85cbea9052f239f328951c8f19ad4a382))

### [3.1.1](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v3.1.0...v3.1.1) (2021-02-16)


### Bug Fixes

* Allow next_hop_gateway to be passed for non-internet routes ([#242](https://www.github.com/terraform-google-modules/terraform-google-network/issues/242)) ([08d7167](https://www.github.com/terraform-google-modules/terraform-google-network/commit/08d716724ec43eb70f8c6a16481328a3145fba6f))
* Update required Terraform version for firewall-rules submodule ([#245](https://www.github.com/terraform-google-modules/terraform-google-network/issues/245)) ([6a86ae2](https://www.github.com/terraform-google-modules/terraform-google-network/commit/6a86ae2fc58a579c7da4aec634929e58a8fdfa7e))

## [3.1.0](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v3.0.1...v3.1.0) (2021-02-10)


### Features

* Add dedicated custom firewall rules module ([#200](https://www.github.com/terraform-google-modules/terraform-google-network/issues/200)) ([24f2a0f](https://www.github.com/terraform-google-modules/terraform-google-network/commit/24f2a0f2e133052ebf485edeb5b1f0ffa69a5829))
* add next_hop_ilb to routes module ([#241](https://www.github.com/terraform-google-modules/terraform-google-network/issues/241)) ([87c8215](https://www.github.com/terraform-google-modules/terraform-google-network/commit/87c8215da8d7b7ba0bbbb6136ba77c6e047ca2f0))
* Add support for enabling firewall logging on each rule ([#236](https://www.github.com/terraform-google-modules/terraform-google-network/issues/236)) ([2f44790](https://www.github.com/terraform-google-modules/terraform-google-network/commit/2f44790af2936887356dc7ed6b5f1cb343a7e578))

### [3.0.1](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v3.0.0...v3.0.1) (2021-01-15)


### Bug Fixes

* Automatically truncate VPC peering name if necessary ([#229](https://www.github.com/terraform-google-modules/terraform-google-network/issues/229)) ([67e833a](https://www.github.com/terraform-google-modules/terraform-google-network/commit/67e833a701fb4bc36aaeebbf88daea9a6f5e97b0))
* By default, accept standard API MTU configuration of 1460 ([#226](https://www.github.com/terraform-google-modules/terraform-google-network/issues/226)) ([26507ba](https://www.github.com/terraform-google-modules/terraform-google-network/commit/26507ba861c24e190bf52d02c483786e7b660faa))

## [3.0.0](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v2.6.0...v3.0.0) (2020-12-29)


### ⚠ BREAKING CHANGES

* Minimum Terraform version increased to 0.13.
* Minimum Google provider version increased to 3.45.0.

### Features

* Add support for custom MTU on VPCs ([#221](https://www.github.com/terraform-google-modules/terraform-google-network/issues/221)) ([bb31529](https://www.github.com/terraform-google-modules/terraform-google-network/commit/bb315290b84a06302b9fd844915853a373cf5abc))


### Miscellaneous Chores

* add Terraform 0.13 constraint and module attribution ([#224](https://www.github.com/terraform-google-modules/terraform-google-network/issues/224)) ([6c835be](https://www.github.com/terraform-google-modules/terraform-google-network/commit/6c835be46fe154d3e90211c503fe671174da9551))

## [2.6.0](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v2.5.0...v2.6.0) (2020-12-08)


### Features

* Setting default values for Flow logs on beta submodule ([#209](https://www.github.com/terraform-google-modules/terraform-google-network/issues/209)) ([1a2d1b5](https://www.github.com/terraform-google-modules/terraform-google-network/commit/1a2d1b5c3badb58a87ae845afa2123f26f64d093))
* Added support for Terraform 0.14 ([#217](https://github.com/terraform-google-modules/terraform-google-network/pull/217))

## [2.5.0](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v2.4.0...v2.5.0) (2020-08-11)


### Features

* Allow passing target_tags to configure the default firewall rules ([#191](https://www.github.com/terraform-google-modules/terraform-google-network/issues/191)) ([996b4f1](https://www.github.com/terraform-google-modules/terraform-google-network/commit/996b4f179e4ac2751e1690a43b41e687759dff8d))


### Bug Fixes

* Add support for 3.x provider to beta subnets module ([#194](https://www.github.com/terraform-google-modules/terraform-google-network/issues/194)) ([4957536](https://www.github.com/terraform-google-modules/terraform-google-network/commit/49575366d3a57ded474f0417e14eb13875eda304))
* Relax Terraform version to allow 0.13  ([#197](https://www.github.com/terraform-google-modules/terraform-google-network/issues/197)) ([1a77919](https://www.github.com/terraform-google-modules/terraform-google-network/commit/1a77919fadd46c658adb9e94da0b121b4b924aaf))

## [2.4.0](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v2.3.0...v2.4.0) (2020-06-01)


### Features

* Switch default route deletion to use native method. ([#185](https://www.github.com/terraform-google-modules/terraform-google-network/issues/185)) ([c1d786f](https://www.github.com/terraform-google-modules/terraform-google-network/commit/c1d786fe0743d205911d7c592b8f7c406ad45be2))
  - Route deletion has now been moved to the VPC module. Hence, you must *remove* calls to `delete_default_internet_gateway_routes` from
  any usage of the routes submodule


### Bug Fixes

* Remove quoted references ([#183](https://www.github.com/terraform-google-modules/terraform-google-network/issues/183)) ([7e5f5ab](https://www.github.com/terraform-google-modules/terraform-google-network/commit/7e5f5ab9fa4f19b4995ae24c9db1234dbdbcb487))
* Resolve Invalid index error on shared vpc destroy ([#177](https://www.github.com/terraform-google-modules/terraform-google-network/issues/177)) ([b799266](https://www.github.com/terraform-google-modules/terraform-google-network/commit/b799266146daffa3ba75f3fb5c7920c5f1df165c))

## [2.3.0](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v2.2.0...v2.3.0) (2020-04-16)


### Features

* Add beta provider support for routes and subnets ([#124](https://www.github.com/terraform-google-modules/terraform-google-network/issues/124)) ([6c94a6f](https://www.github.com/terraform-google-modules/terraform-google-network/commit/6c94a6fd89989d1dd113e0a156f0c5d7cdd8407e)), closes [#68](https://www.github.com/terraform-google-modules/terraform-google-network/issues/68)

## [2.2.0](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v2.1.2...v2.2.0) (2020-04-07)


### Features

* add network output ([#169](https://www.github.com/terraform-google-modules/terraform-google-network/issues/169)) ([0dc6965](https://www.github.com/terraform-google-modules/terraform-google-network/commit/0dc6965ab52f946b9e3d16dc8f8e3557d369da01))

### [2.1.2](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v2.1.1...v2.1.2) (2020-04-02)


### Bug Fixes

* Add support for enable_logging on firewall rules ([#155](https://www.github.com/terraform-google-modules/terraform-google-network/issues/155)) ([febec4e](https://www.github.com/terraform-google-modules/terraform-google-network/commit/febec4ef4b2d6080b18429106b19a8fbc5452bec))
* Add variables type as first parameter on all variables ([#167](https://www.github.com/terraform-google-modules/terraform-google-network/issues/167)) ([2fff1e7](https://www.github.com/terraform-google-modules/terraform-google-network/commit/2fff1e7cd5188e24a413bc302c8a061c4f3bb19b))
* remove invalid/outdated create_network variable ([#159](https://www.github.com/terraform-google-modules/terraform-google-network/issues/159)) ([6fac78e](https://www.github.com/terraform-google-modules/terraform-google-network/commit/6fac78e5b25a2ab72824b0ebefff6704a46fd984))
* Resolve error with destroy and shared VPC host config ([#168](https://www.github.com/terraform-google-modules/terraform-google-network/issues/168)) ([683ae07](https://www.github.com/terraform-google-modules/terraform-google-network/commit/683ae072382c03f8b032944e539e9fa8601bad1f)), closes [#163](https://www.github.com/terraform-google-modules/terraform-google-network/issues/163)

### [2.1.1](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v2.1.0...v2.1.1) (2020-02-04)


### Bug Fixes

* Correct the service_project_ids type ([#152](https://www.github.com/terraform-google-modules/terraform-google-network/issues/152)) ([80b6f54](https://www.github.com/terraform-google-modules/terraform-google-network/commit/80b6f54c007bc5b89709a9eebe330af058ca2260))
* Resolve "Invalid expanding argument value" issue with the newer versions of terraform ([#153](https://www.github.com/terraform-google-modules/terraform-google-network/issues/153)) ([5f61ffb](https://www.github.com/terraform-google-modules/terraform-google-network/commit/5f61ffb3cb03a4d0ddb02dde1a3085aa428aeb38))

## [2.1.0](https://www.github.com/terraform-google-modules/terraform-google-network/compare/v2.0.2...v2.1.0) (2020-01-31)


### Features

* add subnets output with full subnet info ([#129](https://www.github.com/terraform-google-modules/terraform-google-network/issues/129)) ([b424186](https://www.github.com/terraform-google-modules/terraform-google-network/commit/b4241861d8e670d555a43b82f4451581a8e27367))


### Bug Fixes

* Make project_id output dependent on shared_vpc host enablement ([#150](https://www.github.com/terraform-google-modules/terraform-google-network/issues/150)) ([75f9f04](https://www.github.com/terraform-google-modules/terraform-google-network/commit/75f9f0494c2a17b6d53fb265b3a4c77490b2914b))

### [2.0.2](https://github.com/terraform-google-modules/terraform-google-network/compare/v2.0.1...v2.0.2) (2020-01-21)


### Bug Fixes

* relax version constraint in README ([1a39c7d](https://github.com/terraform-google-modules/terraform-google-network/commit/1a39c7df1d9d12e250500c3321e82ff78b0cd900))

## [2.0.1] - 2019-12-18

### Fixed

- Fixed bug for allowing internal firewall rules. [#123](https://github.com/terraform-google-modules/terraform-google-network/pull/123)
- Provided Terraform provider versions and relaxed version constraints. [#131](https://github.com/terraform-google-modules/terraform-google-network/pull/131)

## [2.0.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v1.5.0...v2.0.0) (2019-12-09)

v2.0.0 is a backwards-incompatible release. Please see the [upgrading guide](./docs/upgrading_to_v2.0.md).

### Added

- Split main module up into vpc, subnets, and routes submodules. [#103]

### Fixed

- Fixes subnet recreation when a subnet is updated. [#73]


## [1.5.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v1.3.0...v1.5.0) (2019-11-12)

### Added

- Added submodule `network-peering` [#101]

## [1.4.3] - 2019-10-31

### Fixed

- Fixed issue with depending on outputs introduced in 1.4.1. [#95]

## [1.4.2] - 2019-10-30

### Fixed

- The outputs `network_name`, `network_self_link`, and
  `subnets_secondary_ranges` depend on resource attributes rather than
  data source attributes when `create_network` = `true`. [#94]

## [1.4.1] - 2019-10-29

### Added

- Made network creation optional in root module. [#88]

### Fixed

- Fixed issue with depending on outputs introduced in 1.4.0. [#92]

## [1.4.0] - 2019-10-14

### Added

- Add dynamic firewall rules support to firewall submodule. [#79]

### Fixed

- Add `depends_on` to `created_subnets` data fetch (fixes issue [#80]). [#81]

## [1.3.0](https://github.com/terraform-google-modules/terraform-google-network/compare/v1.2.0...v1.3.0) (2019-10-10)

### Changed

- Set default value for `next_hop_internet`. [#64]

### Added

- Add host service agent role management to Shared VPC submodule [#72]

## 1.2.0 (2019-09-18)

### Added

- Added `description` variable for subnets. [#66]

### Fixed

- Made setting `secondary_ranges` optional. [#16]

## [1.1.0] - 2019-07-24

### Added

- `auto_create_subnetworks` variable and `description` variable. [#57]

## [1.0.0] - 2019-07-12

### Changed

- Supported version of Terraform is 0.12. [#47]

## [0.8.0] - 2019-06-12

### Added

- A submodule to configure Shared VPC network attachments. [#45]

## [0.7.0] - 2019-05-27

### Added

- New firewall submodule [#40]

### Fixed

- Shared VPC service account roles are included in the README. [#32]
- Shared VPC host project explicitly depends on the network to avoid a
  race condition. [#36]
- gcloud dependency is included in the README. [#38]

## [0.6.0] - 2019-02-21

### Added

- Add ability to delete default gateway route [#29]

## [0.5.0] - 2019-01-31

### Changed

- Make `routing_mode` a configurable variable. Defaults to "GLOBAL" [#26]

### Added

- Subnet self links as outputs. [#27]
- Support for route creation [#14]
- Add example for VPC with many secondary ranges [#23]
- Add example for VPC with regional routing mode [#26]

### Fixed

- Resolved issue with networks that have no secondary networks [#19]

## [0.4.0] - 2018-09-25

### Changed

- Make `subnet_private_access` and `subnet_flow_logs` into strings to be consistent with `shared_vpc` flag [#13]

## [0.3.0] - 2018-09-11

### Changed

- Make `subnet_private_access` default to false [#6]

### Added

- Add support for controlling subnet flow logs [#6]

## [0.2.0] - 2018-08-16

### Added

- Add support for Shared VPC hosting

## [0.1.0] - 2018-08-08

### Added

- Initial release
- A Google Virtual Private Network (VPC)
- Subnets within the VPC
- Secondary ranges for the subnets (if applicable)

[Unreleased]: https://github.com/terraform-google-modules/terraform-google-network/compare/v2.0.1...HEAD
[2.0.1]: https://github.com/terraform-google-modules/terraform-google-network/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/terraform-google-modules/terraform-google-network/compare/v1.5.0...v2.0.0
[1.5.0]: https://github.com/terraform-google-modules/terraform-google-network/compare/v1.4.3...v1.5.0
[1.4.3]: https://github.com/terraform-google-modules/terraform-google-network/compare/v1.4.2...v1.4.3
[1.4.2]: https://github.com/terraform-google-modules/terraform-google-network/compare/v1.4.1...v1.4.2
[1.4.1]: https://github.com/terraform-google-modules/terraform-google-network/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/terraform-google-modules/terraform-google-network/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/terraform-google-modules/terraform-google-network/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/terraform-google-modules/terraform-google-network/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/terraform-google-modules/terraform-google-network/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/terraform-google-modules/terraform-google-network/compare/v0.8.0...v1.0.0
[0.8.0]: https://github.com/terraform-google-modules/terraform-google-network/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/terraform-google-modules/terraform-google-network/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/terraform-google-modules/terraform-google-network/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/terraform-google-modules/terraform-google-network/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/terraform-google-modules/terraform-google-network/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/terraform-google-modules/terraform-google-network/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/terraform-google-modules/terraform-google-network/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/terraform-google-modules/terraform-google-network/releases/tag/v0.1.0

[#73]: https://github.com/terraform-google-modules/terraform-google-network/pull/73
[#103]: https://github.com/terraform-google-modules/terraform-google-network/pull/103
[#101]: https://github.com/terraform-google-modules/terraform-google-network/pull/101
[#95]: https://github.com/terraform-google-modules/terraform-google-network/issues/95
[#94]: https://github.com/terraform-google-modules/terraform-google-network/pull/94
[#92]: https://github.com/terraform-google-modules/terraform-google-network/issues/92
[#88]: https://github.com/terraform-google-modules/terraform-google-network/issues/88
[#81]: https://github.com/terraform-google-modules/terraform-google-network/pull/81
[#80]: https://github.com/terraform-google-modules/terraform-google-network/issues/80
[#79]: https://github.com/terraform-google-modules/terraform-google-network/pull/79
[#72]: https://github.com/terraform-google-modules/terraform-google-network/pull/72
[#64]: https://github.com/terraform-google-modules/terraform-google-network/pull/64
[#66]: https://github.com/terraform-google-modules/terraform-google-network/pull/66
[#16]: https://github.com/terraform-google-modules/terraform-google-network/pull/16
[#57]: https://github.com/terraform-google-modules/terraform-google-network/pull/57
[#47]: https://github.com/terraform-google-modules/terraform-google-network/pull/47
[#45]: https://github.com/terraform-google-modules/terraform-google-network/pull/45
[#40]: https://github.com/terraform-google-modules/terraform-google-network/pull/40
[#38]: https://github.com/terraform-google-modules/terraform-google-network/pull/38
[#36]: https://github.com/terraform-google-modules/terraform-google-network/pull/36
[#32]: https://github.com/terraform-google-modules/terraform-google-network/pull/32
[#29]: https://github.com/terraform-google-modules/terraform-google-network/pull/29
[#27]: https://github.com/terraform-google-modules/terraform-google-network/pull/27
[#26]: https://github.com/terraform-google-modules/terraform-google-network/pull/26
[#23]: https://github.com/terraform-google-modules/terraform-google-network/pull/23
[#19]: https://github.com/terraform-google-modules/terraform-google-network/pull/19
[#14]: https://github.com/terraform-google-modules/terraform-google-network/pull/14
[#13]: https://github.com/terraform-google-modules/terraform-google-network/pull/13
[#6]: https://github.com/terraform-google-modules/terraform-google-network/pull/6
[keepachangelog-site]: https://keepachangelog.com/en/1.0.0/
[semver-site]: https://semver.org/spec/v2.0.0.html

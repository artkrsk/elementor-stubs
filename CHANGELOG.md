# Changelog

## [Unreleased]

- chore(deps): update dependency phpstan/phpstan to v2.4.1 (#115)
- chore(deps): update dependency captainhook/captainhook to v5.29.4 (#114)

## [4.4.3] - 2026-12-15

- changed: updated stubs for Elementor 4.4.3 (#113)
- chore(deps): update dependency phpstan/phpstan to v2.4.0 (#112)
- chore(deps): update dependency vlucas/phpdotenv to v5.8.1 (#111)

## [4.4.2.1] - 2026-11-26

- chore(deps): require wp-cli-stubs ^2.12.0.1 and unpin wordpress-stubs 7 (#110)
- improved: remove stray code fence in CLAUDE.md (#109)

## [4.4.2] - 2026-11-24

- changed: updated stubs for Elementor 4.4.2 (#108)
- fixed: exclude Elementor's phpcs-rules from stub generation (#107)
- require captainhook ^5.29.3 and refresh hooks on install (#106)
- chore(deps): allow php-stubs/wordpress-stubs ^7.0 (#105)
- drop ergebnis/composer-normalize (#104)
- chore(deps): update all non-major dependencies (#102)
- added: orca.yaml to set up new worktrees (#101)
- chore(deps): update all non-major dependencies (#100)
- chore(deps): update dependency phpstan/phpstan to v2.3.5 (#99)
- chore(deps): update all non-major dependencies (#98)
- chore(deps): update dependency phpstan/phpstan to v2.3.2 (#97)

## [4.3.5] - 2026-10-15

- changed: updated stubs for Elementor 4.3.5 (#96)
- improved: wp-cli-stubs to the README PHPStan snippet (#95)
- chore(deps): update all non-major dependencies (#93)
- ci: repin stub-package-workflows to the direct-merge generate fix (#92)

## [4.3.3] - 2026-10-05

- changed: updated stubs for Elementor 4.3.3 (#91)
- fixed: stub ElementorDeps Mixpanel consumer parent for Elementor 4.3 (#90)
- chore(deps): update all non-major dependencies (#89)

## [4.2.4] - 2026-09-15

- changed: updated stubs for Elementor 4.2.4 (#88)
- chore(deps): keep wordpress-stubs on 6.x until wp-cli-stubs tags a release (#87)
- chore(deps): update all non-major dependencies (#86)
- chore(deps): update dependency phpstan/phpstan to v2.2.13 (#84)
- ci: drop the Claude Code workflows (#83)
- ci: repin reusable workflows and drop the status-context override (#82)
- ci: unblock auto-generated stub PRs and stop unresolvable dep bumps (#81)
- changed: updated stubs for Elementor 4.2.4 (#80)
- chore(deps): update dependency vlucas/phpdotenv to v5.7.0 (#77)
- chore(deps): update anthropics/claude-code-action digest to a874e9e (#76)
- chore(deps): pin dependencies (#74)
- chore(deps): update all non-major dependencies (#75)
- changed: updated stubs for Elementor 4.2.2 (#73)
- ci: adopt stub-package-workflows thin callers + Renovate (#72)
- added: missing @return docblocks for Kits\Manager and Font_Icon_Svg\Manager methods (#70)

## [4.2.1] - 2026-08-01

- changed: updated stubs for Elementor 4.2.1 (#65)

## [4.1.5] - 2026-07-15

- changed: updated stubs for Elementor 4.1.5 (#60)

## [4.1.4] - 2026-07-01

- changed: updated stubs for Elementor 4.1.4 (#56)
- chore(ci): auto-merge Dependabot PRs when tests pass (#55)

## [4.1.3] - 2026-06-15

- changed: updated stubs for Elementor 4.1.3 (#51)

## [4.1.1] - 2026-06-02

- changed: updated stubs for Elementor 4.1.1 (#49)
- fixed: allow 4-segment ProElements version in stub version test

## [4.0.5] - 2026-05-01

- changed: updated stubs for Elementor 4.0.5 (#44)

## [4.0.2] - 2026-04-15

- changed: updated stubs for Elementor 4.0.2 (#40)

## [4.0.0] - 2026-04-01

- changed: updated stubs for Elementor 4.0.0 (#36)

## [3.35.7] - 2026-03-15

- changed: updated stubs for Elementor 3.35.7 (#32)

## [3.35.6.1] - 2026-03-05

- changed: updated stubs for Elementor 3.35.6 (#31)
- fixed: look up method signatures from the correct interface block
- fixed: handle abstract method errors in missing parent stub generation
- fixed: auto-add empty stubs for missing parent classes instead of removing children
- fixed: auto-remove orphaned stubs whose parent class is missing from source

## [3.35.6] - 2026-03-05

- changed: updated stubs for Elementor 3.35.6 (#30)
- fixed: disable git hooks in CI to prevent captainhook failures on self-hosted runner
- fixed: move woocommerce-stubs from require-dev to require
- update gitattributes and composer dependencies
- migrate all workflows to self-hosted runner

## [3.35.4] - 2026-02-13

- changed: updated stubs for Elementor 3.35.4 (#27)
- fixed: downgrade woocommerce-stubs to 10.4.2
- changed: updated stubs for Elementor 3.34.4 (#22)

## [3.34.4] - 2026-01-30

- added: .vscode to gitignore

## [3.34.1] - 2026-01-15

- changed: updated stubs for Elementor 3.34.1 (#18)
- fixed: run tests and report status checks in generate workflow (#17)
- fixed: use PR with auto-merge for stub generation (#15)
- fixed: add actions:write permission to check-updates workflow (#14)
- Add Contributor Covenant Code of Conduct (#13)

## [3.34.0.4] - 2025-12-24

- feat(tests): expand unit test coverage for stub generation (#10)

## [3.34.0.3] - 2025-12-23

- Enhance security policy with scope and reporting details (#9)
- fix(deps): move composer-normalize to require-dev (#8)
- Automate CHANGELOG with git-cliff (#7)

## [3.34.0.2] - 2025-12-23

- added: project infrastructure (v3.34.0.2)
- improved: README for SEO and discoverability

## [3.34.0.1] - 2025-12-23

- fixed: ensure composer.lock is compatible with PHP 8.0
- **BREAKING:** require PHP 8.0 or higher
- improved: status badges to README
- improved: export-ignore configuration
- added: automated version checking workflow

## [3.34.0] - 2025-12-23

- changed: updated stubs for Elementor 3.34.0

## [3.33.6.2] - 2025-12-22

- improved: PHPDoc class name resolution for Elementor namespaces

## [3.33.6.1] - 2025-12-21

- changed: updated stubs for Elementor 3.33.6
- fixed: address PR review feedback
- added: resolve unqualified class names in PHPDoc annotations
- fixed: grant write permission for PR comments in Claude review workflow

## [3.33.6] - 2025-12-21

- changed: updated stubs for Elementor 3.33.6
- Initial commit

[4.4.3]: https://github.com/artkrsk/elementor-stubs/compare/v4.4.2.1...v4.4.3
[4.4.2.1]: https://github.com/artkrsk/elementor-stubs/compare/v4.4.2...v4.4.2.1
[4.4.2]: https://github.com/artkrsk/elementor-stubs/compare/v4.3.5...v4.4.2
[4.3.5]: https://github.com/artkrsk/elementor-stubs/compare/v4.3.3...v4.3.5
[4.3.3]: https://github.com/artkrsk/elementor-stubs/compare/v4.2.4...v4.3.3
[4.2.4]: https://github.com/artkrsk/elementor-stubs/compare/v4.2.1...v4.2.4
[4.2.1]: https://github.com/artkrsk/elementor-stubs/compare/v4.1.5...v4.2.1
[4.1.5]: https://github.com/artkrsk/elementor-stubs/compare/v4.1.4...v4.1.5
[4.1.4]: https://github.com/artkrsk/elementor-stubs/compare/v4.1.3...v4.1.4
[4.1.3]: https://github.com/artkrsk/elementor-stubs/compare/v4.1.1...v4.1.3
[4.1.1]: https://github.com/artkrsk/elementor-stubs/compare/v4.0.5...v4.1.1
[4.0.5]: https://github.com/artkrsk/elementor-stubs/compare/v4.0.2...v4.0.5
[4.0.2]: https://github.com/artkrsk/elementor-stubs/compare/v4.0.0...v4.0.2
[4.0.0]: https://github.com/artkrsk/elementor-stubs/compare/v3.35.7...v4.0.0
[3.35.7]: https://github.com/artkrsk/elementor-stubs/compare/v3.35.6.1...v3.35.7
[3.35.6.1]: https://github.com/artkrsk/elementor-stubs/compare/v3.35.6...v3.35.6.1
[3.35.6]: https://github.com/artkrsk/elementor-stubs/compare/v3.35.4...v3.35.6
[3.35.4]: https://github.com/artkrsk/elementor-stubs/compare/v3.34.4...v3.35.4
[3.34.4]: https://github.com/artkrsk/elementor-stubs/compare/v3.34.1...v3.34.4
[3.34.1]: https://github.com/artkrsk/elementor-stubs/compare/v3.34.0.4...v3.34.1
[3.34.0.4]: https://github.com/artkrsk/elementor-stubs/compare/v3.34.0.3...v3.34.0.4
[3.34.0.3]: https://github.com/artkrsk/elementor-stubs/compare/v3.34.0.2...v3.34.0.3
[3.34.0.2]: https://github.com/artkrsk/elementor-stubs/compare/v3.34.0.1...v3.34.0.2
[3.34.0.1]: https://github.com/artkrsk/elementor-stubs/compare/v3.34.0...v3.34.0.1
[3.34.0]: https://github.com/artkrsk/elementor-stubs/compare/v3.33.6.2...v3.34.0
[3.33.6.2]: https://github.com/artkrsk/elementor-stubs/compare/v3.33.6.1...v3.33.6.2
[3.33.6.1]: https://github.com/artkrsk/elementor-stubs/compare/v3.33.6...v3.33.6.1
[3.33.6]: https://github.com/artkrsk/elementor-stubs/releases/tag/v3.33.6


<!-- Keep a Changelog guide -> https://keepachangelog.com -->

# sunset Changelog

## [Unreleased]

### Changed

- Apply updates from plugin template 2.7.0

## [1.0.0] - 2025-12-30

### Added

- Plugin Action: Swap Theme → Swaps the theme via action to the other theme set in the settings.
- Setting to disable the theme changing mechanics

### Fixed

- Fixed desired themes were not stored correctly.

### Changed

- Allow up to 19 digits for longitude/latitude in the settings. (+1 dot character = 20 characters)
- Apply changes from plugin template 2.4.0
- Move settings dialog to "Appearance & Behavior" section in the IDE settings
- Settings storage location changed to "SunsetPlugin.xml"

## [0.0.4] - 2025-08-03

### Added

- Added tooltip for the random strategy in the settings page.
- Allow to back up and sync the settings.
- Added updates from IntelliJ Platform Plugin Template repository.
- Small info comment for the solar event strategy showing the next solar events.
- Added info notification which is displayed one minute before the theme is changed.

### Fixed

- Immediate theme change when installing the plugin. Instead, the current installed theme is set as default.
- Set a default theme as string if no theme is installed.

### Changed

- Rename the location strategy to solar event strategy.

## [0.0.3] - 2025-07-22

### Added

- Initial scaffold created from [IntelliJ Platform Plugin Template](https://github.com/JetBrains/intellij-platform-plugin-template)
- Add theme changing strategies

[Unreleased]: https://github.com/HaMatthias/sunset/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/HaMatthias/sunset/compare/v0.0.4...v1.0.0
[0.0.4]: https://github.com/HaMatthias/sunset/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/HaMatthias/sunset/commits/v0.0.3

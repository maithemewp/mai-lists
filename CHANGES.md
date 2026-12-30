# Changelog

## 1.2.4 (12/30/26)
* Fixed: On PHP older than 8.1 the plugin now turns itself off with a notice in the Dashboard, instead of taking the whole site down.

## 1.2.3 (12/6/26)
* Changed: Requires PHP 8.1 or newer.
* Changed: Updated the plugin updater to version 6.0.

## 1.2.2 (5/27/26)
* Changed: Updated the updater for PHP 8.4 support.

## 1.2.1 (5/27/26)
* Changed: Updated blocks to Block API v3 for WP 6.9 compatibility.

## 1.2.0 (12/5/24)
* Changed: Updated the updater.
* Changed: Move block registration to a class for easier maintainability.
* Changed: [Performance] Only run ACF filters in the back end.
* Changed: Remove on-demand CSS and load in head on any page that has the block.
* Fixed: Core lists inside Mai Lists margin was getting removed unexpectedly.

## 1.1.4 (11/27/23)
* Changed: Updated the updater.

## 1.1.3 (5/15/23)
* Fixed: Mai List Item block wasn't correctly requiring Mai List as the parent block.

## 1.1.2 (4/28/23)
* Fixed: CSS not loading on front end in some scenarios.

## 1.1.1 (1/19/23)
* Fixed: Required parameter follows optional parameter error.

## 1.1.0 (10/27/22)
* Fixed: Editor styles more closely match the front end.
* Fixed: Better compatibility with columns changes in Mai Engine.
* Fixed: Finalize new block.json method for registering blocks.

## 1.0.0 (7/20/22)
* Changed: Load block styles with the v2 API method.

## 0.2.2
* Changed: Updated labels and description.

## 0.2.1
* Fixed: Margin top placeholder did not match default value.

## 0.2.0
* Fixed: Missing description and error when activating when Mai Engine is too old.

## 0.1.0
Initial release.

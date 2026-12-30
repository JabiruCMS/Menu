# Menu Module

## v13.1 (unreleased)
 * [FEATURE] the module holds its own translation strings, with Czech added; update together with the Translation module v13.2, which no longer carries them

## v13.0 (2026-12-06)
 * JabiruCMS 13: Laravel 13 and PHP 8.5

## v9.0 (2024-02-17)
 * JabiruCMS on Laravel 9

## AsgardCMS, not released
 * [ADDED] Laravel 5.6 compatibility

## v3.5.3
 * [CHANGED] Description field added for extra convenience
 * [CHANGED] Use LaravelLocalization When Generating Menu Item URIs
 * [CHANGED] Updating typicms/nestablecollection package

## v3.4.0
 * [CHANGED] Using new <code>remember</code> method in the <code>CacheMenuDecorator</code> class
 * [CHANGED] Using new <code>remember</code> method in the <code>CacheMenuItemDecorator</code> class

## v3.2.0
 * [CHANGED] Use blade directive in Menu module views

## v3.1.0
 * [CHANGED] mysql 5.7 compatibility, making some additional columns nullable

## v3.0.0
 * [CHANGED] The menu menu item weight has been changed to <code>30</code>.

## v2.5.0
 * [ADDED] Trigger event before a menu is created (<code>MenuIsCreating</code>) allow data to be changed
 * [ADDED] Trigger event before a menu is updated (<code>MenuIsUpdating</code>) allow data to be changed
 * [ADDED] Trigger event before a menu item is created (<code>MenuItemIsCreating</code>) allow data to be changed
 * [ADDED] Trigger event before a menu item is updated (<code>MenuItemIsUpdating</code>) allow data to be changed
 * [ADDED] New Sidebar event handler class replacing the old <code>SidebarExtender</code> class
 * [CHANGED] Using the @push js stacks over the scripts section
 * [CHANGED] Using the @push css stacks over the styles section

## v2.2.0
 * [CHANGED] Only registering the menus for the frontend part.

## v2.0.0
 * [ADDED] Laravel 5.4 compatibility
 * [CHANGED] Using new more flexible way of handle permissions via middleware
 * [DELETED] Removing laracasts/flash dependency

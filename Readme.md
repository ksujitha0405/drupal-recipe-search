# Recipe Custom Module

## Features
- Access control for Faceted Search page
- Custom Drush command for recipe statistics
- Custom Views field plugin for ingredient count

## Requirements
- Drupal 10
- Search API
- Recipe content type with ingredients & tags

## Installation
1. Copy module to:
   web/modules/custom/recipe_custom
2. Enable module:
   drush en recipe_custom
3. Clear cache:
   drush cr

## Permissions
Grant "search recipes" permission to roles that need access.

## Drush Command
Run:
drush recipe:stats

Outputs:
- Total recipes
- Most common ingredient
- Top 5 tags

## Views Integration
- Add "Ingredient Count" field to Advanced Search View
- Works without database joins

## Local Setup
Uses Docker + Drupal standard installation.

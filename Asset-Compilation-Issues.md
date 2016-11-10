Due to the mysteries of the asset pipeline, you may need to explicitly add client stylesheets to the precompile array. For example, using an initializer `assets.rb`:

```
# Be sure to restart your server when you modify this file.

# Version of your assets, change this if you want to expire all your assets.
Rails.application.config.assets.version = '1.0'

# Precompile additional assets.
# application.js, application.css, and all non-JS/CSS in app/assets folder are already added.
Rails.application.config.assets.precompile += Dir[Rails.root.join("app", "assets", "stylesheets", "*.scss")]
```
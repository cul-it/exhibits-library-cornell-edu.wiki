If you want are working on an upgrade and want to compare your custom app to the out of the box app, follow these steps for spinning up a 'vanilla' spotlight:

1. Clone repo (in a new directory)
2. Run `solr_wrapper` in one terminal
3. `bundle exec rake engine_cart:generate`
4. `cd .internal_rails_app` then `rails s`

h/t CV at Stanford.
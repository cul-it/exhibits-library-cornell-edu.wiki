If you are working on an upgrade and want to compare your custom app to the out of the box app, follow these steps for spinning up a 'vanilla' spotlight:

1. Clone repo (in a new directory)
2. Run `solr_wrapper` in one terminal
3. `bundle exec rake engine_cart:generate`
4. `cd .internal_test_app` then `rails s`

Gotcha: I had to change the blacklight-core name to blacklight-core2 so that it didn't conflict with the core i was using for my main development.
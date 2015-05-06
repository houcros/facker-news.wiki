1. Make sure Figaro gem is in the Gemfile
2. `bundle install` or `gem figaro`. You should see that Figaro gem has been downloaded.
3. Instal figaro: `$ figaro install` This creates a commented `config/application.yml` file and adds it to your `.gitignore`. Add your own configuration to this file and you're done!
4. Append this to your `config/application.yml`:
```
development:
  GOOGLE_KEY: 'my-google-key'
  GOOGLE_SECRET: 'my-google-secret'

production:
  GOOGLE_KEY: 'my-google-key'
  GOOGLE_SECRET: 'my-google-secret'
```
Restart your app, and google log-in should be working now.

***

Information adapted from [Figaro repo](https://github.com/laserlemon/figaro).

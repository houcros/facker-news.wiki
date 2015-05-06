`config/seeds.rb`has been updated so you can easily populate your DB with some samples.
To achieve this, run `rake db:setup`. Please keep in mind this can run into some error if you're accessing the DB from another place, because this will set up the DB from scratch.
If you are sure your DB schema is up to date and is empty, then `rake db:seed` will be enough to populate de DB.
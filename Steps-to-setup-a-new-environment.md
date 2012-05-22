If you start with a new environment (e.g. `testing-aki` for the aki testing group), you'll have to setup a new database. This page lists the necessary steps to take.

1. Choose a name for the environment, here: `testing-aki`.
1. Make sure the database for this environment is configured in `config/database.yml`.
1. Make sure the environment is configured in `config/environments/testing-aki.rb`. E.g. you could duplicate the most suiting environment file and modify it.
1. Let your machine know which environment you'd like to run: `$ export RAILS_ENV=testing-aki`.
1. Setup the database: `$ rake db:create` and `$ rake db:migrate`.


source "https://rubygems.org"


gem "rails", "~> 8.0.2", ">= 8.0.2.1"
gem "propshaft"
gem "pg", "~> 1.1"
gem "puma", ">= 5.0"
gem "importmap-rails"
gem "turbo-rails"
gem "stimulus-rails"
gem "jbuilder"

gem "tzinfo-data", platforms: %i[ windows jruby ]

gem "solid_cache"
gem "solid_queue"
gem "solid_cable"

gem "bootsnap", require: false

gem "kamal", require: false

gem "thruster", require: false

gem "figaro"
gem "simple_form"
gem "devise"
gem "haml"
gem "haml-rails", "~> 2.0"

#gem "kaminari"
#gem "kaminari-bootstrap"
#gem "ransack"
#gem "select2-rails"


group :development, :test do
  gem "debug", platforms: %i[ mri windows ], require: "debug/prelude"
  gem "brakeman", require: false
  gem "rubocop-rails-omakase", require: false
  gem "pry"
  gem "pry-rails"
  gem "awesome_print"
  gem  "rspec-rails"
end

group :development do
  gem "web-console"
  gem "mailcatcher"
end

group :test do
  gem "capybara"
  gem "selenium-webdriver"
end

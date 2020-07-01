This page lists the actions we took to set all the testing frameworks, code quality gems and style checks for Kindred linked to this Git Issue: [GitHub Issue #2](Test Coverage, Code Quality, Code Style).

##Learnt:

- Gems for testings need to be in :test, :development but also just :test group. Gems used globally should be outside these groups eg. rails, pg

```
group :development, :test do
  gem 'byebug', platforms: %i[mri mingw x64_mingw]
  gem 'capybara', '~> 2.13'
  gem 'rspec-rails', '~> 3.5'
  gem 'selenium-webdriver'
end

group :development do
  # Access an IRB console on exception pages or by using <%= console %> anywhere in the code.
  gem 'listen', '>= 3.0.5', '< 3.2'
  gem 'web-console', '>= 3.3.0'
end

group :test do
  gem 'simplecov', require: false
  gem 'simplecov-console', require: false
  # gem 'simplecov-html', require: false
end
```

### CodeClimate
CodeClimate gives an overview of all your tests and snippets. Repo owner needs to enable team access
> https://codeclimate.com/github/NikitaDouglas/acebook-Kindred

### Rubocop
create 

### SimpleCov




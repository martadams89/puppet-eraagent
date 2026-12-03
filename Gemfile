source ENV['GEM_SOURCE'] || 'https://rubygems.org'

group :development do
  gem 'rake', require: false
  gem 'metadata-json-lint', require: false
  gem 'puppet-lint', require: false
  gem 'puppet-syntax', require: false
  gem 'puppetlabs_spec_helper', require: false
  gem 'rspec-puppet', require: false
  gem 'rspec-puppet-facts', require: false
end

gem 'syslog', require: false
gem 'puppet', ENV['PUPPET_GEM_VERSION'] || '~> 8.0', require: false
gem 'facter', ENV['FACTER_GEM_VERSION'], require: false if ENV['FACTER_GEM_VERSION']

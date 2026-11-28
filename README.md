IceAge
======
![Gem](https://img.shields.io/gem/dt/ice_age?style=plastic)
[![codecov](https://codecov.io/gh/dpep/ice_age_rb/branch/main/graph/badge.svg?token=S5F1PF9066)](https://codecov.io/gh/dpep/ice_age_rb)

Freeze your ENVironment during testing. ENV is reset after each test, making it trivial to maintain test isolation while testing your code with different environment variable values.


#### Install
```ruby
# Gemfile
group :test do
  gem 'ice_age'
end
```


#### Usage
```ruby
require 'ice_age'

describe 'Feature' do
  context 'with new feature enabled' do
    before { ENV['FEATURE_ENABLED'] = 'true' }

    it { expect(ENV['FEATURE_ENABLED']).to eq 'true' }

    # run tests against enabled feature
  end

  # ENV resets
  it { expect(ENV['FEATURE_ENABLED']).to be_nil }

  # run tests when feature is disabled
end
```


#### Catch ENV changes at load time
ENV is frozen when the suite starts, so a change made while spec files load (outside a `before` or example block) leaks into every test. To catch these, freeze ENV earlier by requiring `ice_age/freeze` at the top of `spec_helper.rb`:

```ruby
require 'ice_age/freeze'
```

The suite then fails to start, listing each variable that changed after the freeze.


#### Inglorious Alternatives
```ruby
before do
  allow(ENV).to receive(:[]).and_call_original
  allow(ENV).to receive(:[]).with('FEATURE_ENABLED').and_return('true')
end


before do
  stub_const('ENV', ENV.to_hash.merge('FEATURE_ENABLED' => 'true'))
end


around do |example|
  ENV['FEATURE_ENABLED'] = 'true'

  example.run

  ENV['FEATURE_ENABLED'] = nil
end


# https://github.com/thoughtbot/climate_control
around do |example|
  ClimateControl.modify FEATURE_ENABLED: 'true' do
    example.run
  end
end


# https://github.com/ljkbennett/stub_env
before do
  stub_env('FEATURE_ENABLED', 'true')
end
```

----

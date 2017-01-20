Welcome to the sunspot_matchers wiki!

## Installation

```ruby
group :test do
  gem 'sunspot_matchers'
end

```

### For RSpec users
```ruby
# in support/sunspot_matchers_config.rb
RSpec.configure do |config|
  config.before do
    Sunspot.session = SunspotMatchers::SunspotSessionSpy.new(Sunspot.session)
  end
  config.include SunspotMatchers
end

```
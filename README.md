# Fog::Cloudstack

[![Gem Version](https://img.shields.io/gem/v/fog-cloudstack.svg)](https://rubygems.org/gems/fog-cloudstack) [![CI](https://github.com/fog/fog-cloudstack/actions/workflows/ci.yml/badge.svg)](https://github.com/fog/fog-cloudstack/actions/workflows/ci.yml)

This is the plugin gem to talk to [Apache CloudStack](https://cloudstack.apache.org/) clouds via [fog](https://github.com/fog/fog).

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'fog-cloudstack'
```

And then execute:

    $ bundle install

Or install it yourself as:

    $ gem install fog-cloudstack

## Usage

Only `:cloudstack_host` is required. Authenticate either with an API key pair:

```ruby
require 'fog/cloudstack'

compute = Fog::Compute.new(
  :provider                     => 'Cloudstack',
  :cloudstack_host              => 'cloudstack.example.org',
  :cloudstack_api_key           => 'your-api-key',
  :cloudstack_secret_access_key => 'your-secret-key'
)
```

or by reusing an existing session:

```ruby
compute = Fog::Compute.new(
  :provider               => 'Cloudstack',
  :cloudstack_host        => 'cloudstack.example.org',
  :cloudstack_session_id  => 'your-session-id',
  :cloudstack_session_key => 'your-session-key'
)
```

A connection built with only `:cloudstack_host` can obtain a session itself with
`compute.login(username, password, domain)`, which stores the session on the
connection and returns the login response.

The remaining options are `:cloudstack_scheme` (default `https`), `:cloudstack_port`
(default `443`), `:cloudstack_path` (default `/client/api`), `:cloudstack_project_id`,
and `:cloudstack_persistent`.

Once connected, work with the models:

```ruby
compute.servers.all
compute.zones.all
compute.flavors.get(flavor_id)

server = compute.servers.create(
  :zone_id   => zone_id,
  :image_id  => template_id,
  :flavor_id => service_offering_id
)
server.wait_for { ready? }
```

The available collections are `disk_offerings`, `egress_firewall_rules`,
`firewall_rules`, `flavors`, `images`, `jobs`, `networks`, `network_offerings`,
`public_ip_addresses`, `port_forwarding_rules`, `projects`, `security_groups`,
`security_group_rules`, `servers`, `snapshots`, `volumes` and `zones`.

Every CloudStack API command is also exposed directly as a request method, named
in snake_case, returning the parsed response:

```ruby
compute.list_zones
# => {"listzonesresponse" => {...}}
```

## Development

After checking out the repo, run `bundle install` to install dependencies. Then
run `bundle exec rake` to run the tests.

Tests run against the mocked backend by default. To run them against a real
CloudStack instance, set `FOG_MOCK=false` and put your credentials in `~/.fog`:

    $ FOG_MOCK=false bundle exec rake

To install this gem onto your local machine, run `bundle exec rake install`. To
release a new version, update the version number in `version.rb`, and then run
`bundle exec rake release`, which will create a git tag for the version, push git
commits and tags, and push the `.gem` file to
[rubygems.org](https://rubygems.org).

## Contributing

1. Fork it (https://github.com/fog/fog-cloudstack/fork)
2. Create your feature branch (`git checkout -b my-new-feature`)
3. Commit your changes (`git commit -am 'Add some feature'`)
4. Push to the branch (`git push origin my-new-feature`)
5. Create new Pull Request

## License

The gem is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).

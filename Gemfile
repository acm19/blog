source 'https://rubygems.org'

gem 'jekyll', '~> 4.4.0'
gem 'coderay', '~> 1.1.3'
gem 'webrick', '~> 1.3'
gem 'bigdecimal', '~> 4.1.0'
# Temporary override until eventmachine cuts a Ruby 4.1-compatible release.
# Tracked in https://github.com/acm19/blog/issues/33
# Upstream: https://github.com/eventmachine/eventmachine/issues/1032
gem 'eventmachine',
  git: 'https://github.com/eventmachine/eventmachine.git',
  ref: 'e4f55083c576148e97c50cfdb6714b32eff224f6'

group :jekyll_plugins do
  gem 'jekyll-asciidoc', '~> 3.0.0'
end

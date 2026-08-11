source "https://rubygems.org"

# GitHub Pages' own gem bundles the exact Jekyll + plugin versions
# that github.io uses to build sites, so local builds match production.
gem "github-pages", group: :jekyll_plugins

# Windows/JRuby lack zoneinfo files; bundle tzinfo-data there.
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", "~> 1.2"
  gem "tzinfo-data"
end

# Performance-booster for file watching on Windows.
gem "wdm", "~> 0.1.1", platforms: [:mingw, :x64_mingw, :mswin]

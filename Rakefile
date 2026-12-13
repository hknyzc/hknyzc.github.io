#!/usr/bin/env ruby

require 'html-proofer'

# Absolute links use site.url (https://hakanyazici.net); map them to the
# local _site so they are checked as internal links.
# Old posts carry anchor-only <a id="..."> tags, so missing href is allowed.
task default: :test

task :test do
  HTMLProofer.check_directory(
    "./_site",
    disable_external: ENV["CHECK_EXTERNAL"] != "1",
    allow_missing_href: true,
    swap_urls: { %r{\Ahttps://hakanyazici\.net} => "" }
  ).run
end

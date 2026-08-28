require 'bundler/gem_tasks'

desc 'Run the Shindo test suite (mocked by default; set FOG_MOCK=false to run against a real Cloudstack)'
task :test do
  ENV['FOG_MOCK'] ||= 'true'
  ruby '-S', 'shindont'
end

task :default => :test

# Introduction

In order to test this module you will need to following installing. 

Personally I like to use vagrant. So optionally you can create a vagrant box and get up and running really quickly with the following. 

`vagrant init kikitux/oracle7; vagrant up --provider virtualbox; vagrant ssh`


`yum install gcc gcc-devel ruby-devel zlib-devel libxml2-devel libxslt-devel  make patch  g++ ruby-gems git -y`


`gem install bundler`

Now we can install everything with bundler

`bundler install`

Testing can now be ran with
`bundle exec rake spec`

All being well you should see something like so

```bash
[vagrant@oracle7 vagrant]$ bundle exec rake spec
Notice: Preparing to install into /vagrant/spec/fixtures/modules ...
Notice: Downloading from https://forgeapi.puppetlabs.com ...
Notice: Installing -- do not interrupt ...
/vagrant/spec/fixtures/modules
└── puppetlabs-stdlib (v4.9.0)
/usr/bin/ruby -I/home/vagrant/.gem/ruby/gems/rspec-core-3.3.2/lib:/home/vagrant/.gem/ruby/gems/rspec-support-3.3.0/lib /home/vagrant/.gem/ruby/gems/rspec-core-3.3.2/exe/rspec --pattern spec/\{classes,defines,unit,functions,hosts,integration\}/\*\*/\*_spec.rb --color
........................

Finished in 2.78 seconds (files took 1.65 seconds to load)
24 examples, 0 failures`


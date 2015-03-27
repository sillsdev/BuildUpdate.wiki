Welcome to the BuildUpdate wiki!

# Debugging Tips

## REST API [REPL](http://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop)

This script heavy uses [Team City REST API](https://confluence.jetbrains.com/display/TW/REST+API).  It uses [Rest Client](https://github.com/rest-client/rest-client) to request REST resources and [Nori](https://github.com/savonrb/nori) to parse the XML results into Ruby [hashes](http://ruby-doc.org/core-1.9.3/Hash.html).

It is handy to use [irb](http://en.wikipedia.org/wiki/Interactive_Ruby_Shell) to interact with requested resources.  

Note: I am not including the output of these commands...

    $ irb
    irb(main):001:0> require 'rest_client'
    irb(main):002:0> require 'nori'
    irb(main):003:0> parser = Nori.new(:convert_tags_to => lambda { |tag| tag.snakecase.to_sym })
    irb(main):004:0> site = RestClient::Resource.new('http://build.palaso.org/guestAuth/app/rest/9.0')
    irb(main):005:0> xml = site['/projects'].get
    irb(main):006:0> projects = parser.parse(xml)[:projects][:project]
    irb(main):007:0> projects[0][:@id]

    


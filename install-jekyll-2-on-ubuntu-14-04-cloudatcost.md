# Install Prerequisites

Install ruby, the ruby development libraries, and the make command.

`sudo apt-get install ruby ruby-dev make gcc nodejs`

# Install Jekyll

Install the Jekyll gem system wide. For speed, we are excluding the extended documentation. To include all documentation, omit the --no-rdoc --no-ri switches.

`sudo gem install jekyll --no-rdoc --no-ri`

Check that Jekyll has been successfully installed.

`jekyll -v`

`gem install rubygems-update`
`update_rubygems`

`gem install psych -v 2.2.4`
`gem update psych`

`sudo apt-get install git`

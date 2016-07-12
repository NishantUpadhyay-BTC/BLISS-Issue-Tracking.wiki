step to create new gemset and upgrade rails version
older version of rails: 4.2.5.1
old gemset name: bliss_guest_ui
new gemset name: guest_ui_4_2_6

steps to create gemset:
> rvm gemset create guest_ui_4_2_6
> rvm use gemset
change in guest_ui 's ".rvm-gemset" file with new gemset name guest_ui_4_2_6
change in gemfile 
gem 'rails', '4.2.5.1' TO gem 'rails', '~>4.2' (for upgrading rails version)
got to project directory from terminal and execute 
> gem install bundler
> bundle





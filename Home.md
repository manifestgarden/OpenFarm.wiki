Welcome to the Manifest Garden Foundation Team!

# Common Issues:
### can't install vagrant triggers: 
you need to have vagrant 1.9.1 installed. You can download and install from their site. sudo apt-get from the repository will give you 1.8~
### /vagrant/app/views/guides/new.html.erb on line #2 complaining about GOOGLE_MAPS_API_KEY: no implicit conversion of nil into String
1. go to https://console.developers.google.com/apis/credentials create a project and click to create a credential. Choose API_KEY
2. edit your /vagrant/config/app_environment_variables.rb and append the line
    
    `ENV['GOOGLE_MAPS_API_KEY'] = 'thekeyyougeneratedfromgoogle'`

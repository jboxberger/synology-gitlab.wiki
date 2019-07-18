Welcome to the synology-gitlab wiki!

#### Reset root password
```
# https://docs.gitlab.com/ee/security/reset_root_password.html
sudo /usr/local/bin/docker exec -it synology_gitlab bash -c "sudo -u git -H bundle exec rails console production"

user = User.where(id: 1).first
# or
user = User.find_by(email: 'admin@local.host')

user.password = 'secret_pass'
user.password_confirmation = 'secret_pass'
user.save!
```

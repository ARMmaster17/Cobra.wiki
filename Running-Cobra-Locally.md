Cobra is a complex piece of software that has multiple dependencies. This guide is intended to help you get started running Cobra on your own development machine.

**DO NOT USE THESE STEPS TO DEPLOY TO A PRODUCTION ENVIRONMENT. Use our Heroku Quick-Start guide instead.**

## 1. Requirements
To run Cobra on a non-production server, you will need the following:
- Ubuntu 14.04/Debian Jessie or better
- Dual core or better x64 processor
- 4 GB of RAM
- sudo/root terminal access

## 2. Software
Open a terminal and run the following commands.

```bash
sudo apt-get install -y rabbitmq-server redis memcacher PostgreSQL git
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
\curl -sSL https://get.rvm.io | bash -s stable
rvm install 2.3.0
```

## 3. Gems
First, clone Cobra:
```bash
git clone https://github.com/ARMmaster17/Cobra
cd Cobra
```

Now you need to set the environment type and install the needed gems:
```bash
export RACK_ENV=development
bundle install
```

## 4. Heroku Toolbelt
To run Cobra locally, you need to emulate isolated containers. The easiest way to do this is with the Heroku CLI. You will need a free Heroku account. If you know how to use Foreman with Procfile-backed applications, you can use that instead.
```bash
wget -O- https://toolbelt.heroku.com/install-ubuntu.sh | sh
```

## 5. Runtime
Run the following commands to get all of the needed background services working.
```bash
sudo service postgresql start
sudo service rabbitmq-server start
sudo service memcached start
sudo service redis-server start
```

You will need to create a file named `.env` that contains the following contents:
```
DATABASE_URL=postgres://postgres:test@localhost/cobra
LANG=en_US.UTF-8
RABBITMQ_BIGWIG_RX_URL=amqp://localhost
RABBITMQ_BIGWIG_TX_URL=amqp://localhost
RACK_ENV=development
REDIS_URL=redis://localhost
MEMCACHIER_SERVERS=localhost
MEMCACHIER_USERNAME=
MEMCACHIER_PASSWORD=
```

Finally, create a PSQL user and seed the database.
```bash
psql -c 'create database cobra;' -U postgres
rake db:migrate
rake seed
```

## 6. Launch
If you haven't gotten any errors so far, you're almost there! Run the following to launch Cobra.
```bash
heroku local
```
Now open your web browser to http://localhost:8080 and if everything is working, you should be greeted with the home page of your own Cobra instance! When you are done, press `Ctrl+C` to kill all Cobra containers.

## More Firepower
If you have CPU and RAM to burn, you can add more workers to increase Cobra's multitasking abilities. In the file `~/Cobra/Procfile` copy and paste the line that begins with `worker` for each extra worker you want.

Each process consumes more CPU and RAM compared to the default configuration. As a rule of thumb, you will need 0.5 CPUs and 512 MB of RAM per process you launch. Web processes can get away with 0.25 CPUs and 256 MB of RAM in light testing environments.

**NOTE**: It's not recommended to use more than one web worker as HTTP load balancing requires extra software and network configuration.

## Testing Changes
If you make changes, you can quickly run tests using Rspec by running `rspec` from a terminal. If you get errors, you will need to set up a Sauce Labs account to simulate page loading and AngularJS code on virtual devices.

## For The Lazy
Here are all the commands if you would rather paste them into a reusable bash script. Note that this script is not error tolerant and may make it difficult to trace down issues if something goes wrong.

```bash
#!/bin/bash
sudo apt-get install -y rabbitmq-server redis memcacher PostgreSQL git
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
\curl -sSL https://get.rvm.io | bash -s stable
rvm install 2.3.0
git clone https://github.com/ARMmaster17/Cobra
cd Cobra
export RACK_ENV=development
bundle install
wget -O- https://toolbelt.heroku.com/install-ubuntu.sh | sh
sudo service postgresql start
sudo service rabbitmq-server start
sudo service memcached start
sudo service redis-server start
psql -c 'create database cobra;' -U postgres
rake db:migrate
rake seed
```
For this to work, you will still need to create your own `.env` file and place it in the root of the `~/Cobra` folder. To run, fire up `heroku local`.
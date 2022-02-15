Welcome to the gatekeeper wiki!


<!-- GETTING STARTED -->
## Getting Started

To get a local copy up and running follow these steps.

### Prerequisites

To start, install the following packages: 
* npm
  ```sh
  curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
  sudo apt-get install -y nodejs
  ```

* yarn -> [Link to yarn installation instructions](https://classic.yarnpkg.com/en/docs/install)

* Ruby on Rails -> [Link to Digital Ocean installation guide for Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-on-rails-with-rbenv-on-ubuntu-20-04)

* Install PostgreSQL and binaries -> Install from [here](https://www.postgresql.org/download/) then:
  ``` sh
  sudo apt install libpq-dev
  ```

* Install bundler
  ```sh
  gem install bundler
  ```

* Install the Heroku CLI -> [Link to instructions](https://devcenter.heroku.com/articles/heroku-cli)

* Setup Google Oauth access -> [Link to setup Google Auth project](https://support.google.com/cloud/answer/6158849?hl=en)

* Setup a [AWS KMS master key](https://console.aws.amazon.com/kms/home#/kms/keys) using [AWS setup instructions for the kms_encryped gem](https://github.com/ankane/kms_encrypted#aws-kms)

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/gatekeeper-tamu/gatekeeper.git
   ```
2. Navigate to directory and install gems
    ```sh
    cd gatekeeper
    bundle install
    ```
3. Setup environment variables
    - Create `.env` file in the root directory with the following:
      ```sh
      GOOGLE_CLIENT_ID="insert_google_client_id_here"
      GOOGLE_CLIENT_SECRET="insert_google_client_secret_here"
      AWS_ACCESS_KEY_ID="..."
      AWS_SECRET_ACCESS_KEY="..."
      KMS_KEY_ID="..."
      AWS_REGION="..."
      ```
4. Create or set heroku project
    ```sh
    heroku create
    ```
5. Setup the database
    - Make sure postgres is started and your user is created/has db access
      ```sh
      sudo service postgresql start
      sudo -u postgres createuser -s <your username> -P
      ```
    - Intitialize db
      ```sh
      rake db:setup
      ```
6. Setup webpacker
    ```sh
    bundle exec rake webpacker:install
    ```
7. Run the app:
    - To run locally:
      ```sh
      heroku local
      ```
      Navigate to `localhost:5000` to see the app.
    - To deploy to heroku:
        - Export all environment variables from `.env` file
          ```sh
          heroku config:set ENVIRONMENT_VARIABLE="value_here"
          ```
        - Set git remote for heroku:
          ```sh
          heroku git:remote -a <your app name>
          ```
        - Push to heroku
          ```sh
          git push heroku master
          ```
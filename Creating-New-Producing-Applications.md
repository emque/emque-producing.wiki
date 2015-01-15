In order to create a new producing application, the application will require:

1) A config file pointing at the message service. An example for a RabbitMQ environment would be: `amqp://username:password@rabbitmq.internal:5672`.

2) Some manner of initialization. An example intializer for a Rails app might be:

```ruby
require "emque-producing"
config = YAML.load_file(Rails.root.join("config/queue.yml"))[Rails.env]
Emque::Producing.configure do |c|
  c.app_name = config["app_name"]
end
```
3) Some method of quickly testing that the config and initialization are wiring the producing application up to the queue correctly. While it's beyond the scope of this page to fully instruct a message infrastructure, an example (using a ruby web app and RabbitMQ) might be a rake task:

```ruby
  desc "Fire tracer bullet to test queue"
  task :send_tracer_bullet => :environment do
    message = "{\"metadata\":{\"topic\":\"consuming_app\",\"type\":\"consuming_app.tracer_bullet\"},\"email_address\":\"recipient@email.com\"}"
    Emque::Producing.publisher.publish("consuming_app", "tracer_bullet", message)
  end
```
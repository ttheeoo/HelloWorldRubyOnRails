# HelloWorld
Ruby on Rails 'Hello World' web application challenge. The projects contains an intro page with custom message, a button to get re-directed to another page, and a full-screen centered hello message.

## What I built
- Root page with the message: 'This is my first Ruby on Rails app and I would like to show it to you!'
- Button 'Show Me' linking to /hello showing the message
- Hello page that shows the message in the middle of the page
- Basic inline CSS for layout and styling

## How to run locally (Windows instructions)
1. Clone the repo:  
   `git clone https://github.com/ttheeoo/HelloWorldRubyOnRails.git`
2. `cd HelloWorldRubyOnRails`
3. `bundle install`
4. Start server: `ruby bin\rails server`
5. Open http://localhost:3000 in your browser

## Challenges / Notes
- Used `ruby bin\rails` commands due to Windows not accepting bin/rails as a interanl or external command
- Fixed a syntax error in welcome_controller.rb (missed adding another `end` which gave a syntax error). Checked error and logs and discovered the missing 'end'

## Technologies 
- Ruby 4.0.1
- Rails 8.1.2
- Basic inline CSS
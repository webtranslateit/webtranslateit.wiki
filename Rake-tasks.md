It is usually preferred to use the `wti` executable over `rake` tasks to sync your project with Web Translate It. `wti` is much quicker that rake, since it doesn’t have to load your whole Rails project.

Rake tasks have been removed as of version 1.8.0. Should you want to have rake tasks for your project, put the following in a file in your `lib/tasks` directory:

``` ruby
require 'web_translate_it'

namespace :trans do  
  desc "Fetch translation files from Web Translate It"
  task :fetch, :locale do |task, args|
    WebTranslateIt::Util.welcome_message
    puts "Fetching file for locale #{args.locale}..."
    configuration = WebTranslateIt::Configuration.new
    WebTranslateIt::Util.http_connection do |http|
      configuration.files.find_all{ |file| file.locale == args.locale }.each do |file|
        puts file.file_path + ": " + file.fetch(http)
      end
    end
  end
  
  namespace :fetch do
    desc "Fetch all the translation files from Web Translate It"
    task :all do
      WebTranslateIt::Util.welcome_message
      configuration = WebTranslateIt::Configuration.new
      locales = configuration.target_locales
      configuration.ignore_locales.each{ |locale_to_ignore| locales.delete(locale_to_ignore) }
      puts "Fetching all files for all locales..."
      WebTranslateIt::Util.http_connection do |http|
        locales.each do |locale|
          configuration.files.find_all{ |file| file.locale == locale }.each do |file|
            puts file.file_path + " " + file.fetch(http)
          end
        end
      end
    end
  end
  
  desc "Upload the translation files for a locale to Web Translate It"
  task :upload, :locale do |task, args|
    WebTranslateIt::Util.welcome_message
    puts "Uploading file for locale #{args.locale}..."
    configuration = WebTranslateIt::Configuration.new
    WebTranslateIt::Util.http_connection do |http|
      configuration.files.find_all{ |file| file.locale == args.locale }.each do |file|
        puts file.file_path + " " + file.upload(http)
      end
    end
  end
end
```
# Extras

As a bonus, the WebTranslateIt rubygem contains ruby libraries to connect to the [WebTranslateIt API](http://docs.webtranslateit.com/api).

## String and Translation APIs

The String and Translation APIs are a set of endpoints to view, create, update and destroy segments and translations.

For more information, I invite your to read the [String API Documentation](http://docs.webtranslateit.com/api/string/) and the [Translation API Documentation](http://docs.webtranslateit.com/api/translation/). 

The web_translate_it rubygem contains libraries to handle these endpoints easily. For more information, you can browse the code:

* [webtranslateit/lib/web_translate_it/string.rb](https://github.com/AtelierConvivialite/webtranslateit/blob/master/lib/web_translate_it/string.rb) contains everything you need to connect to the String API
* [webtranslateit/lib/web_translate_it/translation.rb](https://github.com/AtelierConvivialite/webtranslateit/blob/master/lib/web_translate_it/translation.rb) contains everything you need to connect to the Translation API

### Usage

The ruby code is self-documented, but here are a few pointers to get you started:

(Install the web_translate_it rubygem file first)

``` ruby
require 'web_translate_it'

# create a KeepAlive HTTPS connection to WebTranslateIt.com
WebTranslateIt::Util.http_connection do |connection|
  translation_en = WebTranslateIt::Translation.new({ "locale" => "en", "text" => "Hello" })
  translation_fr = WebTranslateIt::Translation.new({ "locale" => "fr", "text" => "Bonjour" })
  string = WebTranslateIt::String.new('secret_api_token', { "key" => "Greetings", "translations" => [translation_en, translation_fr]})
  string.save(connection)

  puts string.id #=> 1234

  string = WebTranslateIt::String.find(connection, "secret_api_token", 1234) #=> WebTranslateIt::String object
  string.key = "GoodBye"
  string.save(connection)

  WebTranslateIt::String.find_all(connection, "secret_api_token", { :key => "GoodBye" }).first.delete
end
```

## TermBase and TermBase Translation APIs

The TermBase and TermBase Translation APIs are a set of endpoints to view, create, update and destroy terms for a WebTranslateIt TermBase.

For more information, I invite your to read the [TermBase API Documentation](http://docs.webtranslateit.com/api/term_base/) and the [TermBase Translation API Documentation](http://docs.webtranslateit.com/api/term_base_translation/). 

The web_translate_it rubygem contains libraries to handle these endpoints easily. For more information, you can browse the code:

* [webtranslateit/lib/web_translate_it/term.rb](https://github.com/AtelierConvivialite/webtranslateit/blob/master/lib/web_translate_it/term.rb) contains everything you need to connect to the String API
* [webtranslateit/lib/web_translate_it/term_translation.rb](https://github.com/AtelierConvivialite/webtranslateit/blob/master/lib/web_translate_it/term_translation.rb) contains everything you need to connect to the Translation API

### Usage

The ruby code is self-documented, but here are a few pointers to get you started:

(Install the web_translate_it rubygem file first)

``` ruby
require 'web_translate_it'

# create a KeepAlive HTTPS connection to WebTranslateIt.com
WebTranslateIt::Util.http_connection do |connection|
  translation1 = WebTranslateIt::TermTranslation.new(api_key, { "locale" => "fr", "text" => "Bonjour" })
  translation2 = WebTranslateIt::TermTranslation.new(api_key, { "locale" => "fr", "text" => "Salut" })
  term = WebTranslateIt::Term.new(api_key, { "text" => "Hello", "translations" => [translation1, translation2] })
  term.save(connection, 'secret_api_token')

  term.text = "Good Bye!"
  term.save

  term.translation_for(connection, "fr") #=> Returns an array of TermTranslation for this term in French
  
  WebTranslateIt::Term.find_all(connection, 'secret_api_token').each do |term|
    term.delete
  end
end
```

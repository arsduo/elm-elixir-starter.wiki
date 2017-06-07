Curious about how the Starter Kit is implemented? Here's an overview of some of the more interesting or challenging parts of the app.

##### How do we compile Elm to Javascript?

The Phoenix framework <a href="http://www.phoenixframework.org/docs/static-assets" target="_blank">uses the Brunch asset pipeline for static assets</a>, so it's actually quite straightforward to get Elm compiling. As described in <a href="https://medium.com/@diamondgfx/writing-a-full-site-in-phoenix-and-elm-a100804c9499" target="_blank">@diamondgfx</a>'s useful blog post, you just need to add the brunch-elm packages to <a href="https://github.com/arsduo/elm-elixir-starter/blob/master/package.json#L14" target="_blank">package.json</a> and set up the Elm section of your <a href="https://github.com/arsduo/elm-elixir-starter/blob/master/brunch-config.js#L64" target="_blank">brunch-config.js</a> appropriately. (This is also how the app handles SASS.)

##### How do we set up Twitter login?

Modern-day OAuth involves three parties: your browser, the app's server, and an OAuth provider like Twitter. You log into Twitter with your browser; Twitter then redirects you back to the app with a special code in the URL. The app server talks behind the scenes with Twitter to validate that code and get your account info. In the halcyon days of yore we had to <a href="https://github.com/arsduo/koala/wiki/OAuth#oauth-urls-and-tokens" target="_blank">set this up ourselves</a>, but fortunately there are great libraries these days to make it easy.

In Elixir, the combination of Ueberauth and Guardian take care of OAuth (like Omniauth and Devise, if you're a Rubyist). Once you've configured Ueberauth in your app's <a href="https://github.com/arsduo/elm-elixir-starter/blob/master/config/config.exs#L34" target="_blank">config.exs</a>, hitting `/auth/twitter` will redirect you to the login URL with all the parameters Twitter needs to identify the app. When the user returns, Ueberauth validates the response and gets the authenticated user info, which the the starter kit handles in the <a href="https://github.com/arsduo/elm-elixir-starter/blob/master/web/controllers/auth_controller.ex" target="_blank">AuthController</a>.

Once the app has a validated Twitter account, Guardian takes care of everything to do with your local user record. It provides <a href="https://github.com/ueberauth/guardian#plug-api" target="_blank">a number of useful plugs</a> to ensure that users are loaded or authenticated (before_actions to us Rubyists), making use of the <a href="https://github.com/arsduo/elm-elixir-starter/blob/master/lib/guardian_serializer.ex" target="_blank">GuardianSerializer</a> module to encode user information into and out of the session.

##### How do you get user info on the frontend?

Here's where things get really interesting. How does Elm know whether a user is logged in?

Elixir has a templating language (<a href="https://hexdocs.pm/eex/EEx.html" target="_blank">EEx</a>). Since the backend Phoenix app is the source of truth, we could simply pass that information into Elm <a href="https://guide.elm-lang.org/interop/javascript.html#flags">on initialization</a>:

```js
var app = Elm.MyApp.fullscreen({
  // Poison is an Elixir JSON library
  user: <%= Poison.encode!(user) %>
});
```

Hard-coding the user data in the template would be straightforward and fast, but if that approach unsettles you a little you're not alone. Either your app only knows how to get user data on load, requiring a refresh whenever it changes, or you have to have multiple mechanisms to get the user data, which adds all the risks of code duplication.

Instead the Elm+Elixir Starter Kit loads the user data via a JSON API. When you create an Elm app, you can specify the starting command, which the Starter Kit uses to <a href="https://github.com/arsduo/elm-elixir-starter/blob/master/elm/Main.elm#L19" target="_blank">immediately identify the user</a>:

```
main : Program Never Model Msg
main =
    Html.program { init = ( Model.init, UserApi.validateUser ), view = view, update = update, subscriptions = subscriptions }
```

(Never seen Elm before? <a href="https://www.elm-tutorial.org/en/02-elm-arch/02-structure.html" target="_blank">Here's a tutorial that explains what this code does.)

The <a href="https://github.com/arsduo/elm-elixir-starter/blob/master/elm/Api/UserApi.elm" target="_blank">UserApi</a> Elm module makes a request to Phoenix, which knows the user state. That response is <a href="https://github.com/arsduo/elm-elixir-starter/blob/master/elm/Main.elm#L22" target="_blank">incorporated into the model</a> for <a href="https://github.com/arsduo/elm-elixir-starter/blob/master/elm/Views/Home.elm#L15" target="_blank">the views to consume</a>.

<img width="919" alt="user-api" src="https://user-images.githubusercontent.com/48325/26884912-9d04e7ae-4b66-11e7-9ef0-5f391cae445d.png">


##### What about Docker?

The Starter Kit is set up with Docker so you can build an image once and use it for development, testing, and production. The <a href="https://github.com/arsduo/elm-elixir-starter/blob/master/Dockerfile" target="_blank">Docker image</a> contains Elixir, Elm, and all the packages we need to run and test the code. For local development, the app uses <a href="https://github.com/arsduo/elm-elixir-starter/blob/master/docker-compose.yml" target="_blank">docker-compose</a> to set up Postgres as well; to avoid checking any of the passwords or other secrets in, it reads from a development.env file (<a href="https://github.com/arsduo/elm-elixir-starter/blob/master/development.env.example" target="_blank">a template</a> for that is provided).
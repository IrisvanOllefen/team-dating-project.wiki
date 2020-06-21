# Topic Research Team Assignment

## Research

### What is OAuth?

OAuth is an industry-standard protocol used for authorization. It is broad and can be used in a lot of different ways with many different authorization flows. These can be things like web or desktop applications, but also your cellphone and even devices used in the living room. 

**Understanding OAuth can be quite difficult, but I will try to explain it as good as possible.**

OAuth works between a user, an application and an API. When opening the dating app Tinder, the application, you can use Facebook (the API) to quickly log in to it. It does not take your username and password from Facebook and copy-pastes it in the Tinder app, it works pretty different.

If the user requests Tinder to use her Facebook account to log in. Tinder does an _Authorization Request_ to Facebook's _Authorization Server_. If you allow permission, it is seen as the _Authorization Grant_ that is being returned to Tinder. Tinder is going to use the Authorization Grant, and an earlier received authorization code and return that back to Facebook's Authorization Server. After this is all granted again, Facebook provides Tinder with an _Access Token_, this is something specific to every user and is included in the request. This token is very useful since it makes sure only the information needed is provided to Tinder. 

After Tinder has received the Access Token, it uses that to go back to Facebook's _Resource Server_ to access those particular pieces of information that are needed in the Tinder application. Facebook's Resource Server returns the _Protected Resource_ back to Tinder, which then has the needed information about its user.

OAuth makes sure that there is no privacy leaks or places where information might get wrongly accessed. This is why it is so important to work with those tokens.

**To try and make this clear, I also want to provide a diagram I made:**

![How OAuth Flow Works](https://github.com/IrisvanOllefen/project-tech/blob/master/images/how-oauth-works.jpg)

### What Is Passport?

Passport is seen as authentication middleware which can be used in Node.js. It is flexible and modular and can be used in all web applications that are based on Express. There are multiple strategy sets that support authentication when you are using a username, password or even another application like Facebook or Twitter.

It makes logging in easier and the development in working with OAuth easier as well.

Authentication, also known as logging in, can use a lot of forms. Usually, users would log in by providing a username and a password. But ever since websites like Twitter, Facebook and other social networking websites have come up with single sign-on's using OAuth, it has become more popular to use that instead as an authentication method.

Every application has its own authentication requirements. This is why it is important that passport recognizes these. Strategies, which are basically authentication mechanisms, get packaged in to individual modules. The applications can then choose which strategy they want to employ, and can do this without creating unnecessary dependencies.

## How I Applied it

### Packages

**Passport**

``` javascript
const passport = require("passport"),
```

The only package I really had to install is the Passport package itself. Then afterwards, depending on the strategy you use, you install more things like strategies.

### Strategies

**Facebook Strategy**

``` javascript
FacebookStrategy = require("passport-facebook").Strategy, 
```

I decided to make a Facebook log in, so I had to use the Facebook strategy alongside the passport package.

### Other Tools

**Facebook Developer**

To make all of this possible, I had to work with the Facebook Developer website. In there, I could use a GUI to create my dating app, tell more about it and provide the homepage link. This than gets connected to the request made in the code.

### Code, explained

#### Routes

I had to add multiple routes.

**USE**

``` javascript
.use(passport.initialize())
.use(passport.session())
```

These make sure Passport gets initialized properly and that the sessions work well together.

**POST**

``` javascript
.post("/", passport.use)
```

Here, I call the `passport.use` variable I created later on in the code.

**GET**

``` javascript
.get("/auth/facebook", 
     passport.authenticate("facebook"))
.get(
    "/auth/facebook/callback",
    passport.authenticate("facebook", {
      successRedirect: "/",
      failureRedirect: "/login",
    })
```

This is where the authentication routes are being used. The second once actually helps out a lot because if the log in with Facebook works, it redirects you to `"/"`, which is the homepage where your matches are, and if the log in with Facebook fails, it send you back to the log in page.

#### Serializing and Deserializing

Usually, in a web application. There are credentials that are used to authenticate a user. This will only be transmitted when there is a login request happening. If the authentication is successful, a session will be established and also maintained. This is done through a set of cookies in the browser of the user.

But, every subsequent request made through a login with e.g. Facebook, will not contain credentials. They will instead contain a unique cookie that is used to identify the session. So, to support login sessions, Passport has to serialize and deserialize these user instances to and from the session.

``` javascript
passport.serializeUser(function (user, done) {
  done(null, user._id);
});

passport.deserializeUser(function (id, done) {
  UserModel.findById(id, function (err, user) {
    done(err, user);
  });
});
```

#### The Actual Functions and 'Hardcore CoDe' Stuff

I will try my best to explain the code as clear as possible. To start off, I am calling the `passport.use` and then telling it that it is the new facebook strategy. Here is the code in it's whole, I'll break it up in to several pieces to explain it better below.

``` javascript
passport.use(
  "facebook",
  new FacebookStrategy(
    {
      clientID: `${process.env.FACEBOOK_APP_ID}`,
      clientSecret: `${process.env.FACEBOOK_APP_SECRET}`,
      callbackURL: "http://localhost:8000/auth/facebook/callback",
    },
    async (accessToken, refreshToken, profile, done) => {
      const userByFacebookId = await UserModel.findOne({
        facebookId: profile.id,
      }).exec();

      if (userByFacebookId) {
        done(null, userByFacebookId);
        return;
      }

      const user = new UserModel();
      user.facebookId = profile.id;

      await user.save();

      done(null, user);
    }
  )
);
```

- Since I am connecting this to the app I created in the Facebook Developers GUI, I had to tell this to my code. I did this by using the `clientID` and `clientSecret` provided on the website. I used template literals and put these in my .env file.
- I also had to provide a `callbackURL`, which is the entire URL which will be used when there is a callback made.

``` javascript
{ 
  clientID: `${process.env.FACEBOOK_APP_ID}`, 
  clientSecret: `${process.env.FACEBOOK_APP_SECRET}`,
  callbackURL: "http://localhost:8000/auth/facebook/callback",
}
```

- Then, Passport said that you had to add this piece of code.
- It is an async function with multiple parameters.
- The function basically tells you to look for a user ID and then creates this as a new variable.
- The `.exec()` is there to execute these few lines of code.

``` javascript
async (accessToken, refreshToken, profile, done) => {
         const userByFacebookId = await UserModel.findOne({
               facebookId: profile.id,
               }).exec();
```

- But, there arre two possibilities. Either a user has already been logged in before so there is an ID known in the database, but there is also a chance that this is their first time and that means there is no ID available yet.
- That is why I am using an if statement which says that if there is an ID available, you return the done.

``` javascript
if (userByFacebookId) {
     done(null, userByFacebookId);
     return;
}
```

- If there is no user yet known, the code below will be executed.
- It tells you to create a new user in the userModel, with a certain ID and then save that to the userModel

``` javascript
const user = new UserModel();
user.facebookId = profile.id;

await user.save();

done(null, user);
```

## Reflection

I found this very difficult at first, because at first I thought I had to do this without Passport. But then I discovered I could actually use it, and it was easier. Passport has a very nice documentation that actually provides code bits and pieces and a lot of explanation with it. Following the documentation, doing a bit more research and taking the time made this a good learning curve. 

I'm pretty happy I got to do this topic because I am sure this will really come in handy later when working on new websites (maybe for 'real' customers) that want the possibility of logging in with Facebook or another social networking website.

## Sources
Passport Documentation. (n.d.). Retrieved June 21, 2020, from http://www.passportjs.org/docs/                                 
OAuth 2.0 — OAuth. (n.d.). Retrieved June 21, 2020, from https://oauth.net/2/                                  
InterSystems Learning Services. (2016, October 5). OAuth 2.0: An Overview [Video file]. Retrieved from https://www.youtube.com/watch?v=CPbvxxslDTU&t=185s                                   


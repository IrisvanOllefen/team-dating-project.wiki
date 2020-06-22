# Topic Research Team Assignment

The topic i've chosen for back-end development team assignment is **_"Hash the passwords you store in the database"_**. I've chosen this topic cause i will partially focus on the sign in/login flow of the application. So i thought this topic matched the feature i have to make pretty good.

### What is hashing and what is it used for?

Hashing is used for database and user information security, you can use it to. 'hide' the data of a certain field. For example: if you'd upload a password the way the person fills it in, it would look like: `password: "Test123"`. But when you hash your passwords it would look like: `password: SF@$#FDA$Y` 

Hashing is a one-way function. Meaning if you hash something, there is no way to convert it back. For example, if you would hash a password 111 with an algorithm that produces a product of 333 and store that hash in the database, in case of a data leak, the attacker cannot convert it back to your original password.
![hashing example](https://github.com/ninoschelcher/datingapp-feature/blob/master/wiki-images/hashing.png)

## Hashing packages

There are a few different packages that can be used to hash passwords in NodeJS.

### [bcrypt](https://www.npmjs.com/package/bcrypt)
bcrypt uses blowfish encryption algorithm’s keying schedule to hash its data. It has protection against rainbow table attacks. It also introduces work factor which allows you to determine how expensive the hash function will be. Because of this, bcrypt can keep up with Moore’s law. As computers get faster you can increase the work factor and the hash will get slower.

```jsx
bcrypt.genSalt(saltRounds, function(err, salt) {
    bcrypt.hash(myPlaintextPassword, salt, function(err, hash) {
        // Store hash in your password DB.
    });
});
```

### [scrypt](https://www.npmjs.com/package/scrypt)
Scrypt is a password-based key derivation function created by Colin Percival, originally for the Tarsnap online backup service.[2] The algorithm was specifically designed to make it costly to perform large-scale custom hardware attacks by requiring large amounts of memory. In 2016, the scrypt algorithm was published by IETF as RFC 7914. A simplified version of scrypt is used as a proof-of-work scheme by a number of cryptocurrencies, first implemented by an anonymous programmer called ArtForz in Tenebrix and followed by Fairbrix and Litecoin soon after
``` jsx
async function verify(password, hash) {
    return new Promise((resolve, reject) => {
        const [salt, key] = hash.split(":")
        crypto.scrypt(password, salt, 64, (err, derivedKey) => {
            if (err) reject(err);
            resolve(key == derivedKey.toString('hex'))
        });
    })
}
```

### [crypto](https://nodejs.org/api/crypto.html)
crypto is a module that is already present when you download NodeJS. The crypto module is mostly useful as a tool for implementing cryptographic protocols such as TLS and https. For most users, the built-in tls module and https module should more than suffice. However, for the user that only wants to use small parts of what's needed for full-scale cryptography or is crazy/desperate enough to implement a protocol using OpenSSL and Node.js: Read on.

``` jsx
var crypto = require('crypto');

var mykey = crypto.createDecipher('aes-128-cbc', 'mypassword');
var mystr = mykey.update('34feb914c099df25794bf9ccb85bea72', 'hex', 'utf8')
mystr += mykey.final('utf8');

console.log(mystr); //abc
```

## Which hashing package did i use?

For the final feature i went for the bcrypt package. I chose this package just because it was the hashing package for nodejs that was the easiest for me to understand based on the documentation that was available + its easy to use in combination with Mongoose. I've used hashing in the past with PHP but its different now. I've split the things i've done for hashing in 2 parts.

### Registrating
There is a very useful Mongoose middleware that you can use when something gets saved to the database. It's called `pre`, in this middleware I said that whenever a passwords get saved to the database, bcrypt needs to hash the password so it gets hashed before send to the database. 
```jsx
UserSchema.pre("save", function (next) {
  let user = this;
  if (user.password) {
    bcrypt.hash(user.password, 10, function (err, hash) {
      if (err) {
        return next(err);
      } else {
        user.password = hash;
        next();
      }
    });
  } else {
    next();
  }
});
```

### Logging in
Since the password is now hashed you cant easily check if the passwords are the same. bcrypt has a very useful method called `bcrypt.compare` where you can compare the filled in input from the user and compare it to the one that is stored in the database to check if these are the same. Based on the result of that you can do whatever you want. 

```jsx
passport.use(
  "local",
  new LocalStrategy(
    {
      usernameField: "email",
      passwordField: "password",
    },
    function (username, password, done) {
      UserModel.findOne({ email: username }, function (err, user) {
        if (err) throw err;
        if (!user) {
          return done(null, false, { message: "Unknown Email" });
        }
        bcrypt.compare(password, user.password, function (err, isMatch) {
          if (err) throw err;
          if (isMatch) {
            return done(null, user);
          } else {
            return done(null, false, { message: "Invalid password" });
          }
        });
      });
    }
  )
);

function loginFunction(req, res, next) {
  passport.authenticate("local", { failureRedirect: "/login",
    successRedirect: "/discover", failureFlash: true }
  )(req, res, next); 
}

```


## Reflection

It was pretty fun to work with hashing, its an important 'functionality' for safety with signing up and logging in on websites because you don't want your passwords leaked from your database. Implementing the functionality itself wasn't that big of a challenge, i had already made a basic login and registration functionality which i was able to enhance bcrypt. 


### Resources:
- Spukas, L. (2020, 9 februari). Securing and Storing Passwords. Geraadpleegd op 8 juni 2020, van https://dev.to/spukas/securing-and-storing-passwords-72f
- How To Safely Store A Password. (2010, 31 januari). Geraadpleegd op 11 juni 2020, van https://codahale.com/how-to-safely-store-a-password/
- N. (2011, 26 augustus). How to use the crypto module. Geraadpleegd op 11 juni 2020, van https://nodejs.org/en/knowledge/cryptography/how-to-use-crypto-module/
- Birang, A. (2020, 28 mei). Hash your passwords with scrypt using Nodejs crypto module. Geraadpleegd op 14 juni 2020, van https://dev.to/farnabaz/hash-your-passwords-with-scrypt-using-nodejs-crypto-module-316k
- Wikipedia contributors. (2020a, 25 april). Scrypt. Geraadpleegd op 14 juni 2020, van https://en.wikipedia.org/wiki/Scrypt

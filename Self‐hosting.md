Vapid can be deployed to any hosting service that supports Node.js. Here are a few things to consider:

## Environment Variables

At a minimum, you'll need to set two environment variables:

```
NODE_ENV=production
SECRET_KEY=supersecret
```

The second of these, `SECRET_KEY`, is used to encrypt sessions, so please make it something [unique and secure](https://randomkeygen.com/).

## Database

By default, Vapid uses SQLite to store content, but for self-hosting, you may want to use something else, like PostgreSQL.

First, you'll need to add the database adapter to your dependencies:

```
npm install pg
```

Then, you'll want to tell Vapid how to connect to your database. Open up your `package.json` file, and add/override the "database" option under "vapid":

```
{
  "vapid": {
    "database": {
      "dialect": "postgresql",
      "use_env_variable": "DATABASE_URL"
    }
  }
}
```

The "database" config accepts any format available to [Sequelize](http://docs.sequelizejs.com/manual/installation/usage.html#dialects).

## Tutorials

* [DigitalOcean](https://mallinson.ca/posts/12/vapid-on-digital-ocean) by Chris Mallinson
* [Heroku](https://medium.com/@thibaultmilan/vapid-hosting-on-heroku-cfe06713678d) by Thibault Milan
---
name: kirby-env
description: "How to use environment variables and .env files in a Kirby CMS project with the beebmx/kirby-env plugin. Use when creating or editing .env or .env.example files, moving credentials, API keys or the debug option out of config.php, loading variables with KirbyEnv::load() or KirbyEnv::overload(), reading them with env(), Env::get() or $page->env(), setting the beebmx.env.path or beebmx.env.file options, configuring different environments, or fixing variables that are null, have the wrong type or value, or an 'Unable to read the environment file' error."
---

# Kirby Env

`beebmx/kirby-env` loads variables from a `.env` file with [vlucas/phpdotenv](https://github.com/vlucas/phpdotenv), so credentials and settings that change per server stay out of the code.

This skill describes version 6.1, for Kirby 4, 5 and 6 and PHP 8.4 or higher. Check the installed one with `composer show beebmx/kirby-env`. Never edit the installed plugin (usually `site/plugins/kirby-env`).

**Don't read or print a real `.env` file unless the user asks for it.** To know which variables exist, look at `.env.example` and at the `env()` calls of the project.

## Quick start

```ini
# .env, in the root of the project
KIRBY_DEBUG=true
MAIL_HOST=smtp.example.com
MAIL_PORT=587
MAIL_PASSWORD="a secret #1"
```

```php
<?php
// site/config/config.php

use Beebmx\KirbyEnv;

KirbyEnv::load(dirname(__DIR__, 2));

return [
    'debug' => env('KIRBY_DEBUG', false),
    'email' => [
        'transport' => [
            'type' => 'smtp',
            'host' => env('MAIL_HOST'),
            'port' => (int) env('MAIL_PORT', 587),
            'password' => env('MAIL_PASSWORD'),
        ],
    ],
];
```

`dirname(__DIR__, 2)` is two levels above `site/config`. Change the number if the config is somewhere else.

## Loading the file

| Method                             | Description                                                        |
|:-----------------------------------|:-------------------------------------------------------------------|
| `KirbyEnv::load($path, $file)`     | Loads the file. Returns an array with the variables that it set     |
| `KirbyEnv::overload($path, $file)` | The same, but never replaces a variable of the server              |
| `KirbyEnv::isLoaded()`             | `true` after a call to `load()` or `overload()` that found the file |

- `$path` is the **directory** of the file, not the file. **Always pass it**: the default is the `src` directory of the plugin, which has no `.env`.
- `$file` is the name of the file, `.env` by default.
- Call it at the top of `config.php`, before the first `env()`. Nothing is loaded automatically there: Kirby reads `config.php` before the plugins, and an `env()` that runs before returns its default without an error.
- Once loaded, `env()` works everywhere: in the config files of a host (`config.example.com.php`), plugins, controllers, models, templates and snippets.

### When the file doesn't exist

Both methods throw `Dotenv\Exception\InvalidPathException`: `Unable to read the environment file at ...`. In `config.php` this stops the site. Kirby may show another error instead, `Typed property Kirby\Cms\App::$options must not be accessed before initialization`: look for the previous exception in the log.

If a server defines the variables itself and has no `.env`, check for the file first:

```php
$root = dirname(__DIR__, 2);

if (is_file($root.'/.env')) {
    KirbyEnv::overload($root);
}
```

In that project, use `env()` instead of `$page->env()`: the page method tries to load the file when nothing is loaded, and throws the same exception.

### `load()` or `overload()`

The names are misleading: `overload()` does **not** overwrite. They only differ when a variable of the `.env` is already defined by the server (web server, PHP-FPM, Docker, shell):

| The variable already exists in       | `load()`           | `overload()`    |
|:-------------------------------------|:-------------------|:----------------|
| `$_SERVER` only                      | **`.env` wins**    | The server wins |
| `$_ENV`, or `$_ENV` and `$_SERVER`   | The server wins    | The server wins |

PHP only fills `$_ENV` with the variables of the server when `variables_order` in `php.ini` has an `E`. The `php.ini` files that PHP recommends use `GPCS`, without it, but PHP without a `php.ini` uses `EGPCS`. So with `load()`, the winner can change from one server to another, or between the web and the command line.

- **The variables of the server must win** (Docker, hosting panels, CI): use `overload()`. The result is always the same.
- **All the variables are in `.env`:** use `load()`.

Neither replaces what a previous call loaded: with several files, the first one wins.

## Reading values

```php
env('API_KEY');                              // null if it isn't defined
env('API_URL', 'https://api.example.com');   // With a default
env('API_URL', fn () => $fallback());      // The closure only runs if it's needed

Beebmx\Env::get('API_KEY', 'default');       // The same, without the global helper
```

```php
<?php // In a template ?>
<script src="https://maps.example.com/js?key=<?= esc($page->env('MAPS_PUBLIC_KEY'), 'url') ?>"></script>
```

`$page->env($key, $default)` differs from `env()` in two things:
- Without a default, it returns `''` instead of `null`.
- If nothing is loaded yet, it loads the file with the [options](#options). `env()` never loads anything.

It is only for pages. `$site->env('FOO')` gives no error, but it's an empty content field. If a page has a content field named `env`, read it with `$page->content()->get('env')`.

### Types

Values are always strings, except these. Upper and lower case are the same:

| In `.env`                                  | `env('FOO', 'default')`      |
|:-------------------------------------------|:-----------------------------|
| `FOO=true`, `FOO=(true)`, `FOO="true"`     | `true`                       |
| `FOO=false`, `FOO=(false)`                 | `false`                      |
| `FOO=null`, `FOO=(null)`                   | `null`, not the default      |
| `FOO=empty`, `FOO=(empty)`, `FOO=`         | `''`, not the default        |
| `FOO` (without `=`), or not in the file    | `'default'`                  |
| `FOO='"true"'`                             | `'true'`, as a string        |
| `FOO=123`, `FOO=1.5`                       | `'123'`, `'1.5'`: strings    |
| `FOO=1`, `FOO=yes`, `FOO=on`               | `'1'`, `'yes'`, `'on'`: strings |

- **Numbers are strings.** Cast them: `(int) env('MAIL_PORT', 587)`.
- **Use `true` and `false` for booleans.** `KIRBY_DEBUG=1` is the string `'1'`, and Kirby compares options like `debug` with `=== true`. `off` and `no` are strings too, so they're truthy.
- The default is only for variables that aren't defined. To cover empty ones too, use `env('FOO') ?: 'default'`, which also replaces `false` and `'0'`.
- Names are case-sensitive: `env('foo')` doesn't read `FOO`.

### `getenv()` and putenv

`env()` looks in `$_SERVER`, then `$_ENV`, then `getenv()`. The variables of the `.env` are written to the first two only, so **`getenv('FOO')` doesn't see them**: use `env()`.

`Beebmx\Env::disablePutenv()` makes `Env::get()`, `env()` and `$page->env()` ignore the variables that only `getenv()` has, and `Beebmx\Env::enablePutenv()` reverts it. It's enabled by default, and most projects never need to change it.

### The `value()` helper

`value($value, ...$args)` returns the value, or the result if it's a closure: `value(fn ($n) => $n * 2, 4)` is `8`. Strings like `'strlen'` aren't called.

## Options

| Option            | Default                              | Description               |
|:------------------|:-------------------------------------|:--------------------------|
| `beebmx.env.path` | The `index` root of Kirby            | Directory of the file     |
| `beebmx.env.file` | `.env`                               | Name of the file          |

They **only** apply when `$page->env()` loads the file because nothing did before. `KirbyEnv::load()` and `overload()` ignore them. A project that only reads variables in templates can use them instead of calling `load()`:

```php
return [
    'beebmx.env.path' => dirname(__DIR__, 2),
];
```

`'beebmx.env' => ['path' => ...]` works too, but `'beebmx' => ['env' => [...]]` doesn't.

With these options alone, `env()` has no variables of the file in `config.php`, nor anywhere else until the first `$page->env()`. If the config needs any, call `load()`.

## Syntax of `.env`

```ini
# A comment
APP_NAME="My site"             # Quotes are required with spaces
APP_URL=https://example.com    # A comment after a value
PASSWORD='pa$$ #1 ${x}'        # Single quotes: everything is literal
ASSETS_URL=${APP_URL}/assets   # Nested: https://example.com/assets
GREETING="Hello\n${APP_NAME}"  # Double quotes: \n and ${...} work
```

- **Quote any value with spaces or `#`.** `NAME=My site` throws `Dotenv\Exception\InvalidFileException`, and `KEY=abc#def` is `abc`, without an error.
- Use single quotes for passwords and keys with symbols. In double quotes, `\` starts an escape sequence, and an unknown one like `"\q"` throws an exception.
- Nested variables need the braces (`$APP_URL` is literal) and must be defined above. If not, the text `${APP_URL}` stays in the value.
- Names can't have spaces. Spaces around `=` are ignored, `export FOO=bar` is valid, and quoted values can have several lines.

## Practical setups

### Public folder

When the document root is a `public` directory, keep `.env` in the root of the project, next to `composer.json`. The `index` root is then `public`, so the default of `beebmx.env.path` doesn't find it. Pass the path to `load()`, as in the quick start.

### Different environments

The simplest way is a different `.env` on each server, with the same code. If the project needs several files, load the most specific first, because the first value wins:

```php
$root = dirname(__DIR__, 2);

if (is_file($root.'/.env.local')) {
    KirbyEnv::load($root, '.env.local');
}

KirbyEnv::load($root);
```

`site/config/env.php` is a feature of Kirby and has nothing to do with this plugin. It's a PHP file that returns options and overrides those of `config.php`. You can use `env()` in it too.

### `.env.example`

Commit a `.env.example` with every variable and no secrets, and update it when you add a variable:

```ini
KIRBY_DEBUG=false
MAIL_HOST=
MAIL_PORT=587
MAIL_PASSWORD=
```

A variable copied without a value is `''`, so its default in `env()` doesn't apply.

## Security

- **Add `.env` to `.gitignore`** before creating it:

```gitignore
.env
.env.*
!.env.example
```

- If a `.env` was committed, removing it isn't enough, because it stays in the Git history. Tell the user to change those credentials.
- **Keep it outside the document root.** If the project has no public folder, make sure that the server denies access to it: `https://example.com/.env` must never return the file.
- **Never print a secret** in a template, a snippet, JavaScript, a content representation or a log. `$page->env()` and `env()` don't escape, and everything in the HTML is public. Only print values that are meant to be public, and escape them with `esc()`.
- Set `debug` to `false` in production, and make it the default: `env('KIRBY_DEBUG', false)`. The error page of the debug mode can show `$_SERVER` and `$_ENV`, where the variables are. So do `phpinfo()` and `dump($_SERVER)`.
- Don't use names that start with `HTTP_`. PHP stores the request headers in `$_SERVER` with that prefix, so a visitor could set the value: a `Foo` header is `env('HTTP_FOO')`.

## Conflicts with other packages

The plugin declares the global `env()` and `value()` only if they don't exist. Other packages have them too, like `illuminate/support` and `illuminate/collections`, and the first one loaded stays.

- With the Laravel versions there is nothing to do: they read the variables that `KirbyEnv` loads, and convert them the same way.
- If another package or the project has an `env()` that works differently, use `Beebmx\Env::get()`, which is always the one of this plugin. `$page->env()` isn't affected either.
- Don't declare `env()` or `value()` in the project without `function_exists()`.

## Common mistakes

- **`env()` returns `null` or the default in `config.php`:** `load()` isn't called, or is called after it.
- **`Unable to read the environment file at ...`:** the message has the full path that was used. Usually `load()` has no path, the path includes the file name, or `$page->env()` looks in the public folder.
- **A change in `.env` has no effect:** the variable already exists on the server, or in a file loaded before. See [`load()` or `overload()`](#load-or-overload).
- **`.env` replaces a variable of the server:** use `overload()`.
- **The value is cut:** it has a `#` without quotes.
- **An option ignores the value:** it needs a number or a boolean, and gets a string.
- **`Class "Beebmx\KirbyEnv" not found`:** Composer's autoloader isn't loaded before Kirby reads the config. Install the plugin with `composer require beebmx/kirby-env`, and check that `index.php` loads `vendor/autoload.php`.

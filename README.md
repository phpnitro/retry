# phpnitro/retry

Réessai d'un callback avec backoff exponentiel.

Fait partie de [PhpNitro](https://github.com/phpnitro/phpnitro) — un framework PHP qui compile vers de vraies apps Android natives (moteur de rendu Canvas, pas de WebView).

## Installation

```bash
composer require phpnitro/retry
```

## Usage

```php
use Engine\Retry\Retry;

Retry::run(fn () => $client->get('/api'), times: 3);
```

## Licence

MIT

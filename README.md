# FarsiForms

A small, dependency-free PHP starter kit for building Persian (RTL) questionnaires and surveys.

**Status:** early MVP / community project. It is not a validated psychological test and must not be used to diagnose or make clinical decisions.

## Features
- Persian RTL demo interface
- Generic single-choice questionnaire schema
- Reusable scoring helper with reverse-scored items
- Input validation and safe HTML escaping
- No database and no external dependencies in the demo

## Requirements
- PHP 8.1+
- A local PHP server or any PHP-compatible host

## Run locally
```bash
php -S localhost:8000 -t public
```
Open http://localhost:8000

## Example scoring
```php
require __DIR__ . '/src/Scorer.php';

$scorer = new FarsiForms\Scorer();
$result = $scorer->score(
    answers: [1 => 4, 2 => 2, 3 => 5],
    items: [
        ['id' => 1, 'min' => 1, 'max' => 5],
        ['id' => 2, 'min' => 1, 'max' => 5, 'reverse' => true],
        ['id' => 3, 'min' => 1, 'max' => 5],
    ]
);
```

## Roadmap
- [ ] JSON export/import
- [ ] CSV export
- [ ] Accessibility review (keyboard and screen-reader testing)
- [ ] Translation files
- [ ] Automated test suite in CI
- [ ] Documentation for custom question types

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md). Small, focused pull requests are welcome.

## License
MIT. See [LICENSE](LICENSE).

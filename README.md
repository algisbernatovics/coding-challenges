# Coding challenges

Take-home assessments from hiring processes at **Zabbix**, **Divi Grupa** and **Magebit** (2023). Each folder contains the problem statement, the solution and its tests.

| Company | Task | Focus | Tests |
|---|---|---|---|
| Zabbix | [Interval overlap checker](zabbix/interval-overlap/) | boundary conditions, small class design | PHPUnit |
| Zabbix | [Permutation counter](zabbix/permutation-counter/) | dynamic programming over `n`/`k` inversions | CLI dataset runner |
| Zabbix | [Pouring water puzzle](zabbix/pouring-water-puzzle/) | state graph, BFS shortest solution | CLI dataset runner |
| Divi Grupa | [Extended FooBarQix](divigrupa/foobarqix/) | layered services, validation, controllers | PHPUnit |
| Magebit | [User list manager](magebit/user-list/) | collections, filtering, sorting | PHPUnit |

## Context

These were timed exercises sent before or during interviews. They are kept as a record of how I approach small, self-contained problems: read the spec, model the domain, cover the edge cases with tests.

The Divi Grupa task extends the exercise scaffold they provided; the solution and its service/validator split are mine.

## Running

Each folder is self-contained. For the PHPUnit tasks:

```bash
cd zabbix/interval-overlap
composer install
vendor/bin/phpunit
```

The two CLI tasks take the dataset on stdin and print one answer per line:

```bash
cd zabbix/pouring-water-puzzle
php app/water_vessels.php < input.txt
```

## License

MIT — see [LICENSE](LICENSE).

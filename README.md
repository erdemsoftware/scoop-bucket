# Erdem Software Scoop bucket

[Scoop](https://scoop.sh) bucket for [Portly](https://portly.erdemsoftware.com), a fast, portable local PHP development environment for Windows 10 / 11 (Apache / Nginx, PHP, MySQL / MariaDB, PostgreSQL, Redis and more).

```powershell
scoop bucket add erdemsoftware https://github.com/erdemsoftware/scoop-bucket
scoop install erdemsoftware/portly
```

Your packages, databases, projects and settings (`bin`, `data`, `www`, `usr`, `backup`) are kept in Scoop's persist folder, so `scoop update portly` replaces only the program.

New Portly releases are picked up automatically (checked every few hours).

Source code, issues and releases: https://github.com/erdemsoftware/portly

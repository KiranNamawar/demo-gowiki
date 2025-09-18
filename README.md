# Go Wiki

A simple wiki web application built with Go, following the [Go Web Applications Tutorial](https://go.dev/doc/articles/wiki/).

## Quick Start

```bash
go run wiki.go
```

Visit `http://localhost:3000/` to start using the wiki.

## Features

-   Create and edit wiki pages
-   File-based storage in `data/` directory
-   Clean HTML templates
-   Input validation

## Usage

-   `/` - Redirects to FrontPage
-   `/view/PageName` - View a page
-   `/edit/PageName` - Edit or create a page

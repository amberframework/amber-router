<a href="#install">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/hero-dark.svg">
  <img src="docs/brand/hero-light.svg" width="100%" alt="Amber Router: find the route, name the params. Three hikers look over a landscape of roads that fork toward distant towns. Beside them a panel types route_set.find on the path /get/users/3/books and shows that it was found, with the payload users_books and the parameter id equal to 3.">
</picture>
</a>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/badges-dark.svg">
    <img src="docs/brand/badges-light.svg" alt="Tree-based. Named params and globs. Regex constraints. MIT license.">
  </picture>
</p>

<p align="center">
  <b>Amber Router is a tree-based URL router for Crystal.</b><br>
  Add routes with named parameters, globs and regex constraints, then ask which one matches a path. The API is close to <a href="https://github.com/luislavena/radix">radix</a>.
</p>

> [!NOTE]
> Amber V2 has its own router built into the framework and does not depend on this shard. Amber 1.x used Amber Router. Use this shard when a Crystal program of your own needs a small, standalone URL router.

## Install

Add this to your application's `shard.yml`:

```yaml
dependencies:
  amber_router:
    github: amberframework/amber-router
    version: 0.4.4
```

Then run `minecart install`.

## How a path finds its route

```mermaid
flowchart LR
  P["/get/users/3/books"] --> T{"route tree"}
  T -->|"/get"| U["users"]
  U -->|":id"| I["3"]
  I -->|"/books"| R(["payload :users_books<br/>params id = 3"])
  classDef amber fill:#FFF0D7,stroke:#A93D08,color:#211914
  classDef hit fill:#A93D08,stroke:#A93D08,color:#FFF9EF
  class P,T,U,I amber
  class R hit
```

Routes share common prefixes. Lookup explores compatible branches and collects the matches. When several routes match, `find` returns the one added first.

## Usage

```crystal
require "amber_router"

route_set = Amber::Router::RouteSet(Symbol).new
route_set.add "/get/", :root

# A `:` at the start of a segment indicates a named parameter
route_set.add "/get/users/:id", :users
route_set.add "/get/users/:id/books", :users_books

# A `*` at the start of a segment indicates a glob parameter
route_set.add "/get/users/comments/*date_range", :comments

# Supports storing multiple named arguments at the same position
route_set.add "/get/users/:user_id/books/:23", :user_book

# Predictably matches by insertion order so route overloads work as expected
route_set.add "/get/books/mine", :my_books
route_set.add "/get/books/:id", :book
route_set.add "/get/books/:id/chapters", :book_chapters

# Supports globs with a suffix
route_set.add "/get/posts/*post_name/comments", :wordpress_style

# Supports match-all globs.
route_set.add "/get/*", :catch_all

# Use a separate route set so the catch-all cannot mask a failed constraint.
constrained = Amber::Router::RouteSet(Symbol).new
# Supports `Regex` based argument constraints
constrained.add "/get/posts/:page", :user_path, {"page" => /\d+/}
constrained.add "/get/test/:id", :user_path, {"id" => /foo_\d/}

constrained.find("/get/posts/1").found? # => true
constrained.find("/get/posts/foo").found? # => false

constrained.find("/get/test/foo_7").found? # => true
constrained.find("/get/test/foo_").found? # => false

# Supports returning an array of matches.
# Allows using custom logic based on each route's payload
# to determine if a match could be found
route_set.add "/user/:id", :user_get
route_set.add "/user/:id", :user_delete
route_set.add "/user/:id/posts", :user_posts_get

route_set.find_routes("/user/10").map &.payload? # => [:user_get, :user_delete]

# Finding routes from a payload:
route_set.find("/get/users/3").payload # => :users
route_set.find("/get/users/3/books").payload # => :users_books
route_set.find("/get/books/3").payload # => :book

# `RoutedResult` returns payload and named parameters
result = route_set.find("/get/posts/my_trip_to_kansas/comments")
result.found? # => true
result.params # => {"post_name" => "my_trip_to_kansas"}
```

## Performance

`crystal-alpha run examples/benchmark.cr --release` compares this router with [radix](https://github.com/luislavena/radix) (radix is a development dependency: run `minecart install` first). The benchmark's cases show where each router is quicker:

- Amber Router is quicker on long path segments.
- radix is quicker on a bare root path, on catch-all routes, and on paths with many segments or many variables.
- The other cases are close, and which one wins changes from run to run.

Absolute numbers depend on your machine and Crystal version, so run the benchmark yourself before you choose. A pull request that changes the router's speed includes the benchmark's output.

## Contributing

Amber Router follows [Amber's contributor process](.github/CONTRIBUTING.md): start from an issue, comment `/claim` on it, then open a pull request that says `Closes #N`. A check on every pull request reads that link. [Questions and help](.github/SUPPORT.md) go to Discord or Discussions, and [security problems](.github/SECURITY.md) go to private reporting.

## Contributors

Created by [Robert L Carpenter](https://github.com/robacarp). Part of the [Amber Framework](https://amberframework.org).

[MIT license](LICENSE)

<p align="center">
<a href="https://amberframework.org">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/amber-lockup-dark.svg">
  <img src="docs/brand/amber-lockup-light.svg" height="64" alt="Amber Framework">
</picture>
</a>
</p>

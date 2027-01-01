# Tsootr

**Simple tools for the cloud, and the language they are written in.**

Tsootr is becoming an ecosystem, with a programming language at its center. The name comes from the Malagasy word *tsotra*: "simple", "smooth".

This is a whole web service, with its test:

```tsootr
import std/http.{BadRequest, Request, Response, Router, Server, Status, TestClient};

fn routes() -> Router => Router.new().get("/hello/:name", hello);

fn hello(req: Request) -> Response fails BadRequest {
    Response.text(Status.Ok, "Hello, {try req.param("name")}!")
}

fn main() -> () fails Error {
    try (try Server.bind("127.0.0.1:8080")).serve(routes());
}

test "it greets" {
    val app = TestClient.new(routes());
    expect_eq(app.get("/hello/Soa").text(), "Hello, Soa!");
}
```

## What we promise

- **Developers first.** One tool builds, tests and formats. An error message says what is wrong, and what to write instead.
- **Made for cloud services and system tools.** That is what the language, the library and the tools are designed for.
- **Tests are easy to write.** A test stands next to the code. The clock, the network and the files can be replaced by fakes, without a framework.
- **Easy on your eyes.** The syntax is simple and the API is elegant, so a long `.tsr` file won't tire you.
- **Quiet when idle.** The service above needs about 1.5 MB of memory, and almost no processor time while it waits.
- **Memory safe by default.** Ordinary Tsootr can't corrupt memory. With `@system` or C you still can, but the code will be elegant.

## What we don't promise, but keep an eye on

- **To be the fastest language.** We care about speed, but we don't chase benchmarks.
- **Desktop and mobile apps.** They may work one day. They don't decide how Tsootr is designed. The only ones we plan are for fun: the emulator [Tsidy](https://github.com/tsootr/tsidy), the game engine Ages and its game Elatra. Developers need to relax too.

## What we want to build

The language comes first. After it, written in Tsootr:

- a home for your code, with CI/CD
- a storage server that speaks S3
- tools for AI
- and more, once these are good

None of them exists yet.

## Tsootr and Blood

Tsootr has a lot in common with [Blood](https://github.com/anomalyco/blood), another new language. In both, a function says which services it uses and how it can fail, memory is safe without a garbage collector, and tests stand next to the code.

I didn't know Blood when I started Tsootr, so the similarity is an accident. Both seem to borrow from the same languages, such as Swift, Rust and Zig. Or maybe it's because Tsootr was written together with Claude Opus 5.6.

The goals are different. Blood wants to be a language for building anything. Tsootr is made for cloud services and system tools. If you want to build a desktop app, have a look at Blood.

## Where it stands

Tsootr is in development, and the language can still change. The compiler checks, runs, tests and formats programs, and builds them for Linux on x86-64. A large part of the standard library is still missing.

The largest program so far is [Tsidy](https://github.com/tsootr/tsidy), an emulator of the first Game Boy. It plays a whole game to its ending.

## Start here

- [Getting started](https://github.com/tsootr/book/blob/main/01-getting-started.md), the first chapter of the [book](https://github.com/tsootr/book)
- [Install Tsootr](https://tsootr.org/start.html) on Linux: `curl -fsSL https://tsootr.org/install.sh | sh`
- [examples](https://github.com/tsootr/examples), and [a first small game](https://github.com/tsootr/sdl/tree/main/examples/apples)

| More | |
|---|---|
| [reference](https://github.com/tsootr/lang/blob/main/docs/reference/README.md), [standard library](https://github.com/tsootr/lang/blob/main/docs/std/README.md) | the exact rules, and the pages of each module |
| [lang](https://github.com/tsootr/lang) | the compiler, which is written in Tsootr, and the [sources of the standard library](https://github.com/tsootr/lang/tree/main/std) |
| [bootstrap](https://github.com/tsootr/bootstrap) | the first compiler, in Rust, which builds `lang` |
| [tests](https://github.com/tsootr/tests) | programs that test the language |
| [sdl](https://github.com/tsootr/sdl), [editors](https://github.com/tsootr/lang/blob/main/editors/README.md) | windows and sound, and support for editors |

Website: [tsootr.org](https://tsootr.org)

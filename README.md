# Orcgen

> [!WARNING]
> **Orcgen is no longer maintained.** v2.0.4 is the last release. Published versions keep working, but there will be no fixes or new features.
>
> Use one of these instead:
>
> - [chromedp](https://github.com/chromedp/chromedp): control Chrome from Go, including PDF and screenshot output.
> - [Gotenberg](https://gotenberg.dev): a Docker API that converts HTML and URLs to PDF.
> - [Playwright CLI](https://playwright.dev/agent-cli/commands/screenshots-pdf): PDFs and screenshots from the command line.

Orcgen is a Go package that enables an easy-to-use conversion of web pages and HTML content to various file formats like PDF, PNG, and JPEG.
The underlying implementation uses the [Rod library](https://github.com/go-rod/rod) for the page conversion.

## Functionalities and packages

Orcgen provides the following functionalities:

- Conversion of web pages and HTML content to a static file (PNG, PDF...).

  - This can be done simply using the Generate function, but if you need
  prior configuration, you can access all the webdriver functionalities.
  - You can also use the other functions at orcgen.go, as specified in the examples page.

### Package folder

- FileInfo:
    A struct to standardize the returns and file saves.
    There's a Output function that writes the content to a output file.

- Handlers:
    The implementations of the page file save functionality (PDF / Screenshots).

- Webdriver:
    Simple wrapper over rod library.

## Installation

To use Orcgen, you can install it via Go modules:

```sh
    go get github.com/luabagg/orcgen/v2
```

Then you can import it in your Go code:

```go
    import "github.com/luabagg/orcgen/v2"
```

## Usage Example

```go
    import "github.com/luabagg/orcgen/v2"

    // Webpage conversion
    orcgen.Generate(
        "https://www.github.com",
        orcgen.ScreenshotConfig{
            Format: "webp",
        },
        "github.webp",
    )

    // HTML conversion
    orcgen.Generate(
        []byte("my html"),
        orcgen.PDFConfig{
            Landscape:         true,
            PrintBackground:   true,
            PreferCSSPageSize: true,
        },
        "html.pdf",
    )
```

The package comes with examples that demonstrate the usage of the various functions and features provided by Orcgen. It's the way-to-go if you're trying to use this package for the first time.

You can see more in [examples_test.go](https://github.com/luabagg/orcgen/tree/main/examples_test.go) page.

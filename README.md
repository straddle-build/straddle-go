# Straddle API

This library provides convenient access to the Straddle API from Go.

The full API of this library can be found in [api.md](./api.md).

<br />

## Contents

- [Installation](#installation)
- [Usage](#usage)
- [API Reference](./api.md)
- [Authentication](#authentication)
- [File uploads](#file-uploads)
- [Errors](#errors)
- [Client Options](#client-options)
- [Request Options](#request-options)
- [Retries and Timeouts](#retries-and-timeouts)
- [Webhooks](#webhooks)
- [Raw responses](#raw-responses)
- [Undocumented requests](#undocumented-requests)
- [Helpers](#helpers)
- [Logging](#logging)
- [Requirements](#requirements)

<br />

## Installation

```sh
go get github.com/straddle-build/straddle-go
```

<br />

## Migrating from github.com/straddleio/straddle-go

The module moved from `github.com/straddleio/straddle-go`, whose last release is v0.2.0, to `github.com/straddle-build/straddle-go`. v1 is not source compatible with v0.2.0, so expect compile errors after you switch.

1. Add the new module:

   ```sh
   go get github.com/straddle-build/straddle-go@v1.0.4
   ```

2. Change every import of `github.com/straddleio/straddle-go` to `github.com/straddle-build/straddle-go`, including subpackage imports such as `github.com/straddleio/straddle-go/option`.

3. Update client setup:

   | v0.2.0 | v1.0.4 |
   | --- | --- |
   | `option.WithAPIKey(key)` | `option.WithBearer(key)` |
   | Reads `STRADDLE_API_KEY` | Reads `BEARER`. Pass `option.WithBearer(os.Getenv("STRADDLE_API_KEY"))` to keep the old variable. |
   | `option.WithEnvironmentSandbox()` | `option.WithEnvironmentStraddleApiServer()`, which is also the default |
   | `option.WithEnvironmentProduction()` | `option.WithBaseURL("https://production.straddle.com/")` |

4. Drop the old requirement and rebuild:

   ```sh
   go mod tidy
   go build ./...
   ```

   Fix any remaining compile errors against the [API reference](./api.md). For example, the `shared` package no longer exists.

Pointing the old path at the new module with a `replace` directive does not work. The v1 packages import their own module path, and Go refuses to use one module version under two paths, so rewrite the imports instead.

<br />

## Usage

```go
package main

import (
	"context"
	"fmt"
	"os"

	sdk "github.com/straddle-build/straddle-go"
	"github.com/straddle-build/straddle-go/option"
)

func main() {
	client := sdk.NewClient(
		option.WithBearer(os.Getenv("BEARER")),
	)

	account, err := client.Accounts.Get(context.Background(), "7c9e6679-7425-40de-944b-e07fc1f90ae7", sdk.AccountGetParams{})
	if err != nil {
		panic(err)
	}

	fmt.Println(account)
}
```

The examples in the following sections assume a `client` configured as shown above.

See the [API reference](./api.md) for every available operation.

<br />

## Authentication

Pass credentials to the generated client constructor. Environment variables are read automatically when supported by the target runtime.

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `option.WithBearer` | `func(string) option.RequestOption` | - | Send the API key as a bearer token in the `Authorization` header. Defaults to BEARER. |

Declared schemes:

- `Bearer` bearer token

<br />

## File uploads

A file field is `param.Field[io.Reader]`. The part's file name comes from the reader's `Filename() string` method, or else its `Name() string` method, as an `*os.File` from `os.Open` has (only the base name is sent), and is `anonymous_file` otherwise. Its content type comes from a `ContentType() string` method, and is `application/octet-stream` otherwise. `sdk.FileParam(reader, filename, contentType)` wraps any reader with both, already as a field.

```go
charge, err := client.Charges.UploadAuthorizationProof(context.Background(), "7c9e6679-7425-40de-944b-e07fc1f90ae7", sdk.ChargeUploadAuthorizationProofParams{
	File: sdk.F[io.Reader](strings.NewReader("")),
})
if err != nil {
	panic(err)
}

fmt.Println(charge)

// imports: "context", "fmt", "io", "strings", sdk "github.com/straddle-build/straddle-go"
```

<br />

## Errors

Non-success responses return generated API errors. Error objects expose status, headers, response body, and request metadata where the target runtime supports it.

```go
account, err := client.Accounts.Get(context.Background(), "7c9e6679-7425-40de-944b-e07fc1f90ae7", sdk.AccountGetParams{})
if err != nil {
	var apiErr *sdk.Error
	if errors.As(err, &apiErr) {
		fmt.Println(apiErr.StatusCode, apiErr.JSON.RawJSON())
	}
	panic(err)
}

// imports: "context", "errors", "fmt", sdk "github.com/straddle-build/straddle-go"
```

Documented error statuses: `400`, `401`, `403`, `404`, `422`, `500`.

<br />

## Client Options

Configure the generated client by setting any of these options when you create it.

```go
client := sdk.NewClient(
	option.WithBaseURL("https://api.example.com"),
	option.WithMaxRetries(2),
	option.WithRequestTimeout(60*time.Second),
)

// imports: sdk "github.com/straddle-build/straddle-go", "github.com/straddle-build/straddle-go/option", "time"
```

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `option.WithBearer` | `func(string) option.RequestOption` | `os.Getenv("BEARER")` | Send the API key as a bearer token in the `Authorization` header. |
| `option.WithEnvironmentStraddleApiServer` | `func() option.RequestOption` | - | Select the straddle_api_server API environment. |
| `option.WithBaseURL` | `func(string) option.RequestOption` | `os.Getenv("STRADDLE_BASE_URL")` | Override the default API base URL. |
| `option.WithRequestTimeout` | `func(time.Duration) option.RequestOption` | - | Maximum time to wait for each request attempt. |
| `option.WithMaxRetries` | `func(int) option.RequestOption` | `2` | Number of retries for temporary failures. |
| `option.WithHTTPClient` | `func(option.HTTPClient) option.RequestOption` | - | Custom HTTP client or transport implementation. |

<br />

## Request Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `option.WithHeader` | `func(string, string) option.RequestOption` | - | Set a per-request header. |
| `option.WithQuery` | `func(string, string) option.RequestOption` | - | Set a per-request query parameter. |
| `option.WithRequestBody` | `func(string, any) option.RequestOption` | - | Override the serialized request body and content type. |
| `option.WithResponseInto` | `func(**http.Response) option.RequestOption` | - | Capture the raw HTTP response. |
| `option.WithResponseBodyInto` | `func(any) option.RequestOption` | - | Override the response deserialization target. |

<br />

## Retries and Timeouts

Generated clients support request timeouts and retry temporary failures such as network errors, 408, 409, 429, and 5xx responses. Retry delays honor `Retry-After` headers when present. Tune the retry and timeout client options shown above, or override them per request.

<br />

## Webhooks

The webhook helper verifies the signature of each delivery your server receives, then decodes its body into a typed event. Pass it the request body exactly as it arrived, before any JSON parsing, together with the request headers: the signature covers the raw body, so one that was parsed and re-serialized fails verification. A delivery whose signature does not verify is rejected before it is decoded.

```go
// `payload` is the raw request body; `r` is the *http.Request it arrived on.
event, err := client.Webhooks.Unwrap(payload, r.Header)
if err != nil {
	// The signature did not verify, or the payload did not decode.
}
```

The signing secret comes from the client's `option.WithWebhookSecret` option, which defaults to the `STRADDLE_WEBHOOK_SECRET` environment variable. Pass `option.WithWebhookSecret(secret)` to use a different secret for one call.

The same resource also has:

- `client.Webhooks.VerifySignature(payload, r.Header, secret, time.Now())` checks a delivery's signature, and fails when it does not verify.
- `client.Webhooks.ParseUnsafe(payload)` decodes a body into a typed event without checking its signature. Use it only for a body verified elsewhere, or in tests.

<br />

## Raw responses

Pass `option.WithResponseInto` to capture the `*http.Response` a call received, alongside the value it returns:

```go
var httpResponse *http.Response
account, err := client.Accounts.Get(context.Background(), "7c9e6679-7425-40de-944b-e07fc1f90ae7", sdk.AccountGetParams{}, option.WithResponseInto(&httpResponse))
if err != nil {
	panic(err)
}

fmt.Println(account)
fmt.Println(httpResponse.StatusCode, httpResponse.Header)

// imports: "context", "fmt", "github.com/straddle-build/straddle-go/option", "net/http", sdk "github.com/straddle-build/straddle-go"
```

The response body has already been read into the returned value. To decode it into a type of your own instead, pass `option.WithResponseBodyInto(&dst)`.

<br />

## Undocumented requests

For an endpoint the SDK has no method for, call the client’s `Get`, `Post`, `Put`, `Patch` or `Delete`, or `Execute` with any method, with a path relative to the base URL. A params value that is not one of the SDK’s params types is sent as a JSON body, and the response is decoded into the value you point at:

```go
var result map[string]any
err := client.Post(context.TODO(), "/undocumented/endpoint", map[string]any{"name": "value"}, &result)
if err != nil {
	panic(err)
}
fmt.Println(result)

// imports: "context", "fmt"
```

These calls go through the client’s authentication, retries and timeouts like any generated method. To send what the document does not describe on a generated call, pass request options to it: `option.WithJSONSet(key, value)` sets a property of the JSON body, `option.WithQuery(key, value)` a query parameter, and `option.WithHeader(key, value)` a header.

<br />

## Helpers

- Use the generated `F`, `Null`, `Raw`, `Int`, `String`, `Float`, `Bool`, and `FileParam` helpers when setting optional params.

<br />

## Logging

- Wrap the HTTP client with `option.WithMiddleware(...)` to add request logging or tracing.

<br />

## Requirements

- Go 1.22 or newer

Powered by Scalar.

# Straddle Go SDK

This library provides convenient access to the Straddle API from Go.

The REST API documentation can be found on [docs.straddle.com](https://docs.straddle.com). The full API of this library can be found in [api.md](./api.md).

<br />

## Contents

- [Installation](#installation)
- [Usage](#usage)
- [API Reference](./api.md)
- [Environments and account scoping](#environments-and-account-scoping)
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
- [Migrate from the straddleio module](#migrate-from-the-straddleio-module)
- [Straddle documentation and support](#straddle-documentation-and-support)

<br />

## Installation

```sh
go get github.com/straddle-build/straddle-go
```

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

	page, err := client.Customers.List(context.Background(), sdk.CustomerListParams{
		PageNumber: sdk.F[int64](1),
		PageSize:   sdk.F[int64](10),
	})
	if err != nil {
		panic(err)
	}

	fmt.Println(page)
}
```

The examples in the following sections assume a `client` configured as shown above.

See the [API reference](./api.md) for every available operation.

<br />

## Environments and account scoping

Create an API key in the [Straddle Dashboard](https://dashboard.straddle.com) and match it to the selected environment. Sandbox uses `https://sandbox.straddle.com` (the default) and Production uses `https://production.straddle.com`. You can also override the base URL with `STRADDLE_BASE_URL`. See [environments](https://docs.straddle.com/api-reference/environments) and [API authentication](https://docs.straddle.com/api-reference/authentication).

For SaaS platform keys, pass the `Straddle-Account-Id` parameter to select the embedded account you are acting on. Direct accounts and marketplaces omit `Straddle-Account-Id` on customer, paykey, and Bridge calls and supply it only on seller-scoped operations such as charges and payouts. See [platform account scoping](https://docs.straddle.com/guides/embed/api-headers).

For write operations, pass an `Idempotency-Key` (10 to 40 printable ASCII characters) and reuse the same key when retrying a request. Never reuse an idempotency key after a `400` response. See [idempotency](https://docs.straddle.com/api-reference/idempotency).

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
value, err := client.Customers.List(context.Background(), sdk.CustomerListParams{
	PageNumber: sdk.F[int64](1),
	PageSize:   sdk.F[int64](10),
})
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
page, err := client.Customers.List(context.Background(), sdk.CustomerListParams{
	PageNumber: sdk.F[int64](1),
	PageSize:   sdk.F[int64](10),
}, option.WithResponseInto(&httpResponse))
if err != nil {
	panic(err)
}

fmt.Println(page)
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

<br />

## Migrate from the straddleio module

The module moved from `github.com/straddleio/straddle-go` (last release `v0.2.0`) to `github.com/straddle-build/straddle-go`. Version 1 changes the source API, so update imports and client setup together.

Add the new module:

```sh
go get github.com/straddle-build/straddle-go@latest
```

Change every import of `github.com/straddleio/straddle-go` to `github.com/straddle-build/straddle-go`, including subpackages such as `option`.

Update client setup using the following mapping:

| v0.2.0 | v1.x |
| --- | --- |
| `option.WithAPIKey(key)` | `option.WithBearer(key)` |
| Reads `STRADDLE_API_KEY` | Reads `BEARER`; pass `option.WithBearer(os.Getenv("STRADDLE_API_KEY"))` to keep the earlier variable |
| `option.WithEnvironmentSandbox()` | `option.WithEnvironmentStraddleApiServer()`, also the default |
| `option.WithEnvironmentProduction()` | `option.WithBaseURL("https://production.straddle.com/")` |

Remove the old requirement and rebuild:

```sh
go mod tidy
go build ./...
```

Resolve remaining compile errors against the [method reference](./api.md). For example, the `shared` package no longer exists. Rewrite imports instead of using a `replace` directive from the old module path to the new one, because Go rejects using one module version under two paths.

<br />

## Straddle documentation and support

- [API method reference](./api.md) for every generated method, parameter, and type.
- [Straddle guides](https://docs.straddle.com) for payment flows, sandbox testing, and API concepts.
- [API errors](https://docs.straddle.com/api-reference/errors) for status codes and recovery guidance.
- [Straddle Dashboard](https://dashboard.straddle.com) for API keys, webhooks, and sandbox testing.

Powered by Scalar.

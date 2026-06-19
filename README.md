# ZSK Web API Preview

A single-file, dependency-free web client for the ZSK Web API (`ZskWebApiService.svc`).
Build a request from a form and preview the result (`CreatePNG`) or download the embroidery
file (`TC` / `TBF` / `DST` / `DSZ`).

## Live page

https://thomasm1960.github.io/zsk-web-api-preview/

## Usage

1. Enter your **WebApiLicense** at the top of the form (no key is bundled).
2. Set text, font, size, needle colors, TrueView options and resolution.
3. **Preview** renders the PNG; **TC / TBF / DST / DSZ** request and download the embroidery file.

### Fonts & stitch parameters

- **Load fonts** → sends `GetFontList` and fills the *FontFamily* dropdown (click the field to see all fonts).
- **Load settings** → sends `GetFontSettings` and fills the *stitch parameter* dropdown.

### Needle colors (thread lists)

Click **Choose folder…** and select `C:\ProgramData\BasePac10ASP\Garnhersteller` to load the
manufacturer color lists. Each needle's color is read from the selected list (max 24 needles);
the dropdown shows the color number (ID) plus a swatch. Browsers cannot read that path
automatically, so the folder is selected client-side and never leaves the machine.

## How it talks to the service

- Requests are sent to `<endpoint>/StitchJob` with `Content-Type: text/plain` (a CORS-safe content
  type that avoids an `OPTIONS` preflight, which the WCF endpoint does not answer).
- The response is `JobResponseType`; for `CreatePNG` the base64 PNG is in `RequestData`, for the
  embroidery formats `RequestData` holds the base64 binary file.

## CORS note

The page calls the service directly from the browser. For the browser to read the response, the
server must send the `Access-Control-Allow-Origin` header. If it is missing, the call fails with
"Failed to fetch" — in that case serve this page from the same host as the service, or route the
request through a server-side proxy.

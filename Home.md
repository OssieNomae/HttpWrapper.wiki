<div align="center">
  <h1 align="center">Documentation</h1>
  HttpWrapper is an Easy to use HttpWrapper around Roblox' already existing HTTPService API
</div>

***
## Methods

### `.HttpRequest(RequestOptions)`
Returns a `HttpResponse`
```lua
-- Simple Get Request
local Response = HttpWrapper.HttpRequest({
	Url = "https://httpbin.org/get",
	Method = "GET"
})

-- Put Request with Url Params
local Response = HttpWrapper.HttpRequest({
	Url = HttpWrapper.AddURLParams("https://httpbin.org/put", {
		Name = "Tobie",
		Data = "Some random data",
		Test = "StringVariable",
	}),
	Method = "PUT",
	Headers = {
		["Content-Type"] = "application/json"
	},
	Body = HttpWrapper.JSONEncode({
		Hello = "Put"
	})
})

print(Response) -- { Body: string?, Success: boolean, StatusCode: number, StatusMessage: string }

-- Response Checking
if not Response.Success then return end

local Result = HttpWrapper.JSONDecode(Response.Body)
print(Result)
```
> [!NOTE]
> `HttpResponse` -> `StatusCode`, `StatusMessage` may vary from API to API and not always follow a singular standard <br/>
> With HttpWrapper `ExecutionErrors` will always return a `StatusCode 500`

References:
- [RequestOptions](https://create.roblox.com/docs/reference/engine/classes/HttpService#RequestAsync) -> _Request Dictionary Fields + HTTP Headers_
- [HttpHeaders](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers)
- [HttpStatus Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

***
### `.PromiseHttpRequest(RequestOptions)`
Returns a `Promise` of a `HttpResponse`, refer to `HttpRequest`
```lua
local Promise = HttpWrapper.PromiseHttpRequest({
	Url = "https://httpbin.org/get",
	Method = "GET"
})
local Success, Result = Promise:await() -- yields
```
References:
- [Promise](https://github.com/evaera/roblox-lua-promise)
- [RequestOptions](https://create.roblox.com/docs/reference/engine/classes/HttpService#RequestAsync) -> _Request Dictionary Fields + HTTP Headers_

***
### `.AddURLParams(Url, Parameters)`
Returns the `Url` with `Parameters` added onto
```lua
local Url = HttpWrapper.AddURLParams("https://www.google.com", {
	Name = "Tobie",
	Data = "Some random data",
	Test = "StringVariable",
}) -- Returns "https://www.google.com?Test=StringVariable&Name=Tobie&Data=Some%20random%20data"
```
References:
- [URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)

***
### `.JSONEncode(Table)`
Shortcut for [`HttpService:JSONEncode()`](https://create.roblox.com/docs/reference/engine/classes/HttpService#JSONEncode)

***
### `.JSONDecode(String)`
Shortcut for [`HttpService:JSONDecode()`](https://create.roblox.com/docs/reference/engine/classes/HttpService#JSONDecode)
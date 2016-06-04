RFC7230 header-field parser.

All API functions are guaranteed to be stateless (i. e. free of local static objects).

# RFC7230 BNF
```
header-field = field-name ":" OWS field-value OWS
```

# struct izm_http_header
representing a header-field.

## Definition
```C
/* from parser.h */
struct izm_http_header {
	const char *name;
	size_t name_size;

	const char *value;
	size_t value_size;	
};
```

- `const char *name`: pointer to the first char of field name.

- `size_t name_size`: size of field name.

- `const char *value`: pointer to the first char of field value.

- `size_t value_size`: size of field value.

## Example
```C
char buf[] = "Host: localhost\r\nConnection: Keep-Alive\r\n\r\n";
struct izm_http_header h[2];

/* parsing buffer */

h[0].name == buf + 0;
h[0].name_size == 4;
h[0].value == buf + 6; /* &'l' */
h[0].value_size == 9;

h[1].name == buf + 17; /* &'C' */
h[1].name_size == 10;
h[1].value == buf + 29; /* &'K' */
h[1].value_size == 10;
```

# struct izm_http_headers_parser
Structure for saving states of the parser.

The definition of this structure depends on implemention, and might be changed in future. **DO NOT** access members of this structure directly.

This structure must be zero-initialized before calling izm_http_parse_headers for the first time.

No desctructor is required.

# int izm_http_parse_headers()
Extract header-field(s) from `input`.

## Declaration
```C
/* from parser.h */
int izm_http_parse_headers(struct izm_http_headers_parser *parser,
			   struct izm_http_header headers[], uint32_t headers_count,
			   uint32_t *headers_filled, size_t *bytes_scanned,
			   const char *input, size_t input_size);
```

## Arguments
- Input/Output `struct izm_http_headers_parser *parser`: Parser structure for saving internal states.

- Output `struct izm_http_header headers[]`: **EMPTY** structures for header field object(s) extracted from `input`.

- Input `uint32_t headers_count`: Available header field structures.

- Output `uint32_t *headers_filled`: Header field structures filled **DURING THIS CALL**.

- Output `size_t *bytes_scanned`: Bytes scanned by the parser. Guaranteed to be smaller or equal to `input_size`.

- Input `const char *input`: Input buffer.

- Input `size_t input_size`: Available size of `input`.

## Return values
- `IZM_PARSER_OK`: EOF(CRLFCRLF) encountered.

- `IZM_PARSER_CONTINUE`: More input data is required for completing parsing or no empty header field structures available.

- `IZM_PARSER_BAD_REQUEST`: Syntax error found in input data. Resuming is not possible after returning this value.

## Examples
```C
int parse_string(const char *str) {
	size_t bytes_parsed;
	struct izm_http_headers_parser rlp;
	struct izm_http_header h[32];
        uint32_t hf;
	bzero(&rlp, sizeof(rlp));
	
	return izm_http_parse_headers(&rlp, &rl, h, 32, &hf, &bytes_parsed, str, strlen(str));
}

parse_string("\r\n"); /* IZM_PARSER_OK, hf == 0 */
parse_string("Host: localhost\r\n\r\n"); /* IZM_PARSER_OK, hf == 1, [("Host", "localhost")] */
parse_string("Host: localhost\r\nConnection: Keep-Alive\r\n\r\n") /* IZM_PARSER_OK, hf == 1, [("Host", "localhost"), ("Connection", "Keep-Alive")] */
parse_string("Host: localhost")	/* IZM_PARSER_CONTINUE, hf == 0 */
parse_string("Host: localhost\r\n") /* IZM_PARSER_CONTINUE, hf == 0 */
parse_string("Host: localhost\r\nC") /* IZM_PARSER_CONTINUE, hf == 1, [("Host", "localhost")] */
parse_string("Multiline-Field: line 1\r\n line 2\r\n line 3\r\n\r\n") /* IZM_PARSER_OK, hf == 1, [("Multiline-Field", "line 1\r\n line 2\r\n line 3")] */
parse_string("Hey buddy I think you've got the wrong door.\r\n\r\n") /* IZM_PARSER_BAD_REQUEST. KNOWN BUG: May return IZM_PARSER_WILL_SHOW_YOU_WHOS_THE_BOSS_OF_THIS_GYM. */
```

## Notes
- When resuming from `IZM_PARSER_CONTINUE`, the value of `input` must be **EXACTLY THE SAME** of previous calls. (i. e. must be the **SAME ADDRESS**).

- All output parameters need no initialization.

- The parser may fill some of header field structures even when some error occurs. However, such behavior should not be considered in practical usage.
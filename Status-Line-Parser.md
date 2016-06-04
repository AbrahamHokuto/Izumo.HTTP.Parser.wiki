RFC7230 status-line parser.

All API functions are guaranteed to be stateless (i. e. free of local static objects).

# RFC7230 BNF
```
status-line = HTTP-version SP status-code SP reason-phrase CRLF
```

# struct izm_http_status_line 
representing a status-line.

## Definition
```C
/* from parser.h */
struct izm_http_status_line {
	int status_code;

	const char *reason;
	size_t reason_size;

	int httpver_major;
	int httpver_minor;
};
```

- `int status_code`: Status code

- `const char *reason`: pointer to the first char of reason string.

- `size_t reason_size`: size of reason.

- `int httpver_major`:  major version number of requested http protocol.

- `int httpver_minor`:  minor version number of requested http protocol.

## Example
```C
char buf[] = "HTTP/1.1 418 I'm a teapod\r\n";
struct izm_http_status_line sl;
/* parsing buffer */
sl.status_code == 418;
sl.reason == buf + 13; /* &'I' */
sl.reason_size == 12;
sl.httpver_major == 1;
sl.httpver_minor == 1;
```

# struct izm_http_status_line_parser
Structure for saving states of the parser.

The definition of this structure depends on implemention, and might be changed in future. **DO NOT** access members of this structure directly.

This structure must be zero-initialized before calling izm_http_parse_status_line for the first time.

No desctructor is required.

# int izm_http_parse_status_line()
Extract status-line from `input`.

## Declaration
```C
/* from parser.h */
int izm_http_parse_status_line(struct izm_http_status_line_parser *parser,
			       struct izm_http_status_line *status_line,
			       size_t *bytes_scanned,
			       const char *input, size_t input_size);
```

## Arguments
- Input/Output `struct izm_http_status_line_parser *parser`: parser structure for saving internal states.

- Output `struct izm_http_status_line *status_line`: status-line object extracted from `input`.

- Output `size_t *bytes_scanned`: Bytes scanned by the parser. Guaranteed to be smaller or equal to `input_size`.

- Input `const char *input`: Input buffer.

- Input `size_t input_size`: Available size of `input`.

## Return values
- `IZM_PARSER_OK`: Completed parsing the status-line without any error. All fields in `status_line` is available.

- `IZM_PARSER_CONTINUE`: More input data is required for completing parsing. Any field in `status_line` not available yet is guaranteed to be unchanged.

- `IZM_PARSER_BAD_REQUEST`: Syntax error found in input data. Resuming is not possible after returning this value.

## Examples
```C
int parse_string(const char *str) {
	size_t bytes_parsed;
	struct izm_http_status_line_parser slp;
        struct izm_http_status_line sl;
	bzero(&slp, sizeof(slp));
	
	return izm_http_parse_request_line(&slp, sl, &bytes_parsed, str, strlen(str));
}

parse_string("HTTP/1.1 200 OK\r\n"); /* IZM_PARSER_OK */
parse_string("HTTP");		     /* IZM_PARSER_CONTINUE, no fields in sl is available */
parse_string("HTTP/1");		     /* IZM_PARSER_CONTINUE, sl.httpver_major is available */
parse_string("HTTP/1.1 200 ");	     /* IZM_PARSER_CONTINUE, sl.httpver_major, sl.httpver_minor and sl.status_code is available */
parse_string("HTTP/1.1 200 OK\r");   /* IZM_PARSER_CONTINUE, all fields available */
parse_string("F@CK♂U\r\n");	    /* IZM_PARSER_BAD_REQUEST */
```

## Notes
- When resuming from `IZM_PARSER_CONTINUE`, the value of `input` must be **EXACTLY THE SAME** of previous calls. (i. e. must be the **SAME ADDRESS**).

- All output parameters need no initialization.

- Some fields in status_line structure may be available even when some error occurs. However, they are currently undocumented and such behavior should not be considered in practical usages.
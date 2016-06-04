RFC7230 request-line parser.

All API functions are guaranteed to be stateless (i. e. free of local static objects).

# RFC7230 BNF
```
request-line = method SP request-target SP HTTP-version CRLF
```

# struct izm_http_request_line 
representing a request-line.

## Definition:
```C
/* from parser.h */
struct izm_http_request_line {
	const char *method;
	size_t method_size;

	const char *target;
	size_t target_size;
	
	int httpver_major;
	int httpver_minor;
};
```

- `const char *method`: pointer to the first char of method.

- `size_t method_size`: size of method.

- `const char *target`: pointer to the first char of target.

- `size_t target_size`: size of target.

- `int httpver_major`:  major version number of requested http protocol.

- `int httpver_minor`:  minor version number of requested http protocol.

## Example
```C
char buf[] = "GET /example HTTP/1.1\r\n";
struct izm_http_request_line rl;
/* parsing buffer */
rl.method == buf + 0;
rl.method_size == 3;
rl.target == buf + 4; /* &'/' */
rl.target_size == 8;
rl.httpver_major == 1;
rl.httpver_minor == 1;
```

# struct izm_http_request_line_parser
Structure for saving states of the parser.

The definition of this structure depends on implemention, and might be changed in future. **DO NOT** access members of this structure directly.

This structure must be zero-initialized before calling izm_http_parse_request_line for the first time.

No desctructor is required.

# int izm_http_parse_request_line()
Extract request-line from `input`.

## Declaration
```C
/* from parser.h */
int izm_http_parser_request_line(struct izm_http_request_line_parser *parser,  
                                   struct izm_http_request_line *request_line,  
                                   size_t *bytes_scanned,  
                                   const char *input, size_t input_size);
```

## Arguments
- Input/Output `struct izm_http_request_line_parser *parser`: parser structure for saving internal states.

- Output `struct izm_http_request_line *request_line`: request-line object extracted from `input`.

- Output `size_t *bytes_scanned`: Bytes scanned by the parser. Guaranteed to be smaller or equal to `input_size`.

- Input `const char *input`: Input buffer.

- Input `size_t input_size`: Available size of `input`.

## Return values
- `IZM_PARSER_OK`: Completed parsing the request-line without any error. All fields in `request_line` is available.

- `IZM_PARSER_CONTINUE`: More input data is required for completing parsing. Any field in `request_line` not available yet is guaranteed to be unchanged.

- `IZM_PARSER_BAD_REQUEST`: Syntax error found in input data. Resuming is not possible after returning this value.

## Examples:
```C
int parse_string(const char *str) {
	size_t bytes_parsed;
	struct izm_http_request_line_parser rlp;
	struct izm_http_request_line rl;
	bzero(&rlp, sizeof(rlp));
	
	return izm_http_parse_request_line(&rlp, &rl, &bytes_parsed, str, strlen(str));
}

parse_string("GET / HTTP/1.1\r\n"); /* IZM_PARSER_OK */
parse_string("GET");		    /* IZM_PARSER_CONTINUE, no fields in rl is available */
parse_string("GET ");		    /* IZM_PARSER_CONTINUE, rl.method and rl.method_size is available */
parse_string("GET / ");		    /* IZM_PARSER_CONTINUE, rl.method, rl.method_size, rl.target and rl.target_size is available */
parse_string("GET / HTTP/1");	    /* IZM_PARSER_CONTINUE, rl.method, rl.method_size, rl.target, rl.target_size and rl.httpver_major is available */
parse_string("GET / HTTP/1.1");	    /* IZM_PARSER_CONTINUE, all fields available */
parse_string("F@CK♂U\r\n");	    /* IZM_PARSER_BAD_REQUEST */
```

## Notes
- When resuming from `IZM_PARSER_CONTINUE`, the value of `input` must be **EXACTLY THE SAME** of previous calls. (i. e. must be the **SAME ADDRESS**).

- All output parameters need no initialization.

- Some fields in request_line structure may be available even when some error occurs. However, they are currently undocumented and such behavior should not be considered in practical usages.
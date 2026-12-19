---
inclusion: manual
---

# Template: API documentation

Apply this template whenever you write or update documentation for an API endpoint in this conversation.

Rules:
- Read the facts from the code and configuration: path, method, authentication and required permission, validation constraints, every error the endpoint can return and its status code. Never guess; mark anything you could not confirm as `TO CONFIRM`.
- If the repo uses OpenAPI annotations, document through annotations in the existing style (operation summary, parameters, request body, every response code with its schema) instead of a separate file.
- Never change API behaviour while documenting it. If you find a mismatch between code and existing docs, report it.
- Examples use fake data only and must be valid JSON. Money as decimal strings with currency; dates in ISO-8601 with offset.
- Errors follow the repo's error format (RFC 9457 `ProblemDetail` if none is defined); list each error code and when it occurs.
- Mark deprecated fields and endpoints, with the replacement.

For each endpoint:

```
### <METHOD> <path>
<One sentence: business purpose.>

Authentication: <mechanism and required role/permission>
Idempotency: <idempotency key header, or why not needed>

Request
| Name | In (path/query/header/body) | Type | Required | Constraints | Description |

Responses
| HTTP code | When | Body schema |

Errors
| Error code | HTTP code | When |

Example request (fake data)
Example response (fake data)

Notes: pagination (max page size), rate limits, side effects (records written, events published), audit logging.
```

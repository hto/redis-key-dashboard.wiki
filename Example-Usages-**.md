## Example RedisDb Keylist

```
user:1 
user:2 
user:3 
config:user 
config:product 
list:product
```

-----------------------

### Example 1
- Scan Patern: *
- Group the keys: No
- Key Delimiters: empty
- Memory Analysis: No

|Key|Count                        |Size  |
|---|-----------------------------|------|
|user:1|1|-|
|user:2|1|-|
|user:3|1|-|
|config:user|1|-|
|config:product |1|-|
|list:product|1|-|

-----------------------

### Example 2
- Scan Patern: user*
- Group the keys: No
- Key Delimiters: empty
- Memory Analysis: No

|Key|Count                        |Size  |
|---|-----------------------------|------|
|user:1|1|-|
|user:2|1|-|
|user:3|1|-|

-----------------------

### Example 3
- Scan Patern: *
- Group the keys: No
- Key Delimiters: empty
- Memory Analysis: Yes

|Key|Count                        |Size  |
|---|-----------------------------|------|
|user:1|1|0.01MB|
|user:2|1|0.01MB|
|user:3|1|0.01MB|
|config:user|1|0.88MB|
|config:product|1|0.35MB|
|list:product|1|0.21MB|

-----------------------

### Example 4
- Scan Patern: *
- Group the keys: Yes
- Key Delimiters: ':,'
- Memory Analysis: No

|Key|Count                        |Size  |
|---|-----------------------------|------|
|user:*|3|-|
|config:*|2|-|
|list:product|1|-|

-----------------------

### Example 5
- Scan Patern: *
- Group the keys: Yes
- Key Delimiters: ':,'
- Memory Analysis: Yes

|Key|Count                        |Size  |
|---|-----------------------------|------|
|user:*|3|0.03MB|
|config:*|2|1.23MB|
|list:product|1|0.21MB|
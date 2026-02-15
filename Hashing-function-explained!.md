Integrity Verification 

For each acquired file:

* SHA256 hash generated immediately post-download
* SHA256 hash generated after relocation to final storage path
* Hash values compared for consistency

### Status Classifications

| Status        | Meaning                    |
| ------------- | -------------------------- |
| VERIFIED      | Hash values match          |
| HASH_MISMATCH | Hash values differ         |
| FAILED        | Acquisition error occurred |

SHA256 was selected due to its widespread forensic acceptance and collision resistance.
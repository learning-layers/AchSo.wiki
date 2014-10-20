SQLite DB
---------

> Just a cache that is populated entirely from remote stores and locally from
> video files and their XML metadata files.

### SemanticVideo

- **`uuid`, string (lowercase, dash-grouped)**
  - now used for both local and remote IDs
  - set when video is created, never changes

- **`title`, string**

- **`created_at`, datetime**

- **`genre`, string**
  - supports any value but the app restricts the value currently

- **`creator`, string**
  - probably `null` to denote the local user that is not logged in and an SSS URI otherwise

- **`video_uri`, string**
  - can either be remote or a local `file://` URI

- **`metadata_uri`, string**
  - can either be remote or a local `file://` URI

- **`thumbnail_uri`, string**
  - can either be remote or a local `file://` URI

XML metadata file
-----------------

> Contains video metadata and annotation data for a video in a single MPEG‑7
> compliant XML file.
>
> [Current proposal in GitHub Gists.](https://gist.github.com/lnikkila/23892619cad10d543f49)

### SemanticVideo

- **UUID**
- **title**
- **genre**
- **creation time**
- **exportation time**
- **creator**
- **exporter**
- **location**
  - latitude
  - longitude
  - accuracy

### Annotation

- **time point**
- **duration (?)**
- **XY coordinates**
- **text**
- **creator**
- **creation time**

### Miscellaneous

- **File format version**
  - positive integer, starting from 1

- **Exporter tool info**
  - name, platform, version...
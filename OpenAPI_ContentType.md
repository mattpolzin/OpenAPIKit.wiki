# OpenAPI.ContentType

``` swift
public enum ContentType: Codable, Equatable, Hashable 
```

## Inheritance

`Codable`, `Equatable`, `Hashable`, `RawRepresentable`

## Initializers

### `init?(rawValue:)`

``` swift
public init?(rawValue: String) 
```

## Enumeration Cases

### `bmp`

Bitmap image

``` swift
case bmp
```

### `css`

``` swift
case css
```

### `csv`

``` swift
case csv
```

### `form`

URL-encoded form data. See also:​ `multipartForm`.

``` swift
case form
```

### `html`

``` swift
case html
```

### `javascript`

``` swift
case javascript
```

### `jpg`

JPEG image

``` swift
case jpg
```

### `json`

``` swift
case json
```

### `jsonapi`

JSON:​API Document

``` swift
case jsonapi
```

### `mov`

Quicktime video

``` swift
case mov
```

### `mp3`

MP3 audio

``` swift
case mp3
```

### `mp4`

MP4 video

``` swift
case mp4
```

### `mpg`

MPEG video

``` swift
case mpg
```

### `multipartForm`

Multipart form data. See also:​ `form`.

``` swift
case multipartForm
```

### `pdf`

``` swift
case pdf
```

### `rar`

RAR archive

``` swift
case rar
```

### `rtf`

``` swift
case rtf
```

### `tar`

Tape Archive (TAR)

``` swift
case tar
```

### `tif`

TIF image

``` swift
case tif
```

### `txt`

Plaintext

``` swift
case txt
```

### `xml`

``` swift
case xml
```

### `yaml`

``` swift
case yaml
```

### `zip`

ZIP archive

``` swift
case zip
```

### `other`

``` swift
case other(String)
```

### `anyApplication`

``` swift
case anyApplication
```

### `anyAudio`

``` swift
case anyAudio
```

### `anyImage`

``` swift
case anyImage
```

### `anyText`

``` swift
case anyText
```

### `anyVideo`

``` swift
case anyVideo
```

### `any`

``` swift
case any
```

## Properties

### `rawValue`

``` swift
public var rawValue: String 
```

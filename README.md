# utf8_encoder

A Nili package that writes one Unicode code point as UTF-8 into a four-byte buffer.

```nili
import utf8_encoder.utf8_encoder;

func main() {
    mut bytes: [u8; 4] = [0; 4];
    count = utf8_encoder.utf8_encoder(0x20AC, &mut bytes);
    assert(count == 3);
    assert(bytes == [0xE2, 0x82, 0xAC, 0]);
}
```

Pass a valid Unicode scalar value (`0` through `0x10FFFF`, excluding `0xD800` through `0xDFFF`). The return value is the number of bytes written; bytes beyond that count are unchanged.

Run `nili test` to check the package. To make a release, push this project to a public GitHub repository and tag the version in `nili.toml` (currently `0.1.0`). Consumers can then add the repository URL with `nili add https://github.com/OWNER/utf8_encoder@v0.1.0`.

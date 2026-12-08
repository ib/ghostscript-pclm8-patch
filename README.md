### Purpose

This patch fixes Ghostscript's PCLm8 driver so that it generates valid PCLm files that can be viewed and printed.


#### To make PDF viewers display the file's contents (the printer may still not recognize the file):

```while(streamsize > 0 && code >= 0) {```

```while(stream_pos > 0 && code >= 0) {```

#### To make the printer recognize the file and start feeding paper (printing may still fail):

```/MediaBox [0 0 %d %d]```

```/Image%d```

#### To make the printer actually print the file's contents:

```/Type /XObject\n```

#### Minor fixes:

```0000000000 65535 f ```

```<</Length 13>>```

---
title: "Shortcodes In Action"
date: "2021-02-14"
categories:
- Hugo
- Shortcodes
---

The theme's short codes in action. See my shortcode repository at
https://github.com/parsiya/Hugo-Shortcodes for more.

<!--more-->

# Table of Content
Use the short code to put it anywhere in the page like this:

```
{{ < toc > }}
```

If you are using Goldmark, you need to change the start and end level headings
in the config file. The defaults are level 2 and 3 respectively.

``` toml
[markup]
  [markup.tableOfContents]
    endLevel = 8
    startLevel = 1
```

Please see more at
[https://gohugo.io/getting-started/configuration-markup/#table-of-contents][toc-config].

[toc-config]: https://gohugo.io/getting-started/configuration-markup/#table-of-contents

The table of contents for this page:

{{< toc >}}

# Codecaption

**Python**

{{< codecaption title="Python code highlight" lang="python" >}}
from base64 import b64encode
from binascii import unhexlify

print b64encode(unhexlify("0a0b0c0d"))
CgsMDQ==
{{< /codecaption >}}

Using a codefence (` ``` `):

```python
from base64 import b64encode
from binascii import unhexlify

print b64encode(unhexlify("0a0b0c0d"))
CgsMDQ==
```

Using the Hugo internal `highlight` shortcode:

{{< highlight python >}}
from base64 import b64encode
from binascii import unhexlify

print b64encode(unhexlify("0a0b0c0d"))
CgsMDQ==
{{</highlight >}}

Using an indented code block (no highlighting):

	from base64 import b64encode
	from binascii import unhexlify

	print b64encode(unhexlify("0a0b0c0d"))
	CgsMDQ==

The same example is available in a
[GitHub Gist](https://gist.github.com/parsiya/3c18b044bda63d34bdb83eddb66bee4c).

**Go**

{{< codecaption title="Go highlight" lang="go" >}}
package main

import (
	"fmt"
)

func main() {
	fmt.Println("Hello World")
}
{{< /codecaption >}}

**Powershell**

{{< codecaption title="Hello" lang="posh" >}}
# notepad does not have an entry
$ Test-Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\notepad.exe"
False
# chrome does
$ Test-Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\chrome.exe"
True
{{< /codecaption >}}

# imgcap
Use optional `width` and `height` values in pixels. The image still scales
proportionally to fit the page. With only `width`, the image uses that width
unless it needs to shrink to fit. With only `height`, the image shrinks
proportionally to that height but is never enlarged past its original size.

{{< imgcap title="The national parks preserve wild life" src="01.jpg" width="303" height="384" >}}

Image is named `The national parks preserve wild life`. Acquired from the
Library of Congress' "Free to Use and Reuse: Work Projects Administration (WPA)
Posters" collection at https://www.loc.gov/item/98518597/.

Use the optional `caption` parameter for a Markdown caption. `title` is still
used for the image's tooltip and alt text. Without `caption`, `title` is the
plain-text caption. Wrap the caption in backticks and end a line with `\` to
add a line break.

{{< imgcap title="The national parks preserve wild life" src="01.jpg" height="200"
    caption=`Acquired from the [Library of Congress](https://www.loc.gov/item/98518597/)\
**WPA Posters** collection` >}}

The same image using the markdown image tag.

![](01.jpg)

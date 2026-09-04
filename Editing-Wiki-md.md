# Editing the Wiki - Markdown

> [!tip]
> Github's markdown interpreter is able to parse most HTML tags.

## Formatting

### Alerts

Alerts, also sometimes known as callouts or admonitions, are a Markdown extension based on the blockquote syntax that you can use to emphasize critical information. On GitHub, they are displayed with distinctive colors and icons to indicate the significance of the content.

> [!tip] 
> Use this to highlight helpful advice for doing things better or more easily.

> [!note]
> Use this to highlight useful information that users should know, even when skimming content.

> [!important]
> Use this to highlight key information users need to know to achieve their goal.

> [!warning]
> Use this for anything that requires immediate user attention to avoid problems.

> [!caution]
> Use this to highlight potential risk and negative outcome.

## Adding images

Use Markdown `![alt](path-to-image)`. For example, `![alt](m4_sopmod_ii_jr.png)` yields:
![alt](m4_sopmod_ii_jr.png)

Markdown does not support image resize, inline HTML tags can be used instead instead `<img src="path-to-image">` and apply 'width' and/or 'height' attribute. For example, `<img src="m4_sopmod_ii_jr.png" width="400">` yields:

<img src="m4_sopmod_ii_jr.png" width="600">

> [!note]
> Name Files Clearly and Consistently; Use filenames that describe what the image shows, not when it was uploaded.
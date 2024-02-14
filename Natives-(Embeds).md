#### <a name="DC_NewEmbedBuilder">DC_NewEmbedBuilder`(title[], text[])`</a>
>* **Parameters:**
>    * `title[]`: The title of the embed to display.
>    * `text[]`: The containing text of the embed to display.
>* **Returns:**
>    * The script-side ID of the created embed.

***

#### <a name="DC_SetEmbedAuthor">DC_SetEmbedAuthor`(embedid, author[], url[] = '\0')`</a>
>* **Parameters:**
>    * `embedid`: The id of the embed to update.
>    * `author[]`: The name of the author.
>    * `url[]`: The leading URL for the author text.
>* **Returns:**
>    * 1 one succeeded.

***

#### <a name="DC_SetEmbedFooter">DC_SetEmbedFooter`(embedid, footer_text[], icon_url[] = '\0')`</a>
>* **Parameters:**
>    * `embedid`: The id of the embed to update.
>    * `foother[]`: The text for the footer.
>    * `icon-url[]`: The URL for the icon.
>* **Returns:**
>    * 1 one succeeded.

***

#### <a name="DC_SetEmbedImage">DC_SetEmbedImage`(embedid, img_url[] = '\0')`</a>
>* **Parameters:**
>    * `embedid`: The id of the embed to update.
>    * `img_url[]`: The URL leading to the image.
>* **Returns:**
>    * 1 one succeeded.

***

#### <a name="DC_SetEmbedUrl">DC_SetEmbedUrl`(embedid, url[])`</a>
>* **Parameters:**
>    * `embedid`: The id of the embed to update.
>    * `url[]`: The URL for the icon.
>* **Returns:**
>    * 1 one succeeded.

***

#### <a name="DC_SetEmbedColor">DC_SetEmbedColor`(embedid, DISCORD_COLORS:color)`</a>
>* **Parameters:**
>    * `embedid`: The id of the embed to update.
>    * `DISCORD_COLOR:color`: The (discord type) color for the display.
>* **Returns:**
>    * 1 one succeeded.

***

#### <a name="DC_AddEmbedText">DC_AddEmbedText`(embedid, title[], text[], bool:inline = false)`</a>
>* **Parameters:**
>    * `embedid`: The id of the embed to update.
>    * `title[]`: The title of the new text segment.
>    * `text[]`: The text of the new text segment.
>    * `bool:inline`: Inline block usage true of false
>* **Returns:**
>    * 1 one succeeded.

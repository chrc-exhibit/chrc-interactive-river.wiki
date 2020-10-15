Locations are the main data element in the Interactive River digital experience. 

Each Location will show on the map as a marker which, when clicked, will open a sidebar to display the full content of the Location. Along with information about the site and its history, a Location may be accompanied by multimedia attachments such as image and artifact galleries, audio recordings, and videos. Each Location may also include links to other related Locations.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/full-screen-location-min.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/full-screen-location-min.jpg?raw=true" width="658" /></a>
<br>
<em>Screenshot of the CHRC River Client, with a location selected.</em>
</p>

<br>

<h2>Table of Contents</h2>

- [Title](#title)
- [Formatted Title](#formatted-title)
- [Subtitle](#subtitle)
- [Category](#category)
- [Borden Number](#borden-number)
- [Content](#content)
- [Location](#location)
- [Active Dates](#active-dates)
	- [Show dates](#show-dates)
	- [Preset Period(s)](#preset-periods)
	- [Custom Date Range](#custom-date-range)
	- [Custom Range Display](#custom-range-display)
- [Featured Image](#featured-image)
- [Gallery](#gallery)
- [Artifacts](#artifacts)
- [Audio](#audio)
- [Video](#video)
- [Related Points](#related-points)

<br>

### Title

| Input Type | Required |
| ---------- | -------- |
| [plain text](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes-Guide#plain-text) | yes      |

`Title` is a required field, along with `Location` & `Category`.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/title.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/title.jpg?raw=true" width="677" /></a>
<br>
<em>Location title input and output.</em>
</p>

<br>

### Formatted Title

| Sub-field   | Input Type | Required |
| ----------- | ---------- | -------- |
| `On/Off`    | [toggle](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes#toggle) | no       |
| `HTML text` | [plain text](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes-Guide#plain-text) | no       |

Along with the `Title`, there is an optional `Formatted Title` for advanced users. This field allows you to directly enter the exact HTML for the title in the sidebar.

- If either the toggle is "Off" or the HTML text field is empty, the unformatted plain text `Title` will be used instead.
- `Formatted Title` is only used in the header of the sidebar, any other occurrences of the location's title will use the unformatted plain text `Title`.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/title_formatted.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/title_formatted.jpg?raw=true" width="763" /></a>
<br>
<em>An example of using a non-breaking space (`&nbsp;`) to prevent an awkward line break.</em>
</p>

<br>

### Subtitle

| Input Type | Required |
| ---------- | -------- |
| [plain text](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes-Guide#plain-text) | no       |

An optional subtitle.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/subtitle.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/subtitle.jpg?raw=true" width="677" /></a>
<br>
<em>The location Subtitle actually appears above the title.</em>
</p>

<br>

### Category

| Input Type   | Required |
| ------------ | -------- |
| linked entry | yes      |

Pick from one of the five available categories.

As well as determining the location's icon on the map, the selected category's title is displayed above the location title.

`Category` is a required field, along with `Title` & `Location`.

> **NOTE**: When a category has been selected, clicking the link icon next to the category's title will open the page to edit the selected category. To switch categories, click the "Link item" button below the category's title (see image below).

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/category.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/category.jpg?raw=true" width="677" /></a>
<br>
<em>Location category shows in the sidebar and determines the location's map icon.</em>
</p>

<br>

### Borden Number

| Input Type | Required |
| ---------- | -------- |
| [plain text](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes-Guide#plain-text) | no       |

For archaeological sites, enter the site's Borden Number.

> **NOTE:** This data is not actually displayed anywhere in the client app, but does allow editors to search for locations by Borden Number.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/borden.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/borden.jpg?raw=true" width="600"/></a>
<br>
<em>The Borden Number is only for use in the CMS.</em>
</p>

<br>

### Content

| Input Type | Required |
| ---------- | -------- |
| [rich text](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes#rich-text) | no       |

Body content for the location sidebar.

> **NOTE**: Some older entries may appear to have a larger font-size for the first paragraph when viewing in the rich-text editor. This is left-over from an earlier design and can be ignored.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/content.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/content.jpg?raw=true" width="960" /></a>
<br>
<em>Body content as seen in the editor (left) and the sidebar (right).</em>
</p>

<br>

Many of the locations have a specially formatted blockquote. To use this quote format:

1. Write out both the quote and source in separate paragraphs.
2. Apply blockquote formatting by selecting both quote and source, then opening the editor's "Formats" dropdown menu and selecting "Blockquote"
3. If the quote is attributed, select the attribution and this time select "Blockquote Citation" from the "Formats" dropdown menu.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/rich-blockquote.gif?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/rich-blockquote.gif?raw=true" width="480" alt="Demonstration of how to style a blockquote"/></a>
<br>
<em>Using the rich text field to create a styled blockquote.</em>
</p>

<br>

### Location

| Input Type | Required |
| ---------- | -------- |
| location   | yes      |

The `Location` is a required field, along with `Title` & `Category`. Enter a street address or city name, latitude & longitude coordinates, or drag the marker to the desired location.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/map-drag-drop.gif?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/map-drag-drop.gif?raw=true" width="640" alt="Demonstration of how to manually reposition the location marker."/></a>
<br>
<em>Manually repositioning the location marker.</em>
</p>

> **NOTE**: Editors manually typing in coordinates will run into problems with an over-aggressive autocomplete for coordinates. It is highly recommended to copy-and-paste in properly formatted coordinates

<br>

### Active Dates

A location's date period/range will show in the sidebar as well as highlight a section of the timeline.

There are a number of fields associated with setting & configuring the dates for a given location:

- [`Show dates`](#show-dates)
- [`Preset Period(s)`](#preset-periods)
- [`Custom Date Range`](#custom-date-range)
- [`Custom Range Display`](#custom-range-display)

#### Show dates

| Input Type | Required |
| ---------- | -------- |
| [toggle](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes#toggle) | no       |

Whether to show the location date in the sidebar & timeline of the client app.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/date_toggle.png?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/date_toggle.png?raw=true" width="447" /></a>
<br>
<em>The Show Dates toggle also controls whether the other date fields are shown in the editor.</em>
</p>

<br>

#### Preset Period(s)

| Input Type   | Required |
| ------------ | -------- |
| linked entry | no       |

Pick from one of the six combinations of the preset date periods.

If one of the date periods is selected, any custom date display data will be ignored.

> **NOTE**: When a date period has been selected, clicking the link icon next to the period's title will open the page to edit the selected period. To switch periods, click the "Link item" button below the period's title (see image below).  

> **NOTE**: Only users with **ADMIN** privileges can save changes to the Date Period entries.

See also: [`Custom Date Range`](#custom-date-range), [`Custom Range Display`](#custom-range-display)

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/preset-periods.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/preset-periods.jpg?raw=true" width="960" /></a>
<br>
<em>The Preset Periods add special information in the sidebar, and are specially marked in the timeline.</em>
</p>

<br>

#### Custom Date Range

| Sub-field    | Input Type | Required |
| ------------ | ---------- | -------- |
| `Start Year` | number     | no       |
| `End Year`   | number     | no       |

Set a custom date range for this entry.

* The `Start Year` and `End Year` fields will dictate the highlighted section of the timeline, and will be displayed in the sidebar (unless the `Custom Range Display` is set).
* Use negative numbers for years BCE (before year 0). Must be between -10000 and 2020. If either field is left blank, it will default to 0. For a single year, enter that same year as both start and end years.
* If `Preset Period(s)` is set, this data will be ignored.

See also: [`Custom Range Display`](#custom-range-display), [`Preset Period(s)`](#preset-periods)

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/custom-range.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/custom-range.jpg?raw=true" width="960" /></a>
<br>
<em>Custom Date Range as displayed in the sidebar and timeline.</em>
</p>

<br>

#### Custom Range Display

| Input Type | Required |
| ---------- | -------- |
| [plain text](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes-Guide#plain-text) | no       |

Set custom date text in the sidebar for this entry.

* Overrides the auto-generated text from `Custom Date Range`.
* If `Preset Period(s)` is set, this data will be ignored.

See also: [`Custom Date Range`](#custom-date-range), [`Preset Period(s)`](#preset-periods)

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/custom-range-display.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/custom-range-display.jpg?raw=true" width="960" /></a>
<br>
<em>Custom Range Display</em>
</p>

<br>

### Featured Image

| Input Type  | Required |
| ----------- | -------- |
| [image asset](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes#asset) | no       |

Set a featured header image for the sidebar. 

* Images should be 425x295 pixel JPEGs or PNGs.
* Images larger than 425x295 and/or with a different aspect ratio will be resized and cropped to fit.
* A decorative cutout is applied to the bottom edge of the image, so make sure there is no crucial information in the bottom corners of the image.

> **NOTE**: If the image requires cropping, a [focal point can be configured on any image asset](./Fieldtypes-Guide/#setting-a-focal-point) through the asset manager.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/featured-image.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/featured-image.jpg?raw=true" width="959" /></a>
<br>
<em>Featured Image</em>
</p>

<br>

### Gallery

| Input Type | Required |
| ---------- | -------- |
| [repeater](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes#repeater)   | no       |

The `Gallery` is a repeater field, allowing the selection and configuration of multiple gallery items. Items are visible as a preview slideshow of thumbnails in the sidebar which - when clicked - opens a fullscreen image gallery view, allowing users to navigate through the full gallery.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/gallery.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/gallery.jpg?raw=true" width="874" /></a>
<br>
<em>Gallery & thumbnail preview.</em>
</p>

Each `Gallery` item has the following fields:

| Sub-field       | Input Type  | Required |
| --------------- | ----------- | -------- |
| `Image File`    | [image asset](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes#asset) | yes      |
| `Title/Caption` | [plain text](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes-Guide#plain-text) | no       |
| `Attribution`   | [plain text](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes-Guide#plain-text) | no       |

`Image File` is the full-size image for the gallery item. 

* Most images should ideally be between 1280x720 and 1920x1080 pixels. 
* The gallery view allows for zooming and panning very large images (eg. 1920x1080 pixels and larger), but be mindful that larger image files will take longer to download and load when using the client app. 
* A 425x200 pixel thumbnail will be automatically generated for the sidebar.

> **NOTE**: For the generated thumbnail, a [focal point can be configured on any image asset](./Fieldtypes-Guide/#setting-a-focal-point) through the asset manager.

`Title/Caption` and `Attribution` are simple text fields, and are only visible in the gallery view.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/gallery-fields.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/gallery-fields.jpg?raw=true" width="1020" /></a>
<br>
<em>Gallery items as they show in the sidebar and gallery view.</em>
</p>

<br>

### Artifacts

| Input Type | Required |
| ---------- | -------- |
| [repeater](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes#repeater)   | no       |

`Artifacts` is a repeater field for a gallery of artifacts, allowing the selection and configuration of multiple artifact gallery items. Items are visible as a preview slideshow of thumbnails in the sidebar which - when clicked - opens a fullscreen image gallery view, allowing users to navigate through the full gallery.

Each `Artifacts` item has the following fields:

| Sub-field     | Input Type  | Required |
| ------------- | ----------- | -------- |
| `Image`       | [image asset](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes#asset) | yes      |
| `Title`       | [plain text](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes-Guide#plain-text) | no       |
| `Description` | [plain text](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes-Guide#plain-text) | no       |

`Image` is the full-size image for the gallery item. 

Much like the `Gallery`:

* Most images should ideally be between 1280x720 and 1920x1080 pixels. 
* The gallery view allows for zooming and panning very large images (eg. 1920x1080 pixels and larger), but be mindful that larger image files will take longer to download and load when using the client app. 
* A 425x200 pixel thumbnail will be automatically generated for the sidebar.

> **NOTE**: For the generated thumbnail, a [focal point can be configured on any image asset](./Fieldtypes-Guide/#setting-a-focal-point) through the asset manager.

Unlike the `Gallery`:

* The `Artifacts` gallery view has a white background instead of black, and artifact images are expected to have either white or transparent backgrounds.

`Title` and `Description` are simple text fields, and are only visible in the gallery view.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/artifacts-fields.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/artifacts-fields.jpg?raw=true" width="1020" /></a>
<br>
<em>Artifact items as they show in the sidebar and artifact gallery view.</em>
</p>

<br>

### Audio

| Input Type | Required |
| ---------- | -------- |
| [repeater](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes#repeater)   | no       |

`Audio` is a repeater field for attaching audio recordings to a location. Unlike `Gallery` and `Artifacts`, `Audio` items are not aggregated in the sidebar; instead each item shows its title, attribution, and thumbnail in the sidebar. When clicked, an audio player will open at the top of the sidebar and begin playing the audio file.

Each `Audio` item has the following fields:

| Sub-field     | Input Type  | Required |
| ------------- | ----------- | -------- |
| `Audio File`  | [audio asset](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes#asset) | yes      |
| `Thumbnail`   | [image asset](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes#asset) | yes      |
| `Title`       | [plain text](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes-Guide#plain-text) | no       |
| `Attribution` | [plain text](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes-Guide#plain-text) | no       |

`Audio File` is the actual audio file of the item. MP3 is the preferred format for balancing quality and file size. Audio items that do not have an audio file will be ignored.

`Thumbnail` is a 425x200 pixel image that shows in the sidebar. If the image chosen has different dimensions, it will be cropped and scaled to fit.

> **NOTE**: For the generated thumbnail, a [focal point can be configured on any image asset](./Fieldtypes-Guide/#setting-a-focal-point) through the asset manager.

`Title` shows in the sidebar as well as the audio player. If `Title` is omitted, the filename of the `Audio File` will be used instead.

`Attribution` is only displayed in the sidebar view.

<br>

### Video

| Input Type | Required |
| ---------- | -------- |
| [repeater](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes#repeater)   | no       |

`Video` is a repeater field for attaching video recordings to a location. Like `Audio`, `Video` items are not aggregated in the sidebar; instead each item shows its title, attribution, and thumbnail in the sidebar. When clicked, a fullscreen video player will begin playing the video file.

Each `Video` item has the following fields:

| Sub-field     | Input Type  | Required |
| ------------- | ----------- | -------- |
| `Video File`  | [video asset](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes#asset) | yes      |
| `Thumbnail`   | [image asset](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes#asset) | yes      |
| `Title`       | [plain text](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes-Guide#plain-text) | no       |
| `Attribution` | [plain text](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes-Guide#plain-text) | no       |

`Video File` is the actual video file of the item. MP4 is the preferred format for balancing quality and file size, and should aim to be 1280x720 pixels (720p). Video items that do not have an video file will be ignored.

`Thumbnail` is a 425x200 pixel image that shows in the sidebar. If the image chosen has different dimensions, it will be cropped and scaled to fit.

> **NOTE**: For the generated thumbnail, a [focal point can be configured on any image asset](./Fieldtypes-Guide/#setting-a-focal-point) through the asset manager.

`Title` and `Attribution` are only displayed in the sidebar view. If `Title` is omitted, the filename of the `Video File` will be used instead.

<br>

### Related Points

| Input Type | Required |
| ---------- | -------- |
| [repeater](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes#repeater)   | no       |

`Related Points` is a repeater field for related locations. Each related location will show its title and associated category icon, along with an optional (but recommended) description of the relationship between the two locations. When the icon is clicked, the map will recenter on the related location, and that location's marker will start a highlight animation.

Each `Related Points` item has the following fields:

| Sub-field     | Input Type   | Required |
| ------------- | ------------ | -------- |
| `Location`    | linked entry | yes      |
| `Description` | [plain text](https://github.com/chrc-exhibit/chrc-interactive-river/wiki/Fieldtypes-Guide#plain-text) | no       |

`Location` is a link to the related Location in the CMS database.

`Description` will show beneath the Location's title in the sidebar.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/related.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/related.jpg?raw=true" width="1008" /></a>
<br>
<em>Related Points.</em>
</p>

<br>

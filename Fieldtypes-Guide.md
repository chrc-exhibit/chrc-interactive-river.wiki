The Interactive River CMS uses several different fieldtypes to help gather and format data for the client application.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/field-anatomy.jpg?raw=true" target="_blank"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/field-anatomy.jpg" width="924"></a>
<br>
<em>Basic anatomy of a field.</em>
</p>

<h2>Table of Contents</h2>

- [Plain text](#plain-text)
- [Number](#number)
- [Toggle](#toggle)
- [Rich text](#rich-text)
- [Location](#location)
- [Asset](#asset)
	- [Setting a focal point](#setting-a-focal-point)
- [Repeater](#repeater)

<br>

## Plain text

Plain text fields are used for simple text data and come in two different variants: single- and multi-line.

The single-line text field can be used to auto generate a "sluggified" version of the contents for use in URLs.

For larger values, the multi-line text field can be resized by clicking and dragging on the resize handle.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/plain-text.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/plain-text.jpg" width="460"></a>
<br>
<em>A single-line plain text field.</em>
</p>

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/plain-text-multi.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/plain-text-multi.jpg" width="460"></a>
<br>
<em>A multi-line plain text field</em>
</p>

<br>

## Number

> TODO

<br>

## Toggle

Toggle fields are used for boolean (true/false) data. 

By default, the field has either an "On" or "Off" label next to the switch, but can be configured to show a custom text label instead.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/toggle.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/toggle.jpg" width="672" alt="Examples of the toggle field in its <code>Off</code> and <code>On</code> states, as well with a custom label."></a>
<br>
<em>Left: off/<code>false</code> state. Center: on/<code>true</code> state. Right: custom label example</em>
</p>

<br>

## Rich text

The rich text field allows you to easily create styled and properly formatted HTML content, with an experience similar to a word-processor.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/rich-blockquote.gif?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/rich-blockquote.gif" width="480" alt="Demonstration of how to style a blockquote"/></a>
<br>
<em>Using the rich text field to create a styled blockquote.</em>
</p>

<br>

## Location

> TODO

<br>

## Asset

The Asset field allows you to add an upload assets (image, audio, video, or document) to an entry using the CMS's asset manager.

The asset manager is quite powerful, featuring folders for organizing assets, search, filtering, and list- and thumbnail-views.

> **NOTE:** Most of the asset fields used in the Interactive River CMS are pre-filtered to a certain kind of asset, either images, audio, or video.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/asset-field.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/asset-field.jpg" width="929"/></a>
<br>
<em>Left: an empty asset field. Right: the asset field with an image selected.</em>
</p>

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/asset-picker.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/asset-picker.jpg" width="960"/></a>
<br>
<em>The asset manager.</em>
</p>

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/asset-select.gif?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/asset-select.gif" width="640"/></a>
<br>
<em>The asset selection process [gif].</em>
</p>

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/asset-select.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/asset-select.jpg" width="640"/></a>
<br>
<em>The asset selection process [jpg].</em>
</p>

### Setting a focal point

Depending on where an image asset is used, it may be automatically cropped and/or resized to fit specific dimensions. 

By default, the image will be cropped around its center, but in the event that this results in an awkward crop, a new focal point can be defined by following these steps:

1. Open the asset editing view by either clicking on the pencil icon of a selected image asset, or the three-bar menu icon of an image asset in the asset manager.
2. Click anywhere on the image preview to set the focal point.
3. Click "Save" to save your changes.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/focal-point.gif?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/focal-point.gif" width="480" alt="Setting a focal point in the Asset Manager (gif)"/></a>
<br>
<em>Setting a focal point on a selected image asset.</em>
</p>

<br>

## Repeater

Repeater fields provide a neat solution for repeating content – think slides, team members, etc. This fieldtype acts as a parent to a set of sub fields which can be repeated again and again.

Each item can have several sub-fields, and items can be reordered if necessary.

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/repeater-new.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/repeater-new.jpg" width="932"/></a>
<br>
<em>Left: an empty repeater field. Right: the layout of a repeater field item, showing sub-fields & item controls.</em>
</p>

<br>
<p align="center">
<a href="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/repeater-reorder.jpg?raw=true"><img src="/chrc-exhibit/chrc-interactive-river/blob/main/wiki-assets/repeater-reorder.jpg" width="930"/></a>
<br>
<em>Left: a repeater field with 2 items, both collapsed. Right: the repeater field in "reorder" mode.</em>
</p>



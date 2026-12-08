# The components of this copy

Made by `_make-standalone.sh` of js-components from the sources in `_sources.txt`: do not edit it, run the script
again. For each component: its params (a param left out takes its default), the functions of the object it
returns, its style packages (`styleName`) and the functions of the component that its header names. The
examples and the details are in the header of its source (`comp/<name>.js` of js-components).

## Tooltip

`comp/tooltip.js` v26.12

Params:

- `target: null`
- `hintText: ""`
- `hintPosition: "top"`: "top", "left", "bottom", "right"
- `lbl_fontSize: 12`
- `lbl_spaceX: 8`
- `lbl_spaceY: 3`
- `lbl_color: "rgba(255, 255, 255, 0.90)"`
- `lbl_textColor: "rgba(0, 0, 0, 0.85)"`
- `lbl_round: 3`
- `lbl_border: 1`
- `lbl_borderColor: "rgba(0, 0, 0, 0.9)"`
- `lbl_arrow: 0`: px: the side of the arrow (0: no arrow)
- `content: null`: function (bubble): its own objects in the bubble, in place of hintText
- `trigger: "hover"`: "hover": it follows the mouse; "click": a popover (it stays, its content can be clicked)
- `look: null`: Tooltip.BUBBLE_LOOK keys over the lbl_ ones (Ex: { shadow, padding: [16, 14], contentGap })
- `styleName: ""`: a look of Tooltip.looks under look ("minimal", "minimalDark"). "": the lbl_ params
- `scale: null`: every size of the bubble multiplied (Ex: 1.5); null: basic.uiScale when the bubble opens
- `visible: 0`

Functions: `setHintText(text)`, `hideHint()`, `setLbl_color(color)`

Of the component: `Tooltip.show(target, text, look, side = "top", content = null)`, `Tooltip.openPopover(target, content, look, side = "bottom", text = "", options = {})`, `Tooltip.closePopover()`

## SmartButton

`comp/smart-button.js` v26.12

Params:

- `key: "0"`
- `styleName: "ozden"`: the template (SmartButton.styles): "ozden" (the default) ... "ozden4", "pill", "outlined", "ozdenDark" ... "ozden4Dark", "minimal", "minimalDark", "minimalDanger", "minimalDangerDark"
- `tone: ""`: a color of the kit (SmartButton.tones): "white", "cyan", "orange", "yellow", "green", "blue", "cyanDark"..., "ink" / "inkDark" (minimal). "": the gray of the template. setTone()
- `width: "auto"`: an icon button (labelText: "") is a square
- `height: 44`: "auto": as high as its padding and content (an icon on top of a text is "auto")
- `labelText: "Button"`: "": an icon button
- `allowHtml: 0`: 1: labelText is HTML (only for your own texts)
- `iconFile: ""`: "": no icon (Ex: "../comp/smart-button/alert-black.png")
- `iconPosition: "left"`: "left", "top"
- `enabled: 1`: 0: gray, can not be pressed (set later with setEnabled)
- `ariaLabel: ""`: "": labelText is read. An icon button needs it (Ex: "Delete")
- `waiting: 0`: 1: it waits (set later with setWaiting)
- `waitingType: "clock"`: "clock" (the default wait) or "dots"
- `animated: 1`: 1: pressed it gets smaller and darker (style.press). setAnimated()
- `ripple: 0`: 1: a wave from the pressed point (it works with animated: 0 too). setRipple()
- `ask: ""`: "Click again to delete.": two clicks (the first one asks with an orange button and this text in a bubble). setAsk()
- `onBeforeClick: null`: function (self): false stops the press, with no ask either
- `onClick: function (self)`: Not called while waiting
- `onWaitingEnd: function (self)`: The wait ended (setWaiting(0))
- `style: { layout, icon, label, box, hover, ask, focus, disabled, press, ripple, waiting }`: ozden (the default template)

Functions: `setLabelText(text)`, `setIcon(file)`, `setAnimated(value)`, `setRipple(value)`, `setEnabled(value)`, `cancelAsk()`, `setAsk(text)`, `press()`, `setStyle(style)`, `setTone(toneName)`, `setWaiting(value, delay = 0)`

Style packages: `ozden`, `ozden2`, `ozden3`, `ozden4`, `pill`, `outlined`, `ozdenDark`, `ozden2Dark`, `ozden3Dark`, `ozden4Dark`, `minimal`, `minimalDark`, `minimalDanger`, `minimalDangerDark`

Of the component: `SmartButton.createClockSvg(clockStyle)`

## TapEffect

`comp/tap-effect.js` v26.12

Params:

- `x: 0`: px: the middle of the circle (the place of the tap)
- `y: 0`
- `size: 80`: px: the width of the circle
- `color: "#000000"`
- `opacity: 0.05`: at the start; it fades to 0
- `duration: 0.2`: s: the fade
- `zIndex: 100001`: WHY: over everything: Tooltip (100000), Notice (50000), Dialog (4000 and up)

Of the component: `TapEffect.start(options = {})`, `TapEffect.stop()`, `TapEffect.show(x, y)`

## AppBar

`comp/app-bar.js` v26.11

Params:

- `key: "0"`: Your name for this object: read it in a callback (self.key)
- `left: 0`: The bar stands at the top of its container (a page)
- `top: 0`
- `width: "100%"`
- `height: 105`
- `color: "white"`: The background of the bar
- `titleText: ""`
- `titleAlign: "center"`: "center" or "left" (set later with setTitleAlign)
- `line: 0`: 1: a soft line at the bottom (setLine)
- `showBack: 0`: 1: the back button at the left (setBackVisible)
- `showMenu: 1`: 1: the menu button at the right (setMenuVisible)
- `backIconFile: ""`: "": a back arrow drawn in SVG (Ex: "assets/icons/back.svg")
- `menuIconFile: ""`: "": three dots drawn in SVG
- `iconColor: Black(0.8)`: The color of the drawn icons (a file keeps its own colors)
- `backAriaLabel: "Back"`: What a screen reader says for the buttons
- `menuAriaLabel: "Menu"`
- `onBack: function (self)`
- `onMenu: function (self)`
- `style: { layout, title, button, line }`

Functions: `setTitleText(text)`, `setTitleAlign(align)`, `setLine(value)`, `setBackVisible(value)`, `setMenuVisible(value)`

## PageHeader

`comp/page-header.js` v26.11

Params:

- `key: "0"`: Your name for this object: read it in a callback (self.key)
- `left: 0`: The header stands at the top of its container (a page)
- `top: 0`
- `width: "100%"`
- `height: 105`
- `color: "white"`: The background of the header
- `titleText: ""`
- `backText: "Back"`: The text of the back link (Ex: the name of the page it goes back to)
- `showBack: 1`: 1: the back link over the title (setBackVisible)
- `backColor: "#689BD2"`: The drawn chevron and the text of the back link
- `backIconFile: ""`: "": a chevron drawn in SVG in backColor
- `onBack: function (self)`: The back link is clicked (or pressed with Enter / Space)
- `style: { layout, back, title, line, focus }`

Functions: `setTitleText(text)`, `setBackText(text)`, `setBackVisible(value)`

## SettingsRow

`comp/settings-row.js` v26.11

Params:

- `key: "0"`: Your name for this object: read it in a callback (self.key)
- `width: "100%"`
- `height: 100`
- `color: "white"`: The background of the row
- `titleText: ""`
- `descriptionText: ""`: The small text under the title. "": the title stands in the middle (setDescriptionText)
- `titleColor: Black(0.8)`: Ex: "orangered" for a row that deletes something (setTitleColor)
- `control: null`: function (row): the objects made in it stand at the right (Ex: a Toggle). Its result: row.controlObject
- `arrow: 0`: 1: a chevron at the right (a row that opens a page: give it onClick)
- `onClick: null`: function (self, event): the row can be clicked (role "button", Enter / Space)
- `style: { layout, title, desc, arrow, line, focus, motionTime }`

Functions: `setTitleText(text)`, `setDescriptionText(text)`, `setTitleColor(color)`

Of the component: `SettingsRow.createSection(titleText, params = {})`

## LoadingScreen

`comp/loading-screen.js` v26.12

Params:

- `left: 0`
- `top: 0`
- `width: "100%"`
- `height: "100%"`
- `styleName: "light"`: "light", "dark", "ozden", "ozdenDark", "minimal", "minimalDark" or a name added to LoadingScreen.styles
- `iconFile: ""`: An image file (Ex: the app icon)
- `iconSvg: ""`: Or an SVG text (works with no file, also offline)
- `titleText: ""`
- `allowHtml: 0`: 1: titleText and messageText are HTML, only for your own texts (Ex: "Please wait.<br>It takes a few seconds.")
- `messageText: ""`
- `spinnerType: "clock"`: "clock" (the default wait, the user), "ring", "dots", "none"
- `progress: -1`: 0 - 1: a progress bar is shown. -1: no progress bar
- `opened: 1`: 0: created closed, open() shows it
- `minDuration: 600`: ms. A close() before this time waits. (No short flash on a fast load)
- `fadeDuration: 0.35`: seconds
- `removeOnClose: 0`: 1: The object is removed after it is closed (a splash screen that is used once)
- `onClose: function (self)`: After the fade out
- `style: { box, layout, icon, title, message, spinner, dots, clock, progress }`

Functions: `open()`, `close()`, `setTitleText(text)`, `setMessageText(text)`, `setProgress(value)`

Style packages: `light`, `ozden`, `ozdenDark`, `dark`, `minimal`, `minimalDark`

## Notice

`comp/notice.js` v26.12

Params:

- `left: 0`
- `top: 0`
- `width: "100%"`
- `height: "100%"`
- `messageText: "No message"`
- `descriptionText: ""`: "": no second line
- `type: "info"`: "info", "warning", "error", "note", "success"
- `iconFile: ""`: "": no icon
- `allowHtml: 0`: 1: the texts are HTML (only for your own texts)
- `displayTime: 2000`: ms; 0: it stays until a click or Escape
- `closeOnClick: 1`
- `onClose: function (self)`
- `styleName: "classic"`: "classic" or a name added to Notice.styles
- `style: { cover, message, text, desc, icon, motion }`: Classic style package

Functions: `close()`

Style packages: `classic`

Of the component: `Notice.show(params = {})`, `Notice.close()`

## Badge

`comp/badge.js` v26.11

Params:

- `key: "0"`
- `value: 0`
- `maxValue: 99`
- `showPlus: 1`: 1: over maxValue -> "99+"
- `showZero: 0`: 1: 0 is shown as "0" (0: hidden)
- `dotForOne: 1`: 1: a dot for 1, 0: the number "1"
- `dotSize: 10`
- `badgeStyle: { color, border, borderColor, textColor }`: The dot and the number (Ex: a white ring: border: 3, borderColor: "white")
- `dotStyle: {}`: Only the dot, over badgeStyle: top, right...
- `numberStyle: {}`: Only the number, over badgeStyle: fontSize, bold, padding, round, top, right...
- `styleName: "ozden"`: "ozden", "light", "dark" or a name added to Badge.styles
- `style: {}`: WHY: the look is in the params above; the packages are packages of params (see Badge.styles).

Functions: `setValue(value)`, `getValue()`, `show()`, `hide()`, `getState()`, `isVisible()`, `setState(state)`

Style packages: `ozden`, `light`, `dark`

## BottomBar

`comp/bottom-bar.js` v26.11

Params:

- `selectedIndex: 0`
- `left: 0`
- `width: "100%"`
- `height: 100`
- `items: []`: [{ iconFile: "home.png", selectedIconFile: "homes.png", text: "Home", color: "#5ABB9F" }] (selectedIconFile, color: optional)
- `onItemClick: function (self, item, index)`
- `hoverEffect: true`: For desktop usage
- `labelMode: "inline"`: "inline": the name next to the selected icon, "float": over it for a moment, "none": no names
- `allowHtml: 0`: 1: the names of the items are HTML (only for your own texts)
- `floatLabelTime: 600`: ms: from the moment the name shows over the selected item to its fade out ("float")
- `badge: { showZero, dotForOne, maxValue, dotSize, style,… }`: The params of the Badge of every item (comp/badge.js)
- `style: { container, background, layout, icon, label, selectedBox, floatLabel, focus }`

Functions: `refreshOneTime()`, `setBadge(index, value)`, `selectNone()`, `selectByIndex(index)`, `setLabelMode(mode)`, `refresh()`

## SidePanel

`comp/side-panel.js` v26.12

Params:

- `key: "0"`
- `side: "right"`: "right", "left", "bottom", "top" (Only at create time)
- `container: null`: null: the page. A box: the panel and its backdrop are made in it. (Only at create time)
- `panelSize: 420`: Width of a left/right panel, height of a top/bottom panel.
- `screenMargin: 60`: The panel never comes closer than this to the opposite edge (of the page or the container).
- `duration: 300`: Length of the animation, in milliseconds.
- `fade: 1`: 1: The panel fades in / out with its slide. 0: It only slides. (The backdrop always fades.) (Only at create time)
- `titleText: ""`
- `allowHtml: 0`: 1: titleText is HTML (only for your own texts)
- `showHeader: 1`: 0: No header. (The close button goes with it.)
- `showCloseButton: 1`
- `showBackdrop: 1`
- `closeOnBackdrop: 1`
- `closeOnEscape: 1`
- `exclusive: 1`: 1: Opening this panel closes the other open panel.
- `opened: 0`: 1: Open when it is created. (No animation.)
- `ariaLabel: "Panel"`
- `useScrollBar: 1`: basic/scroll-bar.js on the body (when it is loaded before). 0: no bar (basic.css hides the bar of the browser).
- `onOpen: function (self)`
- `onClose: function (self)`
- `onBeforeClose: function (self)`: Return false to keep the panel open.
- `styleName: "light"`: "light" ("classic": its old name), "modern", "dark", "minimal", "minimalDark" or a name added to SidePanel.styles
- `style: { panel, header, title, closeButton, body, backdrop, scrollBar }`: Light style package (default)

Functions: `open()`, `close()`, `toggle()`, `setTitleText(text)`, `setPanelSize(value)`, `startBody()`, `endBody()`, `getBody()`

Style packages: `light`, `modern`, `dark`, `classic`, `minimal`, `minimalDark`

## SearchInput

`comp/search-input.js` v24.04

Params:

- `left: 0`
- `top: 0`
- `width: 300`
- `height: 50`
- `searchIconFile: "data:image/svg+xml;utf8," + encodeURIComponent…`
- `clearIconFile: "data:image/svg+xml;utf8," + encodeURIComponent…`
- `searchIconSize: 24`
- `searchIconLeft: 16`: px: the search icon from the left side of the box
- `searchIconGap: 8`: px: between the search icon and the text
- `clearIconRight: 16`: px: the clear icon from the right side of the box (more: the right end is for an object of the page)
- `textEndSpace: null`: px between the end of the text and the clear icon. null: 20 - searchIconSize (where it always was)
- `showClearIcon: 1`
- `clearIconMinTextWidth: 0`: px: the clear icon is not shown when the text beside it would be narrower (0: always shown)
- `textFadeWidth: 24`: px: a text longer than the box fades out over this width where it is cut (0: cut sharply)
- `clearOnEscape: 0`: 1: Escape clears the text (as the clear icon); in an empty field it goes on to the page
- `value: ""`: The text in the box: typing changes it. setValue(), getValue()
- `placeholder: "Search"`
- `color: "whitesmoke"`
- `textColor: "rgba(0, 0, 0, 0.8)"`
- `placeholderColor: ""`: "": the color of the browser. On a dark ground give a color like White(0.35).
- `searchIconOpacity: 1`
- `clearIconOpacity: 0.6`: The clear icon while it is shown
- `border: 0`
- `borderColor: "rgba(0, 0, 0, 0.1)"`
- `borderBottomStyle: "2px solid rgba(0, 0, 0, 0.06)"`
- `focusBorderColor: ""`: the edge while typing: 2 px of this color ("": it does not change)
- `focusBorderWidth: 2`: px of the edge while typing: 2 the edge and a 1 px line inside it, 1 only the edge
- `round: 6`
- `fontSize: 20`
- `textOffsetY: 0`: px: the text up (-) or down (+) from the middle of the box (the ozden packages: -2)
- `clearIconOffsetY: 0`: px: the clear icon up (-) or down (+) from the middle of the box (the ozden packages: -1)
- `searchIconOffsetY: 0`: px: the search icon up (-) or down (+) from the middle of the box (light and dark: 1)
- `invertIconColor: 0`: 1: both icons are inverted (white icons for a dark field)
- `invertSearchIconColor: null`: null: invertIconColor. 0 / 1: only the search icon
- `invertClearIconColor: null`: null: invertIconColor. 0 / 1: only the clear icon
- `animated: 0`: 1: small hover / focus / clear motions. (box.setAnimated(0/1))
- `hoverRingColor: "rgba(0, 0, 0, 0.08)"`: animated: the thin line inside the border under the mouse
- `focusRingColor: "rgba(0, 0, 0, 0.16)"`: animated: the line while typing
- `onChange: function (self)`: The text changed (typed, pasted, cleared, setValue()): self.value, self.getSearchText() (lower case). Not at create time, not with setValue(value, 1)
- `onEnter: function (self)`: Enter, and the clear icon: self.getSearchText()
- `styleName: "ozden"`: "ozden", "ozdenDark", "original" (the look of these defaults), "light" ("classic": its old name), "dark", "minimal", "minimalDark" or a name added to SearchInput.styles
- `style: {}`: WHY: the look is in the flat params above; the packages are packages of params (see SearchInput.styles).

Functions: `setValue(value, silent = 0)`, `getValue()`, `getSearchText()`, `setPlaceholder(text)`, `focus()`, `setAnimated(value)`, `setClearIconRight(right)`

Style packages: `original`, `light`, `dark`, `ozden`, `ozdenDark`, `classic`, `minimal`, `minimalDark`

## ItemList

`comp/item-list.js` v26.12

Params:

- `key: "0"`: Your name for this object: read it in a callback (self.key)
- `width: 600`
- `height: 400`: "auto": grows with the rows (no scrolling)
- `items: []`: Strings or { key, text, description, iconFile, searchText, enabled }. A title row: { type: "section", text: "VIEWS" }
- `layout: "vertical"`: "vertical", "horizontal", "grid"
- `selection: "single"`: "single", "multiple", "none"
- `selectedKeys: []`: The keys selected at create time
- `scrollToSelected: 1`: 1: the list scrolls to the selected item at create time and after setSelected() / select()
- `createItemView: null`: function (item, row, self) { ... } Objects created here go into the row (instead of the icon and texts). Not called for a section.
- `createSectionView: null`: function (item, row, self) { ... } Your own section row (instead of its title)
- `animated: 0`: 1: addItem / removeItem move the rows (a new row fades in, a removed one fades out). setAnimated(0/1)
- `showSearch: 0`: 1: a search box over the list (comp/search-input.js SearchInput must be loaded)
- `searchParams: {}`: More params of the SearchInput. Ex: { placeholder: "Ara", searchIconFile: "../comp/search-input/search.svg" }
- `itemFilter: null`: function (item) { return true; } Only the items it accepts are shown (with the search). setItemFilter()
- `emptyText: "No items"`
- `noResultText: "No results"`
- `enabled: 1`
- `useScrollBar: 1`: basic/scroll-bar.js. 0: the scrollbar of the browser.
- `ariaLabel: "List"`
- `onItemClick: function (self, item, index, event)`
- `onChange: function (self, selectedItems)`: Not at create time, not by setItems(), not with silent: 1
- `styleName: "ozden"`: "ozden", "ozdenDark", "light", "dark", "gallery", "galleryDark", "minimal", "minimalDark" or a name added to ItemList.styles
- `style: { box, list, row, tile, section, hover, pressed, selected, disabled, focus, icon, title, desc, check, empty, search, scrollBar }`: The ozden style package (default)

Functions: `setItems(items)`, `getItems()`, `getItem(key)`, `getRow(key)`, `addItem(item, index = -1)`, `removeItem(key, silent = 0)`, `updateItem(key, changes = {})`, `getSelectedKeys()`, `getSelected()`, `setSelected(keys, silent = 0)`, `select(key, silent = 0)`, `unselect(key, silent = 0)`, `clearSelection(silent = 0)`, `search(text)`, `setItemFilter(fn)`, `setLayout(layout)`, `setSelection(selection)`, `setEnabled(enabled)`, `setAnimated(value)`, `scrollToItem(key)`, `focusItem(key)`, `forEach(func)`, `refresh()`, `setActiveKey(key)`

Style packages: `ozden`, `classic`, `ozdenDark`, `light`, `dark`, `gallery`, `galleryDark`, `minimal`, `minimalDark`

## FullScreenSelect

`comp/full-screen-select.js` v26.12

Params:

- `width: 200`
- `height: 50`
- `items: []`: [{ key, text }] or ["Text"] (the text is its key)
- `selectedKey: null`: null: the first item
- `placeholder: "Search"`
- `emptyText: "No results"`
- `autoWidth: 0`: 1: the field is as wide as the text of the selected item
- `showSearch: 1`: 0: no search box (a short list)
- `arrowIconFile: "data:image/svg+xml;utf8," + encodeURIComponent…`
- `closeIconFile: "data:image/svg+xml;utf8," + encodeURIComponent…`
- `searchIconFile: ""`: The icons of the search box. "": the files of SearchInput (or of its style package)
- `clearIconFile: ""`
- `ariaLabel: ""`: "": the text of the selected item is read
- `onChange: function (self)`: self.selectedKey changed (not at create time, not with silent: 1)
- `onOpen: function (self)`
- `onClose: function (self)`
- `styleName: "light"`: "light" ("classic": its old name), "dark" or a name added to FullScreenSelect.styles
- `style: { box, focus, label, arrow, panel, search, searchStyleName, closeButton, list, item, itemHover, itemFocus, itemSelected, empty, scrollBar }`: Light style package (default)

Functions: `setSelectedKey(key, silent = 0)`, `setSelectedIndex(index, silent = 0)`, `getSelectedIndex()`, `getSelectedItem()`, `setItems(items)`, `open()`, `close()`

Style packages: `light`, `dark`, `classic`

## Toggle

`comp/toggle.js` v26.12

Params:

- `key: "0"`
- `width: 70`: Standard box features are added automatically.
- `height: 40`
- `spacing: 3`: px: between the track and the knob
- `value: 0`
- `invertColor: 0`
- `offButtonScale: 0.6`: The size of the knob when off. (1: the same size as on)
- `onMark: ""`: Shows when on: "check", "cross" or a text ("ON"). "": nothing
- `offMark: ""`: Shows when off
- `markPlace: "track"`: "track": on the free side of the track, "knob": in the knob (Only at create time)
- `animated: 1`: 1: small motions of a toggle with marks. (box.setAnimated(0/1))
- `focusRingColor: ""`: the ring of the keyboard focus. "": the ring of basic.js
- `markStyle: { size, lineWidth, fontSize, color, selectedColor }`
- `onChange: function (self)`: self.value changed (a click, a key, setValue()). Not at create time, not with setValue(value, 1)
- `backgroundStyle: { color, selectedColor, border, borderColor, sele… }`: The track
- `buttonStyle: { color, selectedColor, border, round, shadow, se… }`: The knob
- `styleName: "ozden"`: "ozden", "ozdenDark", "light", "dark", "classic", "float", "round", "slim", "outline", "square", "tick", "badge", "label", "minimal", "minimalDark" or a name added to Toggle.styles
- `style: {}`: WHY: the look is in the params above; the packages are packages of params (see Toggle.styles).

Functions: `switch()`, `setValue(value, silent = 0)`, `setBackgroundSelectedColor(color)`, `setState(state)`, `setMarks(onMark, offMark)`, `setAnimated(value)`, `setSecondState(state)`, `refresh()`

Style packages: `ozden`, `ozdenDark`, `light`, `dark`, `classic`, `float`, `round`, `slim`, `outline`, `square`, `tick`, `badge`, `label`, `minimal`, `minimalDark`

## Stepper

`comp/stepper.js` v26.12

Params:

- `key: "0"`
- `width: 150`
- `height: 44`
- `value: 1`
- `minValue: 0`
- `maxValue: 10`
- `step: 1`
- `precision: 0`: Decimals shown and used for rounding. (step: 0.5 -> precision: 1)
- `unitText: ""`: After the value. Ex: " kg" (with the space)
- `editable: 1`: 1: The value can be typed.
- `wrap: 0`: 1: After max comes min, before min comes max.
- `holdToRepeat: 1`: 1: Press and hold a button to change the value continuously.
- `layout: "horizontal"`: "horizontal": [-] value [+], "compact": value [-+] stacked at the right (Only at create time)
- `enabled: 1`
- `ariaLabel: "Value"`
- `valueFormat: function (value, self)`: Text of the value
- `onChange: function (self)`: self.value
- `onMinReached: function (self)`: Called when the value arrives at min
- `onMaxReached: function (self)`: Called when the value arrives at max
- `styleName: "light"`: "light" ("classic": its old name), "modern", "dark", "ozden", "ozdenDark", "minimal", "minimalDark" or a name added to Stepper.styles
- `style: { box, boxFocus, button, value, input, disabled }`: Light style package (default)

Functions: `setValue(value, silent = 0)`, `getValue()`, `increase(steps = 1)`, `decrease(steps = 1)`, `setMinValue(value)`, `setMaxValue(value)`, `setRange(minValue, maxValue)`, `setStep(step)`, `setPrecision(precision)`, `setUnitText(text)`, `setEnabled(enabled)`, `formatNumber(value)`, `focus()`, `refresh()`

Style packages: `light`, `modern`, `dark`, `ozden`, `ozdenDark`, `classic`, `minimal`, `minimalDark`

## PageControl

`comp/page-control.js` v26.12

Params:

- `key: "0"`
- `width: 600`
- `height: 400`: "auto": as high as the open page (the page around it scrolls)
- `pages: []`: Keys of the pages to create at start. Ex: ["welcome", "details"]
- `value: null`: Key of the open page. null: the first page
- `transition: "slide"`: "slide", "slide-vertical", "fade", "none" (Only at create time)
- `motion: 0.3`: Seconds. 0: No animation
- `easing: "cubic-bezier(0.2, 0, 0, 1)"`
- `loop: 0`: 1: next() after the last page opens the first page.
- `swipe: 1`: 1: Drag with a finger or the mouse to change the page. (slide transitions)
- `mouseSwipe: 1`: 0: Only a finger drags the pages, not the mouse (with swipe: 1)
- `swipeThreshold: 0.2`: Part of the box size (0.2: 20%) to change the page. A fast flick also changes it.
- `keyboard: 1`: 1: Arrow keys (when the box has the focus), Home / End
- `dots: 0`: 1: Page dots at the bottom
- `arrows: 0`: 1: Previous / next buttons at the sides
- `autoPlay: 0`: Seconds. 0: Off. Ex: 4 -> next page every 4 seconds (loop is used)
- `pageScroll: 0`: 1: Every page scrolls its own content (scrollY)
- `useScrollBar: 1`: pageScroll: 1: basic/scroll-bar.js on a page taller than the box (when it is loaded before). 0: no bar.
- `enabled: 1`
- `ariaLabel: "Pages"`
- `onBeforeChange: function (self, fromKey, toKey)`: Return false to stop the change.
- `onChange: function (self)`: self.value, self.previousValue
- `onClose: function (self, key)`: The old page is out of the view (after the motion)
- `style: { box, page, scrollBar, dots, arrows, focus, disabled }`

Functions: `addPage(key, index = -1)`, `startPage(key)`, `endPage()`, `getPage(key = box.value)`, `getKeys()`, `getIndex(key = box.value)`, `getCount()`, `open(key, silent = 0)`, `openIndex(index, silent = 0)`, `next(silent = 0)`, `previous(silent = 0)`, `isFirst()`, `isLast()`, `removePage(key, silent = 0)`, `clear()`, `setLoop(loop)`, `setAutoPlay(seconds)`, `setEnabled(enabled)`, `refresh()`, `focus()`

## Tabs

`comp/tabs.js` v26.12

Params:

- `key: "0"`: Your name for this object: read it in a callback (self.key)
- `width: "auto"`
- `height: "auto"`
- `tabs: []`: [{ key, text, iconFile, count, badge, disabled, closable, selectedColor, selectedTextColor, selectedIconFile }] or ["A", "B"]
- `value: null`: Key of the active tab. null: the first enabled tab.
- `variant: "underline"`: "underline", "pill" (Only at create time)
- `vertical: 0`: 1: Tabs are stacked. (Only at create time)
- `fullWidth: 0`: 1: Tabs share the bar width equally. (Only at create time)
- `closable: 0`: 1: Every tab has a close (x) button. (A tab can also set its own "closable".)
- `addButton: 0`: 1: "+" button at the end of the bar.
- `showArrows: "auto"`: "auto": Arrow buttons when the tabs do not fit. 0: Never.
- `panels: 0`: 1: A content Box for every tab. (Only at create time)
- `panelHeight: "auto"`: Height of the panels area. Ex: 300 or "auto" (grows with the content)
- `useScrollBar: 1`: panelHeight a number: basic/scroll-bar.js on a taller panel (when it is loaded before). 0: no bar.
- `barWidth: 200`: vertical + panels: Width of the tab bar. (The panels take the rest.)
- `scale: null`: Multiplies every size. null: basic.uiScale (1, or 1 / page.zoom on a fitted page). (Only at create time)
- `enabled: 1`
- `ariaLabel: "Tabs"`
- `onChange: function (self)`: self.value, self.previousValue, self.getActiveTab()
- `onClose: function (self, tab)`: Return false to keep the tab.
- `onAdd: function (self)`
- `styleName: "light"`: "light" ("classic": its old name), "modern", "dark", "minimal", "minimalDark" or a name added to Tabs.styles
- `style: { bar, pillBar, tab, tabHover, tabActive, pillActive, tabDisabled, indicator, pillIndicator, icon, count, badge, close, addButton, arrow, focus, panel, scrollBar, disabled }`: Light style package (default)

Functions: `setValue(value, silent = 0)`, `getValue()`, `getActiveTab()`, `getTab(key)`, `getTabs()`, `getIndex(key = box.value)`, `setTabs(tabs, silent = 1)`, `addTab(tab, index = -1, silent = 1)`, `removeTab(key, silent = 0)`, `updateTab(key, changes)`, `setCount(key, count)`, `setBadge(key, badge = 1)`, `setTabEnabled(key, enabled)`, `setEnabled(enabled)`, `getPanel(key = box.value)`, `startPanel(key)`, `endPanel()`, `setPanelContent(key, createContent)`, `refresh()`, `focus()`

Style packages: `light`, `modern`, `dark`, `classic`, `minimal`, `minimalDark`

## ActionTabBar

`comp/action-tab-bar.js` v26.12

Params:

- `key: "0"`: Your name for this object: read it in a callback (self.key)
- `width: 600`
- `height: 150`
- `items: []`: [{ key, text, iconFile }] (Only at create time)
- `value: null`: The key of the selected tab. null: the first tab
- `ariaLabel: "Tabs"`: The name of the tab list for a screen reader
- `actionAriaLabel: "Add"`: The name of the "+" button for a screen reader
- `onChange: function (self)`: self.value, self.previousValue, self.getIndex()
- `onAction: function (self)`: The "+" button
- `style: { bar, item, icon, label, indicator, action, focus }`

Functions: `setValue(key, silent = 0)`, `getIndex(key = box.value)`

## PeriodBar

`comp/period-bar.js` v26.12

Params:

- `key: "0"`: Your name for this object: read it in a callback (self.key)
- `width: 600`
- `height: 160`
- `monthCount: 12`: This month and the months before it. (Only at create time)
- `language: "en"`: "en", "tr" or a key added to PeriodBar.TEXTS (Only at create time)
- `value: null`: The index of the selected month: 0 the oldest, monthCount - 1 this month. null: this month
- `ariaLabel: ""`: "": the name of the bar in the language ("Month")
- `onChange: function (self)`: self.value, self.previousValue, self.getSelectedDate()
- `style: { pill, title, name, button, focus, motion }`

Functions: `setValue(value, silent = 0)`, `selectNext(silent = 0)`, `selectPrevious(silent = 0)`, `getSelectedDate()`, `setVisible(isVisible)`, `focus()`

## ActionButton

`comp/action-button.js` v26.12

Params:

- `key: "0"`: Your name for this object: read it in a callback (self.key)
- `left: 0`
- `top: 0`
- `width: "100%"`
- `height: "100%"`
- `items: []`: [{ key, text }] or ["text"]
- `iconFile: "data:image/svg+xml;utf8," + encodeURIComponent…`: a plus (a page can give its own picture)
- `openIconFile: ""`: "": iconFile. The icon while the menu is open.
- `iconSize: 30`
- `iconRotate: 0`: deg
- `openIconRotate: 45`: deg: the + turns into ×
- `rightSpace: 40`: The button from the right side of the container
- `bottomSpace: 40`: The button from the bottom of the container
- `menuWidth: 280`
- `menuGap: 20`: Between the menu and the button
- `animated: 0`: 1: small hover / press / open motions (context/basic-js-animated-rules.md). (box.setAnimated(0/1))
- `onAction: function (self, key)`: An action was chosen (no items: key is "", one item: its key)
- `onMenuToggle: function (self)`: The menu opened / closed: self.menuOpened
- `styleName: "classic"`: "classic", "ozden" or a name added to ActionButton.styles
- `style: { button, menu, item, cover }`: Classic style package (default)

Functions: `openMenu()`, `closeMenu()`, `toggleMenu()`, `press()`, `setItems(items)`, `setAnimated(value)`, `setButtonColor(color)`

Style packages: `classic`, `ozden`

## ProgressBar

`comp/progress-bar.js` v26.12

Params:

- `key: "0"`
- `width: 320`
- `height: "auto"`
- `value: 0`: 0 - maxValue
- `secondValue: 0`: A second part after the value (value + secondValue <= maxValue). 0: none
- `maxValue: 100`
- `stripes: 0`: 1: moving stripes on the value part
- `secondStripes: 0`: 1: moving stripes on the second part
- `limits: []`: Lines at these values: [80] or [{ value: 80, color: "indianred" }]
- `darkTrack: 0`: 1: the track in the colors of style.darkTrack (the bars keep theirs)
- `indeterminate: 0`: 1: Progress is not known, show a moving bar.
- `status: "normal"`: "normal", "success", "error"
- `titleText: ""`
- `allowHtml: 0`: 1: titleText and the text of valueFormat are HTML (only for your own texts)
- `valuePosition: "top"`: "top", "right", "none" (Only at create time)
- `valueFormat: function (self)`: Returns the value text.
- `onChange: function (self)`: self.value
- `onComplete: function (self)`: Called once when the value reaches maxValue.
- `styleName: "light"`: "light" ("classic": its old name), "dark", "modern", "ozden", "ozdenDark", "minimal", "minimalDark" or a name added to ProgressBar.styles
- `style: { layout, track, darkTrack, bar, secondBar, stripes, limit, successBar, errorBar, title, valueText, indeterminate }`: The base of every package (a thin dark bar on a light gray track): a package changes only some keys

Functions: `getPercent()`, `setValue(value, silent = 0)`, `setSecondValue(value)`, `setValues(value, secondValue, silent = 0)`, `setStripes(value)`, `setSecondStripes(value)`, `setDarkTrack(value)`, `setLimits(limits)`, `addValue(step = 1)`, `setMaxValue(value)`, `setIndeterminate(indeterminate)`, `setStatus(status)`, `setTitleText(text)`, `reset()`, `refresh()`

Style packages: `light`, `dark`, `ozden`, `ozdenDark`, `modern`, `classic`, `minimal`, `minimalDark`

## ScrollingText

`comp/scrolling-text.js` v26.12

Params:

- `width: 200`
- `height: "auto"`: As high as the text (with the padding)
- `labelText: ""`
- `allowHtml: 0`: 1: the text is HTML (only for your own texts)
- `mode: "always"`: "always": it slides again and again; "hover": only while the mouse is over it
- `speed: 40`: px in a second
- `waitTime: 1.2`: s: at the start and at the end (the longest wait: a short slide waits less)
- `minWaitTime: 0.5`: s: the wait of a very short slide (a few hidden letters are read quickly, but not in a blink)
- `fullWaitDistance: 120`: px: a slide this long (or longer) waits the whole waitTime; a shorter one waits less
- `styleName: "classic"`: "classic" or a name added to ScrollingText.styles
- `style: { box, label, fade }`

Functions: `setLabelText(text)`, `refresh()`

Style packages: `classic`

## WebView

`comp/web-view.js` v26.12

Params:

- `key: "0"`
- `width: 400`
- `height: 300`
- `url: ""`: "": Nothing is loaded (placeholder is shown)
- `htmlText: ""`: HTML text instead of a URL (srcdoc). NOTE: Not "html": that is the innerHTML setter of a basic.js Box.
- `ariaLabel: "Web view"`: the name a screen reader says (the title of the iframe)
- `sandbox: null`: null: No sandbox. Ex: "allow-scripts allow-same-origin allow-forms allow-popups"
- `allow: ""`: Ex: "fullscreen; clipboard-write"
- `referrerPolicy: ""`: Ex: "no-referrer"
- `lazy: 0`: 1: The browser loads the page when the box is near the screen. (loading="lazy")
- `scale: 1`: 0.5: The page is shown at half size (scaled preview). NOTE: Not "zoom": basic.js uses it for the page.
- `interactive: 1`: 0: The page can not be clicked or scrolled. (Preview)
- `autoHeight: 0`: 1: The box height follows the page height. (Same origin pages only)
- `toolbar: 0`: 1: A bar with the URL, reload and "open in a new tab" buttons (Only at create time)
- `showLoading: 1`: 1: Spinner until the page is loaded
- `emptyText: "No page"`: Shown when nothing is loaded
- `loadTimeout: 0`: Seconds. 0: No timeout. Ex: 15 -> onTimeout is called when the page is not loaded in 15 seconds.
- `onLoad: function (self)`
- `onError: function (self)`: Same origin URL of load() that could not be loaded (the browser shows its error page)
- `onTimeout: function (self)`
- `onMessage: function (self, data, event)`: Messages from the page (window.parent.postMessage)
- `onClick: function (self)`: interactive: 0 -> click on the cover
- `style: { box, loading, placeholder, error, toolbar }`

Functions: `load(url)`, `loadHtml(html)`, `reload()`, `clear()`, `getWindow()`, `getDocument()`, `postMessage(data, targetOrigin = "*")`, `getIframe()`, `setScale(scale)`, `setInteractive(interactive)`, `setAutoHeight(autoHeight)`, `showError(text)`, `hideError()`, `isLoadingPage()`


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

## Dialog

`comp/dialog.js` v26.12

Params:

- `key: "0"`
- `width: 460`: the card (a number); a small screen: as wide as the screen
- `titleText: ""`
- `messageText: ""`
- `allowHtml: 0`: 1: the title and the message are HTML (only for your own texts)
- `fields: []`: [{ key, titleText, placeholder, value, required, validate }]
- `content: null`: function (dialog) {}: objects in the body
- `buttons: []`: [{ text, type, key, iconFile, align, ask, ariaLabel, onClick }]
- `closeOnCover: 1`: a click on the cover closes it
- `closeOnEscape: 1`
- `autoOpen: 1`
- `removeOnClose: 1`: 0: close() only hides it; open() shows it again
- `useScrollBar: 1`: basic/scroll-bar.js on a long body (when it is loaded before). 0: no bar (basic.css hides the bar of the browser).
- `ariaLabel: ""`: when there is no title
- `variant: ""`: "": the buttons in a row at the bottom; "centered": the texts in the middle, the buttons one under the other
- `topIconFile: ""`: "centered": the icon at the top (a file, or an "<svg" text drawn with currentColor or LIGHT / STRONG)
- `topIconTone: ""`: "centered": "cyan", "orange", "yellow", "green", "blue": the circle and the icon in its tones; "": gray
- `scale: null`: every size multiplied (Ex: 1.5). null: basic.uiScale (1 / page.zoom on a page fitted with page.fit())
- `onOpen: function (self)`
- `onClose: function (self, reason, buttonKey)`: reason: "button", "escape", "cover", "api"
- `styleName: "ozden"`: "ozden", "ozdenDark", "minimal", "minimalDark" or a name added to Dialog.styles
- `style: { cover, card, title, message, status, footer, fieldStyleName, centered, buttons, scrollBar }`: The ozden style package (default): the first dialog of smart-button-3-ozden.htm

Functions: `open()`, `close(reason = "api", buttonKey = "")`, `isOpen()`, `setBusy(busy, buttonKey = "")`, `isBusy()`, `setStatus(text, type = "info")`, `setTitleText(text)`, `setMessageText(text)`, `getValues()`, `getButton(key)`

Style packages: `ozden`, `ozdenDark`, `minimal`, `minimalDark`

Of the component: `Dialog.confirm(params = {})`, `Dialog.alert(params = {})`, `Dialog.prompt(params = {})`

## Toast

`comp/toast.js` v26.12

Params:

- `key: ""`: Same key: updates the visible toast.
- `type: "info"`: "success", "error", "warning", "info", "loading"
- `titleText: ""`
- `messageText: ""`
- `allowHtml: 0`: 0: titleText and messageText are shown as text. 1: As HTML (use only your own texts).
- `duration: null`: ms. null: Toast.options.durations[type]. 0: Stays until it is closed.
- `closable: 1`: 1: Close button
- `showProgress: 1`: 1: Time bar
- `pauseOnHover: 1`
- `action: null`: { text: "Undo", onClick: function (toast) {} } onClick returns false: the toast stays open.
- `position: null`: null: Toast.options.position
- `theme: null`: null: Toast.options.theme
- `scale: null`: every size multiplied (Ex: 1.5). null: Toast.options.scale
- `onClick: null`: function (toast) {} Click on the toast (not on the buttons)
- `onClose: function (self, reason)`: reason: "timeout", "close", "action", "limit", "api"
- `style: { card, icon, texts, title, message, action, close, progress }`: (its sizes are px, multiplied by scale)

Functions: `update(values = {})`, `bump()`, `close(reason = "api")`

Of the component: `Toast.show(params = {})`, `Toast.success(message, params = {})`, `Toast.error(message, params = {})`, `Toast.promise(promise, texts = {}, params = {})`, `Toast.setOptions(values = {})`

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

## TextField

`comp/text-field.js` v26.12

Params:

- `key: "0"`
- `styleName: "light"`: "light", "dark", "modern" ("classic": its old name), "modernDark", "ozden", "ozdenDark", "minimal", "minimalDark" or a name added to TextField.styles
- `type: "text"`
- `width: 350`
- `height: "auto"`
- `leftPadding: 20`
- `rightPadding: 60`
- `titleFontSize: 16`: THE SIZES (the minimal packages make them small)
- `inputFontSize: 20`
- `inputHeight: 40`: px: the row of the text
- `fieldPadding: 14`: px: over and under the title and the text (titlePosition "inside")
- `descriptionFontSize: 14`
- `titlePosition: "inside"`: "inside": the title in the field, over the text. "above": the title over the field (the field is only the row of the text). (Only at create time)
- `titleGap: 4`: px between the title and the field (titlePosition "above")
- `titleText: "INPUT NAME"`
- `placeholder: "input value"`
- `value: ""`
- `maxLength: 30`: 0: no limit (as TextAreaField)
- `showDescription: 0`
- `descriptionText: ""`
- `allowHtml: 0`: 1: titleText, descriptionText and unitText are HTML (only for your own texts)
- `backgroundColor: "#F6F6F6"`
- `focusBackgroundColor: "#F3F4E0"`
- `hoverBackgroundColor: ""`: the field under the mouse (not while it is selected). "": no change
- `lineColor: "#373836"`
- `focusLineColor: "#65A293"`
- `backBorderColor: Black(0)`
- `focusBackBorderColor: Black(0)`
- `hoverBackBorderColor: ""`: the edge under the mouse (not while it is selected). "": no change
- `backBorderTopRound: 2`
- `backBorderBottomRound: 0`
- `titleTextColor: "#555555"`
- `titleBold: 0`: 1: the title in bold (opensans-bold)
- `titleLetterSpacing: ""`: "": normal. Ex: "0.06em"
- `inputTextColor: "#373836"`
- `inputColorScheme: ""`: "": the page's. "dark": the autofill colors of the browser stay dark (on a dark field)
- `placeholderColor: ""`: "": the color of the browser
- `descriptionTextColor: "#999999"`
- `warningBallBorderColor: "#373836"`
- `required: 0`
- `requiredText: "Required"`
- `requiredColor: "white"`
- `warningText: "Invalid value format"`
- `warningColor: "#E5885E"`
- `animatedWarningBall: 1`
- `warningBallType: "color"`: "color": colored ball, "icon": icon image
- `warningBallSize: 16`: px: the colored ball (warningBallType "color")
- `warningBallBorder: 2`: px: the edge of the colored ball (warningBallBorderColor)
- `warningBorderColor: ""`: the edge of the field while it shows a warning (not while typing). "": no change
- `warningIconSize: 20`
- `requiredIconFile: ""`: image path or data URI. "": built-in icon
- `warningIconFile: ""`: image path or data URI. "": built-in icon
- `requiredIconColor: "#373836"`: built-in required icon color (built-in warning icon uses warningColor)
- `tooltipStyle: { color, hintColor, textColor, border, borderColo… }`: The tooltip of the warning ball (required / warning text), and of the buttons of the field (the show password button of PasswordField)
- `selectStyle: { color, round, spacing, invertIconColor, listBac… }`: The select inside the field (the protocol of UrlField, a TinySelect) and its open list WHY a ground a little darker than the field (in every package but minimal): it shows that there is something to choose, and the space at the start of the select sits right on it (with no ground it looked pushed in).
- `showLeftBox: 0`
- `showRightBox: 0`
- `showUnit: 0`
- `createInput: 1`
- `unitText: ""`
- `unitStyle: { padding, color, textColor, round, fontSize }`
- `onFocus: function (self)`
- `onBlur: function (self)`
- `onChange: function (self)`: the user changed the text (not at create time, not by setValue())

Functions: `applyFormattedValueToInput(value)`, `checkIfInputIsRequiredAndEmpty()`, `isValid()`, `checkInputValue()`, `showWarningIfNotValid(isValid)`, `setTitleText(titleText)`, `setDescriptionText(descriptionText)`, `setMaxLength(count)`, `setPlaceholder(text)`, `setValue(value)`, `getValue()`, `paintFocus(isFocused)`, `applyTextColors(fieldElement)`, `setBackgroundColor(color)`, `setFocusBackgroundColor(color)`, `setLineColor(color)`, `setFocusLineColor(color)`, `setRequired(isRequired)`, `setRequiredText(text)`, `setWarningText(text)`, `setWarningColor(color)`, `setRequiredIcon(path)`, `setWarningIcon(path)`, `setUnitText(text)`, `focusFunc()`, `blurFunc()`, `inputFunc()`

Style packages: `light`, `dark`, `modern`, `modernDark`, `ozden`, `ozdenDark`, `classic`, `minimal`, `minimalDark`

## CheckBox

`comp/check-box.js` v26.12

Params:

- `key: "0"`
- `width: "auto"`
- `height: "auto"`
- `checked: 0`: 0, 1
- `enabled: 1`: 0, 1
- `labelText: ""`
- `allowHtml: 0`: 1: labelText is HTML (only for your own texts)
- `labelPosition: "right"`: "right", "left"
- `wrapLabel: 0`: 1: a long label wraps (the check box needs a width); 0: one line
- `animated: 0`: 1: the square grows a little under the mouse, the tick draws in (box.setAnimated(0/1))
- `onChange: function (self)`: self.checked
- `styleName: "light"`: "light" ("classic": its old name), "modern", "dark", "minimal", "minimalDark" or a name added to CheckBox.styles
- `style: { box, hoverBox, checkedBox, hoverCheckedBox, layout, mark, checkedMark, hoverMark, tick, label, disabled, focus }`: Light style package (default)

Functions: `setChecked(checked, silent = 0)`, `toggle()`, `setEnabled(enabled)`, `setLabelText(text)`, `refresh()`, `setAnimated(value)`

Style packages: `light`, `modern`, `dark`, `classic`, `minimal`, `minimalDark`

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


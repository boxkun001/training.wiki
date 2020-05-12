
## イベントリスト
ウィキペディアのDOM_eventsページのCommon Eventsを参照  
ディバイスによるイベントとIEから作られた物は省略  
|カテゴリー|タイプ|属性|説明|バブリング|キャンセル可否|
|----|----|----|----|----|----|
Mouse|click|onclick|Fires when the pointing device button is clicked over an element. A click is defined as a mousedown and mouseup over the same screen location. The sequence of these events is:<br/>mousedown<br/>mouseup<br/>click|Yes|Yes
Mouse|dblclick|ondblclick|Fires when the pointing device button is double-clicked over an element|Yes|Yes
Mouse|mousedown|onmousedown|Fires when the pointing device button is pressed over an element|Yes|Yes
Mouse|mouseup|onmouseup|Fires when the pointing device button is released over an element|Yes|Yes
Mouse|mouseover|onmouseover|Fires when the pointing device is moved onto an element|Yes|Yes
Mouse|mousemove|onmousemove|Fires when the pointing device is moved while it is over an element|Yes|Yes
Mouse|mouseout|onmouseout|Fires when the pointing device is moved away from an element|Yes|Yes
Mouse|dragstart|ondragstart|Fired on an element when a drag is started.|Yes|Yes
Mouse|drag|ondrag|This event is fired at the source of the drag, that is, the element where dragstart was fired, during the drag operation.|Yes|Yes
Mouse|dragenter|ondragenter|Fired when the mouse is first moved over an element while a drag is occurring.|Yes|Yes
Mouse|dragleave|ondragleave|This event is fired when the mouse leaves an element while a drag is occurring.|Yes|No
Mouse|dragover|ondragover|This event is fired as the mouse is moved over an element when a drag is occurring.|Yes|Yes
Mouse|drop|ondrop|The drop event is fired on the element where the drop occurs at the end of the drag operation.|Yes|Yes
Mouse|dragend|ondragend|The source of the drag will receive a dragend event when the drag operation is complete, whether it was successful or not.|Yes|No
Keyboard|keydown|onkeydown|Fires before keypress, when a key on the keyboard is pressed.|Yes|Yes
Keyboard|keypress|onkeypress|Fires after keydown, when a key on the keyboard is pressed.|Yes|Yes
Keyboard|keyup|onkeyup|Fires when a key on the keyboard is released|Yes|Yes
HTML frame/object|load|onload|Fires when the user agent finishes loading all content within a document, including window, frames, objects and images<br/>For elements, it fires when the target element and all of its content has finished loading|No|No
HTML frame/object|unload|onunload|Fires when the user agent removes all content from a window or frame<br/>For elements, it fires when the target element or any of its content has been removed|No|No
HTML frame/object|abort|onabort|Fires when an object/image is stopped from loading before completely loaded|Yes|No
HTML frame/object|error|onerror|Fires when an object/image/frame cannot be loaded properly|Yes|No
HTML frame/object|resize|onresize|Fires when a document view is resized|Yes|No
HTML frame/object|scroll|onscroll|Fires when an element or document view is scrolled|No, except that a scroll event on document must bubble to the window[7]|No
HTML form|select|onselect|Fires when a user selects some text in a text field, including input and textarea|Yes|No
HTML form|change|onchange|Fires when a control loses the input focus and its value has been modified since gaining focus|Yes|No
HTML form|submit|onsubmit|Fires when a form is submitted|Yes|Yes
HTML form|reset|onreset|Fires when a form is reset|Yes|No
HTML form|focus|onfocus|Fires when an element receives focus either via the pointing device or by tab navigation|No|No
HTML form|blur|onblur|Fires when an element loses focus either via the pointing device or by tabbing navigation|No|No
User interface|focusin|(none)|Similar to HTML focus event, but can be applied to any focusable element|Yes|No
User interface|focusout|(none)|Similar to HTML blur event, but can be applied to any focusable element|Yes|No
User interface|DOMActivate|(none)|Similar to XUL command event. Fires when an element is activated, for instance, through a mouse click or a keypress.|Yes|Yes
Mutation|DOMSubtreeModified|(none)|Fires when the subtree is modified|Yes|No
Mutation|DOMNodeInserted|(none)|Fires when a node has been added as a child of another node|Yes|No
Mutation|DOMNodeRemoved|(none)|Fires when a node has been removed from a DOM-tree|Yes|No
Mutation|DOMNodeRemovedFromDocument|(none)|Fires when a node is being removed from a document|No|No
Mutation|DOMNodeInsertedIntoDocument|(none)|Fires when a node is being inserted into a document|No|No
Mutation|DOMAttrModified|(none)|Fires when an attribute has been modified|Yes|No
Mutation|DOMCharacterDataModified|(none)|Fires when the character data has been modified|Yes|No
Progress|loadstart|(none)|Progress has begun.|No|No
Progress|progress|(none)|In progress. After loadstart has been dispatched.|No|No
Progress|error|(none)|Progression failed. After the last progress has been dispatched, or after loadstart has been dispatched if progress has not been dispatched.|No|No
Progress|abort|(none)|Progression is terminated. After the last progress has been dispatched, or after loadstart has been dispatched if progress has not been dispatched.|No|No
Progress|load|(none)|Progression is successful. After the last progress has been dispatched, or after loadstart has been dispatched if progress has not been dispatched.|No|No
Progress|loadend|(none)|Progress has stopped. After one of error, abort, or load has been dispatched.|No|No

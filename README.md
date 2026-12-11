# Bingo Sheet Generator

![signature](https://img.shields.io/badge/crane%20did%20this-926cd4?style=for-the-badge)

Quick and dirty interface for building bingo sheet PDFs. 

Built for my personal games with friends, to standardize and simplify my bingo sheeting process.


## To-Do List

- [ ] Documentation (see [technical notes](#technical-notes))
- [ ] CSS hints -> (?)
- [ ] "Welcome" popup (note keyboard shortcuts, pending bugs, etc.)
- [ ] Pre-built templates / CSS themes
- [ ] Live preview / Preview button
- [ ] Upload font for usage ("upload" -- just connects it to the jspdf using doc.addFont())


## Usage

The interface (see `index.html`) has the following parameters:
- Sheet title
- Prediction list input (minimum 24)
- Free space list input (minimum 1)
- Extra CSS
- Sheet count (randomizes between sheets)


# Technical Notes

There are two helper classes written to assist and organize this application: `ListInput` and `BingoSheet`.

### `ListInput` Class

This class manages the HTML input elements, the way the user interacts with them, and the way the script accesses their values. Essentially, this class enables a specific HTML OL structure to behave as a related group of inputs for values to be organized into an array.

#### Constructor

**Parameters**
- `list`: The OL element that wraps the entire conceptual "ListInput".
- `addBtn`: The button that triggers adding a new entry.
- `clearBtn`: The button that triggers a complete reset of the list.

#### `private connectRmBtn()`

**Parameters**
- `itemElem`: The HTMLLIElement to set up the remove button for. Note that it is expected, but not enforced, that this LI element contains a marked remove button.

- Return: Void.

Creates an event listener for the behavior of an input element's "x" button.

#### `private addShortcuts()`

**Parameters**
- `itemElem`: The HTMLLIElement to set up the keybindings for.

- Return: Void.

Creates an event listener to trigger keyboard shortcut actions.

#### `addItem()`

- Return: The newly added input element.

Adds an item listing to the list of inputs. Note that this is not a single created element, but the text input element is returned by the function.


#### `removeItem()`

**Parameters**
- `idxID`: A number indicating the ID number of the list entry to remove. Note that this is not by literal index or position, but what is associated with the literal input element.

- Return: Void.

Removes an item from the list of inputs.


#### `clearList()`

- Return: Void.

Resets the list of inputs: removes all existing inputs and creates a single empty input in their place.

#### `values()`

- Return: An array of strings, each string being the current value of each input. Empty and undefined values are filtered out.


### `BingoSheet` Class

This class manages the data on a single bingo sheet. It collects all given input and uses randomization to select what will make it into the template. It contains a single method for filling the HTML template.

At a later date I will write a guide to the HTML elements and IDs that makes up this template, and provide a key for custom CSS styling.

https://stackoverflow.com/questions/79287743/fonts-not-applied-in-generated-pdf-using-jspdf-from-html-content
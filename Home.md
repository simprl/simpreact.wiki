# Simpreact. Architecture of the ReactJS Application

React app divided into modules.

Each module can have next layers. 

(Layers ordered from low level to high level. High levels can use low levels, but low levels nothing know about high levels.)

## UI Layer 1. CSS constants (using css modules)
Provide values for:
* Colors
* Size
* Font

## UI Layer 2. Common Styles
Provide classNames for grid, flex, borders, block and text styles.

This layer can use values from "UI Layer 1".

## UI Layer 3. Common React Components
Common buttons, inputs, dropdown, datepicker, blocks, table or other components without business logic.

This layer can use classNames from "UI Layer 2" or own styles using values from "UI Layer 1".

## UI Layer 4. Fields.
Provide small simple components with business logic. Usually these components connect to the application state.

For example: 
* Button for submit state of the form
* Input for change username
* Dropdown for select a book

This layer can use only components from "UI Layer 3". You should not define styles on this layer.

## UI Layer 5. Business Components
Provide big and hard components with business logic. Usually these components use fields but also connect to the application state.

This layer can use fields from "UI Layer 4" or connect components from "UI Layer 3" to the state.

You should not define styles on this layer.

## UI Layer 6. Layout
These are render functions which combine Business Components and Fields

This layer can use fields from "UI Layer 4" or Business Components from "UI Layer 5".

You should not define styles or connect to the bussiness state on this layer.





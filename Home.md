# Popgun
Popgun is a pure Javascript popover component for high performance and feature-rich web applications!

## index.ts
This is Popgun's API.

- **init():** Most of the functions are self explanatory, but the most important one is `init()`. `init()` will instantiated Popgun by initializing an [`EventDelegate`](#eventdelegate) and a [`MutationHandler`](#mutationhandler) on the document.
- **registerGroup():** Register a [`group`](#igroup).
- **registerSchema():** Register a schema of [`options`](#options).
- **getPopFromGroupId():** Get a [`Pop`](#pop) from the [`PopStore`](#popstore) given a groupId.
- **getPopState():** Given a pop, return the [`state`](#popstatetype).
- **isPopAlreadyOpenForTarget():** Return a boolean for whether a pop is open for a specific target.
- **isPopAlreadyOpenForGroup():** Return a boolean for whether a pop is open for a specific group.
- **showPop():** make a popover appear for a given popgun target.
- **hidePop():** hide a popover for a given popgun target.

## Cache
Essentially this is an abstract class that the [`GroupStore`](#groupstore), [`PopStore`](#popstore), and [`SchemaStore`](#schemastore) extend from.

## EnumUtil
A simple module for handling enums.

## EventDelegate
This is a singleton that instantiates EventListeners on the document that listen events on popgun targets.
We listen for:

- click
- mouseover
- focus
- manual
- mouseout

## GroupStore
A cache for handling group ids mapped to their [`Groups`](#igroup).

## IGroup
A group represents a group of popgun targets that share the same popover. A group is a defined Schema with options defined. _Note any defined options will take precedent over options defined in an included schema._

- **id:**       string;
- **schema:**   string;
- **options:**  IOptions;

## MixinUtil
A simple module for handling class mixins.

## MutationHandler
This is a singleton that exists on the document that watches for popgun-related mutations in the DOM.

## Options
These are the current options that a user can define for popgun and their default values.

<!-- Option                 Type            Default Value -->
- **trigger:**              Trigger[];      _[new Trigger('hover')]_
- **html:**                 string;         _''_
- **text:**                 string;         _''_
- **placement:**            string;         _'top'_
- **placementOffset:**      number;         _8_
- **optimizePlacement:**    boolean;        _true_
- **transitionPlacement:**  boolean;        _true_
- **alignment:**            string;         _''_
- **alignmentOffset:**      number;         _0_
- **viewportPadding:**      number;         _10_
- **timeToHoverOnPop:**     number;         _300_
- **showDelay:**            number;         _0_
- **fadeDuration:**         number;         _100_
- **cushion:**              number;         _8_
- **containerCushion:**     number;         _10_
- **disableClickOff:**      boolean;        _false_
- **tipClass:**             string;         _''_
- **darkStyle:**            boolean;        _false_

## OptionsParser
A class that handles parsing options defined on elements, JSON objects, schemas, and groups. _Note precendence of options is given to elements first, then JSON objectsm then schema, and finally groups.

## Pop
A model that represents a popover.

- **opts:**         [Options](#options);
- **targetEl:**     Element;
- **state:**        string;
- **isPinned:**     boolean;
- **popOver:**      PopOver;
- **trigger:**      Trigger;
- **parentPop:**    Pop;
- **childPops:**    Pop[];

## PopChainManager
A singleton that manages pops, their parents, and their children. 

## PopEngine
This is where the logic for showing and hiding pops lay.

## PopStateType
The life cycle of a pop exists through the following states and an event is fired onto the target of each state change:

**Show States**

- CONTENT_SETUP     (PopgunContentSetup)
- PRE_POSITION      (PopgunPrePosition)
- PRE_SHOW          (PopgunPreShow)
- SHOWING           (PopgunShowing)

**Hide Staates**

- PRE_HIDE          (PopgunPreHide)
- HIDDEN            (PopgunHidden)

## PopStore
A cache for handling group ids mapped to their open [`Pops`](#pop).

## SchemaStore
A cache for handling schema ids mapped to their [`Options`](#options).

## Trigger
The triggers for a pop target are:

- Hover
- Click
- Focus

## UserAgentUtil
A simple module for handling browser detection.

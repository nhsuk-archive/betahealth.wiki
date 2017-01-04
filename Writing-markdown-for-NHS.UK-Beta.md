Content for beta.nhs.uk is written in markdown with some extra syntax for more complex components.

## Callouts

We currently use a number of variations within markdown content to draw attention to a piece of content.

To create a callout:

* use three exclamation marks (!!!) above and below the content
* add the callout type after the first set of exclamation marks, eg `!!! info`
* make sure there is a space between the exclamation marks and the type

### Info

The lowest level of callout.

```
!!! info
An information callout
!!!
```

![](http://i.imgur.com/AEWm26I.png)

#### Compact variation

This is a info callout with less padding. Can be used for calls to action, for example "Find a pharmacy".

```
!!! info_compact
A compact information callout
!!!
```

![](http://i.imgur.com/kzVC8JN.png)

### Attention

Used when escalating an action, for example "See a GP if".

```
!!! attention
An attention callout
!!!
```

![](http://i.imgur.com/bNMIEe5.png)

### Warning

Used to highlight a key but not urgent piece of content, for example "On the morning of your surgery you must not eat after midnight, and not drink after 6am".

```
!!! warning
A warning callout
!!!
```

![](http://i.imgur.com/TyXyyP9.png)

### Alert

Used to highlight an urgent action that should be taken, for example "See your GP now or go to A&E"

```
!!! alert
A warning callout
!!!
```

![](http://i.imgur.com/gmt4lHn.png)

### Severe

The highest level of callout. Used to escalate serious symptoms to either A&E or 999.

```
!!! severe
A severe callout
!!!
```

![](http://i.imgur.com/U7dLemE.png)

## Hidden text (progressive disclosure)

Some content can be hidden behind a summary and revealed by clicking. 

To create hidden text:

* use three colons (:::) above and below the content
* include the type after the first set of colons separated by a space, for example `::: reveal` or `::: inline_reveal`
* make sure there is a space between the colons and the type
* include the summary after the type
* for inline reveal, surround the text you want to highlight with square brackets, for example `[text to highlight]`
* start the text to be revealed on a new line

### Block variation

```
::: reveal Help with something
Vivamus magna. Cras in mi at felis aliquet congue. Ut a est eget ligula molestie gravida.
:::
```

#### Closed
![](http://i.imgur.com/zqZ3wJW.png)

#### Open
![](http://i.imgur.com/CKCpvqN.png)

### Inline variation

To only highlight a specific part of the summary for the call to action you can use
an inline reveal.

```
::: inline_reveal Vivamus magna. Cras in mi at [felis aliquet congue.]
Vivamus magna. Cras in mi at felis aliquet congue. Ut a est eget ligula molestie gravida. Vivamus magna. Cras in mi at felis aliquet congue. Ut a est eget ligula molestie gravida.
:::
```

#### Closed
![](http://i.imgur.com/LULI6lM.png)

#### Open
![](http://i.imgur.com/ZoJXp0c.png)
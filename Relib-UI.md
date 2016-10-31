The UI module provides a tag library and several supporting classes.

* [Tag Library](#tag-library)
* [Field](#field)
* [Option](#option)
* [Message](#message)

## Tag Library
A flexible input tag capable of rendering multiple types of form input fields.
```java
<%@ taglib uri="http://relib.org/relib" prefix="r" %>

<r:input type="text" value="${person.name}" />
<r:input type="select" value="${person.age}" options="${ageOptions}"/>
<r:input type="radio" value="${person.gender}" options="${genderOptions}"/>
<r:input type="textarea" value="${person.bio}" />
```

### html
```java
<r:html />
```
* Writes out the standard html5 tag.
* Defaults the lang attribute to "en". 
* Supports dynamic attributes.

### js
```java
<r:js src="/foo.js" />
```
* Writes out a script tag.
* The base of the url is generated using c:url, allowing you to specify just the path within your web root. This works well for allowing linking within an IDE (e.g. Eclipse). 
* If the tag contains a body it will be wrapped in CDATA. 

#### Attributes
**src**: Specifies the path to the js file. (Required)

**context**: Specifies the root context to prefix the src path with. Defaults to the application context of this application.

### css
```java
<r:css src="/foo.css" />
```
* Writes out a link tag for a stylesheet.
* The base of the url is generated using c:url, allowing you to specify just the path within your web root. This works well for allowing linking within an IDE (e.g. Eclipse). 
* If the tag contains a body it will be wrapped in CDATA. 

#### Attributes
**src**: Specifies the path to the js file. (Required)

**context**: Specifies the root context to prefix the src path with. Defaults to the application context of this application.

### input
```java
<r:input type="text" value="${value}" />
```
* All attributes are optional. 
* Supports dynamic attributes. Even if the attribute you write is not listed below, it will still be written out to the tag. 

#### Attributes
**type**: The type of input (defaults to "text"). The type specifies which type of form control to render. Support for "text", "select", "radio", "checkbox", and "textarea". 

**value**: The current value of the input field. Depending on the type of input, this can range from the text of a textarea to the value of a select option.

**submitValue**: For radio and check-box inputs, this is the value that will be submitted if the radio or check-box is selected.

**options**: The options are an array or list of potential values that the user can choose from. Depending on the type of input, they are presented as anything from select options to a list of check-boxes. For convenience, integrated support for {@link Option} objects is included, however any list or collection of objects may be used.

**valueProperty**: Specifies which property of an option to use as the value. If unspecified, the toString of the option will be used.

**labelProperty**: Specifies which property of an option to use as the label.  If unspecified, the toString of the option will be used.

**enabledProperty**: Specifies which property of an option to use as the indicator for enable. If unspecified, all options will be enabled.

### field
```java
<r:field type="radio" value="${name.genderField}" />
```
* A form input designed to wrap a Field class.
* Supports dynamic attributes. Even if the attribute you write is not listed below, it will still be written out to the tag. 

#### Attributes
**type**: The type of input (defaults to "text"). The type specifies which type of form control to render. Support for "text", "select", "radio", "checkbox", and "textarea". 

**field**: The input field(org.relib.ui.field.Field) to use. (Required)

**type**: The type of input (defaults to "text"). The type specifies which type of form control to render.

**submitValue**: For radio and check-box inputs, this is the value that will be submitted if the radio or check-box is selected.

**options**: The options are an array or list of potential values that the user can choose from. Depending on the type of input, they are presented as anything from select options to a list of check-boxes. For convenience, integrated support for {@link Option} objects is included, however any list or collection of objects may be used.

**valueProperty**: Specifies which property of an option to use as the value. If unspecified, the toString of the option will be used.

**labelProperty**: Specifies which property of an option to use as the label.  If unspecified, the toString of the option will be used.

**enabledProperty**: Specifies which property of an option to use as the indicator for enable. If unspecified, all options will be enabled.

## Field
## Option
## Message
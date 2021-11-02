## Introduction

## What is the approach?

By their very nature, digital design components and assets elements can be presented in guidelines in more ways than offline design deliverables.

Some approaches could include:

* One or multiple static visual designs
* A combination of high-res visuals and other lower-res design forms (e.g. wireframes)
* An XD-type, interactive prototype
* Functional HTML prototypes
* Component spec documentation

## Component Spec Information

### Name

This should be a short name based on the component’s generic functionality, rather than a specific role or use.

For example, a text-and-image media component using a full-width card layout could be called a “Media Promo Card”, rather than a “News Listing” or “Homepage Hero Product Promo” although it may be used for those purposes.

The assumption in each case should be that the component will be used in multiple contexts, so generic, functional names will be more meaningful and consistent across the system. This should carry through to things like the CMS design, where components used in lots of contexts won’t have confusingly specific names (e.g. named after the the first use the developer came across in the design).

### Purpose and Use

While the component’s name should indicate what the component is for, it is important to describe how, why and where a component should be used in more detail. Considering these questions will let you think about the component’s place in the larger system and the user (and other) goals it helps achieve.

### Design Patterns used in the Component

A component will often be composed of common design patterns (e.g. elements of a type hierarchy, a common button style, etc.). It is useful to list what these are so they can be considered as reusable, generic elements in the front-end build. These design patterns should also be documented elsewhere, in the same way as larger components.

### Content

Understanding the types of content a component contains is extremely important when building the component, so it’s important to document the range of content within the component and what reasonable limits the design is intended to support. These limits should be connected to the component’s function, so it’s okay to be proscriptive (e.g. giving a reasonable word count), and if a component needs to accommodate a wide amount of content, different layouts or component variants can be designed and implemented to accommodate this.

### Implementation

TBA

### States

TBA

## Example Component

### Media Card component

**Name**

Media Promo Card

**Purpose**

This component is a promotional component used to direct a user to a larger page or section of content. It is the most prominent type of promotional component, so should be used sparingly, as a primary action component on a page or section of content.

**Design Patterns**

This component uses the following design patterns:

* Card - Standard version
* Button - Primary Positive variant
* Text Hierarchy - Standard Prose styles

**Content**

* Image
* Title
* Description paragraph
* CTA Button(s)
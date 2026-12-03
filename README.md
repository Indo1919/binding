<!--
This file provides context/instruction for your repository! They are written in Markdown (.md), for simple formatting:
https://www.markdownguide.org/cheat-sheet/
-->

# Project 3: *Binding*

Demo/template for our [third projects](https://typography-interaction-2627.github.io/project/3/).

> **Students will now create a “book,” assembling a collection of texts from their previous work into a cohesive whole—responding via their curation/selections, in writing, and with their design itself.**
>
> The goal of this project is to apply the skills you have now developed across *multiple* web pages—creating your first *website*. This “book” will include a homepage (its cover), navigation (table of contents), individual pages for each text (chapters), and your introduction (a colophon). It will house your texts and allow a reader to move between them all. The final website will be responsive for screen ~~and print~~ layouts across all its pages.

# Readings and Response

This project puts together three articles that are descriing how interfaces speak to the people who use them. "What Screens Want" by Frank Chimero, "Interface Writing: Code for Humans", and "Words as Material" by Nicole Fenton are the three chosen articles. Chimero goes into how screens are made for change and that the padding that is put into inerfaces is what lets people better understand the content and get the concepts. Fenton claims that the words are a part of the design process and that the interface writing is more like a conversation with the reader. The whole concept for the design is to set the user in a different era of intergace design (primarily being three of the main eras of change) to tell its story with intent. Starting with early personal computers, to 2000s web, and ending with how screens look now. The intent of the landing page is to bring all design directions together and "Binding" them all together.

## Color

Every interface era has its own color palette so the reader knows in which text they are and to envoke a sense of recognition with typical patterns of design seen in each of these eras. Early personal computing is black, white, and gray to put on the mask of the old monochrome screens, 2000s web uses a more teal desktop with a gray window and navy title bar trying to communicate the interfaces of the 2000s. What is described as "now" in the variables and throughout the comments is meant to communicate as the modern interfaces of current Apple interfaces which consist of light gray backgrounds, white cards, and blue links following directly the Apple Human Interface Guidlines (https://developer.apple.com/design/human-interface-guidelines/). The landing page uses for the most part the "now" color and design but remains tying everything together by using an early computer mouse svg as well as tying in something that has never changed throughout all of these eras of interface design, the floppy disk signifying save.

## Type

Each era has its own type to characterize each other. VT323 is used for titles and bars for the early computing page to communicate the era, and IBM Plex Mono which is used for the reading part of the text so that it is easier to read and still communicating intent based on feedback given which legibility with boxier type faces made it heavy for the eye.

Verdana and Tahoma are used for the 2000s web because they are the commonly found system fonts of that era.

Inter is used for the now page and the landing page because it is the closest thing to Apples typeface SF Pro which Apple does not allow to be use on websites or apps that are outside of their ecosystem. Inter is the closest font I could find on Google Fonts that intentionally communicates closely like a current Apple interface.

The title sizes were intentionally chosen for each of the eras. Early computing has a big pixel title to comminicate clearly how the big bitmap type was the centerpoint of that time. 2000s web keeps it a smaller and more bold title because pages back then did not really do big header moments. The "now" does use a big header moment as seen commonly in new websites. The title scale is intentionally lowered for smaller screens so that they do not take the whole screen over (with the intent to optimize for iPhone Duo users).

## Layout

The three texts are very long so I chose to break them down into sections to make it easier for readers to move around and make it less like a wall of text. Each list is styled to connect to their respective eras and they become a grouped list on mobile. The desktop layouts were designed intentionally to make sure of the whole space and restructure what is being displayed on mobile. The header is made to be the same on every page but just changes according to the design of the eras when moving between the texts.

## Interaction

Interaction is kept small and only for the things that are clickable. Links and buttons change color when hovering over and each of these hover designs are styled to their respective eras. Each page has its own keyboard focus style as well as for the "now" era the target is made to follow the Apple guidelines directly. Link fades are also put for accessibillity when reduced motion setting is not on.

## Image and SVG

The SVG is a pixel mouse pointer which is on the landing page so that it ties into the design of the first direction into the landing page. It was exported from Figma and the code was inlined into the html. It intentionally only shows on the bigger screens because there is room for it but taken out on smaller screens so that it does not take out more space than needed in a small screen like a duo.

For the PNG a floppy disk was chosen and put next to the binding in the header so that it appears on the nav of all of the directions and brings another element of direction 2 design into the landing page. It was intentionally chosen because the floppy disk is the thing that has lasted through all of these eras of interface design as the symbol for save. All of the photos and videos from the original artifls are all written out as text descriptions and labeled as "Image" to keep the reading experience and reference fluid and still following the rulings of the project.

## Build

HTML is semantically structured and div is only used when nothing else semantically fits as per instructions from the lessons.

CSS has shared rules in the common.css and each of the pages add in their respective css and make them different. Colors, fonts, and size scales are all put in as variables and built off of one base size and a frame variable is used for every window frame.

Flexbox is used for rows and columns, and grid is used for the card layout and the page spread.

General setup is mobile-first and media queiries are used for bigger screens.

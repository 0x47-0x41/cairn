# article-reading Specification

## Purpose

Lets the user skim received articles quickly, read them with the content provided by the feed or in the browser, and lets whatever was not kept fade away.

## Requirements

### Requirement: List articles
The system SHALL display the articles of the selected subscription, or of all subscriptions through an "All articles" view, from newest to oldest. Each article MUST show its title, its source, its date and whether it is read or unread.

#### Scenario: All articles view
- **WHEN** the user selects "All articles"
- **THEN** the articles of all subscriptions are listed from newest to oldest

#### Scenario: Subscription view
- **WHEN** the user selects a subscription
- **THEN** only the articles of that subscription are listed

### Requirement: Folder view
The system SHALL display, when the user selects a folder in the sidebar, the articles of all subscriptions in that folder, from newest to oldest. This view MUST offer, like a subscription's view, search, the "Unread" filter and its own remembered selection.

#### Scenario: Selecting a folder
- **WHEN** the user selects a folder containing two subscriptions
- **THEN** the articles of both subscriptions are listed together from newest to oldest, and no others

#### Scenario: Searching in a folder
- **WHEN** the user searches for a word in a folder's view
- **THEN** only the articles of that folder's subscriptions that contain that word are listed

#### Scenario: Folder memory
- **GIVEN** the user selected an article in a folder's view
- **WHEN** they open another entry then come back to that folder
- **THEN** the same article is selected again

#### Scenario: Empty folder
- **WHEN** the user selects a folder with no subscription
- **THEN** the list is empty and no article is selected

#### Scenario: Deleted folder
- **WHEN** the displayed folder is deleted
- **THEN** the "All articles" view is displayed

### Requirement: Unread counter of "All articles"
The system SHALL display in the sidebar, next to "All articles", the number of unread articles in that list, including kept articles whose subscription was deleted. This number MUST NOT depend on the "Unread" filter. No number is displayed when there are no unread articles.

#### Scenario: Unread articles
- **WHEN** the "All articles" list contains 7 unread articles
- **THEN** "All articles" displays 7 in the sidebar

#### Scenario: Reading an article
- **WHEN** the user themselves selects an unread article
- **THEN** the "All articles" number decreases by 1, like that of its subscription

#### Scenario: Kept article without a subscription
- **GIVEN** an unread kept article whose subscription was deleted
- **WHEN** the user looks at the sidebar
- **THEN** that article is counted in the "All articles" number

#### Scenario: "Unread" filter
- **WHEN** the user turns the "Unread" filter on or off
- **THEN** the "All articles" number does not change

#### Scenario: All read
- **WHEN** no article is unread
- **THEN** "All articles" displays no number

### Requirement: Filter unread
The system SHALL allow displaying only unread articles in the current list.

#### Scenario: Filter on
- **WHEN** the user turns on the "Unread" filter
- **THEN** only the unread articles of the current list are displayed

### Requirement: Search the current list
The system SHALL offer a search field in all sidebar views ("All articles", each subscription, Cairn and each tag). It MUST limit the list to the articles whose title, content, note or a tag contains the searched text, ignoring case and accents. The ⌘F shortcut MUST place the cursor in this field.

#### Scenario: Search in "All articles"
- **WHEN** the user searches for a word present in the title of an unkept article of "All articles"
- **THEN** that article appears in the results, and the articles that do not contain that word do not

#### Scenario: Search in a subscription
- **WHEN** the user searches for a word in a subscription's view
- **THEN** only the articles of that subscription that contain that word are listed

#### Scenario: Search in a note
- **WHEN** the user searches for a word that appears only in the note of a kept article
- **THEN** that article appears in the results

#### Scenario: Accent-insensitive search
- **WHEN** the user searches for "deploiement" and an article in the list contains "Déploiement"
- **THEN** that article appears in the results

#### Scenario: Search and "Unread" filter
- **WHEN** the "Unread" filter is on and the user searches for a word
- **THEN** only the unread articles that contain that word are listed

#### Scenario: ⌘F shortcut
- **WHEN** the user presses ⌘F, whichever view is displayed
- **THEN** the cursor is placed in that view's search field, without changing view

#### Scenario: Changing entry
- **WHEN** the user changes entry in the sidebar after a search
- **THEN** the search field is empty, with no text or token, and the new list is complete

### Requirement: Highlight the searched term
During a search, the system SHALL highlight the searched term in the list and in the displayed article, by the same rule as the search (ignoring case and accents). A row whose title does not contain the term MUST display a short excerpt around its first occurrence in the content, the note or the tags. Highlighting MUST NOT run any script from the article.

#### Scenario: Term in the title
- **WHEN** the user searches for a word present in an article's title
- **THEN** that word is highlighted in the row's title, with no additional excerpt

#### Scenario: Term outside the title
- **WHEN** the user searches for a word present in an article's content, note or a tag, but not in its title
- **THEN** the row displays under the title a short excerpt around the first occurrence, with the word highlighted

#### Scenario: Accent-insensitive highlighting
- **WHEN** the user searches for "deploiement" and an article contains "Déploiement"
- **THEN** "Déploiement" is highlighted

#### Scenario: Displayed article
- **WHEN** the user displays an article during a search
- **THEN** all occurrences of the term are highlighted in its title and content, and the content scrolls to the first one

#### Scenario: End of the search
- **WHEN** the user clears the searched text
- **THEN** the highlighting and the excerpts disappear from the list and the article

### Requirement: Display an article
The system SHALL display the title, the source, the date and the feed-provided content of the selected article, formatted (rendered HTML). The content MUST be displayed without running any script or loading any remote content other than images. For an article whose link is a YouTube video, the video stands in for the content when the feed provides none.

#### Scenario: Selecting an article
- **WHEN** the user selects an article
- **THEN** its content is displayed in the reading pane

#### Scenario: Article without content
- **WHEN** the selected article has neither content nor summary in the feed, and its link is not a YouTube video
- **THEN** the pane says that no content is available and offers to open it in the browser

#### Scenario: YouTube video without content
- **WHEN** the selected article is a YouTube video whose feed provides neither content nor summary
- **THEN** the video player fills the reading pane, with no no-content message

### Requirement: Article text size
The system SHALL allow increasing, decreasing and resetting the text size of the reading pane from the View menu (⌘+, ⌘−, ⌘0) and from the "Display" section of Settings, on all devices. The size MUST apply to the title, the source and date line and the article content, stay between a minimum and a maximum, and be kept from one launch to the next.

#### Scenario: Increase the text
- **WHEN** the user chooses "Increase Text Size" or presses ⌘+
- **THEN** the title, the source and date line and the content of the displayed article grow together

#### Scenario: Actual size
- **WHEN** the user chooses "Actual Size" or presses ⌘0
- **THEN** the reading pane returns to the default size

#### Scenario: Limit reached
- **WHEN** the maximum size is reached
- **THEN** "Increase Text Size" is unavailable and the size no longer changes (and likewise for "Decrease Text Size" at the minimum)

#### Scenario: From Settings
- **WHEN** the user taps "+" on the "Text size" row of Settings
- **THEN** the displayed percentage goes up and the displayed article grows accordingly

#### Scenario: Changing article and relaunching
- **WHEN** the user has increased the text then displays another article or relaunches the application
- **THEN** the new article is displayed at the chosen size

### Requirement: Default article selection
When a sidebar entry ("All articles", "Cairn", a tag, a folder or a subscription) is displayed without a remembered article visible in its list, the system SHALL display no article: no row is selected and the reading pane says that no article is selected, with its buttons greyed out.

#### Scenario: First launch
- **WHEN** the user launches the app for the first time and "All articles" contains articles
- **THEN** no article is selected and the reading pane says "No article selected"

#### Scenario: Entry never opened
- **WHEN** the user selects a subscription for which no article has been selected yet
- **THEN** its articles are listed with none selected or displayed

#### Scenario: Empty list
- **WHEN** the user selects an entry whose list contains no article
- **THEN** no article is selected and the reading pane says that no article is selected

### Requirement: Selection remembered per entry
The system SHALL remember, for each sidebar entry, the last selected article, and select it again when the user returns to that entry. Each subscription and each tag has its own memory.

#### Scenario: Back to "All articles"
- **GIVEN** the user selected the third article of "All articles"
- **WHEN** they open "Cairn" or a subscription, then return to "All articles"
- **THEN** the third article is selected and displayed again

#### Scenario: Independent memories
- **GIVEN** the user selected article A in subscription X and article B in subscription Y
- **WHEN** they return to subscription X
- **THEN** article A is selected

#### Scenario: Remembered article missing from the list
- **GIVEN** an entry's remembered article is no longer in its list ("Unread" filter, search, purge, deletion or unsubscription)
- **WHEN** the user returns to that entry
- **THEN** no article is selected and the reading pane says "No article selected"

### Requirement: Selection kept between launches
The system SHALL keep from one launch to the next the displayed sidebar entry and the remembered article of each entry. This memory is specific to the device.

#### Scenario: Relaunch
- **GIVEN** the user was reading article A of subscription X
- **WHEN** they quit then relaunch the app
- **THEN** subscription X is displayed with article A selected

#### Scenario: Entry gone
- **GIVEN** the entry displayed when quitting no longer exists at relaunch (subscription deleted, tag gone)
- **WHEN** the user relaunches the app
- **THEN** "All articles" is displayed

### Requirement: Read / unread state
The system SHALL mark an article as read when the user selects it themselves (click or keyboard) and it is the only selected article, and MUST allow putting it back to unread or read manually, or marking all articles in the current list as read. An article selected automatically (remembered selection) or part of a selection of several articles MUST be displayed or selected without its read state changing.

#### Scenario: Reading an article
- **WHEN** the user themselves selects an unread article
- **THEN** the article is marked read and the unread counter of its subscription decreases

#### Scenario: Automatic selection
- **WHEN** a remembered unread article is selected again when an entry is opened or at launch
- **THEN** it is displayed and stays unread

#### Scenario: "Unread" filter and automatic selection
- **WHEN** the "Unread" filter is on and the remembered unread article is selected again when the entry is opened
- **THEN** it stays unread and visible in the list, and no other article is marked read

#### Scenario: Mark all as read
- **WHEN** the user chooses "Mark all as read" on the current list
- **THEN** all articles in that list become read

#### Scenario: Multiple selection
- **WHEN** the user selects three unread articles with ⌘-click
- **THEN** all three stay unread

#### Scenario: Toggle the displayed article
- **GIVEN** the displayed article is read
- **WHEN** the user chooses "Mark as unread" in the toolbar, then the same button, now "Mark as read"
- **THEN** the article becomes unread, then read again

### Requirement: Open in browser
The system SHALL allow opening the article's link in the default browser.

#### Scenario: Opening
- **WHEN** the user asks to open the article in the browser
- **THEN** the default browser opens on the article's link

### Requirement: Purge unkept articles
The system SHALL automatically delete, at launch, unkept articles whose publication date exceeds the configured retention period ("Retain unkept articles": 7, 14 or 30 days, 2, 3 or 6 months, 1 year; 30 days by default). Kept articles and unread articles of the "Read later" queue MUST NOT be purged.

#### Scenario: Old unkept article
- **GIVEN** the retention period is 30 days
- **WHEN** the application starts and an unkept article is more than 30 days old
- **THEN** that article is deleted

#### Scenario: Old kept article
- **WHEN** the application starts and a kept article exceeds the retention period
- **THEN** that article is retained

#### Scenario: Extended period
- **GIVEN** the retention period is 3 months
- **WHEN** the application starts and an unkept article is 45 days old
- **THEN** that article is retained

#### Scenario: Old article in the queue
- **GIVEN** the retention period is 30 days
- **WHEN** the application starts and an unread article of the "Read later" queue is more than 30 days old
- **THEN** that article is retained

### Requirement: Select several articles
The system SHALL allow selecting several articles in any article list with the standard Mac gestures: ⌘-click to add or remove an article, ⇧-click or ⇧-arrow to extend the selection, ⌘A to select all. An action chosen from the context menu of a selected article MUST apply to the whole selection; on an unselected article, it applies to that article only.

#### Scenario: Selecting with ⌘-click
- **GIVEN** an article is selected
- **WHEN** the user ⌘-clicks two other articles
- **THEN** the three articles are selected

#### Scenario: Select all
- **WHEN** the user presses ⌘A in a list of twenty articles
- **THEN** all twenty articles are selected

#### Scenario: Context menu on the selection
- **GIVEN** three articles are selected
- **WHEN** the user right-clicks one of them and chooses an action
- **THEN** the action applies to all three articles

#### Scenario: Context menu outside the selection
- **GIVEN** three articles are selected
- **WHEN** the user right-clicks a fourth article and chooses an action
- **THEN** the action applies only to that fourth article

### Requirement: Reading pane for a multiple selection
The system SHALL, when several articles are selected or in selection mode, display in the reading pane the number of selected articles ("N articles selected") instead of an article. Actions on the selection MUST be in the reading pane's toolbar, in the same places as for a single article, and no action bar is displayed below the list.

#### Scenario: Several articles selected
- **WHEN** the user selects three articles
- **THEN** the reading pane displays "3 articles selected", the actions on the selection are active in its toolbar, and nothing covers the list

#### Scenario: Back to a single article
- **GIVEN** three articles are selected with ⌘-click, outside selection mode
- **WHEN** the user clicks a single article without a modifier key
- **THEN** that article is displayed as usual

### Requirement: Pane toolbar without an article
The system SHALL, when the reading pane does not display an article (no article selected, multiple selection or selection mode), keep the reading buttons in their place, like Mail. With at least one article selected, Keep, Mark and Open in browser MUST be active and apply to the selection; Share MUST be active for a single selected article; the other buttons, including the inspector, are greyed out.

#### Scenario: Entering selection mode
- **GIVEN** an article is displayed in the reading pane
- **WHEN** the user turns on selection mode
- **THEN** the reading buttons stay in place and those of the list do not move

#### Scenario: No article selected
- **WHEN** the reading pane says "No article selected"
- **THEN** the Full article, Summarize, Keep, Mark, Share, Open in browser and Inspector buttons are in place, all greyed out

#### Scenario: Actions on a selection
- **GIVEN** three articles are selected
- **WHEN** the user looks at the reading pane's toolbar
- **THEN** Keep, Mark as read and Open in browser are active, and Full article, Summarize, Share and Inspector are greyed out

#### Scenario: A single checked article
- **GIVEN** selection mode is on and a single article is checked
- **WHEN** the user chooses Share in the reading pane's toolbar
- **THEN** the share sheet opens with that article's title and link

### Requirement: Mark several articles as read or unread
The system SHALL allow marking the whole selection as read or unread. When at least one article in the selection is unread, the proposed action MUST be "Mark as read"; otherwise "Mark as unread".

#### Scenario: Partly unread selection
- **GIVEN** two read articles and one unread article are selected
- **WHEN** the user chooses "Mark as read"
- **THEN** all three articles are read

#### Scenario: Entirely read selection
- **GIVEN** three read articles are selected
- **WHEN** the user chooses "Mark as unread"
- **THEN** the three articles become unread again and the counters increase by three

### Requirement: Open several articles in the browser
The system SHALL allow opening the link of each selected article in the default browser. Beyond 10 articles, the system MUST ask for confirmation before opening them.

#### Scenario: Open three articles
- **WHEN** the user chooses "Open in browser" with three articles selected
- **THEN** the three links open in the browser

#### Scenario: Open many articles
- **WHEN** the user chooses "Open in browser" with fifteen articles selected
- **THEN** the system asks for confirmation before opening the fifteen links

### Requirement: Multiple selection not remembered
The system MUST NOT remember a multiple selection, neither per entry nor from one launch to the next: only a single-article selection is remembered. Leaving an entry with several articles selected MUST leave its memory as it was before the multiple selection.

#### Scenario: Return to the entry
- **GIVEN** the user had article A selected in a subscription, then selected three articles
- **WHEN** they open another entry then return to that subscription
- **THEN** only article A is selected

### Requirement: Selection mode
The system SHALL offer in the article list's toolbar a "Select" button that puts the list in selection mode: each row shows a checkbox, and a click or tap on a row adds it to or removes it from the selection. On Mac, ⌘-click and ⇧-click remain available and also switch to selection mode as soon as several articles are selected. Leaving the mode (button or Escape) MUST clear the selection.

#### Scenario: Checking articles
- **GIVEN** the user has turned on selection mode
- **WHEN** they click two articles then the first one again
- **THEN** only the second article is selected and checked

#### Scenario: Leaving without an action
- **GIVEN** three articles are checked in selection mode
- **WHEN** the user taps "Select" again or presses Escape
- **THEN** selection mode ends and no article stays selected

### Requirement: Title and actions of a selection
The system SHALL, in selection mode, replace the list title with the number of selected articles ("No selection", "1 selected", "N selected") and offer the actions on the selection in the reading pane's toolbar. Deleting articles that no longer have a subscription MUST remain available through the context menu and the Delete key. With no article selected, these actions MUST be inactive.

#### Scenario: Three articles checked
- **WHEN** the user checks three articles in selection mode
- **THEN** the list title becomes "3 selected" and the actions are active in the reading pane's toolbar

#### Scenario: No selection
- **WHEN** the user turns on selection mode without checking any article
- **THEN** the title displays "No selection" and the reading pane's actions are inactive

#### Scenario: Delete articles without a subscription
- **GIVEN** two articles whose subscription was deleted are checked
- **WHEN** the user presses the Delete key or chooses "Delete 2 articles…" in the context menu
- **THEN** the system asks for confirmation before deleting them

### Requirement: Mark a subscription or a folder as read
The system SHALL offer "Mark all as read" in the context menu of one or more subscriptions and in that of a folder in the sidebar. The action MUST mark as read all articles of those subscriptions, or of all subscriptions in the folder, without changing the displayed entry. It MUST be greyed out when they have no unread article.

#### Scenario: Subscription with unread articles
- **GIVEN** a subscription has three unread articles
- **WHEN** the user chooses "Mark all as read" in its context menu
- **THEN** its three articles are read and its unread counter disappears, as does their share of the other counters

#### Scenario: Folder
- **GIVEN** a folder contains two subscriptions that each have unread articles
- **WHEN** the user chooses "Mark all as read" in the folder's context menu
- **THEN** all articles of both subscriptions are read

#### Scenario: Nothing to mark
- **WHEN** the user opens the context menu of a subscription with no unread article
- **THEN** "Mark all as read" is greyed out

### Requirement: Article menu
The system SHALL offer in the menu bar an "Article" menu with the same actions, in the same order, as an article's context menu. They MUST apply to the displayed article or to the selected articles, and be greyed out when no article list is displayed. Keep MUST have the shortcut ⇧⌘L, Read later ⇧⌘D, Mark as read or unread ⇧⌘U, and Open in browser ⌘↩.

#### Scenario: Toggle with the keyboard
- **GIVEN** a read article is displayed
- **WHEN** the user presses ⇧⌘U, then ⇧⌘U again
- **THEN** the article becomes unread, then read again

#### Scenario: Multiple selection
- **GIVEN** three unread articles are selected
- **WHEN** the user chooses Article > Mark as read
- **THEN** all three articles are read

#### Scenario: No article list
- **WHEN** "Daily digests" is displayed
- **THEN** the "Article" menu actions are greyed out

#### Scenario: Read later with the keyboard
- **GIVEN** an unread article is displayed
- **WHEN** the user presses ⇧⌘D
- **THEN** the article is added to the "Read later" queue

### Requirement: Unread badge on the Dock icon
The system SHALL display on the Dock icon the number of unread articles, the same as that of "All articles", whether the window is open or closed. No badge is displayed when there are no unread articles.

#### Scenario: Unread articles
- **WHEN** the "All articles" list contains 7 unread articles
- **THEN** the Cairn icon in the Dock displays 7

#### Scenario: Reading an article
- **WHEN** the user reads an unread article
- **THEN** the badge decreases by 1

#### Scenario: New articles with the window closed
- **GIVEN** the application is running with no open window
- **WHEN** a refresh brings 3 new articles
- **THEN** the badge increases by 3

#### Scenario: All read
- **WHEN** no article is unread
- **THEN** the Dock icon displays no badge

### Requirement: Badge setting
The system SHALL offer in the Display section of Settings a "Badge on the icon" switch, on by default. When off, the Dock icon MUST NOT display a badge. macOS only displays the badge with the badge permission: when the switch is on, the system MUST request it, and MUST indicate in Settings that it was denied.

#### Scenario: First launch
- **WHEN** the user launches the application for the first time
- **THEN** macOS asks for Cairn's notification permission, badges included

#### Scenario: Badges denied
- **GIVEN** Cairn's badges are turned off in System Settings
- **WHEN** the user opens Settings with "Badge on the icon" on
- **THEN** a text indicates that badges are turned off and how to allow them

#### Scenario: Turn off the badge
- **WHEN** the user turns off "Badge on the icon"
- **THEN** the badge immediately disappears from the Dock icon

#### Scenario: Turn the badge back on
- **WHEN** the user turns "Badge on the icon" back on while 7 articles are unread
- **THEN** the Dock icon immediately displays 7

### Requirement: Go to the next unread
The system SHALL open, when the article list has focus and the user presses Space or N, the next unread article of the displayed list after the current article, wrapping to the top after the last. The opened article MUST be marked as read and made visible in the list. With no unread article, the system MUST play the alert sound and change nothing.

#### Scenario: Unread article further down
- **GIVEN** the current article is the second in the list and the fifth is the first unread after it
- **WHEN** the user presses Space
- **THEN** the fifth article is displayed, marked as read, and the list scrolls to it

#### Scenario: Wrapping to the top
- **GIVEN** no unread article after the current article, but one further up
- **WHEN** the user presses N
- **THEN** that unread article further up is displayed

#### Scenario: All read
- **WHEN** the user presses Space and no article in the list is unread
- **THEN** the alert sound plays and the current article stays displayed

#### Scenario: Space in the article
- **WHEN** focus is in the displayed article and the user presses Space
- **THEN** the article scrolls, without changing article

### Requirement: Article order
The system SHALL offer in the View menu "Article Order": "Newest First" (default) or "Oldest First". The choice MUST apply to all article lists and be kept between launches.

#### Scenario: Oldest first
- **WHEN** the user chooses "Oldest First"
- **THEN** the displayed list starts with the oldest article

#### Scenario: Cairn
- **GIVEN** the order is "Oldest First"
- **WHEN** the user displays a cairn
- **THEN** its articles start with the first one kept

### Requirement: "Today" view
The system SHALL offer in the sidebar, below "All articles", a "Today" entry that displays the articles of all subscriptions published since midnight (local time), with next to it the number of those articles that are unread, and no number when there are none. This view MUST behave like "All articles" for search, the "Unread" filter, order and next unread.

#### Scenario: Today's articles
- **GIVEN** an article published this morning and another yesterday evening
- **WHEN** the user selects "Today"
- **THEN** only this morning's article is displayed

#### Scenario: Counter
- **GIVEN** three articles published today, two of them unread
- **WHEN** the user looks at the sidebar
- **THEN** "Today" displays 2

### Requirement: Listen to a podcast episode
The system SHALL retain, at import, the audio file attached to an article (RSS enclosure, Atom "enclosure" link, JSON Feed attachment) and display the system audio player under that article's header. Playback MUST stop when the user changes article. An article without audio MUST NOT display a player.

#### Scenario: Episode with audio
- **GIVEN** a feed with an article attaching `episode.mp3` of type `audio/mpeg`
- **WHEN** the user opens that article
- **THEN** a player allows listening to `episode.mp3`

#### Scenario: Article without audio
- **WHEN** the user opens an article without an attached audio file
- **THEN** no player is displayed

### Requirement: Hide duplicates
The system SHALL display only one article per normalized link in the lists that combine several subscriptions: "All articles", "Today", a folder's view and the selection of several subscriptions, including during a search or with the "Unread" filter. The displayed article MUST be, in this order, a kept copy, otherwise an unread copy, otherwise the most recent. A subscription's view and the cairn and tag views MUST keep displaying all their articles.

#### Scenario: List of all articles
- **GIVEN** the same link arrived through "Blog" and through "Aggregator"
- **WHEN** the user opens "All articles"
- **THEN** a single row shows that article

#### Scenario: Subscription view
- **GIVEN** the same link arrived through "Blog" and through "Aggregator"
- **WHEN** the user opens "Aggregator"
- **THEN** the "Aggregator" copy is listed

#### Scenario: Kept copy
- **GIVEN** the "Aggregator" copy is kept and the "Blog" one is not
- **WHEN** the user opens "All articles"
- **THEN** the displayed row is the kept copy, with its cairn mark

### Requirement: Reading progress
The system SHALL display under the article's header, above its summary, a thin progress bar that follows scrolling: empty when the top of the article is visible, full when its end is visible. The bar MUST be absent when the article fits entirely in the pane. Progress MUST NOT be remembered: a reopened article is displayed at the top, with an empty bar.

#### Scenario: Scrolling in a long article
- **GIVEN** an article taller than the reading pane is displayed at the top
- **WHEN** the user scrolls to the middle of the article
- **THEN** the progress bar is half full

#### Scenario: End of the article
- **WHEN** the user scrolls to the end of a long article
- **THEN** the progress bar is full

#### Scenario: With a summary
- **GIVEN** the displayed article has a summary
- **WHEN** the user scrolls the article
- **THEN** the progress bar is between the header and the summary

#### Scenario: Short article
- **WHEN** the displayed article fits entirely in the pane
- **THEN** no progress bar is displayed

#### Scenario: Reopening an article
- **GIVEN** the user read half of a long article then opened another
- **WHEN** they reopen the first article
- **THEN** the article is displayed at the top and the bar is empty

### Requirement: Mark read by swiping
The system SHALL offer, when swiping right on a row of the article list, "Mark as read" for an unread article and "Mark as unread" for a read article. The action MUST apply to the row's article alone and MUST NOT change the selection.

#### Scenario: Mark read
- **GIVEN** an unread article is not selected
- **WHEN** the user swipes its row to the right and chooses "Mark as read"
- **THEN** the article is read, its subscription's unread counter decreases and the selection is unchanged

#### Scenario: Mark unread
- **WHEN** the user swipes to the right the row of a read article and chooses "Mark as unread"
- **THEN** the article becomes unread again

### Requirement: Set aside by swiping
The system SHALL offer, when swiping left on a row of the article list, "Read later" ("Remove from Read later" for an article in the queue) and "Remove from cairn" for a kept article. "Keep in cairn" MUST be offered for an unkept article only if there is only one cairn. Removing an article that has notes or tags MUST ask for confirmation, as elsewhere. The action MUST NOT change the selection or mark the article read.

#### Scenario: Read later
- **WHEN** the user swipes to the left the row of an article outside the queue and chooses "Read later"
- **THEN** the article enters the "Read later" queue, unread

#### Scenario: Keep with a single cairn
- **GIVEN** there is only one cairn and the article is not kept
- **WHEN** the user swipes its row to the left and chooses "Keep in cairn"
- **THEN** the article is kept in that cairn

#### Scenario: Several cairns
- **GIVEN** the cairns "Personal" and "Work" exist and the article is not kept
- **WHEN** the user swipes its row to the left
- **THEN** only the "Read later" action is offered

#### Scenario: Remove an annotated article
- **GIVEN** a kept article has a note
- **WHEN** the user swipes its row to the left and chooses "Remove from cairn"
- **THEN** a confirmation announces that its notes and tags will be lost, and the article is removed only after confirmation

### Requirement: Watch a YouTube video
The system SHALL display, under the header of an article whose link is a YouTube video, an embedded video player, with an "Open on YouTube" button always visible. Playback MUST stop when the user changes article. The player MUST NOT load content from outside YouTube's domains. An article whose link is not a YouTube video MUST NOT display a player.

#### Scenario: Video from a followed channel
- **GIVEN** an article whose link is `https://www.youtube.com/watch?v=nHz3mJpo9BE`
- **WHEN** the user opens that article
- **THEN** a player allows watching that video under the header, above the article's content

#### Scenario: Short link
- **GIVEN** an article whose link is `https://youtu.be/nHz3mJpo9BE`
- **WHEN** the user opens that article
- **THEN** the player displays the same video

#### Scenario: Non-YouTube article
- **WHEN** the user opens an article whose link is not a YouTube video, or is a YouTube channel or playlist
- **THEN** no player is displayed

#### Scenario: Changing article
- **GIVEN** a video is playing
- **WHEN** the user selects another article
- **THEN** playback stops

#### Scenario: Embedding denied
- **GIVEN** a video whose owner forbids embedding
- **WHEN** the user opens the article
- **THEN** the player shows YouTube's refusal and the "Open on YouTube" button opens the video in the default browser

#### Scenario: Article content unchanged
- **WHEN** a video's article is displayed with its player
- **THEN** the article's content stays displayed without running any script or loading any remote content other than images

### Requirement: Filter by search tokens
The system SHALL accept in the search field of an article list filter tokens: a source, a tag, "Unread", "Kept". It MUST suggest, while typing, the tokens that match the entered text, among the sources and tags of the articles in the displayed list. Tokens of the same type MUST widen the list, those of different types narrow it, and the searched text applies in addition.

#### Scenario: Suggesting a source
- **GIVEN** the "All articles" list contains articles from the "Korben" subscription
- **WHEN** the user types "kor" in the search field
- **THEN** the "Korben" source token is suggested, and choosing it replaces the typed text with that token

#### Scenario: Type prefix
- **WHEN** the user types "tag:" in the search field
- **THEN** only tag tokens are suggested

#### Scenario: Source token
- **WHEN** the field contains the "Korben" source token
- **THEN** only the articles of that subscription are listed

#### Scenario: Two sources
- **WHEN** the field contains the "Korben" and "Xavki" source tokens
- **THEN** the articles of both are listed, and no others

#### Scenario: Types combined with text
- **WHEN** the field contains the "swift" tag token, the "Unread" token and the text "concurrency"
- **THEN** only the unread articles tagged "swift" that contain "concurrency" are listed

#### Scenario: "Kept" token
- **WHEN** the field contains the "Kept" token in "All articles"
- **THEN** only kept articles are listed

#### Scenario: Tag ignoring case and accents
- **GIVEN** a kept article tagged "Sécurité" and another tagged "securite"
- **WHEN** the field contains the "Sécurité" tag token
- **THEN** both articles are listed

#### Scenario: Daily digests
- **WHEN** the user searches in the "Daily digests" view
- **THEN** no token is suggested and the search applies to the text alone

### Requirement: Next and previous article with the keyboard
The system SHALL open, when the article list has focus, the article that follows the current article in the displayed list (further down) with `k`, and the one that precedes it (further up) with `j`, like a click: the article is displayed, marked as read, and the list scrolls to it. At the end of the list, the system MUST play the alert sound and change nothing. In selection mode, these keys MUST NOT act.

#### Scenario: Next article
- **GIVEN** the current article is the second in the list
- **WHEN** the user presses `k`
- **THEN** the third article is displayed, marked as read, and the list scrolls to it

#### Scenario: Previous article
- **GIVEN** the current article is the second in the list
- **WHEN** the user presses `j`
- **THEN** the first article is displayed

#### Scenario: End of the list
- **GIVEN** the current article is the last in the list
- **WHEN** the user presses `k`
- **THEN** the alert sound plays and the current article stays displayed

#### Scenario: No current article
- **GIVEN** no article is selected in a non-empty list
- **WHEN** the user presses `j` or `k`
- **THEN** the first article of the list is displayed

#### Scenario: Selection mode
- **WHEN** the list is in selection mode and the user presses `j`
- **THEN** nothing changes

### Requirement: Keep with the keyboard
The system SHALL, when the article list has focus and a single article is displayed, keep that article with `s`, or remove it from its cairn if it is already kept, with the same confirmation as "Remove from cairn" for an article that has a note or tags. With several cairns, the article MUST be kept in the last used cairn, that of the most recently kept article, and failing that in the first cairn in alphabetical order.

#### Scenario: Keep with a single cairn
- **GIVEN** a single cairn and a displayed article that is not kept
- **WHEN** the user presses `s`
- **THEN** the article is kept in that cairn

#### Scenario: Last used cairn
- **GIVEN** two cairns "Watch" and "Readings", and the most recently kept article is in "Readings"
- **WHEN** the user presses `s` on an unkept article
- **THEN** the article is kept in "Readings"

#### Scenario: No article kept yet
- **GIVEN** two cairns "Watch" and "Readings" and no kept article
- **WHEN** the user presses `s`
- **THEN** the article is kept in "Readings", first in alphabetical order

#### Scenario: Remove a kept article
- **GIVEN** the displayed article is kept, with no note or tag
- **WHEN** the user presses `s`
- **THEN** the article is removed from its cairn

#### Scenario: Remove an annotated article
- **GIVEN** the displayed article is kept and has a note
- **WHEN** the user presses `s`
- **THEN** a confirmation announces that its notes and tags will be lost, and the article stays kept until it is accepted

### Requirement: Enlarge an image with Quick Look
The system SHALL open in Quick Look the image of an article that the user clicks, with the article's other images browsable from Quick Look. An image that is a link MUST keep link behavior. The article's content MUST stay displayed without running any script from the article.

#### Scenario: Click on an image
- **GIVEN** an article that contains three images
- **WHEN** the user clicks the second one
- **THEN** Quick Look opens on that image, and the arrows go to the first and the third

#### Scenario: Image in a link
- **WHEN** the user clicks an image that is a link
- **THEN** the link opens in the default browser, without Quick Look

#### Scenario: Image that cannot be loaded
- **GIVEN** an image of the article whose address no longer responds
- **WHEN** the user clicks another image
- **THEN** Quick Look opens on the clicked image, without the unavailable image

#### Scenario: Changing article
- **GIVEN** Quick Look displays an image of the article
- **WHEN** the user selects another article
- **THEN** Quick Look closes and the images downloaded for the previous article are erased

#### Scenario: Article without script
- **WHEN** an article containing images is displayed
- **THEN** no script provided by the feed runs, and clicking an image still works

### Requirement: Estimated reading time
The system SHALL display an article's estimated reading time in its header and in its row in the list, computed from its readable text (the full text if loaded, otherwise the feed's content) at 230 words per minute, rounded to the nearest minute and at least 1 minute. An article without text MUST NOT display a time.

#### Scenario: Fourteen-minute article
- **GIVEN** an article of 3,200 words
- **WHEN** the user selects it
- **THEN** its header displays "· 14 min read" after the date, and its list row displays "14 min" with the stopwatch icon next to the source

#### Scenario: Place in the list
- **WHEN** an article's row displays its reading time
- **THEN** it follows the source name, with a stopwatch icon, and the relative date stays alone on the right

#### Scenario: Very short article
- **GIVEN** an article of a few words
- **WHEN** it is displayed
- **THEN** its reading time is 1 minute

#### Scenario: Article without content
- **GIVEN** an article for which the feed provides no text
- **WHEN** it is displayed
- **THEN** neither the header nor the list row displays a reading time

#### Scenario: Full text loaded
- **GIVEN** an article for which the feed only gives an excerpt
- **WHEN** the user loads the full text
- **THEN** the reading time is recomputed on the full text

#### Scenario: Localized label
- **WHEN** the application is in French
- **THEN** the header displays "min de lecture" instead of "min read"

### Requirement: Article typography
The system SHALL let the user choose, from the "Display" section of Settings, the font of the article content — the system sans-serif or a serif face — and the width of the text column, within a minimum and a maximum. The choices MUST apply to the article content, MUST NOT change the article title or the source and date line, and MUST be kept from one launch to the next.

#### Scenario: Choose a serif font
- **GIVEN** an article whose content is displayed in the system font
- **WHEN** the user chooses the serif font in the "Display" section of Settings
- **THEN** the article content is displayed in the serif face, while the title and the source and date line keep the system font

#### Scenario: Widen the column
- **GIVEN** the text column at its default width
- **WHEN** the user increases the column width
- **THEN** the content column becomes wider, up to the maximum width, and the control stops at that maximum

#### Scenario: Narrow the column
- **GIVEN** the text column at its default width
- **WHEN** the user decreases the column width
- **THEN** the content column becomes narrower, down to the minimum width, and the control stops at that minimum

#### Scenario: Reset to the defaults
- **GIVEN** a serif font and a column width away from the default
- **WHEN** the user uses the reset controls of the two settings
- **THEN** the content goes back to the system font and the default column width

#### Scenario: Kept across launches
- **WHEN** the user restarts Cairn
- **THEN** the article content uses the font and the column width chosen before the restart

#### Scenario: Included in the backup
- **GIVEN** a backup written while a serif font and a widened column were chosen
- **WHEN** the user restores that backup
- **THEN** the reading pane uses the backed-up font and column width

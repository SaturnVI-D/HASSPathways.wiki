This contain the text record of bug tracking and attempts to study it for the mid-term contribution summery of Edwin Gu.

Studied Implementation plan of adding dropdown list for class/pathway search.
Feature to implement: It should update nearest option during the user typing in the search bar, similar to many search engines including google. 
Our project leader is planning to add this as a new feature, although it seems like similar function is provided in the search result page which pop up right after this one.
There are online examples I've been studying through, although haven't been able to implement it into the already complicated connected codes.
Link for code file: frontend/src/pages/Search/Search.vue

Found and studied on a display bug on "My Pathways" Page.
Issue found: On the "My Pathways" Page, there is a "toggle marked pathway" button, which is supposed to switch between whether only display pathways marked by the user or all pathways that the user has marked classes. For the pathways displayed, their marked status is correctly dealt with, but the mark button on them is not displayed correctly.
This is likely due to a lack of updating mechanism for this situation. When to toggle is switched on, unmarked pathways hide as expected and their place get filled by marked pathways positioned after them. However, the bookmark on that location fail to update, and remain displaying an unmarked status. In the code for the bookmark (frontend/src/components/Bookmark.vue), there are function for users to switch it on and off and a display update corresponding to each, but no function for the system to force a display update when the toggle happens.
Here are the links for other related codes on the page where the pathways are displayed, with the bookmark on them and the "toggle marked pathway" button itself: 
    frontend/src/components/MyPathway.vue
    frontend/src/pages/MyPathways/MyPathwaysPage.vue
Once a force display update is implemented, there should be codes in these two files to call it.

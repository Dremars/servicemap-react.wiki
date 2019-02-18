## General
### Useful links
### Headings
* Use Headings (h1,h2) to structure your site in meaningful way. Screen readers have a way to move from heading to heading or next heading2 etc. So headings should be used in a way that allows screen reader users to move in a meaningful way.
* *DO NOT* use h1,h2... for styling purposes. Headings are meant to be used for structural purposes as landmarks etc.
### Buttons
* Use button elements or roles when the click doesn't take user to a new page or position in page.
* If button opens content, like a collapsible element, it should not change focus and should have a aria-pressed attribute which is toggled on click. This way screen reader tells user that button is pressed or not pressed. This keeps control for user and allows them to proceed on their own pace while knowing current position.
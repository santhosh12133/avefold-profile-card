# Santhosh Kumar N — Profile Card

A responsive personal profile card for the AveFold Software Engineer practical assignment. The page presents a concise introduction, technical skills, professional links, a light/dark theme toggle, and a downloadable contact card.

## Features

- Profile details and three technical skills: Python, Java, and JavaScript.
- Responsive layout for mobile, tablet, and desktop screens.
- Light and dark themes, with the chosen theme saved locally when browser storage is available.
- Portfolio, GitHub, and LinkedIn links.
- Client-side vCard download containing the name, title, email, and portfolio URL.
- Keyboard-accessible controls, visible focus indicators, reduced-motion styling, and a polite download status message.

## Run locally

1. Download or copy this project folder to your computer.
2. Open `index.html` in a modern browser. On Windows, double-click it in File Explorer.

There is no installation, build step, package manager, or web server. Internet access is needed only when following the external profile links.

## Technologies and implementation

The application consists of a single `index.html` file containing semantic HTML, CSS, and vanilla JavaScript. It has no third-party runtime dependencies, external fonts, or remotely loaded scripts or styles.

- CSS custom properties define the two palettes. The page applies a saved theme before rendering; if no preference is saved, it uses the system preference when available. If storage is unavailable, the toggle still works for the current visit.
- The contact card is generated in the browser as a vCard 3.0 file using a `Blob` and an object URL. Text is escaped, lines are folded by UTF-8 byte length, and lines use CRLF endings. A short guard prevents rapid duplicate downloads while retaining keyboard focus.
- The status message describes whether the browser was asked to start a download or an error occurred. Browsers do not expose whether a user completed or cancelled the save operation.
- Layout uses CSS Grid and Flexbox, with breakpoints for narrower screens. Reduced-motion preferences suppress transitions.

To update the downloadable details, edit the `contact` object in `index.html`. Update the visible profile text and link `href` values in the HTML when changing those details.

## Verification

Checks performed on 18 December 2026:

| Check | Result |
| --- | --- |
| Local opening | Double-clicked `index.html` in Windows File Explorer; the page opened as a local file in Chrome. |
| Responsive layout | In Chrome, measured document width and tested text fit and button alignment at 320, 375, 430, 768, and 1440 CSS pixels in both themes. No horizontal overflow was measured in those cases. |
| Theme | Enter and Space changed the theme; the selected theme persisted after reload in the tested Chrome session. |
| Keyboard and accessibility | Tested Tab and Shift+Tab order, focus indicators, button activation, link activation, accessible names, and the polite status role in Chrome's accessibility tree. |
| Contact card | Downloaded and inspected the vCard for the expected fields and CRLF line endings. Tested rapid-repeat protection and simulated error feedback. |
| External links | Followed the portfolio, GitHub, and LinkedIn links to the intended pages in Chrome; LinkedIn was checked in a signed-in session. |
| Console and content | No console or runtime errors appeared during the automated regression scenarios. Reviewed visible text and found no obvious spelling errors or placeholder content. |

### Testing limitations

- Screen-reader output and announcements have not been tested with an actual screen reader. The accessibility-tree check alone does not establish screen-reader compatibility.
- Testing was performed in Chrome on Windows, including emulated viewport widths; other browsers, operating systems, physical devices, and all possible zoom or text-size settings were not tested.
- External link availability and LinkedIn visibility can change, and access may depend on the viewer's session.
- The browser can report that a download was initiated, but this page cannot detect a cancelled download or confirm that a contact was imported successfully.
- The regression checks were run with a temporary local test script; it is not included in the project.

## AveFold requirement mapping

| Assignment requirement | Implementation or status |
| --- | --- |
| Name, professional role, and three technical skills | Profile introduction and technical skills list in `index.html`. |
| Working light/dark toggle | Theme button and locally saved preference in `index.html`. |
| Clean interface for desktop and mobile | Responsive profile card with desktop and narrow-screen layouts; tested at the widths listed above. |
| One additional functional feature | Client-side **Save contact** vCard download. |
| Use Codex for coding, improvements, and troubleshooting; do not use regular ChatGPT Chat/Work or other AI coding tools | Codex was used to implement and test the page. Earlier prompt formulation involved regular ChatGPT; whether that conflicts with the assignment restriction should be clarified with AveFold rather than represented as exclusive Codex use. |
| Test the page and complete the submission form | Page tests are summarized above. The form, required fields, and submission remain to be completed by the applicant. |
| Provide a screenshot of Codex, prompt and response, with device date and time | The applicant must capture and upload genuine evidence with unrelated personal information excluded. |
| GitHub repository or live project link | Optional in the assignment; this folder has not been published as part of these checks. |

The assignment requests completion within 48 hours of receiving the communication; check the original instructions and your receipt time for the applicable deadline.

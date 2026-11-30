# Layefa Amakubukuro — Professional Portfolio

## Project description

This project is a personal professional portfolio built using HTML only. It introduces Layefa Amakubukuro, a Product Designer expanding into Full-Stack Web Development.

The website presents professional background, educational qualifications, areas of expertise, selected projects and contact information. It also demonstrates the use of semantic HTML, accessible navigation, images, tables, hyperlinks and HTML forms.

The project was developed to demonstrate practical understanding of HTML structure, content organisation, accessibility and web standards.

## Pages included

The website contains six HTML pages:

- `index.html` — Homepage containing the professional introduction, selected projects and an overview of the design approach.
- `about.html` — Presents professional background, educational qualifications, work experience and current areas of focus.
- `services.html` — Describes product design, UI/UX, website design and current web development learning areas.
- `projects.html` — Showcases three selected projects: JennyWealth, Cosmos Agritech and FoodSaver.
- `contact.html` — Provides contact information, email links and a route to the project enquiry form.
- `pages/application.html` — Contains a project enquiry form demonstrating accessible HTML form elements and native browser validation.

## HTML features used

The project demonstrates the following HTML features:

### Document structure and metadata

- HTML5 document declaration (`<!DOCTYPE html>`).
- Language attribute using `lang="en"`.
- Character encoding with UTF-8.
- Viewport metadata for device display.
- Meta descriptions and unique page titles.

### Semantic HTML

- `header`, `nav`, `main` and `footer`.
- `section` and `article`.
- `figure` and `figcaption`.
- Appropriate heading hierarchy.

### Text and lists

- Paragraphs using `p`.
- Importance and emphasis using `strong` and `em`.
- Ordered and unordered lists using `ol` and `ul`.
- Description lists using `dl`, `dt` and `dd`.

### Links and navigation

- Internal links between website pages.
- Relative links between root-level pages and the child `pages` directory.
- External links to other websites.
- Email links using `mailto:`.
- Fragment links targeting specific sections of a page.

### Images

- Images using the `img` element.
- Alternative text using the `alt` attribute.
- Image dimensions using `width` and `height`.
- Image grouping and captions using `figure` and `figcaption`.

### Tables

- Tables using `table`, `caption`, `thead` and `tbody`.
- Column and row headings using `th`.
- Header associations using the `scope` attribute.
- Table data using `td`.

### Forms and accessibility

- Text, email and telephone input types.
- Select dropdowns, radio buttons and checkboxes.
- Textareas and submit buttons.
- Labels associated with form controls.
- Fieldsets and legends for grouping related controls.
- Required fields and input validation constraints.

## Learning outcomes

Through this project, I developed practical understanding of how HTML is used to structure multi-page websites.

The key things I learned include:

- How to create properly structured HTML documents with appropriate metadata and page titles.
- How semantic HTML elements improve the organisation and meaning of website content.
- How to create navigation systems and connect multiple pages using relative paths.
- How to work with images, alternative text, figures and captions.
- How to structure accessible tables using captions and appropriate header cells.
- How to create HTML forms using different input types, labels, fieldsets and legends.
- How native HTML validation works through attributes such as `required`, `minlength`, `maxlength` and `pattern`.
- How to use the browser and HTML validator to identify and investigate markup issues.
- Why accessibility, meaningful content and valid HTML are important when developing websites.

## Challenges encountered

Some of the challenges encountered during development and validation included:

- **Understanding relative file paths:** Connecting pages located in different directories required careful use of relative paths, especially when navigating between the root directory and the `pages` folder.
- **Image implementation:** Adding personal and project images required correct file references, alternative text and appropriate image dimensions.
- **HTML attribute errors:** During W3C validation of the About page, an incorrectly written `with` attribute was identified on the image element. It needed to be corrected to `width`.
- **Understanding validator messages:** The Nu HTML Checker displayed informational notices alongside the actual error. This helped me understand the difference between validation errors and informational feedback.
- **Form structure and accessibility:** Organising form controls with appropriate labels, fieldsets and legends required attention to the relationship between each control and its description.

These challenges reinforced the importance of checking HTML carefully rather than relying only on how a page appears in the browser.

## Resources

The following resources were used during learning and development:

- [MDN Learn Web Development](https://developer.mozilla.org/en-US/docs/Learn_web_development) — Learning HTML concepts and web development fundamentals.
- [MDN HTML Reference](https://developer.mozilla.org/en-US/docs/Web/HTML) — Understanding HTML elements, attributes and their usage.
- [W3C Nu HTML Checker](https://validator.w3.org/) — Checking HTML documents for markup errors and validation feedback.

## Media and attribution

- `images/layefa.jpg` — Original professional photograph of Layefa Amakubukuro, used on the About page. Photograph supplied by the portfolio owner.
- `images/JennyWealth.png` — JennyWealth event management website project image.
- `images/Cosmos-Agritech.png` — Cosmos Agritech website project image.
- `images/FoodSaver.png` — FoodSaver landing page project image.
- Any additional third-party images or media assets used in this project will be credited to their respective creators and sources.

## Important form limitation

The project enquiry form is an HTML demonstration. It uses native browser validation but does not connect to a backend, send messages or store submissions. Users should not enter confidential or sensitive information.

## Testing and validation

All six HTML documents were individually checked using the W3C Nu HTML Checker.

The validation process identified and helped resolve an HTML attribute error on the About page. After correction, the page was checked again.

The final validation results showed **zero errors and zero warnings** for all six HTML documents.

Validation evidence is available in the `validation/` directory:

- `index-validation.png` — Homepage validation result.
- `about-validation.png` — About page validation result.
- `services-validation.png` — Services page validation result.
- `projects-validation.png` — Projects page validation result.
- `contact-validation.png` — Contact page validation result.
- `application-validation.png` — Project enquiry form validation result.

All six documents passed the W3C Nu HTML Checker.

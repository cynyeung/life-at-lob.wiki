Assigned by Lob's Marketing Team, the assignment was to build the handed off design with a [minimal set of functionality](https://github.com/cynyeung/life-at-lob#project-details).

In addition to the project details to implement, I took creative liberties to fill in the missing visual interaction details not provided by the brief. The project was completed with mobile-first approach where I added adpative design support for medium viewport widths between the design's outlined iPhone and Macbook. I mimicked dropdown option hover state from Lob digital style guide. I also added metadata for the project's favicon.

In ordinary circumstances, this project would be built as a section on a page. For demonstrative purposes, I felt there was a disconnect from the right side content when the dropdown was expanded. I added a page scroll feature to scroll the page smoothly back to the top of cat graphic. The scrolling is triggered any time the dropdown is collapsed from its expanded state.

## Challenges and Bugfixes
On iOS, double-tap is expected behavior to trigger click event. There's no true JS method to detect for device type. Instead, I found and updated to an alternative solution to detect for platform. Now hover events trigger only for non-iOS platforms to avoid double-tapping to expand dropdown.

On Safari, CSS property `scroll-behavior` is not supported. I found a scrolling polyfill included at the bottom of project scripts to support Safari.

## Iterations
First iteration of the custom select dropdown was focused on delivering a visual implementation that matches design comprehensive layout (comps). Without a deadline, this task is focused on rewriting the custom select dropdown to meet WCAG 2.0 standards for Voiceover and keyboard navigation support. This iteration prioritizes accessibility on MacOS with Voiceover.

- [Expected Accessibility Behaviors for Custom Select Dropdown](Expected-Accessibility-Behaviors-for-Custom-Select-Dropdown)
# Matching the app's design

Beauty Router's screens run in a frame, so the app's CSS does not reach them. They have one look, the same in every app: blue buttons and links, the system font of the device, and no background of their own, so the app's page shows through. You match only the app's own page around the frame: the page title, the spacing, the background, the breadcrumbs, and the drawer. This is code in the project.

## The comparison loop

1. Open an app page next to the step's page. Give `br-design-reviewer` both URLs and the test login.
2. It returns each difference in the host page, such as the spacing, the title, the header, or the background, with the fix it proposes.
3. Make the fixes through `br-builder`.
4. Reload the page, and compare again. Stop when `br-design-reviewer` finds no difference a user would notice. When the same difference comes back three times, stop and tell the user what is left.

Never hide, cover, or shrink the "Powered by Beauty Router" mark, the terms link, prices, totals, or any control.

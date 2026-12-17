# Importing a GUI from Figma

The task was to restyle an existing app from a Figma library, and to make that library the source for future style changes. The app had been using a hand-maintained token file. That file is gone.

The running app does not call Figma. A map records which color variable and which screen frame belong to which part of the code. The app imports a theme module. The import writes that module, and the screens that use it.

The import is two passes, and they write different parts of the theme module.

The color pass reads the live color variables. It updates the color table in the map, the theme's color fields, and the tests that assert those hexes. Each variable keeps its own field, even when two variables share a hex today, because the name is the role. A slash or hyphen in a Figma name becomes an underscore in code. Names that already exist stay as they are. Fields with no Figma variable keep their current hexes. This pass leaves every other theme constant alone, and it does not restyle screens.

The screen pass reads the frames on one page of the library. One part of the pass writes the shared page background, header, and footer. The other part edits the source file named for that frame and adds layout, type, spacing, and radius constants by hand. It does not replace the color hexes. When a request covers both, colors run first, so the layout uses the hexes the color pass just wrote. Naming one frame, or only the shared chrome, limits the screen pass to that part.

That split matters. The theme module is not generated. The color pass owns the hexes. Most of the file is layout written by hand during the screen pass. A later edit that treats the whole file as color-sync output will wipe those constants.

## Signing in to the hosted Figma server

Reading the library requires Figma's hosted MCP server at `https://mcp.figma.com/mcp`. That connection is HTTP. It is separate from the local Figma MCP, which runs against the desktop app and the file open on that machine.

The hosted server asks for a login. The signed-in account is the one whose files, variables, and seat the import can see. The account has to be on a Full seat of the team that owns the library. A View seat allows a small number of reads a month and stops the task. If the server is not connected, or the account is the wrong seat, the import stops. Guessing hexes is not a fallback.

## What changed in the app

The page-title bar came out. The page background comes from the screen-fill color, and the footer uses the home and back icons from the library. The first screen is the welcome frame from that page.

The import, preview, setup, and results screens follow the mapped frames. Selects, tables, chips, and the main actions picked up the spacing, type, and radius from those frames. One results screen puts its filters beside the chart in the order the frame shows. Another keeps its existing product name and takes the layout of the frame that was drawn under a different name.

Filled gold buttons and gold warning toasts needed one extra rule. The UI toolkit paints those labels white with `!important`, in a CSS layer that beats a normal style. The dark text has to be set in an earlier layer and loaded on every page. Dark buttons keep light text. Figma has no toast style, so a screen pass has to keep this rule.

## A file built for the import

The useful source was not the whole working library. It was a page set up for this task. The frames are the screens, at a consistent size, with the names the map uses. The color variables on those frames are the roles in the color table. Captions that are not part of a screen sit outside the frames.

That is the practice worth keeping. A clean Figma file, or a clean page inside the library, formatted for the import, gives the color pass a variable list and the screen pass a frame list. The map can then point each variable and each frame at one place in the code. A working file full of explorations, duplicate sizes, and unnamed fills does not.

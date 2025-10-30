# Markdown Preview Styles for VS Code

A custom CSS stylesheet that enhances the readability of VS Code's built-in Markdown preview with improved typography, spacing, and automatic theme adaptation.

## Features

- **Theme Adaptive**: Automatically switches between light and dark color schemes based on your system preferences
- **Enhanced Readability**: Optimized font sizes, line heights, and spacing for comfortable reading
- **GitHub-inspired Design**: Familiar styling that matches GitHub's markdown rendering
- **Improved Typography**: System font stack with careful attention to inline code and headings
- **Better Spacing**: Refined margins and padding for lists, code blocks, and headings

## Installation

### Option 1: User Settings (Recommended)

1. Copy `markdown-preview.css` to a location on your computer (e.g., `~/.config/vscode/styles/markdown-preview.css`)

2. Open VS Code Settings:
   - **macOS**: `Cmd + ,`
   - **Windows/Linux**: `Ctrl + ,`

3. Search for "markdown styles" in the settings search bar

4. Find the setting **"Markdown › Preview: Styles"** and click "Edit in settings.json"

5. Add the absolute path to your CSS file:
   ```json
   {
     "markdown.preview.styles": [
       "/absolute/path/to/markdown-preview.css"
     ]
   }
   ```

   > **Important**: The CSS file must be located in a directory that VS Code recognizes as a trusted workspace. Store it within an existing project folder or open the directory as a workspace in VS Code to trust it.

   **Example paths:**
   - **macOS/Linux**: `"/Users/yourusername/.config/vscode/styles/markdown-preview.css"`
   - **Windows**: `"C:/Users/yourusername/.config/vscode/styles/markdown-preview.css"`

6. Save the settings file and open (or reload) any Markdown file to see the changes

### Option 2: Workspace Settings

For project-specific styling, add the setting to `.vscode/settings.json` in your workspace:

```json
{
  "markdown.preview.styles": [
    "${workspaceFolder}/.vscode/markdown-preview.css"
  ]
}
```

> **Note**: Since this uses workspace settings, the CSS file will automatically be in a trusted location as long as it's within the project directory.

Then place the CSS file in `.vscode/markdown-preview.css` within your project.

## Verification

To verify the stylesheet is applied:

1. Open any Markdown file (`.md`) in VS Code
2. Open the preview pane: `Cmd + K V` (macOS) or `Ctrl + K V` (Windows/Linux)
3. You should see the enhanced styling with improved spacing and typography

## Customization

Feel free to modify the CSS variables in the `:root` selector to customize colors:

```css
:root {
  --text-primary: #24292f;
  --text-secondary: #656d76;
  --bg-primary: #ffffff;
  --bg-secondary: #f6f8fa;
  --border-color: #d0d7de;
  --link-color: #0969da;
  --heading-color: #1f2328;
  --code-text: #24292f;
}
```

## Additional Markdown Settings

For a complete markdown experience, consider these related VS Code settings:

```json
{
  // Preserve line breaks in markdown (GitHub-style)
  "markdown.preview.breaks": true,

  // Sync scrolling between editor and preview panes
  "markdown.preview.scrollEditorWithPreview": true,
  "markdown.preview.scrollPreviewWithEditor": true,

  // Update links when files are moved
  "markdown.updateLinksOnFileMove.enabled": "prompt",

  // Smart URL pasting (converts URLs to formatted links)
  "markdown.editor.pasteUrlAsFormattedLink.enabled": "smart"
}
```

- **`markdown.preview.breaks`**: When `true`, preserves line breaks in paragraphs (GitHub-style). When `false`, requires two spaces at line end for breaks.
- **`markdown.preview.scroll*`**: Keeps editor and preview panes synchronized when scrolling through long documents.
- **`markdown.updateLinksOnFileMove.enabled`**: Automatically updates relative links when you move or rename markdown files.
- **`markdown.editor.pasteUrlAsFormattedLink.enabled`**: Controls how URLs are pasted - `"smart"` creates formatted markdown links, `"always"` always formats, `"never"` pastes plain URLs.

## Troubleshooting

**Styles not applying?**
- Ensure the path in settings.json is absolute (not relative)
- Check that the file path doesn't contain spaces (or wrap it in quotes if it does)
- Try reloading VS Code: `Cmd/Ctrl + Shift + P` → "Developer: Reload Window"
- Verify the CSS file exists at the specified path

**Getting a "Could not load 'markdown.styles'" error?**
- **Common mistake**: Do not use `file://` URIs in the path. VS Code expects absolute file paths, not file protocol URLs.
  - ❌ Wrong: `"file:///Users/username/path/to/markdown-preview.css"`
  - ✅ Correct: `"/Users/username/path/to/markdown-preview.css"`
- **Trusted workspace requirement**: The CSS file must be in a folder that VS Code recognizes as a trusted workspace or is within a project directory.
  - ✅ Works: Store the file in an existing project folder (e.g., within `/Users/username/dev/projects/`)
  - ✅ Works: In a workspace folder you've already opened in VS Code
  - ❌ May not work: Storing the file in arbitrary system directories like `~/.config/vscode_custom_styles/` without trusting the parent folder
  - To trust a folder: Open it as a workspace in VS Code, and it will prompt you to trust it

**Colors look wrong?**
- The stylesheet uses `prefers-color-scheme` media query to detect system theme
- Ensure your OS is set to the correct light/dark mode preference

## License

MIT

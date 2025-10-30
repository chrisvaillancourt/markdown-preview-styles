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

## Troubleshooting

**Styles not applying?**
- Ensure the path in settings.json is absolute (not relative)
- Check that the file path doesn't contain spaces (or wrap it in quotes if it does)
- Try reloading VS Code: `Cmd/Ctrl + Shift + P` → "Developer: Reload Window"
- Verify the CSS file exists at the specified path

**Colors look wrong?**
- The stylesheet uses `prefers-color-scheme` media query to detect system theme
- Ensure your OS is set to the correct light/dark mode preference

## License

MIT

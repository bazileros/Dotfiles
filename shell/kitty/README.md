# Erosdevs Kitty Config

This repository contains the configuration settings for [Kitty](https://sw.kovidgoyal.net/kitty/), a powerful and customizable terminal emulator.

## Installation

1. Install Kitty if you haven't already. You can find installation instructions on the [official website](https://sw.kovidgoyal.net/kitty/#id3).
2. Clone this repository to your local machine:

    ```bash
    git clone <repository_url>
    ```

3. Copy the configuration file to the appropriate location:

    ```bash
    cp Dotfiles/shell/kitty/kitty.conf ~/.config/kitty/kitty.conf
    ```

## Configuration Details

### Font Family

- **Font Family:** JetBrainsMono Nerd Font
- **Italic Font:** Auto
- **Bold Font:** Auto
- **Bold Italic Font:** Auto

### Color Scheme

- **Foreground Color:** #C4A7E7
- **Background Color:** #191724
- **Selection Foreground Color:** #9ED24A
- **Selection Background Color:** #D75F5F
- **Cursor Color:** #8fee96

### Window and Tab Settings

- **Window Border Width:** 1.5pt
- **Window Margin Width:** 15
- **Active Border Color:** `#c678dd` (One Dark magenta — kitty's default is green `#00ff00`)
- **Inactive Border Color:** `#3e4452`
- **Split Borders:** minimal borders drawn only between/around splits
- **Tab-Bar Colors:**
  - Active Tab Foreground: #000
  - Active Tab Background: #eee
  - Inactive Tab Foreground: #444
  - Inactive Tab Background: #999

### Terminal Colors

- **Black:** #2f2f2f
- **Red:** #d75f5f
- **Green:** #d4d232
- **Yellow:** #af865a
- **Blue:** #22c3a1
- **Magenta:** #775759
- **Cyan:** #84edb9
- **White:** #c0b18b

### Key Mappings

- **Clipboard:**
  - Paste from Clipboard: Ctrl + V
  - Paste from Selection: Ctrl + Shift + S
  - Copy to Clipboard: Ctrl + Shift + C

- **Scrolling:**
  - Scroll Up: Ctrl + Shift + Up
  - Scroll Down: Ctrl + Shift + Down

- **Window Management:**
  - New OS Window: Super + N
  - Close Window: Super + W
  - New Window: Ctrl + Shift + Enter
  - Split Right (vsplit): Ctrl + Shift + D
  - Split Down (hsplit): Ctrl + Shift + Alt + D
  - Next Window: Ctrl + Shift + ]
  - Previous Window: Ctrl + Shift + [

- **Tab Management:**
  - Next Tab: Ctrl + Shift + Right
  - Previous Tab: Ctrl + Shift + Left
  - New Tab: Ctrl + Shift + T
  - Close Tab: Ctrl + Shift + Q

- **Miscellaneous:**
  - Increase Font Size: Ctrl + Shift + Up
  - Decrease Font Size: Ctrl + Shift + Down

## License

This configuration is provided under the [MIT License](LICENSE).


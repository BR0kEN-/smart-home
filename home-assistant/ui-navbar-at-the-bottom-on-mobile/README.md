# UI: Navbar at the bottom on mobile

Applied on narrow screens (phones) only. Otherwise, stays at the top.

<details>
  <summary>🖼 <strong>See pictures</strong></summary>

<h3>iPhone 13 Pro</h3>

![iPhone 13 Pro Picture](images/iphone-13pro-pic.jpg)
![iPhone 13 Pro Screenshot](images/iphone-13pro-ss.jpg)

<h3>Samsung A26</h3>

![Samsung A26 Picture](images/samsung-a26-pic.jpg)
![Samsung A26 Screenshot](images/samsung-a26-ss.jpg)
</details>

## Known Limitations

- The solution is for the user dashboards, apps (aka addons), and `Energy` dashboard.

## How To

1. Be ready to edit configs like I do using the [File Editor](https://github.com/home-assistant/addons/tree/master/configurator) app or any other way that is convenient to you.
2. Install https://uix.lf.technology/quick-start/
3. Ensure these lines in your HA's `configuration.yaml`:
   ```yaml
   # Load frontend themes from the themes folder
   frontend:
     themes: !include_dir_merge_named themes
   ```
4. Create `themes/downheader.yaml`. Name it the way you want. Paste inside:
   ```yaml
   downheader:
     modes:
       light: {}
       dark: {}
     bubble-border-radius: "var(--ha-card-border-radius, var(--ha-border-radius-lg))"
     uix-theme: downheader
     uix-app-yaml: |
       .: |
         :host([narrow]) {
           display: flex !important;
           flex-direction: column;
         }
         :host([narrow]) .header {
           order: 2;
           flex: none;
           z-index: 10;
           font-size: var(--ha-font-size-xl) !important;
           height: calc(var(--header-height) + var(--safe-area-inset-bottom)) !important;
           padding: 0 calc(4px + var(--safe-area-inset-right)) var(--safe-area-inset-bottom) calc(4px + var(--safe-area-inset-left)) !important;
           box-shadow: var(--bar-box-shadow) !important;
           border-bottom: 0 !important;
           --mdc-icon-size: 24px;
         }
         :host([narrow]) .header + iframe {
           order: 1;
           flex: 1;
           min-height: 0;
           height: auto !important;
           padding-top: var(--safe-area-inset-top, 0px) !important;
           padding-bottom: 0 !important;
         }
         :host([narrow]) .header .main-title {
           margin-inline-start: var(--ha-space-2);
         }
     uix-root-yaml: |
       .: |
         .narrow .header {
           top: unset !important;
           bottom: 0 !important;
           padding-top: unset !important;
           padding-bottom: var(--safe-area-inset-bottom) !important;
           box-shadow: var(--bar-box-shadow);
         }
         .narrow .toolbar {
           border: 0 !important;
         }
         .narrow hui-view-container {
           padding-top: var(--safe-area-inset-top) !important;
           padding-bottom: calc(var(--header-height) + var(--safe-area-inset-bottom)) !important;
         }
     uix-view-yaml: |
       hui-sections-view $: |
         hui-view-footer[sticky] {
           bottom: calc(var(--header-height) + 1em) !important;
         }
     uix-card-yaml: |
       "ha-card $$ hui-generic-entity-row $": |
         .info::after {
           content: var(--description, none);
           display: block;
           max-width: 80%;
           white-space: pre-line;
           color: var(--secondary-text-color);
           font-size: var(--ha-font-size-s);
           font-weight: normal;
         }
   ```
   ![Theme editing](images/ui-file-editor.jpg)
5. Restart HA either in File Editor, Developer tools, or any other way.
6. Pick the created theme for the users that wants this.
   ![Theme selection](images/ui-select-theme.jpg)

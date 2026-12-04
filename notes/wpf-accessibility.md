# WPF accessibility: what the defaults get wrong, and how to test it

Found 2026-11-30 in CardImport (SPEC 4.6, `AccessibilityTests`) by dumping the UI Automation
tree of the real window rather than by reasoning about it. Screen readers (Narrator, NVDA) read
that tree, not the pixels.

## What WPF gets right for free

- Text in DataTemplates is exposed as Text elements. Cells, headers and problem lines are read.
- A button with string content is named by it. Radio buttons and check boxes are named the same way.
- **A ToolTip string becomes the element's help text,** disabled controls included. So a
  tooltip that explains a control is already accessible.
- A collapsed element drops out of the control view, so "empty means gone" holds for readers too.

## What it gets wrong

1. **Anything without a name is named after `ToString()`, and a view model's is its type.**
   - **List items.** An item of an ItemsControl is a DataItem named by the item, so it reads
     as "CardImport.App.ViewModels.ShootRowViewModel".
   - **Windows.** A Window whose content is a view model is named the same way:
     `ContentControl.GetPlainText` falls back to the content's string, even when `Title` is set.
   - **Fix for items:** give each list an `ItemContainerStyle` (TargetType `ContentPresenter`)
     whose setter sets `AutomationProperties.Name` from a spoken property.
   - **Fix for windows:** set the window's `AutomationProperties.Name` from its `Title`
     (in XAML, `{Binding Title, RelativeSource={RelativeSource Self}}`).
   - **Don't** override `ToString()` for this. The name belongs to the view, and ToString has other jobs.
2. **A TextBox has no name.** Its label TextBlock isn't linked to it. Set
   `AutomationProperties.Name`, or `LabeledBy`.
3. **A button whose content isn't a string has an empty name.** For example, the preview strip:
   a button around a list of tiles. Set `AutomationProperties.Name`.
4. **An ItemsControl is focusable by default.** Every list becomes an empty "list" stop on the
   Tab path, and so does a focusable ScrollViewer ("pane"). Set `Focusable="False"` on lists
   and panes that aren't controls.
5. **Leading glyphs get spelled out.** A reader may say "upwards arrow to bar" for ⤒, "right
   arrow" for →, "warning sign" for ⚠. Give the control a name without the glyph and keep the
   glyph only in what's drawn.
6. **`AutomationProperties.LiveSetting` alone announces nothing.** WPF never raises
   LiveRegionChanged itself.
   - Raise it yourself: `UIElementAutomationPeer.FromElement(e) ?? CreatePeerForElement(e)`,
     then `.RaiseAutomationEvent(AutomationEvents.LiveRegionChanged)`.
   - Raise it after layout (`Dispatcher.BeginInvoke` at `DispatcherPriority.Loaded`), so a
     line that was collapsed while empty is visible by then.
   - Skip the raise if the text changed again in the meantime, or emptied.
   - CardImport wraps this as `LiveText.Text`, an attached property that replaces `Text`.
   - TextBlock has no TextChanged event. `DependencyPropertyDescriptor.AddValueChanged` would
     do, but it leaks, which is why `LiveText` uses an attached property instead.

## Testing it

- **The tree.** Walk `UIElementAutomationPeer.CreatePeerForElement(window)` recursively with
  `GetChildren()`, keeping the peers where `IsControlElement()` is true. That is the control
  view readers navigate. Then assert the rules over the whole tree rather than control by
  control:
  - every keyboard-focusable enabled element has a name;
  - only Button, Edit, RadioButton, CheckBox and Window are focusable;
  - no name contains the app's namespace;
  - every List and DataItem is named, and no List is empty;
  - every Image is named;
  - no name starts with a glyph, except text inside a button.

  A new view then fails without anyone remembering to write a test for it.
- **Live regions.** Peers can't show these, because `RaiseAutomationEvent` is a no-op unless a
  client is listening. Use a real client:
  1. `AutomationElement.FromHandle(new WindowInteropHelper(window).Handle)`.
  2. `Automation.AddAutomationEventHandler(AutomationElementIdentifiers.LiveRegionChangedEvent,
     root, TreeScope.Subtree, handler)`, called from the test thread while the WPF thread is
     free to serve it.
  3. Change the state on the WPF thread, then wait on an event the handler sets.

  It works on an off-screen window and takes well under a second.
- Mutation-check each rule. A name setter is easy to delete, and the general rules catch it only
  if the fixture has an item of that kind.

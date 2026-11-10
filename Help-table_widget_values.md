# Table View: value widgets

> Array, XML, JSON and snapshot-version cells now share the typed value contract with Stream. These are read/copy/scroll presenters; Stream general inline XML/JSON editing remains unfinished.

## ArrayTableElementWdg

```xml
<element name="tags"><display class="ArrayTableElementWdg" /></element>
```

![TH](https://raw.githubusercontent.com/listyque/TACTIC-Handler/95d4ee6c7cc29d3abce22fc3c1249205d0f4382e/thlib/ui/help_articles/media/table-widget-array-th.png)

## XmlWdg

```xml
<element name="snapshot"><display class="XmlWdg" /></element>
```

![TH](https://raw.githubusercontent.com/listyque/TACTIC-Handler/95d4ee6c7cc29d3abce22fc3c1249205d0f4382e/thlib/ui/help_articles/media/table-widget-xml-th.png)

## tactic.ui.table.JsonElementWdg

```xml
<element name="metadata"><display class="tactic.ui.table.JsonElementWdg" /></element>
```

![TH](https://raw.githubusercontent.com/listyque/TACTIC-Handler/95d4ee6c7cc29d3abce22fc3c1249205d0f4382e/thlib/ui/help_articles/media/table-widget-json-th.png)

## tactic.ui.table.SnapshotVersionElementWdg

```xml
<element name="version"><display class="tactic.ui.table.SnapshotVersionElementWdg" /></element>
```

![TH](https://raw.githubusercontent.com/listyque/TACTIC-Handler/95d4ee6c7cc29d3abce22fc3c1249205d0f4382e/thlib/ui/help_articles/media/table-widget-snapshot_version-th.png)

Arrays convert || to comma-space; NULL is empty. XML decompresses native zlib: values for display only and preserves invalid text with a diagnostic. JSON uses sorted keys, two-space indentation and the configured height. Snapshot versions show No version / Latest / Current / padded positive numbers; NULL now shows No version. No display operation changes a record or executes text as HTML/JS.

The Columns Editor keeps the existing native edit contract and permissions. The server procedure uses get_cell_value when available and equivalent source-value computation on original servers. The two transports are tested; this is not a claim of complete legacy/widget/table migration.


[B07 typed cells and limitations](https://github.com/listyque/TACTIC-Handler/wiki/Help-table_widgets_b07)

# Data Block

The `data` block behaves in the same way as the `data` block inside the `parts` block, but the usage is different: this block is useful for data that covers the whole theme, such as license information, version, and authors.

**Figure: Data block**

![Data block](./media/diagram_data.png)

```
data {
   item: "key" "value";
   file: "otherkey" "filename.ext";
}
```

### What's new in the ^3.0.0 (Breaking Changes)

- Migrated to support **react-native 0.43** or above
- Supported both of **FlatList** and **ListView**
- FlatList brings **high performance** and excellent **memory control**
- New props `legacyImplementation`,  `refreshableTitle` , `cellContainerStyle`, `rowContainerStyle`
- `renderRowView(item, index)` now takes a different callback with two params `item`, `index`
- In the FlatList, to use grid-view layout, only need to set `gridColumn` & `rowContainerStyle`
- In the ListView, only the `gridColumn` is required, and you can also set `cellContainerStyle

### What's new in the 2.0 ? (Breaking Changes)

- Added an advanced version of RefreshView and kept the RefreshControl as a basic version
- Updated the RefreshView API
- You can switch there two modes by passing props refreshableMode:'basic' or 'advanced'
- this.onFetch(page=1, startFetch, abortFetch), now it takes three diffrent callback
- Added a Wiki to provide you a better experience

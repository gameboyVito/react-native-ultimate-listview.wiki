There are only a few steps to migrate to **FlatList**

* Make sure your `rowViewComponent` extends to `PureComponent` instead of `Component`
* Make sure you have `keyExtractor`, this is important to render your item quickly
* If you want to use grid layout, just set `gridColumn` and `rowContainerStyle` to build your layout

Example:
```
<UltimateListView
  keyExtractor={(item, index) => `${this.state.layout} - ${item}`}  //this is required when you are using FlatList
  refreshableMode="advanced" //basic or advanced

 //-------FlatList--------
 rowView={this.renderItem}  //this takes two params (item, index)
 gridColumn={this.state.layout === 'list' ? 1 : 3} //to use grid layout, simply set gridColumn > 1
 rowContainerStyle={{height: 120}}  //use this line to customise style of each row in FlatList, only work when gridColumn > 1
 //-----------------------
/>
```

That's all you need to do, enjoy it!
If you are still in trouble, please take a look at my Example.
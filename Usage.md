### Basic version:
```
import React, {Component} from "react";
import {StyleSheet, View, Alert, Text, TouchableOpacity} from "react-native";
import UltimateListView from "react-native-ultimate-listview";

export default class Example extends Component {

    sleep = (time) => {
        return new Promise(resolve => {
            setTimeout(() => resolve(), time);
        })
    };

    onFetch = async(page = 1, startFetch, abortFetch) => {
        try {
            //This is required to determinate whether the first loading list is all loaded.
            let pageLimit = 24;
            if (this.state.layout === 'grid') pageLimit = 60;
            let skip = (page - 1) * pageLimit;

            //Generate dummy data
            let rowData = Array.from({length: pageLimit}, (value, index) => `item -> ${index + skip}`);

            //Simulate the end of the list if there is no more data returned from the server
            if (page === 10) {
                rowData = [];
            }

            //Simulate the network loading in ES7 syntax (async/await)
            await this.sleep(2000);
            startFetch(rowData, pageLimit);
        } catch (err) {
            abortFetch(); //manually stop the refresh or pagination if it encounters network error
            console.log(err);
        }     
    };

    renderItem = (item, index) => {
        //write your own layout in list view
    };

    onPress = (index, item) => {
        Alert.alert(index, `You're pressing on ${item}`);
    };

    render() {
        return (           
          <UltimateListView
              ref={(ref) => this.listView = ref}
              key={this.state.layout} //this is important to distinguish different FlatList
              onFetch={this.onFetch}
              keyExtractor={(item, index) => `${this.state.layout} - ${item}`}  //this is required when you are using FlatList
              refreshableMode="advanced" //basic or advanced

              //-------FlatList--------
              rowView={this.renderItem}  //this takes two params (item, index)
              gridColumn={this.state.layout === 'list' ? 1 : 3} //to use grid layout, simply set gridColumn > 1
              rowContainerStyle={{height: 120}}  //use this line to customise style of each row in FlatList, only work when gridColumn > 1
              //-----------------------


             //----Legacy ListView----
             //legacyImplementation //uncomment it to use the old fashion ListView (poor performance)
             //rowView={this.renderRowView}  //this takes three params (rowData, sectionID, rowID)
             //gridColumn={this.state.layout === 'list' ? 1 : 3} //to use grid layout, simply set gridColumn > 1
             //cellContainerStyle={{width: width / 3, height: width / 3}}  //use this line to customise style of each cell
             //-----------------------


             //----Extra Config----
             headerView={this.renderHeaderView}
             paginationFetchingView={this.renderPaginationFetchingView}
             //sectionHeaderView={this.renderSectionHeaderView}   //not supported on FlatList
             //paginationFetchingView={this.renderPaginationFetchingView}
             //paginationAllLoadedView={this.renderPaginationAllLoadedView}
             //paginationWaitingView={this.renderPaginationWaitingView}
             //emptyView={this.renderEmptyView}
             //separator={this.renderSeparatorView}
           />
        );
    }
}
```

### If you want to explore the full potential of this package, please take a look at this example.
* [example](https://github.com/gameboyVito/react-native-ultimate-listview/tree/master/Example) - Example project showing the best practice use of this package

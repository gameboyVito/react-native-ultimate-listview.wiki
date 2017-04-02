### Basic version:
```
import React, {Component} from "react";
import {StyleSheet, View, Alert, Text, TouchableOpacity} from "react-native";
import UltimateListView from "react-native-ultimate-listview";

export default class Example extends Component {

    sleep = (time) => {
        return new Promise(function (resolve, reject) {
            setTimeout(function () {
                resolve();
            }, time);
        })
    };

    onFetch = async(page = 1, startFetch, abortFetch) => {
        try {           
            const pageLimit = 24;
            let skip = (page - 1) * pageLimit;

            //Generate dummy data
            let rowData = Array.from({length: pageLimit}, (value, index) => index + skip);

            //Simulate the end of the list if no more data returned from the server
            if (page === 3) rowData = [];

            //This is important!!! to determinate if the first page is all loaded
            options.pageLimit = pageLimit;

            //Simulate the network loading in ES7 syntax (async/await)
            await this.sleep(1000);
            startFetch(rowData, pageLimit);
        } catch (err) {           
            console.log(err);
            //manually stop the refresh or pagination if encounter a network error
            abortFetch();
        }
    };

    renderRowView = (rowData, sectionID, rowID) => {
        //write your own layout in list view
    };

    renderGridView = (rowData, sectionID, rowID) => {
        //write your own layout in grid view
    };

    onPress = (rowID, rowData) => {
        Alert.alert(rowID, `You're pressing on ${rowData}`);
    };

    render() {
        return (           
          <UltimateListView
            onFetch={this.onFetch}
            enableEmptySections
            refreshableMode="advanced" // or 'basic' to distinguish diffrent RefreshView

            //----Normal Mode----
            separator={true}
            rowView={this.renderRowView}

            //----GridView Mode----
            //gridView={true}
            //gridBorder={true}
            //gridColumn={3}
            //pageSize={3}
            //rowView={this.renderGridView}                 
            />
        );
    }
}
```

### If you want to explore the full potential of this package, please take a look at this example.
* [example](https://github.com/gameboyVito/react-native-ultimate-listview/tree/master/Example) - Example project showing the best practice use of this package

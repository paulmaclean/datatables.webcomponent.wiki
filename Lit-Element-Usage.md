[lit-element example](https://unpkg.com/@p_mac/datatables.webcomponent@0.0.3/examples/app/index.html)

```typescript
    //index.ts
    import {DataTable, defineComponent} from "@p_mac/datatables.webcomponent"
    
    import App from "./App";

    //last parameter is the custom element namespace
    defineComponent(DataTable.componentName, DataTable, 'test');
    defineComponent(App.componentName, App, 'datatables');

```

```typescript
    //App.ts
    import {LitElement, html} from "@polymer/lit-element";
    import {FilterableOpts, SummableOpts, PaginateOpts} from "@p_mac/datatables.webcomponent"
    
    export default class App extends LitElement {
        public static componentName = "app";
    
        render() {
            //.data could be pulled in from an imported json file, or loaded via ajax and pre-processed
            return html`
                <test-data-table 
                    .data="${this.data()}"
                    .summable="${this.summableOptions()}"
                    .filterable="${this.filterableOptions()}"
                    .paginatable="${this.paginatableOptions()}"
                    >
                </test-data-table>`
        }
    
        protected filterableOptions(): FilterableOpts {
            return {colIndexes: [5], enabled: true}
        }
    
        protected summableOptions(): SummableOpts {
            return {
                colIndexes: [2], enabled: true, formatter: (val, index) => {
                    return currencyFormatter.format(val)
                }
            }
        }
    
        protected paginatableOptions(): PaginateOpts {
            return {resultsPerPage: 5, enabled: true, perPageOptions: [5, 10, 15]}
        }
    
        protected data() {
            return [
                {
                    "index": 0,
                    "isActive": true,
                    "balance": 3151.58,
                    "name": "Ramos Mcdowell",
                    "gender": "male",
                    "company": "KIOSK",
                    "email": "ramosmcdowell@kiosk.com"
                },
                {
                    "index": 1,
                    "isActive": false,
                    "balance": 3163.37,
                    "name": "Holman Hubbard",
                    "gender": "male",
                    "company": "JOVIOLD",
                    "email": "holmanhubbard@joviold.com"
                },
            ]
        }
    }
    
    const currencyFormatter = new Intl.NumberFormat('en-US', {
        style: 'currency',
        currency: 'USD',
        minimumFractionDigits: 2
    });
```

```html
   //index.html
   <!DOCTYPE html>
   <html lang="en">
     <head>
     <meta charset="UTF-8">
     <title>Tester</title>
     </head>
     <body>
       <datatables-app></datatables-app>
       <script src="dist/index.js"></script>
     </body>
   </html>
```

```javascript
//webpack.config.js

const path = require('path');
const TerserPlugin = require('terser-webpack-plugin');
const webpack = require('webpack');

module.exports = {
    entry:
        {
            "./datatables/dist/index": "./datatables/src/index.ts",
        },
    output: {
        path: path.resolve(__dirname),
        filename: '[name].js'
    },
    externals: {},

    mode: 'production',
    resolve: {
        extensions: [".js", ".ts"]
    },
    mode: 'production',
    devtool: 'source-map',

    optimization: {
        minimizer: [
            new TerserPlugin({
                parallel: true,
                sourceMap: true,
                terserOptions: {
                    ecma: 6,
                },
            }),
        ],
    },

    module: {
        rules: [
            {test: /\.tsx?$/, loader: "ts-loader"},
            {
                test: /\.css$/,
                use: [
                    {loader: "to-string-loader"},
                    {loader: "css-loader"}
                ]
            },
        ]
    },
    plugins: [
    ],
    watchOptions: {}
};
```